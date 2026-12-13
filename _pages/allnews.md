---
title: "News"
layout: textlay
excerpt: "VMD Lab at University of Tokyo."
sitemap: false
permalink: /allnews.html
---

# News

{% for article in site.data.news %}
  {% assign headlines = article.headline | split: '\n' %}
  {% for line in headlines %}
    {% if line.strip != '' %}
<b>{{ article.date }}</b> <br>
{{ line | markdownify}} <br>
    {% endif %}
  {% endfor %}
{% endfor %}
