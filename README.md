# Repo Explainer

**Live site:** <https://muh-tayseer.github.io/sosc-challenge-2/>

## The problem

GitHub repositories usually assume you already know the language, the tools, the folder layout, and which commands are okay to run. A beginner who pastes a link often hits the same walls:

- What is this project even for?
- What are all these files and folders?
- How do I actually run it on my computer?
- Which setup steps deserve a second look before I run them?
- Is this repo safe to trust? (Not a question a website can answer with "yes" or "no", but license, activity, and open issues are facts worth checking.)

Repo Explainer turns a public GitHub repo link into a friendly, plain-English tour: what it is, what's inside, how to run it, and what to check before trusting it.

## What it does

### Understand the repo
- **What is this?** — a short summary taken from the first paragraph of the README (falls back to the repo description).
- **Repo card** — name, description, stars, main language, and last updated date, plus a guessed **project type** badge (Python, JavaScript/Node.js, Go, Rust, etc.) and a **setup difficulty** badge (Easy / Medium / Hard).
- **Is this repo safe?** — shows the **license**, **last updated** date (last push), and **open issues** count, each with one plain sentence about why a beginner should check it. It is a heads-up, not a safety verdict: it never labels a repo safe or dangerous.
- **What's inside** — the top-level files and folders, sorted and linked to GitHub.
- **Folders explained** — one plain sentence for each top-level folder (e.g. `src`, `docs`, `tests`).
- **Key files** — short explanations of well-known files such as `package.json`, `requirements.txt`, `.env.example`, `Dockerfile`, and `LICENSE`.
- **README** — the repo's README rendered nicely, with working images and links (collapsed by default).

### Run it
- **How to run it** — finds the setup/run commands in the README and shows them as numbered steps, each with a **Copy** button and a one-line plain-English explanation.
- **"Check this before running" notes** — flags steps worth a second look, such as commands that download and run an install script straight away (`curl … | sh`), run a script file from the repo, package installs that can run setup scripts automatically, or commands that ask for admin rights. Every note tells you what to check first; none of them calls a command safe or dangerous.
- **Before you start** — a checklist of tools you need first (Node.js, Python 3, Git, Docker, etc.), with a check command and a download link.
- **Accounts and keys** — watches for `.env.example` files and README mentions of API keys or sign-ups; lists the setting names you'll need to provide (never their values).
- **AI helper (optional)** — a button **"Explain how to run and test this repo"** that asks an AI for numbered steps, how to check each one, and test commands. It is always labelled **"AI-generated, may be wrong. Check the README."** It sends only public repo info to a Cloudflare Worker, which asks OpenRouter's free-model router (`openrouter/free`) and keeps the answer in a safe steps/tests format. If the AI is not set up, busy, rate-limited, or replies in a strange format, only that small box shows a plain-English error and the rest of the page still works.

### Always
- **Friendly errors** — bad links, missing/private repos, GitHub rate limits, and offline problems all show plain messages.

## Screenshot

Save a screenshot of the tool as `screenshot.png` in the project folder so it shows up here:

![Repo Explainer screenshot](screenshot.png)

## Run it on your computer (from downloading the code)

1. **Download the code** — on GitHub click **Code → Download ZIP** and extract it, or run:
   ```bash
   git clone https://github.com/muh-tayseer/sosc-challenge-2.git
   cd sosc-challenge-2
   ```
2. **Open the page** — double-click `index.html`, or (recommended, especially if you want to try the AI helper locally) start a tiny local web server:
   ```bash
   python -m http.server 8000
   ```
   Then open <http://localhost:8000> in your browser.
3. **Use it** — paste a link such as `https://github.com/psf/requests` (or just `owner/repo`), click **Analyze**, and read the cards. Nothing to install or build for the basic page.

The basic page needs an internet connection: it calls GitHub's public API (free, no key) and loads two helper libraries from a CDN (`marked` for markdown and `DOMPurify` for cleaning it).

## Add an API key for the AI helper (optional)

The AI helper needs a tiny server between the page and the AI service, because an API key must never sit in `index.html` or in this repo. That server is a **Cloudflare Worker** in the `worker/` folder. It keeps the OpenRouter key as a Cloudflare **secret** and only accepts requests from the site's origin.

```
browser (index.html)  →  Cloudflare Worker (keeps the key)  →  OpenRouter (free AI model)
```

1. **Create an OpenRouter account and key** — sign up at <https://openrouter.ai/>, open <https://openrouter.ai/keys>, create a key, and copy it. Do not paste it into `index.html`, this repo, or a chat.
2. **Create a free Cloudflare account** — sign up at <https://dash.cloudflare.com/sign-up>.
3. **Install Wrangler** (Cloudflare's command-line tool; needs Node.js):
   ```bash
   npm install -g wrangler
   wrangler login
   ```
   If PowerShell blocks `npm`, use `npm.cmd install -g wrangler`. If it blocks `wrangler` too, use `wrangler.cmd` (for example `wrangler.cmd login`, `wrangler.cmd secret put OPENROUTER_API_KEY`, `wrangler.cmd deploy`).
4. **Check `worker/wrangler.toml`**:
   - `ALLOWED_ORIGINS` must be your site's origin (scheme + host, no trailing slash). It is set to `https://muh-tayseer.github.io` for the live GitHub Pages site. If you test locally and want the AI button to work there too, add `http://localhost:8000` separated by a comma.
   - `OPENROUTER_MODEL` defaults to `openrouter/free`, OpenRouter's Free Models Router, which picks an available free model automatically. You can also paste a specific free model id (ending in `:free`) from <https://openrouter.ai/models?max_price=0>. Free models change over time and have rate limits; the Worker requests up to 3000 output tokens so a longer answer is not cut off.
5. **Store the key as a secret** — from the project folder:
   ```bash
   cd worker
   wrangler secret put OPENROUTER_API_KEY
   ```
   Paste the OpenRouter key when asked. It is stored encrypted by Cloudflare and never written into the project files. (A local `.dev.vars` file would also be ignored by `.gitignore`, but the secret above is what the deployed Worker uses.)
6. **Deploy the Worker**:
   ```bash
   wrangler deploy
   ```
   Copy the `https://….workers.dev` URL that Wrangler prints.
7. **Connect the page** — open `index.html` and find:
   ```js
   const AI_ENDPOINT = "https://repo-explainer-ai.muh-tayseer.workers.dev";
   ```
   The copy in this repo is already connected to the live site's Worker. If you deployed your own Worker, replace the URL with yours, e.g. `const AI_ENDPOINT = "https://repo-explainer-ai.your-name.workers.dev";`. Only the Worker URL goes in `index.html` — never the API key. If you leave `AI_ENDPOINT` empty, the button still appears and shows a friendly "not connected yet" message.
8. **Use it** — analyze a repo and click **"Explain how to run and test this repo"**. On success you get numbered steps with "How to check" lines and test commands. If OpenRouter is busy or rate-limited, the box shows the real reason (for example, a per-minute limit or the free daily allowance running out).

**What the Worker does to protect your key and the page**
- Answers only `POST` requests whose `Origin` matches `ALLOWED_ORIGINS` (CORS headers are only sent back to those origins).
- Rejects request bodies over 32 KB and README text over 16,000 characters, and ignores unknown fields.
- Accepts only one kind of prompt: the page sends public repo info (name, description, language, license, stars, open issues, last push, top-level file names, detected commands, README text). The Worker builds the system prompt itself; callers cannot send their own instructions.
- Marks the repo data and README text as untrusted data in the prompt and tells the model not to follow instructions found inside it.
- Cleans the model's reply into the expected steps/tests JSON: it finds the JSON even if it is wrapped in thinking text or code fences, keeps complete steps if a reply was cut off by the token limit, and accepts small format variations. Anything missing or malformed is dropped, and a reply with no usable steps becomes a friendly error.
- Returns plain JSON; the page renders every AI answer as escaped text (never HTML).
- Never puts the API key in the response or logs: if an OpenRouter error ever mentions a key-like token, it is replaced with `[hidden]` before being logged or shown.

## Files in this project

- `index.html` — the whole web app (HTML, CSS, and JavaScript in one file).
- `worker/index.js` — the Cloudflare Worker that calls OpenRouter.
- `worker/wrangler.toml` — Worker settings (allowed origin and free model id).
- `.gitignore` — keeps local secret files (`.env`, `.dev.vars`, etc.) out of git.
- `README.md` — this file.

## Notes and limits

- The page is rule-based except for the optional AI helper. No accounts, no database, and nothing is saved.
- Each analysis uses 3 GitHub API requests, so GitHub's hourly limit for anonymous requests covers about 20 analyses per hour per visitor.
- Folder and key-file explanations come from built-in lookup lists; unknown folders get a "Not sure" note.
- The project-type badge and setup difficulty are guesses from top-level files and README commands, so they can occasionally be wrong before you run it.
- Setup steps are read from the README, so they can be out of date or incomplete; the page says when it can't find clear steps.
- "Check this before running" notes use simple pattern matching, so they can miss unusual risky commands or flag harmless ones; always read the README.
- The safety card is not a security audit. It only shows license, last push date, and open issues (GitHub's count includes open pull requests) and explains why each is worth checking.
- The "Accounts and keys" section only shows setting **names** from example files like `.env.example`; it never displays values, and it does not read a real `.env` file.
- The AI helper only works after you deploy the Worker and set `AI_ENDPOINT`. Free OpenRouter models can be busy, slow, rate-limited, or retired, and AI answers can be wrong; the page labels them and the rest of the page works even if the AI call fails. `openrouter/free` can route to a different free model each time, so answer style and speed vary.
- When OpenRouter returns an error (such as HTTP 429), the page shows what happened (for example a per-minute rate limit or the free daily allowance running out) using OpenRouter's reason. `wrangler tail repo-explainer-ai` logs the status, requested model, and reason, and on a successful call logs which free model answered. If a reply cannot be turned into steps, the log also shows the finish reason and a short preview of the reply (with secret-like text hidden) to help diagnose it.
- Only public repository information is sent to the Worker and AI service. No GitHub login, email, or `.env` values are sent.

## Built with

Plain HTML, CSS, and JavaScript in a single `index.html` file, plus two CDN libraries (`marked`, `DOMPurify`), the Nunito font, and an optional Cloudflare Worker that calls OpenRouter.
