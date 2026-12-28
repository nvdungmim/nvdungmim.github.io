# Nguyễn Văn Dũng

Source code for my [personal website](https://nvdungmim.github.io/) and [mathematics blog](https://nvdungmim.github.io/blog/index.html), built with [Jekyll](https://jekyllrb.com/) and hosted on [GitHub Pages](https://pages.github.com/).

## Local development

Install [Ruby](https://www.ruby-lang.org/en/) and [Bundler](https://bundler.io/), then run the following commands.

```bash
git clone --branch dev https://github.com/nvdungmim/nvdungmim.github.io.git
cd nvdungmim.github.io
bundle install
bundle exec jekyll serve
```

Preview the site at [localhost:4000](http://localhost:4000/). Restart Jekyll after editing [`_config.yml`](_config.yml).

## Updating the site

- **Homepage** — Edit [the introduction](index.md), [news](_includes/news.md) or [contact details](_includes/contact.md).
- **Blog** — Add a Markdown file named `YYYY-MM-DD-title.md` to [`_posts/`](_posts/). The [blog index](blog.md) lists published posts automatically.
- **Navigation and layout** — Edit [the menu](_data/navigation.yml) or the [page templates](_layouts/).

Preview changes on `dev`, then merge into `main` to publish. Check the [GitHub Actions runs](https://github.com/nvdungmim/nvdungmim.github.io/actions) for deployment status.

## Acknowledgements

This site is based on [Yaoyao Liu’s personal website](https://github.com/yaoyao-liu/yaoyao-liu.github.io) and his [Minimal Light theme](https://github.com/yaoyao-liu/minimal-light). The original template also credits [pages-themes/minimal](https://github.com/pages-themes/minimal), [orderedlist/minimal](https://github.com/orderedlist/minimal), [al-folio](https://github.com/alshedivat/al-folio) and [AcadHomepage](https://github.com/RayeRen/acad-homepage.github.io).

## License

See [CC0 1.0 Universal](LICENSE). Third-party materials remain subject to their respective terms.
