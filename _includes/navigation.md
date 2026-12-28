<nav class="topnav" aria-label="Main">
  {% if site.affiliation_logo and site.affiliation_logo != empty %}
    <a href="{{ site.affiliation_link }}"><img width="120" src="{{ site.affiliation_logo }}" alt="{{ site.affiliation | escape }}"></a>
  {% endif %}
  <button type="button" class="menu-toggle" aria-label="Menu" aria-controls="myLinks" aria-expanded="false"
          onclick="this.setAttribute('aria-expanded', this.getAttribute('aria-expanded') !== 'true')">
    <svg width="24" height="24" viewBox="0 0 24 24" aria-hidden="true">
      <path d="M3 6h18M3 12h18M3 18h18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
    </svg>
  </button>
  <div id="myLinks">
    {% assign path_parts = page.url | split: '/' %}
    {% for link in site.data.navigation.main %}
      {% assign current = nil %}
      {% if link.url == page.url or link.url == '/' and page.layout == 'homepage' %}
        {% assign current = 'page' %}
      {% elsif link.url == '/blog/index.html' and path_parts[1] == 'blog' %}
        {% assign current = 'location' %}
        {% if page.url == '/blog/' %}{% assign current = 'page' %}{% endif %}
      {% endif %}
      <a class="normal{% if link.right %} right{% endif %}" href="{{ link.url }}{% if link.url == '/blog/index.html' %}?v=nav2{% endif %}"{% if current %} aria-current="{{ current }}"{% endif %}><span>{{ link.title }}</span></a>
    {% endfor %}
  </div>
</nav>
