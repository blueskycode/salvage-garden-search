Public Issue Tracker & Voting Portal (/votes/)

This folder hosts a zero-database, multi-project public issue tracker and voting board on GitHub Pages (votes/index.html). GitHub Issues serves as the single source of truth for all bug reports, feature requests, and vote counts, while a lightweight Google Apps Script Web App acts as a serverless write-proxy and private reporter log.

1. System Architecture

1. Frontend UI (votes/index.html):
	• Direct GitHub Reads: Fetches open issues directly from GitHub's public REST API (GET /repos/{owner}/{repo}/issues?state=open&per_page=100) in the user's browser for fast page loads with zero backend latency.
	• Multi-Project Support: Displays a project dropdown populated from the CONFIG.PROJECTS array and supports direct deep-linking via the ?repo=<repo-name> URL query parameter.
	• Inline Issue Submission & Voting: Provides an inline + Submit New Issue form (no external Google Form needed) and ▲ / ▼ vote buttons. Write requests (POST new issues and PATCH vote labels) are sent as text/plain JSON payloads to the Apps Script proxy URL to avoid CORS preflight issues.
2. Serverless Proxy & Private Reporter Log (Google Apps Script Code.gs):
	• Attached to a restricted Google Sheet (Form Responses 1).
	• Receives POST requests at its public /exec Web App URL, validates the request, attaches the repository owner's GitHub Personal Access Token (GITHUB_TOKEN), and forwards the request to the GitHub REST API.
	• For new issue submissions, logs the submitter's email privately in the Google Sheet and embeds a direct row-highlighting link ([Reporter](...)) at the bottom of the GitHub Issue body.
3. GitHub Issues (Single Source of Truth):
	• Stores all active issues across tracked repositories.
	• Tracks net vote counts natively via votes: X issue labels (e.g., votes: 0, votes: 5, votes: -1), allowing developers to triage and prioritize directly inside GitHub.

2. File & Configuration Map


Component	Location	Key Configuration & Details
Frontend Page
	votes/index.html (top <script> block)	CONFIG.PROXY_URL (Apps Script /exec URL), CONFIG.GITHUB_OWNER, and CONFIG.PROJECTS ([{ repo, label }]).
Backend Proxy
	Google Sheet → Extensions > Apps Script (Code.gs)	GITHUB_OWNER and GITHUB_TOKEN constants at the top of Code.gs. Uses LockService.getScriptLock() to prevent race conditions during concurrent votes.
Private Reporter Log
	Linked Google Sheet (First Tab, Restricted access)	Columns: A: Timestamp, B: Email, C: Feedback (Details), D: Repo & Issue # (e.g., repo-name #3), E: Title.
GitHub Auth Token
	GitHub → Settings > Developer settings > Personal access tokens > Fine-grained tokens	Must grant Issues: Read and write permission for every repository listed in CONFIG.PROJECTS.

2. File & Configuration MapExport to Sheets

3. Built-In Anti-Spam & Security Protections

• Client-Side (votes/index.html):
	• 60-Second Submission Cooldown: Uses localStorage (last_issue_post) to prevent submitting multiple issues within 60 seconds (60000 ms) from the same browser.
	• 3-Second Minimum Form Timer: Tracks when the submission form was opened (formOpenedAt) and blocks submissions sent in under 3 seconds.
	• Honeypot Field (#hp-website): Off-screen input field (left: -9999px) that triggers rejection if auto-filled by bots.
	• Per-Issue Vote Lock: Stores voted issue numbers per repo in localStorage (voted_<owner>_<repo>) and disables vote buttons after voting.
• Server-Side (Code.gs):
	• Server-Side Honeypot Verification: Rejects requests if req.honeypot is non-empty.
	• Strict API Endpoint Whitelist: Only forwards requests whose path starts with issues, preventing token misuse on other repository endpoints.
	• Email Privacy: Submitter email addresses are stored only in the restricted Google Sheet and are never sent to public GitHub Issues. The [Reporter] link in each GitHub Issue (#gid=<sheetId>&range=A<row>:E<row>) only opens for authorized spreadsheet owners.

4. Maintenance & Operational Runbook (For Future Agents & Maintainers)


A. Adding a New Repository / Project

1. Grant Token Access: Go to GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens, select the active token, and ensure the new repository is included under Repository access with Issues: Read and write permission.
2. Update Frontend Config: Open votes/index.html and add { repo: "<repo-name>", label: "<Display Name>" } to CONFIG.PROJECTS at the top of the file. Commit and push to deploy via GitHub Pages.
3. Direct Linking: Share https://<pages-domain>/votes/?repo=<repo-name> to open the board pre-selected to that specific repository.

B. Updating Backend Logic (Code.gs)

1. Open the private Google Sheet → click Extensions > Apps Script.
	• Troubleshooting Tip: If Google displays "Sorry, unable to open the file at this time", it is caused by multiple Google accounts signed into the same browser. Open https://script.google.com in an Incognito window or switch the profile icon in the top-right corner to the Google account that owns the spreadsheet.
2. Edit Code.gs and click Save.
3. Mandatory Deployment Step: Saving does not update the live API. Click Deploy > Manage deployments > Edit (pencil icon) > Version: New version > Deploy (keep Execute as: Me and Who has access: Anyone).

C. Rotating an Expired GitHub Token

1. Generate or regenerate a Fine-Grained PAT on GitHub with Issues: Read and write on the target repositories.
2. Open Code.gs in Apps Script, replace GITHUB_TOKEN, click Save, and deploy a New version (Step B3 above). No changes to votes/index.html are required.

D. Technical Gotchas to Preserve

• GitHub API Host Construction: Both votes/index.html and Code.gs construct "api.github.com" via ["api", "github", "com"].join(".") to prevent automated text/URL formatters from stripping the api. subdomain.
• CORS Workaround: fetch() calls to PROXY_URL intentionally use Content-Type: text/plain;charset=utf-8 so browsers skip the OPTIONS preflight request, which Google Apps Script Web Apps do not natively support.

5. Potential Future Enhancements

• Server-Verified Human Challenge (Math/Logic CAPTCHA): Add a dynamic math question (numA + numB) to the inline form in votes/index.html and validate (Number(req.numA) + Number(req.numB)) === Number(req.answer) inside Code.gs to block direct curl/scripted API spam.
• Open-Source Proof-of-Work Widget (ALTCHA): Integrate the MIT-licensed ALTCHA widget in votes/index.html and verify its SHA-256 payload in Code.gs for invisible bot protection without third-party tracking.
• Server-Side Rate Limiting: Use Apps Script's CacheService.getScriptCache() in Code.gs to throttle issue creation globally (e.g., max 5 new issues per 10 minutes) regardless of browser localStorage.
• Status Filter Toggle: Add a filter button in votes/index.html to toggle between state=open and state=closed issues so users can view completed feature requests.
