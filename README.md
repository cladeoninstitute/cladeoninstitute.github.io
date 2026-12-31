# Cladeon Institute website

Source for the Cladeon Institute website, built with [Jekyll](https://jekyllrb.com/) and hosted on [GitHub Pages](https://docs.github.com/en/pages).

## Publish it

1. Create the GitHub organization (`cladeoninstitute`) from your personal account. Add a second owner.
2. In the org, create a **public** repository named exactly `cladeoninstitute.github.io`.
3. Upload these files to the repository (or `git push` them).
4. In the repo, open **Settings → Pages**, set the source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
5. The site appears at `https://cladeoninstitute.github.io` within a few minutes.

Reference: [Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

## Fill in the placeholders

Search the repo for `TODO`. The main ones are in `_config.yml`:

| Setting | What to put |
|---|---|
| `ein` | Cladeon's EIN |
| `email` | Contact email |
| `github_org` | The org's GitHub handle |
| `givebutter_library` | The library `<script>` tag Givebutter gives you |
| `givebutter_widget_id` | Widget ID from Givebutter → campaign → Sharing → Widgets |
| `givebutter_campaign_url` | Fallback link to the campaign page |

Givebutter widget docs: <https://docs.givebutter.com/widgets/getting-started>

## Edit content

| To change | Edit |
|---|---|
| People | `_data/people.yml` (photos go in `assets/img/people/`). The People page is currently hidden: set `published: true` in `people.html` and uncomment its menu item in `_config.yml` to show it |
| Research projects | `_data/projects.yml` (`featured: true` shows on home page) |
| Page text | `about.md`, `research.md`, `funding.md`, `support.md`, `transparency.md`, `contact.md`, `privacy.md` |
| Home page | `index.html` |
| News | add `_posts/YYYY-MM-DD-title.md` |
| Menu | `nav:` in `_config.yml` |
| Colors and fonts | top of `assets/css/main.css` (fonts are self-hosted in `assets/fonts/`; keep the license files) |
| Phone layout | the `@media (max-width: 40rem)` block at the bottom of `assets/css/main.css` |
| Logo | replace `assets/img/logo-mark.svg` and `favicon.svg` (keep the file names) |
| Public documents | put PDFs in `assets/docs/` and link them in `transparency.md` |

## Custom domain (later)

Register the domain in Cladeon's name, then follow [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site). Set `url` in `_config.yml` to the new address.

## Preview locally (optional)

Following [Testing your GitHub Pages site locally with Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll):


```sh
bundle install
bundle exec jekyll serve
# open http://localhost:4000
```

## Sources

Layout and configuration follow the Jekyll docs (<https://jekyllrb.com/docs/>) and GitHub's Pages + Jekyll docs. The plugins used (`jekyll-seo-tag`, `jekyll-feed`) are both supported by GitHub Pages. No third-party theme is used; styles are plain CSS in `assets/css/main.css`.
