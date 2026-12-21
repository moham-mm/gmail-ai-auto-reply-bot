# Gmail AI Auto-Reply Bot

An n8n workflow that reads every new email in a Gmail inbox, decides whether it deserves a reply, writes one in the owner's voice, saves it as a draft and logs the decision in a Google Sheet. Nothing is ever sent automatically.

- Live demo page: https://inboxfive.surge.sh
- Demo video (40 seconds): https://youtu.be/41WWNWWi_Gg
- The same demo, in this repo: [email-auto-reply-bot-demo.mp4](email-auto-reply-bot-demo.mp4)

## The problem

A work inbox is mostly the same few questions. Answering them takes a block of the morning, and skipping them looks careless to whoever is waiting.

## How it works

1. **Gmail Trigger** polls the inbox every minute. The search filter skips the owner's own address, promotions, social and spam, and no-reply, notification and newsletter senders.
2. **AI Agent** (OpenRouter chat model) with a **Structured Output Parser** returns one JSON object per email: `{decision: ALLOW | IGNORE, reply, reason}`. One model call does the classification and the writing.
3. **IF** branches on `decision`.
4. **ALLOW** goes to Gmail's create-draft node with the thread ID and a `Re:` subject, so the reply lands in the right thread and waits for a human. **IGNORE** drafts nothing.
5. **Google Sheets** appends a row for every email: date, from, subject, reply or the word `skipped`.

## Guardrails

- **Drafts, never sends.** The owner reads and sends.
- **No reply loops.** An early version replied to a no-reply address and started a 17-message loop, which is why the sender filters and a NO_REPLY rule exist.
- **Allergy flag.** If an email mentions allergies, the draft opens with `[ALLERGY - OWNER MUST CHECK]`.
- **Error alerting.** A second workflow on n8n's Error Trigger emails the workflow name, the failing node and the error message when a production run breaks.

## How to run it

1. n8n, local or hosted.
2. Credentials: Gmail OAuth2, Google Sheets OAuth2, an OpenRouter API key.
3. A Google Sheet with a log tab: `Date | From | Subject | Reply`.
4. Import the workflow JSON, attach the three credentials, set the spreadsheet and tab, activate.

## What is still missing

- It runs only while the laptop and Docker are on. It is not deployed to a server yet.
- The Gmail OAuth app is in Testing mode in Google Cloud, so tokens expire every 7 days and need re-consent.
- **Included:** `workflows/gmail-ai-auto-reply-bot.json` (the bot) and `workflows/error-alert.json` (the error workflow that emails me when a run fails). These are n8n exports you import into your own n8n. They are not a runnable app: every credential was removed before publishing, so you attach your own Gmail, Google Sheets and OpenRouter credentials after importing.
