# Job Alert Automation: Master Project Reference

This document serves as the A-to-Z reference guide for your Job Alert Automation project. It contains the architecture, the final status, and a master prompt that you can use to instruct any AI agent to rebuild this project perfectly from scratch, avoiding the common pitfalls we encountered.

---

## 🏗️ 1. Project Architecture (A to Z)

**Goal:** Automatically scrape targeted job postings from Indeed, LinkedIn, and Direct Portals daily, deduplicate them instantly using n8n's database memory, save new postings to Google Sheets, compile them into an Excel spreadsheet, and send the file to Telegram.

**Tech Stack:**
- **n8n (Self-Hosted via Docker):** The engine running the workflow.
- **Apify (Scrapers):** Indeed, LinkedIn, and Google Search.
- **Google Sheets:** The database (used only to append and store jobs).
- **Telegram:** The notification channel.

### 🖼️ Final Workflow Screenshot
![n8n Workflow](file:///C:/Users/aadha/.gemini/antigravity-ide/brain/2a084da3-4545-4c1b-823c-c2f62d2c2027/media__1785422019629.png)

**The Active Workflow Structure:**
1. **Schedule Trigger:** Runs the workflow automatically.
2. **HTTP Requests (Indeed, LinkedIn, Direct Jobs):** Fetches scraped job data from Apify endpoints.
3. **Merge Node (Merge1):** Combines the streams from all three scrapers into one dataset.
4. **Code Node (JavaScript):**
   - Standardizes scraper data fields (handles `company` vs `companyName`, `title` vs `positionName`).
   - Recursively extracts actual job links from Google Search queries by looping through `organicResults`.
   - Flattens nested location objects into a single clean string.
   - Extracts dynamic experience levels (`seniorityLevel`, `experienceLevel`, etc.).
   - Performs **Deduplication** using n8n's internal database memory (`$getWorkflowStaticData('global')`). **Crucially, this completely replaces the need for a Google Sheets Read/Lookup node, preventing duplicate alerts forever.**
5. **Append to Google Sheets:** Saves the standardized job details to your sheet.
6. **Convert to File:** Compiles the fresh jobs into a `.xlsx` spreadsheet.
7. **Telegram Node:** Sends the Excel sheet as a document to your Telegram chat.

---

## 📊 2. Final Status & Scheduling

**Completed Actions:**
- Removed the buggy Google Sheets Read/Lookup node and moved deduplication to n8n database memory.
- Standardized parser properties to handle LinkedIn and Indeed data structures safely.
- Fixed Direct Portal extraction to grab actual job links out of `organicResults`.
- Retained the `Append to Google Sheets` node at the end to save new jobs.

**Final Setup Details (Completed):**
1. **Wiping Code Removed:** Lines 4-7 (`memory.sentUrls = [];`) have been deleted from the JavaScript Code node to enable permanent memory tracking.
2. **Apify Scheduled:** The LinkedIn, Indeed, and Google Search tasks are scheduled in Apify to run daily at **12:00 PM**.
3. **n8n Activated:** The **Active** toggle switch in n8n is set to **ON**. The entire workflow is now 100% automated.

---

## 🤖 3. The "Master Prompt" for AI Agents

Copy and paste this prompt if you ever need to rebuild this project from scratch:

> **Feed this prompt to any AI coder to recreate the project:**
> 
> ***
> 
> **Role:** You are a no-code automation engineer.
> **Task:** Build a daily job alert workflow in n8n.
> 
> **Core Architecture:**
> 1. **Scrapers (Indeed, LinkedIn, Google Search):** Fetch data from Apify APIs.
> 2. **Merge Node:** Combine all scraper outputs.
> 3. **Code Node (Deduplication & Parsing):** 
>    - Do NOT use Google Sheets lookup/read nodes for deduplication. Instead, use n8n's Static Data database memory (`$getWorkflowStaticData('global')`).
>    - Standardize titles (`item.json.title || item.json.positionName`) and company names (`item.json.companyName || item.json.company`).
>    - For Google Search results, loop through `item.json.organicResults` to extract actual job URLs.
>    - Extract dynamic experience levels (`experienceLevel` or `seniorityLevel`).
>    - Flatten nested location objects into a single string to prevent Excel conversion column bloating.
> 4. **Append Node:** Save new jobs to Google Sheets.
> 5. **Convert to File:** Convert output JSON to `.xlsx`.
> 6. **Telegram:** Send the generated `.xlsx` file as a binary document to Telegram.
> 
> ***