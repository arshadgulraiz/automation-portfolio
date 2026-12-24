<div align="center">

# 🤖 AI-Powered SEO Content Generation & WordPress Publishing

**An n8n workflow that generates SEO content with OpenAI, logs it in Airtable and publishes BLOG and PSEO posts to WordPress.**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge)
![Airtable](https://img.shields.io/badge/Airtable-18BFFF?style=for-the-badge&logo=airtable&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>

---

## 📌 Project Overview

Producing SEO content across several content types means repetitive research, writing, formatting, database updates and publishing. This project connects **Airtable, OpenAI and WordPress** through n8n to streamline that process.

The workflow retrieves content records from Airtable, prepares the input, generates content with OpenAI, parses the structured output, logs it in Airtable, and routes it into separate publishing branches for **blog content** and **Programmatic SEO (PSEO) content**.

The goal is to reduce manual content operations while keeping an organized, scalable publishing pipeline.

## 🎯 Business Problem

- Repetitive content creation tasks
- Managing many content records
- Generating SEO-focused blog content and organizing its metadata
- Keeping separate blog and PSEO publishing processes
- Manually copying content into WordPress
- Keeping content databases in sync with publishing activity

## 💡 Solution

An n8n workflow that:

1. Starts on a scheduled trigger
2. Searches Airtable for content records
3. Checks which records should proceed
4. Creates a record for the content run and prepares the input with JavaScript
5. Generates content with an OpenAI model
6. Parses the JSON response
7. Updates the Airtable AI Content Generation log
8. Routes content into BLOG and PSEO branches
9. Creates an SEO Content Library record, prepares the fields and creates the WordPress post
10. Updates Airtable with the publishing result

## 🔄 Workflow Architecture

```mermaid
flowchart TD
    A["⏰ Schedule Trigger"] --> B["🔎 Search records: Airtable"]
    B --> C{"If"}
    C -->|True| D["➕ Create a record for BLOG: Airtable"]
    D --> E["{ } Code in JavaScript"]
    E --> F["🤖 Message a model: OpenAI"]
    F --> G["{ } Parse OpenAI Blog JSON"]
    G --> H["✏️ Update record: AI Content Generation logs"]
    H --> I{"If1: BLOG or PSEO"}
    I -->|True| J["📚 Create SEO Content Library record: BLOG"]
    J --> K["🛠️ Edit Fields"]
    K --> L["🌐 Create a post: BLOG, WordPress"]
    L --> M["✏️ Update record: Airtable"]
    I -->|False| N["📚 Create SEO Content Library record: PSEO"]
    N --> O["🛠️ Edit Fields1"]
    O --> P["🌐 Create a post: PSEO, WordPress"]
    P --> Q["✏️ Update record: Airtable"]
```

### Node-by-node breakdown

1. **Schedule Trigger:** runs the workflow automatically on its configured schedule.
2. **Search records:** an Airtable node retrieves existing content records.
3. **If:** evaluates the records and decides which proceed. Records that don't pass the check are not processed further.
4. **Create a record for BLOG:** creates an Airtable record for the content run.
5. **Code in JavaScript:** prepares and structures the input for the AI model.
6. **Message a model:** an OpenAI node generates content from the structured input and instructions.
7. **Parse OpenAI Blog JSON:** JavaScript extracts structured fields from the AI response so they can be stored and published.
8. **Update record (AI Content Generation logs):** saves the generated content and metadata to Airtable.
9. **If1:** routes content into the two publishing branches.

**BLOG branch**
- `Create SEO Content Library (BLOG)` creates the library record in Airtable
- `Edit Fields` prepares the publishing fields
- `Create a post (BLOG)` publishes the post to WordPress
- `Update record1` writes the result back to Airtable

**PSEO branch**
- `Create SEO Content Library (PSEO)` creates the library record in Airtable
- `Edit Fields1` prepares the publishing fields
- `Create a post (PSEO)` publishes the post to WordPress
- `Update record` writes the result back to Airtable

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| **n8n** | Workflow orchestration and automation |
| **OpenAI** | AI-powered content generation |
| **Airtable** | Content records, generation logs and the SEO Content Library |
| **WordPress** | Publishing BLOG and PSEO posts |
| **JavaScript** | Input preparation and JSON parsing |
| **Schedule Trigger and If nodes** | Automated execution and conditional routing |

## ✨ Key Features

- **Automated content processing:** retrieves and processes Airtable records on a schedule
- **AI-powered writing:** OpenAI generates the content
- **Structured AI responses:** JSON is parsed into usable fields
- **Generation logging:** every run is recorded in Airtable
- **Two publishing pipelines:** separate BLOG and PSEO branches
- **WordPress integration:** posts are created directly in the CMS
- **Status write-back:** Airtable is updated after publishing
- **End-to-end automation:** from record to published post

---

## 📸 Project Screenshots

### n8n Workflow

The complete workflow, from the scheduled trigger and Airtable retrieval to AI generation and the separate WordPress publishing branches.

![n8n AI SEO content automation workflow](ai-seo-content-generation/Light%20House%20N8n.png)

---

## 📈 Business Value

- Less repetitive content-management work
- Faster AI-assisted content production
- Centralized content record management
- Organized blog and PSEO publishing pipelines
- No manual copying between platforms
- A scalable foundation for multiple content types

## 🔐 Security & Implementation Notes

- API credentials and tokens are kept out of the public repository
- Airtable remains the content-management data source
- WordPress handles final publishing

---

**Platform:** n8n • **AI:** OpenAI • **Database:** Airtable • **CMS:** WordPress  
**Type:** Scheduled, AI-powered, multi-branch content automation  
**Objective:** Automate SEO content generation, database synchronization and WordPress publishing for BLOG and PSEO content

<div align="center">

**Developed by [Gulraiz Arshad](https://github.com/arshadgulraiz)**  
CRM Specialist | Automation Expert | AI Workflow Builder

### ⚡ Automate Smarter. Work Better. Scale Faster.

</div>
