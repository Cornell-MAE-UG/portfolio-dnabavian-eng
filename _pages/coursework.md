---
layout: default
title: Coursework
permalink: /coursework/
---

<div class="gallery-container">
  <div class="project-gallery">
    {% for item in site.coursework %}
      <div class="gallery-item">
        <a href="{{ item.url | relative_url }}">
          <img src="{{ item.image | relative_url }}" alt="{{ item.title }}" />
          <p>{{ item.title }}</p>
        </a>
      </div>
    {% endfor %}
  </div>
</div>