# Production Roadmap & Improvements

This document covers the gap between the current implementation and a production-grade deployment. Items are ordered by impact-to-effort ratio.

---

## High Priority

### 1. Webhook Authentication (HMAC-Signed URLs)

**Current state:** Webhook URLs carry post content as plaintext query parameters. Any party with the URL can trigger an approval.

**Solution:** Generate a short-lived signed token for each email send:

```javascript
// In the Edit Fields node or a Code node before email send
const crypto = require('crypto');
const secret = process.env.WEBHOOK_SECRET;
const payload = `${post_id}:${expires_at}`;
const token = crypto.createHmac('sha256', secret).update(payload).digest('hex');
const approve_url = `${BASE_URL}/webhook/linkedin-approve?token=${token}&expires=${expires_at}`;
```

The webhook then verifies the HMAC and rejects expired or tampered tokens before processing.

**Effort:** Medium (Code node + environment variable)
**Impact:** High — prevents unauthorized approvals, required for any content with legal or regulatory sensitivity

---

### 2. Replace ngrok with a Stable Webhook URL

**Current state:** ngrok generates a new URL on every restart, breaking all pending webhook links in email inboxes.

**Options by infrastructure preference:**

| Option | Setup | Cost | Reliability |
|---|---|---|---|
| n8n Cloud | Zero config | $20+/mo | High |
| Self-hosted n8n + reverse proxy (nginx + Let's Encrypt) | Medium | Low | High |
| Cloudflare Tunnel | Low | Free | High |
| Railway / Render (Docker) | Low | $5–10/mo | Medium–High |
| ngrok paid plan (fixed domain) | Minimal | $8/mo | Medium |

**Recommended for production:** Self-hosted n8n behind Cloudflare Tunnel. Zero cost, persistent URL, no port-forwarding required.

---

### 3. Error Handling Workflows

**Current state:** Groq API failures, Sheets write failures, and email delivery failures are not caught. A failure in any node silently stops execution.

**Solution:** Attach an Error Workflow to the main workflow:

1. In n8n, create a separate "Error Handler" workflow
2. Set it as the error workflow in the main workflow settings
3. The error workflow receives `$execution.error` with node name, error message, and input data
4. Route errors to: Slack notification + Google Sheets error log

**For Groq specifically:** The HTTP Request nodes already have `retryOnFail: true`. Add explicit error output routing with a fallback message ("Content generation temporarily unavailable") to prevent silent failures.

---

### 4. Environment Variable Management

**Current state:** `webhook_base_url`, email address, and Sheet IDs are configured inside workflow nodes.

**Solution:** Use n8n environment variables (`N8N_` prefix) for all configuration:

```bash
# .env (production)
N8N_WEBHOOK_BASE_URL=https://your-domain.com
N8N_EMAIL_RECEIVER=reviewer@yourcompany.com
N8N_GOOGLE_SHEET_ID=your_sheet_id_here
N8N_QUALITY_THRESHOLD=8
```

Reference in nodes as `{{ $env.N8N_WEBHOOK_BASE_URL }}`. This makes the workflow portable across environments (dev/staging/prod) without manual node edits.

---

## Medium Priority

### 5. Queue System for Parallel Processing

**Current state:** The workflow processes one topic at a time. To run multiple topics simultaneously, you'd need to manually trigger multiple executions.

**Solution:** Introduce a queue upstream of the pipeline:

```
[Topic Feed / Scheduler]
        │
        ▼
[Redis Queue (BullMQ)]
        │
        ▼
[n8n Workers (parallel consumers)]
        │
        ▼
[Pipeline per topic]
```

n8n supports execution queues via Redis in self-hosted deployments. Configure `EXECUTIONS_MODE=queue` and add Redis to your infrastructure. This supports horizontal scaling — add worker instances to increase throughput without changing the workflow.

---

### 6. Structured Logging and Observability

**Current state:** n8n's execution log is the only visibility into pipeline runs. No metrics, no alerting, no trend analysis.

**Recommended stack:**

- **Structured logs:** Send execution metadata (topic, scores, outcome, duration) to a logging service via HTTP Request node (Datadog, Loki, Papertrail)
- **Metrics:** Track score distribution, approval rate, and generation latency over time
- **Alerting:** Trigger Slack/PagerDuty alerts if: approval rate drops below 50%, Groq API error rate exceeds 5%, or no executions in 24h

**Minimal implementation:** Add a "Log to Sheets" Code node at the end of every execution path that writes a structured JSON row to a dedicated metrics sheet. Not as good as a real metrics system, but zero infrastructure overhead.

---

### 7. Exponential Backoff on API Failures

**Current state:** `retryOnFail: true` with a fixed 3-second wait between retries.

**Improved approach:** Implement exponential backoff with jitter using a Code node before each HTTP Request:

```javascript
const attempt = $context.retryCount || 0;
const delay = Math.min(1000 * Math.pow(2, attempt) + Math.random() * 1000, 30000);
await new Promise(resolve => setTimeout(resolve, delay));
```

This avoids thundering herd issues during Groq API rate limiting and is more resilient during brief outages.

---

### 8. LinkedIn API Integration

**Current state:** Approved content is written to Google Sheets (status: PUBLISHED) and requires manual copy-paste to LinkedIn.

**Target state:**

```javascript
// LinkedIn Share API v2
POST https://api.linkedin.com/v2/ugcPosts
Authorization: Bearer {ACCESS_TOKEN}
{
  "author": "urn:li:organization:{ORG_ID}",
  "lifecycleState": "PUBLISHED",
  "specificContent": {
    "com.linkedin.ugc.ShareContent": {
      "shareCommentary": { "text": post_text },
      "shareMediaCategory": "IMAGE",
      "media": [{ "status": "READY", "originalUrl": image_url }]
    }
  },
  "visibility": { "com.linkedin.ugc.MemberNetworkVisibility": "PUBLIC" }
}
```

**Prerequisite:** LinkedIn Marketing API access with `w_member_social` scope, which requires LinkedIn's formal OAuth review process (typically 2–4 weeks). The current Sheets-based fallback is the correct interim approach.

---

## Lower Priority / Future Work

### 9. Feedback Loop for Prompt Improvement

Rejected posts include a mandatory reason. Over time, these reasons form a dataset that can be used to improve the generation prompt:

- Cluster rejection reasons by category (tone, factual error, off-brand, too generic)
- Update system prompt to explicitly prohibit the most common failure patterns
- A/B test prompt variants against each other using approval rate as the metric

**Implementation:** A monthly Code node that reads the last N rejection reasons from the Audit Log and summarizes them into a prompt update suggestion using an LLM call.

---

### 10. Multi-Platform Output

The generation stage currently targets LinkedIn post format (1300 char, hashtags, professional tone). The same topic can generate multiple format variants in parallel:

- LinkedIn post (current)
- Twitter/X thread (280 chars × N)
- Newsletter paragraph
- Blog post outline

This requires separate system prompts per platform and independent quality scorers per format. The Merge node naturally supports N-way synchronization.

---

### 11. Topic Deduplication with Vector Search

**Current state:** Topics are selected randomly. The same topic can be generated multiple times within a short window.

**Solution:** Embed approved post titles using a lightweight embedding model and store vectors in a simple vector store (Supabase pgvector, Chroma, or Pinecone). Before generation, check cosine similarity against recent posts — if similarity > 0.85, skip and select a different topic.

This prevents audience fatigue from repetitive content and ensures topic variety without manual calendar management.
