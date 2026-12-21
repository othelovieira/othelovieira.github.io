---
layout: page
title: Reboot Log
permalink: /reboot-log/
---

<h2 id="top">Monthly Archive</h2>

{% assign logs = site.rebootlog | sort: "date" | reverse %}
{% assign months = logs | group_by_exp: "log", "log.date | date: '%Y-%m'" %}

{% for month in months %}
- [{{ month.items.first.date | date: "%B %Y" }}](#{{ month.name }})
{% endfor %}

---

{% for month in months %}

<h2 id="{{ month.name }}">{{ month.items.first.date | date: "%B %Y" }}</h2>

{% for log in month.items %}

### {{ log.date | date: "%A, %d %B %Y" }}

{{ log.content }}

---

{% endfor %}

<p><a href="#top">↑ Back to Top</a></p>

{% endfor %}
