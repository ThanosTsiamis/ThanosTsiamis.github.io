---
layout: default
title: Guestbook
permalink: /guestbook/
description: "Sign the guestbook of Thanos Tsiamis' retro Windows 98 personal website."
---

# Guestbook

<div class="ticker" aria-hidden="true">
  <div class="ticker-track">
    <span>+++ Welcome to the guestbook +++ Entries are approved by the webmaster within 3-5 business days +++ No spam, no warez, be nice +++ </span><span>+++ Welcome to the guestbook +++ Entries are approved by the webmaster within 3-5 business days +++ No spam, no warez, be nice +++ </span>
  </div>
</div>

<div class="panel">
  <h2>Sign my guestbook!</h2>
  <p>
    Old-school rules apply: entries are moderated by me (the webmaster)
    and appear here after approval. Tell me where you surfed in from!
  </p>
  <form class="retro-form" action="{{ site.formspree_endpoint }}" method="post">
    <input type="hidden" name="_subject" value="Guestbook entry">
    <input type="hidden" name="_next" value="{{ '/contact/success/' | absolute_url }}">
    <input type="text" name="_gotcha" class="visually-hidden" tabindex="-1" autocomplete="off" aria-hidden="true">
    <div class="field">
      <label class="field-label" for="gb-name">Your name / handle:</label>
      <input id="gb-name" name="name" type="text" maxlength="40" required autocomplete="nickname">
    </div>
    <div class="field">
      <label class="field-label" for="gb-homepage">Homepage (optional):</label>
      <input id="gb-homepage" name="homepage" type="url" placeholder="https://your-geocities-page.example/" autocomplete="url">
    </div>
    <div class="field">
      <label class="field-label" for="gb-message">Your message:</label>
      <textarea id="gb-message" name="message" rows="4" maxlength="500" required></textarea>
    </div>
    <button type="submit" class="retro-btn">Sign guestbook</button>
  </form>
</div>

<div class="panel">
  <h2>Previous entries</h2>
  {% for entry in site.data.guestbook.entries %}
  <article class="guestbook-entry">
    <p class="guestbook-entry-head">
      <strong>{{ entry.name }}</strong>
      <span class="guestbook-entry-date">{{ entry.date }}</span>
      {% if entry.homepage %}<a href="{{ entry.homepage }}" target="_blank" rel="noopener noreferrer">homepage</a>{% endif %}
    </p>
    <p>{{ entry.message }}</p>
  </article>
  {% endfor %}
</div>
