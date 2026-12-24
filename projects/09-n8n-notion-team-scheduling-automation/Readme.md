<div align="center">

# 📅 Dynamic Team Scheduling & Notion Availability Automation

**An n8n workflow that processes fixed and variable employee schedules and syncs them to a centralized Notion roster.**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Schedule](https://img.shields.io/badge/Monthly-Scheduled-0A66C2?style=for-the-badge)

</div>

---

## 📌 Project Overview

Managing team availability gets complicated when employees have different working arrangements, changing schedules and individual days off. This project automates collecting, processing and organizing that information with **n8n and Notion**.

The workflow reads employee records from a Notion database, separates team members by scheduling arrangement, processes their availability with JavaScript and writes the combined results to a central Notion roster. It reduces manual scheduling work and keeps monthly team availability organized.

## 🎯 Business Problem

The client needed one scheduling system for a team with different working arrangements. The main challenges were:

- Team members working on different days
- Employees with fixed and variable schedules
- Changes in individual working hours and different days off
- Keeping accurate monthly availability records
- Avoiding repetitive manual updates in Notion
- Organizing all schedules in one calendar

## 💡 Solution

An n8n workflow that:

1. Runs automatically every month at 8:00 AM
2. Calculates the month's start and end dates
3. Retrieves employee records from the Notion Team Members database
4. Filters out records with missing names
5. Separates fixed-schedule and variable-schedule employees
6. Processes each group with dedicated JavaScript logic
7. Merges the results
8. Creates the records in the Notion Roster database

## 🔄 Workflow Architecture

```mermaid
flowchart TD
    A["⏰ Every Month 8 a.m."] --> B["📆 MonthStart and MonthEnd"]
    B --> C["🗂️ Team Members DB: Notion"]
    C --> D{"Normalization for null names"}
    D --> E{"Splitting fixed members"}
    D --> F{"Splitting variable members"}
    E --> G["{ } Function Node: Fixed Members"]
    F --> H["🗂️ Monthly Availability DB: Notion"]
    H --> I["{ } Function Node: Variable Members"]
    G --> J["🔀 Merge"]
    I --> J
    J --> K["📅 Roster DB: Create Notion Page"]
```

### Node-by-node breakdown

1. **Every Month 8 a.m.:** a schedule trigger starts the workflow monthly.
2. **MonthStart & MonthEnd:** sets the start and end dates of the scheduling month, which defines the date range for availability.
3. **Team Members DB:** a Notion node retrieves employee scheduling information.
4. **Normalization for null Name:** a conditional check handles records with missing names before processing continues.
5. **Splitting fixed members / Splitting variable members:** two conditional nodes route employees into their branches.
   - **Fixed members:** predefined working schedules go straight to `Function Node (Fixed Members)`, which builds the monthly availability records.
   - **Variable members:** a second Notion node, `Monthly Availability DB`, retrieves individually configured availability. `Function Node (Variable Members)` then transforms it into records.
6. **Merge:** combines both branches into one dataset.
7. **Roster DB:** a Notion node creates the final records in the destination database, which supports the centralized monthly calendar.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| **n8n** | Workflow orchestration and automation |
| **Notion API** | Reading the Team Members and Monthly Availability databases, and creating Roster records |
| **JavaScript (Function nodes)** | Scheduling logic and data transformation |
| **Schedule Trigger** | Monthly execution |
| **If nodes** | Null-name check and schedule branching |
| **Merge node** | Combining the fixed and variable branches |

## ✨ Key Features

- **Monthly automation:** the process starts on its own every month
- **Dynamic scheduling:** supports different employee working arrangements
- **Fixed and variable schedule processing:** separate logic for each type
- **Data validation:** records with missing names are handled before processing
- **Multi-branch architecture:** keeps scheduling logic organized
- **Centralized calendar:** team schedules consolidated in one Notion database
- **Reduced manual work:** removes repetitive monthly scheduling updates

---

## 📸 Project Screenshots

### 1. n8n Automation Workflow

The complete workflow: monthly trigger, data retrieval, schedule separation, JavaScript processing, merge and Notion integration.

![n8n team scheduling workflow](notion-team-scheduling/N8n.png)

### 2. Notion Team Availability Calendar

The centralized Notion calendar gives a monthly overview of team scheduling.

![Notion team calendar](notion-team-scheduling/Notion.png)

---

## 📈 Business Value

- Reduced manual scheduling operations
- Better visibility into employee availability
- Centralized team scheduling information
- Better handling of different working arrangements
- A more structured monthly scheduling process
- Less repetitive administrative work

## 🔐 Implementation Notes

This repository documents the workflow architecture and implementation approach. Notion credentials, API tokens and private client information are not included.

The workflow runs on its monthly schedule. Immediate synchronization of individual employee changes would need an additional change-detection trigger.

---

**Platform:** n8n • **Database:** Notion • **Type:** Scheduled, multi-branch workflow  
**Core Capabilities:** Fixed and variable scheduling, data transformation, availability processing, Notion integration

<div align="center">

**Developed by [Gulraiz Arshad](https://github.com/arshadgulraiz)**  
CRM Specialist | Automation Expert | AI Workflow Builder

### ⚡ Automate Smarter. Work Better. Scale Faster.

</div>
