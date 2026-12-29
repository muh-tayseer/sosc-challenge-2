# Repo Explainer

A simple web page that helps beginners understand a GitHub repository before they try to use it.

Paste a GitHub repo link, click **Analyze**, and get a plain-English overview of what the project is and what's inside it.

## Features

### What is this repo, and what's inside?
- **What is this?** — a short summary taken from the first paragraph of the repo's README (falls back to the repo description).
- **Repo card** — name, description, stars, main language, and last updated date, plus a guessed **project type** badge (Python, JavaScript/Node.js, Go, Rust, etc.).
- **What's inside** — the top-level files and folders, sorted and linked to GitHub.
- **Folders explained** — one plain sentence for each top-level folder (e.g. `src`, `docs`, `tests`).
- **Key files** — short explanations of well-known files such as `package.json`, `requirements.txt`, `.env.example`, `Dockerfile`, and `LICENSE`.
- **README** — the repo's README rendered nicely, with working images and links.

### How do I run it?
- **How to run it** — finds the setup/run commands in the README and shows them as numbered steps, each with a **Copy** button.
- **Command explainer** — one plain sentence per command (e.g. `npm install` → "Downloads the JavaScript libraries this project needs.").
- **Before you start** — a checklist of tools you need first (Node.js, Python 3, Git, Docker, etc.), with a check command and a download link.
- **Setup difficulty badge** — a quick guess on the repo card: Easy / Medium / Hard, with a short reason (e.g. "3 commands, needs Docker and an account or key").
- **Accounts and keys** — watches for `.env.example` files and README mentions of API keys or sign-ups; lists the setting names you'll need to provide (never their values).

### Always
- **Friendly errors** — bad links, missing/private repos, GitHub rate limits, and offline problems all show plain messages.

Everything is rule-based. No accounts, no database, no AI — nothing is saved, and no data leaves your browser except requests to GitHub's public API and its raw file host.

## How to use it

1. Open `index.html` in a web browser (double-click it).
2. Paste a link such as `https://github.com/tinygrad/tinygrad` (or just `owner/repo`).
3. Click **Analyze** and read the sections.

There is nothing to install, build, or run on a server — the whole tool is one file.

## Publishing it online (optional)

The page is static, so it can be hosted for free:

- **GitHub Pages:** push this repo to GitHub, then open the repo's **Settings → Pages**, choose **Deploy from a branch**, and pick `main` / root.
- **Netlify Drop:** go to <https://app.netlify.com/drop> and drag the project folder in.
- **Vercel:** import the repo and deploy it as a static site (no build command needed).

## Notes and limits

- The page needs an internet connection: it uses GitHub's public API (free, no key) and loads two small helper libraries from a public CDN (`marked` for markdown and `DOMPurify` for safety).
- Each analysis uses 3 GitHub requests, so GitHub's hourly limit for anonymous requests covers about 20 analyses per hour per visitor.
- Folder and key-file explanations come from built-in lookup lists; unknown folders get a "Not sure" note.
- Setup steps are read from the README, so they can be out of date or incomplete. The tool says when it can't find clear steps.
- The "Accounts and keys" section only shows setting **names** from example files like `.env.example`; it never displays values, and it does not read a real `.env` file.
- Safety checks (license, activity, risky install scripts) and AI-written explanations are planned for a later version.

## Built with

Plain HTML, CSS, and JavaScript in a single `index.html` file.
