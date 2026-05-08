# ⚡ Mail Notifier Fast

> **Real-time (1–5 sec) Gmail → Gemini classification → Telegram alerts. Multi-account support.**
>
> AI-powered Gmail filter that classifies incoming mail and pushes only the important ones to Telegram instantly. Register multiple Gmail addresses under a single bot, each with its own watch list.

![Version](https://img.shields.io/badge/version-2.0--multi-blue)
![Latency](https://img.shields.io/badge/Latency-1~5%20sec-brightgreen)
![Multi-Account](https://img.shields.io/badge/Multi--account-yes-purple)
![i18n](https://img.shields.io/badge/i18n-ko%20%7C%20en-yellow)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-2.5%20Flash-4285F4?logo=google&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

> 🇰🇷 Korean version of this README: [Sweet-Butters/mail-notifier-fast](https://github.com/Sweet-Butters/mail-notifier-fast)

---

## 🎯 Why this exists

To **never miss must-not-miss email** — interview schedules, acceptance letters, messages from key contacts — that would otherwise get buried under ads and notices.

Naive keyword filters trip on ads that mention "interview" — too many false positives. So this project uses an **LLM that understands the email's context** to decide whether you should be notified.

I previously built [`mail-notifier`](https://github.com/Sweet-Butters/mail-notifier) (the slow version) which polls Gmail every 10 minutes via GitHub Actions cron. Receiving a real acceptance email 10 minutes late was annoying. **This fast version pushes alerts in 1–5 seconds.**

## ⚖️ Slow version vs Fast version (this repo)

| Aspect | [Slow version](https://github.com/Sweet-Butters/mail-notifier) | **Fast version (this repo)** |
|---|---|---|
| Mail alert latency | ~10 min average (cron interval) | **1–5 sec** (Gmail Pub/Sub push) |
| Bot command response | ~10 min | **1–3 sec** (Telegram webhook) |
| Mechanism | Polling (periodic Gmail fetch) | **Event-driven** (push on mail arrival) |
| Multi-account | ❌ (1 mailbox only) | ✅ **multiple Gmails simultaneously** |
| Infrastructure | GitHub Actions cron | Cloud Run + Pub/Sub + Cloud Storage |
| Entry barrier | No card needed | **GCP billing required** (free tier covers usage, but card registration is mandatory) |
| Operating cost | $0 / month | **$0 / month** (Cloud Run · Pub/Sub free tier) |
| 24/7 operation | ✅ (works even when PC is off) | ✅ |
| First-time setup | ~30 min | ~1 hour |

**TL;DR**: slow = "good enough free version". fast = "true real-time + multi-mailbox".

## ✨ Features

- ⚡ **Real-time alerts** — Gmail Pub/Sub `users.watch` triggers immediately on mail arrival
- 🧠 **AI classification** — Gemini 2.5 Flash decides whether to notify based on senders, content, and your watch list
- 📬 **Multi-account** — manage multiple Gmail accounts from one bot with independent watch / blocked / sender lists per account
- 🏷 **Account aliases** — register short aliases like `@y` to avoid typing full emails
- 🔇 **Noise filtering** — school notices, ads, receipts, newsletters auto-suppressed
- 🚫 **1-tap blocking** — every alert includes a `/block` shortcut; one tap permanently silences a sender
- 🌐 **i18n** — Korean / English bot UI (`lang ko|en`)
- 🔄 **Auto-renewal** — Gmail watch expires after 7 days; Cloud Scheduler renews daily automatically
- 📈 **Quota tracking** — Gemini daily usage monitored; Telegram alert when limit is hit
- 🛡 **Failure alerts** — watch renewal failures send Telegram notification immediately so you can act

## 🏗 Architecture

```
[New mail in Gmail]                       [User bot command]
         │                                          │
         ▼                                          ▼
[Gmail.users.watch]                  [Telegram webhook]
         │                                          │
         ▼                                          │
[Pub/Sub topic]                                     │
         │                                          │
         └──────────────┐         ┌─────────────────┘
                        ▼         ▼
                ┌────────────────────────┐
                │   Cloud Run (FastAPI)  │
                │ /pubsub  /telegram/..  │
                └────────┬───────────────┘
                         │
        ┌────────────────┼────────────────┐
        ▼                ▼                ▼
  [Gemini 2.5      [Cloud Storage    [Telegram
   classifier]     per-account state] sendMessage]
                         ▲
                         │
            [Cloud Scheduler — daily 09:00 UTC]
            → /renew-watch (Gmail watch renewal)
```

## 🛠 Tech Stack

| Layer | Tech |
|---|---|
| Language | Python 3.12 |
| Web framework | FastAPI + uvicorn |
| LLM | Google Gemini 2.5 Flash (free tier) |
| Mail input | Gmail API `users.watch` (Pub/Sub push) |
| Notifications | Telegram Bot API (webhook) |
| Compute | GCP Cloud Run (serverless, scale-to-zero) |
| Message queue | GCP Pub/Sub |
| State storage | GCP Cloud Storage (per-account) |
| Auth | OAuth2 Installed App flow (per-account) |
| Automation | Cloud Scheduler (watch renewal) |

## 📁 Project Structure

```
mail_fast/
├── app.py              # FastAPI: /pubsub, /telegram/{secret}, /renew-watch/{secret}, /
├── bot_handler.py      # Bot command dispatcher + multi-account + aliases + smart parse
├── classify.py         # Gemini classification (account-aware)
├── state.py            # Cloud Storage backend (per-account paths)
├── i18n.py             # Korean / English messages (single source-of-truth dict)
├── send_telegram.py    # Telegram sendMessage wrapper
├── Dockerfile          # Cloud Run container
├── requirements.txt
├── deploy.sh           # 8-step automated deploy
├── .env.example
├── .gitignore
└── .dockerignore
```

## 🚧 Entry Barriers

To run this on your own account, you'll need:

### 1. GCP billing enabled ⚠️ The biggest hurdle

- A Google Cloud project with **billing account linked** (free tier covers actual usage, but card registration is mandatory)
- Some institutional accounts (`.edu`, `.ac.kr`) may have Google Pay card registration blocked (`OR-KCCSEH-11` error)
- Workaround: use a personal `@gmail.com` account to create a separate GCP project (cross-project pattern)

### 2. OAuth Test users — manual registration

- Each Gmail you want to monitor must be added to the **OAuth consent screen Test users** before `acc add`
- Manual via GCP Console (no automation API for this)
- The bot includes the link in `acc add` response for guidance

### 3. Telegram bot

- One bot from BotFather → token
- Your chat_id (exchange a message with the bot once → extract from `getUpdates`)

### 4. Gemini API key

- Free from [Google AI Studio](https://aistudio.google.com/apikey)
- Stays within Gemini 2.5 Flash free tier (~250 RPD)

### 5. Time investment

- First-time setup: **~1 hour** (GCP console + code deploy + first OAuth)
- Adding a new account: ~5 min (Test user registration + OAuth flow)

## 🚀 Setup

### 1. Prerequisites

- Python 3.12+ (for local testing)
- gcloud CLI authenticated (with a billing-enabled GCP account)
- Telegram bot + chat_id
- Gemini API key

### 2. GCP — Gmail API + OAuth Client

```
1. Create a new project at https://console.cloud.google.com (e.g., my-mail-fast)
2. APIs & Services → Library → enable Gmail API
3. OAuth consent screen → External
   - Fill in app name, support email, etc.
   - Add Gmail addresses you want to track as Test users
4. Credentials → + OAuth client ID → Desktop app → download JSON
5. Save as credentials_fast.json
```

### 3. Configure .env

```bash
cp .env.example .env
# Fill in:
# TELEGRAM_TOKEN, TELEGRAM_CHAT_ID
# TELEGRAM_WEBHOOK_SECRET (random hex: openssl rand -hex 16)
# GEMINI_API_KEY
# GCP_PROJECT_ID, GCS_BUCKET (must be globally unique), DEFAULT_LANG=en
```

### 4. Deploy

```bash
bash deploy.sh
```

Automated 8 steps:
1. Enable APIs (Pub/Sub, Cloud Run, Storage, etc.)
2. Create GCS bucket (per-account state storage)
3. Create Pub/Sub topic
4. Grant Gmail SA publisher role
5. Build & deploy Cloud Run
6. Create Pub/Sub push subscription
7. Set Telegram webhook
8. Cloud Scheduler for daily watch renewal (09:00 UTC)

### 5. Register your first account (via phone bot)

After deploy, in Telegram:

```
help                              ← see command menu
acc add YOUR_GMAIL@gmail.com       ← starts OAuth flow
                                   bot replies with OAuth URL + Test users guidance

# Follow OAuth steps → "site can't be reached" page
# Copy the URL from the address bar → send to bot:

acc confirm http://localhost:8080/?state=...&code=...
                                   bot saves token + registers Gmail watch + confirms

# Now you can use:
add hr@somecorp.com                 ← add important sender (1 account = no @ needed)
watch CompanyX intern offer         ← add expected mail keyword
list                                ← see current settings
```

## 🤖 Bot Commands

Send to your bot in Telegram. Slash (`/`) is optional.

### Account Management
| Command | Action |
|---|---|
| `acc` | List registered accounts |
| `acc add EMAIL` | Register new mail (starts OAuth) |
| `acc confirm URL` | Complete OAuth (paste redirect URL) |
| `acc remove EMAIL` | Unregister mail |
| `acc alias y = me@example.com` | Set short alias (use as `@y` later) |
| `acc alias remove y` | Remove alias |
| `acc copy @src @dst` | Copy config (senders + watching + blocked) |

### Per-Account: Senders / Watch / Blocked
| Command | Action |
|---|---|
| `add EMAIL` or `add @account EMAIL` | Add important sender |
| `remove EMAIL` | Remove sender |
| `watch DESC` or `watch @account DESC` | Add expected mail keyword |
| `unwatch N` | Remove watch entry (#index) |
| `block EMAIL` | Block sender (skipped without classifier call) |
| `unblock EMAIL` | Unblock |

### Info / Settings
| Command | Action |
|---|---|
| `list` or `list @account` | All accounts / single account settings |
| `status` | System status |
| `quota` | Gemini usage (progress bar) |
| `lang ko\|en` | Switch UI language |
| `help` | Command menu |

### Smart Parsing
Email addresses are auto-extracted from anywhere in the argument:
- `acc add email me@gmail.com` → only `me@gmail.com` is used (`email` ignored)
- Tolerant to typos

## 📊 Cost

| Item | Usage (typical) | Free tier | Cost |
|---|---|---|---|
| Cloud Run | ~few requests/day | 2M req/mo | $0 |
| Pub/Sub | ~30 messages/day | 10GB/mo | $0 |
| Cloud Storage | <1MB | 5GB | $0 |
| Cloud Scheduler | 1 job, 30 calls/mo | 3 jobs/billing account | $0 |
| Gemini 2.5 Flash | ~30 calls/day | ~250 RPD estimated | $0 |
| Gmail API | ~30 calls/day | 1B quota units/day | $0 |
| **Total** | | | **$0 / month** |

⚠️ Free tier converts to paid if usage spikes. Set a budget alert in GCP Billing.

## 🔒 Security

- All secrets (`.env`, `credentials_fast.json`, OAuth tokens) are gitignored — never committed
- Cloud Run env vars are encrypted at rest by GCP
- Gmail scope is `gmail.readonly` only — no modify, delete, or send
- Cloud Run endpoints protected by secret URL paths (`/telegram/{secret}`, `/renew-watch/{secret}`)
- Telegram bot only processes commands from the registered chat_id (others ignored)
- Per-account OAuth tokens stored in Cloud Storage, isolated by account path

## 🚧 Limitations

| Limitation | Impact / Workaround |
|---|---|
| GCP billing required | Some `.edu` accounts blocked from card reg — use personal `@gmail.com` GCP project |
| OAuth Test users manual | Each new email needs console step (no automation API) |
| OAuth app unverified | "Google hasn't verified this app" warning → click "Advanced" → "Go to (unsafe)" |
| Gemini free tier 5–10 RPM | Burst of mail arriving at once may delay some processing |
| Gmail watch 7-day expiration | Cloud Scheduler renews daily (built-in) |
| GCP Monitoring SMS for KR | Korean phone numbers not supported — Telegram alerts cover this |

## 📝 Implementation Notes

- **Classification schema**: instead of category labels (interview/acceptance/important-sender), uses a simple `notify: bool` + one-sentence `reasoning`. From the user's perspective, the binary decision is what matters; category labels were noise.
- **Watch matching**: deliberately loose — even partial keyword matches trigger. But explicit ad/event contexts are filtered as `notify=false`.
- **First-run baseline**: first event just records `history_id` (no alert flood from old mail).
- **Quota exhaustion handling**: only updates `history_id` up to the last successfully processed mail — unprocessed mail is retried after quota reset.
- **Per-account routing**: Pub/Sub message's `emailAddress` field identifies which account's mail arrived → loads that account's state and token.

## 📋 License

MIT — fork and modify freely. See [LICENSE](LICENSE).

---

<sub>Built by [@Sweet-Butters](https://github.com/Sweet-Butters)</sub>
