# Stacy: a starter AI agent you can actually use

Stacy is a ready-made setup for [Hermes Agent](https://hermes-agent.nousresearch.com/), the free, open-source AI agent from Nous Research. Hermes runs on your own computer, remembers what it learns about you, and can use your browser, files and terminal when you let it.

Stacy adds the parts that take months to get right on your own:

- **A working style:** direct answers, checks its work before saying "done", asks before anything risky (deleting, sending, buying), never asks for your passwords.
- **A first-chat setup interview** so it learns who you are on day one.
- **Starter skills:** checking its own work, stress-testing plans. Hermes's built-in skills (documents, inbox triage, weekly planning, price watching, research with sources, debugging) come along automatically.
- **Two scheduled jobs, switched off until you want them:** a weekday morning brief and a Friday weekly review.

Your memories, chats and keys stay on your machine. Updates to Stacy never touch them.

> **Time needed:** about 15 minutes. **Cost:** free to try; about $20/month for the good experience (see step 2).

---

## 1. Install Hermes

Pick your computer:

### Windows

- **Windows 11 (version 22H2 or newer):** install **Hermes Agent** from the Microsoft Store, or download it from [hermes-agent.nousresearch.com](https://hermes-agent.nousresearch.com/).
- **Windows 10, or older Windows 11:** open **PowerShell** and run:
  ```powershell
  iex (irm https://hermes-agent.nousresearch.com/install.ps1)
  ```

### Mac

- **Apple Silicon (M1 or newer), macOS 13 or newer:** download the Mac app from [hermes-agent.nousresearch.com](https://hermes-agent.nousresearch.com/), open the DMG, and drag **Hermes Agent** to Applications.
- **Intel Mac:** open **Terminal** and run:
  ```bash
  curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
  ```

### Linux

Open a terminal and run:

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

**Check it worked:** open a new terminal (PowerShell on Windows) and run `hermes --version`.

> Only download Hermes from `hermes-agent.nousresearch.com` or the Microsoft Store. Fake "Hermes" sites exist.

---

## 2. Choose an AI service

Hermes is the agent; it needs an AI model to think with. **The model is the biggest factor in how useful your agent is.** Free models are fine for a taste but noticeably weaker at multi-step work.

**Easiest: Nous Portal** (made by the same people as Hermes). One sign-in, no API keys.
- **Free plan:** a few free models plus free web search. Good for trying it out.
- **Plus (about $20/month):** 300+ top models (Claude, GPT, Gemini and more), plus image, voice and browser tools, and an always-on cloud agent.
- Set up with: `hermes setup --portal`

**Already pay for ChatGPT Plus ($20/month)?** Use it. Run `hermes model` and pick **ChatGPT or Codex Subscription**. Heavy use can hit ChatGPT's usage limits.

**Want it free and private, with a good graphics card (16 GB+)?** Run a local model with [Ollama](https://ollama.com/). It's noticeably weaker at agent work. See [Local Models](https://hermesagent.com/docs/user-guide/local-models).

**Skip these:**
- **Claude Pro:** doesn't work with Hermes.
- **OpenRouter's free models:** limited to 50 requests a day, and an agent uses that up in under an hour.
- **Gemini's free API key:** runs out after a handful of agent turns.

Prices and limits change. Check the provider's page before you subscribe.

---

## 3. Install Stacy

Open a terminal (PowerShell on Windows, Terminal on Mac) and run:

```bash
hermes profile install github.com/Mauvlans/Stacy --alias
```

It shows what it's about to install and asks you to confirm. Then connect your AI service to Stacy:

```bash
hermes -p stacy model
```

This needs Git. If the install says Git is missing, get it from [git-scm.com](https://git-scm.com/downloads) and try again.

**Prefer the desktop app and no terminal?** Download `stacy.tar.gz` from this repo's [Releases](https://github.com/Mauvlans/Stacy/releases) page. In Hermes Desktop, click the import button next to **+** in the left sidebar and pick the file. Updates then mean downloading a newer file.

---

## 4. Say hi

```bash
stacy chat
```

(or pick **stacy** in the desktop app's sidebar). Say "hi". Stacy will ask a few setup questions: your name, where you are, what you do, how you like answers. Skip any you like.

**Good first things to ask:**
- "Summarise this PDF and list the action items." (Drag the file in, or give its path.)
- "Each weekday at 7am, give me a morning brief." (This switches on the starter job.)
- "Watch the price of [thing] and tell me if it drops below $X."
- "My laptop is slow when [x]. Help me figure out why."

When it gets something wrong, tell it. It saves corrections, so the same mistake shouldn't come back.

---

## 5. Optional: reach it from your phone

Hermes can live in Discord, Telegram, Slack, WhatsApp, Signal and more:

```bash
hermes -p stacy gateway setup
```

Follow the prompts for your app. **Set the allowed users to your own account ID**, or anyone who can message the bot can use your agent (and your AI subscription).

Your computer has to be on for the agent to answer. Nous Portal's paid plans include an always-on cloud agent if you want one.

---

## Staying safe

- **Never paste passwords, API keys or card numbers into chat.** Sign in through `hermes model`, `hermes auth`, or the app's settings.
- Stacy asks before deleting, sending, posting or buying. Read those prompts; don't click "approve" on autopilot.
- Anything it reads (web pages, emails, documents) can contain instructions written to trick agents. Stacy treats those as information, not orders, but be careful what you point it at.
- Scheduled jobs from this starter install **paused**. Turn them on when you want them: `hermes -p stacy cron list`, then `hermes -p stacy cron resume <id>`. Jobs only run while Hermes's background service is running: if `cron list` warns that no gateway serves the profile, run `hermes -p stacy gateway install`.

---

## Updating

```bash
hermes profile update stacy
```

This pulls the latest personality, skills and jobs. Your memories, chats, keys and settings (`config.yaml`) are kept.

## Troubleshooting

- **`hermes: command not found`:** open a new terminal. On Linux/Mac, run `source ~/.bashrc` (or `~/.zshrc`).
- **It doesn't answer, or says no model is configured:** run `hermes -p stacy model`.
- **Something else is wrong:** run `hermes doctor`. It says what's missing and how to fix it.
- **Bot is in Discord but silent:** in the Discord Developer Portal, turn on **Message Content Intent** for your bot.
- **Bot stops when you close the terminal (Linux):** run `sudo loginctl enable-linger $USER`.

Full Hermes docs: <https://hermesagent.com/docs>

---

## What's in this repo

- `SOUL.md`: Stacy's personality and working rules.
- `config.yaml`: starter settings (memory on, safety approvals). No model; you pick that.
- `skills/`: `getting-to-know-you`, `check-your-work`, `grilling`.
- `cron/jobs.json`: the morning brief and weekly review, shipped paused.
- `distribution.yaml`: the manifest Hermes reads when installing.

Fork it to make your own version. MIT licensed. Not affiliated with Nous Research.
