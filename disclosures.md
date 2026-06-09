---
layout: page
title: Disclosures
permalink: /disclosures/
---

Responsible disclosure write-ups and advisories. Each entry is published only
after the affected vendor has been notified and a reasonable remediation window
has passed.

<ul class="post-list">
{% for post in site.posts %}
  <li>
    <span class="post-meta">{{ post.date | date: "%Y-%m-%d" }}</span>
    <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
    {% if post.summary %}<p>{{ post.summary }}</p>{% endif %}
  </li>
{% endfor %}
</ul>

{% if site.posts.size == 0 %}_No disclosures published yet._{% endif %}
