# System Architecture

## Overview

The pipeline is composed of three logical stages: **Generation**, **Validation**, and **Storage**. Each stage is independently traceable and replaceable without affecting the others.

```
┌─────────────────────────────────────────────────────────────────────┐
│                         GENERATION STAGE                            │
│                                                                     │
│  [Manual/Schedule Trigger]                                          │
│         │                                                           │
│         ▼                                                           │
│  [Topic Selector] ──────────────────────────────────                │
│         │                           │                               │
│         ▼                           ▼                               │
│  [Generate Text A]          [Generate Text B]                       │
│         │                           │                               │
│         ▼                           ▼                               │
│  [Prepare Quality A]        [Prepare Quality B]                     │
│         │                           │                               │
│         ▼                           ▼                               │
│  [Quality Scorer A]         [Quality Scorer B]                      │
│         │                           │                               │
│         ▼                           ▼                               │
│  [IF score >= 8?]           [IF score >= 8?]                        │
│    YES │   NO                 YES │   NO                            │
│        │   └── loop back         │   └── loop back                 │
│        ▼                         ▼                                  │
│           [MERGE (append)]                                          │
│                  │                                                  │
│                  ▼                                                  │
│          [Prepare AB Data]                                          │
│                  │                                                  │
│                  ▼                                                  │
│          [Generate Image]                                           │
│                  │                                                  │
│                  ▼                                                  │
│           [Edit Fields]   ← sets BASE_URL, timestamps, URLs        │
└──────────────────────────────────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         VALIDATION STAGE                            │
│                                                                     │
│  [Send HTML Email] → reviewer inbox                                 │
│         │                                                           │
│         │  (reviewer clicks Approve A / Approve B / Reject)        │
│         ▼                                                           │
│  [Validation Webhook /linkedin-approve]                             │
│         │                                                           │
│         ├── [Respond to Webhook] → HTTP 200 + confirmation page    │
│         │                                                           │
│         └── [IF action == "approve"]                                │
│               YES │               NO │                              │
│                   ▼                  ▼                              │
│            [→ Storage]    [Reject Form Webhook /reject-form]        │
│                                      │                              │
│                           [Respond with HTML form]                  │
│                                      │                              │
│                           (reviewer submits reason)                 │
│                                      │                              │
│                           [redirect → /linkedin-approve             │
│                            ?action=reject&reason=...]               │
└─────────────────────────────────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                          STORAGE STAGE                              │
│                                                                     │
│  [Approved] → Google Sheets: Publications                           │
│     Columns: Status=PUBLISHED, Post, Image URL,                     │
│              Timestamp, Score, Decision                             │
│                                                                     │
│  [Rejected] → Google Sheets: Publications                           │
│     Columns: Status=REJECTED, Post, Image URL,                      │
│              Timestamp, Score, Decision, Reason                     │
│                                                                     │
│  [Audit Log] → Google Sheets: Audit Log (ALWAYS written)           │
│     Columns: Timestamp, Status, Post Preview (200 chars),           │
│              Image URL, Score, Feedback, Reason                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Component Details

### Topic Selector (Code node)

Randomly selects a content topic from a predefined array. This is intentionally simple — the topic list can be externalized to a database, a Google Sheet, or an API endpoint to support dynamic content calendars.

**Output:** `{ topic: string }`

**Extension points:**
- Replace with a Sheets lookup for editorial calendar control
- Add topic frequency tracking to prevent repetition
- Support multi-language topic arrays

---

### Text Generators — Branch A and B (HTTP Request → Groq)

Two independent calls to the Groq Chat Completions API using the same model (`llama-3.1-8b-instant`) and the same system prompt. Parallel execution is handled natively by n8n's branching model.

The system prompt enforces:
- Professional LinkedIn tone
- Plain text only (no markdown, no asterisks)
- Defined structure: hook → insight → CTA → hashtags
- Maximum 1300 characters

**Retry:** Both nodes have `retryOnFail: true` with 3-second wait, catching transient Groq API errors.

---

### Quality Preparation (Code nodes)

Strips raw Groq response formatting (escaped quotes, stray newlines) before passing content to the scorer. This is a necessary normalization step — LLM output is not always cleanly parseable by the next node without preprocessing.

---

### Quality Scorers — A and B (HTTP Request → Groq)

A second, isolated LLM call using the same model in a "judge" role. The prompt instructs the model to return **only** a JSON object with three fields:

```json
{
  "score": 8,
  "feedback": "Strong hook and clear value proposition. CTA could be more specific.",
  "approved": true
}
```

**Why strict JSON?** The next node (IF) needs to parse `score` as a number. Free-text evaluation would require brittle regex. Strict output formatting is enforced in the prompt.

---

### Quality Gate — IF nodes (score >= 8)

The threshold of 8/10 was chosen as a conservative floor. Posts below this score loop back to the corresponding generator. The loop is bounded by n8n's native execution limits (configurable).

**False positive risk:** The LLM judge can occasionally score mediocre content highly. The human validation step provides the final editorial safeguard.

---

### Merge (Append mode)

Waits for both Branch A and Branch B to complete (both must pass the quality gate) before continuing. Uses n8n's Merge node in append mode — no data transformation, just synchronization.

---

### AB Data Aggregator (Code node)

Combines the two branches into a single data object:

```json
{
  "post_a": "...",
  "post_b": "...",
  "score_a": 9,
  "score_b": 8,
  "feedback_a": "...",
  "feedback_b": "..."
}
```

This flat structure makes downstream templating straightforward — no nested access needed in the email HTML.

---

### Image Generator (HTTP Request → Pollinations.ai)

Calls the Pollinations.ai image generation API with a topic-derived prompt. The response is a binary image file (LinkedIn banner format: 1200×628px).

Parameters:
- `model=flux` — higher quality output
- `nologo=true` — clean output without watermark
- `seed={{ Math.floor(Math.random() * 1000) }}` — ensures visual variety across runs

**Note:** Pollinations.ai is a free, unauthenticated API. For production, consider replacing with Stability AI or DALL-E 3 for SLA guarantees and usage controls.

---

### Edit Fields (Set node)

Constructs all derived fields needed downstream:
- `image_url` — fully encoded Pollinations URL
- `approve_url` / `reject_url` — webhook URLs with post content encoded as query parameters
- `webhook_base_url` — configurable base URL (replace with environment variable in production)
- `timestamp` — formatted in the target timezone

**This is the primary configuration node.** In production, `webhook_base_url` should be injected via n8n environment variable rather than hardcoded here.

---

### Validation Email (Gmail node)

Sends an HTML email to the configured reviewer address. The email body contains:
- Post A and Post B displayed side by side
- Quality score badges (color-coded by threshold)
- AI feedback text for each variant
- Generated image preview
- Three action buttons: Approve A | Approve B | Reject

The approve/reject links are direct webhook URLs — clicking them triggers the next stage with no intermediate page or login required.

---

### Validation Webhook (`/linkedin-approve`)

Receives the human decision as a GET request with query parameters:
- `action` — `approve` or `reject`
- `version` — `A` or `B`
- `post_text` — URL-encoded post content
- `image_url` — URL-encoded image URL
- `quality_score` — numeric score
- `feedback` — LLM feedback text
- `reason` — rejection reason (if applicable)

Immediately responds with HTTP 200 and a confirmation HTML page. This prevents browser timeouts on slow n8n processing. The data then flows to the routing IF node.

---

### Rejection Form Webhook (`/reject-form`)

Serves an HTML form requiring the reviewer to provide a mandatory free-text rejection reason before submitting. On submit, the form redirects to `/linkedin-approve` with `action=reject&reason=<encoded reason>`.

This prevents low-information rejections ("no reason given") from polluting the audit log and eliminates the ability to reject accidentally.

---

### Storage — Publications Sheet

Appends one row per approved or rejected post. This sheet is the operational record — used for scheduling approved content and reviewing what was rejected and why.

---

### Storage — Audit Log

Appends one row for every execution, regardless of outcome. This is the compliance record — it captures the full decision trail including AI feedback, scores, and reviewer decisions.

**The Audit Log node always runs.** It is positioned after the Approved and Rejected branches merge, ensuring nothing is missed even if upstream nodes encounter errors.

---

## External Service Dependencies

| Service | Purpose | Auth | SLA |
|---|---|---|---|
| Groq API | LLM inference (generation + scoring) | API Key (Header Auth) | Best-effort (free tier) |
| Pollinations.ai | Image generation | None | No SLA |
| Gmail | Email delivery | OAuth2 | Google SLA |
| Google Sheets | Data storage | OAuth2 | Google SLA |
| ngrok / public URL | Webhook accessibility | ngrok authtoken | Session-based (dev) |
