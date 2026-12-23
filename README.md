# Agent Dashboard (Google Sheet) - static site, no server, no database

## 0. Your sheet layout (already configured in index.html)
One TAB per customer (columns LoginID, AgentID, Agent, Status, Role, Dep). The tab names are listed in `const TABS=[...]` near the top of index.html.
New customer tab -> add its exact name to TABS.  Optional `ALIAS` renames a tab on screen.
History: copy a tab and name it like `R112 2026-11` (customer, space, YYYY-MM); the plain tab is treated as the current data.
A Customer / Month column is also supported if you prefer one big tab.

## Automatic new customers (recommended)
Create a free Google API key and paste it into `const API_KEY=""` in index.html. Then every tab in the sheet is a customer
automatically (tabs starting with "_" are ignored). Steps: console.cloud.google.com > new project > APIs & Services > Library >
enable "Google Sheets API" > Credentials > Create credentials > API key > Restrict key: API = Google Sheets API only,
Websites = your dashboard address (https://yourname.onrender.com/*).

## 1. Prepare the Google Sheet (single-tab alternative)
Row 1 headers (any order): Customer, Month, LoginID, AgentID, Agent, Status, Role, Dep
- Customer: Rupee112, salary112 ...   - Month: 2026-12 (or "Dec 2026", 12/2026, a date)
- One row per agent per month. Add a new month's rows each month; old rows stay as history.
- Quick start: File > Import > upload agents_sheet_template.csv
Share: Share > General access > "Anyone with the link" > Viewer.
(Alternative: File > Share > Publish to web > choose the tab > CSV > Publish, and use that link.)

## 2. Connect
Open index.html in a text editor, find  const SHEET_URL=""  and paste your sheet link between the quotes.
(Or leave it empty and paste the link on the page - it is then saved only in that browser.)

## 3. Deploy on Render (free Static Site)
1. Create a GitHub repo and upload index.html (and README/template if you like).
2. render.com > New > Static Site > select the repo.
3. Build Command: leave empty    Publish Directory: .
4. Create Static Site. Your link: https://<name>.onrender.com
Updates: edit the Google Sheet - the dashboard reloads it on open, every 5 minutes and on the Refresh button.
Code changes: edit index.html in GitHub; Render redeploys automatically.

## No GitHub? Netlify Drop
Go to app.netlify.com/drop and drag the folder containing index.html. You get a link.

## Privacy
Anyone who has the dashboard link AND the sheet link can read the data. Keep both private; do not put
sensitive data in the sheet.
