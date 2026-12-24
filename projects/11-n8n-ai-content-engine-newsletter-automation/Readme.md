<div align="center">

# 🤖 AI Content Engine & Newsletter Automation

**Two n8n workflows: a weekly Mailchimp newsletter built from RSS feeds, and a daily multi-source content engine with AI enhancement.**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge) ![Mailchimp](https://img.shields.io/badge/Mailchimp-FFE01B?style=for-the-badge&logo=mailchimp&logoColor=black) ![Google](https://img.shields.io/badge/Google_Docs_%26_Sheets-4285F4?style=for-the-badge&logo=google&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>

---

## 📌 Project Overview

Two interconnected content automation workflows that reduce manual content operations and create a consistent publishing routine:

- **Weekly Newsletter Automation:** Collects recent RSS articles, builds a newsletter in HTML and creates and sends it as a Mailchimp campaign.
- **Daily AI Content Engine:** Collects content from several sources, merges it, enhances it with AI and delivers the results to Google Docs, Google Sheets and Gmail.

The system combines scheduled triggers, RSS feeds, API requests, data processing, AI content generation, conditional logic and delivery integrations.

---

## ⚙️ Workflow 1: Weekly Newsletter Automation

Collects articles from an RSS feed, keeps only recent ones, builds a newsletter in HTML and creates and sends it as a Mailchimp campaign.

```mermaid
flowchart LR
    A["⏰ Schedule Trigger"] --> B["📡 RSS Read"]
    B --> C["{ } Convert Date"]
    C --> D{"Filter Last 7 Days"}
    D --> E["{ } Build Newsletter HTML"]
    E --> F["🌐 Create Campaign: HTTP"]
    F --> G["🌐 Set Campaign Content: HTTP"]
    G --> H["📧 Send a campaign: Mailchimp"]
```

**How it works:**

1. **Schedule Trigger:** Starts the workflow weekly.
2. **RSS Read:** Retrieves articles from the configured feed.
3. **Convert Date:** JavaScript converts publication dates to a usable format.
4. **Filter Last 7 Days:** Keeps only articles from the previous seven days.
5. **Build Newsletter HTML:** JavaScript organizes the selected articles into newsletter HTML.
6. **Create Campaign:** Two HTTP requests to the Mailchimp API create the campaign and prepare it.
7. **Send a Campaign:** The Mailchimp node sends the campaign.

---

## ⚙️ Workflow 2: Daily AI Content Engine

Multi-source content processing with AI enhancement. Collects content daily from several sources, merges it, enhances it with AI and delivers the results.

```mermaid
flowchart LR
    A["⏰ Daily Schedule"] --> B["📡 RSS Feed 1"]
    A --> C["📡 RSS Feed 2"]
    A --> D["🌐 Website: HTTP Request"]
    A --> E["📸 Instagram Graph API"]
    B --> F["🔀 Merge"]
    C --> F
    D --> F
    E --> F
    F --> G["{ } Content Processing"]
    G --> H["🤖 Message a model: OpenAI"]
    H --> I["🔀 Merge"]
    I --> J["📄 Google Docs: Create and Update"]
    I --> K["📊 Google Sheets: Append"]
    J --> L["📧 Gmail: Send a message"]
```

**How it works:**

1. **Daily Schedule:** Starts the workflow every day and triggers four source branches in parallel.
2. **Source Collection:**
   - Two RSS feed readers
   - An HTTP request to a website, followed by JavaScript processing
   - An HTTP request to the Instagram Graph API, followed by two JavaScript processing steps
3. **Merge:** Combines all sources into one dataset.
4. **Content Processing:** JavaScript prepares and organizes the merged content.
5. **AI Enhancement:** An OpenAI node enhances the content and generates structured output.
6. **Merge and Routing:** The AI output is merged with the source data and passes through JavaScript preparation and a conditional check.
7. **Delivery:** Results are written to Google Docs (create and update document), recorded in Google Sheets and sent by Gmail.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| **n8n** | Workflow automation |
| **RSS Feeds** | Content collection |
| **HTTP Requests** | Website, Instagram Graph API and Mailchimp API calls |
| **OpenAI** | AI content enhancement |
| **JavaScript** | Date conversion, HTML building and data processing |
| **Mailchimp** | Newsletter campaign creation and sending |
| **Google Docs & Sheets** | Content documents and record keeping |
| **Gmail** | Email delivery |

## ✨ Key Features

- Scheduled weekly and daily execution.
- Multi-source content collection from RSS, websites and Instagram.
- Recent-content filtering.
- Automated newsletter creation and sending.
- AI-powered content enhancement.
- Conditional routing and multi-branch processing.
- Automated document creation, record keeping and email delivery.

## 💼 Business Value

This system reduces repetitive content operations and creates a structured, repeatable publishing process.

It helps organizations:

- Reduce manual research and newsletter preparation.
- Keep newsletters consistent and on schedule.
- Combine content from several sources automatically.
- Speed up AI-assisted content production.
- Keep content records organized in Google Docs and Sheets.
- Connect content operations with external platforms.

## 💡 Skills Demonstrated

`n8n Workflow Development` `AI Integration` `API Integrations` `RSS Automation` `JavaScript Data Processing` `Conditional Routing` `Mailchimp API` `Google Workspace Automation` `End-to-End Workflow Design`

---

## 📸 Workflow Screenshots

<div align="center">

### Workflow 1 – Weekly Newsletter Automation

<img src="ai-content-engine-newsletter/WF1-%20Newsletter%20Automation.png" alt="WF1 Weekly Newsletter Automation" width="100%">

### Workflow 2 – Daily AI Content Engine

<img src="ai-content-engine-newsletter/WF2%20-%20Multi-Source%20Content%20Processing%20%26%20AI%20Enhancement.png" alt="WF2 Daily AI Content Engine" width="100%">

</div>

---

<div align="center">

**Category:** AI & Workflow Automation • **Platform:** n8n • **Implementation:** Two Automated Workflows

**Developed by [Gulraiz Arshad](https://github.com/arshadgulraiz)**

CRM Specialist | Automation Expert | AI Workflow Builder

### ⚡ Automate Smarter. Work Better. Scale Faster.

</div>
