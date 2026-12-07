---
layout: doc
title: Checklist
section: Checklist
description: Yes/no questions to run against an AI agent in production, starting with the baseline every agent should pass.
---
{% assign domains = site.pages | where: "layout", "controls" | sort: "order" %}
{% assign all = "" | split: "" %}{% for p in domains %}{% assign d = site.data.controls[p.domain] %}{% assign all = all | concat: d.controls %}{% endfor %}
{% assign n1 = all | where: "level", "L1" | size %}

# A Checklist for AI Agents in Production

{{ n1 }} yes/no questions every AI agent running in production should pass. You don't need to read anything else on this site first: each question says when it applies and why it matters.

- **Pick one agent** and answer for that agent only.
- **Tick a question only if you can show it**: the code, configuration, dashboard or runbook. "I think so" is a no.
- **Mark "Doesn't apply"** when a question doesn't fit your agent, such as one starting with *If…* that isn't you.
- **Each question links to its details**: the exact requirement, how to check it, and how to fix it.

When every question at one level is ticked or doesn't apply, the next level opens. Each level says which agents need it, so you can stop when you've reached yours.

<div class="cl-bar" hidden>
  <span class="cl-progress" aria-live="polite"></span>
  <button type="button" data-cl="copy">Copy as Markdown</button>
  <button type="button" data-cl="reset">Start over</button>
</div>

{% assign levels = "L1|Level 1|Every agent in production|^L2|Level 2|Agents that take actions or handle private data|You need this level if your agent changes records, sends messages or spends money, or if it reads private data and also reads content written by outsiders (emails, web pages, uploaded files).^L3|Level 3|High-stakes agents and shared platforms|You need this level if your agent does things that can't be undone, such as payments or messages to the outside world, handles regulated data, or runs on a platform shared by many agents or customers." | split: "^" %}
{% for lv in levels %}{% assign parts = lv | split: "|" %}{% assign level = parts[0] %}{% assign cnt = all | where: "level", level | size %}
<section class="cl-level" data-level="{{ level }}">
<h2 id="{{ level | downcase }}"><span class="lvl {{ level | downcase }}">{{ parts[1] }}</span> {{ parts[2] }} <span class="cl-count">{{ cnt }} questions</span></h2>
{% if parts[3] %}<p class="cl-who">{{ parts[3] }}</p>{% endif %}
<div class="cl-lock" hidden><p></p><button type="button" data-cl="show">Show these {{ cnt }} questions anyway</button></div>
<div class="cl-body">
{% for p in domains %}{% assign d = site.data.controls[p.domain] %}{% assign cs = d.controls | where: "level", level %}{% if cs.size > 0 %}
<h3>{{ d.plain_title }}</h3>
<ul class="cl">
{% for c in cs %}{% assign anchor = c.id | downcase | replace: '.', '-' %}
  <li id="cl-{{ anchor }}" data-id="{{ c.id }}"><label><input type="checkbox"> <span class="cl-q">{{ c.check }}</span></label>
    <p class="cl-why">{{ c.why }}</p>
    <p class="cl-meta"><button type="button" class="cl-na" data-cl="na" aria-pressed="false" hidden>Doesn't apply</button> <a href="{{ p.url | relative_url }}#{{ anchor }}">{{ c.id }} details&nbsp;→</a></p></li>
{% endfor %}
</ul>
{% endif %}{% endfor %}
</div>
</section>
{% endfor %}

## Going further

These questions are drawn from the [EAS specification]({{ '/spec/' | relative_url }}), which states each one as a testable requirement, and the [essays]({{ '/essays/' | relative_url }}), which explain the reasoning behind them. To test the answers against the code and traces rather than take them on trust, see the [assessment method]({{ '/assessment/' | relative_url }}). Tool builders can get every question from the machine-readable [catalog]({{ '/spec/controls/catalog.json' | relative_url }}) under the `check` and `why` fields.

<script>
(function () {
  var KEY = 'eas-checklist';
  var ORDER = ['L1', 'L2', 'L3'];
  var bar = document.querySelector('.cl-bar');
  var sections = Array.prototype.slice.call(document.querySelectorAll('.cl-level'));
  var items = Array.prototype.slice.call(document.querySelectorAll('.cl li'));
  var state = { answers: {}, shown: {} };
  try {
    var saved = JSON.parse(localStorage.getItem(KEY));
    if (saved && saved.answers) state = { answers: saved.answers, shown: saved.shown || {} };
  } catch (e) {}
  function save() { try { localStorage.setItem(KEY, JSON.stringify(state)); } catch (e) {} }
  function tally(s) {
    var lis = s.querySelectorAll('.cl li'), yes = 0, na = 0;
    lis.forEach(function (li) { var a = state.answers[li.dataset.id]; if (a === 'yes') yes++; else if (a === 'na') na++; });
    return { total: lis.length, yes: yes, na: na, left: lis.length - yes - na };
  }
  function render() {
    items.forEach(function (li) {
      var a = state.answers[li.dataset.id];
      li.querySelector('input').checked = a === 'yes';
      li.querySelector('input').disabled = a === 'na';
      li.classList.toggle('na', a === 'na');
      li.querySelector('.cl-na').setAttribute('aria-pressed', a === 'na' ? 'true' : 'false');
    });
    var open = true, answered = 0, visible = 0;
    sections.forEach(function (s, i) {
      var t = tally(s), lv = s.dataset.level;
      var unlocked = i === 0 || open || state.shown[lv];
      if (unlocked && !state.shown[lv]) { state.shown[lv] = 1; save(); }
      s.classList.toggle('locked', !unlocked);
      s.querySelector('.cl-body').hidden = !unlocked;
      var lock = s.querySelector('.cl-lock');
      lock.hidden = unlocked;
      if (!unlocked) {
        var prev = tally(sections[i - 1]);
        lock.querySelector('p').textContent = 'Opens when level ' + i + ' is done' +
          (prev.left ? ': ' + prev.left + ' question' + (prev.left === 1 ? '' : 's') + ' to go.' : '.');
      } else {
        answered += t.yes + t.na; visible += t.total;
      }
      s.querySelector('.cl-count').textContent = unlocked
        ? t.yes + ' of ' + (t.total - t.na) + ' passed' + (t.na ? ' · ' + t.na + " don't apply" : '')
        : t.total + ' questions';
      open = unlocked && t.left === 0;
    });
    bar.querySelector('.cl-progress').textContent = answered + ' of ' + visible + ' answered';
  }
  items.forEach(function (li) {
    var id = li.dataset.id;
    li.querySelector('input').addEventListener('change', function (e) {
      if (e.target.checked) state.answers[id] = 'yes'; else delete state.answers[id];
      save(); render();
    });
    var na = li.querySelector('.cl-na');
    na.hidden = false;
    na.addEventListener('click', function () {
      if (state.answers[id] === 'na') delete state.answers[id]; else state.answers[id] = 'na';
      save(); render();
    });
  });
  sections.forEach(function (s) {
    s.querySelector('[data-cl=show]').addEventListener('click', function () { state.shown[s.dataset.level] = 1; save(); render(); });
  });
  bar.querySelector('[data-cl=reset]').addEventListener('click', function () { state = { answers: {}, shown: {} }; save(); render(); });
  bar.querySelector('[data-cl=copy]').addEventListener('click', function (ev) {
    var lines = ['# AI agent checklist', ''];
    sections.forEach(function (s) {
      if (s.classList.contains('locked')) return;
      var lvl = s.querySelector('h2 .lvl');
      lines.push('## ' + lvl.textContent + ': ' + lvl.nextSibling.textContent.trim(), '');
      s.querySelectorAll('.cl li').forEach(function (li) {
        var a = state.answers[li.dataset.id];
        lines.push('- [' + (a ? 'x' : ' ') + '] ' + li.dataset.id + ': ' + li.querySelector('.cl-q').textContent + (a === 'na' ? " (doesn't apply)" : ''));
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
