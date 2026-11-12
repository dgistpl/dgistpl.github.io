---
layout: single
title: "Conferences"
author_profile: false
permalink: /conferences/
---

<style>
#conf-page {
  max-width: 980px;
  font-size: 16px;
  line-height: 23px;
  font-weight: 300;
  -webkit-font-smoothing: subpixel-antialiased;
}
#conf-page .row { display: flex; flex-wrap: wrap; margin: 0 -15px; }
#conf-page .col { box-sizing: border-box; width: 50%; padding: 0 15px; }
@media (max-width: 767px) {
  #conf-page .row { margin: 0; }
  #conf-page .col { width: 100%; padding: 0; }
  #conf-page .styled-table { width: 100%; }
}

#conf-page .last-update { font-size: 0.85em; margin-bottom: 10px; }

/* tag table */
#conf-page .styled-table {
  display: table; border-collapse: collapse; margin: 10px auto;
  font-size: 0.9em; font-family: sans-serif; box-shadow: 0 0 20px rgba(0, 0, 0, 0.15);
}
#conf-page .styled-table thead tr { background-color: #2a408e; color: #fff; text-align: left; }
#conf-page .styled-table th, #conf-page .styled-table td { padding: 8px; border: none; }
#conf-page .styled-table tbody tr {
  border-bottom: 1px solid #ddd; cursor: pointer;
  transition: background-color 0.2s, box-shadow 0.2s;
}
#conf-page .styled-table tbody tr:hover { background-color: #f0f0f0; box-shadow: 0 1px 4px rgba(0, 0, 0, 0.1); }
#conf-page .styled-table tbody tr.highlighted { background-color: #dcdcdc; box-shadow: 0 1px 4px rgba(0, 0, 0, 0.1); }
#conf-page .styled-table tbody tr:last-of-type { border-bottom: 2px solid #2a408e; }

#conf-page .styled-list { display: table; margin: 10px auto; font-size: 0.9em; }
#conf-page .styled-list li { margin: 2px 0; }
#conf-page .options { display: table; margin: 4px auto; font-size: 0.8em; cursor: pointer; }
#conf-page .options input { display: inline; width: auto; margin: 0 6px 0 0; vertical-align: middle; }

#conf-page a { text-decoration: none; border-bottom: 1px solid #ccc; color: inherit; }
#conf-page a:hover, #conf-page a:focus { color: inherit; text-decoration: none; }
#conf-page .cal-link { border-bottom: none; color: #999; margin-left: 4px; }
#conf-page .cal-link:hover { color: #2a408e; }

#conf-page .top-strip { background-color: #333; height: 0.25em; width: 100%; margin: 15px 0 10px; }
#conf-page hr { margin: 10px 0; border: 0; border-top: 1px solid #eee; }

#conf-page .past { opacity: 0.5; }
#conf-page.hide-past .conf.past { display: none !important; }

#conf-page .conf-name { font-size: 20px; font-weight: 400; }
#conf-page .deadline, #conf-page .meta, #conf-page .rank { font-size: 13px; }
#conf-page .note { font-size: 13px; margin-bottom: 5px; }
#conf-page .timer { font-size: 20px; font-weight: 400; }

#conf-page .tags { margin-left: 10px; }
#conf-page .tag {
  display: inline-block; background-color: black; color: #fff;
  padding: 0 6px; border-radius: 6px; margin: 0;
  font-size: 0.8em; font-weight: bold; text-transform: uppercase; line-height: 1.5;
}
#conf-page .tag.pl { background-color: darkblue; }
#conf-page .tag.se { background-color: darkgreen; }
#conf-page .tag.sec { background-color: darkred; }
#conf-page .tag.ml { background-color: #6a1b9a; }
</style>

{% assign tag_desc = "PL:Programming Languages|SE:Software Engineering|ML:Machine Learning|SEC:Security|ARCH:Architecture|LOGIC:Logic and Verification" | split: "|" %}

<div id="conf-page">

<div class="last-update">Last Update: {{ site.data.conference_deadlines.last_update }} (synced weekly from <a href="https://github.com/ccfddl/ccf-deadlines" target="_blank" rel="noopener">ccf-deadlines</a>)</div>

<div class="row">
  <div class="col">
    <table class="styled-table" id="tag-list">
      <thead><tr><th>Tag</th><th>Description</th></tr></thead>
      <tbody>
      {% for pair in tag_desc %}{% assign kv = pair | split: ":" %}
        <tr data-tag="{{ kv[0] }}"><td><span class="tag {{ kv[0] | downcase }}">{{ kv[0] }}</span></td><td>{{ kv[1] }}</td></tr>
      {% endfor %}
      </tbody>
    </table>
  </div>
  <div class="col">
    <ul class="styled-list">
      <li><a href="https://www.kiise.or.kr/TopConferences/data/BK21%ED%94%8C%EB%9F%AC%EC%8A%A4%EC%82%AC%EC%97%85_CS%EB%B6%84%EC%95%BC_%EC%9A%B0%EC%88%98%EA%B5%AD%EC%A0%9C%ED%95%99%EC%88%A0%EB%8C%80%ED%9A%8C%EB%AA%A9%EB%A1%9D_2018.pdf" target="_blank" rel="noopener">BK21</a> - IF 1-4</li>
      <li><a href="https://www.kiise.or.kr/TopConferences/data/SW%EB%B6%84%EC%95%BC%EC%9A%B0%EC%88%98%ED%95%99%EC%88%A0%EB%8C%80%ED%9A%8C%EB%AA%A9%EB%A1%9D_2024.pdf" target="_blank" rel="noopener">KIISE</a> - 최우수 / 우수</li>
      <li><a href="https://portal.core.edu.au/conf-ranks/" target="_blank" rel="noopener">CORE</a> - A* / A / B / C / Other</li>
    </ul>
    <label class="options"><input type="checkbox" id="hide-past"> Hide past deadlines</label>
  </div>
</div>

<div class="top-strip"></div>

<div id="conf-list">
{% for conf in site.data.conference_deadlines.list %}
{% assign info = site.data.conferences.infos[conf.name] %}
{% assign n = conf.deadlines.size %}
{% for dl in conf.deadlines %}
<div class="conf" data-deadline="{{ dl.utc }}" data-abstract="{{ dl.abstract_utc }}" data-raw="{{ dl.raw }}" data-tags="{{ info.tags | join: ',' }}" data-title="{{ conf.name }} {{ conf.year }}{% if n > 1 %} (round {{ forloop.index }}){% endif %} deadline" data-link="{{ conf.link }}">
  <div class="row">
    <div class="col">
      <a class="conf-name" href="{{ conf.link }}" target="_blank" rel="noopener">{{ conf.name }} {{ conf.year }}</a>
      <span class="tags">{% for tag in info.tags %}<span class="tag {{ tag | downcase }}">{{ tag }}</span> {% endfor %}</span>
      <span class="rank">
        (IF{{ info.bk21 }} / {{ info.kiise }} /
        {% if info.rank-id %}<a href="https://portal.core.edu.au/conf-ranks/{{ info.rank-id }}/" target="_blank" rel="noopener">{{ info.rank }}</a>{% else %}<a href="https://portal.core.edu.au/conf-ranks/?search={{ conf.name | url_encode }}&by=acronym&source=all" target="_blank" rel="noopener">{{ info.rank }}</a>{% endif %})
      </span>
      <div class="meta">
        <span class="conf-date">{{ conf.date }} / </span>
        <span class="conf-place">{{ conf.place }}.</span>
      </div>
      {% if conf.note %}<div class="note">{{ conf.note }}</div>{% endif %}
    </div>
    <div class="col">
      <span class="timer">&nbsp;</span>
      <div class="deadline">
        <div>
          {% if dl.label %}{{ dl.label }}{% elsif n > 1 %}Deadline ({{ forloop.index }} / {{ n }}){% else %}Deadline{% endif %}:
          <span class="deadline-time">{{ dl.utc }}</span><a class="cal-link" href="#" target="_blank" rel="noopener" title="Add to Google Calendar" hidden><i class="far fa-calendar-plus"></i></a>
        </div>
        <div class="abstract-time" hidden></div>
      </div>
    </div>
  </div>
  <hr>
</div>
{% endfor %}
{% endfor %}
</div>

</div>

<script>
(function () {
  var page = document.getElementById('conf-page');
  var list = document.getElementById('conf-list');
  var confs = Array.prototype.slice.call(list.querySelectorAll('.conf'));
  var localTz = '';
  try { localTz = Intl.DateTimeFormat().resolvedOptions().timeZone; } catch (e) {}

  var MONTHS = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];
  function pad(n) { return n < 10 ? '0' + n : '' + n; }

  // ISO 8601 UTC timestamp (generated by scripts/update_conferences.rb) -> epoch ms, null if TBA
  function parseDeadline(s) {
    var t = Date.parse(s || '');
    return isNaN(t) ? null : t;
  }
  // "13 Nov 2026, 8:59:59 pm in Asia/Seoul"
  function fmt(ms) {
    var d = new Date(ms), h = d.getHours();
    return d.getDate() + ' ' + MONTHS[d.getMonth()] + ' ' + d.getFullYear() + ', ' +
      (h % 12 || 12) + ':' + pad(d.getMinutes()) + ':' + pad(d.getSeconds()) + ' ' + (h < 12 ? 'am' : 'pm') +
      (localTz ? ' in ' + localTz : '');
  }
  // "3 days ago", "2 months ago"
  function ago(ms) {
    var units = [['year', 365 * 86400000], ['month', 30 * 86400000], ['day', 86400000], ['hour', 3600000], ['minute', 60000]];
    for (var i = 0; i < units.length; i++) {
      var v = Math.round(ms / units[i][1]);
      if (v >= 1) return (v === 1 ? 'a' + (units[i][0] === 'hour' ? 'n' : '') : v) + ' ' + units[i][0] + (v > 1 ? 's' : '') + ' ago';
    }
    return 'a few seconds ago';
  }

  confs.forEach(function (el) {
    el._deadline = parseDeadline(el.getAttribute('data-deadline'));
    var raw = el.getAttribute('data-raw');
    var dt = el.querySelector('.deadline-time');
    var abs = parseDeadline(el.getAttribute('data-abstract'));
    if (abs !== null) {
      var at = el.querySelector('.abstract-time');
      at.textContent = 'Abstract: ' + fmt(abs);
      at.hidden = false;
    }
    if (el._deadline === null) {
      el.querySelector('.timer').textContent = 'TBA';
      dt.textContent = 'TBA';
      return;
    }
    dt.textContent = fmt(el._deadline);
    dt.title = raw;
    var cal = el.querySelector('.cal-link');
    var stamp = new Date(el._deadline).toISOString().replace(/[-:]|\.\d{3}/g, '');
    cal.href = 'https://calendar.google.com/calendar/render?action=TEMPLATE' +
      '&text=' + encodeURIComponent(el.getAttribute('data-title')) +
      '&dates=' + stamp + '/' + stamp +
      '&details=' + encodeURIComponent(el.getAttribute('data-link') + '\n' + raw);
    cal.hidden = false;
  });

  // Upcoming first (nearest first), then past (most recent first), then TBA
  var now = Date.now();
  function rank(el) {
    var d = el._deadline;
    if (d === null) return [2, 0];
    return d >= now ? [0, d - now] : [1, now - d];
  }
  confs.sort(function (a, b) {
    var ra = rank(a), rb = rank(b);
    return ra[0] - rb[0] || ra[1] - rb[1];
  }).forEach(function (el) { list.appendChild(el); });

  function tick() {
    var now = Date.now();
    confs.forEach(function (el) {
      if (el._deadline === null) return;
      var diff = el._deadline - now;
      var timer = el.querySelector('.timer');
      if (diff > 0) {
        var s = Math.floor(diff / 1000);
        timer.textContent = pad(Math.floor(s / 86400)) + ' days ' + pad(Math.floor(s / 3600) % 24) + 'h ' +
          pad(Math.floor(s / 60) % 60) + 'm ' + pad(s % 60) + 's';
        el.classList.remove('past');
      } else {
        timer.textContent = ago(-diff);
        el.classList.add('past');
      }
    });
  }
  tick();
  setInterval(tick, 1000);

  // Tag filter: click rows in the tag table (multi-select; none = show all). Remembered per browser.
  var rows = Array.prototype.slice.call(document.querySelectorAll('#tag-list tbody tr'));
  var hidePast = document.getElementById('hide-past');
  var KEY = 'conf-deadlines-prefs';
  var prefs = {};
  try { prefs = JSON.parse(localStorage.getItem(KEY)) || {}; } catch (e) {}

  function apply() {
    var selected = rows.filter(function (r) { return r.classList.contains('highlighted'); })
                       .map(function (r) { return r.getAttribute('data-tag'); });
    confs.forEach(function (el) {
      var tags = (el.getAttribute('data-tags') || '').split(',');
      var show = selected.length === 0 || tags.some(function (t) { return selected.indexOf(t) >= 0; });
      el.style.display = show ? '' : 'none';
    });
    page.classList.toggle('hide-past', hidePast.checked);
    try { localStorage.setItem(KEY, JSON.stringify({ tags: selected, hidePast: hidePast.checked })); } catch (e) {}
  }

  rows.forEach(function (r) {
    if ((prefs.tags || []).indexOf(r.getAttribute('data-tag')) >= 0) r.classList.add('highlighted');
    r.addEventListener('click', function () { r.classList.toggle('highlighted'); apply(); });
  });
  hidePast.checked = !!prefs.hidePast;
  hidePast.addEventListener('change', apply);
  apply();
})();
</script>
