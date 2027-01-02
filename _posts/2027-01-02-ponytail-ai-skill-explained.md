---
layout: post
title: "Ponytail explained: the AI skill that makes your coding agent write less code"
description: "One developer logged 1,686 AI coding sessions and only two skills stayed in daily use. Ponytail was one. What the 217K-star 'lazy senior dev' skill does, how it decides, its commands, where it fits by project size, and its limits, with every source cited. Part 1 of our AI skills series."
tags: [AI coding, Claude Code, AI skills]
reel_slug: ponytail
---
Ask an AI coding agent for a date picker. Without help, it installs a library or builds a whole calendar by hand: **335 lines**. A senior developer would reuse the input component the project already has, set it to `type="date"`, and let the browser bring the calendar: **10 lines**.[^readme]

That is Ponytail's own example. Does it hold up in real use? In December 2026 a developer on DEV logged how they used AI coding skills across 1,686 sessions and five tools (Claude Code, Codex, Copilot CLI and two others). They had installed almost every popular `SKILL.md`. After 10.6 days only two public skills were still in daily use: Worktrunk and Ponytail.[^naresh]

The 335-versus-10 gap is the idea behind **Ponytail**, an open-source "lazy senior dev" skill for AI coding agents. It is the first part of our four-part series on AI skills. Parts 2 to 4 cover Matt Pocock's skills, Superpowers and AWS AI-DLC. This post is the long version of our reel, with the source behind every number.

<div class="stills">
  <img src="/assets/blog/ponytail/hook.jpg" alt="Reel slide: same date picker, 335 lines vs 10. An AI agent with a pile of code pages next to a calm senior dev with a ponytail holding a 10 lines card." loading="lazy">
  <img src="/assets/blog/ponytail/ladder.jpg" alt="Reel slide: the ladder. Do we need it at all, already in the repo, built into the platform, installed package, smallest code plus a test." loading="lazy">
  <img src="/assets/blog/ponytail/numbers.jpg" alt="Reel slide: does it work? 53% less code, 41% less time." loading="lazy">
</div>

## The short version

| Question | Answer |
|---|---|
| **What it is** | One prompt (a `SKILL.md`) that tells your agent to write the smallest change that fully solves the task, plus five commands for review, audit and ticket-to-PR work[^readme][^skill] |
| **Who made it** | Dietrich Gebert, MIT licence, repo `DietrichGebert/ponytail`[^readme] |
| **How popular** | 217,211 GitHub stars on 21 December 2026, six months after it was created on 12 June 2026[^api] |
| **Where it runs** | Claude Code, Codex, Copilot, Cursor, Gemini, OpenCode and others, about 20 agents in total[^readme] |
| **Best for** | Any project size, every coding day, and most of all new features and UI work where agents love to overbuild[^copes] |
| **Not for** | Docs and other writing, product decisions, and (in its strictest mode) specs you've already settled[^copes] |
| **The catch** | Its benchmarks are the author's own, on one model, and critics say it's "YAGNI in a prompt"[^eberhardt][^infoq] |

## What Ponytail is

The README sets the scene: "You know him. Long ponytail. Oval glasses. Has been at the company longer than the version control. You show him fifty lines; he looks at them, says nothing, and replaces them with one." Ponytail puts that person inside your AI agent.[^readme]

Technically it's small. The README says it plainly: "Ponytail is one prompt", the file `skills/ponytail/SKILL.md`, with a compact `AGENTS.md` version for agents that read a rules file. "Everything else in this repo loads that prompt into different agents."[^readme] The core skill is about 600 words long.[^skill]

## How it thinks: the ladder

Before writing anything, the skill reads the task and the code it touches. It lists every place the change must reach (callers, tests, fixtures, config) and what it could break for users. Then it takes **the first option that fully works**:[^skill]

<div class="diagram" role="img" aria-label="The Ponytail ladder. Before writing code, stop at the first rung that holds: 1 does it need to exist, 2 already in this codebase, 3 standard library or platform feature, 4 an installed dependency, 5 can it be one clear line, 6 only then the minimum code that works, plus a small test if it has logic.">
<svg viewBox="0 0 860 380" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect x="0" y="0" width="860" height="380" rx="14" fill="#0D0B24"/>
  <text x="430" y="38" text-anchor="middle" font-size="18" font-weight="800" fill="#E2E8F0">Stop at the first rung that fully works</text>
  <line x1="90" y1="60" x2="90" y2="360" stroke="#E2E8F0" stroke-width="5" opacity="0.6"/>
  <line x1="150" y1="60" x2="150" y2="360" stroke="#E2E8F0" stroke-width="5" opacity="0.6"/>
  <g font-size="16">
    <rect x="90" y="72" width="60" height="10" rx="4" fill="#C084FC"/><rect x="180" y="58" width="650" height="40" rx="10" fill="#1A1540" stroke="#C084FC" stroke-width="2"/>
    <text x="196" y="84" fill="#E2E8F0"><tspan font-weight="800" fill="#C084FC">1. Does it need to exist?</tspan>  Skip features nobody asked for, and say so in one line</text>
    <rect x="90" y="122" width="60" height="10" rx="4" fill="#C084FC"/><rect x="180" y="108" width="650" height="40" rx="10" fill="#1A1540" stroke="#C084FC" stroke-width="2"/>
    <text x="196" y="134" fill="#E2E8F0"><tspan font-weight="800" fill="#C084FC">2. Already in this codebase?</tspan>  Reuse the helper, component or pattern</text>
    <rect x="90" y="172" width="60" height="10" rx="4" fill="#C084FC"/><rect x="180" y="158" width="650" height="40" rx="10" fill="#1A1540" stroke="#C084FC" stroke-width="2"/>
    <text x="196" y="184" fill="#E2E8F0"><tspan font-weight="800" fill="#C084FC">3. Standard library or platform?</tspan>  e.g. the browser's own date picker</text>
    <rect x="90" y="222" width="60" height="10" rx="4" fill="#C084FC"/><rect x="180" y="208" width="650" height="40" rx="10" fill="#1A1540" stroke="#C084FC" stroke-width="2"/>
    <text x="196" y="234" fill="#E2E8F0"><tspan font-weight="800" fill="#C084FC">4. An installed dependency?</tspan>  Never add a new one for a few lines</text>
    <rect x="90" y="272" width="60" height="10" rx="4" fill="#C084FC"/><rect x="180" y="258" width="650" height="40" rx="10" fill="#1A1540" stroke="#C084FC" stroke-width="2"/>
    <text x="196" y="284" fill="#E2E8F0"><tspan font-weight="800" fill="#C084FC">5. One line a reader gets at a glance?</tspan>  Then one line</text>
    <rect x="90" y="322" width="60" height="10" rx="4" fill="#4ADE80"/><rect x="180" y="308" width="650" height="40" rx="10" fill="#10261A" stroke="#4ADE80" stroke-width="2"/>
    <text x="196" y="334" fill="#E2E8F0"><tspan font-weight="800" fill="#4ADE80">6. Only then: the minimum code</tspan>  plus one small test if it has logic</text>
  </g>
</svg>
</div>

The skill file lists six rungs; the README's picture splits "standard library" and "native platform feature" into two, so you'll also see it described as seven.[^skill][^readme]

Two rules keep "lazy" from turning into "careless":

- **Never cut:** validation at trust boundaries, error handling that prevents data loss, security, accessibility, or anything the user asked for.[^skill]
- **Lazy code without its check is unfinished:** new logic with a branch, a loop, a parser, money or security leaves one small test behind. Known shortcuts get a `shortcut: <the limit>, <when to upgrade>` comment, and every reply ends with what was skipped or not checked.[^skill]

## The toolkit: Ponytail's sub-skills

The always-on mode is only half of it. The repo ships seven skills, and the commands are where a team gets the most value.[^readme]

<div class="stills">
  <img src="/assets/blog/ponytail/toolkit.jpg" alt="Reel slide: the toolkit. /ponytail lite, full, ultra; /ponytail-review; /ponytail-audit; /ponytail-task-to-pr; /ponytail-debt." loading="lazy">
</div>

| Command | What it does | When to reach for it |
|---|---|---|
| `/ponytail` with lite, full, ultra or off | Sets the intensity. **lite** builds what you asked and names the smaller option; **full** (default) applies the ladder; **ultra** also pushes back on parts of the request the need doesn't justify[^skill] | lite on a team new to it; ultra only while the spec is still open |
| `/ponytail-review` | Reviews your diff "like the senior dev who gets paged when it breaks": it reads the code the change touches, not just the diff, and checks bugs, security, real load, missing tests, speed and what to cut. Each finding says what goes wrong, the fix, and what happens if you skip it[^readme] | Before every PR |
| `/ponytail-audit` | The same checks on the whole repo: maps entry points and data flow first, then ranks what to fix first[^readme] | Taking over a codebase, or once a sprint |
| `/ponytail-task-to-pr` | Takes a ticket, issue or plain text, restates the plan and waits for your go, then works in its own worktree and branch, writes code and tests, and opens a PR. Fresh reviewers comment in rounds (up to 10) until one finds nothing. **It never merges**[^readme] | Well-scoped tickets you'd hand to a junior |
| `/ponytail-debt` | Collects the `shortcut:` comments into a ledger, "so 'later' doesn't become 'never'"[^readme] | Sprint planning |
| `/ponytail-gain` and `/ponytail-help` | Show the benchmark scoreboard, and a quick reference[^readme] | Convincing your team |

In Claude Code it also adds a **band** above the prompt with the task's cost, tokens, agent time, how often it reused existing code, and whether tests passed after the last change.[^readme]

## Does it work? The numbers, and who measured them

The author's latest benchmark (7 October 2026) ran Claude Code with Opus 5.5 on **39 tasks, 5 runs each, 585 sessions**, comparing no skill, the old Ponytail 4.13 and Ponytail 5. Every session ran in a fresh folder with `CLAUDE.md` loading and auto memory switched off.[^bench]

| Measure (Ponytail 5 vs no skill) | Result |
|---|---|
| Lines of code | **-53%** |
| Time | **-41%** |
| Cost | **-26%** |
| Output tokens | **-45%** |
| Risky logic shipped with a test | **98%** vs 68% |
| Injected bugs caught by the agent's own tests | 66% vs 46% |
| Six security tasks (SQL injection, path traversal, forged tokens, rate limiting, bad CSV rows, caching) | 30 of 30 runs passed in all three arms |

Sources: the README and the benchmark write-up.[^readme][^bench] Note the last row carefully: the author writes that less code "did not cost correctness or safety. It did not add any either: the three arms are level."[^bench]

## The catch

Ponytail has had real criticism, and it's worth knowing before you roll it out.

- **"It's YAGNI in a prompt."** In June 2026, Scott Logic CTO Colin Eberhardt found the skill was "little more than a brief Skill (i.e. markdown file) of around 100 lines", and that the original benchmark counted every line in chatty multi-option baseline answers. A seven-word prompt, "Follow YAGNI principles, and one-liner solutions", beat it on that early test.[^eberhardt][^infoq]
- **The author fixed the benchmark,** to his credit. InfoQ reported that the original 80 to 94% code-reduction figure was "a per-task ceiling misreported as an average", and the benchmark was rebuilt as agentic runs on a real FastAPI and React repo. Eberhardt said: "I am really happy that they responded positively to the criticism."[^infoq]
- **It's still self-measured, on one model.** Flavio Copes notes the benchmarks ran in Claude Code on a single model, so results may not transfer to your agent.[^copes]
- **Design systems are untested.** A DEV Community post points out that the benchmark repo had no component library, so whether Ponytail picks your shadcn `DatePicker` over a native `<input type="date">` is not measured.[^desai] The current skill does say "a house component beats a native widget", which is the right rule, but test it in your repo.[^skill]
- **Fake copies exist.** The README warns: install only from `DietrichGebert/ponytail` on GitHub or `@dietrichgebert/ponytail` on npm; "It never ships `.exe` or `.dll` files; a copy that does is not mine."[^readme] Our [SkillSpector post](/blog/2026/12/scan-ai-agent-skills-skillspector/) shows how to scan any skill before you install it.

<div class="stills">
  <img src="/assets/blog/ponytail/catch.jpg" alt="Reel slide: the catch. Pros: half the code, keeps safety checks, works in 20 agents. Cons: self-run benchmarks, basically YAGNI, fake copies exist." loading="lazy">
</div>

## Where it fits: project type and size

Ponytail is a **coding habit**, not a project process. It decides *how much code* each change gets. It doesn't plan a quarter's work, write specs or run a team. That's why it works at any project size, and why on big projects it pairs with a planning skill instead of replacing one.

<div class="diagram" role="img" aria-label="Which AI skill for which project size. Ponytail runs on every coding task, from a one-week project to a multi-month one. Planning skills cover the longer work: Superpowers for a build of about a month, AWS AI-DLC for multi-month, large-scale projects. Matt Pocock's skills cover day-to-day engineering habits.">
<svg viewBox="0 0 860 260" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect x="0" y="0" width="860" height="260" rx="14" fill="#0D0B24"/>
  <g font-size="15" font-weight="800" fill="#E2E8F0" text-anchor="middle">
    <rect x="30" y="24" width="250" height="44" rx="10" fill="#1A1540" stroke="#ffffff44"/><text x="155" y="52">1 week</text>
    <rect x="305" y="24" width="250" height="44" rx="10" fill="#1A1540" stroke="#ffffff44"/><text x="430" y="52">~1 month</text>
    <rect x="580" y="24" width="250" height="44" rx="10" fill="#1A1540" stroke="#ffffff44"/><text x="705" y="52">Multi-month, large scale</text>
  </g>
  <rect x="30" y="88" width="800" height="36" rx="18" fill="#4ADE80"/>
  <text x="46" y="112" font-size="15" font-weight="800" fill="#0D0B24">Ponytail: every coding task (how much code each change gets)</text>
  <rect x="30" y="136" width="800" height="36" rx="18" fill="#22D3EE"/>
  <text x="46" y="160" font-size="15" font-weight="800" fill="#0D0B24">Matt Pocock's skills: day-to-day engineering habits (part 2)</text>
  <rect x="305" y="184" width="250" height="36" rx="18" fill="#C084FC"/>
  <text x="321" y="208" font-size="15" font-weight="800" fill="#0D0B24">Superpowers (part 3)</text>
  <rect x="580" y="184" width="250" height="36" rx="18" fill="#F59E0B"/>
  <text x="596" y="208" font-size="15" font-weight="800" fill="#0D0B24">AWS AI-DLC (part 4)</text>
  <text x="430" y="246" text-anchor="middle" font-size="13" fill="#E2E8F0" opacity="0.7">Planning skills cover the longer work; Ponytail runs underneath all of them</text>
</svg>
</div>

| Project | Ponytail fit | How to run it |
|---|---|---|
| Side project or prototype (days) | Strong. Agents overbuild most when the scope is loose | `full`, plus `/ponytail-review` before you ship |
| New feature in an existing app (weeks) | Strongest. Reusing what's already in the repo is where it shines, and the biggest wins were on UI pieces like date and colour pickers[^copes] | `full`; `/ponytail-task-to-pr` for well-scoped tickets |
| A ~1-month build | Good as the coding layer under a plan-and-test workflow | Pair it with a planning skill such as Superpowers (part 3) |
| Multi-month, large-scale program | Useful for every change and for `/ponytail-audit`, but it is not a delivery method | Pair it with a lifecycle method such as AWS AI-DLC (part 4) |
| Backend CRUD in a tidy codebase | Small gain: in the June benchmark these landed at about the same size with or without it[^copes] | `lite`, or just `/ponytail-review` |
| Docs, READMEs, product decisions | Poor fit: "built for code", and it can't tell whether an abstraction is a promised public API[^copes] | Use a writing skill, and a human for product calls |

## Tips from people who use it daily

The developer who logged 1,686 sessions kept Ponytail but noted three things to watch:[^naresh]

- **It's always loaded.** In their setup the skill is about 874 tokens, roughly 18% of the startup prompt.
- **It cuts hard while you brainstorm.** They switch to `/ponytail lite` for open-ended prototyping.
- **Vague prompts get minimal code.** If you need audit logs or multi-tenancy, say so in the prompt, or it won't build them.

They also make a point worth repeating: just telling a model to "write concise code" doesn't do the same job, because Ponytail has the agent check callers and reuse existing code while keeping validation and security checks.[^naresh] In the author's benchmark Ponytail 5 was cheaper than no skill on 30 of 38 tasks, so it was not cheaper on the other 8.[^bench]

## How to try it safely

1. **Install from the official source only.** In Claude Code: `/plugin marketplace add DietrichGebert/ponytail`, then `/plugin install ponytail@ponytail`. For other agents, copy `AGENTS.md` into your project or follow the repo's `INSTALL.md`.[^readme]
2. **Scan it first.** Run a skill scanner over any skill you install; see our [SkillSpector post](/blog/2026/12/scan-ai-agent-skills-skillspector/).
3. **Start on `lite`** for a week so your team sees the smaller option named rather than forced. Move to `full` once people trust it.[^skill]
4. **Use `/ponytail-review` on every PR**, and keep a human signing off every merge; `/ponytail-task-to-pr` never merges by design.[^readme]
5. **Measure it in your own repo.** The benchmarks are the author's own; compare a few real tickets with and without it.[^copes]

If you want to build or vet your own skills, our open [ai-skills workspace](https://github.com/shipwithai-studio/ai-skills) has templates, patterns and a safety checklist. For the bigger picture on setting up a coding agent (rulebooks, memory, skills, Projects), see [Onboard your AI coding agent](/blog/2026/12/onboard-your-ai-coding-agent/).

## Pros and cons at a glance

| Pros | Cons |
|---|---|
| About half the code, lower cost and time in the author's tests[^bench] | Self-run benchmarks on one model[^copes] |
| Keeps validation, security, error handling and accessibility by rule[^skill] | The core idea is YAGNI, which a short prompt partly matches[^eberhardt] |
| More risky logic ships with a test (98% vs 68%)[^readme] | `ultra` can push back on decisions you already made[^copes] |
| Free, MIT, about 20 agents, one readable prompt[^readme] | Fake copies exist; behaviour with design systems is unmeasured[^readme][^desai] |

---

*Part 1 of 4 in our AI skills series. Next: Matt Pocock's skills, then Superpowers, then [AWS AI-DLC](/blog/2026/12/aws-ai-dlc-explained/).*

[^readme]: Dietrich Gebert, "Ponytail" README (v5.4), GitHub, read 20 December 2026. <https://github.com/DietrichGebert/ponytail>
[^skill]: Dietrich Gebert, `skills/ponytail/SKILL.md`, GitHub, read 20 December 2026. <https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md>
[^naresh]: Naresh, "The Two AI Coding Skills That Survived 1,686 Sessions: Worktrunk and Ponytail", DEV Community, 13 December 2026. <https://dev.to/nareshh74/the-two-ai-coding-skills-that-survived-1686-sessions-worktrunk-and-ponytail-1d7>
[^api]: GitHub REST API, repository `DietrichGebert/ponytail` (stargazers_count 217,211, created_at 2026-06-12), read 21 December 2026. <https://github.com/DietrichGebert/ponytail>
[^bench]: Dietrich Gebert, "Agentic benchmark" results, 7 October 2026. <https://github.com/DietrichGebert/ponytail/blob/main/benchmarks/results/2026-10-07-agentic.md>
[^eberhardt]: Colin Eberhardt, "Ponytail? YAGNI!", Scott Logic blog, 16 June 2026. <https://blog.scottlogic.com/2026/06/16/ponytail-yagni-and-the-problem-with-prompt-benchmarks.html>
[^infoq]: Steef-Jan Wiggers, "Ponytail Agent Skill Corrects its Own Benchmark after Contributor Challenge", InfoQ, 5 August 2026. <https://infoq.com/news/2026/08/ponytail-agent-skill-benchmark>
[^copes]: Flavio Copes, "A deep dive into Ponytail", 26 August 2026, updated 14 December 2026. <https://flaviocopes.com/ponytail.md>
[^desai]: Yash Desai, "Ponytail: The AI Coding Skill Taking GitHub by Storm — And the One Question Nobody's Answered Yet", DEV Community, June 2026. <https://dev.to/yashddesai/ponytail-the-ai-coding-skill-taking-github-by-storm-and-the-one-question-nobodys-answered-yet-46mc>
