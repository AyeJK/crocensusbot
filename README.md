# CROCensusBot

CROCensusBot is the web crawler for CRO Census, a directory of contract research organizations (CROs) and the lab platforms they run.

## What it does

- Reads public pages on CRO and lab-platform vendor websites: services, platforms, technologies, certifications, locations and news.
- Identifies itself with the user agent `CROCensusBot/0.1 (+https://github.com/AyeJK/crocensusbot)`.
- Obeys robots.txt (user-agent token `crocensusbot`), including `Crawl-delay`.
- Fetches one page at a time per site, at least a few seconds apart, and at most about 60 pages per site per cycle.
- Stops crawling a site for the cycle when it gets a 401 or 403, and never retries under another identity, through proxies, or with tools that hide automation.
- Does not log in, submit forms, or read anything behind a paywall.

## Opting out

To block the crawler, add this to your robots.txt:

```
User-agent: crocensusbot
Disallow: /
```

## Contact

Open an issue on this repository to ask a question, report a problem, or ask us to stop crawling your site.
