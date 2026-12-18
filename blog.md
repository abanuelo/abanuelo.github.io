---
layout: default
title: Blog
permalink: /blog/
---

# Blog

{% if site.posts.size == 0 %}<p class="muted">Nothing here yet.</p>{% endif %}

{% for post in site.posts %}
{% assign year = post.date | date: '%Y' %}
{% if year != prev_year %}{% unless forloop.first %}</ul>{% endunless %}
## {{ year }}
<ul class="posts">{% assign prev_year = year %}{% endif %}
  <li><time>{{ post.date | date: '%m-%d' }}</time><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% if forloop.last %}</ul>{% endif %}
{% endfor %}
