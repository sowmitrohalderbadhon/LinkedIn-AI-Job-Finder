<div align="center">

# ⚙️ Setup Guide — LinkedIn AI Job Finder & Smart Job Tracker

### A to Z installation and configuration walkthrough

</div>

---

## Part A — Install n8n

**Option 1: n8n Cloud (easiest, no install)**
1. Go to https://n8n.io and click "Start for free."
2. Create an account — you land directly in the n8n editor.

**Option 2: Run locally with npx**
```bash
npx n8n
```
Open `http://localhost:5678`.

**Option 3: Docker (recommended for production)**
```bash
docker volume create n8n_data
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```
Open `http://localhost:5678`.

---

## Part B — Import the Workflow

1. Get `workflows/linkedin-job-finder.json` from this repo.
2. In n8n: **Workflows** → **Add Workflow** → **⋯** menu → **Import from File**.
3. Select the JSON file — the full canvas loads automatically.

Alternative: open the file, copy all contents, then on an empty n8n canvas press `Ctrl+A` → `Ctrl+V`.

---

## Part C — Accounts Checklist

- [ ] OpenAI account + API key
- [ ] A job search data source / API (see Part D)
- [ ] Airtable account + base
- [ ] PostgreSQL database (local or free host: Supabase / Neon / Railway)
- [ ] Telegram bot (via BotFather)
- [ ] Gmail account (OAuth2)
- [ ] WhatsApp Business (Meta Cloud API)

---

## Part D — Replace the "Search Jobs" Node

There is no official free LinkedIn job-search API, and scraping LinkedIn directly breaks their Terms of Service. The **Search Jobs** node ships as a placeholder pointing to:

```
https://api.example-job-search.com/v1/linkedin/jobs
```

Replace it with a real provider, e.g.:

- **JSearch API** (RapidAPI) — aggregates LinkedIn + Indeed + Glassdoor, free tier available.
- **SerpApi Google Jobs API** — searches job postings including LinkedIn-sourced listings.
- Any RapidAPI "LinkedIn Jobs" listing.

**Steps:**
1. Double-click **Search Jobs**.
2. Update the **URL** to your provider's endpoint.
3. Update **Query Parameters** to match that API's expected fields.
4. Set **Authentication** (usually Header Auth for a RapidAPI key) — create the credential per Part E.
5. Click **Execute Node** to confirm results appear.

---

## Part E — Credentials

For each: **Credentials** → **Add Credential** → pick the type → fill in → **Save** → assign it in the relevant node.

### 1. OpenAI
1. Get a key at https://platform.openai.com/api-keys.
2. Add credential type **OpenAi API**, paste key, save.
3. Assign in **AI Job Analysis** and **Generate AI Summary**.

### 2. Job Search API
1. Add credential type **Header Auth**.
2. Set the header name your provider requires (e.g. `X-RapidAPI-Key`).
3. Assign in **Search Jobs**.

### 3. Airtable
1. Create a base named "Job Tracker" with a table `Jobs` containing columns: Job Title, Company, Location, Salary, Match Score, Skills, Summary, URL, Status, Date.
2. Get a Personal Access Token at https://airtable.com/create/tokens with `data.records:read`/`write` scopes.
3. Add credential type **Airtable Personal Access Token API**.
4. Assign in **Store into Airtable**, set Base and Table.

### 4. PostgreSQL
1. Get a free database at https://neon.tech, https://supabase.com, or https://railway.app.
2. Run:
```sql
CREATE TABLE linkedin_jobs (
  id SERIAL PRIMARY KEY,
  job_title TEXT,
  company TEXT,
  company_url TEXT,
  location TEXT,
  salary TEXT,
  employment_type TEXT,
  description TEXT,
  required_skills TEXT,
  matched_skills TEXT,
  missing_skills TEXT,
  experience_level TEXT,
  match_score INTEGER,
  priority TEXT,
  ai_summary TEXT,
  application_url TEXT,
  posting_date TIMESTAMP,
  unique_id TEXT UNIQUE,
  status TEXT,
  created_at TIMESTAMP
);
```
3. Add credential type **Postgres** with your host/port/db/user/password (enable SSL for cloud hosts).
4. Assign in **Store into PostgreSQL**.

### 5. Telegram
1. Message **@BotFather** → `/newbot` → get your **Bot Token**.
2. Message your bot once, then visit `https://api.telegram.org/bot<TOKEN>/getUpdates` to find your **Chat ID**.
3. Add credential type **Telegram API**.
4. Assign in **Send Telegram Notification** and **Send Error Notification**.
5. Put your real Chat ID into **Load User Search Preferences**.

### 6. Gmail
1. Add credential type **Gmail OAuth2 API** → Sign in with Google.
2. Assign in **Send Gmail Notification**.
3. Put your real email into **Load User Search Preferences**.

### 7. WhatsApp (Meta Cloud API)
1. Create an app at https://developers.facebook.com, add the **WhatsApp** product.
2. Copy your **Phone Number ID** and **Access Token**.
3. Add credential type **Header Auth**, header name `Authorization`, value `Bearer YOUR_ACCESS_TOKEN`.
4. In **Send WhatsApp Notification**: replace `YOUR_PHONE_NUMBER_ID` in the URL, assign the credential.
5. Put the recipient number (e.g. `+15551234567`) into **Load User Search Preferences**.

---

## Part F — Configure Search Preferences

Open **Load User Search Preferences** and set:

- `keywords` — job titles to search for
- `locations` — target countries/regions
- `jobTypes` — Full Time / Contract / Remote
- `experienceLevels` — Entry / Mid / Senior
- `userSkills` — your real skills (drives match scoring)
- `userEmail`, `telegramChatId`, `whatsappNumber` — your real contact details

---

## Part G — Test Run

1. Click **Execute Workflow**.
2. Check each node for a green (success) or red (fail) status.
3. Inspect the **Output** tab on any node to verify data.

**Common issues:**
| Symptom | Fix |
|---|---|
| Search Jobs fails | Check API key / endpoint (Part D) |
| Airtable fails | Column names must match exactly |
| Postgres fails | Confirm table exists, SSL setting matches host |
| AI JSON looks off | Handled by a fallback in the code node — won't crash the run |

---

## Part H — Activate the Schedule

1. Confirm the **Schedule Trigger** interval suits you (default: every 6 hours).
2. Toggle **Active** (top-right) ON.
3. n8n runs automatically from here on, no browser tab required.

---

## Part I — Error Handling (built in)

- **Error Trigger** catches any workflow failure and alerts you via Telegram.
- Key nodes have **Retry on Fail** + **Continue on Fail** enabled so single hiccups don't kill a run.
- Make sure the Telegram credential on **Send Error Notification** is set up (Part E.5).

---

## Part J — Maintenance Tips

- Update the **Status** column in Airtable as you apply (New → Applied → Interview → Rejected).
- Lower the Schedule Trigger frequency if your job search API has tight rate limits.
- Watch OpenAI usage in your dashboard — AI Job Analysis and AI Summary are the main token consumers.
- Keep keyword/location lists focused — combinations multiply, and so does API/AI cost.

---

<div align="center">

Once Parts A–H are done, the workflow searches, analyzes, scores, stores, and notifies you automatically on schedule.

</div>
