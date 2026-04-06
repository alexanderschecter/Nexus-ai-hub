# ⚡ NEXUS — Universal AI Hub

A full-stack AI hub powered by Claude, with cross-links to ChatGPT, Gemini, Grok, Copilot, NotebookLM, and Canvas.

---

## 🚀 Run Locally

```bash
pip install flask anthropic
python app.py
# Open http://localhost:5000
```

Set your API key in the app UI, or via environment variable:
```bash
export ANTHROPIC_API_KEY=sk-ant-...
python app.py
```

Get your free API key at: https://console.anthropic.com/account/keys

---

## ☁️ Deploy Online (pick one)

### Replit (easiest, free)
1. Go to https://replit.com → New Repl → Import from GitHub or paste files
2. Add `ANTHROPIC_API_KEY` in Secrets (🔒 icon in sidebar)
3. Click Run — Replit gives you a public URL automatically

### Railway (recommended for production)
1. Push this folder to GitHub
2. Go to https://railway.app → New Project → Deploy from GitHub
3. Add env var: `ANTHROPIC_API_KEY = sk-ant-...`
4. Railway auto-deploys and gives you a public URL

### Render (free tier available)
1. Push to GitHub
2. Go to https://render.com → New Web Service → connect your repo
3. Build command: `pip install -r requirements.txt`
4. Start command: `python app.py`
5. Add env var `ANTHROPIC_API_KEY`

### PythonAnywhere (free tier)
1. Upload `app.py` and `requirements.txt`
2. Open a Bash console: `pip install flask anthropic`
3. Go to Web tab → Add new web app → Flask → point to `app.py`
4. Set `ANTHROPIC_API_KEY` in environment variables

### Heroku
1. Add a `Procfile` with: `web: python app.py`
2. `heroku create` then `git push heroku main`
3. `heroku config:set ANTHROPIC_API_KEY=sk-ant-...`

---

## ✨ Features

- **4 Chat Modes**: Universal, Health & Medical, Study Mode, News & Advice
- **Cross-check bar**: After every AI response, instantly send your question to ChatGPT, Gemini, Grok, or Copilot
- **Head Injury Tool**: Full concussion assessment with severity score, recovery window, red flags
- **Symptom Checker**: 24 common symptoms → AI differential diagnosis
- **Mental Health**: Check-in tool with crisis resources + AI guidance
- **Medical Chat**: Dedicated medical Q&A chat mode
- **Quick Launch**: One-click access to all 7 AI platforms from the top bar

---

## 🔑 Files

```
app.py            ← Everything (Flask + full frontend in one file)
requirements.txt  ← Only 2 dependencies
README.md         ← This file
```
