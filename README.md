
# AI Lead Qualification & Follow-up Automation

### AI-powered lead scoring, qualification, personalized follow-up, and real-time sales notification built with n8n.

<p align="center">
  <strong>Capture → Analyze → Score → Validate → Personalize → Notify → Log</strong>
</p>

---

## Overview

**AI Lead Qualification & Follow-up Automation** is an end-to-end lead management workflow designed to automate the repetitive work involved in evaluating and responding to inbound prospects.

Instead of requiring a sales team to manually review every submission, the system uses AI and deterministic business rules to analyze each lead, assign a qualification score, determine lead temperature, generate an appropriate follow-up response, and immediately alert the team when a high-value prospect is detected.

The workflow combines **AI reasoning with rule-based validation**, ensuring that automation is not dependent solely on an LLM's judgment.

### The result

A lead can move from:

> **Form Submission → AI Qualification → Business Validation → Personalized Email → CRM-style Logging → Real-Time Sales Alert**

without requiring manual processing at every stage.

---

## Why This Project Matters

Lead response speed directly affects the opportunity to convert qualified prospects.

Traditional workflows often look like:

```text
New Lead
   ↓
Someone checks the form
   ↓
Someone evaluates the lead
   ↓
Someone decides priority
   ↓
Someone writes an email
   ↓
Someone notifies sales
   ↓
Someone records the lead
````

This introduces delays and creates opportunities for high-value leads to be overlooked.

This project transforms that process into:

```text
                    ┌─────────────────┐
                    │   Lead Intake   │
                    └────────┬────────┘
                             ↓
                    ┌─────────────────┐
                    │ Data Normalize  │
                    └────────┬────────┘
                             ↓
                    ┌─────────────────┐
                    │  AI Analysis    │
                    └────────┬────────┘
                             ↓
                    ┌─────────────────┐
                    │ Score + Classify│
                    └────────┬────────┘
                             ↓
                    ┌─────────────────┐
                    │ Business Rules  │
                    └────────┬────────┘
                             ↓
              ┌──────────────┴──────────────┐
              ↓                             ↓
       Follow-up Email                Hot Lead?
              ↓                             ↓
       Google Sheets                  Telegram Alert
```

---

# Key Capabilities

| Capability                | Description                                            |
| ------------------------- | ------------------------------------------------------ |
| 🤖 AI Qualification       | Analyzes lead quality and business fit                 |
| 📊 Lead Scoring           | Assigns a score from 0–100                             |
| 🌡️ Lead Temperature      | Classifies leads as Hot, Warm, or Cold                 |
| ✅ Rule Validation         | Applies deterministic business rules after AI analysis |
| ✉️ Personalized Follow-up | Generates context-aware email responses                |
| 🔥 Hot Lead Detection     | Identifies high-priority prospects automatically       |
| 📲 Real-Time Alerts       | Sends hot-lead notifications through Telegram          |
| 📑 Lead Logging           | Stores structured lead data in Google Sheets           |
| 🆔 Lead Identification    | Generates unique Lead IDs                              |
| 🛡️ Fallback Handling     | Prevents missing values from producing `undefined`     |

---

# Workflow Architecture

```text
┌───────────────────────┐
│  01 Lead Form Trigger │
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│ 02 Normalize Lead Data│
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│ 03 Generate Lead ID   │
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│ 04 AI Lead             │
│    Qualification       │
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│ 05 Parse AI            │
│    Qualification       │
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│ 06 Business Rules      │
│    Validation          │
└───────────┬───────────┘
            │
            ▼
┌───────────────────────┐
│ 07 Prepare Follow-up  │
└───────────┬───────────┘
            │
            ├──────────────────────┐
            ▼                      ▼
┌───────────────────────┐   ┌───────────────────────┐
│ 08 Send Follow-up     │   │ 10 Is Hot Lead?       │
│    Email              │   └───────────┬───────────┘
└───────────┬───────────┘               │
            │                           ▼
            │                  ┌────────────────────┐
            │                  │ Notify Team        │
            │                  │ Telegram           │
            │                  └────────────────────┘
            ▼
┌───────────────────────┐
│ 09 Log Lead           │
│    Google Sheets      │
└───────────────────────┘
```

---

# Lead Qualification Pipeline

## 01 — Lead Intake

The workflow accepts structured lead information such as:

```text
Full Name
Email
Company
Job Title
Phone
Website
Project Type
Project Description
Main Challenge
Budget
Timeline
Decision Maker
Preferred Contact Method
```

---

## 02 — Data Normalization

Incoming form data is normalized before entering the AI pipeline.

This creates a consistent internal data structure and reduces downstream field-mapping problems.

---

## 03 — Unique Lead Identification

Every submission receives a unique Lead ID.

Example:

```text
LEAD-JOHNMART-1787074382493
```

This identifier can be used across:

* Email communication
* Google Sheets
* Internal notifications
* Future CRM integrations

---

# AI Qualification Engine

The AI evaluates the lead across multiple dimensions:

### Business Fit

Does the prospect's business need align with the service being offered?

### Project Fit

Does the requested project match the capabilities of the automation team?

### Budget

Is the stated budget realistic for the requested scope?

### Timeline

How urgent is the project?

### Decision Authority

Is the person submitting the form involved in the final purchasing decision?

### Pain-Point Severity

How significant is the problem the prospect is attempting to solve?

### Conversion Probability

How likely is the lead to progress toward a sales conversation?

---

# Lead Scoring

The system converts the qualification analysis into a structured score.

Example:

```text
Lead Score:            85 / 100
Lead Temperature:      Hot
Qualification Status:  Qualified
Priority:              High
Conversion Probability: 0.85
```

### Lead Temperature

```text
🔥 HOT
High-value / high-intent prospect
→ Immediate human follow-up

🟡 WARM
Potentially valuable prospect
→ Personalized follow-up

🔵 COLD
Low immediate buying intent
→ Nurture / acknowledgment
```

---

# AI + Business Rules

One of the important engineering decisions in this workflow is **not relying entirely on AI output**.

The pipeline follows:

```text
AI Analysis
     ↓
Structured Parsing
     ↓
Business Rule Validation
     ↓
Final Qualification
```

This provides a deterministic validation layer around probabilistic AI output.

For example:

```text
AI Temperature
      ↓
Business Rules
      ↓
Final Temperature
      ↓
Hot Lead Detection
```

This makes the workflow more suitable for real business automation than simply sending an LLM response directly into an action.

---

# Dynamic Follow-up Engine

The follow-up message changes according to lead temperature.

### 🔥 Hot

**Objective:** Move the prospect toward direct human interaction.

Example:

```text
Hi John Martinez,

Thank you for reaching out about your AI Automation project.

We've reviewed the information you provided and believe there may be a strong fit for what you're looking to accomplish.

Because of the nature and timeline of your project, we'd recommend discussing your requirements with our team directly.

We'll be in touch shortly.

Best,
Automation Team
```

---

### 🟡 Warm

**Objective:** Continue qualification and gather additional project information.

The message dynamically references the prospect's:

* Project type
* Main challenge
* Timeline
* Requirements

---

### 🔵 Cold

**Objective:** Maintain the relationship without aggressive sales messaging.

The system acknowledges the inquiry and informs the prospect that the requirements will be reviewed.

---

# Real-Time Hot Lead Detection

When:

```text
Final Temperature = Hot
```

the workflow routes the lead to the internal notification system.

Example:

```text
🔥 HOT LEAD

Lead ID: LEAD-JOHNMART-1787074382493

Name: John Martinez
Company: GrowthScale Solutions
Email: john.martinez@example.com

Project: AI Automation

Score: 85/100
Priority: High
Status: Qualified

Budget: $2,500–$5,000
Timeline: Immediately

Decision Maker:
Yes, I make the final decision

AI Reasoning:
Strong business and project fit with an urgent
requirement and direct decision-maker involvement.

Recommended Action:
Immediate human contact for a discovery call.
```

The sales team can therefore react without waiting for someone to manually inspect the lead database.

---

# Data Persistence

Every lead can be logged into Google Sheets with structured information.

Example:

| Field                  | Value                         |
| ---------------------- | ----------------------------- |
| Lead ID                | `LEAD-JOHNMART-1787074382493` |
| Name                   | John Martinez                 |
| Company                | GrowthScale Solutions         |
| Project                | AI Automation                 |
| Score                  | 85                            |
| Temperature            | Hot                           |
| Status                 | Qualified                     |
| Priority               | High                          |
| Budget                 | $2,500–$5,000                 |
| Timeline               | Immediately                   |
| Conversion Probability | 0.85                          |

This creates a lightweight lead-management layer that can later be connected to a dedicated CRM.

---

# Engineering Highlights

This project demonstrates more than basic workflow automation.

### AI Orchestration

Integrates AI reasoning into a deterministic automation pipeline.

### Structured Data Processing

Transforms unstructured AI responses into structured fields used by downstream nodes.

### Conditional Routing

Uses lead temperature and qualification results to determine the next action.

### Dynamic Personalization

Generates messages using data from the actual lead rather than static templates.

### Business Rule Validation

Adds deterministic logic after AI classification.

### Error Prevention

Uses fallback expressions to prevent missing fields from producing:

```text
undefined
null
```

Example:

```javascript
${$json["Company"] || "N/A"}
```

### Multi-System Integration

Connects multiple services into a single business process:

```text
Form
 ↓
n8n
 ↓
AI
 ↓
Gmail
 ↓
Google Sheets
 ↓
Telegram
```

---

# Technology Stack

### Automation

**n8n**

### AI

**LLM-based qualification and classification**

### Communication

**Gmail**
**Telegram Bot**

### Data

**Google Sheets**

### Development

**JavaScript**
**JSON**
**n8n Expressions**

---

# Example End-to-End Scenario

### Incoming Lead

```text
John Martinez
Chief Operations Officer
GrowthScale Solutions

Project:
AI Automation

Budget:
$2,500–$5,000

Timeline:
Immediately

Decision Maker:
Yes
```

### AI Evaluation

```text
Business Fit:          Excellent
Project Fit:           High
Pain Severity:         High
Decision Authority:    High
Conversion Probability: 85%
```

### Final Qualification

```text
Score:       85/100
Temperature: Hot
Status:      Qualified
Priority:    High
```

### Automated Actions

```text
                  ┌───────────────┐
                  │ Qualified Lead│
                  └───────┬───────┘
                          │
             ┌────────────┼────────────┐
             ↓            ↓            ↓
          Email       Google Sheets  Telegram
        Follow-up        Logging      Alert
             │            │            │
             └────────────┼────────────┘
                          ↓
                  Human Sales Contact
```

---

# Business Value

This automation is designed to help organizations:

* Reduce manual lead-review workload
* Improve response speed
* Prioritize high-value opportunities
* Standardize lead qualification
* Reduce missed opportunities
* Automate repetitive communication
* Give sales teams real-time visibility
* Create a centralized lead history
* Scale inbound lead processing

---

# Project Structure

```text
AI-Lead-Qualification-Follow-up-Automation/
│
├── workflow/
│   └── ai-lead-qualification.json
│
├── screenshots/
│   ├── workflow-overview.png
│   ├── lead-form.png
│   ├── ai-qualification.png
│   ├── follow-up-email.png
│   ├── hot-lead-alert.png
│   └── google-sheets.png
│
├── docs/
│   └── architecture.md
│
├── .gitignore
└── README.md
```

---

# Setup

## Requirements

* n8n
* AI provider/API
* Gmail account
* Google Sheets
* Telegram Bot

## Import

Import the workflow JSON into your n8n instance:

```text
n8n
→ Workflows
→ Import from File
```

## Configure Credentials

Connect the required credentials for:

```text
AI Provider
Gmail
Google Sheets
Telegram
```

## Test

Submit a test lead and verify:

```text
Lead Intake
   ↓
AI Qualification
   ↓
Business Validation
   ↓
Follow-up
   ↓
Google Sheets
   ↓
Hot Lead Detection
   ↓
Telegram Notification
```

---

# Security

Never commit credentials or secrets.

```gitignore
.env
.env.*
credentials.json
*.key
*.pem
```

Keep all API keys, OAuth credentials, bot tokens, and private webhook URLs outside the repository.

---

# Future Improvements

### CRM Integration

Connect qualified leads directly to:

```text
HubSpot
Salesforce
Pipedrive
```

### Automated Scheduling

Allow hot leads to automatically book discovery calls.

### Lead Analytics

Build a dashboard for:

* Conversion rate
* Lead temperature distribution
* Average lead score
* Response time
* Qualified vs unqualified leads

### AI Sales Assistant

Extend the system to:

* Generate discovery questions
* Summarize conversations
* Recommend next actions
* Draft proposals
* Generate CRM notes

### Human-in-the-Loop

Add approval gates before:

* High-value proposals
* Pricing communication
* Contract generation
* Major outbound campaigns

---

# What I Built

This project demonstrates my ability to design and implement **AI-powered business automation systems**, rather than isolated AI prompts or simple API integrations.

The architecture combines:

```text
AI Reasoning
      +
Business Logic
      +
Workflow Orchestration
      +
API Integrations
      +
Human Escalation
      =
Production-Oriented Automation
```

The key design principle is simple:

> **Automate repetitive decisions, preserve human control over high-value decisions.**

---

# Author

## Belio Sinangote

**AI Automation Specialist | n8n Workflow Developer**

Focused on building AI-powered automation systems that connect **LLMs, business logic, APIs, and operational workflows**.

### Core Technologies

`n8n` `AI Automation` `LLM Integration` `JavaScript` `JSON` `APIs` `Google Workspace` `Telegram` `Workflow Engineering`

---

## ⭐ Project Highlights

```text
AI Qualification
      │
      ├── Lead Scoring
      ├── Temperature Classification
      ├── Business Rule Validation
      ├── Personalized Communication
      ├── Hot Lead Detection
      ├── Real-Time Notification
      └── Structured Data Logging
```

**End-to-end automation. From the first form submission to the moment a salesperson is notified.**

```

### Why this version is stronger

The biggest improvement is that it **doesn't read like “I connected some n8n nodes.”** It presents the project as an actual **business automation system**.

For a recruiter, the strongest parts are:

- **Business problem → technical solution**
- **Architecture diagram**
- **AI + deterministic business rules**
- **Hot/Warm/Cold routing**
- **Human-in-the-loop design**
- **Real example with `85/100`, `Hot`, `Qualified`, `High`**
- **Engineering decisions**
- **Error prevention**
- **Future production improvements**

I would also put **3–5 screenshots/GIFs near the top** of the README—especially the full n8n workflow, AI qualification output, personalized email, and Telegram hot-lead alert. That will make the repository much more visually convincing to recruiters.
```
