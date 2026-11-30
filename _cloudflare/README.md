# Portfolio edge rules

The portfolio is served by GitHub Pages behind the `amurut.com` Cloudflare zone. These JSON files are Cloudflare Rulesets API payloads. GitHub Pages does not apply them.

- `portfolio-redirects.json` defines permanent redirects for four verified `index.html` aliases. It preserves the query string and sends visitors directly to the HTTPS apex.
- `portfolio-indexing-headers.json` sets `X-Robots-Tag: noindex` on the TradeLearner and Startup CEO app entry points, downloadable resumes, utility files and bot API responses. The portfolio and SkyRouter are eligible for indexing.

Apply each payload to its zone phase. Create the phase entry point if absent. If a phase already has rules, append the rules to the existing entry point and retain its other rules and their order. The two app subdomains use their own Pages build files for indexing and missing routes. The bot Worker keeps its existing route.

After deployment, check the homepage and sitemap for HTTP 200, the explicit file aliases for HTTP 301 with the expected `Location` headers, and an invented path for HTTP 404. Verify `X-Robots-Tag` on a resume and on `/bot-api/health`. Verify the header is absent from the homepage.

See [Cloudflare redirect rules](https://developers.cloudflare.com/rules/url-forwarding/single-redirects/create-api/) and [response header rules](https://developers.cloudflare.com/rules/transform/response-header-modification/create-api/).
