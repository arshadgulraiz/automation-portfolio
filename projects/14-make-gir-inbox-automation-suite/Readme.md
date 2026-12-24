<div align="center">

# 📬 GIR – Intelligent Inbox Management & Automation Suite

**A three-workflow Make.com automation system for processing recruitment applications, managing information enquiries, and classifying funding opportunities using AI-powered email processing.**

![Make.com](https://img.shields.io/badge/Make.com-6D3FE7?style=for-the-badge&logo=make&logoColor=white) ![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white) ![Dropbox](https://img.shields.io/badge/Dropbox-0061FF?style=for-the-badge&logo=dropbox&logoColor=white) ![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white) ![AI Automation](https://img.shields.io/badge/AI-Automation-412991?style=for-the-badge)

</div>

---

## 📌 Project Overview

A centralized email automation solution designed to manage three separate business inboxes:

- **Recruitment Inbox:** Processes job applications, identifies roles, handles CVs and organizes applicant information.
- **Information Inbox:** Categorizes incoming enquiries and directs messages through appropriate processing paths.
- **Funding Inbox:** Uses AI-powered email classification to identify funding outcomes, new opportunities and required actions.

The system combines Make.com, Gmail, Dropbox, Google Sheets and AI processing to reduce manual email handling and improve operational efficiency.

---

## ⚙️ Workflow 1: Recruitment Inbox Automation

Automatically processes incoming recruitment emails, identifies applicant information, handles CV attachments and organizes recruitment records.

```mermaid
flowchart TD
    A["📩 Gmail: New Email"] --> B["📥 Retrieve Email Content"]
    B --> C["🤖 AI / Email Classification"]
    C --> D{"Role & Application Routing"}
    D --> E["📋 Identify Applicant & Role"]
    D --> F["⚠️ Unmatched / Manual Review"]
    E --> G["📂 Dropbox: Organize CV Files"]
    G --> H["📊 Update Applicant Tracker"]
    H --> I["📧 Applicant Acknowledgement"]
    F --> J["👤 Human Review"]
```

**How it works:**

1. **Email Monitoring:** Checks the recruitment inbox for incoming applications.
2. **Email Processing:** Retrieves email content, applicant details and attachments.
3. **Role Detection:** Identifies the relevant job role and supports applications covering multiple roles.
4. **Application Routing:** Directs applications into the appropriate processing paths.
5. **CV Management:** Organizes applicant CVs in Dropbox.
6. **Applicant Tracking:** Updates the applicant tracker with relevant application information.
7. **Acknowledgement:** Sends automated application acknowledgement emails.
8. **Manual Review:** Flags unmatched or uncertain applications for human attention.

---

## ⚙️ Workflow 2: Information Inbox Automation

Processes general enquiries, identifies their purpose and routes messages to the appropriate handling process.

```mermaid
flowchart TD
    A["📩 Gmail: New Email"] --> B["📥 Retrieve Email"]
    B --> C["🤖 Email Classification"]
    C --> D{"Enquiry Type"}
    D --> E["📧 General Enquiries"]
    D --> F["📄 Forms & Submissions"]
    D --> G["🎵 Music Submissions"]
    D --> H["💳 Invoice Enquiries"]
    D --> I["⚠️ Bouncebacks / Spam"]
    E --> J["📂 Appropriate Processing"]
    F --> J
    G --> K["🔀 Redirect to Relevant Channel"]
    H --> L["📋 Invoice Handling"]
    I --> M["⚠️ Review / Filtering"]
```

**How it works:**

1. **Email Monitoring:** Checks the information inbox for incoming messages.
2. **Email Extraction:** Retrieves email content and relevant information.
3. **Classification:** Determines the type and purpose of each enquiry.
4. **Conditional Routing:** Directs messages into relevant processing branches.
5. **Enquiry Handling:** Separates general enquiries, forms, music submissions and invoice-related messages.
6. **Special Handling:** Routes music submissions to the appropriate channel and identifies bouncebacks and spam.
7. **Exception Management:** Keeps unclear messages available for manual handling.

---

## ⚙️ Workflow 3: Funding Inbox Automation

Uses AI-powered classification to process funding-related emails, identify opportunities and organize funding information.

```mermaid
flowchart TD
    A["📩 Gmail: New Email"] --> B["📥 Retrieve Email"]
    B --> C["🧹 Prepare Email Content"]
    C --> D["🤖 AI Classification"]
    D --> E{"Funding Category"}
    E --> F["✅ Successful Outcome"]
    E --> G["❌ Unsuccessful Outcome"]
    E --> H["💡 New Opportunity"]
    E --> I["⏳ Action Required"]
    E --> J["🗑️ Promotional / Junk"]
    E --> K["👤 Manual Review"]
    H --> L["📋 Extract Opportunity Details"]
    L --> M["📊 Google Sheets"]
    I --> N["📧 Action Notification"]
    F --> O["📧 Update / Notification"]
    G --> O
    M --> P["📁 Organized Funding Records"]
```

**How it works:**

1. **Email Monitoring:** Checks the funding inbox for new funding-related emails.
2. **Email Preparation:** Retrieves and prepares email content for AI processing.
3. **AI Classification:** Analyzes the email and identifies its funding category.
4. **Category Detection:** Identifies six categories:
   - Successful funding outcomes
   - Unsuccessful funding outcomes
   - New funding opportunities
   - Action-required emails
   - Promotional and junk emails
   - Manual-review emails
5. **Opportunity Extraction:** Extracts funding names, organizations, deadlines, amounts, eligibility details and source URLs where available.
6. **Google Sheets Integration:** Records and organizes extracted funding opportunities.
7. **Notifications:** Routes relevant funding updates and action-required messages through email handling branches.
8. **Human Review:** Flags uncertain classifications for manual verification.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| **Make.com** | Workflow automation and orchestration |
| **Gmail** | Email monitoring and processing |
| **Dropbox** | Recruitment CV and document management |
| **Google Sheets** | Applicant and funding opportunity tracking |
| **AI / Google Gemini** | Email classification and information extraction |
| **Routers & Filters** | Conditional routing and category-based processing |

## ✨ Key Features

- Three independent inbox automation workflows.
- Automated recruitment email processing and role detection.
- CV attachment management and Dropbox organization.
- Applicant acknowledgement automation.
- Intelligent information enquiry categorization.
- AI-powered funding email classification.
- Funding opportunity and deadline extraction.
- Google Sheets integration for structured records.
- Exception handling and manual-review routing.
- Scheduled email monitoring and automated processing.

## 💼 Business Value

This system reduces repetitive inbox management and creates a structured approach to handling recruitment, general enquiries and funding communications.

It helps organizations:

- Reduce manual email sorting and processing.
- Improve recruitment application organization.
- Maintain structured applicant records.
- Identify funding opportunities more efficiently.
- Avoid overlooking important action-required emails.
- Centralize information across multiple business processes.

## 💡 Skills Demonstrated

`Make.com Automation` `Gmail Integration` `AI Email Classification` `Google Gemini` `Dropbox Integration` `Google Sheets Automation` `Data Extraction` `Conditional Routing` `Multi-Workflow Architecture` `Document Management` `Exception Handling` `End-to-End Automation`

---

## 📸 Workflow Screenshots

<div align="center">

### Workflow 1 – Recruitment Inbox

<img src="gir-inbox-automation-suite/GIR_REC_01_Recruitment_Inbox_Automation.png" alt="GIR Recruitment Inbox Automation" width="100%">

### Workflow 2 – Information Inbox

<img src="gir-inbox-automation-suite/GIR_INFO_01_Information_Inbox_Automation.png" alt="GIR Information Inbox Automation" width="100%">

### Workflow 3 – Funding Inbox

<img src="gir-inbox-automation-suite/GIR%20-%2001%20%E2%80%93%20Funding%20Inbox%20Automation.png" alt="GIR Funding Inbox Automation" width="100%">

</div>

---

<div align="center">

**Category:** Business Process Automation • **Platform:** Make.com • **Implementation:** Three Automated Workflows

**Developed by [Gulraiz Arshad](https://github.com/arshadgulraiz)**

CRM Specialist | Automation Expert | AI Workflow Builder

### ⚡ Automate Smarter. Work Better. Scale Faster.

</div>
