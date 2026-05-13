# tiktok-uploader-policy

Static GitHub Pages site that serves the **app info page**, **Terms of
Service**, and **Privacy Policy** required by the TikTok Developers portal
for the _TikTok Local Upload Dashboard_ app.

This repository contains only static HTML/CSS — no server, no build step, no
secrets.

---

## TikTok Developers URLs

Once GitHub Pages is enabled (see below), paste these into the TikTok
Developers app configuration:

| Field                | URL                                                                 |
| -------------------- | ------------------------------------------------------------------- |
| Web / Desktop URL    | `https://wildwinds00.github.io/tiktok-uploader-policy/`             |
| Terms of Service URL | `https://wildwinds00.github.io/tiktok-uploader-policy/terms.html`   |
| Privacy Policy URL   | `https://wildwinds00.github.io/tiktok-uploader-policy/privacy.html` |

> The trailing `index.html` on the home URL is optional — GitHub Pages serves
> `index.html` automatically at the root path.

---

## OAuth Redirect URI is **not** any of the URLs above

The TikTok **OAuth Redirect URI** is a separate setting in TikTok Login Kit
and points to where TikTok should send the authorization code back **after a
user authorizes the app**.

For a local desktop dashboard, the redirect URI usually points to a
loopback address served by the local app itself, for example:

```
http://localhost:3501/oauth2callback
```

Register that loopback URI in the TikTok Login Kit configuration (not in this
static site). The 3 URLs in the table above are for app metadata, terms, and
privacy disclosure — they are **not** OAuth callback endpoints.

---

## Local preview

This is a plain static site. You can open `index.html` directly in a
browser, or run a one-liner static server:

```bash
# Python 3
python3 -m http.server 8080
# then visit http://localhost:8080/
```

No dependencies, no build, no bundler.

---

## Deploying to GitHub Pages

1. Create a new GitHub repository named **`tiktok-uploader-policy`** under
   the `wildwinds00` account.
2. Push the contents of this folder to the repo's `main` branch. The
   repository root should contain `index.html`, `terms.html`,
   `privacy.html`, `styles.css`, `README.md`, and `.nojekyll`.
3. On GitHub, open the repo and go to **Settings → Pages**.
4. Under **Build and deployment**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main`
   - **Folder**: `/ (root)`
5. Save. GitHub will publish the site at:

   ```
   https://wildwinds00.github.io/tiktok-uploader-policy/
   ```

6. Wait ~1 minute for the first deploy, then verify all 3 URLs above load
   successfully.

The included `.nojekyll` file prevents GitHub Pages from running the Jekyll
processor — useful because this is hand-written HTML.

---

## File layout

```
/
├── index.html      # App info page (Web/Desktop URL)
├── terms.html      # Terms of Service URL
├── privacy.html    # Privacy Policy URL
├── styles.css      # Shared responsive styles, no external deps
├── README.md       # This file
└── .nojekyll       # Disable Jekyll on GitHub Pages
```

All in-page links between the three HTML pages use **relative paths**, so
the site works identically when served locally and from GitHub Pages.

---

## What this repo does NOT contain

This repository is intentionally a **public, secret-free** static site.

Do **not** commit any of the following into this repository:

- `client_key` / `client_secret` from TikTok Developers
- `access_token`, `refresh_token`, or any OAuth artifact
- `.env`, `.env.local`, credentials files, or service-account keys
- API keys for any third-party service
- User data, personal information, or uploaded videos

Anything secret belongs in the local dashboard application — not on a public
GitHub Pages site.

---

## App summary

- **App name**: TikTok Local Upload Dashboard
- **Purpose**: Local desktop tool that helps a user upload their own video
  files from their own computer to their own TikTok account.
- **TikTok APIs used**:
  - TikTok Login Kit (for OAuth authentication)
  - TikTok Content Posting API (Inbox upload flow)
- **OAuth scopes requested**:
  - `user.info.basic`
  - `video.upload`
- **Auto-publish**: No. The dashboard uses the inbox upload flow; the user
  must complete the final publish step in the official TikTok app or
  website.
- **Affiliation**: Not affiliated with, endorsed by, or sponsored by TikTok.
- **Contact**: wildwinds00@gmail.com
