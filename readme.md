# AI-Powered Remote Job Filter & Scorer

An automated n8n workflow that fetches remote job listings every morning, filters them by relevance, scores each one using Google Gemini AI, and logs the results directly into a Google Sheet — fully hands-free.

---

## 📸 Preview

### Workflow
![Workflow](workflow-screenshot.png)

### Output in Google Sheets
![Sheet Output](sheet-screenshot.png)

---

## 🔄 How It Works

| Step | Node | What It Does |
|------|------|--------------|
| 1 | Schedule Trigger | Runs automatically every day at 7:00 AM |
| 2 | HTTP Request | Fetches the RemoteOK RSS job feed |
| 3 | XML | Converts the XML RSS feed into JSON |
| 4 | Split Out | Splits the feed into individual job items (~99 jobs) |
| 5 | If | Filters jobs by keywords: `automation`, `n8n`, `Full Stack`, `Lead` |
| 6 | Code (JS) | Builds a Gemini prompt for each matching job |
| 7 | HTTP Request (Gemini) | Sends each job title to Gemini 2.5 Flash for scoring |
| 8 | Code (JS) | Parses the AI response and extracts score + reason |
| 9 | Google Sheets | Appends the scored jobs to your sheet |

Jobs that don't match the keyword filter are discarded via the **No Operation** node.

---

## 📊 Output Format

Each matched and scored job gets logged with these columns:

| Column | Description |
|--------|-------------|
| Title | Job title |
| Score | AI relevance score from 1–10 |
| Reason | Short explanation from Gemini |
| Source | Job board (RemoteOK) |
| Date | Date the job was fetched |
| Link | Direct URL to the job listing |

---

## 🚀 Setup & Running It Yourself

### Prerequisites

- [Docker](https://www.docker.com/products/docker-desktop) installed
- A [Gemini API key](https://aistudio.google.com/app/apikey) (free tier works)
- A Google account with Google Sheets access
- A Google Sheet set up with these column headers: `Title`, `Score`, `Reason`, `Source`, `Date`, `Link`

---

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```

### 2. Set up your environment variables

```bash
cp .env.example .env
```

Create `.env` and fill in your real values:

```env
N8N_PASSWORD=your_strong_password
GEMINI_API_KEY=your_gemini_api_key
GOOGLE_SHEET_ID=your_google_sheet_id
N8N_CREDENTIAL_ID=YOUR_N8N_CREDENTIAL_ID_HERE
N8N_INSTANCE_ID=YOUR_N8N_INSTANCE_ID_HERE
```
Read .env.example to understand what each value is

### 3. Start n8n with Docker

```bash
docker compose up -d
```

n8n will be running at **http://localhost:5678**

Create or Login with your existing n8n account.

### 4. Import the workflow

1. In n8n, click the **+** to create a new workflow
2. Click the **three dots menu (⋯)** → **Import from file**
3. Select `workflow.json` from this repo

### 5. Add your credentials

You'll need to configure two credentials inside n8n:

**Gemini API Key:**
- Open the `HTTP Request 2` node
- In the URL, replace `YOUR_GEMINI_API_KEY_HERE` with your actual key

**Google Sheets OAuth:**
- Open the `Append row in sheet` node
- Click **Credentials** → **Create new**
- Follow the OAuth flow to connect your Google account
- Update `GOOGLE_SHEET_ID` in the node to point to your sheet

### 6. Activate the workflow

Toggle the workflow to **Active** in the top right. it will now run automatically every morning at 7:00 AM.

To test it immediately, click **Execute Workflow** manually.

---

## 🔑 Environment Variables

See [`.env.example`](.env.example) for a full reference of all required variables and what they do.

---

## 🛠 Tech Stack

- [n8n](https://n8n.io) — self-hosted workflow automation
- [RemoteOK](https://remoteok.com) — job source via RSS feed
- [Google Gemini 2.5 Flash](https://aistudio.google.com) — AI scoring
- [Google Sheets](https://sheets.google.com) — output storage
- [Docker](https://www.docker.com) — running n8n locally

---

## 📁 Project Structure

```
.
├── workflow.json        # n8n workflow (import this)
├── docker-compose.yml   # Docker setup for n8n
├── .env.example         # Environment variable template
├── .env                 # Your real env vars
└── README.md
```

---

## ⚠️ Notes

- The Gemini free tier is sufficient for this workflow
- You can customize the keyword filter in the **If** node to match your own job preferences
- The workflow scores based on job title only — you can extend the prompt in the **Code** node to include job descriptions for more accurate scoring