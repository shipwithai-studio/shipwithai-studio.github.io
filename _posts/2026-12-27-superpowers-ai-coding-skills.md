---
layout: post
title: "Superpowers explained: the AI coding skills that make your agent plan, test and prove it"
description: "Superpowers makes coding agents brainstorm, plan, test first and prove their work. A head-to-head test found the same score at 2.8x the cost on a small task. Here is what each skill does, which projects it fits, and its pros and cons, with sources."
tags: [AI skills, Claude Code, AI agents]
reel_slug: superpowers
---
In December 2026, a developer gave the same small app to two AI coding agents. One had the Superpowers plugin installed. Both got a perfect score, and the Superpowers runs cost almost three times as much.[^herlein]

So when is Superpowers worth it? This post covers what it does, the skills that matter, which projects it suits, and that test in detail.

**Superpowers** is a free, open-source skills library for coding agents by Jesse Vincent and the team at Prime Radiant, with about 340,000 GitHub stars.[^repo][^stars] This is part 3 of our **AI skills** series. Part 1 covers Ponytail, part 2 covers Matt Pocock's skills, and [part 4 covers AWS AI-DLC](/blog/2026/12/aws-ai-dlc-explained/). Here we look at what Superpowers does, which projects it suits, the skills that matter most, and where it gets in the way.

<div class="stills">
  <img src="/assets/blog/superpowers/hook.jpg" alt="Reel slide: Same app. Same score. 2.8x the cost. A plain agent and a caped agent, both scoring 32 out of 32." loading="lazy">
  <img src="/assets/blog/superpowers/workflow.jpg" alt="Reel slide: How it works. Plan first. Build. Review." loading="lazy">
  <img src="/assets/blog/superpowers/fit.jpg" alt="Reel slide: Best fit. Just build for small, clear tasks; use it for fuzzy or big work." loading="lazy">
</div>

## The short answer

- **What it is:** a set of *skills*, instructions your agent loads when a task matches, plus a start-up hook that tells the agent to check for a skill before doing anything.[^repo]
- **What changes:** your agent asks what you want, writes a plan, builds each task with a fresh sub-agent, tests first, gets reviewed, and only says "done" with proof.
- **Best fit:** features that take **hours to days**, inside a build of **a few weeks**, for a solo developer or a small team. So the idea that it suits "about a one-month project" is **mostly true**.
- **Weak fit:** one-line fixes (too much ceremony) and multi-month roadmaps across many teams (it has no layer for that, which is where AWS AI-DLC comes in).
- **Main cost:** more time and money per task. In one head-to-head test on a small, clear task it took about 2.1x the time and 2.8x the cost for the same score.[^herlein] It's also opinionated: if your team doesn't write tests, it will fight you.
- **Rule of thumb:** fuzzy or bigger work? Let it plan. Clear spec, small task? Just build.

## What Superpowers actually is

Jesse Vincent released Superpowers in October 2025, on the same day Anthropic launched the Claude Code plugin system. He had been using the skills himself for a couple of weeks.[^launch] The core idea from that first post still holds: give the agent skills, and tell it that if it has a skill for a task, it **must** use it.[^launch]

Today it is MIT-licensed and installs on about fifteen coding agents, including Claude Code (from Anthropic's official plugin marketplace), Codex, Cursor, GitHub Copilot CLI, Gemini CLI and OpenCode.[^repo] Version 7.1.0 shipped on December 11, 2026.[^notes]

The README sums up its philosophy in four lines: test-driven development, systematic over ad hoc, complexity reduction, and evidence over claims.[^repo]

## How the workflow runs

Superpowers works **one feature at a time**. Each step is a skill that fires on its own when the moment comes.[^repo]

<div class="diagram" role="img" aria-label="The Superpowers workflow: brainstorming, writing plans, git worktree, sub-agent per task with test-driven development, code review, then finishing the branch. Systematic debugging and verification before completion apply throughout.">
<svg viewBox="0 0 860 300" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect x="0" y="0" width="860" height="300" rx="14" fill="#0B1024"/>
  <g font-size="14" fill="#E2E8F0" text-anchor="middle">
    <rect x="20" y="40" width="125" height="96" rx="12" fill="#1E1638" stroke="#8B5CF6" stroke-width="2"/>
    <text x="82" y="72" font-weight="800" fill="#C4B5FD">1. Brainstorm</text><text x="82" y="96">What do you</text><text x="82" y="116">really want?</text>
    <rect x="160" y="40" width="125" height="96" rx="12" fill="#1E1638" stroke="#8B5CF6" stroke-width="2"/>
    <text x="222" y="72" font-weight="800" fill="#C4B5FD">2. Plan</text><text x="222" y="96">Small tasks, exact</text><text x="222" y="116">files and tests</text>
    <rect x="300" y="40" width="125" height="96" rx="12" fill="#14233F" stroke="#22D3EE" stroke-width="2"/>
    <text x="362" y="72" font-weight="800" fill="#22D3EE">3. Worktree</text><text x="362" y="96">Isolated branch,</text><text x="362" y="116">clean test baseline</text>
    <rect x="440" y="40" width="125" height="96" rx="12" fill="#14233F" stroke="#22D3EE" stroke-width="2"/>
    <text x="502" y="72" font-weight="800" fill="#22D3EE">4. Build</text><text x="502" y="96">Fresh sub-agent per</text><text x="502" y="116">task, test first</text>
    <rect x="580" y="40" width="125" height="96" rx="12" fill="#2A2410" stroke="#FACC15" stroke-width="2"/>
    <text x="642" y="72" font-weight="800" fill="#FACC15">5. Review</text><text x="642" y="96">Against the plan,</text><text x="642" y="116">issues by severity</text>
    <rect x="720" y="40" width="120" height="96" rx="12" fill="#1A2A1F" stroke="#34D399" stroke-width="2"/>
    <text x="780" y="72" font-weight="800" fill="#34D399">6. Finish</text><text x="780" y="96">Merge, PR</text><text x="780" y="116">or keep</text>
  </g>
  <g stroke="#E2E8F0" stroke-width="2"><line x1="145" y1="88" x2="160" y2="88"/><line x1="285" y1="88" x2="300" y2="88"/><line x1="425" y1="88" x2="440" y2="88"/><line x1="565" y1="88" x2="580" y2="88"/><line x1="705" y1="88" x2="720" y2="88"/></g>
  <text x="20" y="168" font-size="13" fill="#94A3B8">You approve</text>
  <path d="M82,140 L82,155 M222,140 L222,155" stroke="#C4B5FD" stroke-width="2"/>
  <rect x="20" y="190" width="820" height="40" rx="10" fill="#14233F" stroke="#94A3B8" stroke-width="1.5" stroke-dasharray="6 5"/>
  <text x="430" y="216" text-anchor="middle" font-size="14" fill="#E2E8F0"><tspan font-weight="800" fill="#F87171">Always on:</tspan> systematic debugging for any bug · verification before completion before any "done"</text>
  <text x="20" y="270" font-size="13" fill="#94A3B8">Steps 1 and 2 wait for your sign-off. Steps 3 to 6 can run for hours on their own. Skill names from the Superpowers README.</text>
</svg>
</div>

1. **Brainstorming.** Before anything is built, the agent draws out what you want and why, then plays it back for you to correct. Small changes get a short design note. Projects get a design document.[^repo] Users complained that v7.0 asked too many obvious questions.[^issue2530] v7.1 (December 11, 2026) asks fewer, and if the whole fix fits in one message, it can skip the document and just show you the edit.[^notes]
2. **Writing plans.** Once you approve the design, it breaks the work into bite-sized tasks, each with exact file paths and checks. The README says the plan should be clear enough for "an enthusiastic junior engineer with poor taste, no judgement, no project context, and an aversion to testing" to follow.[^repo]
3. **Using git worktrees.** It creates an isolated workspace on a new branch and checks the tests pass before it starts.[^repo]
4. **Subagent-driven development** (or **executing plans**). It either sends a fresh sub-agent to each task with a review after each one (most thorough), or works through the tasks in one session with one review at the end (cheapest). It's "not uncommon" for the agent to work on its own for a couple of hours without leaving the plan.[^repo]
5. **Requesting code review.** It reviews the branch against the plan and reports issues by severity. Critical issues block progress.[^repo]
6. **Finishing a development branch.** It checks the tests, offers merge, pull request or keep, and cleans up.[^repo]

## The sub-skills that matter most

There are about fifteen skills. These are the ones that change your day the most.

| Skill | What it makes the agent do | Why it matters |
|---|---|---|
| **brainstorming** | Ask what you want and why before building, then play it back | Stops the agent from building the wrong thing quickly |
| **writing-plans** | Break approved work into small tasks with exact files and tests | Long runs stay on track. In one reproduced case, the leaner v6.4.2 planner took a quarter of the time[^notes] |
| **subagent-driven-development** | One fresh sub-agent per task, then a review | Keeps each task's context small and catches drift early |
| **test-driven-development** | Write a failing test, watch it fail, make it pass. Code written before its test is deleted | Tests that prove behaviour, not tests written to match the code |
| **systematic-debugging** | Four phases: root cause, patterns, hypothesis, then fix. No fix before phase 1 is done[^tdd] | Ends the "try random fixes" loop |
| **verification-before-completion** | Run the command that proves a claim, read the output, then claim it | No more "it's fixed" when nothing ran |
| **dispatching-parallel-agents** | Run independent tasks at the same time | Faster when tasks don't share state |
| **receiving-code-review** | Check review feedback on its merits instead of agreeing to everything | Fewer blind "you're right!" edits |

### The rule people hate: test first, or delete

The test-driven development skill is blunt: "Write code before the test? Delete it. Start over." It also says "Delete means delete", so the agent doesn't keep the old code around "as reference" and quietly write the tests afterwards.[^tdd] This is the most opinionated part of Superpowers, and it's why teams without a testing habit often find it painful.

<div class="stills">
  <img src="/assets/blog/superpowers/deleted.jpg" alt="Reel slide: Code before a test? Deleted. A code file drops into a bin next to a test file." loading="lazy">
  <img src="/assets/blog/superpowers/proof.jpg" alt="Reel slide: No proof, no done. Run the check, read the output, then claim it works." loading="lazy">
</div>

### Our favourite: no "done" without proof

The verification skill's core rule is "Evidence before claims, always." It adds: "If you haven't run the verification command in this message, you cannot claim it passes." Before any claim, the agent has to work out which command proves it, run it, and read the result.[^verify] You can copy this habit into any setup, even if you never install Superpowers.

## Which projects does it fit?

The idea going around is that Superpowers is for short projects of about a month, and AWS AI-DLC is for large projects that run for months. Here's how that holds up.

**Mostly true.** Superpowers' unit of work is a feature on a branch: brainstorm, plan, build, review, finish. Its own design docs and plans cover that feature, not a roadmap. Reviewers describe its best fit as multi-hour features in a codebase that already has tests, and its poor fits as one-line fixes, throwaway scripts and exploring when you don't yet know what you want.[^botmonster] A comparison with GitHub's Spec Kit puts Superpowers at "rapid feature building, bug fixing, strict test coverage", and Spec Kit at multi-feature apps, team collaboration and lasting design documents.[^nashtech]

It isn't limited to one month, though. A team can use Superpowers on every feature of a year-long product. What it doesn't do is coordinate many teams over months, with shared requirements, architecture and operations. AWS's AI-Driven Development Life Cycle (AI-DLC) was built for that. It runs in three phases (Inception, Construction, Operations), the whole team checks AI's proposals together in "mob elaboration", and work moves in "bolts" of hours or days.[^aidlc]

<div class="diagram" role="img" aria-label="Which AI skills for which project. Ponytail and Matt Pocock's skills fit every day at any size. Superpowers fits a build of a few weeks with a solo developer or small team. AI-DLC fits multi-month projects with many teams.">
<svg viewBox="0 0 860 260" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect x="0" y="0" width="860" height="260" rx="14" fill="#0B1024"/>
  <g font-size="13" fill="#94A3B8" text-anchor="middle">
    <line x1="200" y1="40" x2="840" y2="40" stroke="#475569" stroke-width="2"/>
    <text x="230" y="30">1 fix</text><text x="390" y="30">1 week</text><text x="560" y="30">1 month</text><text x="780" y="30">6+ months</text>
  </g>
  <g font-size="14" fill="#E2E8F0">
    <text x="20" y="80" font-weight="800">Ponytail</text>
    <rect x="200" y="64" width="640" height="26" rx="8" fill="#14233F" stroke="#22D3EE" stroke-width="2"/>
    <text x="215" y="82" fill="#22D3EE">every day, any size</text>
    <text x="20" y="125" font-weight="800">Matt Pocock</text>
    <rect x="200" y="109" width="640" height="26" rx="8" fill="#14233F" stroke="#22D3EE" stroke-width="2"/>
    <text x="215" y="127" fill="#22D3EE">daily engineering habits</text>
    <text x="20" y="170" font-weight="800" fill="#FACC15">Superpowers</text>
    <rect x="340" y="154" width="300" height="26" rx="8" fill="#2A2410" stroke="#FACC15" stroke-width="2"/>
    <text x="355" y="172" fill="#FACC15">a few weeks' build, solo or small team</text>
    <text x="20" y="215" font-weight="800">AWS AI-DLC</text>
    <rect x="560" y="199" width="280" height="26" rx="8" fill="#1E1638" stroke="#8B5CF6" stroke-width="2"/>
    <text x="575" y="217" fill="#C4B5FD">multi-month, many teams</text>
  </g>
  <text x="20" y="250" font-size="12" fill="#94A3B8">Our rule of thumb for the series. Bars are rough, not measured. You can stack them: AI-DLC for the roadmap, Superpowers per feature.</text>
</svg>
</div>

| Project | Superpowers? | Why |
|---|---|---|
| One-line fix, or any small task with a clear spec | Skip it | The ceremony costs more than the fix. v7.1 shortens this path, but it's still a workflow built for features[^notes] |
| Weekend prototype or exploring an idea | Usually skip | Building the wrong thing quickly is how you learn here[^botmonster] |
| A fuzzy feature or a service built over days to a few weeks | **Yes, sweet spot** | Plan, tests and reviews pay off within the first hour[^botmonster] |
| A codebase with no tests | Yes, but expect friction | Test-first is enforced, so the first weeks are slower |
| Multi-month programme across several teams | Use it per feature, add a lifecycle on top | It has no shared roadmap, requirements or operations layer. Look at AI-DLC or Spec Kit[^aidlc][^nashtech] |

## What a head-to-head test found

Greg Herlein ran a small, careful experiment and published it on December 15, 2026.[^herlein] The task was a Go command-line tool that reads a PNG file and reports its structure as JSON, fully specified up front and scored by a hidden set of 32 acceptance tests. He ran Claude Code five times with Superpowers 7.0.2 installed and five times without, on two models, alternating the runs.

| Claude Opus 5.5, median of 5 runs | Without Superpowers | With Superpowers |
|---|---|---|
| Score | 32/32 every run | 32/32 every run |
| Time | 128 s | 267 s (2.1x) |
| Turns | 9 | 34 |
| Cost (Claude Code's estimate) | $0.54 | $1.49 (2.8x) |
| Tests written | 26 | 33 |
| Design and plan docs | 0 | 2 |

Opus 4.8 showed the same pattern: the same perfect score, at about 1.6x the time and 2.6x the cost.[^herlein]

Keep the scale in mind. It's one small task with a complete spec, five runs per arm, and nobody answering the brainstorming questions. Herlein says so himself, and notes he didn't test harder or vaguer tasks. He also found that with a plain prompt, the agent never used a Superpowers skill in five runs, so "installed" and "used" are different things.[^herlein] His own rule afterwards: "Clear spec, small task: just build." He kept brainstorming for vague or large tasks.

That matches the fit table above. Superpowers pays for itself when the hard part is working out what to build and keeping a long run on track. When the spec is already clear and the task is small, it adds cost without improving the result.

## Pros and cons

| Pros | Cons |
|---|---|
| Plans before code, so fewer wrong turns | **More time and cost per task.** About 2.1x the time and 2.8x the cost on one small task, for the same score[^herlein] |
| Real test-first development | **Overkill for small fixes** and throwaway scripts[^botmonster] |
| Proof before "done" | **Very opinionated.** It fights teams that don't want tests or design docs[^botmonster] |
| Can run unattended for hours on a good plan[^repo] | Mostly closed to outside skill contributions, since every change must work on every supported agent[^repo] |
| Free, MIT, works across about fifteen agents[^repo] | An optional visual companion loads a logo that reports the version in use. Turn it off with `SUPERPOWERS_DISABLE_TELEMETRY`[^repo] |

**About the token cost.** One user measured about 22,000 tokens of skills at start-up, about 11% of a 200K context window.[^issue190] The maintainer closed the report, saying he was "pretty confident that all skills are not being loaded at startup time" and that the context readout was misleading.[^issue190] Since then, v6.0 rewrote the per-task review and reported results "roughly twice as fast" on "almost 50% fewer tokens" in their own evals, measured against older Superpowers, not against a plain agent.[^notes] Our take: expect it to cost more than an agent with no workflow, as Herlein's test shows, and use it where that extra care pays off.

## How to start

In Claude Code, install it from Anthropic's official marketplace:[^repo]

```bash
/plugin install superpowers@claude-plugins-official
```

Other agents have their own install steps in the README (for example `/add-plugin superpowers` in Cursor, or `copilot plugin install superpowers@superpowers-marketplace` after adding the marketplace in Copilot CLI).[^repo]

To check it works, start a new session and ask for something like "Let's make a React to-do list". A working install starts **brainstorming** before it writes any code.[^repo] If a session goes wrong, ask the agent to "figure out what went wrong with superpowers in this session", which runs the diagnosing skill.[^repo]

A few tips from using it:

- **Approve the design, then let it run.** The value comes from the plan. Read it properly, then leave the agent to work through it.
- **Choose the executor on purpose.** Sub-agent per task is the most thorough. Running the plan inline in one session is the cheapest.[^repo]
- **Keep the verification habit even outside Superpowers.** It's the cheapest skill to copy.
- **Vet any skill before you install it.** Skills run with your agent's access. Our [SkillSpector post](/blog/2026/12/scan-ai-agent-skills-skillspector/) covers how to scan them.

## Go further

- **Starter pack:** our [onboard your AI coding agent](/blog/2026/12/onboard-your-ai-coding-agent/) post (and reel) covers the everyday setup: Ponytail, Matt Pocock's skills, SkillSpector, a short rulebook, hooks and Projects.
- **Write your own skills:** our free [ai-skills workspace](https://github.com/shipwithai-studio/ai-skills) has skill templates, patterns, a linter and a security scanner.

**Plan when it's fuzzy. Just build when it's clear.** If this helped, share it with a developer friend whose AI keeps saying "done" too early.

## References

[^herlein]: Greg Herlein, "Superpowers Coding Skills Considered Harmful?", Sea Change blog, December 15, 2026. <https://blog.herlein.com/post/superpowers-claude-code-ab-test/>
[^issue2530]: GitHub issue #2530, "v7's brainstorm questions are rather annoying", obra/superpowers, October 2026. <https://github.com/obra/superpowers/issues/2530>
[^stars]: Star History, "obra/superpowers" (340.7K stars, global rank #14), checked December 19, 2026. <https://www.star-history.com/obra/superpowers>
[^repo]: Jesse Vincent and Prime Radiant, "obra/superpowers" README (How it works, Installation, The Basic Workflow, What's Inside, Philosophy, Contributing, Visual companion telemetry), GitHub, v7.1.0. <https://github.com/obra/superpowers>
[^launch]: Jesse Vincent, "Superpowers: How I'm using coding agents in October 2025", blog.fsck.com, October 9, 2025. <https://blog.fsck.com/2025/10/09/superpowers/>
[^notes]: Superpowers release notes: v6.0.0 (June 16, 2026), v6.4.2 (September 25, 2026), v7.1.0 (December 11, 2026). <https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md>
[^tdd]: Superpowers skills "test-driven-development" and "systematic-debugging" (SKILL.md files), GitHub. <https://github.com/obra/superpowers/tree/main/skills>
[^verify]: Superpowers skill "verification-before-completion" (SKILL.md), GitHub. <https://github.com/obra/superpowers/tree/main/skills/verification-before-completion>
[^botmonster]: Botmonster, "Superpowers stops your AI from coding until you talk", August 12, 2026. <https://botmonster.com/coding/superpowers-skills-framework-for-coding-agents/>
[^nashtech]: NashTech Blog, "Spec Kit vs. Superpowers for AI Coding Agents", December 9, 2026. <https://blog.nashtechglobal.com/spec-kit-vs-superpowers-for-ai-coding-agents/>
[^aidlc]: Raja SP, "AI-Driven Development Life Cycle: Reimagining Software Engineering", AWS DevOps & Developer Productivity Blog, July 31, 2025. <https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/>
[^issue190]: GitHub issue #190, "All Skills Preloaded at Startup Consuming 22k+ Tokens (11% of Context)", obra/superpowers (closed by the maintainer). <https://github.com/obra/superpowers/issues/190>
