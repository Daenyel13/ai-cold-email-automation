# AI Cold Email Automation

**From contact list to confirmed inbox.**

An approval-controlled outreach system built by Justine Daniel Cabawatan using n8n, Python, Gmail API and Luna, a private AI assistant.

[▶ Watch the live demonstration](https://youtu.be/_9_xalKwaxg)

## Business problem

Preparing individualized outreach emails from spreadsheets is repetitive and time-consuming. This project streamlines preparation and delivery while keeping the operator in control.

## Workflow

1. Upload an Excel contact list and specify the service offered.
2. Validate contacts and check duplicates and suppression records.
3. Generate personalized drafts using available contact information.
4. Review recipients, subjects and email bodies.
5. Approve the campaign before Gmail submission.
6. Receive a campaign status report.

## Architecture

```mermaid
flowchart TD
 A[Excel contact list] --> B[Luna Work Mode]
 B --> C[n8n draft workflow]
 C --> D[AI personalization]
 D --> E[Review and approval]
 E --> F[Gmail API]
 F --> G[Campaign reporting]
```

## Key features

- Supports independently gathered contact spreadsheets and Luna lead reports.
- Email is the required contact field; business and contact details support personalization.
- Optional deliverability verification, without representing unverified addresses as verified.
- Human approval before sending, duplicate prevention and suppression checks.
- Gmail submission tracking and Excel reporting.

## Technology stack

n8n · Python · Groq · Gmail API · SQLite · Docker · Excel · Luna

## Demonstration and scope

The video demonstrates the workflow through a controlled real email delivery. Gmail API acceptance alone does not guarantee inbox placement; the demonstration includes recipient-side confirmation. No bulk delivery or automated follow-up performance is claimed.

This repository is a public technical case study, not a distributable source-code package. Private implementation details and credentials are excluded.

## Related projects

- [AI Lead Generation & Qualification](https://github.com/Daenyel13/ai-lead-generation-qualification)
- [Luna AI Assistant](https://github.com/Daenyel13/luna-ai-assistant)

## Author

**Justine Daniel Cabawatan** — AI & Workflow Automation Specialist

[Portfolio](https://github.com/Daenyel13) · [LinkedIn](https://www.linkedin.com/in/justine-daniel-cabawatan-170345235/)
