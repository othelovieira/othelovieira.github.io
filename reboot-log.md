---
layout: page
title: Reboot Log
permalink: /reboot-log/
---

{% assign logs = site.rebootlog | sort: "date" | reverse %}
{% assign months = logs | group_by_exp: "log", "log.date | date: '%Y-%m'" %}

<details>
  <summary><strong>📅 Browse Monthly Archive</strong></summary>

  <ul>
  {% for month in months %}
    <li>
      <a href="#{{ month.name }}">
        {{ month.items.first.date | date: "%B %Y" }}
      </a>
    </li>
  {% endfor %}
  </ul>

</details>

---

{% for month in months %}

<h2 id="{{ month.name }}">{{ month.items.first.date | date: "%B %Y" }}</h2>

{% for log in month.items %}

### {{ log.date | date: "%A, %d %B %Y" }}

{{ log.content }}

---

{% endfor %}

{% endfor %}
