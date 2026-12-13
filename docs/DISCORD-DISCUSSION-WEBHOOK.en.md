# Publish for discussion → Discord (Incoming Webhook)

A universal guide: how a proposals website can **open a Discord thread / forum post without a bot**.

Pattern: the document lives on the **website**; Discord gets an **announcement + link** and is where discussion happens. For Publish itself you only need an **Incoming Webhook** — not an Application Bot, not user OAuth.

---

## 1. Why this pattern

Problems it solves:

- only moderators can create threads in `#proposals`,
- authors paste PDFs by hand or ping an admin,
- the community wants to discuss on Discord, while the canonical text stays on the site.

Target flow:

1. The author prepares the proposal on the website (form + field validation).
2. **Last step of creation:** the author clicks **Publish for discussion**.
3. The backend sets status to “in discussion” and calls the webhook → Discord creates a post/thread with an embed + link to the site.
4. The community discusses **inside** the thread; they do not need Create Thread.
5. **Only after discussion** does a human (curator / council) send it to a vote or defer it.

**A bot is not required** for step 3. A bot becomes useful when the app must read channels, moderate, sync roles, handle slash commands, and so on.

---

## 2. Roles in the process

| Role | Scope |
|------|--------|
| **Author** | writes the proposal on the site; as the **last step** clicks **Publish for discussion** |
| Webhook | the only “actor” that opens a **new** thread / post in the channel |
| Community | reads and writes **inside** the thread |
| Curator / council | **after discussion**: sends to vote or defers (does not open the thread for the author) |

Publish is the author’s action, not a moderator’s. The curator is not the gate for “may we announce discussion” — they are the gate for **“do we go to a vote.”**

To avoid flooding the channel with half-finished packets: form validation + Publish rate limits (see §7), and on Discord turn off Create Thread for @everyone.

---

## 3. Architecture (no repo file names)

```
[ Author on the site — last step of the form ]
   Publish for discussion button
           │
           ▼
[ Backend API ]
   1. auth (author identity)
   2. validation (required fields, Publish limits)
   3. persist status = "discussion"
   4. call Discord Incoming Webhook
           │
           ▼
POST https://discord.com/api/webhooks/{id}/{token}?wait=true
   JSON: embeds + thread_name
           │
           ├─ OK  → message + thread / forum post
           └─ error with thread_name → optional retry without thread_name

…discussion on Discord…

[ Curator / council ]
   after discussion → vote | defer | reject
```

Resilience rules:

- a Discord outage **should not roll back** site status (or: retry queue + clear UI message),
- no webhook configured → Publish on the site still works; Discord = skip,
- webhook URL only in server secrets (never in the frontend).

---

## 4. Webhook payload (minimum)

Discord accepts, among other fields:

| Field | Meaning |
|-------|---------|
| `username` / `avatar_url` | display name and avatar of the “app” in the channel |
| `embeds[]` | title, short description, meta fields, **link to the proposal page** |
| `thread_name` | thread / forum post title (max **100** characters) |
| `?wait=true` | response includes message `id` and `channel_id` (for a new thread, often the thread id) |

Skeleton example:

```json
{
  "username": "DAO Proposals",
  "avatar_url": "https://example.com/icon.png",
  "thread_name": "Short proposal title",
  "embeds": [
    {
      "title": "Proposal title",
      "url": "https://example.com/proposals/123",
      "description": "Short summary for Discord (keep it short; full text stays on the site).",
      "color": 16417340,
      "fields": [
        { "name": "Read", "value": "[Open on the website](https://example.com/proposals/123)" }
      ]
    }
  ]
}
```

`thread_name` behaviour:

- **Forum** channel → new forum post with that name,
- **Text** channel with threads → message + public thread,
- unsupported channel / bad perms → often HTTP 400; implement a **fallback**: same body without `thread_name`.

---

## 5. Discord setup (step by step)

### 5.1 Channel

1. Create a **Forum** channel (preferred for a proposal list) or a Text channel for discussion.
2. Edit channel → **Integrations** → **Webhooks** → **New Webhook**.
3. Copy the URL → app secret, e.g. `DISCORD_WEBHOOK_URL`.

The webhook is **bound to that channel**. The app does not log in as a user.

### 5.2 Permissions — webhook / integration

On the channel (and category, if it overrides perms):

| Permission | Why |
|------------|-----|
| View Channel | visibility |
| Send Messages | embed body |
| Create Public Threads | thread from a message (Text) |
| Send Messages in Threads | optional follow-up posts in the thread |
| Forum: create posts | without this, `thread_name` often fails |

Not required: Administrator, Manage Server, Message Content Intent, a separate Bot Token for Publish.

### 5.3 Permissions — regular members (anti flood of *new* threads)

| Grant | Do not grant (if Publish comes from the site) |
|-------|-----------------------------------------------|
| View Channel | **Create Public Threads** / Create Posts (Forum) |
| Send Messages **in Threads** (or in a forum post) | Manage Webhooks |

Then only the webhook (or a moderator by hand) opens a new thread. The community discusses inside it — no Create Thread on the channel.

That stops **spam of new proposal threads on Discord**.  
**Spam of messages inside a thread** is a separate issue (Slowmode, AutoMod, moderation) — it does not require a bot for Publish.

---

## 6. What to build on the application side

Minimum contract:

1. **Publish endpoint** (authenticated).
2. **Validation** of the packet (title, summary, canonical link).
3. **Persist status** `discussion` (or equivalent).
4. **HTTP client** → `POST` webhook URL with `thread_name` + embed.
5. **Error handling**: log, UI message, optional retry without `thread_name`.
6. **Config**: webhook URL + public site base URL (links in the embed).

Optional later (still no bot required for Publish):

- second call / same URL when a vote opens,
- store `message_id` / `channel_id` on the proposal (deep link to the thread),
- retry queue on Discord 5xx.

When to **consider a bot** instead of (or beside) a webhook:

- you need to read history / reactions / thread state,
- auto-archive, forum tags with logic beyond the webhook,
- slash commands, role sync, moderation.

For “site clicked Publish → thread appeared with a link,” a bot is unnecessary.

---

## 7. Anti-spam (flood of **new** proposals / threads)

This is not a “bot vs webhook” problem. Keep limits on the **website**:

| Mechanism | Example |
|-----------|---------|
| Publish rate limit | N publishes / identity / week |
| Cooldown | min. X hours between Publishes |
| Quality gate | required fields before Publish unlocks |
| Who clicks Publish | **author** (last step); curator only at the vote |
| Discord perms | @everyone without Create Thread |

Without an API-side limit, the webhook alone does not stop flood — it only stops manual Create Thread on Discord.

---

## 8. Rollout checklist

- [ ] Forum or Text channel for proposals
- [ ] Incoming Webhook on that channel; URL only in backend secrets
- [ ] Webhook can: Send Messages + create threads/posts
- [ ] @everyone: no Create Thread / Create Post; can write inside threads
- [ ] Publish button → API → status + `POST` webhook (`thread_name` + embed + site link)
- [ ] Fallback without `thread_name` on HTTP 400
- [ ] Site Publish still works when Discord is down
- [ ] Publish rate limit per author; button as the author’s last creation step
- [ ] (Optional) store thread id returned by `?wait=true`

---

## 9. In one sentence

**The author finishes creation with Publish for discussion → the webhook opens the thread (no bot) → the community discusses → only then does the curator send it to a vote; Create Thread off for @everyone; Publish limits live on the application.**
