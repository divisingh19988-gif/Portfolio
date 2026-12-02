---
title: "geo-autopilot"
hook: "SEO and GEO that runs on a schedule. A human still approves every post."
seoTitle: "geo-autopilot: Self-Hosted SEO and GEO Autopilot"
seoDescription: "An open-source fork of OpenSEO that finds a site's gaps in Google and AI answers, drafts cited posts into the CMS for approval, and tracks the results. Phase 0 shipped."
cardLine: "SEO and GEO autopilot"
role: "Open source"
dates: "Dec 2026, in progress"
tools:
  - "TypeScript"
  - "TanStack Start"
  - "Docker"
  - "DataForSEO"
  - "OpenRouter"
  - "MCP"
  - "Vitest"
problem: "SEO tools show you the gaps. Someone still has to turn every gap into a post, check it, publish it and see if it worked, in Google and in AI answers."
built: "A fork of OpenSEO that adds the missing loop: pick a gap, research it, draft a cited post into the CMS, wait for approval, then track it in Google and in AI answers."
situation: "OpenSEO is an open-source alternative to Semrush and Ahrefs. It already tracks rankings and AI visibility in ChatGPT, Gemini, Perplexity and Claude. But nothing connects what it finds to what gets written next. Every gap still needs a person to research it, write it, check it and publish it."
task: "Fork it into a tool I can run for an employer: self-hosted, on their own DataForSEO key, finding the topics where they are missing and drafting posts on a schedule. Nothing goes live without a person approving it."
action:
  - "Mapped the codebase first: 85 MCP tools, a 5-minute scheduler, durable workflows. Only rank tracking and AI visibility ran on a schedule. There were no alerts and no content or CMS code."
  - "Red-teamed my own plan before writing code and closed 24 gaps on paper. Examples: WordPress strips schema markup from posts by authors and contributors, retries could create duplicate posts, and a cost cap could silently read zero."
  - "Designed the quality gate around brand risk: every statistic must cite a source the pipeline read, outbound links are allowlisted, copied passages and duplicate topics fail the draft, and the writing step has no tools a scraped page could hijack."
  - "Proved the riskiest assumption before building on it: the scheduler fires inside the Docker edition. I watched two ticks in the runtime log. I also confirmed that no telemetry leaves a Docker install."
  - "Shipped a sandbox mode so the whole loop can be tested against DataForSEO's free sandbox. It only accepts DataForSEO's own hosts, so the API key can't leak through a typo."
  - "Wrote the README, diagrams and docs so anyone can see what is shipped and what is planned."
result: "Phase 0 is shipped and verified: 2,141 tests passing. Next is the WordPress content autopilot with Slack alerts and approval, then Ghost and Webflow."
next: "MVP: WordPress drafts, quality gate, approval queue, Slack alerts."
metrics:
  - label: "Tests passing"
    value: "2,141"
  - label: "MCP tools"
    value: "85"
  - label: "Design gaps closed before code"
    value: "24"
link: "https://github.com/divisingh19988-gif/geo-autopilot"
thumbnail: /work/geo-autopilot/og.jpg
screenshots:
  - /work/geo-autopilot/loop.jpg
  - /work/geo-autopilot/review-card.jpg
order: 13
featured: true
anonymous: false
---
