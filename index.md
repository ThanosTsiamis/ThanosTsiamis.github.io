---
layout: default
title: Home
---

# Welcome
to my personal website

## Curious by nature
## Happy by choice!

<div class="ticker" aria-hidden="true">
  <div class="ticker-track">
    <span>+++ Welcome to my homepage +++ Sign the guestbook before you leave +++ Now with 100% more Minesweeper +++ Best viewed at 800x600 +++ </span><span>+++ Welcome to my homepage +++ Sign the guestbook before you leave +++ Now with 100% more Minesweeper +++ Best viewed at 800x600 +++ </span>
  </div>
</div>

<div class="panel">
  <div class="hero-profile">
    <img src="{{ '/assets/profile.jpg' | relative_url }}" alt="Portrait of Thanos Tsiamis" class="profile-photo" width="680" height="1010" fetchpriority="high" decoding="async">
    <div>
      <p>
        My name is Thanos, a software engineer with broad interests across
        software, data, and machine learning.
      </p>
      <p>
        <a href="{{ '/about/' | relative_url }}">More About Me</a>
      </p>
    </div>
  </div>
</div>

<div class="panel">
  <h2>Quick Links</h2>
  <ul>
    {% for item in site.data.navigation %}
    {% unless item.label == "Home" %}
    <li><a href="{{ item.url | relative_url }}">{{ item.label }}</a></li>
    {% endunless %}
    {% endfor %}
  </ul>
</div>
