# Broken Link Checker & SEO Audit: HTTP Crawl, Track Changes

Crawls a website over plain HTTP (no JavaScript) and returns one record per page: broken, redirecting and unverified links, resources, redirect chains, on-page SEO issues and a 0-100 score. With trackChanges, shows new and fixed broken links and issues since the last run. Input: start URLs.

**▶ Run it on Apify Store: https://apify.com/far003/broken-link-seo-site-audit**

> This repository hosts documentation and examples; the Actor runs on the Apify platform.

## What it does

- Crawls a website over plain HTTP and returns one record per page: every link and resource on it verified, the redirect chains, the on-page SEO problems, and a 0-100 score with a letter grade.
- Three verdicts, not two: a link is "broken" only when that is certain; targets that refuse bots (401, 403, 429, 503, timeouts) are reported as "unverified" and do not lower the score as broken links.
- Checks links and resources (including mixed content), redirect chains, title / meta description / H1 / canonical / `lang` / viewport / image `alt`, indexing signals, duplicate titles and descriptions, robots.txt and sitemaps.
- If you schedule it, it reports what changed since the last run.
- Polite by design: obeys `robots.txt` (including `Crawl-delay`), identifies itself as `BrokenLinkAuditBot`, no browser, no cookies, no login.

## Who it is for

- SEO specialists and agencies auditing client sites.
- Site owners who want a scheduled check for broken links and regressions.
- Developers who need a crawl result as JSON.

## Example input

```json
{
  "startUrls": ["https://example.com/"],
  "maxPagesPerSite": 200
}
```

## Example output

One record per page (real run):

<details><summary>Show the record</summary>

```json
{
  "url": "http://info.cern.ch/hypertext/WWW/TheProject.html",
  "finalUrl": "http://info.cern.ch/hypertext/WWW/TheProject.html",
  "site": "info.cern.ch",
  "discoveredVia": "start",
  "depth": 0,
  "statusCode": 200,
  "redirectHops": 0,
  "responseTimeMs": 133,
  "score": 72,
  "grade": "C",
  "issueCodes": [
    "BROKEN_INTERNAL_LINK",
    "META_DESCRIPTION_MISSING",
    "VIEWPORT_MISSING",
    "LANG_MISSING",
    "CANONICAL_MISSING"
  ],
  "title": "The World Wide Web project",
  "titleLength": 26,
  "h1": "World Wide Web",
  "h1Count": 1,
  "wordCount": 169,
  "canonical": null,
  "indexable": true,
  "linksTotal": 23,
  "internalLinks": 23,
  "externalLinks": 0,
  "resourceLinks": 0,
  "linksChecked": 23,
  "brokenLinksCount": 1,
  "brokenLinks": [
    {
      "url": "http://info.cern.ch/hypertext/WWW/Administration/Mailing/Overview.html",
      "type": "link",
      "internal": true,
      "status": 404,
      "reason": "HTTP 404",
      "anchorText": "Mailing lists",
      "occurrences": 1,
      "finalUrl": null
    }
  ],
  "redirectedLinksCount": 0,
  "unverifiedLinksCount": 0,
  "skippedLinksCount": 0,
  "changeStatus": null,
  "coverageComplete": true,
  "issues": [
    {
      "code": "BROKEN_INTERNAL_LINK",
      "severity": "high",
      "area": "links",
      "message": "1 link to this site is broken.",
      "count": 1
    }
  ]
}
```

</details>

## Use it from code

Set your token in the `APIFY_TOKEN` environment variable.

**Node.js** ([`apify-client`](https://docs.apify.com/api/client/js/))

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('far003/broken-link-seo-site-audit').call({
    "startUrls": [
        "https://example.com/"
    ],
    "maxPagesPerSite": 200
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**Python** ([`apify-client`](https://docs.apify.com/api/client/python/))

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("far003/broken-link-seo-site-audit").call(run_input={
    "startUrls": ["https://example.com/"],
    "maxPagesPerSite": 200
})
items = client.dataset(run["defaultDatasetId"]).list_items().items
print(items)
```

## Pricing

Pay per event, no subscription. The current price, and what is free, is on the [Apify Store page](https://apify.com/far003/broken-link-seo-site-audit).

## Data source & licence

The Actor reads the pages of the site you give it, and the targets of the links found there, with plain HTTP requests. It reads and obeys `robots.txt` (RFC 9309), sends at most 2 requests per second to the audited site (configurable 1-5) and at most 1 per second to any other host. It does not get around bot walls: blocked targets are reported as unverified. Audit sites you own or are allowed to crawl.

## Support

Open an issue in this repository or use the Issues tab on the Store page.

## Licence

The documentation and examples in this repository are released under the MIT licence (see `LICENSE`). The Actor itself is proprietary and runs on the Apify platform.
