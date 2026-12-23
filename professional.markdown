---
layout: page
title:  "Pro"
permalink: /professional
---

<head>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Micro+5&display=swap" rel="stylesheet">
<link rel="stylesheet" href="{{ '/css/custom.css' | relative_url }}">
<link rel="icon" type="image/x-icon" href="{{'assets/ppassciiart.png' | relative_url}}">

</head>

<h1 class="secondarytitle">All about my projects in my job</h1>

<div class="card-grid">
{% for doc in site.professional %}
  <a class="card" href="{{ doc.url }}">
    <h3 class="card-title">{{ doc.title }}</h3>
    {% if doc.description %}
      <p class="card-desc">{{ doc.description }}</p>
    {% endif %}
    {% if doc.date %}
      <span class="card-date">{{ doc.date | date: "%Y" }}</span>
    {% endif %}
  </a>
{% endfor %}
</div>