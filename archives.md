---
layout: default
title: 아카이브
permalink: /archives/
---

# 아카이브

{% for post in site.posts %}
  {% assign year = post.date | date: "%Y" %}
  {% if forloop.first or year != prev_year %}
    {% unless forloop.first %}</ul>{% endunless %}
<h2>{{ year }}</h2>
<ul>
  {% endif %}
  <li>
    <span class="post-date">{{ post.date | date: "%m-%d" }}</span>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </li>
  {% assign prev_year = year %}
{% endfor %}
{% if site.posts.size > 0 %}</ul>{% endif %}

<style>
  .post-date {
    color: #6b7280;
    margin-right: 0.5rem;
    font-family: monospace;
  }
</style>
