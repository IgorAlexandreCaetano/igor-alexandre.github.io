---
layout: default
title: Blog
permalink: /blog/
---

<div class="masthead">
  <div>
    <h1>{{ site.title | escape | replace: ' Times', ' <em>Times</em>' }}</h1>
    <p>{{ site.description | escape }}</p>
  </div>
  <img src="{{ '/assets/torus.svg' | relative_url }}" alt="" width="440" height="320">
</div>
<section id="notes" aria-labelledby="latest">
  <h2 id="latest">All posts</h2>
  {% include posts.html limit=site.posts.size %}
</section>
