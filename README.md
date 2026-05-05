# LLM Content Pipeline with Human-in-the-Loop Validation

> Production-grade AI content pipeline combining LLM generation, automated quality scoring, and human-in-the-loop validation.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![n8n](https://img.shields.io/badge/Built%20with-n8n-orange)](https://n8n.io)
[![LLM: Groq](https://img.shields.io/badge/LLM-Groq%20%2F%20LLaMA%203.1-green)](https://groq.com)

---
## ⚡ Quick Demo

1. Run the workflow
2. Receive AI-generated LinkedIn posts (A/B variants)
3. Review via interactive email
4. Approve or reject with one click
5. Decision is logged and tracked automatically

**Result:** Production-ready content pipeline with human validation.

📸 See: /assets/architecture.png  
📧 Sample email: /examples/sample_email.html

## Problem Statement

Most AI content pipelines fail in production for the same reasons:

- **No quality gate.** Content is generated and shipped without evaluation, producing inconsistent output that erodes brand trust.
- **No human oversight.** Full automation removes accountability. Regulatory, reputational, and factual risks accumulate silently.
- **No auditability.** Teams can't reconstruct what was published, when, or why a piece was approved or rejected.
- **Brittle architecture.** Hardcoded prompts, no A/B testing, and no regeneration loop mean a single bad run blocks the pipeline.

This project addresses all four failure modes in a single composable workflow.

---

## Solution Overview

A structured, multi-stage pipeline that treats content generation as a system — not a script.

```
Trigger → [A/B Generation] → [LLM Quality Gate] → [Human Review via Email]
                                    ↑ retry if score < threshold
                                              ↓
                              [Approve / Reject with reason]
                                              ↓
                         [Google Sheets: Publications + Audit Log]
```

Two post variants are generated in parallel (A/B), each independently scored by a second LLM acting as judge. Only content above the quality threshold reaches human review. The human validator receives a rich HTML email with both variants, scores, AI feedback, and a generated visual — then approves or rejects via a single click. Every decision is logged immutably.

---

## Key Features

| Feature | Implementation |
|---|---|
| **Parallel A/B generation** | Two independent LLM calls, merged before human review |
| **LLM-as-judge scoring** | Separate Groq call returns `{ score, feedback, approved }` in strict JSON |
| **Regeneration loop** | IF node re-routes low-scoring content back to generation (score < 8/10) |
| **Rich HTML validation email** | Inline post previews, score badges, AI feedback, generated image, one-click CTA |
| **Structured rejection form** | Webhook-served HTML form requiring mandatory rejection reason before submission |
| **Dual logging** | Publications sheet (status, content, image) + Audit Log (every run, regardless of outcome) |
| **Image generation** | Pollinations.ai (Flux model) at 1200×628px — LinkedIn banner standard |
| **Webhook-based decision routing** | Stateless, browser-native — no polling or long-running connections |

---

## Architecture Overview

### Core Components

- Topic Generator → ensures variability
- LLM Generator (A/B) → parallel content creation
- LLM Judge → automated scoring (JSON output)
- Quality Gate → regeneration loop
- Human Validation → email + webhook decision
- Storage → Google Sheets (audit + publication)

### Data Flow Diagram

See [`docs/architecture.md`](docs/architecture.md) for the full component breakdown and [`architecture.png`](architecture.png) for the visual diagram.

---

## System Design Decisions

See [`docs/design-decisions.md`](docs/design-decisions.md) for detailed rationale. Key choices:

- **Why A/B testing?** Single-variant generation has no baseline. A/B surfaces which prompt structure, tone, or hook format performs better over time — even before publishing metrics are available.
- **Why LLM-as-judge?** Human review of every post doesn't scale. An automated quality gate filters the bottom tier, so human attention is reserved for genuine editorial decisions.
- **Why Google Sheets (not a database)?** Zero infrastructure overhead, native Google Workspace integration, and immediate human-readable audit trail. Tradeoffs are documented.
- **Why webhook-based human validation?** Email clients render HTML reliably. A simple GET webhook requires no frontend, no auth session, and works on any device.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Workflow orchestration | [n8n](https://n8n.io) (self-hosted or cloud) |
| LLM inference | [Groq API](https://groq.com) — `llama-3.1-8b-instant` |
| Image generation | [Pollinations.ai](https://pollinations.ai) — Flux model |
| Email delivery | Gmail (OAuth2 via n8n) |
| Storage | Google Sheets (OAuth2 via n8n) |
| Webhook tunneling (dev) | [ngrok](https://ngrok.com) |
| Webhook tunneling (prod) | Self-hosted n8n with public URL, or Cloudflare Tunnel |

---

## Setup Instructions

### Prerequisites

- n8n installed (`npm install -g n8n` or Docker: `docker run -p 5678:5678 n8nio/n8n`)
- A [Groq API key](https://console.groq.com)
- A Google account with Gmail and Sheets access
- ngrok (for local development) or a public-facing n8n URL

### Step 1 — Import the Workflow

1. Start n8n: `n8n start` (default port: 5678)
2. Open `http://localhost:5678`
3. Go to **Workflows → Import from file** → select `workflow.json`

### Step 2 — Configure Credentials

**Groq API**
- n8n → Credentials → New → Header Auth
- Header name: `Authorization`
- Value: `Bearer YOUR_GROQ_API_KEY`

**Gmail**
- n8n → Credentials → New → Google OAuth2
- Required scope: `gmail.send`
- Follow Google Cloud Console OAuth setup; add n8n callback URI as authorized redirect

**Google Sheets**
- n8n → Credentials → New → Google Sheets OAuth2
- Required scope: `spreadsheets`

### Step 3 — Configure Environment Variables

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

```env
GROQ_API_KEY=your_groq_api_key_here
GOOGLE_SHEETS_ID=your_google_sheet_id_here
BASE_URL=https://your-n8n-domain.com
EMAIL_RECEIVER=reviewer@yourcompany.com
```

### Step 4 — Set Up Google Sheet

Create a Google Sheet with two tabs:
- **Publications** — columns: `Timestamp`, `Status`, `Post`, `Image URL`, `Score`, `Decision`, `Reason`
- **Audit Log** — columns: `Timestamp`, `Status`, `Post Preview`, `Image URL`, `Score`, `Feedback`, `Reason`

Update the Sheet ID in the Approved, Rejected, and Audit Log nodes (or use the `GOOGLE_SHEETS_ID` environment variable).

### Step 5 — Configure Webhook Base URL

**Development (ngrok):**
```bash
ngrok http 5678
```
Copy the HTTPS URL into the `webhook_base_url` field in the **Edit Fields** node.

**Production:**
Set `BASE_URL` in your environment to your public n8n URL. Update the Edit Fields node accordingly.

### Step 6 — Configure Email Recipient

In the **Send a message** node, replace the `To` field with your reviewer's email address, or reference the `EMAIL_RECEIVER` environment variable.

### Step 7 — Run

1. Activate the workflow
2. Click **Execute Workflow** (or configure a Schedule trigger for automated runs)
3. Check the reviewer's inbox for the validation email
4. Click Approve A, Approve B, or Reject
5. Verify entries in Google Sheets

---

## Example Output

### Generated Post (Approved, Score: 9/10)

> See [`examples/example_post_1.txt`](examples/example_post_1.txt) and [`examples/example_post_2.txt`](examples/example_post_2.txt)

### Validation Email

> See [`examples/sample_email.html`](examples/sample_email.html) for the HTML template

---

## Scalability & Improvements

See [`docs/improvements.md`](docs/improvements.md) for the full roadmap. Highlights:

- **Queue system** (RabbitMQ / Redis) for parallel topic processing at scale
- **Webhook authentication** (HMAC-signed URLs) to prevent unauthorized approvals
- **Retry strategies** with exponential backoff on Groq API failures
- **Observability** via structured logging to Datadog / Grafana
- **Replace ngrok** with Cloudflare Tunnel or a fixed-domain self-hosted deployment
- **LinkedIn API integration** once `w_member_social` OAuth is approved

---

## Security Considerations

- All API keys are stored in **n8n Credentials** (AES-256 encrypted at rest) — never hardcoded in node parameters.
- Gmail and Google Sheets use **OAuth2** — no passwords stored anywhere in the pipeline.
- The `BASE_URL` should be migrated to an **n8n environment variable** in production, not stored in the Set node.
- Webhook URLs currently carry post content as query parameters. In production, replace with a short-lived token that resolves to content server-side.
- The rejection form does not authenticate the submitter. Add HMAC-signed, time-limited tokens to webhook URLs before exposing to untrusted validators.
- Groq API key should be rotated regularly. Scope to minimum required permissions.

---

## Use Cases

**Content & Marketing Agencies**
Automate first-draft LinkedIn content for multiple clients. Human editors review only pre-scored, image-ready posts — cutting review time by 60–70%.

**B2B SaaS Startups**
Maintain a consistent publication cadence without hiring a full-time social media manager. The audit log provides accountability for compliance-conscious teams.

**Automation Consultants**
Use this workflow as a template for any approval-gated content type: newsletters, press releases, ad copy. Swap the LLM prompt and storage target to adapt.

**AI/LLM Practitioners**
A working reference implementation of LLM-as-judge, human-in-the-loop validation, and webhook-based state management in a production-style workflow.


## 🧠 Why this project stands out

Most AI content tools focus only on generation.

This system introduces a **3-layer validation architecture**:

- Generation (LLM)
- Automated evaluation (LLM-as-judge)
- Human validation (decision loop)

This hybrid approach significantly reduces low-quality outputs and makes the system usable in real business environments.

## 🏗 System Design Snapshot

- Stateless execution via n8n workflows
- Externalized configuration via environment variables
- Decoupled validation via webhooks
- Idempotent logging (Google Sheets as lightweight datastore)
- Retry loop for quality control

Designed to be easily migrated to:
- Queue-based systems (RabbitMQ, Kafka)
- Persistent databases (PostgreSQL)
- API-based publishing pipelines

## Future Work

- [ ] LinkedIn Marketing API integration (pending OAuth review)
- [ ] Multi-platform output (Twitter/X, newsletter, blog post) from single topic
- [ ] Feedback loop: use rejection reasons to fine-tune the generation prompt over time
- [ ] Scoring dashboard in Google Sheets with trend charts
- [ ] Slack notification as alternative to email validation
- [ ] Multi-language post generation (EN / FR / AR)
- [ ] Vector store integration for topic deduplication across runs

---

## Project Structure

```
/
├── README.md
├── workflow.json              # n8n workflow export (sanitized)
├── .env.example               # Environment variable template
│
├── /docs
│   ├── architecture.md        # Full system architecture breakdown
│   ├── design-decisions.md    # Engineering rationale for key choices
│   └── improvements.md        # Production roadmap and scaling notes
│
├── /examples
│   ├── example_post_1.txt     # Sample approved post (Variant A)
│   ├── example_post_2.txt     # Sample approved post (Variant B)
│   └── sample_email.html      # Validation email HTML template
│
└── /assets
    └── architecture.png       # System architecture diagram
```

---

## 🚀 Final Note

This project is designed as a bridge between experimental LLM workflows and production-ready systems.

It demonstrates how combining automation, evaluation, and human oversight creates AI pipelines that are not only powerful — but reliable.
## License

MIT — free to use, adapt, and deploy. Attribution appreciated but not required.
