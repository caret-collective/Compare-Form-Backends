<div align="center">
  <h1 class="projectName">Compare Form Backends</h1>

  <p class="projectBadges">
    <img src="https://johng.io/badges/category/Document.svg" alt="Project category" title="Project category">
    <img src="https://img.shields.io/github/languages/top/caret-collective/Compare-Form-Backends.svg" alt="Language" title="Language">
    <img src="https://img.shields.io/github/repo-size/caret-collective/Compare-Form-Backends.svg" alt="Repository size" title="Repository size">
    <a href="LICENSE">
      <img src="https://img.shields.io/github/license/caret-collective/Compare-Form-Backends.svg" alt="Project license" title="Project license"/>
    </a>
  </p>

  <p class="projectDesc">
      A comparison of free form backend services for static sites
  </p>

  <br/>
</div>


## 👋 About

Want to add a contact form to your [Jamstack](https://jamstack.wtf/) or static site? Form backend services can help you do that.

This repository is a comparison of free form backend services for static sites. It includes a list of services, their features, and limitations. The list is divided into two sections: open-source and self-hostable services, and free plans from popular form backend providers.

This list is not exhaustive, and there may be other services available that are not listed here. If you find any inaccuracies or have suggestions, feel free to open an issue or submit a pull request. We aim to make this list as accurate as possible, but keep in mind that features and pricing may change over time. Refer to the providers' websites for the most up-to-date information.


## ⚖️ Plans

### Open source and self-hostable

Open source form backends that you can host yourself. These services usually have an instance available for public use as well. If there are usage limits that apply to this instance, they will be in the table below.

|        Provider | Sites | Forms | Submissions | Email Addresses | Private Email Address | Custom Redirect Page | Direct replies | Auto Responder | File Attachments | Domain Whitelist | Spam Protection | Web Dashboard | Email Notifications | Integrations | Webhooks | Team Collaboration | Standalone | Notes                                                                                                                         |
| --------------: | :---: | :---: | :---------: | :-------------: | :-------------------: | :------------------: | :------------: | :------------: | :--------------: | :--------------: | :-------------: | :-----------: | :-----------------: | :----------: | :------: | :----------------: | :--------: | ----------------------------------------------------------------------------------------------------------------------------- |
| [Formbase] | 🤔 | 🤔 | 🤔 | ✅ 1 per form <sup>[1.5][1.5]</sup> | ✅ <sup>[1.6][1.6]</sup> | ⛔ Return button only <sup>[1.7][1.7]</sup> | ⛔ <sup>[1.8][1.8]</sup> | ⌛ <sup>[1.9][1.9]</sup> | ✅ 1 file, 1 image <sup>[1.10][1.10]</sup> | 🤔 | ✅ Honeypot, disposable email detection <sup>[1.12][1.12]</sup> | ✅ <sup>[1.13][1.13]</sup> | ✅ <sup>[1.14][1.14]</sup> | ⌛ Zapier, Notion <sup>[1.15][1.15]</sup> | 🤔 | ⌛ <sup>[1.17][1.17]</sup> | ✅ <sup>[1.18][1.18]</sup> |  |
| [Formify] | 🤔 | 🤔 | 🤔 | ✅ 1 (owner) <sup>[3.5][3.5]</sup> | ✅ <sup>[3.6][3.6]</sup> | ⛔ Inline success message <sup>[3.7][3.7]</sup> | ⛔ <sup>[3.8][3.8]</sup> | ⛔ <sup>[3.9][3.9]</sup> | ⛔ <sup>[3.10][3.10]</sup> | 🤔 | 🤔 | ✅ <sup>[3.13][3.13]</sup> | ✅ <sup>[3.14][3.14]</sup> | 🤔 | 🤔 | 🤔 | ✅ <sup>[3.18][3.18]</sup> | Sign in with GitHub or Google. <sup>[3.19][3.19]</sup> |
| [formie] | 🤔 | 🤔 | 🤔 | ✅ Owner, team members <sup>[2.5][2.5]</sup> | ✅ <sup>[2.6][2.6]</sup> | ✅ <sup>[2.7][2.7]</sup> | ⛔ <sup>[2.8][2.8]</sup> | 🤔 | 🤔 | 🤔 | ✅ reCAPTCHA <sup>[2.12][2.12]</sup> | ✅ <sup>[2.13][2.13]</sup> | ✅ <sup>[2.14][2.14]</sup> | 🤔 | 🤔 | ✅ <sup>[2.17][2.17]</sup> | ✅ <sup>[2.18][2.18]</sup> | Sign in with GitHub or Google. <sup>[2.19][2.19]</sup> |
| [HeyForm] | 🤔 | 🤔 | ✅ Configurable quota <sup>[20.4][20.4]</sup> | 🤔 | ✅ <sup>[20.6][20.6]</sup> | ✅ <sup>[20.7][20.7]</sup> | 🤔 | 🤔 | ✅ <sup>[20.10][20.10]</sup> | 🤔 | ✅ Google reCAPTCHA, GeeTest, Akismet, IP limits <sup>[20.12.1][20.12.1], [20.12.2][20.12.2]</sup> | ✅ <sup>[20.13][20.13]</sup> | ✅ <sup>[20.14][20.14]</sup> | ✅ Zapier, Make, analytics and marketing tools <sup>[20.15][20.15]</sup> | ✅ <sup>[20.16][20.16]</sup> | ✅ Workspace invitations <sup>[20.17][20.17]</sup> | ✅ <sup>[20.18][20.18]</sup> | Conversational form builder, CSV export. <sup>[20.19.1][20.19.1], [20.19.2][20.19.2]</sup> |
| [MailBear] | ✅ ∞ (wildcard) <sup>[4.2][4.2]</sup> | ✅ ∞ <sup>[4.3][4.3]</sup> | 🤔 | ✅ Multiple <sup>[4.5][4.5]</sup> | ✅ <sup>[4.6][4.6]</sup> | ⛔ JSON response <sup>[4.7][4.7]</sup> | ✅ <sup>[4.8][4.8]</sup> | ⛔ <sup>[4.9][4.9]</sup> | ⛔ <sup>[4.10][4.10]</sup> | ✅ <sup>[4.11][4.11]</sup> | ✅ Rate limiting (5 requests/min per IP) <sup>[4.12.1][4.12.1], [4.12.2][4.12.2]</sup> | ✅ Grafana (metrics only) <sup>[4.13][4.13]</sup> | ✅ <sup>[4.14][4.14]</sup> | ✅ Prometheus, Grafana <sup>[4.15][4.15]</sup> | 🤔 | 🤔 | ✅ <sup>[4.18][4.18]</sup> | Email, subject and content are required. <sup>[4.19][4.19]</sup> |
| [OpenformStack] | 🤔 | ✅ ∞ <sup>[5.3][5.3]</sup> | 🤔 | ✅ Multiple <sup>[5.5][5.5]</sup> | ✅ <sup>[5.6][5.6]</sup> | ✅ <sup>[5.7][5.7]</sup> | ⛔ <sup>[5.8.1][5.8.1], [5.8.2][5.8.2]</sup> | ✅ Custom subject, message <sup>[5.9][5.9]</sup> | ⛔ <sup>[5.10][5.10]</sup> | ⛔ <sup>[5.11][5.11]</sup> | ✅ ByeSpam, honeypot, rate limiting (5 requests/min per IP) <sup>[5.12.1][5.12.1], [5.12.2][5.12.2]</sup> | ✅ Inbox, spam folder, CSV export <sup>[5.13][5.13]</sup> | ✅ <sup>[5.14][5.14]</sup> | 🤔 | ✅ <sup>[5.16][5.16]</sup> | ✅ Shared workspaces <sup>[5.17][5.17]</sup> | ✅ <sup>[5.18][5.18]</sup> | Google sign-in required. <sup>[5.19][5.19]</sup> |
| [sendm8] | ✅ ∞ <sup>[6.2][6.2]</sup> | ✅ 100 forms and lists combined <sup>[6.3.1][6.3.1], [6.3.2][6.3.2]</sup> | ✅ 1,000/month per form <sup>[6.4][6.4]</sup> | ✅ 10 per account <sup>[6.5][6.5]</sup> | ✅ With form ID <sup>[6.6][6.6]</sup> | ✅ Same site or allowed domains <sup>[6.7][6.7]</sup> | ✅ <sup>[6.8][6.8]</sup> | ⛔ <sup>[6.9][6.9]</sup> | ✅ 5 files, 5 MB/file, 10 MB/submission, 250 MB/account <sup>[6.10][6.10]</sup> | ✅ 10 domains, subdomains included <sup>[6.11][6.11]</sup> | ✅ Honeypot, rate limits, IP blocklists, heuristics, Turnstile, phishing checks, Workers AI (Cloudflare only) <sup>[6.12.1][6.12.1], [6.12.2][6.12.2], [6.12.3][6.12.3]</sup> | ✅ Inbox, spam folder, CSV and JSON export <sup>[6.13][6.13]</sup> | ✅ Resend, daily digest <sup>[6.14][6.14]</sup> | ✅ Discord, Slack, Telegram <sup>[6.15][6.15]</sup> | ✅ Signed webhooks, retries <sup>[6.16][6.16]</sup> | ⛔ <sup>[6.17][6.17]</sup> | ✅ <sup>[6.18][6.18]</sup> | AGPL-3.0. Cloudflare Workers or Docker. Limits are configurable defaults. <sup>[6.19.1][6.19.1], [6.19.2][6.19.2]</sup> |


### Free

Free plans from popular font backend providers. Trial plans are also included in this section as long as they are not time-limited.

|        Provider |            Plan             | Sites | Forms | Submissions | Email Addresses | Private Email Address | Custom Redirect Page | Direct replies | Auto Responder |         File Attachments          | Domain Whitelist |                                         Spam Protection                                          | Web Dashboard | Email Notifications |                  Integrations                  | Webhooks | Team Collaboration | Standalone | Notes |       |       |       |
| --------------: | :-------------------------: | :---: | :---: | :---------: | :-------------: | :-------------------: | :------------------: | :------------: | :------------: | :-------------------------------: | :--------------: | :----------------------------------------------------------------------------------------------: | :-----------: | :-----------------: | :--------------------------------------------: | :------: | :----------------: | :--------: | ----- | :---: | :---: | :---: |
| [99Inbound] | Free <sup>[7.2][7.2]</sup> | 🤔 | ✅ 2 <sup>[7.4][7.4]</sup> | ✅ 100/month per account <sup>[7.5][7.5]</sup> | 🤔 | ✅ <sup>[7.7][7.7]</sup> | 🤔 | 🤔 | ⛔ <sup>[7.10][7.10]</sup> | 🤔 | 🤔 | ✅ Honeypot (endpoints), automatic filtering (form builder) <sup>[7.13][7.13]</sup> | ✅ <sup>[7.14][7.14]</sup> | ✅ Basic <sup>[7.15][7.15]</sup> | ✅ Slack <sup>[7.16][7.16]</sup> | ⛔ <sup>[7.17][7.17]</sup> | 🤔 | ✅ <sup>[7.19][7.19]</sup> | 50% extra entries the first month over quota. <sup>[7.20][7.20]</sup> |       |       |       |
| [Basin] | Free <sup>[8.2][8.2]</sup> | ✅ ∞ (externally hosted) <sup>[8.3][8.3]</sup> | ✅ 1 <sup>[8.4][8.4]</sup> | ✅ 50/month <sup>[8.5][8.5]</sup> | ✅ Multiple (CC, BCC) <sup>[8.6][8.6]</sup> | ✅ <sup>[8.7][8.7]</sup> | ⛔ <sup>[8.8][8.8]</sup> | ✅ <sup>[8.9][8.9]</sup> | ⛔ <sup>[8.10][8.10]</sup> | ✅ 100 MB storage, virus scanning <sup>[8.11.1][8.11.1], [8.11.2][8.11.2]</sup> | ✅ <sup>[8.12][8.12]</sup> | ✅ Basic filtering, reCAPTCHA v2/v3, hCaptcha, Turnstile, Cloudflare WAF <sup>[8.13.1][8.13.1], [8.13.2][8.13.2]</sup> | ✅ <sup>[8.14][8.14]</sup> | ✅ Per submission, weekly summary <sup>[8.15][8.15]</sup> | ✅ Zapier <sup>[8.16][8.16]</sup> | ⛔ <sup>[8.17][8.17]</sup> | ⛔ <sup>[8.18][8.18]</sup> | ✅ <sup>[8.19][8.19]</sup> | 30-day retention. Spam does not count toward the quota. <sup>[8.20.1][8.20.1], [8.20.2][8.20.2]</sup> |       |       |       |
| [Form.taxi] | Free <sup>[9.2][9.2]</sup> | 🤔 | ✅ 3 <sup>[9.4][9.4]</sup> | ✅ 40/month per account <sup>[9.5.1][9.5.1], [9.5.2][9.5.2]</sup> | ✅ 5 <sup>[9.6][9.6]</sup> | ✅ <sup>[9.7][9.7]</sup> | ✅ <sup>[9.8][9.8]</sup> | ✅ <sup>[9.9][9.9]</sup> | ⛔ <sup>[9.10][9.10]</sup> | ⛔ <sup>[9.11][9.11]</sup> | ✅ Skipped if hostname is missing <sup>[9.12][9.12]</sup> | ✅ Machine learning, IP blocklist, email validation, honeypot <sup>[9.13][9.13]</sup> | ✅ One-month archive, CSV, XLSX, JSON export <sup>[9.14.1][9.14.1], [9.14.2][9.14.2]</sup> | ✅ <sup>[9.15][9.15]</sup> | ✅ Zapier, Make, Pipedream, OttoKit <sup>[9.16][9.16]</sup> | ✅ JSON POST <sup>[9.17.1][9.17.1], [9.17.2][9.17.2]</sup> | 🤔 | ✅ <sup>[9.19][9.19]</sup> | Viewing submissions above the monthly quota requires an upgrade. <sup>[9.20][9.20]</sup> |       |       |       |
| [FormBackend] | Free <sup>[10.2][10.2]</sup> | 🤔 | ✅ 1 <sup>[10.4][10.4]</sup> | ✅ 50/month <sup>[10.5][10.5]</sup> | ⛔ 0 <sup>[10.6][10.6]</sup> | ✅ <sup>[10.7][10.7]</sup> | ⛔ Customizable thank-you page only <sup>[10.8.1][10.8.1], [10.8.2][10.8.2]</sup> | ⛔ <sup>[10.9][10.9]</sup> | ⛔ <sup>[10.10][10.10]</sup> | ⛔ <sup>[10.11][10.11]</sup> | 🤔 | ⛔ <sup>[10.13][10.13]</sup> | ✅ CSV export <sup>[10.14.1][10.14.1], [10.14.2][10.14.2]</sup> | ⛔ <sup>[10.15][10.15]</sup> | ✅ Claude, Cursor (MCP) <sup>[10.16][10.16]</sup> | ⛔ <sup>[10.17][10.17]</sup> | ⛔ <sup>[10.18][10.18]</sup> | ✅ <sup>[10.19][10.19]</sup> | Optional auto-deletion after 7, 14 or 30 days. <sup>[10.20][10.20]</sup> |       |       |       |
| [Formcake] | Free <sup>[11.2][11.2]</sup> | ✅ ∞ <sup>[11.3][11.3]</sup> | ✅ 2 <sup>[11.4][11.4]</sup> | ✅ 10/month <sup>[11.5][11.5]</sup> | ⛔ 0 <sup>[11.6.1][11.6.1], [11.6.2][11.6.2]</sup> | ✅ <sup>[11.7][11.7]</sup> | ✅ HTML forms only <sup>[11.8][11.8]</sup> | ⛔ <sup>[11.9.1][11.9.1], [11.9.2][11.9.2]</sup> | ⛔ <sup>[11.10.1][11.10.1], [11.10.2][11.10.2]</sup> | ⛔ <sup>[11.11][11.11]</sup> | ✅ Domains, subdomains <sup>[11.12][11.12]</sup> | ✅ Honeypot <sup>[11.13.1][11.13.1], [11.13.2][11.13.2]</sup> | ✅ Submission filtering <sup>[11.14][11.14]</sup> | ⛔ <sup>[11.15.1][11.15.1], [11.15.2][11.15.2]</sup> | ⛔ <sup>[11.16.1][11.16.1], [11.16.2][11.16.2]</sup> | ⛔ <sup>[11.17.1][11.17.1], [11.17.2][11.17.2]</sup> | 🤔 | ✅ <sup>[11.19][11.19]</sup> | 90-day retention. Spam does not count toward the quota. <sup>[11.20.1][11.20.1], [11.20.2][11.20.2]</sup> |       |       |       |
| [Formcarry] | Baby <sup>[12.2][12.2]</sup> | 🤔 | ✅ 1 <sup>[12.4][12.4]</sup> | ✅ 50/month, including spam <sup>[12.5.1][12.5.1], [12.5.2][12.5.2]</sup> | 🤔 | ✅ <sup>[12.7][12.7]</sup> | ⛔ <sup>[12.8][12.8]</sup> | ✅ <sup>[12.9][12.9]</sup> | ⛔ <sup>[12.10][12.10]</sup> | ⛔ <sup>[12.11][12.11]</sup> | 🤔 | ✅ Automatic filtering, honeypot, Google reCAPTCHA, rate limiting (1 submission/15s per form per IP) <sup>[12.13.1][12.13.1], [12.13.2][12.13.2]</sup> | ✅ Spam filtering <sup>[12.14][12.14]</sup> | ✅ <sup>[12.15][12.15]</sup> | ✅ Claude, ChatGPT, Cursor (MCP only) <sup>[12.16.1][12.16.1], [12.16.2][12.16.2]</sup> | 🤔 | 🤔 | ✅ <sup>[12.19][12.19]</sup> | Up to 1,900 excess submissions held until next month or an upgrade. <sup>[12.20][12.20]</sup> |       |       |       |
| [Formgong] | Free <sup>[13.2][13.2]</sup> | 🤔 | ✅ ∞ <sup>[13.4][13.4]</sup> | ✅ 250/month <sup>[13.5][13.5]</sup> | ✅ 3 per form <sup>[13.6][13.6]</sup> | ✅ <sup>[13.7][13.7]</sup> | ✅ <sup>[13.8][13.8]</sup> | ✅ <sup>[13.9][13.9]</sup> | ⛔ <sup>[13.10][13.10]</sup> | ✅ 3 files, 1 GiB storage. 100 MB/file with files.js, 5 MB/file and 10 MB total without it. <sup>[13.11][13.11]</sup> | ✅ <sup>[13.12][13.12]</sup> | ✅ Honeypot, Turnstile, burst detection, fill-time checks, proof of work, location, disposable email, alphabet and repeat filters <sup>[13.13][13.13]</sup> | ✅ Inbox, analytics, CSV export <sup>[13.14.1][13.14.1], [13.14.2][13.14.2]</sup> | ✅ <sup>[13.15][13.15]</sup> | ✅ Telegram, Slack, Discord, Make, n8n, Zapier, KeyCRM, Google Sheets, Notion, Mailchimp, Klaviyo, Brevo, MailerLite, Kit <sup>[13.16.1][13.16.1], [13.16.2][13.16.2], [13.16.3][13.16.3], [13.16.4][13.16.4]</sup> | ✅ 3 per form, signed JSON, 5 retries <sup>[13.17][13.17]</sup> | ⛔ <sup>[13.18][13.18]</sup> | ✅ <sup>[13.19][13.19]</sup> | EU storage. 30-day retention or deletion after delivery without uploads. <sup>[13.20.1][13.20.1], [13.20.2][13.20.2]</sup> |       |       |       |
| [Forminit (formerly Getform)] | Free <sup>[14.2][14.2]</sup> | ✅ Multiple <sup>[14.3][14.3]</sup> | ✅ 1 <sup>[14.4][14.4]</sup> | ✅ 250/month <sup>[14.5][14.5]</sup> | ✅ 1 (account email) <sup>[14.6][14.6]</sup> | ✅ <sup>[14.7.1][14.7.1], [14.7.2][14.7.2]</sup> | ✅ <sup>[14.8][14.8]</sup> | ✅ <sup>[14.9][14.9]</sup> | ⛔ <sup>[14.10][14.10]</sup> | ✅ 25 MB/submission, 100 MB storage <sup>[14.11.1][14.11.1], [14.11.2][14.11.2]</sup> | ✅ Unauthorized submissions flagged as spam <sup>[14.12][14.12]</sup> | ✅ Built-in filters, Cloudflare Turnstile, reCAPTCHA v3, hCaptcha, honeypot <sup>[14.13.1][14.13.1], [14.13.2][14.13.2], [14.13.3][14.13.3]</sup> | ✅ <sup>[14.14][14.14]</sup> | ✅ <sup>[14.15][14.15]</sup> | ✅ Slack, Discord, Zapier, MCP <sup>[14.16.1][14.16.1], [14.16.2][14.16.2]</sup> | ✅ <sup>[14.17][14.17]</sup> | ⛔ <sup>[14.18.1][14.18.1], [14.18.2][14.18.2]</sup> | ✅ <sup>[14.19][14.19]</sup> | ∞ submission history <sup>[14.20][14.20]</sup> |       |       |       |
| [FormKeep] | Free <sup>[15.2][15.2]</sup> | ✅ ∞ <sup>[15.3][15.3]</sup> | ✅ ∞ <sup>[15.4][15.4]</sup> | ✅ 100/month per account <sup>[15.5.1][15.5.1], [15.5.2][15.5.2]</sup> | ✅ ∞ <sup>[15.6][15.6]</sup> | ✅ <sup>[15.7][15.7]</sup> | ⛔ <sup>[15.8][15.8]</sup> | 🤔 | ⛔ <sup>[15.10][15.10]</sup> | ✅ 10 MB/file, 100 MB storage <sup>[15.11.1][15.11.1], [15.11.2][15.11.2]</sup> | 🤔 | ✅ Turnstile, hCaptcha, reCAPTCHA v2/v3, honeypot <sup>[15.13][15.13]</sup> | ✅ Inbox, CSV export <sup>[15.14][15.14]</sup> | ✅ Instant, custom templates <sup>[15.15][15.15]</sup> | ✅ Claude, ChatGPT, Cursor (MCP) <sup>[15.16][15.16]</sup> | ⛔ <sup>[15.17][15.17]</sup> | ⛔ 1 seat <sup>[15.18][15.18]</sup> | ✅ <sup>[15.19][15.19]</sup> | 30-day history. Spam doesn’t count. Viewing excess submissions requires an upgrade. <sup>[15.20.1][15.20.1], [15.20.2][15.20.2]</sup> |       |       |       |
| [Formspark] | Free <sup>[16.2][16.2]</sup> | ✅ Multiple <sup>[16.3][16.3]</sup> | ✅ 10 <sup>[16.4][16.4]</sup> | ✅ 250 total, no expiry <sup>[16.5.1][16.5.1], [16.5.2][16.5.2]</sup> | ✅ Team members, verified guests <sup>[16.6][16.6]</sup> | ✅ <sup>[16.7][16.7]</sup> | ✅ <sup>[16.8][16.8]</sup> | ✅ <sup>[16.9][16.9]</sup> | ⛔ <sup>[16.10][16.10]</sup> | ⛔ External file URLs only <sup>[16.11][16.11]</sup> | ✅ Domains, subdomains <sup>[16.12][16.12]</sup> | ✅ Botpoison Classify, Botpoison, Turnstile, hCaptcha, reCAPTCHA v2, custom spam words, customizable honeypot <sup>[16.13.1][16.13.1], [16.13.2][16.13.2], [16.13.3][16.13.3]</sup> | ✅ Analytics, CSV and JSON export <sup>[16.14][16.14]</sup> | ✅ Custom templates, optional threading <sup>[16.15.1][16.15.1], [16.15.2][16.15.2]</sup> | ✅ Slack, Zapier, Make via webhook <sup>[16.16.1][16.16.1], [16.16.2][16.16.2]</sup> | ✅ JSON POST, optional signing, retries <sup>[16.17.1][16.17.1], [16.17.2][16.17.2], [16.17.3][16.17.3]</sup> | ✅ 5 members <sup>[16.18][16.18]</sup> | ✅ <sup>[16.19][16.19]</sup> | Spam doesn’t count. Only the first workspace gets free submissions. <sup>[16.20.1][16.20.1], [16.20.2][16.20.2]</sup> |       |       |       |
| [Formspree] | Free <sup>[17.2][17.2]</sup> | ✅ ∞ <sup>[17.3.1][17.3.1], [17.3.2][17.3.2]</sup> | ✅ ∞ <sup>[17.4][17.4]</sup> | ✅ 50/month per account <sup>[17.5][17.5]</sup> | ✅ 2 linked, 1 per form <sup>[17.6.1][17.6.1], [17.6.2][17.6.2]</sup> | ✅ <sup>[17.7][17.7]</sup> | ⛔ <sup>[17.8][17.8]</sup> | ✅ <sup>[17.9][17.9]</sup> | ⛔ <sup>[17.10][17.10]</sup> | ⛔ <sup>[17.11][17.11]</sup> | ✅ 1 domain per project, subdomains included <sup>[17.12][17.12]</sup> | ✅ Formshield, reCAPTCHA, custom reCAPTCHA key, honeypot, rate limiting (20 posts/min per form) <sup>[17.13.1][17.13.1], [17.13.2][17.13.2], [17.13.3][17.13.3], [17.13.4][17.13.4]</sup> | ✅ 30-day history <sup>[17.14][17.14]</sup> | ✅ <sup>[17.15][17.15]</sup> | ✅ Discord, Slack, Telegram, WhatsApp <sup>[17.16][17.16]</sup> | ⛔ <sup>[17.17][17.17]</sup> | ⛔ 1 seat <sup>[17.18][17.18]</sup> | ✅ <sup>[17.19][17.19]</sup> | Excess submissions can be reprocessed when quota is available. <sup>[17.20][17.20]</sup> |       |       |       |
| [FormSubmit] | Free <sup>[18.2][18.2]</sup> | 🤔 | ✅ ∞ <sup>[18.4][18.4]</sup> | ✅ ∞ <sup>[18.5][18.5]</sup> | ✅ Multiple via CC <sup>[18.6][18.6]</sup> | ✅ Optional random endpoint <sup>[18.7][18.7]</sup> | ✅ <sup>[18.8][18.8]</sup> | ✅ <sup>[18.9][18.9]</sup> | ✅ Requires reCAPTCHA, excludes AJAX <sup>[18.10][18.10]</sup> | ✅ 10 MB total per submission <sup>[18.11][18.11]</sup> | 🤔 | ✅ Automatic filtering, reCAPTCHA v2/v3, honeypot, phrase blocklist <sup>[18.13.1][18.13.1], [18.13.2][18.13.2]</sup> | 🤔 | ✅ 3 templates <sup>[18.15][18.15]</sup> | 🤔 | ✅ <sup>[18.17][18.17]</sup> | 🤔 | ✅ <sup>[18.19][18.19]</sup> | 30-day API archive, 5 requests/day. Uploaded files excluded. <sup>[18.20][18.20]</sup> |       |       |       |
| [FormVoxo] | Free <sup>[32.2][32.2]</sup> | ✅ ∞ <sup>[32.3][32.3]</sup> | ✅ ∞ <sup>[32.4][32.4]</sup> | ✅ 50/month <sup>[32.5][32.5]</sup> | ✅ Up to 5 addresses per form <sup>[32.6][32.6]</sup> | ✅ <sup>[32.7.1][32.7.1], [32.7.2][32.7.2]</sup> | ⛔ <sup>[32.8][32.8]</sup> | ✅ <sup>[32.9][32.9]</sup> | ⛔ <sup>[32.10][32.10]</sup> | ⛔ <sup>[32.11][32.11]</sup> | ⛔ <sup>[32.12][32.12]</sup> | ✅ Honeypot, per-IP rate limiting <sup>[32.13][32.13]</sup> | ✅ <sup>[32.14][32.14]</sup> | ✅ <sup>[32.15][32.15]</sup> | 🤔 | ⛔ <sup>[32.17][32.17]</sup> | ⛔ <sup>[32.18][32.18]</sup> | ✅ <sup>[32.19][32.19]</sup> | HTML POST and AJAX/JSON support. <sup>[32.20.1][32.20.1], [32.20.2][32.20.2]</sup> |       |       |       |
| [formX] | Trial <sup>[19.2][19.2]</sup> | ✅ Multiple <sup>[19.3][19.3]</sup> | ✅ ∞ <sup>[19.4][19.4]</sup> | 🤔 | ✅ ∞ <sup>[19.6][19.6]</sup> | 🤔 | ✅ <sup>[19.8][19.8]</sup> | 🤔 | ✅ <sup>[19.10][19.10]</sup> | ✅ Files, images (beta) <sup>[19.11][19.11]</sup> | ✅ <sup>[19.12][19.12]</sup> | ✅ Pattern recognition, Google reCAPTCHA, honeypots <sup>[19.13][19.13]</sup> | ✅ <sup>[19.14][19.14]</sup> | ✅ <sup>[19.15][19.15]</sup> | ✅ Slack, Zapier <sup>[19.16][19.16]</sup> | 🤔 | ✅ Multi-user access <sup>[19.18.1][19.18.1], [19.18.2][19.18.2]</sup> | ✅ <sup>[19.19][19.19]</sup> | Pricing mentions 100 free submissions and a 14-day trial. Terms say 30 days. <sup>[19.20.1][19.20.1], [19.20.2][19.20.2], [19.20.3][19.20.3]</sup> |       |       |       |
|       [Heyform] |            Free             |   🛠️   |   ∞   | 20 / month  |        🛠️        |           🛠️           |          🛠️           |       🛠️        |       🛠️        |                 🛠️                 |        🛠️         |                                                🛠️                                                 |       🛠️       |          🛠️          |                       🛠️                        |    🛠️     |         🛠️          |     ✅      | 🛠️     |       |       |       |
| [Ikiform] | Free <sup>[31.2][31.2]</sup> | ✅ ∞ <sup>[31.3][31.3]</sup> | ✅ 1 <sup>[31.4][31.4]</sup> | ✅ 50/month per workspace <sup>[31.5.1][31.5.1], [31.5.2][31.5.2]</sup> | ✅ 10 per notification <sup>[31.6][31.6]</sup> | ✅ <sup>[31.7.1][31.7.1], [31.7.2][31.7.2]</sup> | ✅ <sup>[31.8][31.8]</sup> | ✅ via `_replyto` <sup>[31.9][31.9]</sup> | ⌛ Q1 2027 <sup>[31.10.1][31.10.1], [31.10.2][31.10.2]</sup> | ⛔ <sup>[31.11][31.11]</sup> | ✅ 20 domains per form, subdomains included <sup>[31.12.1][31.12.1], [31.12.2][31.12.2]</sup> | ✅ Honeypot, signed timestamps, spam scoring, rate limits, optional Cloudflare Turnstile <sup>[31.13.1][31.13.1], [31.13.2][31.13.2]</sup> | ✅ <sup>[31.14][31.14]</sup> | ✅ <sup>[31.15][31.15]</sup> | ✅ Slack, Discord, Telegram, Google Sheets, Notion, Airtable, HubSpot, Attio, Pipedrive, REST API, MCP <sup>[31.16.1][31.16.1], [31.16.2][31.16.2], [31.16.3][31.16.3]</sup> | ✅ 3 per workspace, HMAC-SHA256 <sup>[31.17.1][31.17.1], [31.17.2][31.17.2]</sup> | ✅ Owner, admin, member <sup>[31.18.1][31.18.1], [31.18.2][31.18.2]</sup> | ✅ <sup>[31.19][31.19]</sup> | Spam excluded. Submissions 51 to 100 held for 30 days pending upgrade. Further submissions rejected. Data stored in Asia-Pacific. <sup>[31.20.1][31.20.1], [31.20.2][31.20.2], [31.20.3][31.20.3]</sup> |       |       |       |
| [KwesForms] | Free Forever <sup>[21.2][21.2]</sup> | 🤔 | ✅ 1 <sup>[21.4][21.4]</sup> | ✅ 100/month <sup>[21.5][21.5]</sup> | ✅ Multiple <sup>[21.6][21.6]</sup> | ✅ <sup>[21.7.1][21.7.1], [21.7.2][21.7.2]</sup> | ⛔ <sup>[21.8][21.8]</sup> | ✅ <sup>[21.9][21.9]</sup> | ✅ <sup>[21.10][21.10]</sup> | ⛔ <sup>[21.11][21.11]</sup> | 🤔 | ✅ Machine learning, honeypot, Cloudflare Turnstile, Google reCAPTCHA v2 and v3 <sup>[21.13.1][21.13.1], [21.13.2][21.13.2]</sup> | ✅ <sup>[21.14][21.14]</sup> | ✅ <sup>[21.15][21.15]</sup> | ⛔ Zapier, REST API <sup>[21.16.1][21.16.1], [21.16.2][21.16.2]</sup> | ⛔ <sup>[21.17][21.17]</sup> | 🤔 | ✅ <sup>[21.19][21.19]</sup> | Mandatory “powered by” link. <sup>[21.20][21.20]</sup> |       |       |       |
| [Minuteform] | Free <sup>[22.2][22.2]</sup> | ✅ Multiple <sup>[22.3.1][22.3.1], [22.3.2][22.3.2]</sup> | ✅ 1 <sup>[22.4][22.4]</sup> | ✅ 100/month <sup>[22.5][22.5]</sup> | ⛔ <sup>[22.6][22.6]</sup> | N/A <sup>[22.7][22.7]</sup> | ✅ <sup>[22.8][22.8]</sup> | ⛔ <sup>[22.9][22.9]</sup> | ⛔ <sup>[22.10][22.10]</sup> | ⛔ <sup>[22.11][22.11]</sup> | ✅ <sup>[22.12.1][22.12.1], [22.12.2][22.12.2]</sup> | ✅ Honeypot, per-IP and per-form rate limits <sup>[22.13][22.13]</sup> | ✅ <sup>[22.14][22.14]</sup> | ⛔ <sup>[22.15][22.15]</sup> | ✅ ntfy, Slack, Microsoft Teams, Discord, Google Chat, WordPress, Zapier, Make, n8n, MCP <sup>[22.16][22.16]</sup> | ✅ HMAC-SHA256 <sup>[22.17.1][22.17.1], [22.17.2][22.17.2]</sup> | 🤔 | ✅ <sup>[22.19][22.19]</sup> | 1 alert target plus ntfy push, 30-day retention, CSV and JSON export. <sup>[22.20.1][22.20.1], [22.20.2][22.20.2]</sup> |       |       |       |
| [Netlify Forms] | Free (credit-based) <sup>[23.2][23.2]</sup> | ✅ 500 projects/team <sup>[23.3][23.3]</sup> | ✅ ∞ <sup>[23.4][23.4]</sup> | ✅ ∞ <sup>[23.5][23.5]</sup> | 🤔 | ✅ <sup>[23.7.1][23.7.1], [23.7.2][23.7.2]</sup> | ✅ <sup>[23.8][23.8]</sup> | ✅ <sup>[23.9][23.9]</sup> | 🤔 | ✅ 8 MB/request, 1 file per field <sup>[23.11][23.11]</sup> | 🤔 | ✅ Akismet, honeypot, reCAPTCHA v2 <sup>[23.13.1][23.13.1], [23.13.2][23.13.2]</sup> | ✅ <sup>[23.14][23.14]</sup> | ✅ <sup>[23.15][23.15]</sup> | ✅ ChatGPT, Zapier, n8n <sup>[23.16.1][23.16.1], [23.16.2][23.16.2], [23.16.3][23.16.3]</sup> | ✅ HTTP POST <sup>[23.17][23.17]</sup> | ⛔ No additional member seats <sup>[23.18][23.18]</sup> | ⛔ Netlify deployment required <sup>[23.19][23.19]</sup> | Sites stop accepting submissions when the team exhausts its 300 monthly credits. <sup>[23.20.1][23.20.1], [23.20.2][23.20.2], [23.20.3][23.20.3]</sup> |       |       |       |
| [Pageclip] | Free <sup>[24.2][24.2]</sup> | ✅ 1 <sup>[24.3][24.3]</sup> | ✅ 1 <sup>[24.4][24.4]</sup> | ✅ 1,000/month <sup>[24.5][24.5]</sup> | 🤔 | ✅ <sup>[24.7.1][24.7.1], [24.7.2][24.7.2]</sup> | 🤔 | ✅ <sup>[24.9][24.9]</sup> | 🤔 | ⛔ <sup>[24.11][24.11]</sup> | ✅ <sup>[24.12][24.12]</sup> | 🤔 | ✅ <sup>[24.14][24.14]</sup> | ✅ <sup>[24.15][24.15]</sup> | ✅ Slack, REST API <sup>[24.16.1][24.16.1], [24.16.2][24.16.2]</sup> | ✅ HTTP POST, verification token <sup>[24.17][24.17]</sup> | ⛔ Shared accounts require custom pricing <sup>[24.18][24.18]</sup> | ✅ <sup>[24.19][24.19]</sup> | CSV and JSON export, submission archiving. <sup>[24.20.1][24.20.1], [24.20.2][24.20.2]</sup> |       |       |       |
| [sendm8] | Free | ✅ ∞ <sup>[26.3][26.3]</sup> | ✅ 100 forms and lists combined <sup>[26.4.1][26.4.1], [26.4.2][26.4.2]</sup> | ✅ 1,000/month per form <sup>[26.5][26.5]</sup> | ✅ 10 per account <sup>[26.6][26.6]</sup> | ✅ With form ID <sup>[26.7][26.7]</sup> | ✅ Same site or allowed domains <sup>[26.8][26.8]</sup> | ✅ <sup>[26.9][26.9]</sup> | ⛔ <sup>[26.10][26.10]</sup> | ✅ 5 files, 5 MB/file, 10 MB/submission, 250 MB/account <sup>[26.11][26.11]</sup> | ✅ 10 domains, subdomains included <sup>[26.12][26.12]</sup> | ✅ Honeypot, rate limits, IP blocklists, heuristics, Turnstile, phishing checks, Workers AI <sup>[26.13.1][26.13.1], [26.13.2][26.13.2]</sup> | ✅ Inbox, spam folder, CSV and JSON export <sup>[26.14][26.14]</sup> | ✅ 50 instant emails/day per account, then daily digest, uncapped with own Resend key <sup>[26.15][26.15]</sup> | ✅ Discord, Slack, Telegram <sup>[26.16][26.16]</sup> | ✅ Signed webhooks, retries <sup>[26.17][26.17]</sup> | ⛔ <sup>[26.18][26.18]</sup> | ✅ <sup>[26.19][26.19]</sup> | No account required for 200 submissions/month per form. Email visible in HTML. <sup>[26.20][26.20]</sup> |       |       |       |
| [Static Forms] | Free <sup>[27.2][27.2]</sup> | 🤔 | ✅ 1 <sup>[27.4][27.4]</sup> | ✅ 250 every 30 days <sup>[27.5][27.5]</sup> | ✅ 1 <sup>[27.6][27.6]</sup> | ✅ <sup>[27.7.1][27.7.1], [27.7.2][27.7.2]</sup> | ✅ <sup>[27.8][27.8]</sup> | ✅ <sup>[27.9][27.9]</sup> | ⛔ <sup>[27.10][27.10]</sup> | ⛔ <sup>[27.11][27.11]</sup> | ⛔ <sup>[27.12][27.12]</sup> | ✅ AI or reputation filtering, honeypot, reCAPTCHA v2 <sup>[27.13.1][27.13.1], [27.13.2][27.13.2], [27.13.3][27.13.3]</sup> | ✅ <sup>[27.14][27.14]</sup> | ✅ <sup>[27.15][27.15]</sup> | ⛔ <sup>[27.16.1][27.16.1], [27.16.2][27.16.2]</sup> | ⛔ <sup>[27.17][27.17]</sup> | ⛔ <sup>[27.18][27.18]</sup> | ✅ <sup>[27.19][27.19]</sup> | 1 year of storage, 30 days visible in the inbox. Up to 100 extra submissions held without email delivery. <sup>[27.20.1][27.20.1], [27.20.2][27.20.2], [27.20.3][27.20.3]</sup> |       |       |       |
| [Tally] | Free <sup>[28.2][28.2]</sup> | 🤔 | ✅ ∞ <sup>[28.4][28.4]</sup> | ✅ ∞ <sup>[28.5][28.5]</sup> | ✅ 1 (form creator) <sup>[28.6.1][28.6.1], [28.6.2][28.6.2]</sup> | 🤔 | ✅ <sup>[28.8][28.8]</sup> | ⛔ Reply-To requires Pro <sup>[28.9.1][28.9.1], [28.9.2][28.9.2]</sup> | ⛔ <sup>[28.10][28.10]</sup> | ✅ 10 MB/file <sup>[28.11][28.11]</sup> | 🤔 | ✅ reCAPTCHA v2, duplicate prevention by IP, respondent ID or form field <sup>[28.13.1][28.13.1], [28.13.2][28.13.2]</sup> | ✅ <sup>[28.14][28.14]</sup> | ✅ <sup>[28.15][28.15]</sup> | ✅ Google Sheets, Notion, Coda, Airtable, Slack, Discord, Linear, Attio, Zapier, Make, n8n, API, MCP <sup>[28.16.1][28.16.1], [28.16.2][28.16.2]</sup> | ✅ ∞ endpoints, optional signing <sup>[28.17.1][28.17.1], [28.17.2][28.17.2]</sup> | ⛔ <sup>[28.18.1][28.18.1], [28.18.2][28.18.2]</sup> | ✅ <sup>[28.19][28.19]</sup> | Fair use applies. Sustained usage of 50,000 submissions/month may require a custom plan. <sup>[28.20.1][28.20.1], [28.20.2][28.20.2]</sup> |       |       |       |
| [Un-static] | Free Account <sup>[29.2][29.2]</sup> | 🤔 | ✅ ∞ <sup>[29.4][29.4]</sup> | ✅ 250/month <sup>[29.5][29.5]</sup> | ✅ 1 per form <sup>[29.6.1][29.6.1], [29.6.2][29.6.2]</sup> | ✅ <sup>[29.7][29.7]</sup> | ✅ <sup>[29.8][29.8]</sup> | ✅ <sup>[29.9][29.9]</sup> | ✅ Requires Reply-To <sup>[29.10][29.10]</sup> | ⛔ <sup>[29.11][29.11]</sup> | 🤔 | ✅ IP and form rate limits, blocklist, honeypot, Google reCAPTCHA, Cloudflare Turnstile, hCaptcha <sup>[29.13.1][29.13.1], [29.13.2][29.13.2], [29.13.3][29.13.3]</sup> | ✅ <sup>[29.14][29.14]</sup> | ✅ <sup>[29.15][29.15]</sup> | ✅ API, Zapier, Google Sheets via Zapier <sup>[29.16.1][29.16.1], [29.16.2][29.16.2]</sup> | ✅ JSON POST <sup>[29.17][29.17]</sup> | 🤔 | ✅ <sup>[29.19][29.19]</sup> | 30-day retention. Without an account, 1 form and 25 submissions/month. <sup>[29.20.1][29.20.1], [29.20.2][29.20.2]</sup> |       |       |       |


## 🗺️ Legend

### Symbols

| Symbol | Description                                            |
| ------ | ------------------------------------------------------ |
| ✅      | This feature is supported                              |
| ⛔      | This feature is not supported                          |
| ⌛      | The provider lists this feature as coming soon         |
| 🤔      | Feature support is unclear                             |
| 🛠️      | This feature has not been checked yet                  |


### Columns

| Column                   | Description                                                                                                                                                                                                  |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Provider**             | The provider name                                                                                                                                                                                            |
| **Plan**                 | The name of the plan, since some providers have multiple plans.                                                                                                                                              |
| **Price**                | How much the plan costs                                                                                                                                                                                      |
| **Sites**                | The maximum number of sites you can add forms to                                                                                                                                                             |
| **Forms**                | The maximum number of forms you can create                                                                                                                                                                   |
| **Submissions**          | The number of form submissions allowed per month. This is usually a per month, but some services give you a fixed amount of form submissions. Keep in mind that spam submissions may count toward this limit |
| **Email Addresses**      | The number of outbound email addresses you can add (for notifications)                                                                                                                                       |
| **Custom Redirect Page** | Whether a custom redirect page can be specified for after the form is submitted                                                                                                                              |
| **Direct replies**       | Whether the service supports replying to the submitter directly by replying to the notification email                                                                                                        |
| **Domain Whitelist**     | Whether the service allows you to specify domains that are allowed to send form submissions. This is useful to prevent spam submissions                                                                      |
| **File Attachments**     | Whether submitting files in forms is allowed                                                                                                                                                                 |
| **Auto Responder**       | Whether the service allows sending an automated email to the submitter confirming form submission                                                                                                            |
| **Spam Protection**      | Supported spam prevention methods, if any                                                                                                                                                                    |
| **Webhooks**             | Whether the service supports [webhooks](https://en.wikipedia.org/wiki/Webhook)                                                                                                                               |
| **Integrations**         | Supported third-party integrations                                                                                                                                                                           |
| **Standalone**           | Whether the form backend depends on a specific service                                                                                                                                                       |
| **Notes**                | Other information                                                                                                                                                                                            |


## 🤝 Contributing

Contributions, issues, and forks are welcome.


## 🧾 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.


## 💕 Funding

Find this project useful? [Sponsoring me](https://johng.io/funding) will help me cover costs and **_commit_** more time to open-source.

If you can't donate but still want to contribute, don't worry. There are many other ways to help out, like:

- 📢 reporting (submitting feature requests & bug reports)
- 👨‍💻 coding (implementing features & fixing bugs)
- 📝 writing (documenting & translating)
- 💬 spreading the word
- ⭐ starring the project

I appreciate the support!


[99Inbound]: https://www.99inbound.com/
[Basin]: https://usebasin.com/
[Form.taxi]: https://form.taxi/
[FormBackend]: https://www.formbackend.com/
[Formbase]: https://formbase.dev/
[Formcake]: https://formcake.com/
[Formcarry]: https://formcarry.com/
[Formgong]: https://formgong.com/
[formie]: https://github.com/kierianlee/formie
[Formify]: https://formify.vercel.app/
[Forminit (formerly Getform)]: https://forminit.com/
[FormKeep]: https://formkeep.com/
[Formspark]: https://www.formspark.io/
[Formspree]: https://formspree.io/
[FormSubmit]: https://formsubmit.co/
[FormVoxo]: https://www.formvoxo.com/
[formX]: https://formx.stream/
[Heyform]: https://heyform.net/
[Ikiform]: https://ikiform.com/
[KwesForms]: https://kwesforms.com/
[MailBear]: https://github.com/DenBeke/mailbear
[Minuteform]: https://minuteform.pages.dev/
[Netlify Forms]: https://www.netlify.com/platform/core/forms/
[OpenformStack]: https://github.com/naveennaidu/OpenformStack
[Pageclip]: https://pageclip.co/
[sendm8]: https://sendm8.com/
[Static Forms]: https://www.staticforms.dev/
[Tally]: https://tally.so/
[Un-static]: https://un-static.com/

<!-- Formbase official references -->
[1.5]: https://docs.formbase.dev/settings/default-recipient-email
[1.6]: https://docs.formbase.dev/getting-started/your-form-endpoint
[1.7]: https://docs.formbase.dev/redirects/basic-redirect-setup
[1.8]: https://github.com/eight-labs/formbase/blob/bef22ebd1ca1041e91cf22ba69d84931b453a467/packages/email/index.ts#L103-L156
[1.9]: https://formbase.dev/#:~:text=Email%20Auto%20Response
[1.10]: https://docs.formbase.dev/file-uploads/multiple-files
[1.12]: https://github.com/eight-labs/formbase/blob/bef22ebd1ca1041e91cf22ba69d84931b453a467/apps/web/src/lib/spam-detection.ts#L10-L26
[1.13]: https://docs.formbase.dev/getting-started/receiving-your-first-submission#:~:text=Open%20your%20form
[1.14]: https://docs.formbase.dev/settings/email-notifications
[1.15]: https://formbase.dev/#:~:text=Integrate%20with%20the%20tools%20you%20love
[1.17]: https://formbase.dev/#:~:text=Teams
[1.18]: https://formbase.dev/#:~:text=How%20Formbase%20Works

<!-- Formify official references -->
[3.5]: https://github.com/Basharath/Formify/blob/43ca868623c62862fb2cb6edcd4a7a873ec7440b/pages/api/forms/submissions.ts#L41-L46
[3.6]: https://github.com/Basharath/Formify/blob/43ca868623c62862fb2cb6edcd4a7a873ec7440b/README.md?plain=1#L39-L48
[3.7]: https://github.com/Basharath/Formify/blob/43ca868623c62862fb2cb6edcd4a7a873ec7440b/public/script.js#L127-L146
[3.8]: https://github.com/Basharath/Formify/blob/43ca868623c62862fb2cb6edcd4a7a873ec7440b/lib/sendMail.ts#L13-L19
[3.9]: https://github.com/Basharath/Formify/blob/43ca868623c62862fb2cb6edcd4a7a873ec7440b/pages/api/forms/submissions.ts#L41-L53
[3.10]: https://github.com/Basharath/Formify/blob/43ca868623c62862fb2cb6edcd4a7a873ec7440b/pages/api/forms/submissions.ts#L9-L19
[3.13]: https://github.com/Basharath/Formify/blob/43ca868623c62862fb2cb6edcd4a7a873ec7440b/README.md?plain=1#L33-L37
[3.14]: https://github.com/Basharath/Formify/blob/43ca868623c62862fb2cb6edcd4a7a873ec7440b/pages/api/forms/submissions.ts#L41-L51
[3.18]: https://github.com/Basharath/Formify/blob/43ca868623c62862fb2cb6edcd4a7a873ec7440b/README.md?plain=1#L29-L37
[3.19]: https://formify.vercel.app/login#:~:text=Sign%20in%20with%20Google

<!-- formie official references -->
[2.5]: https://github.com/kierianlee/formie/blob/25eb3d420fd528f51418ef7044cef35f973b4985/src/app/form/%5Bid%5D/route.ts#L96-L109
[2.6]: https://github.com/kierianlee/formie/blob/25eb3d420fd528f51418ef7044cef35f973b4985/README.md?plain=1#L31-L39
[2.7]: https://github.com/kierianlee/formie/blob/25eb3d420fd528f51418ef7044cef35f973b4985/src/app/form/%5Bid%5D/route.ts#L141-L145
[2.8]: https://github.com/kierianlee/formie/blob/25eb3d420fd528f51418ef7044cef35f973b4985/src/app/form/%5Bid%5D/route.ts#L95-L133
[2.12]: https://github.com/kierianlee/formie/blob/25eb3d420fd528f51418ef7044cef35f973b4985/src/app/form/%5Bid%5D/route.ts#L52-L66
[2.13]: https://github.com/kierianlee/formie/blob/25eb3d420fd528f51418ef7044cef35f973b4985/README.md?plain=1#L21-L22
[2.14]: https://github.com/kierianlee/formie/blob/25eb3d420fd528f51418ef7044cef35f973b4985/README.md?plain=1#L24
[2.17]: https://github.com/kierianlee/formie/blob/25eb3d420fd528f51418ef7044cef35f973b4985/README.md?plain=1#L26
[2.18]: https://github.com/kierianlee/formie/blob/25eb3d420fd528f51418ef7044cef35f973b4985/README.md?plain=1#L31-L39
[2.19]: https://github.com/kierianlee/formie/blob/25eb3d420fd528f51418ef7044cef35f973b4985/src/auth.ts#L12-L32

<!-- HeyForm official references -->
[20.4]: https://github.com/heyform/heyform/blob/c8856912b787038c3b0f21c56640f081fe636e32/packages/server/src/resolver/endpoint/complete-submission.resolver.ts#L65-L77
[20.6]: https://github.com/heyform/heyform/blob/c8856912b787038c3b0f21c56640f081fe636e32/packages/server/src/queue/integration-email.queue.ts#L24-L44
[20.7]: https://github.com/heyform/heyform#build-forms-with-ease
[20.10]: https://github.com/heyform/heyform#build-forms-with-ease
[20.12.1]: https://github.com/heyform/heyform/blob/c8856912b787038c3b0f21c56640f081fe636e32/packages/server/src/service/endpoint.service.ts#L47-L84
[20.12.2]: https://github.com/heyform/heyform/blob/c8856912b787038c3b0f21c56640f081fe636e32/packages/server/src/resolver/endpoint/complete-submission.resolver.ts#L79-L85
[20.13]: https://github.com/heyform/heyform/blob/c8856912b787038c3b0f21c56640f081fe636e32/packages/webapp/src/pages/form/Submissions/index.tsx#L185-L230
[20.14]: https://github.com/heyform/heyform/blob/c8856912b787038c3b0f21c56640f081fe636e32/packages/server/src/queue/integration-email.queue.ts#L24-L44
[20.15]: https://github.com/heyform/heyform#build-forms-with-ease
[20.16]: https://github.com/heyform/heyform#build-forms-with-ease
[20.17]: https://github.com/heyform/heyform/blob/c8856912b787038c3b0f21c56640f081fe636e32/packages/server/src/resolver/team/invite-member.resolver.ts#L23-L49
[20.18]: https://github.com/heyform/heyform#self-hosting
[20.19.1]: https://github.com/heyform/heyform#features
[20.19.2]: https://github.com/heyform/heyform#analyze-and-act-on-data

<!-- MailBear official references -->
[4.2]: https://github.com/DenBeke/mailbear/blob/be4791a1512370b3f8a182183725dc7cc516e458/config.go#L109-L131
[4.3]: https://github.com/DenBeke/mailbear/blob/be4791a1512370b3f8a182183725dc7cc516e458/README.md?plain=1#L33-L35
[4.5]: https://github.com/DenBeke/mailbear/blob/be4791a1512370b3f8a182183725dc7cc516e458/config.go#L82-L106
[4.6]: https://github.com/DenBeke/mailbear/blob/be4791a1512370b3f8a182183725dc7cc516e458/README.md?plain=1#L8-L11
[4.7]: https://github.com/DenBeke/mailbear/blob/be4791a1512370b3f8a182183725dc7cc516e458/handle_form.go#L35-L41
[4.8]: https://github.com/DenBeke/mailbear/blob/be4791a1512370b3f8a182183725dc7cc516e458/mailbear.go#L77-L83
[4.9]: https://github.com/DenBeke/mailbear/blob/be4791a1512370b3f8a182183725dc7cc516e458/mailbear.go#L77-L104
[4.10]: https://github.com/DenBeke/mailbear/blob/be4791a1512370b3f8a182183725dc7cc516e458/form_submission.go#L9-L16
[4.11]: https://github.com/DenBeke/mailbear/blob/be4791a1512370b3f8a182183725dc7cc516e458/handle_form.go#L28-L33
[4.12.1]: https://github.com/DenBeke/mailbear/blob/be4791a1512370b3f8a182183725dc7cc516e458/serve.go#L64-L65
[4.12.2]: https://github.com/DenBeke/mailbear/blob/be4791a1512370b3f8a182183725dc7cc516e458/ratelimiter.go#L19-L32
[4.13]: https://github.com/DenBeke/mailbear/blob/be4791a1512370b3f8a182183725dc7cc516e458/README.md?plain=1#L267-L273
[4.14]: https://github.com/DenBeke/mailbear/blob/be4791a1512370b3f8a182183725dc7cc516e458/README.md?plain=1#L8-L9
[4.15]: https://github.com/DenBeke/mailbear/blob/be4791a1512370b3f8a182183725dc7cc516e458/README.md?plain=1#L267-L271
[4.18]: https://github.com/DenBeke/mailbear/blob/be4791a1512370b3f8a182183725dc7cc516e458/README.md?plain=1#L14-L29
[4.19]: https://github.com/DenBeke/mailbear/blob/be4791a1512370b3f8a182183725dc7cc516e458/form_submission.go#L18-L45

<!-- OpenformStack official references -->
[5.3]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/pages/pricing.vue#L136-L154
[5.5]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/components/Form/Settings.vue#L133-L149
[5.6]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/components/Form/Setup.vue#L57-L89
[5.7]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/server/routes/f/%5BformId%5D.ts#L121-L126
[5.8.1]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/inngest/functions/index.ts#L1-L3
[5.8.2]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/inngest/functions/formBackgroundJob.ts#L85-L98
[5.9]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/components/Form/Settings.vue#L155-L183
[5.10]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/server/routes/f/%5BformId%5D.ts#L86-L104
[5.11]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/server/routes/f/%5BformId%5D.ts#L13-L21
[5.12.1]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/inngest/functions/formBackgroundJob.ts#L46-L73
[5.12.2]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/server/routes/f/%5BformId%5D.ts#L31-L51
[5.13]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/components/Form/Submissions.vue#L4-L29
[5.14]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/inngest/functions/formBackgroundJob.ts#L81-L96
[5.16]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/inngest/functions/formBackgroundJob.ts#L121-L131
[5.17]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/server/api/forms/index.post.ts#L19-L46
[5.18]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/components/Form/Setup.vue#L83-L106
[5.19]: https://github.com/naveennaidu/OpenformStack/blob/6eec1c882ee327efd4095ac8279543d2bcbe4b68/server/api/auth/%5B...%5D.ts#L16-L24

<!-- sendm8 official references -->
[6.2]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/web/src/i18n/messages/en/settings.ts#L91-L96
[6.3.1]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/packages/shared/src/limits.ts#L65-L68
[6.3.2]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/worker/src/routes/api/forms.ts#L135-L143
[6.4]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/packages/shared/src/limits.ts#L75-L78
[6.5]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/packages/shared/src/limits.ts#L65-L68
[6.6]: https://sendm8.com/docs/#basic-form
[6.7]: https://sendm8.com/docs/#redirects
[6.8]: https://sendm8.com/docs/#fields
[6.9]: https://sendm8.com/llms.txt#:~:text=submissions%20always%20go%20to%20the%20form%27s%20owner
[6.10]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/packages/shared/src/limits.ts#L147-L155
[6.11]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/worker/src/routes/api/forms.ts#L27-L68
[6.12.1]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/README.md?plain=1#L145-L151
[6.12.2]: https://sendm8.com/docs/#spam
[6.12.3]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/docs/self-hosting.md?plain=1#L79-L82
[6.13]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/README.md?plain=1#L111-L116
[6.14]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/README.md?plain=1#L111-L124
[6.15]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/README.md?plain=1#L113
[6.16]: https://sendm8.com/docs/#webhooks
[6.17]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/worker/src/routes/api/forms.ts#L79-L86
[6.18]: https://sendm8.com/docs/#basic-form
[6.19.1]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/README.md?plain=1#L119
[6.19.2]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/docs/self-hosting.md?plain=1#L153-L164
[26.3]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/web/src/i18n/messages/en/settings.ts#L91-L96
[26.4.1]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/packages/shared/src/limits.ts#L65-L68
[26.4.2]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/worker/src/routes/api/forms.ts#L135-L143
[26.5]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/packages/shared/src/limits.ts#L75-L78
[26.6]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/packages/shared/src/limits.ts#L65-L68
[26.7]: https://sendm8.com/docs/#basic-form
[26.8]: https://sendm8.com/docs/#redirects
[26.9]: https://sendm8.com/docs/#fields
[26.10]: https://sendm8.com/llms.txt#:~:text=submissions%20always%20go%20to%20the%20form%27s%20owner
[26.11]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/packages/shared/src/limits.ts#L147-L155
[26.12]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/worker/src/routes/api/forms.ts#L27-L68
[26.13.1]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/README.md?plain=1#L145-L151
[26.13.2]: https://sendm8.com/docs/#spam
[26.14]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/README.md?plain=1#L111-L116
[26.15]: https://sendm8.com/docs/#byok
[26.16]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/README.md?plain=1#L113
[26.17]: https://sendm8.com/docs/#webhooks
[26.18]: https://github.com/m8team/sendmate/blob/cb3bd2a50c9a4523f8d75ce27b9f6095a5fd058a/worker/src/routes/api/forms.ts#L79-L86
[26.19]: https://sendm8.com/docs/#basic-form
[26.20]: https://sendm8.com/docs/#zero-signup

<!-- 99Inbound official references -->
[7.2]: https://www.99inbound.com/#pricing
[7.4]: https://www.99inbound.com/#pricing
[7.5]: https://docs.99inbound.com/concepts/limits/#form-submission-limits
[7.7]: https://docs.99inbound.com/form-endpoints/installation/#example
[7.10]: https://www.99inbound.com/#pricing
[7.13]: https://docs.99inbound.com/form-building/spam-forms/#form-builder-spam-prevention
[7.14]: https://docs.99inbound.com/concepts/limits/#form-submission-limits
[7.15]: https://www.99inbound.com/#pricing
[7.16]: https://www.99inbound.com/#pricing
[7.17]: https://www.99inbound.com/#pricing
[7.19]: https://docs.99inbound.com/form-endpoints/installation/#about-form-endpoints
[7.20]: https://docs.99inbound.com/concepts/limits/#first-time-overage-forgiveness

<!-- Basin official references -->
[8.2]: https://docs.usebasin.com/plan-comparison/#free-plan
[8.3]: https://docs.usebasin.com/getting-started/how-basin-works/#basin-sites
[8.4]: https://docs.usebasin.com/plan-comparison/#quick-comparison
[8.5]: https://docs.usebasin.com/plan-comparison/#quick-comparison
[8.6]: https://docs.usebasin.com/email-notifications/notifications/#enabling-notification-emails
[8.7]: https://docs.usebasin.com/getting-started/quickstart/#step-3-connect-your-form
[8.8]: https://docs.usebasin.com/plan-comparison/#advanced-features
[8.9]: https://docs.usebasin.com/faq/#how-can-i-set-the-auto-reply-address-for-the-notification-mailer-to-the-email-address-from-the-submission
[8.10]: https://docs.usebasin.com/plan-comparison/#email-notifications
[8.11.1]: https://docs.usebasin.com/plan-comparison/#quick-comparison
[8.11.2]: https://docs.usebasin.com/creating-forms/file-uploads/#virus-scanning-for-attachments
[8.12]: https://docs.usebasin.com/plan-comparison/#spam-protection
[8.13.1]: https://docs.usebasin.com/plan-comparison/#spam-protection
[8.13.2]: https://usebasin.com/pricing#:~:text=Cloudflare%20WAF
[8.14]: https://docs.usebasin.com/getting-started/how-basin-works/#key-concepts-to-understand
[8.15]: https://docs.usebasin.com/plan-comparison/#email-notifications
[8.16]: https://docs.usebasin.com/plan-comparison/#integrations
[8.17]: https://docs.usebasin.com/plan-comparison/#integrations
[8.18]: https://docs.usebasin.com/plan-comparison/#collaboration-management
[8.19]: https://docs.usebasin.com/getting-started/how-basin-works/#basin-forms
[8.20.1]: https://docs.usebasin.com/plan-comparison/#quick-comparison
[8.20.2]: https://docs.usebasin.com/plan-comparison/#plan-features-comparison

<!-- Form.taxi official references -->
[9.2]: https://form.taxi/en/plans#plans
[9.4]: https://form.taxi/en/plans#plans
[9.5.1]: https://form.taxi/en/plans#plans
[9.5.2]: https://docs.form.taxi/en/limitations#membership
[9.6]: https://form.taxi/en/plans#plans
[9.7]: https://docs.form.taxi/en/form-setup#_3-connect-the-form
[9.8]: https://docs.form.taxi/en/form-settings#success-page
[9.9]: https://docs.form.taxi/en/email-notifications#reply-address
[9.10]: https://form.taxi/en/plans#plans
[9.11]: https://form.taxi/en/plans#plans
[9.12]: https://docs.form.taxi/en/spam-protection#domains
[9.13]: https://docs.form.taxi/en/spam-protection#spamfilter
[9.14.1]: https://form.taxi/en/plans#plans
[9.14.2]: https://docs.form.taxi/en/export#formats
[9.15]: https://form.taxi/en/plans#features
[9.16]: https://docs.form.taxi/en/automation-tools#services
[9.17.1]: https://form.taxi/en/plans#plans
[9.17.2]: https://docs.form.taxi/en/webhooks#submission-data
[9.19]: https://github.com/formtaxi/html-form-snippets#what-is-formtaxi
[9.20]: https://form.taxi/en/plans#faq-3

<!-- FormBackend official references -->
[10.2]: https://www.formbackend.com/pricing#:~:text=For%20individuals%20and%20people%20trying%20things%20out.
[10.4]: https://www.formbackend.com/documentation/getting-started#what-happens-when-a-visitor-submits
[10.5]: https://www.formbackend.com/documentation/getting-started#what-happens-when-a-visitor-submits
[10.6]: https://www.formbackend.com/documentation/user-guides/sending-emails#receive-emails-when-a-submission-arrives
[10.7]: https://www.formbackend.com/documentation/getting-started#what-is-a-form-endpoint
[10.8.1]: https://www.formbackend.com/documentation/getting-started#what-happens-when-a-visitor-submits
[10.8.2]: https://www.formbackend.com/pricing#:~:text=Customize%20thank%20you%20page
[10.9]: https://www.formbackend.com/documentation/user-guides/sending-emails#receive-emails-when-a-submission-arrives
[10.10]: https://www.formbackend.com/documentation/user-guides/sending-emails#send-emails-to-the-submitter
[10.11]: https://www.formbackend.com/pricing#:~:text=File%20Uploads
[10.13]: https://www.formbackend.com/documentation/getting-started#what-happens-when-a-visitor-submits
[10.14.1]: https://www.formbackend.com/documentation/getting-started#what-happens-when-a-visitor-submits
[10.14.2]: https://www.formbackend.com/documentation/user-guides/manage-submissions#export-submissions
[10.15]: https://www.formbackend.com/documentation/user-guides/sending-emails#receive-emails-when-a-submission-arrives
[10.16]: https://www.formbackend.com/documentation/api/mcp#:~:text=available%20on%20every%20plan
[10.17]: https://www.formbackend.com/documentation/getting-started#what-happens-when-a-visitor-submits
[10.18]: https://www.formbackend.com/pricing#:~:text=Collaborators
[10.19]: https://www.formbackend.com/documentation/getting-started#when-a-form-endpoint-is-the-right-tool
[10.20]: https://www.formbackend.com/documentation/features/form-settings-and-data-retention#data-retention

<!-- Formcake official references -->
[11.2]: https://formcake.com/register#:~:text=Welcome%20to%20Formcake%21
[11.3]: https://formcake.com/documentation/forms#:~:text=the%20form%20is%20open%20to%20submissions%20from%20any%20source
[11.4]: https://formcake.com/register#:~:text=2%20Forms
[11.5]: https://formcake.com/register#:~:text=10%20Submissions%20%2F%20month
[11.6.1]: https://formcake.com/register#:~:text=0%20Actions%20%2F%20Form
[11.6.2]: https://formcake.com/documentation/actions#email-notification-action
[11.7]: https://formcake.com/documentation#quick-start
[11.8]: https://formcake.com/documentation/forms#submission-responses
[11.9.1]: https://formcake.com/register#:~:text=0%20Actions%20%2F%20Form
[11.9.2]: https://formcake.com/documentation/actions#email-template-action
[11.10.1]: https://formcake.com/register#:~:text=0%20Actions%20%2F%20Form
[11.10.2]: https://formcake.com/documentation/actions#email-template-action
[11.11]: https://formcake.com/register#:~:text=File%20Upload
[11.12]: https://formcake.com/documentation/forms#:~:text=Whitelisted%20Domains
[11.13.1]: https://formcake.com/register#:~:text=Basic%20Spam%20Protection
[11.13.2]: https://formcake.com/documentation/forms#spam
[11.14]: https://formcake.com/changelog#:~:text=Submissions%20can%20be%20filtered%20through%20the%20form%20UI
[11.15.1]: https://formcake.com/register#:~:text=0%20Actions%20%2F%20Form
[11.15.2]: https://formcake.com/documentation/actions#email-notification-action
[11.16.1]: https://formcake.com/register#:~:text=0%20Actions%20%2F%20Form
[11.16.2]: https://formcake.com/documentation/actions#zapier-action
[11.17.1]: https://formcake.com/register#:~:text=0%20Actions%20%2F%20Form
[11.17.2]: https://formcake.com/documentation/actions#webhook-action
[11.19]: https://formcake.com/documentation#introduction
[11.20.1]: https://formcake.com/register#:~:text=90%20Days%20Submission%20Retention
[11.20.2]: https://formcake.com/documentation/forms#spam

<!-- Formcarry official references -->
[12.2]: https://formcarry.com/pricing#:~:text=free%20Baby%20plan
[12.4]: https://formcarry.com/pricing#:~:text=free%20Baby%20plan
[12.5.1]: https://formcarry.com/pricing#:~:text=free%20Baby%20plan
[12.5.2]: https://formcarry.com/docs/features/spam-protection#how-it-works
[12.7]: https://formcarry.com/docs/introduction#endpoint
[12.8]: https://formcarry.com/docs/features/thank-you-pages
[12.9]: https://formcarry.com/docs/what-every-form-needs#:~:text=replying%20to%20a%20notification
[12.10]: https://formcarry.com/docs/features/email-notifications#respondent-email-notifications-auto-replies
[12.11]: https://formcarry.com/docs/what-every-form-needs#files
[12.13.1]: https://formcarry.com/docs/features/spam-protection#best-practices
[12.13.2]: https://formcarry.com/docs/what-every-form-needs#limits
[12.14]: https://formcarry.com/docs/features/spam-protection#how-it-works
[12.15]: https://formcarry.com/docs/features/email-notifications#self-email-notifications
[12.16.1]: https://formcarry.com/pricing#:~:text=MCP%20Server
[12.16.2]: https://formcarry.com/pricing#:~:text=Can%20AI%20apps%20like%20Claude
[12.19]: https://formcarry.com/docs/introduction
[12.20]: https://formcarry.com/docs/what-every-form-needs#limits

<!-- Formgong official references -->
[13.2]: https://formgong.com/en/pricing/#features
[13.4]: https://formgong.com/llms.txt#:~:text=unlimited%20forms
[13.5]: https://formgong.com/en/pricing/#features
[13.6]: https://formgong.com/en/pricing/#features
[13.7]: https://formgong.com/en/docs/html/#:~:text=fk_your_access_key
[13.8]: https://formgong.com/en/docs/html/#:~:text=To%20send%20visitors%20to%20another%20site
[13.9]: https://formgong.com/#:~:text=Reply-To%20is%20the%20visitor
[13.10]: https://formgong.com/en/pricing/#features
[13.11]: https://formgong.com/en/docs/html/#files
[13.12]: https://formgong.com/en/pricing/#:~:text=Restrict%20a%20form%20to%20your%20own%20domain
[13.13]: https://formgong.com/llms.txt#:~:text=burst%20detection
[13.14.1]: https://formgong.com/en/pricing/#:~:text=Full%20analytics
[13.14.2]: https://formgong.com/llms.txt#:~:text=CSV%20export
[13.15]: https://formgong.com/llms.txt#:~:text=email%20on%20every%20submission
[13.16.1]: https://formgong.com/en/integrations/#how-it-works
[13.16.2]: https://formgong.com/en/integrations/google-sheets/
[13.16.3]: https://formgong.com/en/integrations/notion/
[13.16.4]: https://formgong.com/en/docs/marketing-lists/
[13.17]: https://formgong.com/en/integrations/webhooks/
[13.18]: https://formgong.com/en/pricing/#features
[13.19]: https://formgong.com/en/docs/html/
[13.20.1]: https://formgong.com/en/pricing/#features
[13.20.2]: https://formgong.com/llms.txt#:~:text=a%20form%20can%20delete%20what%20people%20wrote

<!-- Forminit official references -->
[14.2]: https://forminit.com/pricing/#:~:text=The%20Free%20plan%20includes%20250%20submissions%20per%20month
[14.3]: https://forminit.com/docs/authorized-domains/#embedded-forms-on-third-party-sites
[14.4]: https://forminit.com/#:~:text=The%20Free%20plan%20includes%201%20form
[14.5]: https://forminit.com/pricing/#:~:text=250%20form%20submissions%20per%20month
[14.6]: https://forminit.com/docs/email-notifications/#to
[14.7.1]: https://forminit.com/#:~:text=https%3A%2F%2Fforminit.com%2Ff%2F%7Bform_id%7D
[14.7.2]: https://forminit.com/docs/email-notifications/#to
[14.8]: https://forminit.com/pricing/#:~:text=Redirect%20users%20to%20custom%20URLs
[14.9]: https://forminit.com/docs/email-notifications/#reply-to
[14.10]: https://forminit.com/pricing/#:~:text=Automatic%20reply%20to%20the%20person%20who%20submitted
[14.11.1]: https://forminit.com/pricing/#:~:text=Up%20to%2025%20MB%20per%20submission
[14.11.2]: https://forminit.com/pricing/#:~:text=100%20MB%20File%20Storage
[14.12]: https://forminit.com/docs/authorized-domains/#how-spam-flagging-works
[14.13.1]: https://forminit.com/pricing/#:~:text=Built-in%20spam%20filtering
[14.13.2]: https://forminit.com/pricing/#:~:text=Cloudflare%20Turnstile%2C%20reCAPTCHA%20v3%20and%20hCaptcha
[14.13.3]: https://forminit.com/pricing/#:~:text=Honeypot%20field
[14.14]: https://forminit.com/#:~:text=Create%20a%20form%20in%20your%20Forminit%20dashboard
[14.15]: https://forminit.com/docs/email-notifications/#to
[14.16.1]: https://forminit.com/#:~:text=Zapier%20are%20available%20on%20Free
[14.16.2]: https://forminit.com/pricing/#:~:text=MCP%20Server
[14.17]: https://forminit.com/pricing/#:~:text=Signed%20with%20HMAC-SHA256
[14.18.1]: https://forminit.com/pricing/#:~:text=Guests%20can%20view%20a%20form%27s%20submissions
[14.18.2]: https://forminit.com/pricing/#:~:text=Owner%2C%20Admin%2C%20Editor%20and%20Guest%20roles
[14.19]: https://forminit.com/#:~:text=without%20requiring%20you%20to%20maintain%20your%20own%20form%20backend
[14.20]: https://forminit.com/pricing/#:~:text=unlimited%20submission%20archive

<!-- FormKeep official references -->
[15.2]: https://formkeep.com/pricing#:~:text=Free%20forever
[15.3]: https://formkeep.com/setup.md#:~:text=FormKeep%20allows%20cross-origin%20requests%20from%20any%20site
[15.4]: https://formkeep.com/pricing#:~:text=Unlimited%20forms%20on%20every%20plan
[15.5.1]: https://formkeep.com/pricing#:~:text=Free%20forever
[15.5.2]: https://formkeep.com/pricing#:~:text=Limits%20are%20per%20account%2C%20per%20month
[15.6]: https://support.formkeep.com/docs/can-i-get-notified-when-theres-a-submission/#:~:text=as%20many%20email%20addresses%20as%20you%20like
[15.7]: https://formkeep.com/features/form-endpoint-api#:~:text=formkeep.com%2Ff%2Fyour-token
[15.8]: https://formkeep.com/pricing#:~:text=Redirects%20and%20thank-you%20pages
[15.10]: https://formkeep.com/pricing#:~:text=Autoresponders
[15.11.1]: https://formkeep.com/pricing#:~:text=Largest%20file
[15.11.2]: https://formkeep.com/pricing#:~:text=File%20storage
[15.13]: https://formkeep.com/features/spam-protection#:~:text=Choose%20Cloudflare%20Turnstile
[15.14]: https://formkeep.com/pricing#:~:text=CSV%20export
[15.15]: https://formkeep.com/pricing#:~:text=Instant%20email%20notifications
[15.16]: https://formkeep.com/pricing#:~:text=Claude%2C%20ChatGPT%20and%20Cursor
[15.17]: https://formkeep.com/pricing#:~:text=Signed%20webhooks%20and%20delivery%20log
[15.18]: https://formkeep.com/pricing#:~:text=Free%20forever
[15.19]: https://formkeep.com/features/form-endpoint-api#:~:text=A%20form%20endpoint%20for%20any%20website
[15.20.1]: https://formkeep.com/pricing#:~:text=Free%20forever
[15.20.2]: https://formkeep.com/pricing#faq

<!-- Formspark official references -->
[16.2]: https://documentation.formspark.io/troubleshooting/limits-and-plans.html#what-each-plan-includes
[16.3]: https://documentation.formspark.io/setup/spam-protection.html#allowed-domains
[16.4]: https://documentation.formspark.io/troubleshooting/limits-and-plans.html#what-each-plan-includes
[16.5.1]: https://documentation.formspark.io/troubleshooting/limits-and-plans.html#what-each-plan-includes
[16.5.2]: https://documentation.formspark.io/troubleshooting/limits-and-plans.html#how-submissions-are-counted
[16.6]: https://documentation.formspark.io/dashboard/email-notification-settings.html#recipients
[16.7]: https://documentation.formspark.io/setup/#getting-your-form-id
[16.8]: https://documentation.formspark.io/customization/redirection.html#specifying-a-custom-redirect-url
[16.9]: https://documentation.formspark.io/customization/direct-replies.html#direct-replies
[16.10]: https://documentation.formspark.io/troubleshooting/limits-and-plans.html#what-each-plan-includes
[16.11]: https://documentation.formspark.io/setup/file-uploads.html#file-uploads
[16.12]: https://documentation.formspark.io/setup/spam-protection.html#allowed-domains
[16.13.1]: https://documentation.formspark.io/setup/spam-protection.html#automatic-spam-filtering
[16.13.2]: https://documentation.formspark.io/setup/spam-protection.html#which-should-i-pick
[16.13.3]: https://documentation.formspark.io/setup/spam-protection.html#custom-honeypot
[16.14]: https://formspark.io/pricing/#:~:text=Exports%20(CSV%20and%20JSON)
[16.15.1]: https://formspark.io/pricing/#:~:text=Custom%20email%20templates
[16.15.2]: https://documentation.formspark.io/dashboard/email-notification-settings.html#threading
[16.16.1]: https://documentation.formspark.io/troubleshooting/limits-and-plans.html#what-each-plan-includes
[16.16.2]: https://documentation.formspark.io/integration/make.html#make
[16.17.1]: https://documentation.formspark.io/integration/webhooks.html#payload-format
[16.17.2]: https://documentation.formspark.io/integration/webhooks.html#signature-verification
[16.17.3]: https://documentation.formspark.io/integration/webhooks.html#retries
[16.18]: https://documentation.formspark.io/troubleshooting/limits-and-plans.html#team-members
[16.19]: https://documentation.formspark.io/#about
[16.20.1]: https://documentation.formspark.io/troubleshooting/limits-and-plans.html#how-submissions-are-counted
[16.20.2]: https://documentation.formspark.io/troubleshooting/limits-and-plans.html#everything-is-per-workspace

<!-- Formspree official references -->
[17.2]: https://help.formspree.io/articles/account-management/account-limits
[17.3.1]: https://help.formspree.io/articles/account-management/account-limits
[17.3.2]: https://help.formspree.io/articles/form-and-project-settings/getting-started-with-projects
[17.4]: https://help.formspree.io/articles/account-management/account-limits
[17.5]: https://help.formspree.io/articles/account-management/account-limits
[17.6.1]: https://help.formspree.io/articles/account-management/account-limits
[17.6.2]: https://formspree.io/plans#:~:text=Multiple%20To%20Emails
[17.7]: https://formspree.io/plans#:~:text=Private%20Emails
[17.8]: https://help.formspree.io/articles/form-and-project-settings/thank-you-redirect
[17.9]: https://help.formspree.io/articles/building-your-form/email-reply-to-address
[17.10]: https://formspree.io/plans#:~:text=Autoresponses
[17.11]: https://formspree.io/plans#:~:text=File%20Uploads
[17.12]: https://help.formspree.io/articles/form-and-project-settings/restrict-to-domain
[17.13.1]: https://formspree.io/plans#:~:text=Basic%20Spam%20Filtering
[17.13.2]: https://formspree.io/plans#:~:text=Custom%20reCAPTCHA
[17.13.3]: https://help.formspree.io/articles/building-your-form/honeypot-spam-filtering
[17.13.4]: https://help.formspree.io/articles/form-and-project-settings/system-limits
[17.14]: https://help.formspree.io/articles/account-management/account-limits
[17.15]: https://formspree.io/plans#plugins
[17.16]: https://formspree.io/plans#plugins
[17.17]: https://help.formspree.io/articles/plugins/webhooks
[17.18]: https://formspree.io/plans#:~:text=Team%20Members
[17.19]: https://help.formspree.io/articles/building-your-form/building-an-html-form
[17.20]: https://help.formspree.io/articles/form-and-project-settings/over-limit-submissions

<!-- FormSubmit official references -->
[18.2]: https://formsubmit.co/#:~:text=Setup%20is%20easy%20and%20free
[18.4]: https://formsubmit.co/documentation#:~:text=Unlimited%20forms%20and%20submissions
[18.5]: https://formsubmit.co/documentation#:~:text=Unlimited%20forms%20and%20submissions
[18.6]: https://formsubmit.co/documentation#:~:text=If%20you%20want%20to%20CC%20multiple%20email%20addresses
[18.7]: https://formsubmit.co/documentation#:~:text=Invisible%20emails
[18.8]: https://formsubmit.co/documentation#:~:text=_next
[18.9]: https://formsubmit.co/documentation#:~:text=_replyto
[18.10]: https://formsubmit.co/documentation#:~:text=_autoresponse
[18.11]: https://formsubmit.co/documentation#:~:text=You%20can%20use%20several%20file%20input%20fields
[18.13.1]: https://formsubmit.co/help#:~:text=What%20are%20you%20doing%20to%20prevent%20spam
[18.13.2]: https://formsubmit.co/documentation#:~:text=_blacklist
[18.15]: https://formsubmit.co/documentation#:~:text=_template
[18.17]: https://formsubmit.co/documentation#:~:text=_webhook
[18.19]: https://formsubmit.co/#:~:text=No%20PHP
[18.20]: https://formsubmit.co/documentation#:~:text=Access%20to%20submissions%20archive

<!-- FormVoxo official references -->
[32.2]: https://www.formvoxo.com/pricing#plan-free
[32.3]: https://www.formvoxo.com/docs#domain
[32.4]: https://www.formvoxo.com/docs#quickstart
[32.5]: https://www.formvoxo.com/docs#quickstart
[32.6]: https://www.formvoxo.com/docs#notifications
[32.7.1]: https://www.formvoxo.com/docs#embed
[32.7.2]: https://www.formvoxo.com/docs#notifications
[32.8]: https://www.formvoxo.com/docs#redirects
[32.9]: https://www.formvoxo.com/features#:~:text=Reply%20to%20that%20email%20to%20answer%20the%20visitor%20directly
[32.10]: https://www.formvoxo.com/pricing#:~:text=Auto-responder%20email
[32.11]: https://www.formvoxo.com/pricing#:~:text=File%20uploads
[32.12]: https://www.formvoxo.com/docs#domain
[32.13]: https://www.formvoxo.com/docs#spam
[32.14]: https://www.formvoxo.com/docs#quickstart
[32.15]: https://www.formvoxo.com/docs#notifications
[32.17]: https://www.formvoxo.com/pricing#:~:text=Webhooks
[32.18]: https://www.formvoxo.com/pricing#:~:text=Team%20members
[32.19]: https://www.formvoxo.com/integrations#:~:text=If%20it%20can%20POST%20HTTP
[32.20.1]: https://www.formvoxo.com/docs#embed
[32.20.2]: https://www.formvoxo.com/docs#ajax

<!-- formX official references -->
[19.2]: https://formx.stream/pricing.html#:~:text=access%20to%20all%20the%20features%20of%20formX%20for%2014%20days
[19.3]: https://formx.stream/features.html#actions
[19.4]: https://formx.stream/pricing.html#:~:text=Unlimited%20Forms
[19.6]: https://docs.formx.stream/guides/adding-email-ids-to-get-notified
[19.8]: https://docs.formx.stream/guides/configuring-redirection-from-forms
[19.10]: https://docs.formx.stream/guides/enabling-auto-responder-emails
[19.11]: https://formx.stream/features.html#collect
[19.12]: https://docs.formx.stream/guides/setting-up-domain-validation
[19.13]: https://formx.stream/features.html#collect
[19.14]: https://docs.formx.stream/guides/using-the-formx-dashboard
[19.15]: https://formx.stream/features.html#notifications
[19.16]: https://formx.stream/features.html#collaborate
[19.18.1]: https://formx.stream/pricing.html#:~:text=Multi%20User%20Access%20Management
[19.18.2]: https://formx.stream/pricing.html#:~:text=access%20to%20all%20the%20features%20of%20formX%20for%2014%20days
[19.19]: https://formx.stream/#:~:text=Best%20suited%20for%20static%20sites
[19.20.1]: https://formx.stream/pricing.html#:~:text=100%20form%20submissions
[19.20.2]: https://formx.stream/pricing.html#:~:text=access%20to%20all%20the%20features%20of%20formX%20for%2014%20days
[19.20.3]: https://formx.stream/terms.html#:~:text=free%20trial%20for%2030%20days

<!-- Ikiform official references -->
[31.2]: https://ikiform.com/pricing#plans
[31.3]: https://ikiform.com/docs/api#:~:text=Empty%20allows%20any%20site
[31.4]: https://ikiform.com/pricing#compare
[31.5.1]: https://ikiform.com/pricing#compare
[31.5.2]: https://ikiform.com/docs/limits#monthly-usage
[31.6]: https://ikiform.com/docs/limits#notifications
[31.7.1]: https://ikiform.com/docs/html#basic-form
[31.7.2]: https://ikiform.com/docs/api#dashboard-only
[31.8]: https://ikiform.com/docs/html#after-submit
[31.9]: https://ikiform.com/docs/html#reserved-fields
[31.10.1]: https://ikiform.com/roadmap#autoreply
[31.10.2]: https://ikiform.com/for/agencies#:~:text=doesn%E2%80%99t%20send%20a%20confirmation
[31.11]: https://ikiform.com/docs/limits#submissions
[31.12.1]: https://ikiform.com/docs/limits#form-definitions
[31.12.2]: https://ikiform.com/docs/spam#allowed-domains
[31.13.1]: https://ikiform.com/docs/spam#:~:text=a%20signed%20render%20timestamp
[31.13.2]: https://ikiform.com/docs/spam#human-check
[31.14]: https://ikiform.com/docs/how-it-works#after-store
[31.15]: https://ikiform.com/docs/limits#notifications
[31.16.1]: https://ikiform.com/docs/integrations#apps
[31.16.2]: https://ikiform.com/pricing#compare
[31.16.3]: https://ikiform.com/docs/mcp
[31.17.1]: https://ikiform.com/docs/limits#webhooks
[31.17.2]: https://ikiform.com/pricing#compare
[31.18.1]: https://ikiform.com/docs/guides/clients#roles
[31.18.2]: https://ikiform.com/pricing#compare
[31.19]: https://ikiform.com/docs/html#basic-form
[31.20.1]: https://ikiform.com/docs/limits#monthly-usage
[31.20.2]: https://ikiform.com/pricing#pricing-faq-over-the-limit
[31.20.3]: https://ikiform.com/security#hosting

<!-- KwesForms official references -->
[21.2]: https://kwesforms.com/pricing#:~:text=Free%20Forever
[21.4]: https://kwesforms.com/pricing#:~:text=limited%20to%201%20form%20with%20100%20submissions%20a%20month
[21.5]: https://kwesforms.com/pricing#:~:text=limited%20to%201%20form%20with%20100%20submissions%20a%20month
[21.6]: https://kwesforms.com/docs/v2/notification-emails#:~:text=You%20can%20add%20more%20than%20one%20email%20address
[21.7.1]: https://kwesforms.com/#:~:text=https%3A%2F%2Fkwesforms.com%2Fapi%2Ff%2Fxxxx
[21.7.2]: https://kwesforms.com/docs/v2/notification-emails#:~:text=Recipient%20Emails
[21.8]: https://kwesforms.com/docs/v2/form-redirect#:~:text=Bronze%20Plan
[21.9]: https://kwesforms.com/docs/v2/notification-emails#:~:text=reply%20back%20to%20the%20form%20user
[21.10]: https://kwesforms.com/docs/v2/confirmation-emails#:~:text=a%20confirmation%20email%20is%20created%20by%20default
[21.11]: https://kwesforms.com/docs/v2/file-uploads#:~:text=Not%20available
[21.13.1]: https://kwesforms.com/#:~:text=Machine%20Learning
[21.13.2]: https://kwesforms.com/docs/v2/spam-protection#:~:text=For%20more%20protection
[21.14]: https://kwesforms.com/docs/v2/spam-protection#:~:text=In%20your%20dashboard
[21.15]: https://kwesforms.com/docs/v2/notification-emails#:~:text=a%20notification%20email%20is%20created%20by%20default
[21.16.1]: https://kwesforms.com/docs/v2/zapier#:~:text=Bronze%20Plan
[21.16.2]: https://kwesforms.com/docs/v2/api#:~:text=Please%20upgrade%20to%20at%20least%20a%20Bronze%20plan%20to%20get%20API%20access
[21.17]: https://kwesforms.com/docs/v2/webhooks#:~:text=Bronze%20Plan
[21.19]: https://kwesforms.com/faq#:~:text=Point%20a%20regular%20HTML%20form
[21.20]: https://kwesforms.com/faq#:~:text=link%20is%20displayed%20only%20on%20the%20free%20plan

<!-- Minuteform official references -->
[22.2]: https://minuteform.pages.dev/pricing/#:~:text=Free%20%240
[22.3.1]: https://github.com/vedetile-code/minuteform/blob/e54c1299c01edc061d21364595903b01b5866702/src/worker.js#L247
[22.3.2]: https://github.com/vedetile-code/minuteform/blob/e54c1299c01edc061d21364595903b01b5866702/src/worker.js#L283
[22.4]: https://minuteform.pages.dev/pricing/#:~:text=1%20form
[22.5]: https://minuteform.pages.dev/pricing/#:~:text=100%20submissions%20%2F%20month
[22.6]: https://minuteform.pages.dev/#:~:text=Does%20Minuteform%20send%20email%3F%20Not%20today.
[22.7]: https://minuteform.pages.dev/#:~:text=Does%20Minuteform%20send%20email%3F%20Not%20today.
[22.8]: https://minuteform.pages.dev/docs/#:~:text=303%20redirect%20to%20your%20redirect%20URL
[22.9]: https://minuteform.pages.dev/#:~:text=Does%20Minuteform%20send%20email%3F%20Not%20today.
[22.10]: https://minuteform.pages.dev/#:~:text=Does%20Minuteform%20send%20email%3F%20Not%20today.
[22.11]: https://minuteform.pages.dev/docs/#:~:text=no%20files
[22.12.1]: https://github.com/vedetile-code/minuteform/blob/e54c1299c01edc061d21364595903b01b5866702/src/worker.js#L247
[22.12.2]: https://minuteform.pages.dev/docs/#:~:text=allowed_origins
[22.13]: https://minuteform.pages.dev/#:~:text=Per-IP%20and%20per-form%20rate%20limits%2C%20honeypot%20spam%20trap
[22.14]: https://minuteform.pages.dev/app/
[22.15]: https://minuteform.pages.dev/#:~:text=Does%20Minuteform%20send%20email%3F%20Not%20today.
[22.16]: https://minuteform.pages.dev/integrations/
[22.17.1]: https://minuteform.pages.dev/docs/#:~:text=HMAC-SHA256
[22.17.2]: https://github.com/vedetile-code/minuteform/blob/e54c1299c01edc061d21364595903b01b5866702/src/worker.js#L227-L236
[22.19]: https://minuteform.pages.dev/#:~:text=https%3A%2F%2Fminuteform.pages.dev%2Ff%2FYOUR_FORM_ID
[22.20.1]: https://minuteform.pages.dev/pricing/#:~:text=1%20alert%20target
[22.20.2]: https://github.com/vedetile-code/minuteform#minuteform

<!-- Netlify Forms official references -->
[23.2]: https://www.netlify.com/pricing/#:~:text=300%20credit%20limit
[23.3]: https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/billing-faq-for-credit-based-plans/#:~:text=500%20projects%20on%20your%20team
[23.4]: https://docs.netlify.com/manage/forms/usage-and-billing/#for-credit-based-plans
[23.5]: https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/billing-faq-for-credit-based-plans/#:~:text=no%20submission%20limits%20or%20tier%20levels%20for%20forms
[23.7.1]: https://docs.netlify.com/manage/forms/setup/#html-forms
[23.7.2]: https://docs.netlify.com/manage/forms/notifications/#email-notifications
[23.8]: https://docs.netlify.com/manage/forms/setup/#custom-success-page
[23.9]: https://docs.netlify.com/manage/forms/notifications/#reply-to-form-submitters
[23.11]: https://docs.netlify.com/manage/forms/setup/#limitations
[23.13.1]: https://docs.netlify.com/manage/forms/spam-filters/#:~:text=filtered%20for%20spam%20using%20Akismet
[23.13.2]: https://docs.netlify.com/manage/forms/spam-filters/#extra-spam-prevention
[23.14]: https://docs.netlify.com/manage/forms/submissions/#form-submissions-ui
[23.15]: https://docs.netlify.com/manage/forms/notifications/#email-notifications
[23.16.1]: https://docs.netlify.com/manage/forms/notifications/#chatgpt-automations
[23.16.2]: https://docs.netlify.com/manage/forms/notifications/#zapier-integrations
[23.16.3]: https://docs.netlify.com/manage/forms/notifications/#n8n-integrations
[23.17]: https://docs.netlify.com/manage/forms/setup/#set-up-notifications
[23.18]: https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/billing-faq-for-credit-based-plans/#:~:text=you%20cannot%20add%20any%20additional%20team%20member%20seats
[23.19]: https://docs.netlify.com/manage/forms/setup/#automatic-form-detection
[23.20.1]: https://www.netlify.com/pricing/#:~:text=300%20credit%20limit
[23.20.2]: https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/billing-faq-for-credit-based-plans/#:~:text=your%20sites%20will%20automatically%20pause
[23.20.3]: https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/billing-faq-for-credit-based-plans/#:~:text=web%20traffic%2C%20or%20form%20submissions

<!-- Pageclip official references -->
[24.2]: https://pageclip.co/#pricing
[24.3]: https://pageclip.co/#pricing
[24.4]: https://pageclip.co/#pricing
[24.5]: https://pageclip.co/#pricing
[24.7.1]: https://pageclip.co/docs#bare-minimum-integration
[24.7.2]: https://pageclip.co/docs#special-fields
[24.9]: https://pageclip.co/docs#special-fields
[24.11]: https://pageclip.co/docs#what-data-is-saved
[24.12]: https://pageclip.co/docs#sites
[24.14]: https://pageclip.co/blog/2018-01-09-new-features-webhooks-item-archive-contact-form.html#:~:text=archive%20items%20in%20the%20Pageclip%20UI
[24.15]: https://pageclip.co/docs#special-fields
[24.16.1]: https://pageclip.co/#:~:text=SLACK
[24.16.2]: https://pageclip.co/docs#rest-api
[24.17]: https://pageclip.co/docs#webhook-token
[24.18]: https://pageclip.co/#pricing
[24.19]: https://pageclip.co/#:~:text=Pageclip%20works%20anywhere
[24.20.1]: https://pageclip.co/#:~:text=CSV
[24.20.2]: https://pageclip.co/blog/2018-01-09-new-features-webhooks-item-archive-contact-form.html#:~:text=archive%20items%20in%20the%20Pageclip%20UI

<!-- Static Forms official references -->
[27.2]: https://www.staticforms.dev/pricing#:~:text=The%20Free%20plan%20is%20a%20real%20plan
[27.4]: https://www.staticforms.dev/#:~:text=submissions%20every%2030%20days%20on%20one%20form
[27.5]: https://www.staticforms.dev/pricing#:~:text=250%20submissions%20every%2030%20days
[27.6]: https://www.staticforms.dev/docs/forms/delivery#:~:text=Form%20email%20%28one%20address%29
[27.7.1]: https://www.staticforms.dev/docs/forms/security/public-form-key#:~:text=It%20cannot%20read%20your%20submissions%20or%20account%20data
[27.7.2]: https://www.staticforms.dev/docs/forms/delivery#:~:text=The%20primary%20recipient
[27.8]: https://www.staticforms.dev/docs/forms/general#:~:text=Redirect%20after%20submit
[27.9]: https://www.staticforms.dev/docs/forms/form-basics#:~:text=Used%20as%20reply-to
[27.10]: https://www.staticforms.dev/docs/forms/auto-reply#:~:text=from%20the%20Starter%20plan%20up
[27.11]: https://www.staticforms.dev/pricing#:~:text=No%20file%20uploads
[27.12]: https://www.staticforms.dev/docs/forms/security/domain-restriction#:~:text=Domain%20restriction%20is%20available%20from%20the%20Starter%20plan%20up
[27.13.1]: https://www.staticforms.dev/docs/forms/spam-filter#:~:text=AI%20spam%20filter%20%28default%29
[27.13.2]: https://www.staticforms.dev/docs/forms/security#:~:text=works%20automatically
[27.13.3]: https://www.staticforms.dev/pricing#:~:text=Spam%20filtering%20with%20reCAPTCHA%20v2
[27.14]: https://www.staticforms.dev/docs/how-it-works#:~:text=in%20your%20Inbox%20%28all%20plans%29
[27.15]: https://www.staticforms.dev/pricing#:~:text=Email%20notifications
[27.16.1]: https://www.staticforms.dev/pricing#:~:text=Starter%20adds%20file%20uploads
[27.16.2]: https://www.staticforms.dev/docs/forms/delivery#:~:text=Slack%20Starter
[27.17]: https://www.staticforms.dev/#:~:text=Webhooks%20start%20on%20the%20Starter%20plan
[27.18]: https://www.staticforms.dev/docs/workspace/team#:~:text=On%20Free%2C%20Starter%2C%20or%20a%20trial
[27.19]: https://www.staticforms.dev/pricing#:~:text=works%20on%20any%20static%20site
[27.20.1]: https://www.staticforms.dev/pricing#:~:text=1%20year%20of%20submission%20storage
[27.20.2]: https://www.staticforms.dev/pricing#:~:text=Past%20the%20quota
[27.20.3]: https://www.staticforms.dev/pricing#:~:text=nothing%20is%20emailed%20or%20forwarded

<!-- Tally official references -->
[28.2]: https://tally.so/pricing#:~:text=unlimited%20forms%20and%20submissions
[28.4]: https://tally.so/pricing#:~:text=Unlimited%20forms
[28.5]: https://tally.so/pricing#:~:text=Unlimited%20submissions
[28.6.1]: https://tally.so/help/self-email-notifications#:~:text=the%20one%20of%20the%20form%20creator
[28.6.2]: https://tally.so/help/self-email-notifications#:~:text=upgrade%20to%20Tally%20Pro%20to%20customise%20any%20email%20fields
[28.8]: https://tally.so/pricing#:~:text=Redirect%20on%20completion
[28.9.1]: https://tally.so/help/self-email-notifications#:~:text=This%20field%20will%20be%20empty%20by%20default
[28.9.2]: https://tally.so/help/self-email-notifications#:~:text=upgrade%20to%20Tally%20Pro%20to%20customise%20any%20email%20fields
[28.10]: https://tally.so/help/respondent-email-notifications#:~:text=a%20Tally%20Pro%20feature
[28.11]: https://tally.so/help/file-uploads#:~:text=individual%20files%20up%20to%2010%20MB
[28.13.1]: https://tally.so/help/recaptcha#:~:text=available%20for%20free%20to%20all%20Tally%20users
[28.13.2]: https://tally.so/help/prevent-duplicate-submissions#:~:text=IP%20address%2C%20email%2C%20Respondent%20ID
[28.14]: https://tally.so/help/self-email-notifications#:~:text=checking%20your%20dashboard
[28.15]: https://tally.so/pricing#:~:text=Self%20email%20notifications
[28.16.1]: https://tally.so/help/integrations
[28.16.2]: https://tally.so/pricing#:~:text=Google%20Sheets%20integration
[28.17.1]: https://tally.so/help/webhooks#:~:text=unlimited%20webhook%20URLs
[28.17.2]: https://tally.so/help/webhooks#:~:text=using%20a%20signing%20secret
[28.18.1]: https://tally.so/pricing#:~:text=Invite%20unlimited%20team%20members
[28.18.2]: https://tally.so/help#:~:text=Team%20collaboration
[28.19]: https://tally.so/help/embed-your-form#:~:text=embed%20a%20Tally%20form%20on%20any%20webpage
[28.20.1]: https://tally.so/help/fair-use-policy#:~:text=Examples%20of%20Extensive%20Usage
[28.20.2]: https://tally.so/help/fair-use-policy#:~:text=3-4%20months%20in%20a%20row

<!-- Un-static official references -->
[29.2]: https://un-static.com/feature-comparison/#:~:text=Creating%20a%20free%20account%20raises%20that%20to%20250%20messages%20per%20month
[29.4]: https://un-static.com/feature-comparison/#:~:text=Every%20core%20feature%3A%20unlimited%20forms
[29.5]: https://un-static.com/feature-comparison/#:~:text=The%20free%20plan%20is%20limited%20to%20250%20messages%20per%20month
[29.6.1]: https://un-static.com/feature-comparison/#:~:text=several%20recipients%20with%20CC
[29.6.2]: https://un-static.com/docs/api/forms/#:~:text=notification%20address
[29.7]: https://un-static.com/#:~:text=your%20e-mail%20address%20never%20appears%20on%20your%20site
[29.8]: https://un-static.com/docs/api/forms/#:~:text=URL%20the%20visitor%20is%20redirected%20to%20after%20a%20successful%20submission
[29.9]: https://un-static.com/feature-comparison/#:~:text=we%20will%20set%20the%20Reply-To
[29.10]: https://un-static.com/feature-comparison/#:~:text=Requires%20a%20linked%20form%20with%20a%20Reply%20To%20field
[29.11]: https://un-static.com/feature-comparison/#:~:text=Receiving%20file%20attachments%20needs%20Basic%20or%20Premium
[29.13.1]: https://un-static.com/feature-comparison/#:~:text=automatically%20rate%20limit%20submissions%20per%20IP%20address%20and%20per%20form
[29.13.2]: https://un-static.com/feature-comparison/#:~:text=Configure%20a%20honeypot%20field
[29.13.3]: https://un-static.com/feature-comparison/#:~:text=Linked%20forms%20pick%20the%20provider
[29.14]: https://un-static.com/docs/api/forms/#:~:text=repointing%20is%20done%20from%20your%20dashboard
[29.15]: https://un-static.com/feature-comparison/#:~:text=When%20we%20send%20you%20a%20mail%20about%20a%20submission
[29.16.1]: https://un-static.com/feature-comparison/#:~:text=integrations%2C%20API%20access
[29.16.2]: https://un-static.com/how-to/send-form-submissions-to-google-sheets/#:~:text=With%20Zapier%20in%20between
[29.17]: https://un-static.com/how-to/send-form-submissions-to-google-sheets/#:~:text=Un-static%20then%20posts%20the%20same%20JSON
[29.19]: https://un-static.com/#:~:text=forms%20without%20back-end%20code
[29.20.1]: https://un-static.com/feature-comparison/#:~:text=Unlinked%20forms%20support%20up%20to%2025%20submissions%20per%20month
[29.20.2]: https://un-static.com/feature-comparison/#:~:text=an%20archive%20with%2030%20days%20of%20retention
