
# AI Lead Qualification & Follow-up Automation

An end-to-end **n8n automation workflow** that captures leads, evaluates them with AI, validates the qualification using business rules, sends personalized follow-up emails, logs lead information, and immediately notifies the team when a hot lead is detected.

---

## Workflow

```text
Lead Form
    │
    ▼
Normalize Lead Data
    │
    ▼
Generate Lead ID
    │
    ▼
AI Lead Qualification
    │
    ▼
Parse AI Qualification
    │
    ▼
Business Rules Validation
    │
    ├───────────────┐
    ▼               ▼
Prepare          Is Hot Lead?
Follow-up            │
    │                ▼
    ▼             Telegram
Send Email        Notification
    │
    ▼
Google Sheets
````

---

# Features

* Lead form intake
* Automatic lead ID generation
* AI-powered lead qualification
* Lead scoring from 0–100
* Lead temperature classification
* Qualification status
* Priority classification
* Business rules validation
* Personalized follow-up emails
* Hot lead detection
* Telegram team notifications
* Google Sheets lead logging
* Dynamic field mapping
* Fallback handling for missing values

---

# Workflow Nodes

## 1. Lead Form Trigger

Receives the lead information.

Required fields:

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
Preferred Contact
```

---

## 2. Normalize Lead Data

Converts the incoming form fields into a consistent structure for the rest of the workflow.

Example normalized fields:

```text
full_name
email
company
job_title
phone
website
project_type
project_description
main_challenge
budget
timeline
decision_maker
preferred_contact
```

---

## 3. Generate Lead ID

Creates a unique identifier for each lead.

Example:

```text
LEAD-JOHNMART-1787074382493
```

The Lead ID is used to identify the lead throughout the workflow.

---

## 4. AI Lead Qualification

The AI analyzes the submitted lead information.

The qualification considers:

```text
Business Fit
Project Fit
Budget
Timeline
Decision Authority
Pain Point Severity
Conversion Probability
```

The AI produces structured qualification information.

Example:

```text
Lead Score: 85
Lead Temperature: Hot
Qualification Status: Qualified
Priority: High
Conversion Probability: 0.85
```

---

## 5. Parse AI Qualification

Converts the AI response into structured data that can be used by the following n8n nodes.

Example:

```json
{
  "lead_score": 85,
  "lead_temperature": "Hot",
  "qualification_status": "Qualified",
  "priority": "High",
  "conversion_probability": 0.85
}
```

---

## 6. Business Rules Validation

Applies business rules to the AI qualification.

The workflow produces the final qualification values:

```text
Lead Score
Lead Temperature
Qualification Status
Priority
Recommended Action
AI Reasoning
Conversion Probability
Follow-up Strategy
Final Temperature
Follow-up Type
```

Example:

```text
Lead Score: 85
Final Temperature: Hot
Qualification Status: Qualified
Priority: High
```

---

# Lead Temperature

The workflow uses three lead temperatures.

| Temperature | Follow-up                 |
| ----------- | ------------------------- |
| Hot         | Immediate human follow-up |
| Warm        | Personalized follow-up    |
| Cold        | Nurture follow-up         |

---

# Follow-up Automation

## Hot Lead

When:

```text
Final Temperature = Hot
```

the workflow prepares an immediate human follow-up.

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

## Warm Lead

Warm leads receive a personalized follow-up based on the submitted project information.

The message can reference:

```text
Project Type
Main Challenge
Timeline
Project Requirements
```

---

## Cold Lead

Cold leads receive a basic acknowledgment confirming that their inquiry has been received.

---

# Hot Lead Notification

The workflow checks the final lead temperature.

If:

```text
Final Temperature = Hot
```

the lead is sent to the team through Telegram.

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

Decision Maker: Yes, I make the final decision

AI Reasoning:
This is a strong lead with an excellent business and project fit.

Recommended Action:
Immediate human contact for a discovery call.
```

---

# Google Sheets Logging

The workflow stores lead information in Google Sheets.

Example columns:

```text
Lead ID
Submitted At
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
Preferred Contact
Lead Score
AI Temperature
Qualification Status
Priority
Recommended Action
AI Reasoning
Conversion Probability
Follow-up Strategy
Final Temperature
Follow-up Type
```

---

# Technology

| Component           | Technology                   |
| ------------------- | ---------------------------- |
| Workflow Automation | n8n                          |
| AI Qualification    | AI / LLM                     |
| Lead Form           | Form Trigger                 |
| Email               | Gmail                        |
| Notifications       | Telegram                     |
| Lead Storage        | Google Sheets                |
| Workflow Logic      | n8n Expressions / JavaScript |
| Data Format         | JSON                         |

---

# Setup Guide

## Requirements

Before setting up the workflow, install or have access to:

* n8n
* An AI provider/API
* Gmail
* Google Sheets
* Telegram

---

# 1. Install n8n

You can use either a hosted n8n instance or a self-hosted installation.

After installation, open your n8n dashboard.

Example:

```text
http://localhost:5678
```

---

# 2. Create the Google Sheet

Create a new Google Sheet for storing leads.

Create the following columns:

```text
Lead ID
Submitted At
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
Preferred Contact
Lead Score
AI Temperature
Qualification Status
Priority
Recommended Action
AI Reasoning
Conversion Probability
Follow-up Strategy
Final Temperature
Follow-up Type
```

Keep the column names consistent with the fields used in the workflow.

---

# 3. Configure Google Sheets Credentials

In n8n:

```text
Settings
→ Credentials
→ Add Credential
→ Google Sheets OAuth2
```

Authenticate your Google account.

Allow n8n to access Google Sheets.

Return to the Google Sheets node and select the credential.

---

# 4. Create the Telegram Bot

Open Telegram and search for:

```text
@BotFather
```

Create a new bot.

Use:

```text
/newbot
```

Follow the instructions provided by BotFather.

You will receive a bot token.

Keep the token private.

---

# 5. Configure Telegram Credentials

In n8n:

```text
Settings
→ Credentials
→ Add Credential
→ Telegram
```

Enter the bot token.

Save the credential.

---

# 6. Get the Telegram Chat ID

Send a message to your Telegram bot or add the bot to the required group.

The Telegram node must have the correct Chat ID.

Use the Chat ID where you want hot-lead notifications to appear.

Example:

```text
5518864435
```

Do not publish your real Chat ID or bot credentials if they are private.

---

# 7. Configure Gmail

In n8n:

```text
Settings
→ Credentials
→ Add Credential
→ Gmail OAuth2
```

Authenticate your Gmail account.

Allow the required Gmail permissions.

Select the Gmail credential in the **Send Follow-up Email** node.

---

# 8. Configure the AI Provider

Create or connect your AI provider credential in n8n.

The AI node should receive the lead information from the previous nodes.

The qualification process should return structured information such as:

```json
{
  "lead_score": 85,
  "lead_temperature": "Hot",
  "qualification_status": "Qualified",
  "priority": "High",
  "conversion_probability": 0.85,
  "reasoning": "Strong business and project fit.",
  "recommended_action": "Immediate human contact.",
  "follow_up_strategy": "Schedule a discovery call."
}
```

---

# 9. Configure the Lead Form

Open the **Lead Form Trigger** node.

Create fields for:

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
Preferred Contact
```

Make sure the field names match the mapping used in the **Normalize Lead Data** node.

---

# 10. Configure Normalize Lead Data

The normalization step should map the form fields into predictable property names.

Example:

```javascript
{
  full_name: $json["Full Name"],
  email: $json["Email"],
  company: $json["Company"],
  job_title: $json["Job Title"],
  phone: $json["Phone"],
  website: $json["Website"],
  project_type: $json["Project Type"],
  project_description: $json["Project Description"],
  main_challenge: $json["Main Challenge"],
  budget: $json["Budget"],
  timeline: $json["Timeline"],
  decision_maker: $json["Decision Maker"],
  preferred_contact: $json["Preferred Contact"]
}
```

This prevents downstream nodes from depending on inconsistent form field names.

---

# 11. Configure Generate Lead ID

The workflow generates a unique Lead ID.

Example:

```text
LEAD-JOHNMART-1787074382493
```

The ID should be passed to all downstream nodes.

---

# 12. Configure AI Lead Qualification

Pass the normalized lead information to the AI node.

The AI should evaluate:

```text
Business Fit
Project Fit
Budget
Timeline
Decision Authority
Pain Point Severity
Conversion Probability
```

The output should be structured rather than plain conversational text.

---

# 13. Configure Parse AI Qualification

Parse the AI response into individual fields.

The workflow should produce values such as:

```text
lead_score
lead_temperature
qualification_status
priority
business_fit
project_fit
budget_assessment
timeline_assessment
decision_authority
pain_point_severity
conversion_probability
reasoning
recommended_action
follow_up_strategy
```

---

# 14. Configure Business Rules Validation

This node validates the AI qualification and produces the final lead classification.

Example:

```text
Final Temperature: Hot
Qualification Status: Qualified
Priority: High
```

These final fields should be used by downstream nodes rather than relying on the original AI response.

---

# 15. Configure Prepare Follow-up

The follow-up should change according to:

```text
Final Temperature
```

Example logic:

```javascript
{{
$json.final_temperature === "Hot"
  ? "Immediate Human Follow-up"
  : $json.final_temperature === "Warm"
  ? "Personalized Follow-up"
  : "Nurture Follow-up"
}}
```

For the email subject:

```javascript
{{
$json.final_temperature === "Hot"
  ? `Priority Project Inquiry — ${$json.company}`
  : $json.final_temperature === "Warm"
  ? `Following up on your ${$json.project_type} project`
  : `Thanks for reaching out, ${$json.full_name}`
}}
```

---

# 16. Prevent Undefined Values

Use fallback values when accessing optional fields.

Example:

```javascript
${$json.full_name || "N/A"}
```

Instead of:

```javascript
${$json.full_name}
```

For fields containing spaces, use bracket notation:

```javascript
${$json["Full Name"] || "N/A"}
```

This prevents messages such as:

```text
Company: undefined
Project: undefined
Status: undefined
```

---

# 17. Send Follow-up Email

Configure the Gmail node.

Use:

```text
To:
Lead Email

Subject:
Prepared Follow-up Subject

Message:
Prepared Follow-up Message
```

The email content should come from the **Prepare Follow-up** node.

---

# 18. Configure Google Sheets Logging

Open the **Log Lead to Google Sheets** node.

Select:

```text
Document
→ Your Lead Tracking Spreadsheet

Sheet
→ Your Lead Sheet
```

Map the workflow fields to the corresponding columns.

Example:

```text
Lead ID                 → Lead ID
Full Name               → Full Name
Email                   → Email
Company                 → Company
Project Type            → Project Type
Lead Score              → Lead Score
Final Temperature       → Final Temperature
Qualification Status    → Qualification Status
Priority                → Priority
Budget                  → Budget
Timeline                → Timeline
```

---

# 19. Configure Is Hot Lead

Create a condition that checks:

```text
Final Temperature
```

against:

```text
Hot
```

Condition:

```text
Final Temperature = Hot
```

Only hot leads should continue to the team notification branch.

---

# 20. Configure Telegram Notification

The Telegram message should use the final fields produced by the workflow.

Example:

```javascript
{{
`🔥 HOT LEAD

Lead ID: ${$json["Lead ID"] || "N/A"}

Name: ${$json["Full Name"] || "N/A"}

Company: ${$json["Company"] || "N/A"}

Email: ${$json["Email"] || "N/A"}

Project: ${$json["Project Type"] || "N/A"}

Score: ${$json["Lead Score"] || "N/A"}/100

Priority: ${$json["Priority"] || "N/A"}

Status: ${$json["Qualification Status\n"] || "N/A"}

Budget: ${$json["Budget"] || "N/A"}

Timeline: ${$json["Timeline"] || "N/A"}

Decision Maker: ${$json["Decision Maker"] || "N/A"}

AI Reasoning:
${$json["AI Reasoning"] || "N/A"}

Recommended Action:
${$json["Recommended Action"] || "N/A"}

This message was sent automatically with n8n`
}}
```

> If your field is normalized earlier in the workflow, use the normalized property instead, for example `$json.qualification_status`. Avoid relying on field names containing accidental newline characters.

---

# 21. Test the Workflow

Use a test lead such as:

```text
Full Name:
John Martinez

Email:
john.martinez@example.com

Company:
GrowthScale Solutions

Job Title:
Chief Operations Officer

Project Type:
AI Automation

Project Description:
We want to automate our lead intake, qualification,
CRM updates, and customer follow-up process.

Main Challenge:
Our sales team spends too much time manually
reviewing leads and sending follow-up emails.

Budget:
$2,500–$5,000

Timeline:
Immediately

Decision Maker:
Yes, I make the final decision

Preferred Contact:
Email
```

---

# 22. Verify the Workflow

After submitting the test form, verify each stage.

### Lead Form

```text
✓ Lead received
```

### Normalize Lead Data

```text
✓ Fields mapped correctly
```

### Generate Lead ID

```text
✓ Unique Lead ID generated
```

### AI Qualification

```text
✓ Lead evaluated
✓ Score generated
✓ Temperature generated
```

### Business Rules

```text
✓ Qualification validated
✓ Final temperature generated
```

### Follow-up

```text
✓ Correct email type selected
✓ Correct project type displayed
✓ No undefined values
```

### Gmail

```text
✓ Follow-up email sent
```

### Google Sheets

```text
✓ Lead recorded
```

### Hot Lead Detection

```text
✓ Hot lead detected
```

### Telegram

```text
✓ Hot lead notification received
```

---

# Example Result

For the example lead:

```text
Lead Score: 85/100
Final Temperature: Hot
Qualification Status: Qualified
Priority: High
Conversion Probability: 0.85
```

The workflow then:

```text
1. Generates the lead ID
2. Qualifies the lead
3. Validates the qualification
4. Generates the appropriate follow-up
5. Sends the email
6. Logs the lead
7. Detects the Hot classification
8. Sends a Telegram notification
```

---

# Security

Never commit credentials to GitHub.

Do not include:

```text
API Keys
OAuth Tokens
Telegram Bot Tokens
Passwords
Private Webhook URLs
Credential JSON Files
.env Files
```

Recommended `.gitignore`:

```gitignore
.env
.env.*
credentials.json
*.key
*.pem
```

---

# Repository Structure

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
│   ├── hot-lead-telegram.png
│   └── google-sheets.png
│
├── .gitignore
└── README.md
```

---

# 📁 Repository Structure

```text
AI-Lead-Qualification-Follow-up-Automation/
├── README.md
├── AI Lead Qualification + Follow-up Automation.json
└── LICENSE
```

This inventory reflects the files and folders currently present at the repository root. Import the named workflow export into your own n8n instance and configure credentials locally.

---

# 👨‍💻 Author

**Belio Sinangote**  
AI Automation Specialist · n8n Workflow Developer

[GitHub Profile](https://github.com/belioautomation) · [LinkedIn](https://www.linkedin.com/in/belio-sinangote-180375402/)

