# Provider Setup Guides

Step-by-step walkthroughs for connecting each supported email provider to SendGrail. Pick your provider below and follow the guide — most setups take **2 to 10 minutes** depending on the provider.

::: tip What's a "connection"?
A **connection** is a saved set of credentials for one email provider. You can have multiple connections (e.g. SendGrid for marketing, Postmark for transactional) and switch between them per email using [Email Routing](/features/email-routing).
:::

## OAuth-based (most secure)

Recommended for personal Gmail / Outlook accounts and Google Workspace / Microsoft 365 organizations. No SMTP password stored in WordPress — uses signed tokens that auto-rotate.

<ul class="conn-index">
  <li><a href="/guide/connections/google-workspace"><div class="conn-index__logo"><img src="/provider-icons/gmail.svg" alt="" /><strong>Google Workspace / Gmail</strong></div><small>Workspace and personal Gmail accounts via Google Cloud OAuth client.</small><span class="conn-index__pill conn-index__pill--oauth">OAuth · Medium</span></a></li>
  <li><a href="/guide/connections/outlook"><div class="conn-index__logo"><img src="/provider-icons/outlook.png" alt="" /><strong>Outlook / Microsoft 365</strong></div><small>Personal Outlook.com / Hotmail or business Microsoft 365 mailboxes via Azure app.</small><span class="conn-index__pill conn-index__pill--oauth">OAuth · Medium</span></a></li>
  <li><a href="/guide/connections/zoho"><div class="conn-index__logo"><img src="/provider-icons/zoho.png" alt="" /><strong>Zoho Mail</strong></div><small>Zoho Mail / Workplace mailboxes via OAuth + Zoho Mail API. Multi-region.</small><span class="conn-index__pill conn-index__pill--oauth">OAuth · Medium</span></a></li>
</ul>

## API-based providers

API providers offer the highest deliverability and detailed engagement events. Setup is a 1-input step — paste an API key.

<ul class="conn-index">
  <li><a href="/guide/connections/sendgrid"><div class="conn-index__logo"><img src="/provider-icons/sendgrid.svg" alt="" /><strong>SendGrid</strong></div><small>Twilio's transactional email service. Enterprise-grade delivery.</small><span class="conn-index__pill">API · Easy</span></a></li>
  <li><a href="/guide/connections/mailgun"><div class="conn-index__logo"><img src="/provider-icons/mailgun.jpg" alt="" /><strong>Mailgun</strong></div><small>Sinch's email API with detailed analytics and webhooks.</small><span class="conn-index__pill">API · Easy</span></a></li>
  <li><a href="/guide/connections/postmark"><div class="conn-index__logo"><img src="/provider-icons/postmark.png" alt="" /><strong>Postmark</strong></div><small>ActiveCampaign's transactional email — fast, reliable.</small><span class="conn-index__pill">API · Easy</span></a></li>
  <li><a href="/guide/connections/amazon-ses"><div class="conn-index__logo"><img src="/provider-icons/amazonses.png" alt="" /><strong>Amazon SES</strong></div><small>AWS Simple Email Service. Cheap at high volumes.</small><span class="conn-index__pill">API · Medium</span></a></li>
  <li><a href="/guide/connections/brevo"><div class="conn-index__logo"><img src="/provider-icons/brevo.png" alt="" /><strong>Brevo</strong></div><small>Formerly Sendinblue. Email + SMS marketing platform.</small><span class="conn-index__pill">API · Easy</span></a></li>
  <li><a href="/guide/connections/mandrill"><div class="conn-index__logo"><img src="/provider-icons/mandrill.png" alt="" /><strong>Mandrill</strong></div><small>Mailchimp's transactional add-on. Requires paid plan.</small><span class="conn-index__pill">API · Easy</span></a></li>
  <li><a href="/guide/connections/sparkpost"><div class="conn-index__logo"><img src="/provider-icons/sparkpost.jpg" alt="" /><strong>SparkPost</strong></div><small>MessageBird's email infrastructure. High-volume sending.</small><span class="conn-index__pill">API · Easy</span></a></li>
  <li><a href="/guide/connections/elastic-email"><div class="conn-index__logo"><img src="/provider-icons/elasticemail.png" alt="" /><strong>Elastic Email</strong></div><small>Affordable transactional + marketing platform.</small><span class="conn-index__pill">API · Easy</span></a></li>
  <li><a href="/guide/connections/smtp2go"><div class="conn-index__logo"><img src="/provider-icons/smtp2go.jpg" alt="" /><strong>SMTP2GO</strong></div><small>Reliable SMTP relay with global infrastructure.</small><span class="conn-index__pill">API · Easy</span></a></li>
  <li><a href="/guide/connections/mailjet"><div class="conn-index__logo"><img src="/provider-icons/mailjet.png" alt="" /><strong>Mailjet</strong></div><small>Sinch's email platform with API key/secret pair.</small><span class="conn-index__pill">API · Easy</span></a></li>
  <li><a href="/guide/connections/netcore"><div class="conn-index__logo"><img src="/provider-icons/netcore.png" alt="" /><strong>Netcore</strong></div><small>Customer engagement platform with email API.</small><span class="conn-index__pill">API · Easy</span></a></li>
  <li><a href="/guide/connections/sendlayer"><div class="conn-index__logo"><img src="/provider-icons/sendlayer.png" alt="" /><strong>SendLayer</strong></div><small>WordPress-focused SMTP service from the makers of WPForms.</small><span class="conn-index__pill">API · Easy</span></a></li>
  <li><a href="/guide/connections/resend"><div class="conn-index__logo"><img src="/provider-icons/resend.png" alt="" /><strong>Resend</strong></div><small>Developer-focused transactional email API.</small><span class="conn-index__pill">API · Easy</span></a></li>
</ul>

## SMTP-based providers

Username + password authentication over standard SMTP ports.

<ul class="conn-index">
  <li><a href="/guide/connections/gmail"><div class="conn-index__logo"><img src="/provider-icons/gmail.svg" alt="" /><strong>Gmail (App Password)</strong></div><small>Personal Gmail with a 2FA app password.</small><span class="conn-index__pill">SMTP · Easy</span></a></li>
  <li><a href="/guide/connections/custom-smtp"><div class="conn-index__logo"><img src="/provider-icons/custom-smtp.svg" alt="" /><strong>Other SMTP</strong></div><small>Any SMTP server with host/port/credentials.</small><span class="conn-index__pill">SMTP · Easy</span></a></li>
</ul>

## Server-based

For situations where SMTP / API providers aren't available.

<ul class="conn-index">
  <li><a href="/guide/connections/php"><div class="conn-index__logo"><img src="/provider-icons/php.svg" alt="" /><strong>PHP Mail</strong></div><small>Server's built-in mail() function. No credentials. Low deliverability.</small><span class="conn-index__pill">PHP · Easy</span></a></li>
</ul>

## Sender settings

Every connection has an **Advanced Settings** section under the From fields. What it offers depends on how the provider sends.

| Connection | Force From Email | Return-Path | Force From Name |
| --- | --- | --- | --- |
| **Other SMTP**, **PHP**, **Amazon SES** | Shown, on by default | Shown, on by default | Shown, off by default |
| **Other API providers** (Resend, Mailgun, Postmark, SendGrid…) | Not shown | Not shown | Shown, off by default |
| **Mailbox providers** (Gmail, Outlook, Zoho) | Not shown | Not shown | Shown, off by default |

**Force From Email** sends every email from the connection's From Email, whatever address the plugin that sent it asked for. Leave it on: WordPress and many plugins send as `wordpress@yoursite.com` or as a visitor's address, and an SMTP server that hasn't verified that address refuses it or fails DMARC.

Amazon SES sends as any address or domain verified in your AWS account, so it has the switch too. Other API providers don't need it. They verify a whole domain, so SendGrail keeps any sender on the connection's domain and replaces only a sender on another domain. With `mail.example.com` verified, `billing@mail.example.com` goes out as itself and `someone@gmail.com` goes out as the connection's From Email. Mailbox providers always send as the signed-in account, so the switch would change nothing.

**Return-Path** is the bounce address. On Other SMTP and PHP it's set to the From Email, so delivery failures come back to you rather than to the server's own user. On Amazon SES, bounce and complaint notifications are forwarded to the From Email; SES still uses its own bounce domain unless you set up a custom MAIL FROM domain in the SES console. Other API providers and mailbox providers set their own bounce address, which is how they track bounces, so SendGrail leaves it to them.

**Force From Name** sends every email with the connection's From Name instead of the name the email gives.

## What you'll need

For every connection, you'll need to be **logged into WordPress as an administrator**. Most providers also require:

- An account with the provider (free tiers work for testing)
- Access to a verified sending domain (or use the provider's shared domain for free tiers)
- About 5 minutes of uninterrupted setup time

::: tip Sandbox first
If you're trying a provider for the first time, send a [test email](/features/test-simulate) before flipping it to Default. Test mode skips routing and fallback so you're verifying just the connection.
:::
