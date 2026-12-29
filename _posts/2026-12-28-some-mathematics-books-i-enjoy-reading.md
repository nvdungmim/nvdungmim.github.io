---
layout: default
summary: "I thought I’d start this blog with two mathematics books I enjoy reading. I’ll add to this list as I discover more books along the way."
title: Some Mathematics Books I Enjoy Reading
date: 2026-12-28 06:00:00 +0000
permalink: /blog/mathematics-books.html
---

<style>
.reading { padding-top: 66px; }
.reading h1 { font-size: clamp(1.8rem,4vw,2.25rem); line-height: 1.13; margin: 0 0 .35em; }
.reading time, .reading .author { color: inherit; font-style: italic; }
.reading .intro { margin: 1.4em 0 1.8em; }
.reading .book { display: grid; grid-template-columns: 132px minmax(0,1fr); gap: 32px; padding: 30px 0; border-top: 1px solid #899ab54d; }
.reading .book h2 { font-size: 1.4rem; line-height: 1.17; margin: 0 0 5px; }
.reading .book p:last-child { margin-bottom: 0; }
.reading .cover { display:block; width:100%; height:auto; box-shadow: 1px 4px 10px #13294b29; }
.reading .kreyszig { overflow:hidden; aspect-ratio: 141/212; box-shadow: 1px 4px 10px #13294b29; align-self:start; }
.reading .kreyszig img { width:181.56%; max-width:none; margin:-15.6% 0 0 -40.43%; box-shadow:none; }
@media (max-width: 600px) {
  .reading .book { grid-template-columns: 80px minmax(0,1fr); gap: 18px 16px; align-items:center; padding:24px 0; }
  .reading .book h2 { font-size:1.17rem; }
  .reading .author { margin:0; }
  .reading .prose { display:contents; }
  .reading .prose > p { grid-column:1/-1; margin:0; }
}
</style>

<article class="reading">
  <h1>{{ page.title }}</h1>
  <time datetime="2026-12-28">December 28, 2026</time>
  <p class="intro">I thought I’d start this blog with two mathematics books I enjoy reading. I’ll add to this list as I discover more books along the way.</p>

  <div class="book">
    <div><img class="cover" src="/assets/books/dummit-foote.png" alt="Abstract Algebra, third edition"></div>
    <div class="prose">
      <div>
        <h2>Abstract Algebra</h2>
        <p class="author">David S. Dummit and Richard M. Foote</p>
      </div>
      <p>One of my favourite things about algebra is how the same structure turns up in unexpected places. The symmetries of a square and the permutations of the roots of a polynomial seem like very different things to study. Both give us a reason to care about groups.</p>
      <p>I particularly like the examples and exercises in Dummit and Foote. In the chapters on Galois theory, a question about solving an equation by radicals becomes a question about the structure of a group. That connection still strikes me as beautiful.</p>
    </div>
  </div>

  <div class="book">
    <div class="kreyszig"><img class="cover" src="/assets/books/kreyszig.png" alt="Introductory Functional Analysis with Applications, Wiley Classics Library"></div>
    <div class="prose">
      <div>
        <h2>Introductory Functional Analysis with Applications</h2>
        <p class="author">Erwin Kreyszig</p>
      </div>
      <p>Functional analysis is one of my favourite areas of mathematics. What I love about it is that I can draw a picture in the plane and use it to think about a space of functions.</p>
      <p>Take the familiar problem of finding the point on a line closest to a given point. Drop a perpendicular, and there it is. In a Hilbert space, the same idea lets us find the best approximation to a function from a closed linear subspace. I like the way Kreyszig develops the theory while keeping that geometric intuition in sight.</p>
    </div>
  </div>

  <p><em>To be continued…</em></p>
  <a href="/blog/index.html">← Back to My Blog</a>
</article>
