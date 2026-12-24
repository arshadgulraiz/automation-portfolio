<div align="center">

# 🤖 AI-Powered Meeting Intelligence & CRM Automation

**Four connected n8n workflows that turn Fireflies.ai meeting data into AI-generated minutes and organized Odoo records.**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Fireflies](https://img.shields.io/badge/Fireflies.ai-6D00CC?style=for-the-badge)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge)
![Odoo](https://img.shields.io/badge/Odoo-714B67?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>

---

## 📌 Project Overview

An intelligent multi-workflow automation built with **n8n, Fireflies.ai, OpenAI, JavaScript and Odoo**. It reduces manual admin work by automatically collecting meeting data, generating structured meeting minutes with AI, detecting duplicates and keeping CRM records up to date.

The four interconnected workflows:

- Retrieve meeting information from Fireflies.ai
- Normalize and structure incoming meeting data
- Identify duplicate meeting records
- Verify that a transcript or summary is available
- Process meeting information with an AI language model
- Generate structured meeting summaries and minutes
- Pass processed data between workflows
- Search existing Odoo records, then update them or create new ones

The goal is to turn unstructured meeting information into organized, actionable business records.

## 🏗️ System Architecture

| Workflow | Name | Primary Responsibility |
|---|---|---|
| **WF01** | Fireflies Intake & Normalization | Scheduled meeting retrieval, deduplication and validation |
| **WF02** | Meeting Data Processing | Manual run: retrieve, split, transform, validate and deduplicate |
| **WF03** | GPT Meeting Minutes Processor | AI-powered meeting processing |
| **WF04** | CRM Record Management | Record matching, updating and creation |

```mermaid
flowchart TD
    A["📅 WF01: Scheduled Fireflies Intake"] --> B["🧹 Normalization and Deduplication"]
    B --> C{"Transcript or summary exists?"}
    C -->|Yes| E["🤖 WF03: GPT Meeting Minutes Processor"]
    M["▶️ WF02: Manual Run and Processing"] --> E
    E --> F["📝 Structured AI Output"]
    F --> G["🗂️ WF04: CRM Record Management"]
    G --> H{"Matching record found?"}
    H -->|Yes| I["✏️ Update Record"]
    H -->|No| J["➕ Create New Record"]
```

WF02 is a second, manually started path that retrieves and processes meeting records, then hands eligible ones to the same AI and CRM workflows.

---

## ⚙️ Workflow Breakdown

### 1. WF01: Fireflies Intake & Normalization

**Purpose:** Automatically retrieve meeting information and prepare it for processing.

![WF01 workflow](ai-powered-meeting-crm/wf01.png)

1. **Schedule Trigger:** starts the workflow on a configured schedule.
2. **Fetch Full Meeting Data:** sends an HTTP POST request to the Fireflies API.
3. **Normalization & Deduplication:** JavaScript normalizes the data and flags duplicate meetings.
4. **If (Transcript or Summary Exist):** confirms the meeting has a transcript or summary before AI processing.
5. **Call WF3:** passes eligible meetings to the GPT Meeting Minutes Processor.

**Capabilities:** scheduled sync, automated retrieval, normalization, duplicate prevention, conditional execution.

### 2. WF02: Meeting Data Processing

**Purpose:** A structured pipeline for retrieving and preparing meeting records on demand.

![WF02 workflow](ai-powered-meeting-crm/WF02.png)

1. **Manual Trigger:** runs the workflow with "Execute workflow".
2. **HTTP Request:** retrieves meetings from the Fireflies API.
3. **Split Out:** separates the data into individual records.
4. **Edit Fields:** selects and structures the required fields.
5. **Code in JavaScript:** applies custom transformation logic.
6. **If:** checks whether the record meets the processing conditions.
7. **Deduplication:** a JavaScript step that filters records already processed.
8. **Call WF3:** sends eligible records to the AI workflow.

**Capabilities:** manual execution, API retrieval, record-level processing, JavaScript transformation, filtering, duplicate handling.

### 3. WF03: GPT Meeting Minutes Processor

**Purpose:** Process meeting information with an AI model and generate structured minutes.

![WF03 workflow](ai-powered-meeting-crm/WF03.png)

1. **When Executed by Another Workflow:** receives meeting data from WF01 or WF02.
2. **Edit Fields:** organizes the incoming information.
3. **Prepare GPT Prompt:** JavaScript builds a structured prompt from the meeting data.
4. **Message a Model:** sends the prompt to an OpenAI model and returns the response text.
5. **Code in JavaScript:** structures the AI response.
6. **Call WF4:** passes the result to CRM Record Management.

**Capabilities:** AI meeting processing, dynamic prompts, automated response generation, structured output, workflow-to-workflow communication.

### 4. WF04: CRM Record Management

**Purpose:** Check existing records and decide whether to update or create one.

![WF04 workflow](ai-powered-meeting-crm/WF04.png)

1. **When Executed by Another Workflow:** receives processed data from WF03.
2. **Code in JavaScript:** prepares the data for CRM operations.
3. **Get many items:** retrieves existing records from Odoo.
4. **If:** checks whether a matching record exists.
5. **Update an item** (match found): updates the existing record.
6. **Code in JavaScript1 → Create an item** (no match): prepares and creates a new record.

**Capabilities:** record lookup, conditional matching, automated updates, new record creation, fewer duplicate entries.

---

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| **n8n** | Workflow automation and orchestration |
| **Fireflies.ai API** | Meeting data source (HTTP requests) |
| **OpenAI** | AI meeting minutes generation |
| **JavaScript** | Custom logic, deduplication and data transformation |
| **Odoo** | CRM / database record management |
| **Execute Workflow nodes** | Communication between workflows |
| **Schedule Trigger and conditional logic** | Automated execution and decision-making |

---

## ✨ Key Features

- **Automated data collection:** scheduled retrieval of meetings from Fireflies.ai
- **Intelligent processing:** normalization and structuring of incoming data
- **Duplicate detection:** deduplication and record matching reduce repeated processing and duplicate records
- **AI meeting intelligence:** structured minutes generated by a language model
- **Automated CRM sync:** existing records are updated, new ones created
- **Modular architecture:** four workflows that are easier to maintain, troubleshoot and extend
- **Conditional automation:** decision-based routing at each stage

## 🔄 End-to-End Process

1. Meeting data is retrieved from Fireflies.ai.
2. It is normalized and validated.
3. Duplicates are identified.
4. Eligible meetings go to the AI workflow.
5. The AI model generates meeting minutes.
6. JavaScript structures the response.
7. The result is passed to the CRM workflow.
8. Existing Odoo records are retrieved and checked.
9. Matches are updated, and new records are created when there is no match.

---

## 💼 Business Value

| Business Challenge | Automation Solution |
|---|---|
| Manual meeting-data collection | Scheduled API-based retrieval |
| Inconsistent meeting information | Data normalization |
| Repeated meeting processing | Deduplication |
| Manual meeting summarization | AI-powered processing |
| Disorganized meeting records | Structured CRM management |
| Repeated record creation | Existing-record validation |
| Manual record maintenance | Automated updates and creation |

**Benefits:** less repetitive admin work, more organized meeting information, consistent record management, less manual data entry and more scalable meeting processing.

## 🔐 Configuration & Requirements

- An n8n instance
- A Fireflies.ai account and API credentials
- An OpenAI API connection
- An Odoo instance with API access
- Configured triggers and execution permissions

> **Note:** Endpoints, credentials, database fields and AI model settings depend on the connected services and deployment environment.

## 🚀 Future Improvements

- Automated action-item extraction
- Identification of participants and responsibilities
- Automatic task creation from meeting discussions
- CRM activity timeline synchronization
- Email distribution of meeting summaries
- Sentiment and topic analysis
- Advanced error handling and execution monitoring
- Reporting dashboards for meeting insights

## 🎯 Project Outcome

A modular, AI-powered meeting automation system that connects meeting-data retrieval, intelligent processing and CRM record management through interconnected n8n workflows.

`Business Process Automation` `AI Workflow Integration` `API Integration` `JavaScript Automation` `Workflow Orchestration` `CRM Synchronization` `Deduplication`

---

**Category:** AI Automation • CRM Automation • Workflow Integration  
**Platform:** n8n  
**Type:** Multi-Workflow AI Automation System  
**Status:** Portfolio Project

<div align="center">

**Developed by [Gulraiz Arshad](https://github.com/arshadgulraiz)**  
CRM Specialist | Automation Expert | AI Workflow Builder

### ⚡ Automate Smarter. Work Better. Scale Faster.

</div>
