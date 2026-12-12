# Mintfly Windstream Email Help Website

A GitHub Pages-ready Jekyll website containing 300 long-form articles, exactly three article categories, a dedicated information-provider page, a separate disclaimer page, search, metadata, and the Microsoft site-verification meta tag.

## Contents

- `articles/` — 300 individual Markdown articles (100 per category).
- `categories/` — exactly three category landing pages:
  - Email Login
  - Webmail Login
  - Troubleshooting
- `index.md` — homepage with category navigation and article search.
- `independent-information-provider.md` — the dedicated information-provider page.
- `disclaimer.md` — separate disclaimer page.
- `articles.csv` — titles, descriptions, categories, URLs, and verified word counts.
- `search-index.json` — client-side search data.
- `sitemap.xml` and `robots.txt` — search-engine discovery files.
- `_includes/head.html` — shared HTML head and Microsoft verification tag.

## Article requirements implemented

- 300 article pages based on the supplied title list.
- 100 articles in each of the three categories.
- Every article body is at least 1,000 words (exact counts are in `articles.csv`).
- Article titles do not contain added serial numbers.
- Article descriptions are SEO-oriented and do not contain the prohibited term.
- The information-provider and disclaimer content are kept on their own pages, not repeated in article bodies.
- The Microsoft verification meta tag is included in the shared page head.

## Publish on GitHub Pages

1. Create a new public GitHub repository, for example `mintfly-windstream-help`.
2. Extract this ZIP file and upload the **contents** of this folder to the repository root (not the outer folder itself).
3. Open `_config.yml` and replace `https://YOUR-GITHUB-USERNAME.github.io` with your actual GitHub Pages site URL. For a project site, use `https://YOUR-GITHUB-USERNAME.github.io/REPOSITORY-NAME` as `url` plus `baseurl: "/REPOSITORY-NAME"`.
4. Update the absolute URLs in `sitemap.xml` and `robots.txt` to match the final deployed domain.
5. In GitHub, open **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
6. Wait for the Pages deployment to finish. Open the published site and test the homepage, all three categories, search, and several article pages.
7. Add the published site to Bing Webmaster Tools and request verification. The verification meta tag is already present; verification must still be completed in the webmaster dashboard.

## Local preview

Install Ruby and Bundler, then run:

```bash
gem install bundler jekyll
jekyll serve
```

Open `http://127.0.0.1:4000`.

## Important configuration note

The provided Microsoft meta tag is placed in the shared `<head>` include, so it is emitted on every generated page. Do not put the tag in a JSON file. It belongs in the HTML document head.

## Editorial and safety note

This is an informational resource, not the provider's account system. Readers should use the provider's current official site for account-specific recovery and support. Never ask readers to provide passwords or one-time verification codes.
