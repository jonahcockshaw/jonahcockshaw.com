# jonahcockshaw.com

Jonah Cockshaw's personal site: plain HTML and CSS, no build step. GitHub Pages publishes the `master` branch to jonahcockshaw.com.

## Pages

| File | URL |
| --- | --- |
| `index.html` | / |
| `videos.html` | /videos |
| `tools.html` | /tools |
| `privacy.html` | /privacy |
| `affiliate-disclosure.html` | /affiliate-disclosure |
| `404.html` | any missing page |

Shared styles are in `styles.css`. `CNAME` tells GitHub Pages which domain to serve; `.nojekyll` stops it processing the files.

## Making a change

Edit a file and commit it to `master`. GitHub Pages republishes within a minute or two.

## Search and AI

- The home page carries `Person` structured data (JSON-LD) in its `<head>`. Keep it in step with the bio on the page and on your profiles.
- `robots.txt` allows all crawlers, including AI crawlers.
- `sitemap.xml` lists every page; add new pages to it.
