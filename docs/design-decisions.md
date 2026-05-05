# Design Decisions

This document explains the engineering rationale behind the key architectural choices in this pipeline. Each decision involves tradeoffs — those tradeoffs are documented explicitly.

---

## 1. A/B Content Testing

**Decision:** Generate two post variants per run (Branch A and Branch B) using the same model and prompt, then present both to the human reviewer.

**Why:**
Single-variant generation has no baseline. Over time, a pipeline that always produces one post gives you no signal on what's working — you can't distinguish between a good prompt and a good topic. A/B testing at generation time lets you:

- Compare hook styles, tone, or structure in a controlled way
- Give the human reviewer a meaningful choice rather than a binary approve/reject
- Build a dataset of A vs B preferences that can later inform prompt optimization

**Alternative considered:** Generate once, re-generate on rejection. This is simpler but wastes reviewer attention on sequential evaluation rather than parallel comparison. It also adds latency — a second generation cycle only happens after the reviewer has already engaged.

**Tradeoff:** Two Groq API calls per run doubles inference cost and slightly increases execution time. At current Groq free-tier pricing, this is negligible. At scale, batching or caching topic-level context could offset this.

---

## 2. LLM-as-Judge Quality Gate

**Decision:** Use a second, isolated LLM call to score each post before it reaches human review.

**Why:**
Human review doesn't scale linearly. If 30% of generated posts are mediocre, the reviewer spends 30% of their time on content that shouldn't have reached them. An automated quality gate changes this calculus:

- The LLM judge filters the bottom tier (score < 8/10)
- Human attention is reserved for genuine editorial decisions
- The regeneration loop means the pipeline self-corrects without human intervention

The judge prompt is deliberately narrow: it evaluates against a fixed rubric (clarity, value, tone, CTA strength) and returns structured JSON. This is not subjective content strategy — it's a minimum quality bar.

**Alternative considered:** Rule-based scoring (character count, keyword presence, hashtag count). This is brittle and gameable — a post can check all the boxes and still be useless. LLM evaluation captures semantic quality that rules cannot.

**Tradeoff:** The judge uses the same model as the generator. A more powerful judge (e.g., Claude Opus or GPT-4) would be more reliable but adds cost and latency. For this use case, same-model judgment is a pragmatic starting point. Calibrate the threshold based on observed output quality over time.

**Known risk:** LLM judges can be inconsistent — the same post might score 7 on one run and 9 on another. The threshold (8/10) creates a sharp cutoff on a noisy signal. Mitigation: average two independent scoring calls, or use a wider acceptance band (7–9) with human confirmation for borderline cases.

---

## 3. Human-in-the-Loop Validation

**Decision:** Route all quality-passing content through a human reviewer before storage, via a structured HTML email with one-click approve/reject.

**Why:**
Full automation of public-facing content carries reputational, legal, and factual risks that no LLM quality gate can fully mitigate. The pipeline is designed to make human review as frictionless as possible — not to bypass it.

The specific email-based approach was chosen because:
- Email clients render HTML reliably across devices
- No frontend infrastructure required — the validation surface is the email itself
- One-click actions (webhook URLs as buttons) require no login, no app, no context switch
- The rejection form enforces structured feedback, which feeds back into prompt improvement

**Alternative considered:** Slack notification with action buttons. This is slightly more interactive but requires the reviewer to be in Slack and adds a dependency on the Slack API and block kit formatting. Email is more universal and auditable (email threads are logs).

**Tradeoff:** Email-based validation introduces latency. If the reviewer is slow, the webhook remains open longer. The current implementation handles this by responding to the webhook immediately (HTTP 200 before processing) and decoupling execution from browser session. For time-sensitive content, a Slack notification as a secondary nudge is a reasonable addition.

---

## 4. Google Sheets as Storage Layer

**Decision:** Use Google Sheets (two tabs: Publications and Audit Log) as the primary storage layer.

**Why:**
Google Sheets was chosen over a database for deliberate, practical reasons:

- **Zero infrastructure overhead.** No database to provision, back up, or maintain.
- **Immediate human readability.** Non-technical stakeholders can view, filter, and export the publication history without a dashboard.
- **Native Google Workspace integration.** Gmail and Sheets share the same OAuth flow, reducing credential complexity.
- **Audit trail by default.** Append-only rows with timestamps are a natural audit log.

**Tradeoffs acknowledged:**
- Google Sheets has a 10 million cell limit. At one row per run (two posts), this supports roughly 5 million executions before requiring migration.
- Concurrent writes from multiple workflow instances could cause row conflicts. Google Sheets is not an ACID-compliant datastore.
- Query performance degrades significantly beyond ~100k rows. For high-volume deployments, migrate to PostgreSQL or BigQuery with a Sheets-based dashboard layer.
- There is no schema enforcement. A misconfigured node can write malformed data silently.

**When to migrate:** When execution volume exceeds ~1,000 runs/month, or when multiple concurrent pipelines need to write simultaneously, migrate the storage layer to a proper database. The n8n nodes for Postgres and MySQL are drop-in replacements for the Sheets append nodes.

---

## 5. Webhook-Based Decision Routing

**Decision:** Use GET webhooks with query parameters to carry the human decision back into the workflow.

**Why:**
The simplest mechanism that works. GET webhooks are:
- Triggerable from an email link (no JavaScript required)
- Compatible with all email clients (including plain-text fallback)
- Stateless — the decision and all context (post text, image URL, score) travel in the URL
- Easy to debug (visible in browser, curl-testable)

**Security tradeoff:** Query parameters are visible in server logs, email clients, and browser history. For sensitive content, this is a meaningful risk. Mitigation options:
1. Replace content parameters with a short-lived token that resolves server-side
2. Add HMAC signing to webhook URLs (token = HMAC(secret, post_id + expiry))
3. Use POST webhooks with a form body (requires JavaScript in the email, not universally supported)

Current implementation prioritizes simplicity over confidentiality. For production deployments handling regulated or confidential content, option 1 or 2 should be implemented before go-live.

---

## 6. Immediate Webhook Response Pattern

**Decision:** The Validation Webhook node responds with HTTP 200 immediately, before routing to the Approved/Rejected/Audit nodes.

**Why:**
n8n webhook nodes hold the HTTP connection open until the execution completes. If downstream nodes (Sheets writes, error handling) are slow, the reviewer's browser shows a loading spinner — or times out at 30 seconds, which appears as a failure even if the workflow succeeded.

By inserting a "Respond to Webhook" node immediately after receiving the request, we decouple the HTTP response from the business logic execution. The reviewer sees a confirmation page instantly. n8n continues processing in the background.

This is a standard pattern for webhook-triggered workflows and should be applied to any n8n webhook node where downstream processing is not instantaneous.

---

## 7. Mandatory Rejection Reason (Rejection Form)

**Decision:** Rejection does not complete with a single click. The reviewer is redirected to a form requiring a free-text reason before the rejection is submitted.

**Why:**
Without mandatory rejection reasons, the audit log accumulates low-information entries ("Rejected — no reason"). These are useless for prompt improvement and make it impossible to distinguish between "post was factually wrong," "post was off-brand," and "reviewer clicked the wrong button."

Forcing a structured reason:
- Creates a feedback dataset for prompt iteration
- Prevents accidental rejections (two-step confirmation)
- Makes the audit log actionable, not just archival

**Tradeoff:** Adds friction to the rejection flow. This is intentional — rejection should require slightly more effort than approval, as it produces more work (regeneration) and loses the generated asset.
