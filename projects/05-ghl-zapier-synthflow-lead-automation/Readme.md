<div align="center">

# 🤖 AI Lead Qualification & Automation

**GoHighLevel + Zapier + Synthflow: lead follow-up driven by voice agent call outcomes.**

![GoHighLevel](https://img.shields.io/badge/GoHighLevel-171717?style=for-the-badge)
![Zapier](https://img.shields.io/badge/Zapier-FF4A00?style=for-the-badge&logo=zapier&logoColor=white)
![Synthflow](https://img.shields.io/badge/Synthflow-6D00CC?style=for-the-badge)
![Webhooks](https://img.shields.io/badge/Webhooks-444444?style=for-the-badge)

</div>

---

## 📌 Project Overview

An automated lead management system that connects an AI voice agent with CRM workflows. **Synthflow** handles the voice conversation and sends call completion data to **Zapier** through webhooks. Zapier evaluates the outcome and routes it to the right **GoHighLevel** workflow, which manages contact creation, tagging, conditional checks and automated SMS.

## 🔄 Automation Flow

```mermaid
flowchart LR
    A["🤖 Synthflow Voice Agent"] --> B["📞 Call Completed"]
    B --> C["⚡ Zapier Webhook"]
    C --> D{"🔀 Lead Qualification"}
    D -->|Lead says yes| E["✅ GHL Interested Workflow"]
    D -->|Not interested| F["🚫 GHL Not Interested Workflow"]
    E --> G["💬 Automated SMS"]
    F --> G
```

## 🛠️ Technology Stack

| Area | Used |
|---|---|
| **CRM** | GoHighLevel |
| **Integration** | Zapier |
| **AI Voice Agent** | Synthflow |
| **Communication** | SMS |
| **Method** | Webhooks and HTTP requests |

---

## ⚙️ System Architecture

### 01. Zapier Lead Routing
Receives incoming lead information and separates prospects into two paths, each with conditional filtering followed by webhook delivery:

- **Lead Says Yes:** interested prospects
- **Lead Not Interested:** non-interested prospects

![Zapier Lead Routing](01-zapier-lead-routing.PNG)

### 02. GoHighLevel: Interested Lead Workflow
Processes interested leads received through the inbound webhook.

- Receive inbound webhook data
- Create or process the contact
- Apply the Synthflow lead tag
- Wait and evaluate contact conditions
- Trigger automated SMS

![GoHighLevel: Interested Lead Workflow](02-ghl-interested-lead-workflow.PNG)

### 03. GoHighLevel: Not Interested Lead Workflow
Handles prospects the AI voice agent identified as not interested.

- Receive lead information through webhook
- Create or process the contact
- Apply a Not Interested Lead tag
- Evaluate contact conditions
- Trigger the relevant SMS follow-up

![GoHighLevel: Not Interested Lead Workflow](03-ghl-not-interested-workflow.PNG)

### 04. Synthflow: Call Completed Workflow
Uses the Synthflow call completion event to start the integration.

- Detect completed AI voice calls
- Trigger an HTTP request
- Send call information to the connected automation system

![Synthflow: Call Completed Workflow](04-synthflow-call-completed.PNG)

### 05. Synthflow + Zapier Integration
Connects Synthflow call outcomes with Zapier's conditional routing.

- Receive call completion data
- Split leads into qualification paths
- Apply path conditions and filters
- Send lead data through webhooks to GoHighLevel

![Synthflow + Zapier Integration](05-synthflow-zapier-integration.PNG)

---

## ✨ Key Features

- AI voice agent integration and automated lead qualification
- Webhook-based data transfer and conditional lead routing
- Separate interested and not-interested workflows
- GoHighLevel contact management, tagging and SMS
- Multi-platform workflow integration

## 🎯 Project Focus

`GoHighLevel Workflows` `Zapier Paths` `Synthflow AI Voice` `Webhooks & HTTP Requests` `Lead Qualification` `CRM Routing` `Cross-Platform Automation`

---

<div align="center">

**Developed by [Gulraiz Arshad](https://github.com/arshadgulraiz)**  
CRM Specialist | Automation Expert | AI Workflow Builder

### ⚡ Automate Smarter. Work Better. Scale Faster.

</div>
