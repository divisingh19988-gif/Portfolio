---
title: "huntgtm"
hook: "An open-source GTM engine: every message starts from a reason to talk now."
seoTitle: "huntgtm: Open-Source Signal-Led GTM Engine"
seoDescription: "huntgtm finds hiring, funding and Reddit signals, scores people 0 to 100, drafts a message about the signal with Claude, and waits for approval. Local-first, EU-ready, 220 automated tests."
cardLine: "Open-source GTM engine"
role: "Personal project"
dates: "Dec 2026 to present"
tools:
  - "TypeScript"
  - "Node.js"
  - "SQLite"
  - "Claude Code"
  - "Vitest"
  - "GitHub Actions"
  - "Bundesagentur API"
  - "RSS"
problem: "Hosted outbound tools find buyers from signals, but the logic is closed, the data vendors are hidden, and they are built for the US. I wanted the same engine I could read, run on a laptop and point at the German market."
built: "huntgtm, an open-source engine that watches for signals, scores the people behind them, drafts a message about that signal with Claude, and sends nothing until a human approves it."
situation: "Hosted outbound tools find buyers from signals, but the logic is closed, the data vendors are hidden, and they are built for the US. I wanted the same engine I could read, run on a laptop and point at the German market."
task: "Build a signal-led GTM engine that is open, local-first and EU-ready, that I can run on my own job search today and on an employer's pipeline tomorrow."
action:
  - "Signals: 9 job-board and ATS sources (including Personio and the Bundesagentur fuer Arbeit, which I moved to its v6 API after v4 started refusing calls), EU funding news from EU-Startups and Tech.eu, Reddit asks and complaints, and CSV imports from Sales Navigator, Clay and Apollo."
  - "Evidence as a rule: the database refuses any signal without a source link and a date, and every draft shows its why-now."
  - "Scoring: each person gets 0 to 100 from persona fit, signal strength, recency and market, with tiers and plain-language reasons. Recruitment agencies and people outside every persona are capped."
  - "Writing: drafts run through the local Claude Code CLI, are checked against length, why-now and tone rules, and retried with the broken rules listed. A template takes over if the model fails."
  - "Review queue: build, list, approve, edit or skip from the command line. Edits are re-checked and stale edits are refused."
  - "Safety: one SQLite file per workspace outside the repo, do-not-contact checked on every enrollment and send, and conservative LinkedIn and email limits written down before any sending code."
result: "Phase 2 of 7 in progress. The first live run of the job-hunt workspace turned 372 postings and 30 funding articles into 18 sourced signals, including GTM Engineer, RevOps and SEO and GEO lead roles in Germany."
results:
  - "18 sourced signals from the first live run, each with its evidence link."
  - "220 automated tests, plus a plain-Node smoke run and a schema-doc check in CI."
  - "A first email drafted through Claude Code passed every writing rule on the first try in 72 seconds."
next: "Email sending with an inbox pool and reply triage, then LinkedIn with warm-up and caps, then an MCP server so any AI agent can run it."
metrics:
  - label: "Automated tests"
    value: "220"
  - label: "Signals, first live run"
    value: "18"
  - label: "Signal sources"
    value: "13"
link: "https://github.com/divisingh19988-gif/huntgtm"
thumbnail: /work/huntgtm/thumb.jpg
screenshots:
  - /work/huntgtm/pipeline.jpg
  - /work/huntgtm/review-card.jpg
order: 14
featured: true
---

<a class="back" href="https://github.com/divisingh19988-gif/huntgtm">Read the code on GitHub →</a>

The review card above is a design illustration of the planned dashboard. Today the queue runs in the command line.
