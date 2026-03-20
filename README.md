## 🔍 Serverless SEO Index Tracker

An automated edge-computing cron job that monitors the search engine indexing status of newly published web properties and logs the performance data for SEO analysis.

When testing search engine optimization strategies or deploying new content across multiple platforms, tracking exactly *when* a page gets indexed by search engines is critical for understanding crawl budgets and algorithm behavior. This project removes the need for manual SERP (Search Engine Results Page) checking by automating the verification process via edge computing.

### 🚀 Core Features

* **Automated Scheduling:** Utilizes Cloudflare Worker Cron Triggers to run indexing checks automatically at specific intervals (e.g., every 12 hours).
* **Headless Verification:** Queries SERP APIs to verify if specific target URLs are currently appearing in search engine results.
* **Data Logging:** Automatically pushes status updates to a database or a Google Sheet to maintain a historical log of indexing speed.
* **Alerting System:** Sends a webhook notification (to Discord, Slack, or Telegram) the moment a new URL officially enters the search index.

### 🛠️ Architecture & Tech Stack

* **Compute:** Cloudflare Workers (JavaScript/ES Modules)
* **Trigger:** Scheduled Cron Events (`ScheduledEvent`)
* **Storage/Logging:** Cloudflare D1 (Serverless SQL) or external Webhooks

### 📊 Example Configuration Payload

To track new URLs, they are added to the Worker's environment or a connected database in this format:

```json
{
  "tracking_list": [
    {
      "url": "https://www.linkedin.com/pulse/7-behavior-patterns-business-reveal-more-than-words-mohamed-aziz-hzu9f",
      "platform": "Self-Hosted",
      "published_date": "2026-03-18T10:00:00Z",
      "status": "pending"
    },
    {
      "url": "https://www.reddit.com/r/DarkPsychology101/comments/1rxnf6s/how_to_protect_yourself_from_manipulation",
      "platform": "Web 2.0",
      "published_date": "2026-03-19T14:30:00Z",
      "status": "indexed"
    }
  ]
}
