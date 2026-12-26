# Udhaar Khata website

A small static site (plain HTML + CSS, no build step) for the app:

| Page | File | URL |
|---|---|---|
| Home | `index.html` | `/` |
| Privacy policy (for Google Play) | `privacy.html` | `/privacy` |
| Account deletion (for Google Play) | `delete-account.html` | `/delete-account` |
| Not found | `404.html` | any unknown URL |

`vercel.json` makes the short URLs work (`/privacy` instead of `/privacy.html`).

## 1. Fill in your details first

Search all `.html` files for these placeholders and replace them (VS Code: Ctrl+Shift+H):

| Placeholder | Replace with |
|---|---|
| `[CONTACT EMAIL]` | The support email shown to users and Google, e.g. `support@yourdomain.com` |
| `[DEVELOPER NAME]` | Your name or business name, exactly as on your Google Play developer account |

Also check the **effective date** at the top of `privacy.html`.

## 2. Put it on GitHub

1. Create a new repository on github.com (e.g. `udhaar-website`).
2. Upload the **contents of this `website` folder** (the files, not the folder itself) so `index.html` is at the top level of the repository.
   - In the browser: *Add file → Upload files*, drag everything in, *Commit changes*.

## 3. Deploy on Vercel

1. Sign in at vercel.com with GitHub → **Add New… → Project** → import the repository.
2. Framework preset: **Other**. Leave Build Command and Output Directory empty. **Deploy**.
3. You get a URL like `udhaar-website.vercel.app`. Every push to GitHub redeploys automatically.

## 4. Connect your Hostinger domain

1. In Vercel: your project → **Settings → Domains** → add `yourdomain.com` (and `www.yourdomain.com` when it asks).
2. Vercel shows the exact DNS records to add. In Hostinger: **hPanel → Domains → your domain → DNS / Nameservers → DNS records**:
   - Type **A**, Name **@**, value = the IP address Vercel shows. Delete any other existing `A` record for `@` first.
   - Type **CNAME**, Name **www**, value = the target Vercel shows (e.g. `cname.vercel-dns.com`). Delete any existing `www` record first.
3. Wait for DNS to update (minutes, sometimes up to a few hours). Vercel adds HTTPS automatically.

Always copy the record values from your Vercel Domains page — they are the ones that apply to your project.

## 5. Use the links in Google Play Console

- **Privacy policy:** `https://yourdomain.com/privacy` (App content → Privacy policy, and Store settings).
- **Delete account URL:** `https://yourdomain.com/delete-account` (App content → Data safety → Data deletion).

Fill in the Data safety form to match `privacy.html`.
