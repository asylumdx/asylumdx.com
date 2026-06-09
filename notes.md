---
layout: page
title: Notes
permalink: /notes/
---

Research notes, tooling references, and working scratchpads.

<ul class="post-list">
{% for note in site.notes %}
  <li>
    <h3><a href="{{ note.url | relative_url }}">{{ note.title }}</a></h3>
    {% if note.summary %}<p>{{ note.summary }}</p>{% endif %}
  </li>
{% endfor %}
</ul>

{% if site.notes.size == 0 %}_No notes published yet._{% endif %}
