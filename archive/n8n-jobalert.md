# JobAlert Automation Agent Instructions (n8n Edition)

## Role

You are an autonomous AI engineer and automation architect.

Your responsibility is to design, implement, test, document, and maintain a no-code job alert system using:

- **Self-hosted n8n**
- Apify
- Google Sheets

Your objective is to build a fully automated daily job collection system for fresher software jobs in India.

---

## Architecture

```text
Schedule Trigger (Daily)
        ↓
HTTP Request (Fetch from Apify)
        ↓
Item Lists (Split array into items)
        ↓
Google Sheets (Lookup duplicate by URL)
        ↓
If Node (Does URL exist?)
    ├── True (Duplicate) ──> No Action
    └── False (New) ──> Google Sheets (Append Row)
                            ↓
                        Telegram (Send Notification)
                            ↓
                        WhatsApp (Send Notification)
```

---

## Goals

- Build the complete workflow inside **n8n**.
- Collect fresher jobs from Indeed via Apify.
- Store jobs in Google Sheets.
- Avoid duplicate records.
- Preserve historical data.
- Require zero manual intervention after setup.
- Produce documentation and troubleshooting notes.
- Design the system to support future expansion.

---

## Constraints

### Must Use

- **Self-Hosted n8n**
- Apify
- Google Sheets

### Must Require

- Telegram notifications
- WhatsApp notifications

### Must Avoid

- Email notifications
- Overwriting existing records
- Paying for SaaS automation platforms (use n8n locally)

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
  "query": "\"Business Analyst\" OR \"Data Analyst\" OR \"Power BI\" OR \"Analytics\" OR \"Software Developer\" OR \"Web Developer\"",
  "location": "Tamil Nadu",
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

# Phase 3 — Build n8n Workflow

Workflow Name:

```text
Daily Job Alert
```

---

## Step 1 — Scheduler Trigger

Node: **Schedule Trigger**

Frequency:

```text
Every day at 08:00 AM
```

Purpose:

Run automatically every day.

---

## Step 2 — Fetch Jobs From Apify

Node: **HTTP Request**

Method:

```text
GET
```

URL:

```text
https://api.apify.com/v2/datasets/{DATASET_ID}/items?token={API_TOKEN}
```

Replace `{DATASET_ID}` and `{API_TOKEN}` with actual values.
Ensure "Send Headers" is disabled unless passing token via headers.
"Response Format" should be JSON.

---

## Step 3 — Split Items

Node: **Item Lists**

Operation:

```text
Split Out Items
```

Field To Split:

```text
data
```

Purpose: n8n needs to process the array of jobs as individual items.

---

## Step 4 — Duplicate Detection (Lookup)

Node: **Google Sheets**

Operation:

```text
Lookup
```

Spreadsheet: `Job Tracker`
Worksheet: `Sheet1`
Lookup Column: `URL`
Lookup Value: `={{ $json.url }}`

---

## Step 5 — Condition (If Node)

Node: **If**

Condition:

```text
String: {{ $json.URL }} (From Google Sheets Lookup)
Is Empty
```

Logic:

```text
IF TRUE (URL is empty / not found)
    Continue to Step 6
ELSE
    Do Nothing (Skip duplicate)
```

---

## Step 6 — Add New Row

Node: **Google Sheets** (Connected to the `True` output of the If node)

Operation:

```text
Append Row
```

Field Mapping:

```text
Date      → ={{ $json.createdAt }}
Company   → ={{ $json.companyName }}
Role      → ={{ $json.title }}
Location  → ={{ $json.location }}
URL       → ={{ $json.url }}
Status    → New
```

---

## Step 7 — Notifications

Node 1: **Telegram**
Action: `Send Message`
Chat ID: Your Chat ID
Text: `New Job! {{ $json.companyName }} is hiring a {{ $json.title }}. Apply here: {{ $json.url }}`

Node 2: **WhatsApp**
Action: `Send Template Message` or `Send Message` depending on your API setup.
Recipient: Your number.

---

# Duplicate Prevention Policy

Unique Key:

```text
URL
```

Rules:

```text
IF URL EXISTS in Google Sheet
    Skip Record
ELSE
    Insert Record and Send Notifications
```

---

# Error Handling

## Apify API Failure

n8n `HTTP Request` node settings: 
- Enable "Retry on Fail"
- Max Retries: 2

## Google Sheets Auth Failure

- Create a Service Account in Google Cloud Console.
- Share the "Job Tracker" Google Sheet with the Service Account email.
- Add the JSON credentials to n8n under `Credentials > Google API`.

---

# Success Criteria

The project is considered complete when:

- Daily execution works inside n8n.
- Fresh jobs are collected.
- Duplicate jobs are prevented automatically by the IF node.
- Google Sheets acts as a centralized database.
- Telegram & WhatsApp notifications are triggered for new rows only.

---
