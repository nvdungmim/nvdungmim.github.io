---
layout: default
title: Blog
permalink: /blog/
---

<style>
  .wrapper { width: min(92%, 1080px); }
  .wrapper > section {
    max-width: none;
    padding-top: 96px;
    border: 0;
  }
  .blog-index {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 260px;
    gap: 5vw;
    align-items: start;
  }
  .blog-index h2 { font-size: 22px; margin: 0 0 23px; }
  .blog-index h2::after {
    content: "";
    display: block;
    width: 58px;
    height: 3px;
    margin-top: 9px;
    border-radius: 2px;
    background: linear-gradient(90deg, #ffb125, #f36b00);
  }
  #blogs-title::after { width: 90px; }
  .posts article + article { margin-top: 36px; }
  .posts h3 { font-size: clamp(24px, 2.25vw, 30px); line-height: 1.15; margin: 0 0 7px; }
  .posts a { color: #173555; font-weight: 600; overflow-wrap: anywhere; }
  .posts a:hover, .posts a:focus-visible { color: #236b91; text-decoration: underline; text-underline-offset: 4px; }
  .posts time { color: #667385; font-size: 16px; }
  .posts p { font-size: 18px; line-height: 1.5; margin: 12px 0 0; max-width: 56ch; }
  .recommended-blogs { padding: 0 0 6px 20px; border-left: 1px solid #dce1e6; }
  .recommended-blogs li { display: flex; align-items: baseline; gap: 11px; }
  .recommended-blogs .ref-index { color: #344964; font-size: 16px; }
  .recommended-blogs ul { list-style: none; padding: 0; margin: 0; }
  .recommended-blogs li + li { margin-top: 15px; }
  .recommended-blogs a { color: #13294b; font-size: 17px; line-height: 1.25; font-weight: 600; }
  .recommended-blogs a:hover, .recommended-blogs a:focus-visible { text-decoration: underline; }
  .recommended-blogs .topic {
    display: block;
    margin-top: 1px;
    font-size: 15px;
    font-style: italic;
    font-weight: 400;
    line-height: 1.34;
    color: #26736f;
  }
  @media (max-width: 960px) {
    .wrapper > section { padding-top: 78px; }
    .blog-index { grid-template-columns: minmax(0, 1fr); gap: 40px; }
    .recommended-blogs { padding: 0; border: 0; }
  }
  @media (max-width: 650px) {
    .posts p { font-size: 17px; }
  }
</style>

<div class="blog-index">
  <div class="posts">
    <h2>Posts</h2>
    {% for post in site.posts %}
    <article>
      <h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
      <time datetime="{{ post.date | date: '%Y-%m-%d' }}">{{ post.date | date: "%B %d, %Y" }}</time>
      {% if post.summary %}<p>{{ post.summary | escape }}</p>{% endif %}
    </article>
    {% endfor %}
  </div>
  <aside class="recommended-blogs" aria-labelledby="blogs-title">
    <h2 id="blogs-title">Recommended Blogs</h2>
    <ul>
      {% for blog in site.data.blogs %}
      <li>
        <span class="ref-index">[{{ forloop.index }}]</span>
        <div>
          <a href="{{ blog.url | escape }}" target="_blank" rel="noopener noreferrer">{{ blog.name | escape }}</a>
          <span class="topic">{{ blog.topics | escape }}.</span>
        </div>
      </li>
      {% endfor %}
    </ul>
  </aside>
</div>
