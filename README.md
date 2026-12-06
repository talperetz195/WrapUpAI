# 🤖 WrapUpAI: from call recording to wrap-up, with zero manual work

> AI Venture Night | Hackathon

When a call-center rep finishes a call, they usually still have to write the wrap-up by hand. WrapUpAI writes it for them.
It transcribes the recording in Hebrew, removes sensitive details, and analyzes the call with AI. It then writes a summary, tasks, field updates and reports back to the customer's file. It also emails the customer, the business and, when needed, the team manager.

## The pipeline

```
Recording ──▶ Transcription ──▶ Redaction ──▶ AI analysis ──▶ Customer file ──▶ Reports & emails
```

| Step | What happens | File |
|---|---|---|
| **1. Intake** | Watches the PBX recordings folder, pulls recordings from a connected system, or receives them directly from the PBX | `watcher.py`, `connectors.py`, `bridge.py` |
| **2. Transcription** | Hebrew transcription with speaker separation (Azure Speech) | `transcribe.py` |
| **3. Redaction** | Removes ID numbers, credit cards, passwords and verification codes, even when read out as words. **Runs before any text reaches the AI** | `redact.py` |
| **4. AI analysis** | The model returns JSON in a fixed schema | `analyzer.py`, `schema.py` |
| **5. Customer file** | Matches the call to a customer by phone number and saves it | `db.py`, `classify.py` |
| **6. Reports & emails** | Customer report, business report, PDF and email (Gmail API) | `deliver.py`, `email_design.py`, `gmail.py` |

`pipeline.py` runs all of the steps together.

## What the AI extracts from every call

- A **summary for the file** and a **plain-language message for the customer**
- The customer's **tasks**, the **commitments** the business made, **payments**, and the **next meeting**, which the customer can add to a calendar
- An **emotion map**: how the customer felt throughout the call, with quotes, and how they felt at the end
- A **churn risk score (0–100)** with the reason, and a **recommendation for the rep** on what to do next
- A **regulatory compliance traffic light**: a result for each check on the list, with a quote that proves it
- **Policy Guard**: anything the rep promised that contradicts the policy, with a quote from each side
- **Field updates for the file**:
  - A value stated clearly is saved automatically.
  - An uncertain value (for example "400 or 450 ₪") waits for the rep's approval.
- **Intent ≠ fact**: "I'm thinking of leaving" doesn't change the file. It opens a retention task instead.
- **Rep conduct**: if the rep was dismissive or escalated the call, the report is also sent to the manager automatically
- A **glossary** of professional terms and **follow-up questions** for the customer

To add a new field, add it to `schema.py`. Nothing else needs to change.

## What gets sent

| To | What | When |
|---|---|---|
| **Customer** | A visual email: what was agreed, what they need to do, the next meeting, and a smiley-face service rating | Only if the rep chose to send it |
| **Business** | The file report and a PDF | Always |
| **Team manager** | The report with a rep-conduct warning | When the rep was dismissive or escalated |

## Connecting to the business's systems

WrapUpAI doesn't replace the business's systems. It connects to them in one of three ways:

1. **Recordings folder:** WrapUpAI watches the folder the PBX saves recordings to (`RECORDINGS_DIR`). The phone number in the file name identifies the customer.
2. **API connector:** WrapUpAI pulls new recordings from the business system and writes the summary back to the customer's file. Its API key can only read recordings and write summaries.
3. **PBX bridge:** The PBX sends the recording and WrapUpAI returns a signed report:
   - **Incoming:** each recording comes with a single-use HMAC token, valid for 120 seconds.
   - **Outgoing:** the report is signed with HMAC-SHA256. The PBX rejects any report without a valid signature.

## Security and privacy

- **Sensitive details never reach the AI.** Redaction runs on the transcript before analysis. Only a list of *what* was removed is kept, never the values themselves.
- **Customer name and email** are used only to send the email. They are never sent to the model.
- **Least privilege:**
  - Gmail can only send (`gmail.send`). It cannot read the mailbox.
  - API connectors can only read recordings and write summaries.
- **Demo mode:** `EMAIL_TEST_RECIPIENT` sends every email to a single address, so nothing goes to the demo customers' addresses.

## Admin interface (http://localhost:8000)

The admin interface includes:
- **Customer files**, call history, tasks and commitments
- **Processed calls** and manual recording upload
- **Editable settings:**
  - Compliance checklist
  - Policy text for Policy Guard
  - Business glossary
  - Team manager's email
  - Connected systems

## Running it

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
cp .env.example .env
.venv/bin/uvicorn main:app --app-dir app --port 8000
```

Without API keys, WrapUpAI runs in **demo mode** and returns a sample analysis.

**Demo with the team's PBX** (PBX on 3000, WrapUpAI on 8000):
```bash
./run_team_demo.sh
```

**Demo with a sample bank system** (bank on 9000, WrapUpAI on 8000):
```bash
./run_demo.sh
```

**Connect Gmail** (once):
```bash
.venv/bin/python app/gmail.py
```

### Settings (`.env`)

| Variable | Purpose |
|---|---|
| `AZURE_SPEECH_KEY`, `AZURE_SPEECH_ENDPOINT` | Transcription |
| `AZURE_OPENAI_*` / `ANTHROPIC_FOUNDRY_*` / `ANTHROPIC_API_KEY` | Analysis model. WrapUpAI uses the first one that is set |
| `RECORDINGS_DIR` | The PBX recordings folder |
| `CONNECTOR_1_NAME`, `_URL`, `_KEY` | A connected business system (add more with `CONNECTOR_2_*`, …) |
| `TEAM_BRIDGE_SECRET`, `TEAM_INGEST_URL` | PBX bridge. The secret must be the same in both systems |
| `BUSINESS_NAME`, `BUSINESS_EMAIL` | Business name, and where the business report is sent |
| `EMAIL_TEST_RECIPIENT` | Demo mode: send every email to one address |

## Data

- **Database:** SQLite (`data.db`), with tables for customers, calls, tasks and the glossary.
- **Reports:** saved in `outbox/`.

These, the `.env` files and the Gmail tokens are all kept out of git.

## Tech stack

Python · FastAPI · Pydantic · Azure Speech · Azure OpenAI / Claude · Gmail API · SQLite

## The team

| Who | Role |
|---|---|
| **Dvori** | Served as backend & AI lead:r: Responsible for the core WrapUpAI engine (the external system): the transcription and analysis API and the emails. Also worked on the system's design and structure |
| **Tal** | Served as Team lead: owned key product and architectural decisions, refined product features and priorities, and built the mock PBX system used to integrate and test WrapUpAI end-to-end |
| **Hadassa** | Served as Led legal and UI design: addressed regulatory and liability/lawsuit-protection concerns while contributing to the interface design and user experience |
| **Anael & Chava** | Served as business & validation leads: Drove the business side of the product, defined commercial and operational workflows, and created simulated call recordings to test and validate the system |

The whole team took part in defining the requirements.
