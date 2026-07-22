# Ameya Technologies — Website & Email Setup Guide

Complete record of how **ameyatechnologies.net** is built, hosted, and wired for email. Everything below is live as of setup.

---

## Setup at a glance

| Piece | Solution | Cost |
|---|---|---|
| Domain | ameyatechnologies.net (Cloudflare Registrar) | ~$11.86/yr |
| Source code | GitHub repo `Bharath95/ameya-website` | Free |
| Hosting | Cloudflare (Git-connected, auto-deploy) | Free |
| SSL / HTTPS | Cloudflare (automatic) | Free |
| Contact form | FormSubmit → contact@ameyatechnologies.net | Free |
| Receive email | Cloudflare Email Routing → Gmail | Free |
| Send email | Mailjet SMTP (via Gmail "Send mail as") | Free (6,000/mo) |

**Ongoing cost: ~$12/year — just the domain.**

---

## 1. Repository structure

```
ameya-website/                 (GitHub repo)
├── DEPLOY-GUIDE.md            ← this file — in the repo, NOT deployed
├── .gitignore
├── wrangler.toml             ← tells Cloudflare to serve only public/
└── public/                   ← the deployed website
    ├── index.html
    ├── about.html
    ├── services.html
    ├── contact.html
    └── styles.css
```

`wrangler.toml` contents:
```toml
name = "ameya-website"
compatibility_date = "2024-11-01"

[assets]
directory = "./public"
```

Because the site files live in `public/`, the guide at the repo root is never published (visiting `ameyatechnologies.net/DEPLOY-GUIDE.md` returns 404).

---

## 2. Making changes & deploying

The site **auto-deploys on every push**. To update anything:

```bash
cd ~/Documents/Projects/ameya-technologies-website
# edit files in public/ ...
git add -A
git commit -m "Describe your change"
git push
```

Cloudflare rebuilds automatically in ~30–60 seconds. No manual upload.

---

## 3. Domain

- Registered at **Cloudflare Registrar** (~$11.86/yr, flat renewal).
- Connected to the site under the Cloudflare project → **Custom domains** → `ameyatechnologies.net`.
- HTTPS/SSL is automatic.

---

## 4. Contact form (FormSubmit)

The form on `contact.html` posts to **FormSubmit**, which emails every submission to **contact@ameyatechnologies.net**:

```html
<form action="https://formsubmit.co/contact@ameyatechnologies.net" method="POST">
```

**One-time activation:** submit the form once on the live site → FormSubmit sends a confirmation link to contact@ (arrives in Gmail via Cloudflare routing) → click **Confirm**. After that, all enquiries flow to your inbox automatically.

*Optional anti-spam:* after activation, FormSubmit can give you a random alias (`formsubmit.co/xxxxxxxx`) to use instead of the visible email address.

---

## 5. Email — receive (Cloudflare Email Routing)

Cloudflare forwards mail sent to your domain into your Gmail:

1. Cloudflare → **ameyatechnologies.net → Email → Email Routing** (enabled; it added the MX + SPF records).
2. **Routing rules → Custom address:** `contact@ameyatechnologies.net` → **Send to** → `o.bharath95@gmail.com` (verified).

✅ Incoming mail to contact@ lands in your Gmail inbox.

---

## 6. Email — send/reply as contact@ (Mailjet SMTP + Gmail)

Mailjet (by Sinch) provides the trusted SMTP relay so Gmail can send *as* contact@.

**Domain authentication (in Cloudflare DNS):**
- **DKIM** — TXT record, name `mailjet._domainkey`, value = Mailjet's key.
- **SPF (merged)** — a single root TXT record combining Cloudflare + Mailjet:
  ```
  v=spf1 include:_spf.mx.cloudflare.net include:spf.mailjet.com ~all
  ```
- Domain shows **Active** in Mailjet → Senders & Domains.

**Gmail "Send mail as"** (Settings → Accounts and Import → Send mail as):
- Name: `Ameya Technologies`
- Email: `contact@ameyatechnologies.net`
- SMTP server: `in-v3.mailjet.com` · Port: `587` · **TLS**
- Username: Mailjet **API Key** · Password: Mailjet **Secret Key**
- Confirmation code sent to contact@ → arrived in Gmail → entered.

**Recommended Gmail settings:**
- Under "Send mail as," optionally **make contact@ the default** sender.
- Set **"When replying, reply from the same address the message was sent to."**

✅ You can now send and reply as **contact@ameyatechnologies.net** directly from Gmail.

> Mailjet free tier = 6,000 emails/month (200/day) — far more than a contact address needs. The Secret Key is shown only once; regenerate a new key pair if lost.

---

## 7. Still to customize (optional)

Done: ✅ 2025 copyright · ✅ Barkatpura address (Contact page) · ✅ contact@ameyatechnologies.net · ✅ phone +91 77022 73294 · ✅ working contact form.

Remaining placeholders you can edit in `public/*.html` anytime:

| Placeholder | Replace with |
|---|---|
| Stats: `50+ Projects`, `30+ Clients`, `98%`, `10+ Years` | your real numbers (or remove) |
| The `#` in footer social links | your LinkedIn / Twitter / GitHub URLs |
| "Our Story" text on the About page | your real founding story |

---

## Quick reference

| Thing | Value |
|---|---|
| Live site | https://ameyatechnologies.net |
| Repo | github.com/Bharath95/ameya-website |
| Email in | Cloudflare Email Routing → o.bharath95@gmail.com |
| Email out | Mailjet SMTP `in-v3.mailjet.com:587` |
| Form backend | formsubmit.co/contact@ameyatechnologies.net |
| Deploy | `git push` → auto-deploy (~30–60s) |
