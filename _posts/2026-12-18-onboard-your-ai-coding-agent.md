---
layout: post
title: "Don't just prompt. Onboard your AI: the Claude Code and Copilot starter pack"
description: "Your AI coding agent is a genius new hire with zero onboarding. Six moves fix that: ponytail, Matt Pocock's skills, SkillSpector, a short rulebook, hooks as guardrails, and Projects, each backed by its source."
tags: [AI coding, Claude Code, GitHub Copilot]
reel_slug: onboard-your-ai
---
Think of your AI coding agent as a brilliant new hire on day one. It can write code faster than anyone on the team, but nobody told it how your team works, what "done" means, or which files it must never touch. Most people respond by writing longer prompts. A better answer is to **onboard it** once, so every session starts with the right habits.

This post is the long version of our reel. It covers six moves, in the order we'd set them up, with the sources behind every number.

<div class="stills">
  <img src="/assets/blog/onboard-your-ai/hook.jpg" alt="Reel slide: 200K devs starred one file. AI writes less code." loading="lazy">
  <img src="/assets/blog/onboard-your-ai/pack.jpg" alt="Reel slide: the starter pack, six items" loading="lazy">
  <img src="/assets/blog/onboard-your-ai/ponytail.jpg" alt="Reel slide: ponytail, 200K+ GitHub stars" loading="lazy">
</div>

## The onboarding stack at a glance

Skills teach the agent how to work, a scan keeps bad skills out, the rulebook holds your team's facts, hooks enforce what must never be skipped, and a project keeps one goal's context across sessions.

<div class="diagram" role="img" aria-label="Onboarding stack, from bottom to top: Projects, hooks, rulebook, SkillSpector scan, skills">
<svg viewBox="0 0 860 330" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <g font-size="16" fill="#E2E8F0">
    <rect x="20" y="10" width="820" height="54" rx="12" fill="#14233F" stroke="#2DD4BF" stroke-width="2"/>
    <text x="40" y="43" font-weight="800" fill="#2DD4BF">Skills</text><text x="250" y="43">How to work: ponytail (write less), /grill-me, /tdd</text>
    <rect x="20" y="74" width="820" height="54" rx="12" fill="#2A1420" stroke="#EF4444" stroke-width="2"/>
    <text x="40" y="107" font-weight="800" fill="#F87171">Scan first</text><text x="250" y="107">SkillSpector checks every skill before it's installed</text>
    <rect x="20" y="138" width="820" height="54" rx="12" fill="#1A1A3A" stroke="#A78BFA" stroke-width="2"/>
    <text x="40" y="171" font-weight="800" fill="#C4B5FD">Rulebook</text><text x="250" y="171">CLAUDE.md, AGENTS.md or copilot-instructions.md, under 200 lines</text>
    <rect x="20" y="202" width="820" height="54" rx="12" fill="#14233F" stroke="#38BDF8" stroke-width="2"/>
    <text x="40" y="235" font-weight="800" fill="#7DD3FC">Guardrails</text><text x="250" y="235">Hooks: run on every edit, whatever the agent decides</text>
    <rect x="20" y="266" width="820" height="54" rx="12" fill="#1F2937" stroke="#94A3B8" stroke-width="2"/>
    <text x="40" y="299" font-weight="800" fill="#CBD5E1">Projects</text><text x="250" y="299">One goal, its repos, files and instructions, every session</text>
  </g>
</svg>
</div>

## 1. Ponytail: teach it to write less

[Ponytail](https://github.com/DietrichGebert/ponytail) is a single skill file with about **200,000 GitHub stars**. It makes the agent "think like the laziest senior dev in the room": before writing anything it asks whether the code needs to exist at all. It never skips validation, error handling, security or accessibility.[^ponytail]

The project's own benchmark (39 tasks, 5 runs each) reports about **53% less code**, 41% less time and 26% lower cost than the same agent without it, and 98% of risky logic shipped with a test, compared with 68% without.[^ponytail] Those are the author's numbers, so treat them as a promising signal rather than an independent result.

## 2. Matt Pocock's skills: make it think first

[Matt Pocock's skills](https://github.com/mattpocock/skills) are a collection of small, focused skills that work in Claude Code, GitHub Copilot, Codex and others. Two are worth starting with:[^pocock]

- **`/grill-me`** makes the agent interview *you* about your plan until every branch of the design is settled, before any code is written.
- **`/tdd`** builds features test-first, one vertical slice at a time: write a failing test, make it pass, refactor.

In Claude Code the whole set installs with one command: `claude plugin install mattpocock-skills@claude-plugins-official`. For Copilot and other agents, follow the README, and install through only one method per agent so you don't get every skill twice.[^pocock]

## 3. Scan every skill before you install it

Skills run with your access to your files, terminal and credentials. The first large study of skills in the wild analysed 31,132 of them and found that **26.1% had at least one vulnerability**. Skills that bundle scripts were about twice as likely to be vulnerable.[^liu]

[SkillSpector](https://github.com/NVIDIA/SkillSpector), free and open source from NVIDIA, scans a skill folder, zip, single file or Git URL and gives a 0 to 100 risk score. **Over 50 means don't install it.**[^skillspector][^helpnet] Our [SkillSpector post]({% post_url 2026-12-15-scan-ai-agent-skills-skillspector %}) covers how it works in detail.

<div class="stills">
  <img src="/assets/blog/onboard-your-ai/skillspector.jpg" alt="Reel slide: 26% of skills had a hole" loading="lazy">
  <img src="/assets/blog/onboard-your-ai/guardrails.jpg" alt="Reel slide: rule versus hook" loading="lazy">
</div>

## 4. Give it a short rulebook

One file the agent reads at the start of every session: `CLAUDE.md` (or `AGENTS.md`) for Claude Code, `.github/copilot-instructions.md` for GitHub Copilot.[^claude-memory][^copilot]

- **Keep it under 200 lines.** Anthropic's docs say longer files use more context and reduce how well the agent follows them. Move rules that only apply to part of the codebase into path-scoped rule files.[^claude-memory]
- **Write rules, not essays:** build and test commands, naming conventions, folders it must not touch.
- **Grow it from mistakes.** When the agent gets the same thing wrong twice, add one line.

## 5. Guardrails: a rule is a request, a hook is a guarantee

This is the one most people get wrong. Claude Code's docs are explicit: CLAUDE.md is context, not enforced configuration, and there is "no guarantee of strict compliance". Anything that must happen every time, such as before every commit or after every edit, belongs in a **hook**, a shell command that runs at a fixed point "regardless of what Claude decides to do".[^claude-memory]

| | Rule (CLAUDE.md) | Hook |
|---|---|---|
| What it is | An instruction the agent reads | A command that runs on an event |
| Can it be skipped? | Yes, if the agent misreads it or forgets | No, it runs every time |
| Good for | Style, conventions, context | Lint after each edit, block writes to `.env`, run tests before a commit |

## 6. Projects for long goals

For work that spans days, put one goal, its repos, files and instructions in a **project**: Copilot Projects in GitHub Copilot or Projects in Claude. Every new chat then starts with that context instead of from zero. Our post [Your AI forgets everything]({% post_url 2026-12-17-your-ai-forgets-everything %}) walks through the setup.

## Our templates on GitHub

We're collecting ready-to-copy skill templates, rulebook examples and hook recipes in the [Ship With AI GitHub workspace](https://github.com/shipwithai-studio). The skills workspace is being set up now, and this post will link to it directly once it's public.

**Start today with three:** ponytail, Matt Pocock's skills, and a SkillSpector scan before anything else goes in. Then write the rulebook and add one hook.

## References

[^ponytail]: DietrichGebert, ponytail README and benchmark (GitHub), accessed December 2026. <https://github.com/DietrichGebert/ponytail>
[^pocock]: Matt Pocock, skills README (GitHub), accessed December 2026. <https://github.com/mattpocock/skills>
[^liu]: Yi Liu et al., "Agent Skills in the Wild: An Empirical Study of Security Vulnerabilities at Scale", arXiv:2601.10338, January 2026. <https://arxiv.org/abs/2601.10338>
[^skillspector]: NVIDIA, SkillSpector README (GitHub). <https://github.com/NVIDIA/SkillSpector>
[^helpnet]: Help Net Security, "SkillSpector: NVIDIA's open-source security scanner for AI agent skills", August 3, 2026. <https://www.helpnetsecurity.com/2026/08/03/skillspector-open-source-agent-skill-security-scanner/>
[^claude-memory]: Anthropic, "How Claude remembers your project" (Claude Code docs: CLAUDE.md size, rules vs hooks). <https://code.claude.com/docs/en/memory>
[^copilot]: GitHub Docs, "Adding repository custom instructions for GitHub Copilot". <https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot>
