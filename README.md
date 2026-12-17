# Website Contact Extractor — Emails, Phones & Social Links

Extract publicly listed email addresses, phone numbers, and social links from a list of websites — one result row per site.

**Run it on Apify Store:** https://apify.com/dxiao0438/website-contact-extractor

## Pricing

Pay per result: **$5.00 per 1,000 results** ($0.005 per result; one result = one site submitted). Processing 100 sites costs $0.50. No start fee — you only pay for sites processed.

Store discounts are enabled with Apify's default tiers:

| Plan | Price per 1,000 results |
| --- | --- |
| Free | $5.00 |
| Starter (Bronze) | $4.50 |
| Scale (Silver) | $4.00 |
| Business (Gold) | $3.50 |

## What it does

For each website URL, the Actor visits the homepage plus common contact/about pages (`/contact`, `/contact-us`, `/about`, `/about-us`, `/company`) and extracts:

- Email addresses (`mailto:` links and addresses shown on the page)
- Phone numbers (`tel:` links)
- Social profiles: LinkedIn, X/Twitter, Facebook, Instagram, and YouTube

Use it for lead lists, CRM enrichment, and outreach research.

## Example input

```json
{
  "urls": ["https://example.com", "https://example.org"],
  "maxPagesPerSite": 5
}
```

- `urls` (required): list of website URLs
- `maxPagesPerSite` (default `5`, max `6`): homepage plus contact/about pages, up to this many pages per site

## Example output

One dataset item per site with `url`, `domain`, `emails[]`, `phones[]`, `socials{}`, `pagesChecked[]` (URL + HTTP status), and `checkedAt`. Export as JSON, CSV, or Excel, or read it via the Apify API.

```json
{
  "url": "https://example.com",
  "domain": "example.com",
  "emails": ["hello@example.com", "sales@example.com"],
  "phones": ["+1 555 010 2030"],
  "socials": {
    "linkedin": "https://www.linkedin.com/company/example",
    "twitter": "https://x.com/example",
    "facebook": null,
    "instagram": null,
    "youtube": null
  },
  "pagesChecked": [
    { "url": "https://example.com", "status": 200 },
    { "url": "https://example.com/contact", "status": 200 }
  ]
}
```

## Responsible use

This Actor only extracts contact information that websites publicly list on their own pages. Use the results in line with applicable privacy and anti-spam laws.

## Get started

Try it in the Apify Store: https://apify.com/dxiao0438/website-contact-extractor
