# Zillow Home Improvement Agent Scraper
> A powerful data extraction tool that collects detailed profiles of home improvement agents from Zillow, helping you discover, analyze, and connect with professionals efficiently. It streamlines agent research by turning scattered listings into structured, actionable data.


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
  If you are looking for <strong>zillow-find-a-home-improvement-agent</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts structured information about home improvement agents listed on Zillow.
It solves the challenge of manually browsing and compiling agent profiles across multiple pages and locations.
It is designed for marketers, analysts, real estate professionals, and businesses seeking reliable agent intelligence.

### Home Improvement Agent Discovery
- Collects agent profiles filtered by city, language, specialty, and page range
- Aggregates contact, review, and business details in one dataset
- Supports scalable searches across multiple result pages
- Delivers clean, analysis-ready output for downstream use

## Features
| Feature | Description |
|----------|-------------|
| Custom Search Filters | Filter agents by city, language, specialty, and pagination. |
| Profile Data Collection | Extracts names, business info, contact details, and profile links. |
| Review Insights | Captures review excerpts, dates, counts, and star ratings. |
| Scalable Pagination | Retrieves up to 10 agents per page across multiple pages. |
| Multi-Format Export | Enables results to be used across analytics and reporting tools. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Sequential identifier for each agent record. |
| businessName | Registered business or brand name of the agent. |
| fullName | Full name of the agent or team. |
| phoneNumber | Public contact phone number. |
| location | City and state where the agent operates. |
| profileLink | Direct link to the agent’s public profile. |
| profilePhotoSrc | URL of the agent’s profile image. |
| reviewExcerpt | Short excerpt from a client review. |
| reviewExcerptDate | Date when the review was published. |
| reviewLink | URL linking to the full reviews section. |
| numTotalReviews | Total number of reviews received. |
| reviewStarsRating | Average star rating score. |
| saleCountAllTime | Total completed sales count. |
| saleCountLastYear | Sales completed in the last year. |
| isTeamLead | Indicates whether the agent leads a team. |
| isTopAgent | Indicates top-agent status. |

---
## Example Output

    [
      {
        "id": 1,
        "businessName": "MyHome Renovation Experts",
        "fullName": "MyHome NYC",
        "phoneNumber": "(212) 666-2888",
        "location": "New York, NY",
        "profileLink": "https://www.zillow.com/profile/MyHome-NYC",
        "profilePhotoSrc": "https://photos.zillowstatic.com/fp/1bdbc2a72f76c19ceb8bb40ed2f16691-h_g.jpg",
        "reviewExcerpt": "They are available in the future to come back and fix anything that has gone wrong.",
        "reviewExcerptDate": "2016-05-05 09:54:00",
        "reviewStarsRating": 4.7,
        "numTotalReviews": 7,
        "isTeamLead": false,
        "isTopAgent": false
      }
    ]

---
## Directory Structure Tree

    Zillow (Find a Home Improvement Agent) 🛠️/
    ├── src/
    │   ├── main.py
    │   ├── collectors/
    │   │   ├── agent_parser.py
    │   │   └── pagination.py
    │   ├── models/
    │   │   └── agent_schema.py
    │   ├── utils/
    │   │   ├── validators.py
    │   │   └── normalizers.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Marketing agencies** use it to identify home improvement agents, so they can generate qualified outreach leads.
- **Real estate analysts** use it to study agent performance, so they can evaluate market competitiveness.
- **Home service platforms** use it to enrich their directories, so they can improve listing quality.
- **Investors** use it to assess agent credibility, so they can make data-backed decisions.

---
## FAQs
**Does this support multiple cities in one run?**
Yes, by running multiple queries with different city inputs, you can aggregate results across regions.

**What happens if no agents are found?**
The output will return an empty dataset, ensuring predictable and clean results.

**Can I limit how many pages are processed?**
Yes, pagination is fully configurable to control depth and scope.

**Is the data structured for analytics tools?**
Yes, all fields are normalized for direct use in dashboards and analysis pipelines.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes up to 10 agent profiles per page with consistent extraction accuracy.

**Reliability Metric:** Maintains a high success rate across paginated searches with stable results.

**Efficiency Metric:** Optimized pagination minimizes redundant requests while maximizing coverage.

**Quality Metric:** Delivers complete agent profiles with verified contact and review details.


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
