# Digestinator Privacy Policy

Last updated: 15 December 2026

Digestinator is a free, open-source pair of n8n workflows by Ben Johnston: a subscription audit that reports which bulk senders fill your Gmail inbox, and a daily digest that summarises your newsletters. This page explains what happens to your data when you use them.

## The short version

Digestinator runs entirely inside **your own** n8n instance. I do not operate a server that receives your email, and I never see, collect, store or sell your Google account data.

## Who is responsible

- You self-host Digestinator and create your own Google Cloud OAuth client. You are the controller of the data it processes.
- The author of the project is Ben Johnston, London, UK. To get in touch, use the contact page: <https://www.ben-johnston.co.uk/get-in-touch/>

## What data the workflows access

When you connect your Google account, you grant your own n8n instance access to Gmail. Depending on the workflow, Digestinator can:

- Read message headers and content (sender, subject, date, `List-Unsubscribe` header, body) to identify bulk senders and newsletters.
- Apply labels, archive messages and optionally mark them as read (digest workflow only, after a confirmed send).
- Send an email from your own account to yourself (the audit report and the digest).

Digestinator never unsubscribes you from anything, never deletes messages, and never visits unsubscribe links on your behalf.

## Where the data goes

- **Your n8n instance:** processing happens here. OAuth tokens are stored in your n8n credential store.
- **OpenRouter and the model providers it routes to:** if you enable classification or summaries, email subject lines and text excerpts are sent to the models you configure through your own OpenRouter account. Their privacy terms apply to that data.
- **Nowhere else.** No data is sent to the author or to any analytics service.

## Google API Services User Data Policy

Digestinator's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Specifically:

- Gmail data is used only to provide the audit and digest features described above.
- Gmail data is not used for advertising, and is not sold or transferred to third parties except as needed to provide those features (for example, sending text to your chosen language model) or to comply with law.
- No humans read your Gmail data, other than you in your own n8n instance.

## Retention and deletion

Digestinator keeps no data of its own. Any retention is in your n8n execution history and the reports and digests you receive by email. You can delete executions in n8n, delete the credential, and revoke access at any time at <https://myaccount.google.com/permissions>.

## Security

Treat your n8n instance and credentials like any other system holding mailbox access: keep n8n updated, use HTTPS, and revoke tokens you no longer need.

## Changes

If this policy changes, the updated version will be posted at this URL with a new date.

## Contact

Questions: <https://www.ben-johnston.co.uk/get-in-touch/>
