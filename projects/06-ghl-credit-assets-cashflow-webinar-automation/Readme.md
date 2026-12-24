<div align="center">

# 🎓 Credit Assets Cashflow: Webinar Funnel & Automation

**A GoHighLevel landing page, registration system and multi-stage email and SMS reminder sequence.**

![GoHighLevel](https://img.shields.io/badge/GoHighLevel-171717?style=for-the-badge)
![Funnel](https://img.shields.io/badge/Webinar-Funnel-C9A227?style=for-the-badge)
![Email](https://img.shields.io/badge/Email-Automation-0A66C2?style=for-the-badge)
![SMS](https://img.shields.io/badge/SMS-Automation-16A34A?style=for-the-badge)

</div>

---

## 📌 Project Overview

A complete marketing funnel and webinar automation system built for **Credit Assets Cashflow**. It combines a professionally designed credit education landing page, lead capture, registration automation and scheduled email and SMS reminders. The goal was a streamlined registration experience with automated communication for prospective attendees.

## 🎯 Project Objectives

- Design a professional webinar landing page
- Present credit education information and workshop benefits
- Capture registrations through an integrated form
- Organize registered contacts automatically
- Send registration confirmations
- Build a multi-stage reminder sequence
- Reduce manual follow-up and improve attendee engagement

## 🔄 Automation Flow

```mermaid
flowchart LR
    A["🌐 Landing Page"] --> B["📝 Registration Form"]
    B --> C["🏷️ Tag Contact"]
    C --> D["⏳ Wait 50 seconds"]
    D --> E["📧 Email and 💬 SMS Confirmation"]
    B --> F["⏰ Reminder Sequence"]
```

---

## 🌐 Website & Funnel Development

### Landing Page Sections

1. Navigation and primary registration CTA
2. Hero section and workshop introduction
3. Workshop learning objectives
4. Credit education benefits
5. Credit profile educational section
6. Instructor introduction and biography
7. Webinar information and countdown timer
8. Frequently Asked Questions
9. Final registration CTA
10. Registration popup

### Registration Form

Collects **full name, phone number, email address** and **communication and terms consent**. The form is the entry point for the automated registration process.

---

## ⚙️ Automation Architecture

### Workflow 1: Webinar Registration

**Trigger:** Webinar registration form submitted

1. Detect form submission
2. Apply the registered contact tag
3. Wait 50 seconds
4. Send automated email
5. Send automated SMS

**Purpose:** Organize new registrants and start post-registration communication.

### Workflow 2: Webinar Reminders

**Trigger:** Webinar registration form submitted

| ⏰ Timing | 💬 Communication |
|---|---|
| 2 days before | SMS + Email |
| 1 day before | SMS + Email |
| 6 hours before | SMS + Email |
| 1 hour before | SMS + Email |
| 15 minutes before | SMS + Email |

Each stage uses a timed wait followed by the matching communication actions.

**Purpose:** Keep registered attendees informed and remind them about the upcoming session.

---

## 🛠️ Technology Stack

`GoHighLevel` `Funnel Builder` `GHL Forms` `Workflow Automation` `Email Automation` `SMS Automation` `Contact Management` `Custom CSS`

## 🎨 Design & Branding

- Black background with gold typography and accents
- Green CTA buttons and highlights
- Consistent branding and a clear, registration-focused layout

## 📦 Key Deliverables

- Complete webinar landing page
- Registration popup and lead capture form
- Registration confirmation workflow
- Contact tagging and organization
- Multi-stage reminder workflow
- Automated email and SMS communication

---

## 📸 Screenshots

### 🌐 Landing Page

![Landing page section 1](Home1.png)

![Landing page section 2](Home2.png)

![Landing page section 3](Home3.png)

![Landing page section 4](Home4.png)

![Landing page section 5](Home5.png)

![Landing page section 6](Home6.png)

![Landing page section 7](Home7.png)

![Landing page section 8](Home8.png)

![Landing page section 9](Home9.png)

### 📝 Registration Popup

![Registration popup](Contact-%20Popup.png)

### 📝 Webinar Registration Workflow

![Webinar registration workflow](CAC%20webinar.png)

### ⏰ Webinar Reminder Workflow

![Complete webinar reminder workflow](webinar-reminder-complete.png)

<details>
<summary><b>🔍 Click to view zoomed sections</b></summary>

![Reminder workflow part 1](Wbinar%20Reminder%201.1.png)

![Reminder workflow part 2](Wbinar%20Reminder%201.2.png)

![Reminder workflow part 3](Wbinar%20Reminder%201.3.png)

![Reminder workflow part 4](Wbinar%20Reminder%201.4.png)

</details>

---

---

**Category:** CRM Development • Marketing Automation • Webinar Funnel • Lead Generation

> **Note:** This repository documents the implemented project and its workflow structure. Live integrations and message delivery depend on the configured GHL account and connected services.

<div align="center">

**Developed by [Gulraiz Arshad](https://github.com/arshadgulraiz)**  
CRM Specialist | Automation Expert | AI Workflow Builder

### ⚡ Automate Smarter. Work Better. Scale Faster.

</div>
