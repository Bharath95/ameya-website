# Ameya Technologies — Website Deploy & Setup Guide

Everything you need to put **ameyatechnologies.net** online, wire up the contact form, and set up a professional email you can send *and* receive from.

**Ongoing cost:** ~$11.86/yr for the domain + optional ~$1/user/mo if you want email inside Gmail. Hosting, SSL, and the contact form are **free**.

---

## Your setup at a glance

| Piece | Choice | Cost |
|---|---|---|
| Domain | ameyatechnologies.net (Cloudflare Registrar) | ~$11.86/yr |
| Hosting | Cloudflare Pages | Free |
| SSL / HTTPS | Cloudflare (automatic) | Free |
| Contact form | FormSubmit → contact@ameyatechnologies.net | Free |
| Email | Zoho Mail (send + receive) | Free (webmail/app) |

---

## Step 1 — Buy the domain

You've chosen **ameyatechnologies.net**, and you can buy it right inside your Cloudflare account (at-cost, ~$11.86/yr, flat renewal):

1. Log in at https://dash.cloudflare.com
2. Left menu → **Domains → Registrations → Buy domain**.
3. Search `ameyatechnologies.net`, click **Purchase**, and complete checkout.

Because the domain is registered *at* Cloudflare, your DNS is automatically managed there too — which makes Steps 3 and 5 much easier.

---

## Step 2 — Put the site online (Cloudflare Pages, free)

**Drag & drop — no coding tools needed:**

1. In the Cloudflare dashboard, go to **Workers & Pages → Create → Pages → Upload assets**.
2. Name the project (e.g. `ameya`).
3. Drag the **5 files** (`index.html`, `about.html`, `services.html`, `contact.html`, `styles.css`) into the upload box. *(Drag the files themselves, not the folder around them.)*
4. Click **Deploy**. In under a minute you get a live URL like `https://ameya.pages.dev`.

To update the site later, come back to this project and upload the changed files — it redeploys instantly.

---

## Step 3 — Connect your domain

1. In your Pages project, open **Custom domains → Set up a custom domain**.
2. Enter `ameyatechnologies.net` (and optionally `www.ameyatechnologies.net`).
3. Since the domain is registered at Cloudflare, it connects automatically — no nameserver changes needed.

Your site is now live at `https://ameyatechnologies.net` with a free SSL padlock.

---

## Step 4 — The contact form (already wired up)

The form on `contact.html` is already set to email every submission to **contact@ameyatechnologies.net** using **FormSubmit** (free, no signup, no code).

The only one-time step, done **after** your email is working (Step 5):

1. Set up your email first (Step 5) so contact@ameyatechnologies.net can receive mail.
2. Go to your live site and **submit the contact form once yourself**.
3. FormSubmit sends a one-time **confirmation email** to contact@ameyatechnologies.net — open it and click **Confirm**.
4. Done. From then on, every enquiry lands in your inbox automatically.

*Optional later:* FormSubmit can give you a random alias (like `formsubmit.co/xxxxxxxx`) so your email address isn't visible in the page source. You can swap that in once you're set up, to cut spam.

---

## Step 5 — Professional email with Zoho (send + receive) ⭐

Zoho Mail gives you a real inbox at **contact@ameyatechnologies.net** that both **sends and receives** — replacing the need for Cloudflare's receive-only forwarding. Budget ~15–20 minutes; it's mostly copy-paste.

### 5a. Create the account
1. Go to https://www.zoho.com/mail/ → **Sign Up → Forever Free Plan** (free: 1 domain, up to 5 users, 5 GB each).
2. Choose **"Sign up with a domain I already own"** and enter `ameyatechnologies.net`.

### 5b. Verify you own the domain
1. Zoho shows you a **TXT record** (a verification value unique to your account).
2. In Cloudflare: **your domain → DNS → Records → Add record**. Type = **TXT**, paste the name/value Zoho gives you, Save.
3. Back in Zoho, click **Verify**. (Takes a few minutes.)

### 5c. Create your mailbox
- Create the user **contact@ameyatechnologies.net**. (This is your main address.)

### 5d. Point mail to Zoho (MX + deliverability records)
In Cloudflare **DNS**, add the records **exactly as Zoho's setup wizard displays them for your data center.** They'll look like this (India data center example — use the values Zoho shows you):

| Type | Name | Value | Priority |
|---|---|---|---|
| MX | @ | mx.zoho.in | 10 |
| MX | @ | mx2.zoho.in | 20 |
| MX | @ | mx3.zoho.in | 50 |
| TXT (SPF) | @ | `v=spf1 include:zoho.in ~all` | — |
| TXT (DKIM) | zmail._domainkey | *(long key Zoho generates)* | — |

> Delete any old/default MX records first so mail only goes to Zoho. SPF and DKIM are what keep your emails out of spam — don't skip them.

### 5e. Start using it
- Log in at https://mail.zoho.com (or the Zoho Mail mobile app). You can now **send, receive, and reply** as contact@ameyatechnologies.net. Done!

### Optional: use it from inside Gmail
If you'd rather keep everything in your normal Gmail app, that requires Zoho's cheapest paid tier, **Mail Lite (~$1/user/month)**, which unlocks external IMAP/SMTP. Then in Gmail: **Settings → Accounts → "Add a mail account"** (to receive) and **"Send mail as"** (to send), using Zoho's IMAP/SMTP servers. Not needed if you're happy using Zoho's own webmail/app.

---

## What to customize on the site

Already updated for you: ✅ 2025 copyright · ✅ Barkatpura address on Contact page · ✅ contact@ameyatechnologies.net · ✅ working contact form.

Still a placeholder — send it and I'll drop it in (or edit it yourself in a text editor):

| Placeholder | Replace with |
|---|---|
| `+91 00000 00000` | your real phone number |
| Stats: `50+ Projects`, `30+ Clients`, `98%`, etc. | your real numbers (or remove) |
| The `#` in footer social links | your LinkedIn / Twitter / GitHub URLs |
| "Our Story" text on the About page | your real founding story |

---

## Cost summary

| Item | Cost |
|---|---|
| Website hosting (Cloudflare Pages) | **Free forever** |
| SSL / HTTPS | **Free** |
| Contact form (FormSubmit) | **Free** |
| Email — Zoho, via its own webmail/app | **Free** |
| Email inside Gmail (optional) | ~$1/user/mo (Zoho Mail Lite) |
| **Domain (ameyatechnologies.net)** | **~$11.86/yr** |

**Bottom line: ~$12/year**, just the domain — everything else can stay free.

---

*Order to do it in: buy domain (1) → deploy site (2) → connect domain (3) → set up Zoho email (5) → confirm the contact form (4). Questions on any step? Just ask.*
