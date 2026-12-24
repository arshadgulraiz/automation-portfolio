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
```

### 2. Webhook to Facebook Pages

```mermaid
flowchart TD
    A["Incoming Content"] --> B["Custom Webhook"]
    B --> C{"Image exists?"}
    C -->|Yes| D["Facebook Pages: Create a Post with Photos"]
    C -->|No| E["Facebook Pages: Create a Post"]
```

---

## ⚙️ Workflow 01: Webhook to Google Sheets

**Objective:** Automatically capture incoming webhook data in a Google Sheets spreadsheet.

**Workflow sequence**

1. A custom webhook receives incoming data.
2. The received information is passed to Google Sheets.
3. The Google Sheets module adds the data as a new row.

### Scenario Screenshot

![Make.com Webhook to Google Sheets scenario](make/integration-weebhook-googleservices.png)

---

## 📣 Workflow 02: Webhook to Facebook Pages

**Objective:** Automate Facebook Page publishing based on whether the incoming content includes an image.

**Workflow sequence**

1. A custom webhook receives the content.
2. An If-else router checks whether an image exists.
3. If an image exists, the workflow uses **Create a Post with Photos**.
4. If an image does not exist, the workflow uses **Create a Post**.

### Scenario Screenshot

![Make.com Webhook to Facebook Pages scenario](make/integration-webhook.png)

---

## 🛠️ Technology Stack

| Tool | Purpose |
|---|---|
| **Make.com** | Workflow automation and scenario orchestration |
| **Custom Webhooks** | Receive and trigger incoming data |
| **Google Sheets** | Store incoming information in spreadsheet rows |
| **Facebook Pages** | Publish posts with or without photos |
| **Conditional Routing** | Direct content to the appropriate publishing action |

---

## 💡 Key Capabilities Demonstrated

- Custom webhook configuration
- Webhook-triggered automation
- Google Sheets integration and row creation
- Facebook Pages integration
- Conditional If-else routing
- Image-presence checks
- Automated publishing paths
- Multi-app workflow orchestration

---

## 🏁 Project Outcome

Two practical Make.com scenarios connecting incoming webhook data with business applications. One captures information in Google Sheets, while the other routes content to the correct Facebook publishing action depending on image availability.

---

<div align="center">

**Built by [Gulraiz Arshad](https://github.com/arshadgulraiz)** | [LinkedIn](https://www.linkedin.com/in/gulraiz-arshad-crm/)

</div>
