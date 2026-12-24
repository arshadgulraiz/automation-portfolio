<div align="center">

# 🔗 Make.com Webhook Integrations

**Automated data capture and Facebook publishing workflows powered by custom webhooks.**

![Make.com](https://img.shields.io/badge/Make.com-6D00CC?style=for-the-badge&logo=make&logoColor=white)
![Webhooks](https://img.shields.io/badge/Webhooks-Automation-5B5B5B?style=for-the-badge)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Facebook](https://img.shields.io/badge/Facebook_Pages-1877F2?style=for-the-badge&logo=facebook&logoColor=white)

</div>

---

## 🎯 Project Overview

This project contains two Make.com scenarios that use custom webhooks to receive incoming data and trigger automated actions.

- **Webhook to Google Sheets:** Receives incoming webhook data and adds a new row to Google Sheets.
- **Webhook to Facebook Pages:** Receives content through a webhook, checks whether an image exists, and routes the content to the appropriate Facebook publishing action.

The workflows demonstrate how webhooks, integrations and conditional routing can reduce manual work and connect different business tools.

## 🧩 Workflow Architecture

### 1. Webhook to Google Sheets

```mermaid
flowchart LR
    A["Incoming Data"] --> B["Custom Webhook"]
    B --> C["Google Sheets"]
    C --> D["Add a Row"]
