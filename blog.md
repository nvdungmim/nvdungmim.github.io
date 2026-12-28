---
layout: default
title: Blog
permalink: /blog/
---

<style>
  .post-list {
    list-style: none;
    margin: 0;
    padding: 4.5rem 0 0;
  }
  .post-list li {
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    gap: .4rem 1.5rem;
    padding: 1.25rem 0;
    border-bottom: 1px solid #899ab54d;
  }
  .post-list a {
    font-size: clamp(1.375rem, 2.2vw, 1.625rem);
    line-height: 1.25;
    font-weight: 600;
    color: #236b91;
    overflow-wrap: anywhere;
  }
  .post-list a:hover, .post-list a:focus-visible {
    text-decoration: underline;
    text-underline-offset: .16em;
  }
  .post-list time {
    margin-left: auto;
    font-size: 1.125rem;
    white-space: nowrap;
  }
  @media (max-width: 760px) {
    .post-list li { flex-direction: column; }
    .post-list time { margin-left: 0; }
  }
</style>

<ul class="post-list">
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
      <time datetime="{{ post.date | date: '%Y-%m-%d' }}">{{ post.date | date: "%B %d, %Y" }}</time>
    </li>
  {% endfor %}
</ul>
