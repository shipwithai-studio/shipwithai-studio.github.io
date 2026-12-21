---
layout: post
title: "Matt Pocock's AI skills: the AI that grills you before it codes"
description: "Matt Pocock's free skill pack has almost 350,000 GitHub stars, and its most-installed skill writes no code: it makes your AI interview you first. What the skills are, the sub-skills that matter, which projects they fit, and the honest pros and cons, with a source for every fact."
tags: [AI skills, Claude Code, AI coding]
reel_slug: matt-pocock-skills
---
An AI coding skill installed **1,668,167 times** on skills.sh (as of December 6, 2026) writes no code at all.[^linkly] It's called `/grill-me`, and it makes your agent slower on purpose: before building anything, the agent **interviews you**.

It comes from [Matt Pocock's skills](https://github.com/mattpocock/skills), a free, MIT-licensed pack that the author describes as "my agent skills that I use every day to do real engineering - not vibe coding".[^readme] This is part 2 of our four-part **AI skills** series (Ponytail, Matt Pocock, Superpowers, AWS AI-DLC). It's the long version of our reel, with the source behind every number.

<div class="stills">
  <img src="/assets/blog/matt-pocock-ai-skills/hook.jpg" alt="Reel slide: 1.6M installs. Zero code. It grills YOU. An AI agent questions a developer under a swinging lamp." loading="lazy">
  <img src="/assets/blog/matt-pocock-ai-skills/failures.jpg" alt="Reel slide: 4 ways AI fails. Builds the wrong thing, way too wordy, code doesn't work, ball of mud." loading="lazy">
  <img src="/assets/blog/matt-pocock-ai-skills/which-skill.jpg" alt="Reel slide: which skill when. Every day: Ponytail. Real codebase: Matt Pocock. 1-month build: Superpowers. Multi-month: AWS AI-DLC." loading="lazy">
</div>

## The short answer

- **What it is:** 27 small skills (in the plugin) that teach your agent engineering habits: get interviewed first, agree on shared words, prove code works with tests, and keep the design clean.[^review]
- **Where it works:** Claude Code, Codex, GitHub Copilot (CLI and VS Code), Gemini CLI, and through `npx skills` in Cursor, Windsurf, OpenCode and others.[^readme]
- **Best for:** real codebases you'll keep changing for months or years, from a bug fix to a multi-week feature. You stay in control of each step.
- **Not for:** people who want one method that runs a whole project by itself. For a planned build of about a month, look at Superpowers. For multi-month enterprise programs, look at AWS AI-DLC.

## Who is Matt Pocock?

Matt Pocock started out as a voice teacher at drama schools, taught himself JavaScript to build a singing-practice tool, and later built Total TypeScript, which has made more than $2.5 million in sales. He now runs AI Hero, which teaches developers to build with AI.[^pragmatic]

His skills repository was created on **February 3, 2026**[^gitranks] and grew fast: about **74,500 stars** by mid-May 2026,[^bara] **340,570** by December 6,[^linkly] and **349,585** by December 17, 2026, which made it the 11th most-starred repository on all of GitHub.[^gitranks]

## Why the skills exist: four ways AI agents fail

The README is built around four failure modes, each with a quote from a classic software book and a skill that fixes it.[^readme]

<div class="diagram" role="img" aria-label="Four ways AI agents fail and the skill that fixes each: builds the wrong thing, fixed by grill-me; way too wordy, fixed by grill-with-docs; code doesn't work, fixed by tdd and diagnosing-bugs; ball of mud, fixed by improve-codebase-architecture.">
<svg viewBox="0 0 860 330" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect x="0" y="0" width="860" height="330" rx="14" fill="#0B1024"/>
  <text x="30" y="38" font-size="16" font-weight="800" fill="#F87171">The failure</text>
  <text x="500" y="38" font-size="16" font-weight="800" fill="#34D399">The skill that fixes it</text>
  <g font-size="15" font-weight="700">
    <rect x="30" y="55" width="360" height="54" rx="10" fill="#2A1420" stroke="#EF4444" stroke-width="2"/>
    <text x="50" y="88" fill="#FECACA">1. It built the wrong thing</text>
    <rect x="500" y="55" width="330" height="54" rx="10" fill="#14233F" stroke="#38BDF8" stroke-width="2"/>
    <text x="520" y="88" fill="#BAE6FD">/grill-me · /grill-with-docs</text>
    <rect x="30" y="122" width="360" height="54" rx="10" fill="#2A1420" stroke="#EF4444" stroke-width="2"/>
    <text x="50" y="155" fill="#FECACA">2. It's way too wordy</text>
    <rect x="500" y="122" width="330" height="54" rx="10" fill="#14233F" stroke="#38BDF8" stroke-width="2"/>
    <text x="520" y="155" fill="#BAE6FD">Shared glossary (grill-with-docs)</text>
    <rect x="30" y="189" width="360" height="54" rx="10" fill="#2A1420" stroke="#EF4444" stroke-width="2"/>
    <text x="50" y="222" fill="#FECACA">3. The code doesn't work</text>
    <rect x="500" y="189" width="330" height="54" rx="10" fill="#14233F" stroke="#38BDF8" stroke-width="2"/>
    <text x="520" y="222" fill="#BAE6FD">/tdd · /diagnosing-bugs</text>
    <rect x="30" y="256" width="360" height="54" rx="10" fill="#2A1420" stroke="#EF4444" stroke-width="2"/>
    <text x="50" y="289" fill="#FECACA">4. We built a ball of mud</text>
    <rect x="500" y="256" width="330" height="54" rx="10" fill="#14233F" stroke="#38BDF8" stroke-width="2"/>
    <text x="520" y="289" fill="#BAE6FD">/improve-codebase-architecture</text>
  </g>
  <g stroke="#FB923C" stroke-width="3" fill="#FB923C">
    <line x1="400" y1="82" x2="485" y2="82"/><path d="M485,75 L497,82 L485,89 Z"/>
    <line x1="400" y1="149" x2="485" y2="149"/><path d="M485,142 L497,149 L485,156 Z"/>
    <line x1="400" y1="216" x2="485" y2="216"/><path d="M485,209 L497,216 L485,223 Z"/>
    <line x1="400" y1="283" x2="485" y2="283"/><path d="M485,276 L497,283 L485,290 Z"/>
  </g>
</svg>
</div>

### 1. "The agent didn't do what I want": the grill

Misalignment is the most common failure in software, with or without AI: you think the developer understood you, then you see what they built.[^readme] The fix is a **grilling session**. `/grill-me` is tiny. It just hands off to a reusable `grilling` skill that interviews you "relentlessly about a plan, decision, or idea until every branch of the design tree is resolved", one question at a time.[^readme][^grillme]

These sessions are not quick. Marc Bara, writing about why the repo went viral, describes grilling sessions that often run about **45 minutes**, some with over 50 questions. His summary: "They do not make the agent smarter. They make it slower in exactly the places where slowing down matters."[^bara]

A common gotcha: installing `grill-me` on its own does nothing useful, because it needs the `grilling` skill as well. Install the whole pack.[^review]

### 2. "The agent is way too verbose": a shared glossary

Agents get dropped into a project and guess at its jargon, "so they use 20 words where 1 will do".[^readme] `/grill-with-docs` runs the same interview but also writes a `GLOSSARY.md` of your project's terms and records hard decisions as ADRs (architecture decision records). Matt's own before and after, from his course video manager:[^readme]

| Before | After |
|---|---|
| "There's a problem when a lesson inside a section of a course is made 'real' (i.e. given a spot in the file system)" | "There's a problem with the materialization cascade" |

He calls this "the single coolest technique in this repo". The README lists side effects too: names in the code become consistent, the codebase is easier for the agent to navigate, and the agent spends fewer tokens thinking.[^readme]

### 3. "The code doesn't work": feedback loops

If you and the agent agree on what to build and it still writes broken code, the README points at missing feedback: static types, browser access and automated tests.[^readme] The `/tdd` skill runs a **red, green** loop: write one failing test, write just enough code to pass it, then take the next thin "vertical slice". It also says to agree the *seams* (the public interfaces where tests go) with you before writing any test, and it bans tests that just repeat the code's own logic.[^tdd] For hard bugs, `/diagnosing-bugs` gates debugging into phases: reproduce, minimise, hypothesise, instrument, fix, regression-test.[^readme]

A nuance worth knowing: on The Pragmatic Engineer, Matt said he has mixed feelings about TDD with agents. It helps humans with short working memories, but agents hold more context, so he now mainly asks agents to **prove** their code works, with or without TDD.[^pragmatic]

### 4. "We built a ball of mud": design every day

Agents speed up coding, so they also speed up software entropy.[^readme] `/improve-codebase-architecture` scans your code (weighting the parts that changed most recently), finds "shallow" modules whose interface is nearly as complex as their insides, and shows the candidates as a visual HTML report with before and after diagrams. You pick one, and it grills you through the fix.[^arch] Matt recommends running it "once every few days", and he's honest about its limits: "It is a survey, not a rescue."[^readme]

## The sub-skills that matter most

The skills split into two kinds. **User-invoked** skills only run when you type them, and they orchestrate a workflow. **Model-invoked** skills hold reusable discipline, and the agent can pick them up by itself when a task fits.[^readme]

| Skill | Type | What it does | Use it when |
|---|---|---|---|
| `/setup-matt-pocock-skills` | You type it | Asks which issue tracker you use (GitHub, GitLab, local files), your triage labels and where docs go | Once per repo, first |
| `/grill-me` | You type it | Interviews you one question at a time | Any plan, code or not |
| `/grill-with-docs` | You type it | Grilling plus `GLOSSARY.md` and ADRs | Every change in a real codebase |
| `/to-spec` | You type it | Turns the conversation into a spec on your tracker | After the grill |
| `/to-tickets` | You type it | Splits a spec into "tracer bullet" tickets with blocking links | Work bigger than one session |
| `/implement` | You type it | Builds tickets with `/tdd`, then runs `/code-review` | Building |
| `/implement-spec` | You type it | Works a whole spec on one branch, running parallel sub-agents on every ready ticket | Multi-ticket features |
| `/wayfinder` | You type it | Maps work "more than one agent session can hold" as decision tickets | Big, foggy efforts |
| `/handoff` | You type it | Compacts the chat into a document another agent can continue from | Long sessions |
| `tdd` | Agent can use it | Red, green, one vertical slice at a time | Features and bug fixes |
| `diagnosing-bugs` | Agent can use it | Phase-gated debugging loop | Hard bugs, slowdowns |
| `code-review` | Agent can use it | Two parallel reviewers: coding standards and "does it match the spec?" | Before merging |
| `prototype` | Agent can use it | Throwaway prototype to answer a design question | UI or logic you're unsure of |

Sources: the README's skill reference and the individual skill files.[^readme][^wayfinder][^tickets][^implspec]

## The workflow, end to end

Put together, the skills form a pipeline. Each step is one slash command, and you can stop, edit or skip any of them.

<div class="diagram" role="img" aria-label="The Matt Pocock skills workflow: grill-with-docs, then to-spec, then to-tickets, then implement with tdd, then code-review. For work too big for one session, wayfinder maps decisions first.">
<svg viewBox="0 0 860 260" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect x="0" y="0" width="860" height="260" rx="14" fill="#0B1024"/>
  <g font-size="14" fill="#E2E8F0" text-anchor="middle">
    <rect x="20" y="60" width="150" height="86" rx="12" fill="#2A1A10" stroke="#FB923C" stroke-width="2"/>
    <text x="95" y="96" font-weight="800" fill="#FB923C">/grill-with-docs</text><text x="95" y="120">interview + glossary</text>
    <rect x="190" y="60" width="150" height="86" rx="12" fill="#14233F" stroke="#38BDF8" stroke-width="2"/>
    <text x="265" y="96" font-weight="800" fill="#38BDF8">/to-spec</text><text x="265" y="120">spec on your tracker</text>
    <rect x="360" y="60" width="150" height="86" rx="12" fill="#14233F" stroke="#38BDF8" stroke-width="2"/>
    <text x="435" y="96" font-weight="800" fill="#38BDF8">/to-tickets</text><text x="435" y="120">thin vertical slices</text>
    <rect x="530" y="60" width="150" height="86" rx="12" fill="#1A2A1F" stroke="#34D399" stroke-width="2"/>
    <text x="605" y="96" font-weight="800" fill="#34D399">/implement</text><text x="605" y="120">red, green (tdd)</text>
    <rect x="700" y="60" width="140" height="86" rx="12" fill="#1F2937" stroke="#CBD5E1" stroke-width="2"/>
    <text x="770" y="96" font-weight="800" fill="#E2E8F0">/code-review</text><text x="770" y="120">standards + spec</text>
  </g>
  <g stroke="#E2E8F0" stroke-width="2"><line x1="170" y1="103" x2="190" y2="103"/><line x1="340" y1="103" x2="360" y2="103"/><line x1="510" y1="103" x2="530" y2="103"/><line x1="680" y1="103" x2="700" y2="103"/></g>
  <rect x="20" y="176" width="490" height="54" rx="12" fill="#1B1530" stroke="#A78BFA" stroke-width="2" stroke-dasharray="6 5"/>
  <text x="40" y="209" font-size="14" fill="#DDD6FE"><tspan font-weight="800">/wayfinder</tspan> first, when the work is too big for one session</text>
  <text x="530" y="209" font-size="13" fill="#94A3B8">Every few days: /improve-codebase-architecture</text>
</svg>
</div>

1. **Grill** with `/grill-with-docs` until every decision is made.
2. **Spec** with `/to-spec`, which writes up what you already agreed. It doesn't interview you again.[^readme]
3. **Tickets** with `/to-tickets`. Each ticket is a narrow slice through every layer (schema, API, UI, tests) that you can demo on its own, sized to fit one fresh context window. It asks you to check the granularity and the blocking links before publishing them.[^tickets]
4. **Build** with `/implement` (one ticket) or `/implement-spec` (a whole spec, with parallel sub-agents in their own worktrees, merged onto one integration branch).[^implspec]
5. **Review** with `/code-review`, which checks the diff against your coding standards and against the original spec, in two separate sub-agents.[^readme]

For something huge and unclear, `/wayfinder` comes first. It turns a loose idea into a "map" issue with child decision tickets, each sized to one roughly 100K-token agent session, and works through them one at a time. By default it only plans: "produce decisions, not deliverables".[^wayfinder]

## Where it fits: project type and scale

These skills fit best when **the codebase matters more than the demo**: an app or service you'll maintain for a long time, especially one that already exists, with an issue tracker and a team. A few rules of thumb:

| Situation | Fit | Why |
|---|---|---|
| Bug fix or small change in a real codebase | Strong | Grill briefly, `/tdd`, `/code-review` |
| Feature of a few days to a few weeks | Strong | The full grill, spec, tickets, implement, review pipeline |
| Large, unclear initiative | Good | `/wayfinder` plans it as decision tickets before anyone builds |
| Existing code that keeps getting harder to change | Strong | `/improve-codebase-architecture` plus the glossary |
| Non-code decisions (a plan, a launch, a course) | Good | `/grill-me` and `/to-questionnaire` work outside code[^readme] |
| Weekend prototype or throwaway script | Weak | The questions cost more than the code |
| "Build it all while I sleep" | Weak | The skills keep you in the loop on purpose |

Matt's own rule of thumb, from an interview with Latent Space: use grill-me when you can plan the whole thing in one session, and wayfinder when you "can feel the fog of war in front of you".[^latent]

The rest of the table is our judgement from how the skills are built (the setup asks for your issue tracker, and the tickets and wayfinder skills live on it), not a size limit the author sets.[^readme] One comparison article frames it in a useful way: grill-me controls **decision ambiguity**, Superpowers controls **process variance**. Small work with open questions suits the grill. Larger work with settled decisions and many handoffs suits Superpowers. A typo needs neither.[^vs] The two overlap in planning, so that article suggests one interview layer, not both.[^vs]

### Across our AI skills series

| Pick | Best for |
|---|---|
| **Ponytail** (part 1) | Any project size, every day |
| **Matt Pocock's skills** (part 2) | Real codebases: daily engineering habits, from bug fixes to multi-week features |
| **Superpowers** (part 3) | A planned build of about a month |
| **AWS AI-DLC** (part 4) | Multi-month, large-scale, team or enterprise work |

## Pros and cons

AI Hero, Matt's own company, collects reviews of the pack. Its page shows 13 quotes from October 13 to December 3, 2026: 5 positive, 6 mixed and 2 critical. Since AI Hero picks the quotes, treat it as a sample, not a survey.[^reviews] Grill-me is the skill reviewers praise most often ("grill-me was the most useful"), and the complaints are about size and cost: "quite a few of Matt Pocock's skills are overkill", and one tester found "/tdd was about 4x the cost for the same result" in their small test.[^reviews]

**Pros**

- **You stay in control.** Most orchestration skills only run when you type them, and Matt's pitch is the opposite of frameworks like GSD, BMAD and Spec-Kit, which he says "take away your control and make bugs in the process hard to resolve".[^readme]
- **Small and editable.** The skills are "small, easy to adapt, and composable". Install with `npx skills` to get editable copies in your repo.[^readme]
- **Works across agents and models.** Claude Code, Codex, Copilot, Gemini CLI and more.[^readme]
- **Free.** MIT licence; you only pay for your agent and model.[^review]
- **Lower security risk on a desk check.** One review found no hooks and no hidden text in the plugin.[^review] Still scan any skill before you trust it (see below).

**Cons**

- **Slower to start.** Grilling sessions can run 45 minutes.[^bara] That's the point, but it's a real cost on small tasks.
- **A lot of questions.** If you don't know the answers yet, the grill will show it.
- **Overkill on small tasks, and more tokens.** Reviewers call some skills overkill for small jobs, and one saw `/tdd` cost about four times as much in a small test.[^reviews]
- **It updates itself.** The Claude Code and Codex plugins auto-update, so behaviour can change without you re-reading the skills. Pin a commit with `npx skills` if you need stability.[^readme][^review]
- **Best with an issue tracker.** Specs, tickets and wayfinder maps live on GitHub, GitLab or local markdown files, so set that up first.[^readme]
- **Some skills touch your repo for real.** Several run `gh` against your repositories, and the wizard skill can handle secrets. Try it in a throwaway repo first.[^review]
- **Not hands-off.** If you want one method that runs by itself, this isn't it.[^review]

## How to install

In Claude Code, it's one command:[^readme]

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

For other agents (or editable copies in your project):[^readme]

```bash
npx skills@latest add mattpocock/skills
```

Then, once per repo, run `/setup-matt-pocock-skills`. Install through one method per agent only, or you get every skill twice.[^readme]

Before installing any third-party skill, scan it. Our [SkillSpector post](/blog/2026/12/scan-ai-agent-skills-skillspector/) shows how. And if you want to write your own skills, our free [ai-skills workspace](https://github.com/shipwithai-studio/ai-skills) has templates, patterns and a linter.

## Start here

1. Install the pack and run `/setup-matt-pocock-skills`.
2. Next time you start a change, type `/grill-with-docs` before anything else, and answer honestly.
3. Run `/improve-codebase-architecture` once this week and fix the top candidate.

Next time, let your AI ask first. For the rest of the setup (rulebook, guardrails, memory), read [Onboard your AI coding agent](/blog/2026/12/onboard-your-ai-coding-agent/).

## References

[^readme]: Matt Pocock, "Skills For Real Engineers" README, mattpocock/skills on GitHub, accessed December 20, 2026. <https://github.com/mattpocock/skills>
[^grillme]: Matt Pocock, `grill-me` skill file (hands off to the `grilling` skill), accessed December 20, 2026. <https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md>
[^tdd]: Matt Pocock, `tdd` skill file, accessed December 20, 2026. <https://github.com/mattpocock/skills/blob/main/skills/engineering/tdd/SKILL.md>
[^arch]: Matt Pocock, `improve-codebase-architecture` skill file, accessed December 20, 2026. <https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md>
[^wayfinder]: Matt Pocock, `wayfinder` skill file, accessed December 20, 2026. <https://github.com/mattpocock/skills/blob/main/skills/engineering/wayfinder/SKILL.md>
[^tickets]: Matt Pocock, `to-tickets` skill file, accessed December 20, 2026. <https://github.com/mattpocock/skills/blob/main/skills/engineering/to-tickets/SKILL.md>
[^implspec]: Matt Pocock, `implement-spec` skill file, accessed December 20, 2026. <https://github.com/mattpocock/skills/blob/main/skills/engineering/implement-spec/SKILL.md>
[^linkly]: Linkly AI, "mattpocock/skills Explained: How to Use grill-me, grill-with-docs and tdd (With Install Data)", skills.sh install figures as of December 6, 2026. <https://linkly.ai/blog/mattpocock-skills>
[^gitranks]: GitRanks, "mattpocock/skills" repository rank (349,585 stars on December 17, 2026; #11 on GitHub; created February 3, 2026). <https://gitranks.com/repo/mattpocock/skills>
[^pragmatic]: Gergely Orosz, "AI Skills with Matt Pocock", The Pragmatic Engineer, September 17, 2026. <https://newsletter.pragmaticengineer.com/p/ai-skills-with-matt-pocock>
[^bara]: Marc Bara, "The AI Coding Repo That Went Viral Because It Adds Friction", Medium, May 16, 2026. <https://medium.com/@marc.bara.iniesta/the-ai-coding-repo-that-went-viral-because-it-adds-friction-e2b5c4d2fcc2>
[^review]: AI Agents UK, "Matt Pocock Skills Review 2026: Install, Grill-Me, TDD" (desk check; 27 plugin skills, pros and cons), December 2026. <https://aiagents.org.uk/mattpocock-skills-review/>
[^latent]: Richard MacManus, "The wayfinder skill" (interview with Matt Pocock), Latent Space, August 2026. <https://latent.space/p/wayfinder-skill>
[^reviews]: AI Hero, "Matt Pocock's skills reviews" (13 quotes, October 13 to December 3, 2026), accessed December 21, 2026. <https://aiheroreviews.com/skills/>
[^vs]: claudeskills.info, "Grill Me vs Superpowers workflow", July 2026. <https://claudeskills.info/blog/grill-me-vs-superpowers-workflow/>
