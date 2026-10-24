---
title: null
permalink: /team/
author_profile: true
---

<div class="team-grid" role="list" aria-label="Group members">
{% for member in site.data.members %}
  <article class="team-card" role="listitem">
    {% if member.photo %}
    {% if member.zoom_photo %}<div class="team-photo-zoom">{% endif %}
    <img class="team-portrait"{% if member.photo_brightness %} style="filter:brightness({{ member.photo_brightness }}) contrast({{ member.photo_contrast }})"{% endif %} src="{{ member.photo | relative_url }}?v=800" alt="{% if member.photo_alt %}{{ member.photo_alt | escape }}{% else %}Fictional cartoon placeholder portrait for {{ member.name | escape }}{% endif %}" width="800" height="800" loading="lazy" decoding="async">
    {% if member.zoom_photo %}</div>{% endif %}
    {% else %}
    <div class="team-portrait" aria-hidden="true"></div>
    {% endif %}
    <h2 class="team-name">{{ member.name | escape }}</h2>
  </article>
{% endfor %}
</div>
