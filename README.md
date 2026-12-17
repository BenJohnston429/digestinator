# Digestinator: a self-hosted daily newsletter digest for Gmail, built on n8n and OpenRouter

Digestinator is a pair of [n8n](https://n8n.io) workflows that help you take back a Gmail inbox from newsletters.

1. **Subscription audit.** Scans the last 30 days of your mail and emails you a report of every newsletter-style sender: how much each one sends, how much of it you leave unread, what kind of sender it is, and a suggested action. The full list comes as a CSV with each sender's unsubscribe link, so you can tidy up in one sitting. If your inbox is out of control, the report says so, in a friendly way.
2. **Daily digest.** Every morning, rolls the newsletters you keep into one email, sorted into **your own Gmail labels**, with a one-line summary of each and a link that opens the original on any device, phone included. Then it files them away: labelled, archived and marked as read.

Everything runs in your own n8n instance, with your own Gmail and OpenRouter accounts. There is no hosted service.

| Audit report | Daily digest |
| --- | --- |
| ![Example audit email built from dummy data](docs/sample-audit-email.png) | ![Example digest email built from dummy data](docs/sample-digest-email.png) |

Both examples use invented senders and data.

## What it will and won't do

- It **never unsubscribes, deletes or archives anything for you**, and it never opens unsubscribe links. You do the unsubscribing; the report just makes it quick.
- The **audit changes nothing in your mailbox**. It reads message headers and sends you one email.
- The **digest** only labels, archives and marks as read the newsletters that appear in the digest it has just sent, and only after Gmail confirms the send. Newsletters that fit none of your labels go in an "Other newsletters" section; anything that may not be a newsletter (receipts, account notices, personal mail) stays in your inbox untouched and is listed at the bottom of the digest. Each of these actions can be switched off, and **preview mode** (on by default) sends the digest but changes nothing.
- Each subject in the digest is a **read link** that opens that one email in any browser, phone included, through a small page your own n8n serves. Gmail has no link that opens a specific email on a phone, so this is how the digest stays usable there. See [Read links](#read-links-opening-emails-on-your-phone).

## How the audit works

```mermaid
flowchart LR
    A[Run audit] --> B[Config]
    B --> C[Gmail: list matching<br/>messages, 30 days]
    C --> S[Email you: started,<br/>ready in about N minutes]
    C --> D[Gmail: fetch headers only,<br/>slowly, with one retry]
    D --> E[Group senders<br/>threads, unread, unsubscribe link]
    E --> F[Jev via OpenRouter:<br/>sender Type]
    F -->|no answer| G[Fallback model]
    F --> H[Rules from Config:<br/>suggested action]
    G --> H
    H --> I[CSV + HTML summary]
    I --> J[Gmail: send report to you]
```

1. **Find newsletters.** A broad Gmail search (`unsubscribe OR category:promotions OR category:updates OR category:social OR category:forums`, excluding your own mail) lists candidate messages. Gmail search can't filter on headers, so the workflow then fetches **headers only** for each message and keeps those with a `List-Unsubscribe` header.
2. **Group senders** by display name plus domain, so different Substack publications and LinkedIn job alerts versus LinkedIn social stay separate. A merge/split map in Config handles exceptions. It counts **threads, not messages**, so a burst of replies in one thread counts once.
3. **Classify** each sender's Type (Editorial newsletter, Retail promo, Job alerts, Social, Music or other notifications, Product updates, Marketing, Other) with [Jev](https://openrouter.ai/typesafe/jev-1.14) through OpenRouter's Decisions API, which returns one of your Types plus a confidence score. If Jev can't answer, a fallback model (Claude Haiku 5.5, with a JSON schema) tries; anything still unknown becomes "Other".
4. **Suggest an action** (Unsubscribe, Switch to digest, Switch to daily, Switch to weekly, Keep, Your call) with plain rules in Config based on Type, volume and unread %. No model is involved, and every suggestion is labelled as one.
5. **Report.** You get an HTML summary (headline volume, reading time, top 10 senders, impact of each suggestion) and two CSV attachments: **Senders** (one row per sender, with a blank "Your decision" column and the unsubscribe link) and **Notes** (method and caveats for that run).

## How the digest works

```mermaid
flowchart LR
    A[07:00 schedule<br/>or Run digest now] --> B[Config]
    B --> C[Gmail: your labels,<br/>create Digested if missing]
    C --> D[Gmail: new inbox mail,<br/>not yet digested]
    D --> E[Headers: keep mail with<br/>List-Unsubscribe]
    E --> F{Already has one<br/>of your labels?}
    F -->|yes| H[Keep that category]
    F -->|no| G[Jev: one of your labels,<br/>Other newsletter or<br/>Not a newsletter]
    G -->|label| H
    G -->|other newsletter| O[Other newsletters<br/>section]
    G -->|not a newsletter| X[Left in your inbox,<br/>listed in the digest]
    O -->|listed, no summary| K
    H --> I[Gmail: body text,<br/>short excerpt]
    I --> J[Haiku: one-line summary<br/>per email, in batches]
    J --> R[Read links:<br/>random token per email]
    R --> K[Gmail: send digest to you]
    K -->|sent, preview off| L[Label, archive,<br/>mark read]
```

1. **Find new newsletters.** Inbox mail from the last `digest.lookbackDays` days that isn't from you, isn't a Digestinator email and doesn't already carry the processed label (`Digested`). Like the audit, it fetches headers only and keeps mail with a `List-Unsubscribe` header.
2. **Categorise with your labels.** The categories are the Gmail labels you have already made, so the digest follows however you organise your mail; nothing is built in. Mail that already carries one of your labels (from your own filters, say) keeps it. For the rest, Jev looks at each sender's name, domain and recent subjects and chooses one of your labels, "Other newsletter" or "Not a newsletter", with a probability for each:
   - a label it picks with at least `digest.minConfidence` (0.4) is used;
   - otherwise, if the sender is more likely a newsletter than not, it goes in an **Other newsletters** section at the end of the digest (archived and marked processed, but given no category label);
   - anything that looks like a receipt, account notice or personal mail stays in your inbox untouched. The digest lists these at the bottom, by sender, with the reason, so you can see what to add a label or filter for.
3. **Summarise.** For each email in your labelled categories it takes a plain-text excerpt (up to `digest.charsPerEmail` characters, links stripped) and sends it to the summariser in batches of up to `digest.summaryBatchSize` emails per category, so even a big section stays within the model's output limit. The summariser writes a one-line summary of what each email actually contains. Email text is passed as data, with instructions to ignore anything inside it. The **Other newsletters** section is not summarised by default (`digest.summariseOther`): it is listed compactly, by sender and linked subject, and those message bodies are never downloaded or sent to OpenRouter. It is the pile you are most likely to unsubscribe from, so it costs nothing and stays short.
4. **Send.** One HTML digest, grouped by category in your label colours. Each subject is a read link that opens the email on any device, with a small "Gmail" link beside it for desktop. Links are built from the workflow's own data (Gmail message IDs and random tokens), never from model output, and all email and model text is HTML-escaped.
5. **Tidy up, only after a successful send.** One Gmail call per category adds the `Digested` label and the category label, removes it from the inbox and marks it read. If the send fails, the run stops and nothing in your mailbox changes; the next run picks the same mail up again.

## Prerequisites

- **n8n**, self-hosted (Docker, npm or a server) on a recent version. The audit is fine on a laptop. The daily digest needs an always-on machine, because n8n only runs schedules while it is running. n8n Cloud is untested but may work. The digest uses n8n **data tables**, so use a version that has them.
- **For read links on your phone:** your n8n reachable over HTTPS from the phone (see [Read links](#read-links-opening-emails-on-your-phone)). Without that, the digest still works, with Gmail links.
- **A Gmail OAuth2 credential in n8n**, backed by your own Google Cloud project and OAuth client (see [Gmail OAuth setup](#gmail-oauth-setup)).
- **An OpenRouter account and API key**, added to n8n as an *OpenRouter* credential.
- **For the digest: some Gmail labels.** Every label you have created becomes a digest category, so you need at least one. Labels named for what the mail is about ("Tech", "Recipes", "Local news") work best.

**What the Gmail credential allows.** The credential lets n8n read your mail, apply labels, archive and send mail as you. The audit only reads headers and sends one email to you. The digest also reads message bodies, creates one label (`Digested`), and labels and archives the mail it digests. Reports and digests are sent from your own address to yourself.

## Setup

### Audit

1. **Import the workflow.** In n8n, go to *Workflows > Import from file* and choose [`workflows/digestinator-audit.json`](workflows/digestinator-audit.json).
2. **Select your credentials.** Credential references do not carry over between n8n instances, so open each of these nodes and pick yours:
   - Gmail OAuth2: *Get Gmail profile*, *List matching messages*, *Send start notice*, *Get message headers*, *Retry failed headers*, *Send report*
   - OpenRouter: *Classify sender (Jev)*, *Classify sender (fallback)*
3. **Edit Config** (optional). The defaults work. Leave `recipientEmail` empty to send the report to the Gmail account you connected. See [Config reference](#config-reference).
4. **Run it.** Click *Execute workflow*. The audit reads message headers slowly and steadily (4 a second by default) so Gmail never throttles it, and does the whole scan in one run. Once it has counted the matching messages, it emails you how long it will take and when to expect the report. As a guide:

   | Newsletter-style messages in the window | Time |
   | --- | --- |
   | 1,000 | about 5 minutes |
   | 5,000 | about 22 minutes |
   | 15,000 | about 1 hour |

   You can close the n8n tab while it runs if n8n itself stays running. Manual runs have no time limit unless you have set `EXECUTIONS_TIMEOUT`; if you have, raise it or set it to `-1`.

### Using it

- **Step 1: run the audit.** Read the email, then open the Senders CSV in a spreadsheet.
- **Step 2: tidy your subscriptions.** Fill in "Your decision" and use the unsubscribe links yourself. Each link is copied from the sender's own email, so only open it if you trust the sender. Re-run the audit a month later to see the difference.
- **Step 3: switch on the daily digest.** See below.

### Daily digest

1. **Import the workflow** from [`workflows/digestinator-digest.json`](workflows/digestinator-digest.json).
2. **Select your credentials** on these nodes:
   - Gmail OAuth2: *Get Gmail profile*, *Get labels*, *Create processed label*, *List new inbox mail*, *Get message headers*, *Get message body*, *Send digest*, *Label, archive and mark read*, *Get email*
   - OpenRouter: *Classify category (Jev)*, *Summarise category*
3. **Check your labels** (optional). By default every label you created is a category. If some labels aren't about newsletters ("Receipts", "Family", "Taxes"), list them in `digest.excludeLabels` so newsletters are never filed there. To use only some labels, or to tell the classifier more about a label than its name says, list them in `digest.categories` instead (see [Config reference](#config-reference)).
4. **Publish.** Publish the workflow now, with preview mode still on, so the *Read link* webhook is live and the links in your preview digest work. The 07:00 schedule also starts, but in preview mode it changes nothing.
5. **Preview.** Click *Run digest now*. With `digest.dryRun` at its default of `true`, you get a digest with a "Preview mode" banner and nothing in your mailbox changes. Check the categories and summaries; run it as often as you like.
6. **Go live.** Set `digest.dryRun` to `false`, save and **publish** again. The next run, at 07:00 in the workflow's time zone (change it on the *Every day at 07:00* node), or *Run digest now*, labels, archives and marks the digested mail read.

A run takes a couple of minutes for 100 or so emails. It also pauses for 30 seconds before sending, so Gmail's per-minute quota can recover after reading the messages.

If you also use Gmail on your phone, you may want to turn off notifications for the `Digested` label, or for the categories, so that filing doesn't ping you.

## Read links: opening emails on your phone

Gmail has no supported link that opens one specific email on a phone: the Gmail app doesn't take over web links, and Gmail in a phone browser ignores the part of the address that names the message. So each subject in the digest links to your own n8n instead:

1. When the digest is built, every email in it gets a **random 48-character token**, stored with its Gmail message ID and an expiry date in an n8n data table called `Digestinator read links`. The workflow creates the table on its first run.
2. Tapping a subject opens `https://<your n8n>/webhook/digestinator-read?t=<token>`. The *Read link* webhook looks the token up, fetches that one email from Gmail and returns it as a plain page that fits a phone screen, with an "Open in Gmail" link at the top.

**What it needs.** The workflow must be **published** (webhooks only run then), and your n8n must be reachable over **HTTPS** from wherever you read the digest. If your n8n runs only on your laptop, the links work on that laptop; on a phone they won't open, and the small "Gmail" link next to each subject is your fallback. Don't open n8n up to the internet just for this; use a VPN such as Tailscale, or set `digest.readLinks` to `false` to go back to Gmail links. The link address is worked out from your instance's webhook URL; if it comes out wrong (behind some proxies), set `digest.readLinkUrl` to your *Read link* webhook's production URL.

**Security.**
- Tokens are random and unguessable, and expire after `digest.readLinkDays` (30). Expired tokens are deleted on the next run. A link only ever opens the one email it was made for, and only emails that appeared in a digest have one.
- **Anyone with a read link can read that email until it expires.** Treat the digest like the emails in it, and don't forward it.
- The page is built from untrusted email HTML, so scripts, frames, forms and event handlers are stripped, and the page's own Content-Security-Policy blocks scripts anyway. n8n also serves webhook pages in a sandbox, apart from n8n's own pages and cookies.
- The page sends no referrer, so the token never reaches the sites the newsletter links to. Link previewers and bots are turned away.
- **Images load straight from the sender's servers**, as they would in a mail app without an image proxy. The sender can see that, and when, you opened the email, and your IP address.

## Config reference

Everything personal or tunable lives in the **Config** node (a JSON object). [`config.example.json`](config.example.json) holds the defaults.

| Key | Default | What it does |
| --- | --- | --- |
| `recipientEmail` | `""` | Where the report goes. Empty means the connected Gmail address. |
| `timezone` | `Europe/London` | Time zone for dates in the report. |
| `models.classifier` | `typesafe/jev-1.14` | OpenRouter Decisions model that picks each sender's Type. |
| `models.classifierFallback` | `anthropic/claude-haiku-5.5` | Audit: chat model used when the classifier gives no valid answer. |
| `models.summariser` | `anthropic/claude-haiku-5.5` | Digest: chat model that writes the one-line summaries. Needs `response_format` (JSON schema) support. |
| `audit.windowDays` | `30` | How far back to scan. |
| `audit.query` | see file | Gmail search used as a broad pre-filter. Widen it to catch Primary-tab newsletters that never say "unsubscribe". |
| `audit.resultCap` | `5000` | Hard cap on messages scanned. If hit, counts show as `N+` and the Notes say so. |
| `audit.fetchPerSecond` | `4` | Header fetches a second, one at a time. Slower is safer: Gmail rate-limits bursts well below its published quota. |
| `audit.sendStartNotice` | `true` | Email you when the scan starts, with the message count and an estimated finish time. |
| `audit.topN` | `0` | `0` lists every sender. Set e.g. `50` to list the top 50 and collapse the rest into one "Long tail" row; the long tail is not classified. |
| `audit.topInEmail` | `10` | Senders shown in the email body. |
| `audit.readingMinutesPerEmail` | `2` | Used for the "hours of reading a week" estimate. |
| `audit.roast` | `true` | Adds a short, friendly roast under the headline when the numbers are high (100+ senders, hours of reading a day, mostly unread), and "You are never going to read all this" to the subject when it's bad. A tidy inbox gets a compliment instead. Set `false` for a plain report. The lines come from fixed rules on the counts, not from a model. |
| `audit.roastLines` | `4` | The most roast lines to show (1 to 5). |
| `audit.roastOrder` | all five | Which roast lines to show, in order: `reading` (hours a day), `senders` (100+ senders), `topSender` (your busiest sender), `unread` (70%+ unread), `selling` (20+ senders suggested for unsubscribe). Leave a key out to drop that line. A line only appears when its threshold is met. |
| `audit.reportSubjectPrefix` | `Digestinator audit` | Report subject prefix. Also excluded from the scan so reports never count themselves. |
| `audit.types` | 8 Types | Sender Types and the description the classifier sees for each. |
| `audit.recommendations` | 6 actions | Order of rows in the impact table. |
| `audit.recommendationRules` | see file | First matching rule wins. Each rule has `type` (or `*`) and optional `minPerDay`, `maxPerDay`, `minUnreadPct`, `maxUnreadPct`, plus a `recommendation` and a `why` note. |
| `audit.senderMap` | `[]` | Merge or split senders: `{ "match": "<regex on 'Name <address>'>", "as": "Group name" }`. |
| `audit.excludeSenders` | `[]` | Senders to leave out entirely, such as your own website's notifications: regexes on `Name <address>`, e.g. `"^My Website\\b"` or `"@notifications\\.example\\.com>$"`. The Notes CSV says how many messages were left out. |

Each workflow's Config holds only the keys it reads: the audit has no `digest` section, and the digest uses just `audit.reportSubjectPrefix` (so audit reports are never digested) and `audit.excludeSenders` (so excluded senders stay excluded). [`config.example.json`](config.example.json) shows the full shared shape.

**Digest keys**

| Key | Default | What it does |
| --- | --- | --- |
| `digest.title` | `Digestinator` | Heading of the digest email. |
| `digest.subjectPrefix` | `Digestinator digest` | Subject prefix. Also excluded from the search so digests are never digested. |
| `digest.categories` | `{}` | Empty: use every label you created, in alphabetical order. Or list label names to use only those, in that order: an array (`["Tech", "Recipes"]`) or an object with a description the classifier sees (`{ "Tech": "Software, gadgets and developer news" }`). Names match case-insensitively; nested labels use the full name, e.g. `Newsletters/Tech`. |
| `digest.excludeLabels` | `[]` | Labels never used as categories, such as `"Receipts"` or `"Family"`. The processed label is always excluded. |
| `digest.otherSection` | `Other newsletters` | Heading for newsletters that fit none of your labels. Set to `""` to leave them in the inbox instead. |
| `digest.summariseOther` | `false` | Summarise the Other section too. Off: it is listed by sender and subject only, and its bodies are never fetched or sent to the summariser. |
| `digest.lookbackDays` | `7` | How far back to look for inbox mail not yet digested. |
| `digest.maxEmailsPerRun` | `200` | Cap per run; anything over it is picked up by the next run. |
| `digest.charsPerEmail` | `1500` | Length of the text excerpt sent to the summariser. |
| `digest.summaryBatchSize` | `15` | Emails per summariser request. Big categories are split into several requests so the reply is never cut off. |
| `digest.minConfidence` | `0.4` | How sure Jev must be to use one of your labels. Below it, the mail goes to the Other section (or stays in the inbox if it may not be a newsletter). A wrong section is a cheap mistake, so this is set low. |
| `digest.fetchPerSecond` | `4` | Gmail reads a second, as for the audit. |
| `digest.processedLabel` | `Digested` | Label added to everything digested; created if missing. Mail with it is never digested again. |
| `digest.labelClassified` | `true` | Also add the category label to mail the classifier placed. |
| `digest.archive` | `true` | Remove digested mail from the inbox. |
| `digest.markAsRead` | `true` | Mark digested mail as read. |
| `digest.dryRun` | `true` | Preview mode: send the digest but change nothing in the mailbox. |
| `digest.gmailAccount` | `0` | Which signed-in Google account the "open in Gmail" links open, by number: `0` is the first account signed in to your browser, `1` the second, and so on (the number in `mail.google.com/mail/u/N/`). Change it if the links open the wrong account. |
| `digest.readLinks` | `true` | Subjects open the email through the *Read link* webhook (works on phones). `false`: plain Gmail links only. |
| `digest.readLinkDays` | `30` | How long read links work. |
| `digest.readLinkUrl` | `""` | Empty: worked out from your n8n's webhook URL. Set it to the *Read link* webhook's production URL if the links point to the wrong address. |
| `digest.footer` | `That's today's inbox Digestinated. I'll be back` | Sign-off line. |

## Privacy

- Gmail data is processed in **your** n8n instance. Nothing goes to the author.
- **Audit:** for classification, OpenRouter (and the provider it routes to) receives each sender's **display name, domain and up to 3 recent subject lines**. No message bodies, no addresses of yours, no unsubscribe links.
- **Digest:** the classifier gets the same sender details, and the summariser receives each digested email's **sender name, subject and a plain-text excerpt of up to `digest.charsPerEmail` characters** (1,500 by default), with links removed. Lower the limit to send less. Emails in the Other section are not summarised by default, so their bodies are never sent. When you open a read link, the email is fetched from Gmail by your own n8n and shown to you; it goes nowhere else, but its images load from the sender's servers. Mail that isn't a newsletter (no `List-Unsubscribe` header) is never sent anywhere.
- The CSV contains unsubscribe links, which often include a token that identifies you. Don't share real reports or screenshots of them. Everything in this repo uses dummy data.
- Full policy: [PRIVACY.md](PRIVACY.md).

## Cost

- **Jev:** about $0.00002 per sender at current OpenRouter pricing, so a 300-sender audit costs under a penny. The figure is an estimate; check your OpenRouter activity page for actual spend.
- **Digest:** Jev only runs for senders without a category label, and the summaries use Claude Haiku 5.5 ($0.10 per million input tokens, $0.50 per million output at current OpenRouter pricing). At the default 1,500-character excerpts, 50 newsletters a day comes to well under a penny a day.
- **Gmail API:** free within Google's quotas. The workflow fetches headers one at a time at `audit.fetchPerSecond` (4 a second, about a fifth of Gmail's per-user quota). Any fetch Gmail still throttles is retried once after a one-minute pause; anything that fails twice is counted and flagged in the report.

## Design decisions

- **Headers only, via the Gmail API.** n8n's Gmail node returns either no `List-Unsubscribe` header (simple mode) or full message bodies (raw mode). An HTTP Request node calling `users.messages.get?format=metadata`, with the same Gmail credential, gets exactly the five headers needed and keeps memory low.
- **Untrusted input is treated as data.** Sender names and subjects are escaped in HTML. In the CSV, any cell that starts with `=`, `+`, `-` or `@` gets a leading `'` so spreadsheets don't treat it as a formula. Unsubscribe links keep only `https://` and `mailto:` (no `http://` or other schemes), have control characters and angle brackets stripped, and are never fetched. Model output is accepted only if it matches a Type in Config.
- **Rules, not a model, for suggestions.** The suggestions are deterministic and editable, so you can see exactly why a sender got its label.
- **One Config node per workflow, no shared sub-workflow.** Workflow IDs change on import, which would break forks. Both Config nodes follow the same shape, so settings shared by both (time zone, models, excluded senders) can be copied across.
- **Send first, tidy second.** The digest never archives or marks anything as read until Gmail has accepted the digest email, and it only touches the messages that appear in it.
- **Read links instead of Gmail links.** Gmail can't link to one email on a phone, so the workflow serves the email itself, behind a random expiring token in an n8n data table. No secret to configure: the token is the only key, and it opens one email.
- **The models never see message IDs.** Each email is given a short reference (`e1`, `e2`) for the summariser; summaries are matched back by reference, and only known references are accepted. Links are built from Gmail's IDs in the workflow's own data.
- **CSV, not XLSX.** n8n's spreadsheet export writes plain values without formulas or styling, so the workflow computes every total itself and ships a CSV that opens anywhere.

## Caveats

- The audit shows senders who **emailed you in the window**, not a complete subscription list. A monthly sender can be missed in a short window.
- **Unread isn't ignored.** Gmail has no open tracking and filters can mark mail read. Once the digest is running with `digest.markAsRead` on, re-runs will show its senders near 0% unread, so audit first.
- Newsletters that match none of the pre-filter terms are missed. Widen `audit.query` if your Primary tab gets them.
- The digest only looks at the **inbox**. Mail your own filters skip the inbox for is never digested, which is usually what you want.
- Read links are tested on Android (Gmail app and Chrome). They are plain web pages, so iPhone and other mail apps should work the same way.
- Summaries are written by a language model from a short excerpt. They can be wrong or miss the point; the link to the original is always there.

## Gmail OAuth setup

1. Create a Google Cloud project, enable the **Gmail API**, and configure the OAuth consent screen as **External**.
2. **Set the publishing status to "In production".** In "Testing", refresh tokens expire after about 7 days and the workflow silently stops working each week. An unverified app is fine for personal use: you'll see a "Google hasn't verified this app" warning when you connect, which you can accept for your own project.
3. Create an **OAuth client ID** (Web application). In n8n, create a *Gmail OAuth2* credential, copy the exact **OAuth Redirect URL** shown on n8n's credential screen, and add it to the client's authorised redirect URIs. It is `http://localhost:5678/rest/oauth2-credential/callback` on a default local install, and an `https://` URL on a server.
4. Paste the client ID and secret into n8n and sign in. Keep the downloaded client secret file out of any repository.

Don't expose n8n to the public internet without HTTPS. A private network, VPN or a reverse proxy with TLS is safer.

## Environment variables

None are required. On very large inboxes, these n8n settings give Code nodes more room (see [`.env.example`](.env.example)). If you have set `EXECUTIONS_TIMEOUT`, make sure it is longer than the audit's estimated run time, or `-1` for no limit.

```bash
# Docker
docker run ... -e N8N_RUNNERS_TASK_TIMEOUT=600 -e N8N_RUNNERS_MAX_OLD_SPACE_SIZE=1024 -e GENERIC_TIMEZONE=Europe/London n8nio/n8n

# npm install (macOS/Linux shell)
export N8N_RUNNERS_TASK_TIMEOUT=600 N8N_RUNNERS_MAX_OLD_SPACE_SIZE=1024 GENERIC_TIMEZONE=Europe/London
n8n start

# systemd: add to the [Service] section, then `systemctl daemon-reload && systemctl restart n8n`
Environment=N8N_RUNNERS_TASK_TIMEOUT=600
Environment=N8N_RUNNERS_MAX_OLD_SPACE_SIZE=1024
Environment=GENERIC_TIMEZONE=Europe/London
```

## Troubleshooting

- **Works for a week, then fails with an auth error:** the OAuth consent screen is still in "Testing". Set it to "In production" and reconnect the credential.
- **`redirect_uri_mismatch` when connecting Gmail:** the redirect URI in Google Cloud must match the one n8n shows exactly, including `http`/`https` and the port.
- **Counts end in `+`:** the scan hit `audit.resultCap`. Raise it.
- **The report says some messages could not be read:** Gmail rate-limited the scan. Lower `audit.fetchPerSecond` (try 2) and don't run two audits, or anything else using the same Google Cloud project, at the same time.
- **The run stops partway on a long scan:** check `EXECUTIONS_TIMEOUT` (see [Environment variables](#environment-variables)).
- **A sender you expected is missing:** it may not send a `List-Unsubscribe` header, or may not match `audit.query`.
- **Two senders you think of as one (or the reverse):** add a `senderMap` rule.
- **Digest: "No Gmail labels to use as categories":** create at least one label in Gmail. **"None of the labels in digest.categories exist in Gmail":** the names you listed must match your labels (case doesn't matter; nested labels use their full name, e.g. `Newsletters/Tech`), or empty `digest.categories` to use them all.
- **Digest: newsletters filed under an unsuitable label:** add that label to `digest.excludeLabels`, or give your labels descriptions in `digest.categories`.
- **Digest: a run failed at *Send digest* with a 403 quota error:** Gmail's per-minute quota ran out after reading the messages. Nothing was changed, and the next run retries. If it keeps happening, lower `digest.fetchPerSecond` or `digest.maxEmailsPerRun`.
- **Digest: the same newsletter keeps coming back:** preview mode is still on (`digest.dryRun`), or `digest.archive` is off and nothing marks it processed. Check for the `Digested` label on the message.
- **Digest: too much lands in Other newsletters:** use clearer label names, add descriptions in `digest.categories`, or create a label for the kind of mail that keeps landing there.
- **Digest: a sender keeps being left in the inbox:** check the "Left in your inbox" list at the bottom of the digest. If it is a newsletter you want digested, a Gmail filter that applies one of your labels fixes it for good: the digest always trusts an existing label.
- **Digest: a read link says "This link has expired":** it is older than `digest.readLinkDays`. Use the "Gmail" link beside it.
- **Digest: read links don't open at all (can't connect or 404):** publish the workflow so the webhook is live, and check your n8n is reachable from that device over HTTPS. Set `digest.readLinkUrl` if the address in the links is wrong.
- **Digest: the "Gmail" links open a Gmail error page:** the links open account number `digest.gmailAccount` (default `0`) in your browser. If you are signed in to several Google accounts, set it to the number your inbox shows in its address bar (`/mail/u/1/` means `1`).
- **No report arrived:** check the n8n execution. The report comes from your own address, so look in *Sent* or *All Mail* if a filter moved it.

## Licence

[MIT](LICENSE). Publishing and forking workflow JSON is fine. n8n itself is under the [Sustainable Use License](https://docs.n8n.io/sustainable-use-license/), which restricts offering n8n as a commercial hosted service.
