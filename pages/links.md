---
layout: default
title: Cool Links
permalink: /links/
description: "Cool links from Thanos Tsiamis' retro homepage: his GitHub, LinkedIn, FIONA paper and era-approved surf stops."
---

# Links

<div class="panel">
  <p>
    The traditional blogroll: places worth surfing to, in roughly
    decreasing order of self-promotion. Link exchanges welcome —
    sign the <a href="{{ '/guestbook/' | relative_url }}">guestbook</a>
    and make yourself known.
  </p>
</div>

{% for group in site.data.links.groups %}
<div class="panel">
  <h2>{{ group.title }}</h2>
  <ul class="link-list">
    {% for link in group.links %}
    <li class="link-entry">
      <strong><a href="{{ link.url }}" target="_blank" rel="noopener noreferrer">{{ link.title }}</a></strong>
      — {{ link.description }}
    </li>
    {% endfor %}
  </ul>
</div>
{% endfor %}
