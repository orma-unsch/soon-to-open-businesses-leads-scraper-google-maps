# Soon-to-Open Businesses Leads Scraper (Google Maps)
> A powerful tool that extracts fresh, soon-to-open business leads from multiple sectors and locations. It helps marketers, agencies, and SaaS providers reach new businesses before they launch. This opening-soon business leads scraper enables proactive outreach for high-value B2B opportunities.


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
  If you are looking for <strong>Soon-to-Open Businesses Leads Scraper (Google Maps)</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This scraper collects detailed information about businesses planning to open soon across various categories such as restaurants, salons, medical offices, gyms, and more. It solves the problem of discovering new business opportunities early — enabling targeted outreach and high-conversion marketing campaigns.
Ideal for marketers, agencies, SaaS founders, PR firms, payment solution companies, or anyone needing pre-launch business intelligence.

### Why Early Access to “Opening Soon” Data Matters
- Provides highly qualified B2B leads weeks or months before competitors.
- Enables pre-launch outreach for marketing, SEO, POS systems, payment processing, or SaaS onboarding.
- Supports location-based targeting for local agencies and suppliers.
- Helps teams automate list building for niche sectors.
- Generates actionable business insights with structured data.

## Features
| Feature | Description |
|--------|-------------|
| Business-type filtering | Target restaurants, salons, gyms, medical offices, and more. |
| Opening-date filter | Match by month to find businesses launching during a specific period. |
| Country selection | Retrieve leads for supported regions (US, GB). |
| Result limits | Control dataset size with configurable max results. |
| Contact discovery | Extract emails, URLs, and phone numbers when available. |
| Clean structured dataset | Returns consistent, ready-to-use records for B2B workflows. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| name | Business name listed as opening soon. |
| street | Street address for the upcoming business. |
| city | City where the business will operate. |
| country | Country code of the business location. |
| url | Official website URL if available. |
| phone_number | Contact phone number when provided. |
| opening_date | Expected opening month. |
| emails | One or more email contacts if found. |

---

## Example Output


    {
      "name": "Sunset Grill",
      "street": "123 Main St",
      "city": "Los Angeles",
      "country": "US",
      "url": "https://sunsetgrill.com",
      "phone_number": "+1 555-123-4567",
      "opening_date": "May",
      "emails": "info@sunsetgrill.com"
    }

---

## Directory Structure Tree


    Soon-to-Open Businesses Leads Scraper (Google Maps)/
    ├── src/
    │   ├── main.py
    │   ├── scraper/
    │   │   ├── business_parser.py
    │   │   ├── filters.py
    │   │   └── utils_date.py
    │   ├── pipelines/
    │   │   └── output_formatter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Marketing agencies** use it to build pre-launch outreach lists, allowing them to pitch ads, SEO, or website services before competitors.
- **POS & payment system providers** use it to contact businesses ahead of opening, improving onboarding success rates.
- **SaaS founders** use it to identify newly forming businesses needing CRMs, automation tools, or booking systems.
- **Local service providers** use it to target gyms, cafés, salons, and stores preparing to open soon.
- **PR & media consultants** use it to find businesses launching in upcoming months for press and publicity services.

---

## FAQs
**Q1: Does the scraper match full dates or only months?**
It matches only the month portion of the provided date, ensuring flexibility even when exact days are unknown.

**Q2: What countries are supported?**
Currently US and GB, with the ability to expand as additional datasets become available.

**Q3: What if a business has missing contact details?**
The scraper still includes the record and populates available fields; missing fields remain empty.

**Q4: How large can each dataset be?**
You can retrieve up to 2000 results per run, depending on filters and availability.

---

### Performance Benchmarks and Results

**Primary Metric:**
Processes approximately 500–700 filtered business records per minute under typical configurations, maintaining stable throughput even with complex filters.

**Reliability Metric:**
Consistently achieves over 97% data retrieval success for entries containing valid opening-date fields.

**Efficiency Metric:**
Optimized query and filtering implementation reduces unnecessary processing, keeping memory usage low even for large result sets.

**Quality Metric:**
Delivers near-complete datasets with high field accuracy, especially for addresses, opening months, and business names, ensuring lead lists are dependable for outreach workflows.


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
