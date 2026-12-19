# balagev.eu

Source of [balagev.eu](https://balagev.eu), the technical blog of **Balazs Vizi** about
Microsoft Purview, Security Copilot, Azure Policy and cloud security.

The site is built with [Jekyll](https://jekyllrb.com/) and the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy)
theme, and deployed to GitHub Pages by GitHub Actions on every push to `main`.

## Series

| Series | Demo code |
|---|---|
| AI-Ready Data Security: Purview meets Security Copilot | [purview-ai-sandbox-demo](https://github.com/balagev/purview-ai-sandbox-demo) |

## Repository layout

```text
_posts/      published articles (YYYY-MM-DD-title.md)
_tabs/       About, Archives, Categories, Tags pages
_data/       sidebar contact links
assets/img/  images, one folder per series
_config.yml  site settings (title, URL, author, social links)
```

## Writing a new post

1. Create `_posts/YYYY-MM-DD-short-title.md` with front matter:

   ```yaml
   ---
   title: "Post title"
   description: "One or two sentences for search engines and social previews."
   date: 2027-01-15 09:00:00 +0100
   categories: [Data Security, AI-Ready Data Security]
   tags: [microsoft purview, security copilot]
   image:
     path: /assets/img/posts/<series>/cover.webp
     alt: "Cover image description"
   ---
   ```

2. Push to `main`. The *Build and Deploy* workflow builds and publishes the site in about two minutes.

Posts with a date in the future are not published until that date has passed and the site is rebuilt.

## Running locally (optional)

Requires Ruby 3.x and Bundler.

```bash
bundle install
bundle exec jekyll serve
```

Then open <http://127.0.0.1:4000>.

## Custom domain

The site uses the custom domain `balagev.eu`:

- DNS (apex): `A` records 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
  and `AAAA` records 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
- DNS: a `CNAME` record `www` → `balagev.github.io` (GitHub redirects www to the apex)
- GitHub: **Settings → Pages → Custom domain** = `balagev.eu`, with **Enforce HTTPS** turned on

## License

- **Site code and theme files**: MIT License, see [LICENSE](LICENSE).
- **Article text and images** in `_posts/` and `assets/img/`: © Balazs Vizi, licensed under
  [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
  You may share and adapt them with attribution and a link to the original article.

Microsoft, Microsoft Purview, Security Copilot and Azure are trademarks of the Microsoft group of companies.
This is a personal blog and is not affiliated with or endorsed by Microsoft or my employer.
