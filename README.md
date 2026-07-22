# labstudio-leadmag

Lab Studio **lead magnet funnel** — a $0 GitHub-hosted landing page that captures
emails and routes buyers to the paid AI Prompt Pack.

## What's in here
- `index.html` — landing page: email-capture form + CTAs to Whop ($27) and PayPal.
- `starter-pack.html` — the free, downloadable 10-prompt starter pack.
- `vercel.json` — static deploy config.

## Live
Deployed on Vercel: https://labstudio-leadmag.vercel.app

## Setup for the owner (one-time)
### 1. Formspree (email capture)
The form currently points at a **placeholder**. To make it live:
1. Sign up free at https://formspree.io
2. Create a form → copy the endpoint (e.g. `https://formspree.io/f/abcdwxyz`)
3. In `index.html`, replace `https://formspree.io/f/REPLACE_WITH_YOUR_FORM_ID`
   in the `<form action="...">` with your real endpoint.
4. Commit + push; Vercel redeploys automatically.

### 2. Whop pixel
Already installed in `<head>` of both pages with business id `biz_mq2nWbR4AjIBlZ`.
Do not change it.

### 3. CTAs
- Whop ($27): https://whop.com/lab-studio/the-ultimate-ai-prompt-pack-09/
- PayPal ($27): https://paypal.me/ziggybonga?amount=27
Update the URLs in `index.html` if the products change.

## Deploy
```
vercel --prod --yes
```
Repo is public; push via `gh` token HTTPS as ChuleBonga.
