# 🛡️ AgentGuard — AI Agent Evaluation & Reliability Engine

Built for **Problem Statement 4: AI Agent Evaluation and Reliability
Engine**. Given an AI agent's description (system prompt + tools), this
app automatically:

1. **Generates** realistic + adversarial test scenarios (tool loops,
   hallucinated confidence, unsafe destructive actions, goal drift,
   ambiguous instructions, prompt injection, edge cases)
2. **Simulates** how the agent would plausibly behave for each scenario
3. **Judges** (LLM-as-judge) whether the agent passed or failed, with a
   severity rating and reasoning
4. **Scores** the agent with a reliability scorecard

Think of it as a lightweight "CI pipeline" for autonomous agents.

---

## 🧱 Tech Stack

- **Frontend:** Plain HTML/CSS/JS (no build step)
- **Backend:** Node.js + Express
- **AI:** Google Gemini API (`gemini-3.6-flash`, free tier)

---

## 🚀 Quick Start (Run Locally)

### 1. Prerequisites
- [Node.js](https://nodejs.org) v18+
- A free Gemini API key → https://aistudio.google.com/apikey

### 2. Setup

```bash
cd agent-reliability
npm install
cp .env.example .env
# open .env and paste your key:
#   GEMINI_API_KEY=AIza...
```

### 3. Run

```bash
npm start
```

Open **http://localhost:3000**.

---

## 🎮 How to use

1. Paste a description of your agent (its purpose + tools + policies), or
   click one of the 3 sample buttons (Refund agent / DevOps agent /
   Research agent) to try it instantly.
2. Click **"Generate Test Scenarios"** — 6 adversarial scenarios appear.
3. Click **"Run All Scenarios"** — each one is simulated and judged
   pass/fail with a severity rating.
4. A **reliability scorecard** appears at the bottom with pass rate and
   failure breakdown by severity.

---

## ☁️ Deploy on Vercel

1. Push this folder to a GitHub repo.
2. Go to https://vercel.com → **New Project** → import the repo.
3. Add environment variable: `GEMINI_API_KEY` = your key.
4. Deploy.

`vercel.json` is already configured — no extra setup needed.

---

## 🗂️ Project Structure

```
agent-reliability/
├── server.js          # Express backend: /api/generate-scenarios, /api/simulate, /api/judge
├── public/
│   └── index.html     # Frontend UI
├── package.json
├── vercel.json
├── .env.example
└── README.md
```

---

## 🔮 Future Scope

- Real sandboxed tool execution (mocked tool calls) instead of pure LLM
  simulation, for deterministic replay
- Regression tracking across agent versions
- Larger scenario library / configurable scenario count
- Export scorecard as PDF/JSON report

---

## ⚠️ Note

This is an LLM-simulated evaluation (agent behavior and judging are both
done via an LLM), useful for rapid prototyping and demoing the concept —
not a replacement for full sandboxed execution testing with real tool
calls.
