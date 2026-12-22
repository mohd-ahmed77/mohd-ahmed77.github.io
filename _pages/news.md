---
layout: page
title: news
permalink: /news/
nav: true
nav_order: 6
description: Papers, projects, hackathons and certificates, with images and links to the LinkedIn posts.
---

<!-- To add a news item, create a file in _news/ (e.g. _news/2027-01-my-update.md) with:
---
layout: post
date: 2027-01-15 10:00:00+0530
inline: true
related_posts: false
title: "Short title"
image: /assets/img/news/my-image.jpg          (optional; put the image in assets/img/news/)
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:XXXXXXXX/   (optional)
link: https://...                              (optional extra button)
link_text: GitHub                              (optional label for that button)
---
One or two sentences in Markdown.
-->

<div class="news-feed">
  {% assign items = site.news | sort: "date" | reverse %}
  {% for item in items %}
    <article class="news-card">
      {% if item.image %}
        <a class="news-card-img" href="{{ item.image | relative_url }}" target="_blank" rel="noopener">
          <img src="{{ item.image | relative_url }}" alt="{{ item.title | default: 'news image' | escape }}" loading="lazy">
        </a>
      {% endif %}
      <div class="news-card-body">
        <p class="news-card-date">{{ item.date | date: "%b %-d, %Y" }}</p>
        {% if item.title %}<h3 class="news-card-title">{{ item.title }}</h3>{% endif %}
        <div class="news-card-text">{{ item.content }}</div>
        <div class="news-card-links">
          {% if item.linkedin %}
            <a class="news-btn" href="{{ item.linkedin }}" target="_blank" rel="noopener"><i class="fa-brands fa-linkedin"></i> View on LinkedIn</a>
          {% endif %}
          {% if item.link %}
            <a class="news-btn" href="{% if item.link contains '://' %}{{ item.link }}{% else %}{{ item.link | relative_url }}{% endif %}" target="_blank" rel="noopener">{{ item.link_text | default: 'Link' }}</a>
          {% endif %}
        </div>
      </div>
    </article>
  {% endfor %}
</div>

<style>
  .news-feed { display: flex; flex-direction: column; gap: 1.25rem; }
  .news-card { display: flex; gap: 1.25rem; padding: 1rem; border: 1px solid var(--global-divider-color, #ddd); border-radius: 10px; align-items: flex-start; }
  .news-card-img { flex: 0 0 34%; max-width: 34%; }
  .news-card-img img { width: 100%; height: auto; border-radius: 8px; display: block; }
  .news-card-body { flex: 1; min-width: 0; }
  .news-card-date { margin: 0 0 .2rem; font-size: .85rem; color: var(--global-text-color-light, #777); }
  .news-card-title { margin: 0 0 .4rem; font-size: 1.15rem; }
  .news-card-text p { margin-bottom: .5rem; }
  .news-card-links { display: flex; flex-wrap: wrap; gap: .5rem; margin-top: .4rem; }
  .news-btn { display: inline-block; padding: .25rem .7rem; border: 1px solid var(--global-theme-color, #0a66c2); border-radius: 6px; font-size: .85rem; text-decoration: none; }
  .news-btn:hover { background: var(--global-theme-color, #0a66c2); color: #fff !important; }
  @media (max-width: 640px) { .news-card { flex-direction: column; } .news-card-img { max-width: 100%; flex-basis: auto; } }
</style>
