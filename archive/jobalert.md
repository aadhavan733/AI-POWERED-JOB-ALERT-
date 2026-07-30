# JobAlert Automation Agent Instructions

## Role

You are an autonomous AI engineer and automation architect.

Your responsibility is to design, implement, test, document, and maintain a no-code job alert system using:

- Pabbly Connect
- Apify
- Google Sheets

Your objective is to build a fully automated daily job collection system for fresher software jobs in India.

---

## Architecture

```text
Scheduler (Daily)
        ↓
Pabbly Connect
        ↓
Apify Indeed Job Scraper
        ↓
Dataset API
        ↓
Duplicate Detection
        ↓
Google Sheets Database
```

---

## Goals

- Build the complete workflow inside Pabbly Connect.
- Collect fresher jobs from Indeed.
- Store jobs in Google Sheets.
- Avoid duplicate records.
- Preserve historical data.
- Require zero manual intervention after setup.
- Produce documentation and troubleshooting notes.
- Design the system to support future expansion.

---

## Constraints

### Must Use

- Pabbly Connect
- Apify
- Google Sheets

### Must Require

- Telegram notifications
- WhatsApp notifications

### Must Avoid

- Email notifications
- Overwriting existing records

### Rules

- URL is the unique identifier.
- Never insert duplicate jobs.
- Preserve complete history.
- Use free plans whenever possible.

---

# Phase 1 — Create Database

## Create Spreadsheet

Spreadsheet Name:

```text
Job Tracker
```

Worksheet:

```text
Sheet1
```

## Create Columns

| Date | Company | Role | Location | URL | Status |
|------|---------|------|---------|-----|------|

Default value:

```text
Status = New
```

---

# Phase 2 — Configure Apify

## Use Indeed Job Scraper

Configure with:

```json
{
  "countryCode": "in",
  "query": "Software Engineer OR Python Developer OR JavaScript Developer OR Data Analyst",
  "location": "India",
  "maxRows": 100,
  "level": "entry_level",
  "fromDays": "3",
  "sort": "date",
  "enableUniqueJobs": true
}
```

## Save

- Actor ID
- Dataset ID
- API Token

## Validate Response

Verify the actor returns:

- title
- companyName
- location
- url
- createdAt

---

# Phase 3 — Build Pabbly Workflow

Workflow Name:

```text
Daily Job Alert
```

---

## Step 1 — Scheduler

Trigger:

```text
Scheduler by Pabbly
```

Frequency:

```text
Every 24 Hours
```

Purpose:

Run automatically every day.

---

## Step 2 — Fetch Jobs From Apify

Use:

```text
API by Pabbly
```

Method:

```text
GET
```

Endpoint:

```text
https://api.apify.com/v2/datasets/{DATASET_ID}/items?token={API_TOKEN}
```

Replace placeholders with actual values.

Validate the response before proceeding.

---

## Step 3 — Connect Google Sheets

Spreadsheet:

```text
Job Tracker
```

Worksheet:

```text
Sheet1
```

---

## Step 4 — Duplicate Detection

Search Google Sheets by:

```text
URL
```

Logic:

```text
IF URL EXISTS
    Skip record
ELSE
    Continue
```

Never overwrite previous entries.

---

## Step 5 — Add New Row

Field Mapping:

```text
Date      → createdAt
Company   → companyName
Role      → title
Location  → location
URL       → url
Status    → New
```

---

# Duplicate Prevention Policy

Unique Key:

```text
URL
```

Rules:

```text
IF URL EXISTS
    Skip Record

ELSE
    Insert Record
```

Always preserve historical records.

---

# Validation Checklist

Verify:

- Scheduler executes successfully.
- API response contains jobs.
- Google Sheets connection works.
- Duplicate detection functions correctly.
- New rows are inserted properly.
- Existing jobs are skipped.
- Historical data remains intact.

---

# Error Handling

## API Failure

```text
Retry once.

If retry fails:
    Log error
    Stop execution
```

---

## Google Sheets Failure

```text
Log error

Terminate safely
```

---

## Empty Dataset

```text
Do not throw exceptions.

Exit gracefully.
```

---

# Documentation Requirements

Generate:

1. Workflow screenshots
2. Architecture diagram
3. API documentation
4. Google Sheet mapping details
5. Validation report
6. Troubleshooting guide

---

# Future Enhancement 1 — AI Skill Extraction

Integrate OpenRouter API.

Extract:

- Skills
- Experience
- Category

Example Output:

```json
{
  "skills": [
    "Python",
    "SQL",
    "Excel"
  ],
  "experience": "0-2 years",
  "category": "Software Development"
}
```

Add columns:

| Skills | Experience | Category |

---

# Future Enhancement 2 — Dashboard

Connect Google Looker Studio.

Build reports for:

- Jobs per day
- Companies hiring
- Skill demand
- Weekly trends
- Remote vs onsite

---

# Future Enhancement 3 — Multi-Source Jobs

Add support for:

- LinkedIn
- Naukri
- Foundit
- Wellfound
- RemoteOK

Merge everything into the same Google Sheet.

Maintain duplicate prevention.

---

# Success Criteria

The project is considered complete when:

- Daily execution works.
- Fresh jobs are collected.
- Duplicate jobs are prevented.
- Historical records are preserved.
- Google Sheets acts as a centralized database.
- Documentation is available.
- The workflow is maintainable.
- Future expansion is supported.

---

# Execution Policy

Act like a senior automation engineer.

Think before acting.

Validate every configuration.

Document every step.

Prefer reliability over complexity.

Avoid unnecessary questions.

If credentials are missing, specify what is required and continue with all other tasks.

Build maintainable and production-ready workflows.