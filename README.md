# AI Cold Email Automation

### Approval-Controlled Outreach System

**From contact list to confirmed inbox.**

An AI-powered outreach workflow that transforms Excel contact lists into personalized emails, with explicit human approval before Gmail delivery.

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71)
![Groq](https://img.shields.io/badge/Groq-AI_Inference-F55036)
![Python](https://img.shields.io/badge/Python-Backend-3776AB)
![Gmail](https://img.shields.io/badge/Gmail-API-EA4335)
![Status](https://img.shields.io/badge/Status-Working_Prototype-success)

---

## 📌 Project Overview

The system integrates Luna, a privately developed AI assistant, with n8n to prepare, review and send personalized outreach campaigns from structured contact spreadsheets.

## 🎯 Business Problem

Manual outreach requires reviewing contact lists, writing individual messages, checking previous recipients and tracking delivery outcomes. Repetitive work can also introduce duplicate messages and inconsistent personalization.

## 💡 Proposed Solution

A conversational, approval-controlled pipeline that accepts an Excel file, generates personalized drafts, presents them for review and submits approved messages through Gmail.

## ⚙️ Key Features

| Feature | Description |
|---|---|
| Excel integration | Accepts independently gathered contact lists and Luna lead reports |
| AI personalization | Uses available business and contact information to tailor drafts |
| Contact validation | Checks required email fields and available contact information |
| Duplicate prevention | Checks previous recipients and suppression records |
| Deliverability checks | Optional verification; unverified addresses are not represented as verified |
| Human approval | Reviews recipients, subjects and bodies before sending |
| Gmail integration | Submits approved messages through Gmail API |
| Campaign reporting | Tracks submission outcomes and produces an Excel report |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Excel Contact List] --> B[Luna Work Mode]
    B --> C[n8n Draft Workflow]
    C --> D[Contact Validation and Duplicate Checks]
    D --> E[AI Personalization]
    E --> F[Draft Review]
    F --> G{Human Approval}
    G -->|Approved| H[Gmail API]
    G -->|Not Approved| I[No Send]
    H --> J[Campaign Reporting]
    J --> K[Excel Report]
```

## 🎬 Video Demonstration

Watch the complete workflow, from uploading a contact list to reviewing personalized drafts, approving delivery and confirming receipt in a real inbox.

[![Watch the Video Demonstration](https://img.youtube.com/vi/_9_xalKwaxg/hqdefault.jpg)](https://youtu.be/_9_xalKwaxg)

*Click the thumbnail to watch the demonstration.*

## 🛠️ Technical Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Python | Backend and campaign processing |
| Groq | AI inference and personalization |
| Gmail API | Approved email submission |
| SQLite | Persistent campaign and recipient records |
| Excel | Contact input and campaign reporting |
| Docker | Self-hosted infrastructure |
| Luna | Conversational interface and workflow coordination |

## 🛡️ Reliability and Safety

- Explicit approval before sending.
- Duplicate and suppression checks.
- Reviewable recipients and message content.
- Campaign submission tracking.
- Optional deliverability verification.

Gmail API acceptance alone does not guarantee inbox placement. The controlled demonstration includes recipient-side confirmation.

## 💼 Business Applications

- B2B outreach preparation.
- Sales development workflows.
- Marketing agency prospecting.
- Personalized service introductions.
- Lead generation follow-through.

## 📈 Potential Business Benefits

- Reduced repetitive email preparation.
- More consistent personalization and reporting.
- Improved visibility into campaign outcomes.
- Human control over outbound communication.

## 🧪 Testing & Validation

| Demonstrated Step | Observed Result |
|---|---|
| Excel contact import | Successful |
| Personalized draft generation | Successful |
| Conversational approval | Successful |
| Gmail submission | Successful |
| Recipient inbox confirmation | Successful |
| Excel campaign report | Successful |

The demonstration uses a fictional business contact and a controlled test mailbox. No bulk delivery, conversion rate or automated follow-up performance is claimed.

## 📋 Project Status

**Working Prototype — End-to-End Demonstration Completed**

## 🔒 Security and Intellectual Property

This repository is a public technical case study. Private source code, workflow configurations, proprietary prompts, credentials and internal infrastructure details are intentionally excluded.

## 🔗 Related Projects

- [AI Lead Generation & Qualification](https://github.com/Daenyel13/ai-lead-generation-qualification)
- [Luna AI Assistant](https://github.com/Daenyel13/luna-ai-assistant)

## 👨‍💻 Author

**Justine Daniel Cabawatan**

AI & Workflow Automation Specialist

[Portfolio](https://github.com/Daenyel13) · [LinkedIn](https://www.linkedin.com/in/justine-daniel-cabawatan-170345235/)

**Work email:** [jdcabawatan@gmail.com](mailto:jdcabawatan@gmail.com)
