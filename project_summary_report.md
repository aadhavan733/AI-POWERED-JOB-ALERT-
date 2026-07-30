# 📋 Job Alert Automation: Detailed Implementation Report

This report outlines the final implementation details, technical decisions, challenges faced, and the final state of the Job Alert Automation project.

---

## 🛠️ 1. Technical Stack
* **Orchestration Engine:** n8n (Self-hosted locally via Docker Desktop on port `5678`).
* **Data Scrapers:** Apify Actor Tasks (Indeed, LinkedIn, Google Search Scrapers).
* **Database:** Google Sheets ("Job Tracker" spreadsheet accessed via Google Service Account credentials to **append** jobs only).
* **Delivery Channel:** Telegram (custom Bot API sending Excel documents to a specific Chat ID).

---

## 📝 2. Step-by-Step Implementation Flow
1. **Scheduling:** The workflow runs daily, orchestrated to fetch data shortly after Apify completes its 12:00 PM scheduled scrape.
2. **Data Fetching:** HTTP Request nodes call Apify endpoints to pull the latest scraped datasets.
3. **Data Merging:** A `Merge1` node combines the output datasets from LinkedIn, Indeed, and Google Search into a single stream.
4. **Parsing, Filtering, & Deduplication (JavaScript Code Node):**
   * Normalizes keys (e.g. `companyName` or `company` -> `company`).
   * Iterates through `organicResults` inside Google Search responses to grab actual direct links.
   * Flattens complex location objects into a single clean string.
   * Wipes duplicates by checking against n8n's internal database memory (`$getWorkflowStaticData`). **Note that this completely replaces the need for a Google Sheets Read/Lookup node.**
5. **Sheet Appending:** Standardized entries are appended to the Google Sheet tracker.
6. **Excel Generation:** The filtered array is converted into a clean `.xlsx` spreadsheet file.
7. **Notification:** The Telegram node pushes the generated `.xlsx` document directly to the user.

---

## ⚠️ 3. Challenges Faced & How We Overcame Them

### ❌ Problem 1: Buggy Google Sheets Node Deduplication (Resolved by removing sheet lookup)
* **Symptom:** The workflow kept duplicating jobs because the Google Sheets lookup node was either returning 0 rows or failing to compare items properly under the hood.
* **Solution:** We removed the Google Sheets lookup node entirely. Instead, we implemented deduplication inside the JavaScript Code node using **n8n's workflow static database memory** (`$getWorkflowStaticData`). This reads and writes saved URLs to n8n's local database instantly.

### ❌ Problem 2: Excel Columns Exploding
* **Symptom:** The Indeed scraper returned location details as nested objects (latitude, longitude, postal code, formatted address). Converting this directly to Excel forced n8n to flatten it, blowing a single row up into 15 columns of garbage.
* **Solution:** We added a formatting check inside the JavaScript Code node that detects if `location` is an object, extracts only the shortened city/state string (e.g. `"Hyderabad, Telangana"`), and overwrites the field.

### ❌ Problem 3: Invalid Google Search (Direct Job) Links
* **Symptom:** The Google Search scraper returned the Google query URL itself as the job link, resulting in "Unknown Title" and "Unknown Company" rows in the Excel sheet.
* **Solution:** We updated the parser to check if the incoming item had an `organicResults` array (typical of Google Search scraper outputs). If present, the script loops through that array and pulls the actual Lever/Greenhouse job listing links instead of the search page link.

---

## 💻 4. The Final Code
Below is the exact tested JavaScript code used inside the `Code in JavaScript` node:

```javascript
const mergedJobs = [];
const memory = $getWorkflowStaticData('global');

$input.all().forEach(item => {
  // 1. HANDLE DIRECT JOBS (Google Search Scraper Output)
  const searchResults = item.json.organicResults || item.json.results;
  
  if (searchResults && Array.isArray(searchResults)) {
      searchResults.forEach(result => {
          const jobUrl = result.url || result.link || "";
          const rawTitle = result.title || "Direct Job";
          
          if (jobUrl && !memory.sentUrls.includes(jobUrl)) {
              mergedJobs.push({
                  title: String(rawTitle).replace(/\s*\(.*\)/, '').trim(),
                  company: "Direct Portal Job",
                  url: jobUrl,
                  source: 'Direct Portal',
                  location: 'Remote',
                  experience: 'Not Specified' // Direct portals don't output experience
              });
              memory.sentUrls.push(jobUrl);
          }
      });
      return; 
  }

  // 2. HANDLE INDEED & LINKEDIN JOBS
  const jobUrl = item.json.url || item.json.jobUrl || item.json.applyUrl || item.json.link || "";
  
  // Ignore junk URLs if they bleed through
  if (!jobUrl || jobUrl.includes('google.com/search')) return;

  const rawTitle = item.json.title || item.json.positionName || item.json.jobTitle || "Title Not Provided";
  const rawCompany = item.json.companyName || item.json.company || item.json.employer || "Company Not Provided";

  // Flatten complex location data into a clean string
  let locationStr = 'Remote';
  if (item.json.location) {
      if (typeof item.json.location === 'string') {
          locationStr = item.json.location;
      } else if (item.json.location.formattedAddressShort) {
          locationStr = item.json.location.formattedAddressShort;
      } else if (item.json.location.city) {
          locationStr = item.json.location.city;
      }
  }

  // DYNAMIC EXPERIENCE LEVEL: Attempt to grab it if the scraper provides it!
  const rawExp = item.json.experienceLevel || item.json.experience || item.json.seniorityLevel || "Not Specified";

  // Check memory
  if (!memory.sentUrls.includes(jobUrl)) {
      mergedJobs.push({
          title: String(rawTitle).replace(/\s*\(.*\)/, '').trim(),
          company: String(rawCompany).trim(),
          url: jobUrl,
          source: jobUrl.includes('indeed') ? 'Indeed' : (jobUrl.includes('linkedin') ? 'LinkedIn' : 'Direct Portal'),
          location: locationStr,
          experience: String(rawExp)
      });
      memory.sentUrls.push(jobUrl);
  }
});

return mergedJobs.map(job => ({ json: job }));
```
