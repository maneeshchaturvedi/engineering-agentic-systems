---
layout: doc
title: Checklist
section: Checklist
description: Every EAS control as a yes/no question a team can run against its own agent, starting with the baseline for any agent in production.
---
{% assign domains = site.pages | where: "layout", "controls" | sort: "order" %}
{% assign all = "" | split: "" %}{% for p in domains %}{% assign d = site.data.controls[p.domain] %}{% assign all = all | concat: d.controls %}{% endfor %}
{% assign n1 = all | where: "level", "L1" | size %}{% assign n2 = all | where: "level", "L2" | size %}{% assign n3 = all | where: "level", "L3" | size %}

# The EAS Checklist

Every control in the [specification]({{ '/spec/' | relative_url }}) as a yes/no question you can ask about your own agent. Take one Workflow at a time, and start with the {{ n1 }} **L1** checks: they are the baseline for any agent in production, and most can be met with configuration and small code changes.

- **Tick a box only if you can point to the evidence**: the code, configuration, trace or runbook that makes the answer yes. "We think so" is a no until someone finds it.
- **Skip a check whose condition doesn't hold.** Each one says when it applies; a Workflow with no effectful Tools has no use for an action ledger.
- **Every "no" links to its control**, which states the exact requirement, what counts as evidence and how to fix it.

Which level you need depends on what the agent can do. Anything that changes records, sends messages or reads private data alongside untrusted content needs **L2** ({{ n2 }} more checks); irreversible or regulated actions, or a shared platform, need **L3** ({{ n3 }} more). See [risk tiers]({{ '/spec/conformance.html#risk-tiers' | relative_url }}).

<div class="cl-bar" hidden>
  <span class="cl-progress" aria-live="polite"></span>
  <button type="button" data-cl="copy">Copy as Markdown</button>
  <button type="button" data-cl="reset">Clear</button>
</div>

{% assign levels = "L1|Baseline: any agent in production,L2|Governed: consequential actions or private data,L3|Assured: high-stakes Workflows and shared platforms" | split: "," %}
{% for lv in levels %}{% assign parts = lv | split: "|" %}{% assign level = parts[0] %}
<section class="cl-level" data-level="{{ level }}">
<h2 id="{{ level | downcase }}"><span class="lvl {{ level | downcase }}">{{ level }}</span> {{ parts[1] }} <span class="cl-count"></span></h2>
{% for p in domains %}{% assign d = site.data.controls[p.domain] %}{% assign cs = d.controls | where: "level", level %}{% if cs.size > 0 %}
<h3>{{ d.title }}</h3>
<ul class="cl">
{% for c in cs %}{% assign anchor = c.id | downcase | replace: '.', '-' %}
  <li id="cl-{{ anchor }}"><label><input type="checkbox" data-id="{{ c.id }}"> <span class="cl-q">{{ c.check }}</span></label>
    <span class="cl-meta"><a class="cid" href="{{ p.url | relative_url }}#{{ anchor }}">{{ c.id }}</a> {{ c.title }} · Applies to: {{ c.applies | markdownify | remove: '<p>' | remove: '</p>' | strip }}</span></li>
{% endfor %}
</ul>
{% endif %}{% endfor %}
</section>
{% endfor %}

## Beyond the checklist

A ticked box is a claim. The [assessment method]({{ '/assessment/' | relative_url }}) tests that claim against the code, the traces and the [manifest]({{ '/spec/manifest.html' | relative_url }}), and turns each gap into a patch or a plan. The checklist is also published, with the rest of each control, in the machine-readable [catalog]({{ '/spec/controls/catalog.json' | relative_url }}) under the `check` field.

<script>
(function () {
  var KEY = 'eas-checklist';
  var boxes = Array.prototype.slice.call(document.querySelectorAll('.cl input[type=checkbox]'));
  var bar = document.querySelector('.cl-bar');
  var state = {};
  try { state = JSON.parse(localStorage.getItem(KEY)) || {}; } catch (e) {}
  function save() { try { localStorage.setItem(KEY, JSON.stringify(state)); } catch (e) {} }
  function render() {
    var done = 0;
    boxes.forEach(function (b) { b.checked = !!state[b.dataset.id]; if (b.checked) done++; });
    document.querySelectorAll('.cl-level').forEach(function (s) {
      var bs = s.querySelectorAll('input[type=checkbox]'), n = 0;
      bs.forEach(function (b) { if (b.checked) n++; });
      s.querySelector('.cl-count').textContent = n + ' / ' + bs.length;
    });
    bar.querySelector('.cl-progress').textContent = done + ' of ' + boxes.length + ' checks ticked';
  }
  boxes.forEach(function (b) {
    b.addEventListener('change', function () { if (b.checked) state[b.dataset.id] = 1; else delete state[b.dataset.id]; save(); render(); });
  });
  bar.querySelector('[data-cl=reset]').addEventListener('click', function () { state = {}; save(); render(); });
  bar.querySelector('[data-cl=copy]').addEventListener('click', function (ev) {
    var lines = ['# EAS Checklist', ''];
    document.querySelectorAll('.cl-level').forEach(function (s) {
      lines.push('## ' + s.dataset.level, '');
      s.querySelectorAll('.cl li').forEach(function (li) {
        var b = li.querySelector('input');
        lines.push('- [' + (b.checked ? 'x' : ' ') + '] ' + b.dataset.id + ': ' + li.querySelector('.cl-q').textContent);
      });
      lines.push('');
    });
    var btn = ev.currentTarget;
    navigator.clipboard.writeText(lines.join('\n')).then(function () {
      btn.textContent = 'Copied'; setTimeout(function () { btn.textContent = 'Copy as Markdown'; }, 1500);
    });
  });
  bar.hidden = false;
  render();
})();
</script>
