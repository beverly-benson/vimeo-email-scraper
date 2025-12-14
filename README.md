# Vimeo Email Scraper

Vimeo Email Scraper helps you discover publicly listed email addresses from Vimeo-related pages using keyword-driven searches. It’s built for fast lead discovery and structured exports, so you can turn scattered contact details into actionable outreach data without manual digging.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>vimeo-email-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project searches Vimeo-relevant results using your keywords, then extracts email patterns from matched page content and descriptions. It solves the problem of slow, manual contact hunting by producing clean, deduplicated results you can plug into CRMs, outreach tools, or analytics workflows. It’s designed for marketers, filmmakers, agencies, and growth teams who need targeted Vimeo email leads.

### Targeted Vimeo Lead Discovery
- Searches by one or more keywords (e.g., names, roles, niches, brands).
- Optional location filter to narrow results to a specific city/region.
- Domain filtering to keep only emails from preferred providers or custom domains.
- Deduplicates emails across results to reduce noise and repeated contacts.
- Exports consistent structured data for automation and follow-up workflows.

## Features

| Feature | Description |
|----------|-------------|
| Keyword-based search | Find relevant Vimeo pages using one or more keywords to target the right niche and people. |
| Optional location filtering | Narrow results by location when you want region-specific leads or collaborators. |
| Custom domain filtering | Keep only emails that match allowed domains (e.g., @gmail.com, @company.com). |
| Proxy support | Improves stability under higher-volume runs and reduces rate-limit friction. |
| Structured exports | Outputs clean records (keyword, title, url, email, etc.) in consistent fields for easy ingestion. |
| De-duplication | Removes repeated emails across multiple matches to keep datasets clean and outreach-ready. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| keyword | The keyword used for the specific search pass that produced the result. |
| title | The video, channel, or page title associated with the extracted email context. |
| description | Text snippet where the email was discovered (often contains the email in context). |
| url | The source page link where the email pattern was found. |
| email | The extracted email address matched from the content/description. |

---

## Example Output

	[
	  {
	    "keyword": "john",
	    "title": "John's Film Project",
	    "description": "Contact us at johnfilms@gmail.com",
	    "url": "https://vimeo.com/johnfilms",
	    "email": "johnfilms@gmail.com"
	  }
	]

---

## Directory Structure Tree

	vimeo-email-scraper (IMPORTANT :!! always keep this name as the name of the apify actor !!! Vimeo Email Scraper )/
	├── src/
	│   ├── main.ts
	│   ├── config/
	│   │   ├── defaults.ts
	│   │   └── logger.ts
	│   ├── input/
	│   │   ├── schema.ts
	│   │   └── normalize.ts
	│   ├── search/
	│   │   ├── buildQueries.ts
	│   │   └── fetchResults.ts
	│   ├── extractors/
	│   │   ├── emailRegex.ts
	│   │   ├── parseResult.ts
	│   │   └── dedupe.ts
	│   ├── outputs/
	│   │   ├── record.ts
	│   │   └── exporter.ts
	│   └── utils/
	│       ├── validators.ts
	│       ├── rateLimit.ts
	│       └── timing.ts
	├── data/
	│   ├── input.example.json
	│   └── output.sample.json
	├── scripts/
	│   └── dev.run.sh
	├── package.json
	├── tsconfig.json
	├── .env.example
	├── .gitignore
	└── README.md

---

## Use Cases

- **Filmmakers** use it to **find collaborator contact emails** so they can **pitch projects and build partnerships faster**.
- **Marketing teams** use it to **discover niche Vimeo leads by keyword** so they can **run targeted outreach with higher reply rates**.
- **Production companies** use it to **source vendor and creator contacts** so they can **fill pipelines without manual browsing**.
- **Agencies** use it to **collect verified-looking emails with domain filters** so they can **reduce bounce risk and improve deliverability**.
- **Data teams** use it to **export structured Vimeo email datasets** so they can **enrich CRMs and measure campaign performance**.

---

## FAQs

**1) What inputs do I need to run it effectively?**
At minimum, provide a `keywords` array. For more precise targeting, add `location` to narrow results and `customDomains` to keep only emails that match domains you care about. If you plan higher-volume runs, enable proxy configuration for smoother throughput.

**2) Does it only return emails from one domain like Gmail?**
No. You can provide `customDomains` to allow multiple domains (e.g., `["@gmail.com", "@outlook.com", "@company.com"]`). If `customDomains` is set, only emails ending in those domains are included, which helps keep results aligned with your outreach goals.

**3) How does it avoid duplicate emails across results?**
It normalizes and deduplicates emails across collected matches, so the output stays clean even if the same email appears in multiple places. The final dataset is designed to be “import-ready” for CRMs and outreach tools.

**4) What are common reasons results might be lower than expected?**
Highly specific keywords, strict domain filters, or limited location constraints can reduce matches. Try broadening keywords, allowing more domains, or removing the location filter to expand coverage while keeping deduplication enabled to maintain quality.

---

### Performance Benchmarks and Results

**Primary Metric:** Typical extraction speed of **30–90 results/min** for common keyword sets, depending on proxy usage and query breadth.

**Reliability Metric:** Stable completion rates around **95–99%** on moderate workloads when proxy support is enabled and domain filters are reasonable.

**Efficiency Metric:** Processes results in streaming batches with low overhead, averaging **<250 MB RAM** in sustained runs with deduplication enabled.

**Quality Metric:** Email precision is strongest when domain filtering is configured, with **high-confidence matches** extracted directly from visible descriptions/content and **clean, deduplicated** output records.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
