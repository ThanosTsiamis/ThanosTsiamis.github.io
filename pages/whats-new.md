---
layout: default
title: What's New
permalink: /whats-new/
description: "Recent changes to Thanos Tsiamis' retro Windows 98 personal website."
---

# What's New

<div class="panel">
  <p>
    A completely honest changelog, written by the webmaster. No fake
    "NEW!" stickers — every entry below really happened. Dates are
    when the change was deployed, not when it was dreamed up.
  </p>
</div>

{% for entry in site.data.news.entries %}
<div class="panel">
  <article class="news-entry">
    <p class="news-entry-head">
      <strong>{{ entry.title }}</strong>
      <span class="news-entry-date">{{ entry.date }}</span>
      <span class="new-badge" aria-hidden="true">NEW!</span>
    </p>
    <p>{{ entry.body }}</p>
  </article>
</div>
{% endfor %}
