# Francesco Arezzo

My personal website, with my education, selected projects, experience and CV.

I study Mathematical and Computing Sciences for Artificial Intelligence at Bocconi University. I enjoy exploring the mathematics behind machine learning, building models from data and understanding what their predictions mean.

Website: [www.francescoarezzo.com](https://www.francescoarezzo.com/)

The site uses HTML, CSS and a small amount of JavaScript. It has a responsive layout, expandable project descriptions and a downloadable CV, with no external libraries or compilation step.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Homepage, styles, interactions and search metadata |
| `assets/` | CV, favicons and social preview image |
| `404.html` | Custom page for missing URLs |
| `robots.txt` | Crawler access rules and sitemap location |
| `sitemap.xml` | Canonical homepage URL and modification date |
| `netlify.toml` | Static publishing settings for Netlify |
| `googleebc33f76fb020f6b.html` | Google Search Console ownership verification |

## Local preview

From the repository folder, run:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. On Windows, `py -m http.server 8000` can also be used.

## Hosting

The website is hosted on Netlify, which deploys from the `main` branch of this GitHub repository. The publish directory is the repository root (`.`). The files are ready to serve without a build command.

The custom domain and its primary hostname are managed in Netlify. GitHub Pages is not used.

## Updates

Page content, styles and interactions are in `index.html`. The downloadable CV is `assets/Francesco_Arezzo_CV.pdf`. Its filename stays the same when the document is updated.

The canonical URL, social metadata, structured data, sitemap and crawler file use `https://www.francescoarezzo.com/` consistently. The profile's `dateModified` value uses an ISO 8601 timestamp with a timezone; it should reflect an actual edit rather than changing on every deployment. The sitemap's `lastmod` should also reflect a real page update.

Keep the Google verification file in place so Search Console can continue to confirm ownership. After a significant update, the homepage can be submitted for recrawling in Search Console. Search results and favicons may take time to refresh.
