<div align="center">

# 🤖 AI Content Engine & Newsletter Automation

**Two n8n workflows: a weekly Mailchimp newsletter built from RSS feeds, and a daily multi-source content engine with AI enhancement.**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge)
![Mailchimp](https://img.shields.io/badge/Mailchimp-FFE01B?style=for-the-badge&logo=mailchimp&logoColor=black)
![Google](https://img.shields.io/badge/Google_Docs_%26_Sheets-4285F4?style=for-the-badge&logo=google&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>

---

## 📌 Project Overview

Two interconnected content automation workflows that reduce manual content operations and create a consistent publishing routine. The system combines scheduled triggers, RSS feeds, API requests, data processing, AI content generation, conditional logic and delivery integrations.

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

1. **Schedule Trigger:** starts the workflow weekly.
2. **RSS Read:** retrieves articles from the configured feed.
3. **PROC: Convert Date:** JavaScript converts publication dates to a usable format.
4. **Filter Last 7 Days:** keeps only articles from the previous seven days.
5. **PROC: Build Newsletter HTML:** JavaScript organizes the selected articles into newsletter HTML.
6. **Create Campaign (HTTP requests):** two HTTP requests to the Mailchimp API create the campaign and prepare it.
7. **Send a campaign:** the Mailchimp node sends the campaign.

![WF1 Weekly Newsletter Automation](ai-content-engine-newsletter/WF1-%20Newsletter%20Automation.png)

---

## ⚙️ Workflow 2: Daily AI Content Engine (Multi-Source Processing & AI Enhancement)

Collects content daily from several sources, merges it, enhances it with AI, and delivers the results to Google Docs, Google Sheets and Gmail.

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

1. **Daily Schedule:** starts the workflow every day and triggers four source branches in parallel.
2. **Source collection:**
   - two RSS feed readers
   - an HTTP request to a website, followed by JavaScript processing
   - an HTTP request to the Instagram Graph API, followed by two JavaScript processing steps
3. **Merge:** combines all sources into one dataset.
4. **Content processing:** JavaScript prepares and organizes the merged content.
5. **Message a model:** an OpenAI node enhances the content and generates structured output.
6. **Merge and routing:** the AI output is merged with the source data and passes through JavaScript preparation and a conditional check.
7. **Delivery:** results are written to **Google Docs** (create and update document), recorded in **Google Sheets** and sent by **Gmail**.

![WF2 Daily AI Content Engine](ai-content-engine-newsletter/WF2%20-%20Multi-Source%20Content%20Processing%20%26%20AI%20Enhancement.png)

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| **n8n** | Workflow automation |
| **RSS feeds** | Content collection |
| **HTTP requests** | Website, Instagram Graph API and Mailchimp API calls |
| **OpenAI** | AI content enhancement |
| **JavaScript** | Date conversion, filtering support, HTML building and data processing |
| **Mailchimp** | Newsletter campaign creation and sending |
| **Google Docs and Sheets** | Content documents and record keeping |
| **Gmail** | Email delivery |

## ✨ Key Features

- Scheduled weekly and daily execution
- Multi-source content collection: RSS, websites and Instagram
- Recent-content filtering
- Automated newsletter creation and sending
- AI-powered content enhancement
- Conditional routing and multi-branch processing
- Automated document creation, record keeping and email delivery

## 🎯 Project Objectives

- Automate repetitive content research and preparation
- Reduce manual newsletter creation
- Generate and enhance content with AI
- Establish consistent content workflows
- Connect content operations with external platforms
- Improve content production efficiency

## 💡 Skills Demonstrated

`n8n Workflow Development` `AI Integration` `API Integrations` `RSS Automation` `JavaScript Data Processing` `Conditional Routing` `Mailchimp API` `Google Workspace Automation` `End-to-End Workflow Design`

---

**Category:** AI & Workflow Automation • **Platform:** n8n • **Implementation:** Two automated workflows

<div align="center">

**Developed by [Gulraiz Arshad](https://github.com/arshadgulraiz)**  
CRM Specialist | Automation Expert | AI Workflow Builder

### ⚡ Automate Smarter. Work Better. Scale Faster.

</div>
