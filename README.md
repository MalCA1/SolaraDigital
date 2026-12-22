# Goodfolk Digital

A responsive marketing website for a digital studio building mobile-friendly websites for sports clubs, tradies, and small local businesses.

## Run locally

Open `index.html` in a browser. The site uses plain HTML, CSS, and JavaScript and does not require a build step or package installation.

The contact buttons use a placeholder `hello@goodfolk.example` address. Replace it with the organisation's real contact email before using the contact links.

## Search engine basics

The page includes a descriptive title and meta description, canonical URL, social-sharing metadata, structured organization and service data, semantic service content, and a short FAQ. `robots.txt` and `sitemap.xml` are published with the site. If you connect a custom domain, update the canonical URL, structured data URL, Open Graph URL, and sitemap URL to use that domain. Submit the live sitemap in Google Search Console and Bing Webmaster Tools; search placement is not guaranteed by page markup alone.

## Deploy

The GitHub Actions workflow in `.github/workflows/pages.yml` publishes the site to the `gh-pages` branch when changes are pushed to `main` or the current setup branch. It can also be started manually from the Actions tab. The HTML, CSS, JavaScript, robots policy, and sitemap are published.
