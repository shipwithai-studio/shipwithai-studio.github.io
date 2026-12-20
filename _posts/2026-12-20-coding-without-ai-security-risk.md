---
layout: post
title: "Human vs AI agent: is coding without AI a security risk?"
description: "Some say writing code by hand is about to count as a security risk. We ran it as a three-round fight, speed, bug hunting and safe code, with the sources behind every number. The verdict: write code any way, but don't defend it by hand alone."
tags: [Cybersecurity, AI agents, AppSec]
reel_slug: ai-security-risk
---
A claim has been doing the rounds: once attackers write their exploits with swarms of AI agents, writing code by hand will be called irresponsible, even a security risk. It sounds like hype, but it isn't all hype.

So we treated it like a fight. In one corner is a developer at a desk at night. In the other is an AI agent. There are three rounds: **speed**, **bug hunting** and **writing safe code**. This post is the long version of our reel, with the source behind every number.

<div class="stills">
  <img src="/assets/blog/ai-security-risk/hook.jpg" alt="Reel slide: Coding by hand? Soon a security risk. A developer at a desk faces an AI agent." loading="lazy">
  <img src="/assets/blog/ai-security-risk/speed.jpg" alt="Reel slide: Round 1, speed. 7 days before a fix exists." loading="lazy">
  <img src="/assets/blog/ai-security-risk/safe-code.jpg" alt="Reel slide: Round 3, safe code. 45% of AI code tasks fail security." loading="lazy">
</div>

## The short answer

**Half true.** AI-written code is *not* safer than code written by hand. What is becoming risky is **checking** code only by hand, at human speed, while attackers use AI agents. So write your code however you like, but don't defend it by hand alone.

| Round | What happened | Winner |
|---|---|---|
| 1. Speed | Attackers' AI agents turn patches into exploits, and attacks start about a week before a fix exists | Agent |
| 2. Bug hunting | AI found a 27-year-old OpenBSD bug and 500+ high-severity open-source flaws | Agent |
| 3. Safe code | About 45% of AI coding tasks still introduce a vulnerability, with no real progress in two years | Human (agent loses) |

## Round 1: Speed (the agent wins)

In November 2026, Google's Threat Intelligence Group reported something it had not seen before: attackers using a **multi-agent LLM framework** that compared code before and after security patches in popular web apps, worked out the flaw, then wrote and ran an exploit, **with no human in the loop**. Two months earlier the same team said it had "not yet observed" fully autonomous pipelines used against real targets. GTIG also counted zero-day exploitation rising from about 8 a month in 2025 to 11 a month from January to August 2026.[^gtig]

Mandiant's M-Trends 2026 shows what that does to the clock. It tracks *time-to-exploit*: the days between a vendor releasing a fix and attackers being seen exploiting the bug.[^mtrends]

<div class="diagram" role="img" aria-label="Time-to-exploit: plus 63 days in 2018, minus 1 day in 2024, an estimated minus 7 days in 2025. Attacks now start before the fix exists.">
<svg viewBox="0 0 860 250" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect x="0" y="0" width="860" height="250" rx="14" fill="#0B1024"/>
  <line x1="430" y1="40" x2="430" y2="215" stroke="#E2E8F0" stroke-width="3" stroke-dasharray="6 6"/>
  <text x="430" y="30" text-anchor="middle" font-size="15" font-weight="800" fill="#E2E8F0">Fix released</text>
  <g font-size="15" fill="#E2E8F0">
    <text x="30" y="80" font-weight="800">2018</text>
    <rect x="430" y="62" width="370" height="28" rx="6" fill="#14233F" stroke="#22D3EE" stroke-width="2"/>
    <text x="445" y="82" fill="#22D3EE" font-weight="800">+63 days: attacks came two months after the fix</text>
    <text x="30" y="135" font-weight="800">2024</text>
    <rect x="418" y="117" width="12" height="28" rx="4" fill="#2A1420" stroke="#EF4444" stroke-width="2"/>
    <text x="445" y="137" fill="#F87171" font-weight="800">-1 day</text>
    <text x="30" y="190" font-weight="800">2025</text>
    <rect x="346" y="172" width="84" height="28" rx="6" fill="#2A1420" stroke="#EF4444" stroke-width="2"/>
    <text x="445" y="192" fill="#F87171" font-weight="800">-7 days (est.): attacks start before a fix exists</text>
  </g>
  <text x="30" y="235" font-size="13" fill="#94A3B8">Average time-to-exploit, Mandiant M-Trends 2026. Bars not to scale.</text>
</svg>
</div>

The average went from **+63 days in 2018** to **-1 day in 2024** and an estimated **-7 days in 2025**. On average, attacks now begin about a week *before* the fix even exists. Exploits were the most common way in for the sixth year running, at 32% of the 2025 cases where Mandiant could identify the entry point.[^mtrends] One caveat: this is an average, and zero-days pull it down. Plenty of bugs are still exploited after the patch ships, so patching fast still matters a lot.

What it means for you: "we'll patch when the vendor ships an update" is no longer a security plan on its own.

## Round 2: Bug hunting (the agent wins)

On the defending side, AI is now finding bugs that humans and their tools missed for decades.

- **Anthropic's Claude Mythos Preview** (Project Glasswing, April 2026) found a **27-year-old OpenBSD bug** that let an attacker remotely crash any machine running it, and a **16-year-old FFmpeg bug** in a line of code that automated tests had hit five million times without catching it. Anthropic is keeping the model restricted to defenders such as AWS, Apple, Google, Microsoft, CrowdStrike and the Linux Foundation, because the same skills could help attackers.[^glasswing]
- **Claude Opus 4.6** found and validated more than **500 high-severity vulnerabilities** in open-source software in February 2026, with no special harness. Security researchers checked the findings before they were reported.[^zerodays]
- **Google DeepMind's CodeMender** agent upstreamed **72 security fixes** to open-source projects, some as large as 4.5 million lines of code. Every patch was reviewed by a human before it was submitted.[^codemender]
- In **DARPA's AI Cyber Challenge** final, AI systems found **86%** of the planted vulnerabilities, patched most of them in about 45 minutes on average, and found 18 real bugs nobody had planted.[^aixcc]

<div class="stills">
  <img src="/assets/blog/ai-security-risk/bug-hunting.jpg" alt="Reel slide: Round 2, bug hunting. 27 years one bug hid from us." loading="lazy">
  <img src="/assets/blog/ai-security-risk/verdict.jpg" alt="Reel slide: the verdict, hype versus reality" loading="lazy">
</div>

## Round 3: Writing safe code (the agent loses)

Here's the twist. If AI is so good at *finding* bugs, you might expect AI-*written* code to be safe. It isn't.

- Veracode tested code from current models across many security-relevant tasks. About **45% of AI code-generation tasks introduced a risky vulnerability**, and the average security pass rate (56% in July 2026) has barely moved in two years, even though the code compiles almost every time.[^veracode][^veracode-spring] Some weak spots are very wide: models passed only about 15% of cross-site scripting tasks and 13% of log-injection tasks.[^veracode-spring]
- Apiiro looked at tens of thousands of repositories in Fortune 50 companies. Developers using AI wrote **3 to 4 times more code** but produced **10 times more security findings**, with **322% more privilege-escalation paths** and nearly **twice as many exposed cloud keys**, even as syntax errors fell 76%.[^apiiro]
- In a Stanford study, people with an AI assistant wrote **less secure code** but were **more likely to believe it was secure**.[^stanford]

So "just let the AI write it" doesn't win the safe-code round.

## The verdict

| | The hype | The reality |
|---|---|---|
| Coding by hand | A security risk | Fine, if it's checked |
| Coding with AI | Safe by default | Needs the same checks, or more |
| Reviewing only by hand | Enough | Too slow against AI-speed attacks |

The UK's National Cyber Security Centre reached a similar view in its 2026 Annual Review: AI has mostly *exposed* weaknesses that were already there rather than created new ones. The fix is the basics, done consistently: patching, security by design and paying down technical debt.[^ncsc] In other words, the human and the agent are not rivals. You need both on the same side.

## Your game plan

<div class="diagram" role="img" aria-label="A secure pipeline: AI security review on every pull request, block secrets before push, least privilege for AI agents, a human signs off the merge, patch internet-facing systems within 48 hours">
<svg viewBox="0 0 860 200" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect x="0" y="0" width="860" height="200" rx="14" fill="#0B1024"/>
  <g font-size="14" fill="#E2E8F0" text-anchor="middle">
    <rect x="20" y="40" width="150" height="90" rx="12" fill="#14233F" stroke="#22D3EE" stroke-width="2"/>
    <text x="95" y="75" font-weight="800" fill="#22D3EE">Block secrets</text><text x="95" y="100">before push</text>
    <rect x="190" y="40" width="150" height="90" rx="12" fill="#14233F" stroke="#22D3EE" stroke-width="2"/>
    <text x="265" y="75" font-weight="800" fill="#22D3EE">AI security</text><text x="265" y="100">review on the PR</text>
    <rect x="360" y="40" width="150" height="90" rx="12" fill="#1A2A1F" stroke="#34D399" stroke-width="2"/>
    <text x="435" y="75" font-weight="800" fill="#34D399">A human</text><text x="435" y="100">signs the merge</text>
    <rect x="530" y="40" width="150" height="90" rx="12" fill="#2A1420" stroke="#F59E0B" stroke-width="2"/>
    <text x="605" y="75" font-weight="800" fill="#F59E0B">Patch exposed</text><text x="605" y="100">systems in 48h</text>
    <rect x="700" y="40" width="140" height="90" rx="12" fill="#1F2937" stroke="#94A3B8" stroke-width="2"/>
    <text x="770" y="75" font-weight="800" fill="#CBD5E1">Agents get</text><text x="770" y="100">least privilege</text>
  </g>
  <g stroke="#E2E8F0" stroke-width="2"><line x1="170" y1="85" x2="190" y2="85"/><line x1="340" y1="85" x2="360" y2="85"/><line x1="510" y1="85" x2="530" y2="85"/></g>
  <text x="20" y="170" font-size="13" fill="#94A3B8">Code moves left to right. The agent rule applies everywhere an AI tool can act on your behalf.</text>
</svg>
</div>

1. **AI security review on every pull request, AI-written code included.** Attackers are working at machine speed, so your reviewers need machine help. Treat code your AI wrote exactly like code from a new contractor.
2. **Block secrets before they're pushed.** AI-assisted developers exposed cloud keys about twice as often in Apiiro's data.[^apiiro] GitHub's push protection blocks pushes that contain credentials or tokens before they reach the repository.[^push]
3. **Patch internet-facing systems within 48 hours.** If attacks can start before a fix exists, the days after it ships matter even more. Prioritise anything exposed to the internet.[^mtrends]
4. **Give AI agents least privilege.** OWASP lists "excessive agency" as a top risk for LLM apps: give agents only the tools and permissions they strictly need, prefer read-only scopes, and require a person to approve high-impact actions.[^owasp]
5. **A human signs off every merge.** AI finds and fixes faster, but even DeepMind has a human review every CodeMender patch before it ships.[^codemender] Someone still has to own the outcome.

**Write it any way. Defend it with AI.** If this helped, share it with a friend who still reviews every pull request by hand.

## References

[^gtig]: Cointelegraph, "Google Says Hackers Use AI Agents to Find and Exploit Software Flaws" (on Google Threat Intelligence Group's November 2026 report). <https://cointelegraph.com/news/google-ai-agents-automated-cyberattacks-software-flaws>
[^mtrends]: Help Net Security, "Attackers are handing off access in 22 seconds, Mandiant finds" (M-Trends 2026), March 24, 2026. <https://www.helpnetsecurity.com/2026/03/24/mandiant-m-trends-2026/>
[^glasswing]: Anthropic, "Project Glasswing", April 7, 2026. <https://www.anthropic.com/glasswing>
[^zerodays]: Anthropic Frontier Red Team, research on Claude Opus 4.6 finding 500+ high-severity open-source vulnerabilities, February 5, 2026. <https://www.anthropic.com/research/zero-days>
[^codemender]: Google DeepMind, "Introducing CodeMender: an AI agent for code security", October 6, 2025. <https://deepmind.google/discover/blog/introducing-codemender-an-ai-agent-for-code-security/>
[^aixcc]: DARPA, AI Cyber Challenge final competition results, August 2025. <https://darpa.mil/news/2025/aixcc-results>
[^veracode]: Veracode, "2026 GenAI Code Security Report: AI Is Writing More of Your Code but Security Hasn't Caught Up", July 28, 2026. <https://www.veracode.com/blog/2026-genai-code-security-report-ai-risk>
[^veracode-spring]: Veracode, "Spring 2026 GenAI Code Security Update: Despite Claims, AI Models Are Still Failing Security", March 24, 2026. <https://veracode.com/blog/spring-2026-genai-code-security>
[^apiiro]: The Register, on Apiiro's analysis of AI coding assistants in Fortune 50 repositories, September 5, 2025. <https://www.theregister.com/2025/09/05/ai_code_assistants_security_problems/>
[^stanford]: Neil Perry, Megha Srivastava, Deepak Kumar and Dan Boneh, "Do Users Write More Insecure Code with AI Assistants?", arXiv:2211.03622. <https://arxiv.org/abs/2211.03622>
[^ncsc]: techUK summary of the NCSC Annual Review 2026, "AI didn't create the weaknesses, it's revealed them", November 6, 2026. <https://wired-gov.net/wg/news.nsf/articles/AI+didnt+create+the+weaknesses+its+revealed+them++now+we+need+to+fix+the+fundamentals+06112026111500?open=>
[^push]: GitHub Docs, "About push protection". <https://docs.github.com/en/code-security/concepts/secret-security/about-push-protection>
[^owasp]: OWASP GenAI Security Project, "LLM06:2025 Excessive Agency". <https://genai.owasp.org/llmrisk/llm062025-excessive-agency/>
