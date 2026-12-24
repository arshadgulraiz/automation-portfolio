 <div align="center">

# 🏢 Buildium → Facebook Real Estate Auto-Posting Automation

**An n8n automation that receives property listing data from Buildium, processes listing information, and integrates with Facebook Graph API for social media publishing.**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white) ![Buildium](https://img.shields.io/badge/Buildium-Property_Management-245A83?style=for-the-badge) ![Facebook](https://img.shields.io/badge/Facebook_Graph_API-1877F2?style=for-the-badge&logo=facebook&logoColor=white) ![API](https://img.shields.io/badge/API_Integration-333333?style=for-the-badge) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>

---

## 📌 Project Overview

A webhook-driven real estate automation workflow designed to connect Buildium property management data with Facebook publishing operations.

The system receives incoming listing information, formats the data, prepares API requests, and uses Facebook Graph API to handle publishing operations.

It also includes conditional post-status checking and an optional email notification route for handling publishing failures.

---

## ⚙️ Workflow Architecture

```mermaid
flowchart LR
    A["📩 Buildium Webhook"] --> B["✏️ Format Listing Data"]
    B --> C["⚙️ Set Workflow Data"]
    C --> D["🌐 HTTP Request"]
    D --> E["📘 Facebook Graph API"]
    E --> F["📘 Facebook Graph API Branch"]
    E --> G["🌐 HTTP Request"]
    G --> H{"Check if Post Failed"}
    H --> I["📧 Optional Email Notification"]
```

---

## 🔄 Workflow Breakdown

### 1. Buildium Webhook – Incoming Data Reception

Receives property-related information from Buildium through a webhook and initiates the automation process.

**Key Functions:**
- Webhook-based data reception.
- Incoming listing event handling.
- Workflow initiation.

### 2. Format Listing Data

Processes the incoming information and prepares listing data for subsequent workflow operations.

**Key Functions:**
- Data formatting.
- Field organization.
- Structured data preparation.

### 3. Set Workflow Data

Uses a Set node to prepare and organize the values required for the API integration.

### 4. HTTP Request – API Communication

Sends the prepared information to the configured API endpoint.

### 5. Facebook Graph API Integration

Uses Facebook Graph API to perform Facebook publishing operations.

The workflow also includes an additional Facebook Graph API branch for a separate publishing operation.

### 6. Post-Status Checking

Includes a conditional check to identify whether the publishing process encounters a failure.

### 7. Optional Email Notification

An optional email notification path is included for reporting publishing errors.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| **n8n** | Workflow automation |
| **Buildium** | Property management data source |
| **Webhooks** | Incoming data reception |
| **JavaScript** | Data formatting and transformation |
| **HTTP Requests** | API communication |
| **Facebook Graph API** | Facebook publishing integration |
| **Conditional Logic** | Post-status checking |
| **Email Integration** | Optional error notifications |

---

## ✨ Key Features

- Webhook-based property data reception.
- Automated listing data processing.
- Structured workflow data preparation.
- Facebook Graph API integration.
- Multiple publishing branches.
- Conditional post-failure checking.
- Optional email notification.
- End-to-end API workflow design.

---

## 🎯 Project Objectives

- Connect property management operations with social media workflows.
- Reduce repetitive listing data preparation.
- Streamline API-based publishing operations.
- Introduce conditional publishing checks.
- Provide an optional error notification mechanism.
- Demonstrate practical real estate workflow automation.

---

## 💼 Business Value

This project demonstrates how property management information can be connected to social media publishing workflows.

It provides a foundation for reducing manual data handling, streamlining publishing operations, and improving visibility into workflow failures.

---

## 💡 Skills Demonstrated

`n8n Workflow Development` `Buildium Integration` `Webhook Automation` `Facebook Graph API` `REST API Integration` `JavaScript Data Processing` `Conditional Logic` `Error Handling` `Social Media Automation` `End-to-End Workflow Design`

---

## 📸 Workflow Screenshot

<div align="center">

![Buildium Facebook Auto Posting Workflow](buildium-facebook-auto-posting/N8n%20Buildium%20Facebook.PNG)

</div>
<div align="center">

**Category:** Real Estate & Social Media Automation

**Platform:** n8n

**Integration:** Buildium + Facebook Graph API

**Implementation:** Webhook-Based Automation

---

**Developed by [Gulraiz Arshad](https://github.com/arshadgulraiz)**

CRM Specialist | Automation Expert | AI Workflow Builder

### ⚡ Automate Smarter. Work Better. Scale Faster.

</div>
