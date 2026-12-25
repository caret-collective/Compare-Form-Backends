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
|      [Formbase] |   🤔   |   🤔   |      🤔      |        🤔        |           🤔           |          🤔           |       🤔        |       ⛔        |        ✅         |        🤔         |        ⛔        |       🤔       |          ✅          |      ⛔       |    ⛔     |         ⛔          |     ✅      | No documentation available. Spam protection, integrations, team support, and auto responses are apparently a work in progress |
|        [formie] |   🤔   |   🤔   |      🤔      |        🤔        |           🤔           |          ✅           |       🤔        |       🤔        |        🤔         |        ⛔         |    reCAPTCHA    |       ✅       |          ✅          |      ⛔       |    ⛔     |         ✅          |     ✅      | No documentation available. Sign in with GitHub or Google required                                                            |
|       [Formify] |   🤔   |   🤔   |      🤔      |        🤔        |           ✅           |          🤔           |       🤔        |       ⛔        |        ⛔         |        ⛔         |        ⛔        |       ✅       |          ✅          |      ⛔       |    ⛔     |         ⛔          |     ✅      | Sign in with GitHub or Google required                                                                                        |
|      [MailBear] |   ∞   |   ∞   |      ∞      |        ∞        |           ✅           |          🤔           |       🤔        |       ⛔        |        🤔         |        ✅         |        ⛔        |       ⛔       |          ✅          |      ⛔       |    ⛔     |         ⛔          |     ✅      | API only (no dashboard)                                                                                                       |
| [OpenformStack] |   🤔   |   🤔   |      🤔      |        🤔        |           🤔           |          ✅           |       🤔        |       ✅        |        🤔         |        🤔         |     ByeSpam     |       ✅       |          ✅          | Yes, unknown |    🤔     |         ⛔          |     ✅      | No documentation available. Sign in with Google required                                                                      |
|        [sendm8] |   ∞   |  100  | 1,000 / month per form |       10       |           ✅           |          ✅           |       ✅        |       ⛔        | 5 MB / file, 10 MB / submission |        ✅         | Honeypot, rate limits, heuristics, Workers AI spam score, Cloudflare Turnstile |       ✅       |          ✅          | Discord, Slack, Telegram |    ✅     |         ⛔          |     ✅      | AGPL-3.0. Runs on Cloudflare Workers (free plan) or Docker. Limits shown are for the public instance at sendm8.com and are configurable when self-hosting. Also works without an account by posting to `/f/you@example.com` (lower monthly cap). |


### Free

Free plans from popular font backend providers. Trial plans are also included in this section as long as they are not time-limited.

|        Provider |            Plan             | Sites | Forms | Submissions | Email Addresses | Private Email Address | Custom Redirect Page | Direct replies | Auto Responder |         File Attachments          | Domain Whitelist |                                         Spam Protection                                          | Web Dashboard | Email Notifications |                  Integrations                  | Webhooks | Team Collaboration | Standalone | Notes |       |       |       |
| --------------: | :-------------------------: | :---: | :---: | :---------: | :-------------: | :-------------------: | :------------------: | :------------: | :------------: | :-------------------------------: | :--------------: | :----------------------------------------------------------------------------------------------: | :-----------: | :-----------------: | :--------------------------------------------: | :------: | :----------------: | :--------: | ----- | :---: | :---: | :---: |
|     [99Inbound] |            Free             |   🛠️   |   2   | 100 / month |        🛠️        |           🛠️           |          ⛔           |       🛠️        |       ⛔        |                 🛠️                 |        🛠️         |                                                🛠️                                                 |       🛠️       |          🛠️          |                     Slack                      |    ⛔     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|         [Basin] |            Free             |   1   |   1   | 50 / month  |        🛠️        |           🛠️           |          🛠️           |       🛠️        |       🛠️        |                 🛠️                 |        🛠️         |                                                🛠️                                                 |       🛠️       |          🛠️          |                     Zapier                     |    🛠️     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|     [Form.taxi] |            Free             |   🛠️   |   3   | 40 / month  |        5        |           🛠️           |          ✅           |       🛠️        |       🛠️        |                 🛠️                 |        🛠️         |                                                🛠️                                                 |       🛠️       |          🛠️          |                       🛠️                        |    🛠️     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|   [FormBackend] |            Free             |   🛠️   |   1   | 50 / month  |        🛠️        |           🛠️           |          ✅           |       🛠️        |       🛠️        |                 🛠️                 |        🛠️         |                                                🛠️                                                 |       🛠️       |          🛠️          |                       🛠️                        |    🛠️     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|      [Formcake] |            Free             |   🛠️   |   2   | 10 / month  |        🛠️        |           🛠️           |          🛠️           |       🛠️        |       🛠️        |                 🛠️                 |        🛠️         |                                                🛠️                                                 |       🛠️       |          🛠️          |                       🛠️                        |    🛠️     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|     [Formcarry] |            Baby             |   🛠️   |   1   | 50 / month  |        🛠️        |           🛠️           |          ⛔           |       🛠️        |       🛠️        |                 🛠️                 |        🛠️         |                                                🛠️                                                 |       🛠️       |          🛠️          |                       🛠️                        |    🛠️     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|      [Formgong] |             Free            |   ∞   |   ∞   | 250 / month |        3        |           ✅           |          ✅           |       ✅        |       ⛔        |                 ✅                 |        ✅         |                           Honeypot, Cloudflare Turnstile, spam filters                           |       ✅       |          ✅          | Telegram, Discord, Slack, Google Sheets, Notion, Mailchimp | 3 per form |         ⛔          |     ✅      | Data stored in the EU. A form can be set to keep nothing after delivery. |       |       |       |
|      [FormKeep] |            Free             |   🛠️   |   ∞   | 50 / month  |        🛠️        |           🛠️           |          ⛔           |       🛠️        |       🛠️        |                 🛠️                 |        🛠️         |                                                🛠️                                                 |       🛠️       |          🛠️          |                       🛠️                        |    🛠️     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|     [Formspark] |            Free             |   1   |   ∞   |     250     |        ∞        |           🛠️           |          ✅           |       ✅        |       ⛔        | 3000 with free Uploadcare account |        ⛔         | Botpoison, reCAPTCHA, hCaptcha, Turnstile, Akismet, Custom spam words, Honeypot, Custom honeypot |       🛠️       |          🛠️          | Slack, UTM parameter, Zapier, Make, Integromat |    ✅     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|     [Formspree] |            Free             |   ∞   |   ∞   | 50 / month  |        2        |           🛠️           |          ⛔           |       ✅        |       ⛔        |                 ⛔                 |        ✅         |                       Formshield spam filter, reCAPTCHA, custom reCAPTCHA                        |       🛠️       |          🛠️          |                       🛠️                        |    🛠️     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|    [FormSubmit] |            Base             |   🛠️   |   ∞   |      ∞      |        🛠️        |           🛠️           |          ✅           |       🛠️        |       🛠️        |                 🛠️                 |        🛠️         |                                       reCAPTCHA, honeypot                                        |       🛠️       |          🛠️          |                       🛠️                        |    🛠️     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|         [formX] |            Trial            |   🛠️   |   🛠️   |     100     |        🛠️        |           🛠️           |          🛠️           |       🛠️        |       🛠️        |                 🛠️                 |        🛠️         |                                                🛠️                                                 |       🛠️       |          🛠️          |                       🛠️                        |    🛠️     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|       [Getform] |            Trial            |   ∞   |   🛠️   |     25      |        🛠️        |           🛠️           |          🛠️           |       🛠️        |       🛠️        |                 🛠️                 |        🛠️         |                                                🛠️                                                 |       🛠️       |          🛠️          |                       🛠️                        |    🛠️     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|       [Heyform] |            Free             |   🛠️   |   ∞   | 20 / month  |        🛠️        |           🛠️           |          🛠️           |       🛠️        |       🛠️        |                 🛠️                 |        🛠️         |                                                🛠️                                                 |       🛠️       |          🛠️          |                       🛠️                        |    🛠️     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|       [Ikiform] |            Free             |   ∞   |   1   | 50 / month  |       10        |           ✅           |          ✅           |       ✅        |       ⛔        |                 ⛔                 |        ✅         |                   Honeypot, spam scoring, rate limits, Cloudflare Turnstile                    |       ✅       |          ✅          | Slack, Discord, Telegram, Google Sheets, Notion, Airtable, HubSpot, Attio, Pipedrive |    ✅     |         ✅          |     ✅      | Spam doesn't count toward the limit. 3 signed webhook endpoints. Submissions over the limit are held, up to 100 in a month, then rejected. File uploads need a paid plan. Data stored in Asia-Pacific. |       |       |       |
|       [Jamform] | 50 monthly form submissions |   🤔   |   ∞   | 50 / month  |        🤔        |           🛠️           |          ✅           |       ✅        |       ⛔        |         10MB / submission         |        ⛔         |                                       reCAPTCHA, honeypot                                        |       🛠️       |          🛠️          |                       🛠️                        |    ✅     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|     [KwesForms] |            Free             |   🛠️   |   1   | 100 / month |        🛠️        |           🛠️           |          🛠️           |       🛠️        |       🛠️        |                 🛠️                 |        🛠️         |                                                🛠️                                                 |       🛠️       |          🛠️          |                       🛠️                        |    🛠️     |         🛠️          |     ✅      | 🛠️     |       |       |       |
| [Minuteform] | Free | ∞ | 1 | 100 / month | ⛔ | N/A | ✅ | ⛔ | ⛔ | ⛔ | ✅ | Honeypot, rate limits | ✅ | ⛔ | ntfy, Slack, Teams, Discord, Google Chat, WordPress | ✅ | ⛔ | ✅ | No email delivery: alerts go to a phone (ntfy), chat tools or a webhook. Free plan includes 1 alert target plus ntfy push and 30-day submission retention. Signed webhooks, CSV and JSON export, self-serve account deletion. Source (MIT): https://github.com/vedetile-code/minuteform |       |       |       |
| [Netlify Forms] |            Core             |   🛠️   |   🛠️   | 100 / month |        🛠️        |           🛠️           |          🛠️           |       🛠️        |       🛠️        |                 🛠️                 |        🛠️         |                                                🛠️                                                 |       🛠️       |          🛠️          |                       🛠️                        |    🛠️     |         🛠️          |     ⛔      | 🛠️     |       |       |       |
|      [Pageclip] |            Free             |   1   |   1   |    1000     |        🛠️        |           🛠️           |          ✅           |       🛠️        |       ⛔        |                 🛠️                 |        ✅         |                                                ⛔                                                 |       🛠️       |          🛠️          |                       🛠️                        |    ✅     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|        [sendm8] |             Free            |   ∞   |  100  | 1,000 / month per form |       10       |           ✅           |          ✅           |       ✅        |       ⛔        |  5 MB / file, 10 MB / submission  |        ✅         | Honeypot, rate limits, heuristics, Workers AI spam score, Cloudflare Turnstile |       ✅       |          ✅          | Discord, Slack, Telegram |    ✅     |         ⛔          |     ✅      | Open source (AGPL-3.0), no paid plan. 50 instant notification emails a day per account, then a daily digest; unlimited with your own Resend key. Signed webhooks. CSV and JSON export. Works without an account by posting to `/f/you@example.com` (lower monthly cap, email address visible in the HTML). |       |       |       |
|  [Static Forms] |            Base             |   🛠️   |   ∞   |      ∞      |        🛠️        |           🛠️           |          ✅           |       🛠️        |       🛠️        |                 🛠️                 |        🛠️         |                                             honeypot                                             |       🛠️       |          🛠️          |                       🛠️                        |    🛠️     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|         [Tally] |            Free             |   🛠️   |   ∞   |      ∞      |        🛠️        |           🛠️           |          ✅           |       🛠️        |       🛠️        |                 🛠️                 |        🛠️         |                                            reCAPTCHA2                                            |       🛠️       |          🛠️          |                       🛠️                        |    🛠️     |         🛠️          |     ✅      | 🛠️     |       |       |       |
|     [Un-static] |            Free             |   🛠️   |   ∞   | 25 / month  |        🛠️        |           🛠️           |          🛠️           |       🛠️        |       🛠️        |                 🛠️                 |        🛠️         |                                                🛠️                                                 |       🛠️       |          🛠️          |                       🛠️                        |    🛠️     |         🛠️          |     ✅      | 🛠️     |       |       |       |


## 🗺️ Legend

### Symbols

| Symbol | Description                                            |
| ------ | ------------------------------------------------------ |
| ✅      | This feature is supported                              |
| ⛔      | This feature is not supported                          |
| 🤔      | Feature support is unclear                             |
| 🛠️      | Feature support is unclear. This is a work in progress |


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


## 🤝Contributing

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
[Formbase]: https://beta.formbase.dev/
[Formcake]: https://formcake.com/
[Formcarry]: https://formcarry.com/
[Formgong]: https://formgong.com/
[formie]: https://formie.dev/
[Formify]: https://formify.vercel.app/
[FormKeep]: https://formkeep.com/
[Formspark]: https://www.formspark.io/
[Formspree]: https://formspree.io/
[FormSubmit]: https://formsubmit.co/
[formX]: https://formx.stream/
[Getform]: https://getform.io/
[Heyform]: https://heyform.net/
[Ikiform]: https://ikiform.com/
[Jamform]: https://jamform.com/
[KwesForms]: https://kwesforms.com/
[MailBear]: https://github.com/DenBeke/mailbear
[Minuteform]: https://minuteform.pages.dev/
[Netlify Forms]: https://www.netlify.com/platform/core/forms/
[Openformstack]: https://openformstack.com/
[Pageclip]: https://pageclip.co/
[sendm8]: https://sendm8.com/
[Static Forms]: https://www.staticforms.xyz/
[Tally]: https://tally.so/
[Un-static]: https://un-static.com/
