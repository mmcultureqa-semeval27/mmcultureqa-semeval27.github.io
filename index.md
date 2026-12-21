---
layout: home
title: "Home"
description: "MMCultureQA, a SemEval 2027 shared task on culturally grounded visual question answering: open-ended answers to spoken and written questions about images, across many languages."
priority: 1.0
changefreq: weekly
---

<section class="home-section" id="task">
  <div class="container">
    <p class="kicker">The task</p>
    <h2>Questions that need local knowledge</h2>
    <p class="section-intro">Questions cover food, places, customs, and everyday objects, and the answer depends on cultural knowledge as much as on the image. Every question comes in two forms, audio and text:</p>
    <div class="task-cards">
      <a class="task-card" href="/tasks/">
        <span class="task-icon"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 1a3 3 0 0 0-3 3v8a3 3 0 0 0 6 0V4a3 3 0 0 0-3-3z"/><path d="M19 10v2a7 7 0 0 1-14 0v-2"/><line x1="12" y1="19" x2="12" y2="22"/></svg></span>
        <p class="task-num">Task 1</p>
        <h3>Spoken Visual QA</h3>
        <p class="task-io"><span>Image + spoken question</span><svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/></svg><span>Short text answer</span></p>
        <p>Answer a question asked as audio, testing multimodal understanding directly from speech.</p>
        <span class="more">Task details →</span>
      </a>
      <a class="task-card alt" href="/tasks/">
        <span class="task-icon"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 20h9"/><path d="M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"/></svg></span>
        <p class="task-num">Task 2</p>
        <h3>Textual Visual QA</h3>
        <p class="task-io"><span>Image + written question</span><svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/></svg><span>Short text answer</span></p>
        <p>The same question, without the speech step.</p>
        <span class="more">Task details →</span>
      </a>
    </div>
    <p class="section-foot">Each task runs as a separate track per language. See <a href="/tasks/">Tasks &amp; Evaluation</a> and the <a href="/oasis/">dataset</a>.</p>
  </div>
</section>

<section class="home-section tinted" id="languages">
  <div class="container">
    <p class="kicker">Languages</p>
    <h2>Language tracks</h2>

    {% assign full_langs = site.data.languages | where: "splits", "Train · Dev · Devtest" %}
    {% assign td_langs = site.data.languages | where: "splits", "Train · Dev" %}
    {% assign soon_langs = site.data.languages | where_exp: "l", "l.available != true" %}
    {% assign open_count = full_langs.size | plus: td_langs.size %}

    <p class="section-intro">Data is available for {{ open_count }} language tracks on <a href="{{ site.dataset_url }}" rel="noopener" target="_blank">Hugging Face</a>. Every question comes as text and as audio; the test set uses human recordings.</p>

    <p class="lang-group-label open">Train, dev and devtest <span class="count">{{ full_langs | size }} tracks</span></p>
    <ul class="lang-grid">
      {% for l in full_langs %}
      <li>
        <div class="lang-tile">
          <span class="lang-native" data-script="{{ l.script }}" lang="{{ l.code }}"{% if l.rtl %} dir="rtl"{% endif %}>{{ l.native }}</span>
          <span class="lang-en">{{ l.name }}</span>
          <span class="lang-country">{{ l.country }}</span>
        </div>
      </li>
      {% endfor %}
    </ul>

    {% if td_langs.size > 0 %}
    <p class="lang-group-label open">Train and dev <span class="count">{{ td_langs | size }} tracks · devtest coming</span></p>
    <ul class="lang-grid">
      {% for l in td_langs %}
      <li>
        <div class="lang-tile">
          <span class="lang-native" data-script="{{ l.script }}" lang="{{ l.code }}"{% if l.rtl %} dir="rtl"{% endif %}>{{ l.native }}</span>
          <span class="lang-en">{{ l.name }}</span>
          <span class="lang-country">{{ l.country }}</span>
        </div>
      </li>
      {% endfor %}
    </ul>
    {% endif %}

    {% if soon_langs.size > 0 %}
    <p class="lang-group-label">Coming soon <span class="count">{{ soon_langs | size }} tracks</span></p>
    <ul class="lang-grid">
      {% for l in soon_langs %}
      <li>
        <div class="lang-tile soon">
          <span class="lang-native" data-script="{{ l.script }}" lang="{{ l.code }}"{% if l.rtl %} dir="rtl"{% endif %}>{{ l.native }}</span>
          <span class="lang-en">{{ l.name }}</span>
          <span class="lang-country">{{ l.country }}</span>
        </div>
      </li>
      {% endfor %}
    </ul>
    {% endif %}

    <p class="section-foot">Enter any subset. Scoring is on <a href="/tasks/">Tasks &amp; Evaluation</a>, and the code is on <a href="{{ site.github_url }}" rel="noopener" target="_blank">GitHub</a>.</p>
  </div>
</section>

<section class="home-section" id="dates">
  <div class="container">
    <p class="kicker">Timeline</p>
    <h2>Important dates</h2>
    <p class="section-intro">Dates are tentative.</p>
    {% assign now = site.time | date: "%s" | plus: 0 %}
    {% assign next_found = false %}
    <ol class="timeline">
      {% for item in site.data.deadlines %}
      {% assign t = item.iso | date: "%s" | plus: 0 %}
      {% assign cls = "" %}
      {% if item.released or t < now %}{% assign cls = "done" %}{% endif %}
      {% if t >= now and next_found == false and item.released != true %}{% assign cls = "next" %}{% assign next_found = true %}{% endif %}
      <li class="{{ cls }}">
        <p class="t-head"><strong>{{ item.date }}</strong> · {{ item.label }}{% if cls == "next" %}<span class="tag-next">Next</span>{% endif %}{% if item.released %}<a class="t-link" href="{{ site.dataset_url }}" rel="noopener" target="_blank">Available →</a>{% endif %}</p>
        {% if item.note %}<p class="t-note">{{ item.note }}</p>{% endif %}
      </li>
      {% endfor %}
    </ol>
  </div>
</section>

<section class="home-section tinted" id="news">
  <div class="container">
    <p class="kicker">News</p>
    <h2>Latest updates</h2>
    <ul class="updates">
      {% for u in site.data.updates %}
      <li>
        <span class="u-date">{{ u.date }}</span>
        <div>
          <span class="u-title">{{ u.title }}</span>
          <p class="u-text">{{ u.text }}{% if u.link %} <a href="{{ u.link }}" rel="noopener" target="_blank">{{ u.link_text | default: "Learn more" }}</a>.{% endif %}</p>
        </div>
      </li>
      {% endfor %}
    </ul>
  </div>
</section>
