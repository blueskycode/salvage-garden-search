## Live site
https://blueskycode.github.io/salvage-garden-search/

## Feedback
https://docs.google.com/forms/d/e/1FAIpQLSfW_h6AskuwckjpB2oLUQiOzhPP9PJMz-Xy_8c7vlLXxIDedg/viewform

## Vote on issues
https://blueskycode.github.io/salvage-garden-search/votes/

## On Public Issue Tracker & Voting

This repository uses **GitHub Issues** as the single source of truth for bug reports and feature requests, paired with a zero-database public voting board hosted on GitHub Pages.

### Architecture Overview
1. **Submissions (Google Forms):** Users submit new issues via a public Google Form (no GitHub account required). Submissions log to a linked Google Sheet (`Form Responses 1`).
2. **Backend API & Sync Bridge (Google Apps Script):** A serverless Web App attached to the Google Sheet exposes a public `/exec` URL (`doGet` / `doPost`) and runs an `onFormSubmit` trigger to push new entries into **GitHub Issues**.
3. **Frontend Board (`votes/index.html`):** A single-file static page on GitHub Pages fetches open issues via the Apps Script endpoint, sorts them by score, and sends ▲/▼ votes back to Apps Script, which updates a `votes: X` label directly on the GitHub Issue.

---

### Configuration & Where Things Live

| Component | Location | Key Settings / Details |
| :--- | :--- | :--- |
| **Frontend UI** | `votes/index.html` | Contains `API_URL` (Apps Script `/exec` endpoint) and `GOOGLE_FORM_URL`. Uses `localStorage` (`voted_gh_issues`) to prevent duplicate browser votes. |
| **Backend Script** | Google Sheet → **Extensions > Apps Script** (`Code.gs`) | Uses `GITHUB_OWNER`, `GITHUB_REPO`, `GITHUB_TOKEN`, and `SHEET_NAME` (`Form Responses 1`). Uses `LockService` to prevent concurrent vote overwrites. |
| **Form Trigger** | Apps Script → **Triggers** (alarm icon) | Runs `onFormSubmit` (`From spreadsheet` → `On form submit`). Reads Column C (`Feedback`) or the first non-empty field after `Timestamp`. |
| **GitHub Auth** | GitHub → **Settings > Developer settings > Personal access tokens** | Fine-grained PAT scoped strictly to this repository with **Issues: Read and write** permission. |

---

### Maintenance & Troubleshooting Guide (For Future Updates)

* **Changing UI or Form Link:** Edit `votes/index.html` directly in this repo (`API_URL` or `GOOGLE_FORM_URL`). GitHub Pages auto-deploys within ~60 seconds.
* **Editing Backend Logic (`Code.gs`):**
  1. Open the linked Google Sheet → **Extensions > Apps Script** *(if you get a "Sorry, unable to open the file" error, open `https://google.com` in an Incognito window or switch to the Google account that owns the Sheet)*.
  2. Edit `Code.gs` and click **Save**.
  3. **Critical:** Saving alone does not update the live API. Click **Deploy > Manage deployments > Edit (pencil icon) > Version: New version > Deploy**. Ensure **Execute as** is `Me` and **Who has access** is `Anyone`.
* **Adding/Changing Google Form Fields:** `onFormSubmit` scans Columns A–T and picks Column C (`Feedback`) or the first non-empty text field. Adding new questions to the Google Form will not break the sync as long as at least one text field is populated.
* **GitHub API URL Quirk:** `getApiBase()` constructs the GitHub API host dynamically (`["api", "github", "com"].join(".")`) to avoid URL rewriting issues.
* **Token Expiration:** If submissions or votes stop syncing to GitHub (`401`/`403` errors), generate a new Fine-Grained PAT with **Issues: Read and write**, update `GITHUB_TOKEN` in `Code.gs`, and deploy a **New version**.
