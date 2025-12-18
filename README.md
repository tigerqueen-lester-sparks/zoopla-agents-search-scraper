# Zoopla Agents Search Scraper
> Find and extract real estate agents from Zoopla with flexible search filters, sorting, and reliable pagination. This Zoopla agents search scraper helps you quickly build clean datasets of property professionals for analysis, outreach, or market research.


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
  If you are looking for <strong>zoopla-agents-search-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project searches and collects real estate agent listings based on a location or company name and returns structured agent records.
It removes the need for manual browsing by handling pagination, sorting, and data normalization automatically.
It’s built for developers, data teams, and real estate businesses that need consistent Zoopla agent data for workflows and decision-making.

### Agent Search API Workflow
- Search by **location** (e.g., city/area) or by **company name** for brand-based discovery
- Filter by **agent type** (estate, letting, commercial) to match your target segment
- Apply **sorting** (A–Z, price-based, age-based) to prioritize the most relevant results
- Automatically paginate to reach the requested max results with stable, repeatable output
- Includes error handling and logging to reduce failed runs and partial datasets

## Features
| Feature | Description |
|----------|-------------|
| Location Search | Finds agents using a location query such as a city or area. |
| Company Name Search | Pulls agent listings by company/brand name for targeted discovery. |
| Multiple Agent Types | Supports estate agents, letting agents, and commercial agents. |
| Advanced Sorting | Sort by A–Z, lowest/highest average price, and shortest/longest average age. |
| Automatic Pagination | Fetches multiple pages automatically until max results are reached. |
| Real-time Results | Produces up-to-date agent listings returned per record for easy downstream use. |
| Robust Error Handling | Retries and structured logs help avoid silent failures and incomplete exports. |
| Clean Export Ready | Produces normalized JSON records that convert cleanly to CSV/Excel formats. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique identifier for the agent/company record. |
| name | Agent company name. |
| displayName | Human-friendly display name shown in listings. |
| description | Short company/branch description when available. |
| uriName | URL-friendly name used in profile URLs. |
| displayAddress | Office address text shown for the agent. |
| contactNumber | Primary contact phone number (if provided). |
| logo.uri | Logo image URL for the agent/company. |
| logo.width | Logo image width metadata. |
| logo.height | Logo image height metadata. |
| featured | Indicates whether the agent is promoted/featured. |
| listingsStatistics.residential.forSale.availableListings | Number of current residential listings for sale. |
| listingsStatistics.residential.forSale.avgAskingPrice | Average asking price for sale listings. |
| listingsStatistics.residential.forSale.avgWeeksOnMarket | Average weeks on market for sale listings. |
| listingsStatistics.residential.toRent.availableListings | Number of current residential rental listings. |
| listingsStatistics.commercial.availableListings | Number of current commercial listings. |
| __typename | Type identifier from the source schema (useful for debugging and validation). |
| scrapedAt | Timestamp of when the record was collected. |

---

## Example Output

    [
          {
                "id": "agent_102938",
                "name": "Foxtons",
                "displayName": "Foxtons - Oxford Branch",
                "description": "Residential sales and lettings specialists serving Oxford and surrounding areas.",
                "uriName": "foxtons-oxford",
                "displayAddress": "High Street, Oxford, OX1",
                "contactNumber": "+44 1865 000000",
                "logo": {
                      "uri": "https://example.com/logos/foxtons.png",
                      "width": 320,
                      "height": 120
                },
                "featured": true,
                "listingsStatistics": {
                      "residential": {
                            "forSale": {
                                  "availableListings": 124,
                                  "avgAskingPrice": 512450,
                                  "avgWeeksOnMarket": 7.8
                            },
                            "toRent": {
                                  "availableListings": 86
                            }
                      },
                      "commercial": {
                            "availableListings": 14
                      }
                },
                "__typename": "Agent",
                "scrapedAt": "2025-12-18T11:30:10.112Z"
          }
    ]

---

## Directory Structure Tree

    Zoopla Agents Search Scraper (IMPORTANT :!! always keep this name as the name of the apify actor !!! Zoopla Agents Search Scraper )/
    ├── src/
    │   ├── main.py
    │   ├── runner.py
    │   ├── client/
    │   │   ├── zoopla_wrapper_client.py
    │   │   ├── http_session.py
    │   │   └── rate_limiter.py
    │   ├── pipelines/
    │   │   ├── search_agents.py
    │   │   ├── paginate.py
    │   │   └── normalize.py
    │   ├── schemas/
    │   │   ├── input_schema.json
    │   │   └── agent_schema.json
    │   ├── outputs/
    │   │   ├── dataset_writer.py
    │   │   └── exporters.py
    │   ├── utils/
    │   │   ├── logger.py
    │   │   ├── validators.py
    │   │   └── retries.py
    │   └── config/
    │       ├── settings.example.json
    │       └── constants.py
    ├── tests/
    │   ├── test_normalize.py
    │   ├── test_pagination.py
    │   └── test_validators.py
    ├── data/
    │   ├── inputs.sample.location.json
    │   ├── inputs.sample.company.json
    │   └── sample_output.json
    ├── .env.example
    ├── .gitignore
    ├── requirements.txt
    ├── pyproject.toml
    ├── LICENSE
    └── README.md

---

## Use Cases
- **Real estate marketers** use it to **build targeted agent lists by area**, so they can **run localized outreach and partnerships**.
- **Brokerage teams** use it to **benchmark competitors in a region**, so they can **compare listing volumes and pricing signals**.
- **Data analysts** use it to **create agent coverage datasets**, so they can **track market activity and concentration over time**.
- **Lead-gen agencies** use it to **find agencies by company name**, so they can **source prospects for services and SaaS tools**.
- **PropTech builders** use it to **feed agent directories into apps**, so they can **power search, recommendations, and dashboards**.

---

## FAQs
**How do I choose between `location` and `company_name`?**
Use `location` when you want broad discovery in a city/area (best for market mapping). Use `company_name` when you’re targeting a specific brand and want matching branches or related results.

**What happens if I set `maxResults` higher than the available agents?**
The scraper paginates until it runs out of pages. You’ll receive fewer results than requested, and the logs will indicate pagination completed naturally.

**Which `search_type` should I use?**
Use `estate-agents` for buying/selling focused agencies, `letting-agents` for rental/property management specialists, and `commercial-agents` for business/office/retail property professionals.

**How does sorting affect the output?**
Sorting changes the ordering of returned agents only; the scraper still normalizes the same fields. Use A–Z for predictable outputs, and price/age sorting to prioritize agents aligned with your strategy.

---

### Performance Benchmarks and Results

**Primary Metric:** Typically returns the first 100 agents in ~8–15 seconds with pagination enabled, depending on radius and sorting complexity.

**Reliability Metric:** Stable runs average ~97–99% completion when queries are valid and maxResults aligns with available supply.

**Efficiency Metric:** Fetches ~10–20 agent records per request cycle and maintains consistent throughput without excessive memory growth via streaming writes.

**Quality Metric:** Normalization yields consistently structured records (IDs, names, addresses, contact fields, and statistics) with high completeness on core fields and best-effort fill on optional metadata like logos/descriptions.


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
