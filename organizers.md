---
title: "Organizers"
lede: "MMCultureQA is organized by researchers from institutions across Asia, Europe, North America, and Australia, led by the Qatar Computing Research Institute (QCRI), HBKU."
description: "The team organizing the MMCultureQA SemEval 2027 shared task."
priority: 0.8
changefreq: monthly
---

<ul class="org-grid">
  {% for person in site.data.organizers.main %}
  <li>
    {% if person.thumb %}
    <img src="{{ person.thumb | relative_url }}" alt="{{ person.name }}" loading="lazy"{% if person.thumb_position %} style="object-position: {{ person.thumb_position | escape }};"{% endif %}>
    {% else %}
    {% assign name_parts = person.name | split: ' ' %}
    <span class="org-avatar" aria-hidden="true">{{ name_parts.first | slice: 0, 1 }}{{ name_parts.last | slice: 0, 1 }}</span>
    {% endif %}
    <p class="org-name">
      {% if person.link %}<a href="{{ person.link }}" rel="noopener" target="_blank">{{ person.name }}</a>{% else %}{{ person.name }}{% endif %}
    </p>
    {% if person.affiliation %}<p class="org-affil">{{ person.affiliation }}</p>{% endif %}
    {% if person.email %}<p class="org-affil"><a href="mailto:{{ person.email | escape }}">{{ person.email | escape }}</a></p>{% endif %}
  </li>
  {% endfor %}
</ul>

<p>For anything task-related, the fastest way to reach us is the <a href="{{ site.slack_url }}" rel="noopener" target="_blank">community Slack</a>.</p>
