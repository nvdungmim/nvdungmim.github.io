# Nguyễn Văn Dũng · Personal website

[Home](https://nvdungmim.github.io/) · [My Blog](https://nvdungmim.github.io/blog/index.html) · [Some Mathematics Books I Enjoy Reading](https://nvdungmim.github.io/blog/mathematics-books.html)

This is the source for my personal website at Hanoi University of Science. I use the homepage to share my academic interests, news and contact details. On the blog, I write about mathematics and the books I enjoy reading.

The site is built with [Jekyll](https://jekyllrb.com/) and published through [GitHub Pages](https://pages.github.com/). The homepage has a profile sidebar. The blog uses a single column for both the post list and individual articles.

## Preview locally

Install [Ruby](https://www.ruby-lang.org/en/) and [Bundler](https://bundler.io/), then run the following commands in a terminal.

```bash
git clone https://github.com/nvdungmim/nvdungmim.github.io.git
cd nvdungmim.github.io
git switch dev
bundle install
bundle exec jekyll serve
```

Open [Home](http://localhost:4000/) or [My Blog](http://localhost:4000/blog/index.html). Jekyll writes the generated site to `_site/`. Edit the source files below and restart the server after changing `_config.yml`.

## Where to edit

| Content | Source |
| --- | --- |
| Introduction and CV availability | [index.md](index.md) |
| Profile sidebar and site settings | [Homepage layout](_layouts/homepage.html) and [configuration](_config.yml) |
| News and contact details | [News](_includes/news.md) and [Contact](_includes/contact.md) |
| Navigation links | [Navigation data](_data/navigation.yml) |
| Blog listing and typography | [blog.md](blog.md) |
| Article layout and content | [Default layout](_layouts/default.html) and [posts](_posts/) |
| Reading list and cover images | [Book notes](_posts/2026-12-28-some-mathematics-books-i-enjoy-reading.md) and [covers](assets/books/) |

## Add a blog post

Create a Markdown file in `_posts/` named `YYYY-MM-DD-short-title.md`. For example, the reading list starts with this front matter.

```yaml
---
layout: default
title: Some Mathematics Books I Enjoy Reading
date: 2026-12-28 06:00:00 +0000
permalink: /blog/mathematics-books.html
---
```

Choose a unique title, date and permalink for the new post. Keep the URL at `/blog/short-title.html` so the layout’s relative stylesheet paths resolve correctly. Write the article below the closing `---` and include its heading in the body. The blog index lists published posts automatically.

Preview changes on `dev`, then merge into `main` to publish. Check the [deployment history](https://github.com/nvdungmim/nvdungmim.github.io/actions) after publishing.

## Sources and acknowledgements

This website adapts [Yaoyao Liu’s personal website](https://github.com/yaoyao-liu/yaoyao-liu.github.io) and [Minimal Light](https://github.com/yaoyao-liu/minimal-light). The original template also credits the following projects.

- [pages-themes/minimal](https://github.com/pages-themes/minimal)
- [orderedlist/minimal](https://github.com/orderedlist/minimal)
- [al-folio](https://github.com/alshedivat/al-folio)
- [AcadHomepage](https://github.com/RayeRen/acad-homepage.github.io)

The optional [Google Scholar crawler](google_scholar_crawler/main.py) comes from the template. See [AcadHomepage’s instructions](https://github.com/RayeRen/acad-homepage.github.io) and the [upstream example](https://github.com/yaoyao-liu/yaoyao-liu.github.io/blob/7d16d828a229580815428782fb74d937710eb50e/google_scholar_crawler/main.py#L7). Replace the template author ID before running it.

### Books and cover images

| Book | Publisher | Cover image source |
| --- | --- | --- |
| David S. Dummit and Richard M. Foote, *Abstract Algebra*, 3rd ed. | [Wiley](https://www.wiley.com/en-gb/shop/general-introductory-mathematics/abstract-algebra-3rd-edition-p-9780471433347) | [İthal Kitaplar](https://www.ithalkitaplar.com/abstract-algebra-3rd-edition-david-s.-dummit-richard-m.-foote-8191) |
| Erwin Kreyszig, *Introductory Functional Analysis with Applications* | [Wiley](https://www.wiley.com/en-us/shop/general-introductory-mathematics/introductory-functional-analysis-with-applications-p-9780471504597) | [Kyungmoon (경문사)](https://www.kyungmoon.com/shop/item.php?it_id=1652673219) |

## License

See the repository’s [CC0 1.0 Universal license](LICENSE). Book covers belong to their respective rights holders and are excluded from this dedication.
