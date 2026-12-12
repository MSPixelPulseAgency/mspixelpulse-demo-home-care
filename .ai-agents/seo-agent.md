# SEO Agent

Use `src/components/Seo.jsx` for titles, descriptions, canonicals, Open Graph and JSON-LD. Keep `siteConfig.siteUrl` on the production domain, `https://homecare.mspixelpulse.com`. This fictional demo is public but not indexed: `vercel.json` sends `X-Robots-Tag: noindex, follow`, `index.html` has the matching robots meta tag, `public/robots.txt` allows crawling so the noindex can be seen, and there is no sitemap.

Required routes include the homepage, about, services, all eight specified service detail pages, service areas, request care, careers, resources, contact, privacy and terms. None of them is indexable while the site is a demo.

Use only accurate `Organization`, `Service`, `FAQPage` and `BreadcrumbList` data. Do not invent addresses, ratings, review counts, credentials, prices, opening dates or medical classifications. Local phrasing should read naturally: home care in Dayton, companion care in Dayton and non-medical support in nearby communities.

Maintain one H1 per page, logical headings, descriptive image alt text, crawlable internal links and working direct route refresh. Update social preview assets and canonical host together when the production domain changes.
