---
layout: post
title: "AWS AI-DLC explained: the AI workflow built for big, multi-month projects"
description: "AI-DLC is AWS's open-source AI-Driven Development Life Cycle: the AI plans, asks your team the questions and waits for approval at every gate. What it is, its phases and habits, real results, the catch, and when to pick it over Superpowers, Ponytail or Matt Pocock's skills."
tags: [AI skills, AI coding, AWS]
reel_slug: aws-ai-dlc
---
In an AWS-run workshop, one team finished 160 story points of work that had been estimated at about three months. It took them three days.[^prisma] The method they used is **AI-DLC**, the AI-Driven Development Life Cycle from AWS, and it's now open source and runs inside the AI coding tool you probably already use.[^repo]

This is part 4 of 4 in our **AI skills** series. Ponytail, Matt Pocock's skills and Superpowers help one developer work better day to day or ship a project. AI-DLC is built for something bigger: getting a **whole team** through a **project that lasts months**. This post is the long version of our reel, with the source behind every number.

<div class="stills">
  <img src="/assets/blog/aws-ai-dlc/hook.jpg" alt="Reel slide: 3 months of work, done in 3 days, over a skyscraper under construction." loading="lazy">
  <img src="/assets/blog/aws-ai-dlc/gate.jpg" alt="Reel slide: AI asks, you decide. AI plans and asks questions, you approve the gate, AI builds it." loading="lazy">
  <img src="/assets/blog/aws-ai-dlc/which-skill.jpg" alt="Reel slide: which skill when. Every day: Ponytail. Habits: Matt Pocock. About 1 month: Superpowers. Many months: AI-DLC." loading="lazy">
</div>

## The short answer

AI-DLC is a project method. You don't ask the AI to write code: the AI writes a plan, asks your team the questions it needs answered, and waits for a person to approve each step before it builds anything.[^aws-blog]

Is it only for big, multi-month projects? Mostly, yes. The full lifecycle has 5 phases and 33 stages, 14 agents, an audit trail of 145 kinds of events, and an approval gate after each stage.[^repo] That ceremony pays off when many people, many modules and months of work have to stay in sync, or when an auditor will ask why a decision was made. Every published success story comes from a team or an enterprise.[^prisma], [^dynata], [^connectiverx] AI-DLC also ships light profiles for small jobs (Express, Bugfix, PoC),[^profiles] but even a light run asks a lot of questions up front. For a solo build of about a month, a lighter kit like Superpowers fits better.

| | Best for | What it costs you |
|---|---|---|
| **AI-DLC (full)** | Many teams, many months, regulated or audited work | Days of up-front questions, an approval at every stage |
| **AI-DLC Express / PoC** | Clear, small jobs inside a team that already uses AI-DLC | Little design work, minimal tests |
| **Superpowers** | One developer or a small team building something over about a month | Less team coordination, no audit trail |

## What AI-DLC is

AWS introduced AI-DLC in July 2025. Its author, Raja SP, a Principal Solutions Architect at AWS, described it with two ideas: **AI-powered execution with human oversight**, and **dynamic team collaboration**. The AI makes the plan, asks for guidance and leaves the critical decisions to people. The team meets in one place to settle questions fast.[^aws-blog]

In November 2025 AWS open-sourced the workflow as rules and steering files for Amazon Q Developer and Kiro.[^aws-open] Today it lives at [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) under the MIT-0 license. Version 2.12 runs natively in **Claude Code, Kiro, Codex CLI, Cursor, opencode and GitHub Copilot**. You start it with one command, such as `/aidlc Build a REST API for inventory management`.[^repo]

### The big flip: the AI asks, you decide

With most AI coding, you prompt and the AI writes code. In AI-DLC the AI leads the process: it writes a plan, asks clarifying questions, and only builds once a person has approved the plan. AWS says that loop repeats for every activity in the lifecycle.[^aws-blog]

<div class="diagram" role="img" aria-label="The AI-DLC loop: the AI writes a plan, the AI asks the team questions, a person approves the gate, then the AI builds. The loop repeats for every stage, across Inception, Construction and Operation.">
<svg viewBox="0 0 860 300" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect x="0" y="0" width="860" height="300" rx="14" fill="#0B1024"/>
  <text x="30" y="40" font-size="17" font-weight="800" fill="#E2E8F0">Every stage runs the same loop</text>
  <g font-size="15" font-weight="800" text-anchor="middle">
    <rect x="30" y="64" width="170" height="64" rx="10" fill="#0E2A3F" stroke="#38BDF8" stroke-width="2"/>
    <text x="115" y="94" fill="#38BDF8">AI writes</text><text x="115" y="114" fill="#38BDF8">the plan</text>
    <rect x="240" y="64" width="170" height="64" rx="10" fill="#0E2A3F" stroke="#38BDF8" stroke-width="2"/>
    <text x="325" y="94" fill="#38BDF8">AI asks your</text><text x="325" y="114" fill="#38BDF8">team questions</text>
    <rect x="450" y="64" width="170" height="64" rx="10" fill="#3A2606" stroke="#FF9900" stroke-width="2"/>
    <text x="535" y="94" fill="#FF9900">A person</text><text x="535" y="114" fill="#FF9900">approves the gate</text>
    <rect x="660" y="64" width="170" height="64" rx="10" fill="#0E2E1C" stroke="#22C55E" stroke-width="2"/>
    <text x="745" y="94" fill="#22C55E">AI builds</text><text x="745" y="114" fill="#22C55E">the stage</text>
  </g>
  <g stroke="#E2E8F0" stroke-width="2"><line x1="202" y1="96" x2="236" y2="96"/><line x1="412" y1="96" x2="446" y2="96"/><line x1="622" y1="96" x2="656" y2="96"/></g>
  <path d="M745,130 C745,160 115,160 115,132" fill="none" stroke="#94A3B8" stroke-width="2" stroke-dasharray="6 5"/>
  <text x="430" y="172" text-anchor="middle" font-size="13" fill="#94A3B8">next stage</text>
  <g font-size="15" font-weight="800">
    <rect x="30" y="200" width="250" height="60" rx="10" fill="#3A2606"/>
    <text x="48" y="226" fill="#FF9900">1. Inception</text><text x="48" y="248" font-size="13" font-weight="500" fill="#E2E8F0">what and why: requirements, stories, units</text>
    <rect x="305" y="200" width="250" height="60" rx="10" fill="#0E2A3F"/>
    <text x="323" y="226" fill="#38BDF8">2. Construction</text><text x="323" y="248" font-size="13" font-weight="500" fill="#E2E8F0">how: design, code and tests per unit</text>
    <rect x="580" y="200" width="250" height="60" rx="10" fill="#0E2E1C"/>
    <text x="598" y="226" fill="#22C55E">3. Operation</text><text x="598" y="248" font-size="13" font-weight="500" fill="#E2E8F0">deploy, monitor, improve</text>
  </g>
  <text x="30" y="288" font-size="13" fill="#94A3B8">Based on AWS's AI-DLC blog post and the aidlc-workflows docs.</text>
</svg>
</div>

## The phases

AWS's original post describes three phases.[^aws-blog] The open-source version adds a setup phase (Initialization) and an optional Ideation phase in front, for 5 phases in total.[^stages]

1. **Inception: what and why.** The AI turns a business goal into requirements, user stories and **units of work** (AI-DLC's word for epics). For an existing codebase it first reverse-engineers what's there. It ends with a delivery plan.[^aws-blog], [^stages]
2. **Construction: how.** For each unit, the AI proposes the design (domain model, non-functional requirements, infrastructure), then writes the code and the tests. The team settles technical decisions as they come up.[^aws-blog], [^stages]
3. **Operation: run it.** Deployment pipelines, environments, monitoring, incident runbooks, load tests and cost reviews, all with a person approving each step.[^stages]

The phases build on each other. Each one carries its decisions forward in files the AI reads again later, so context isn't lost when the project grows. That's the problem the project's own README calls out: "Ad-hoc AI coding loses context as projects grow."[^repo]

## The sub-skills that make it work

You can use these on their own, even without the full workflow.

**Mob elaboration.** Product, development, QA and operations sit together while the AI proposes requirements and asks its questions. The team answers on the spot instead of over weeks of email. At AWS re:Invent 2025, the speakers said this takes "a matter of four hours or half a day".[^reinvent] Mob construction is the same idea for technical decisions during the build.[^aws-blog]

**Bolts instead of sprints.** AI-DLC replaces two-week sprints with **bolts**: "shorter, more intense work cycles measured in hours or days rather than weeks."[^aws-blog]

**Units of work.** Large work is cut into units with a dependency map, so several teams or AI agents can build them in parallel and merge back in order.[^stages]

**Approval gates and an audit trail.** After each stage a person approves before the workflow moves on, and decisions are logged with review evidence.[^repo] This is what makes it fit regulated work, where you need to show why something was built the way it was.

**Workflow profiles.** The workflow scales its ceremony to the job. AWS's own example: "A simple defect fix doesn't require elaborate requirements analysis and planning."[^aws-open]

| Profile | Stages | Use it for |
|---|---|---|
| Enterprise | 30 of 30, comprehensive depth | Regulated, high-risk or audited work |
| Feature | 30 of 30, standard depth | A production feature, full lifecycle |
| MVP | 20 of 30 | A first real product increment, no Operation phase |
| Classic | 15 of 30 | The original Inception + Construction flow |
| Infrastructure | 12 of 30 | IaC, environments, deployment, cost |
| Express | 7 of 30 | Clear requirements, the shortest path to tested code |
| Bugfix / Refactor / Security patch | 6 to 7 of 30 | A known defect, a cleanup, a CVE |
| Proof of concept | 5 of 30 | Checking whether an idea can work |

Stage counts from the AI-DLC workflow profiles guide.[^profiles]

## Does it work?

The numbers come from AWS case studies, so read them as best cases from teams that were coached:

- **Mediaocean's Prisma:** simple features used to take "4 weeks to more than 2 months". In one workshop, a team finished 160 story points, about 80 developer-days of work estimated at 3 months, in 3 days. Code had 95% test coverage, and Prisma plans to roll the method out to a 600-person development organization.[^prisma]
- **Dynata:** about a **70% reduction in development-phase time**. A full-stack feature that took 3 to 4 sprints took about 1, using a three-day workshop: requirements on day 1, design and task planning on day 2, code on day 3.[^dynata]
- **ConnectiveRx:** "Work that previously required approximately 180 hours was completed in approximately 24 hours" per use case.[^connectiverx]

All three are teams running structured, coached workshops with the decision makers in the room. Your own results will depend on having the decision makers in the room.

## The catch

**Days of questions before any code.** Seonwoo Kim ran AI-DLC on a real, smaller project (study materials for an AWS exam, built while learning the topic). The questions and sign-offs before implementation took 2 to 3 days, and earlier stages kept getting redone as new learning overturned them. Kim's line: "Gates hold your attention hostage."[^kim]

**It speeds up waiting, not deciding.** A Japanese engineering team's review argues that AI-DLC cuts waiting time and rework, but "AI-DLC does not speed up decision-making itself." If your approvers are busy, gates stall.[^hmsw]

**A fuzzy idea gets built wrong, faster.** The same review warns that the AI can amplify ambiguous requirements into plausible but wrong output, which turns into costly rework.[^hmsw] Kim's takeaway is similar: "Methodology amplifies input quality."[^kim]

**Review fatigue.** One workshop participant said they were "exhausted by the constant stream of decisions."[^hmsw]

**It wants strong models.** The project recommends Claude Opus 5.5. Kim used cheaper models to save tokens and found that was a mismatch with full ceremony: pick an expensive model with the full process, or a budget model with a light profile.[^repo], [^kim]

**Existing products take prep.** Undocumented specs and tacit knowledge have to be written down so the AI can read them, which can slow the start.[^hmsw]

## What builders said this month

We also checked what developers did with AI-DLC on GitHub and Hacker News between November 21 and December 21, 2026. Most of the activity is people wiring `aidlc-workflows` into Claude Code on their own projects, often to compare a feature built with and without it.[^koelog] One team made AI-DLC its only delivery process on December 17[^taskmigo-in] and removed it on December 20, without giving a reason in the pull request.[^taskmigo-out] Another user reported that AI-DLC's habit of asking questions clashed with the GitHub app's own rules about asking questions, and the two deadlocked.[^ghapp] It's a small sample, but it matches the catch above: the method is heavy, so try it on one project before you roll it out.

<div class="diagram" role="img" aria-label="Which AI skill fits which project: Ponytail for every day work of any size, Matt Pocock's skills for engineering habits, Superpowers for a build of about a month, AI-DLC for multi-month, multi-team projects.">
<svg viewBox="0 0 860 250" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect x="0" y="0" width="860" height="250" rx="14" fill="#0B1024"/>
  <text x="30" y="40" font-size="17" font-weight="800" fill="#E2E8F0">Which AI skill fits which project</text>
  <line x1="40" y1="200" x2="820" y2="200" stroke="#94A3B8" stroke-width="2"/>
  <g font-size="13" fill="#94A3B8" text-anchor="middle"><text x="120" y="222">a task</text><text x="330" y="222">a feature</text><text x="560" y="222">~1 month</text><text x="760" y="222">many months, many teams</text></g>
  <g font-size="15" font-weight="800">
    <rect x="40" y="60" width="780" height="28" rx="6" fill="#1E293B" stroke="#94A3B8" stroke-width="2"/>
    <text x="54" y="80" fill="#E2E8F0">Ponytail: every day, any size (writes less code)</text>
    <rect x="40" y="96" width="780" height="28" rx="6" fill="#1E293B" stroke="#94A3B8" stroke-width="2"/>
    <text x="54" y="116" fill="#E2E8F0">Matt Pocock's skills: engineering habits, any size</text>
    <rect x="250" y="132" width="420" height="28" rx="6" fill="#0E2A3F" stroke="#38BDF8" stroke-width="2"/>
    <text x="264" y="152" fill="#38BDF8">Superpowers: spec, plan, TDD, sub-agents</text>
    <rect x="560" y="168" width="260" height="28" rx="6" fill="#3A2606" stroke="#FF9900" stroke-width="2"/>
    <text x="574" y="188" fill="#FF9900">AI-DLC: team lifecycle</text>
  </g>
  <text x="30" y="242" font-size="13" fill="#94A3B8">Rough guide from our 4-part AI skills series. The bars overlap: these tools can be combined.</text>
</svg>
</div>

## AI-DLC vs Superpowers, Ponytail and Matt Pocock's skills

- **Superpowers** (by Jesse Vincent, obra/superpowers) is also a full method, but for one developer and their agent. It asks what you're really building, writes a short spec, gets your sign-off, writes a plan, then runs test-driven development through sub-agents, often for a couple of hours on its own.[^superpowers] It has no team sessions, units of work for several teams, or audit trail. That makes it a great fit for a project of a few weeks to about a month.
- **Ponytail** ([DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)) is a skill that makes your agent write less code: "He says nothing. He writes one line. It works." It's useful every day, on any project size.[^ponytail]
- **Matt Pocock's skills** ([mattpocock/skills](https://github.com/mattpocock/skills)) are small, composable skills for "real engineering - not vibe coding", the habits Matt uses every day.[^pocock]

You can combine them. You can run Ponytail's habits inside any of them, use Superpowers for a one-month side project, and bring in AI-DLC when the project needs several teams to agree on what to build. The other three reels in this series go deep on each one.

## Should your team try it?

**Try the full workflow if** your project runs for months, has several teams or squads, has to pass audits or compliance, or keeps stalling on "who decided this, and why?"

**Start smaller if** you're one developer, you're still discovering what to build, or your approvers can't give half a day. Use `/aidlc express` or `/aidlc poc`, or a lighter kit like Superpowers.[^profiles], [^kim]

**Steal the habits either way:**

1. **Run one mob elaboration session.** Put product, dev, QA and ops in a room for half a day and let the AI ask its questions.
2. **Make the AI ask before it builds.** Have it write a plan and a list of questions first, then approve.
3. **Cut work into units with a dependency map**, so people and agents can build in parallel.
4. **Keep a decision log** that the AI can read next time.
5. **Match the ceremony to the job.** A bugfix doesn't need a requirements workshop.

To build your own skills for these habits, start with the templates and patterns in our [ai-skills workspace](https://github.com/shipwithai-studio/ai-skills). And for the starter skills every coding agent should have, read [Onboard your AI coding agent](/blog/2026/12/onboard-your-ai-coding-agent/).

If this helped, share it with a friend whose team is about to start a big project.

## References

[^aws-blog]: Raja SP, "AI-Driven Development Life Cycle: Reimagining Software Engineering", AWS DevOps & Developer Productivity Blog, July 31, 2025. <https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/>
[^aws-open]: Will Matos, Raj Jain, Siddhesh Jog and Raja SP, "Open-Sourcing Adaptive Workflows for AI-Driven Development Life Cycle (AI-DLC)", AWS DevOps & Developer Productivity Blog, November 29, 2025. <https://aws.amazon.com/blogs/devops/open-sourcing-adaptive-workflows-for-ai-driven-development-life-cycle-ai-dlc/>
[^repo]: AWS Labs, aidlc-workflows README (version 2.12.0). <https://github.com/awslabs/aidlc-workflows>
[^stages]: AWS Labs, aidlc-workflows docs, "Phases and Stages". <https://github.com/awslabs/aidlc-workflows/blob/main/docs/guide/04-phases-and-stages.md>
[^profiles]: AWS Labs, aidlc-workflows docs, "Workflow Profiles". <https://github.com/awslabs/aidlc-workflows/blob/main/docs/guide/workflow-profiles.md>
[^prisma]: AWS, "Mediaocean's Prisma transforms to deliver more value with AI-DLC on AWS" (case study). <https://aws.amazon.com/solutions/case-studies/prisma-ai-dlc/>
[^dynata]: AWS Architecture Blog, "How Dynata scaled AI across the development lifecycle with AI-DLC and Kiro IDE", October 15, 2026. <https://aws.amazon.com/blogs/architecture/how-dynata-scaled-ai-across-the-development-lifecycle-with-ai-dlc-and-kiro-ide/>
[^connectiverx]: AWS Public Sector Blog, "How ConnectiveRx Accelerated Innovation with AI-DLC", September 20, 2026. <https://aws.amazon.com/blogs/publicsector/how-connectiverx-accelerated-innovation-with-ai-dlc/>
[^reinvent]: DEV Community, session summary of AWS re:Invent 2025 DVT214, "Introducing AI-Driven Development Lifecycle (AI-DLC)" (auto-generated from the talk). <https://dev.to/kazuya_dev/aws-reinvent-2025-introducing-ai-driven-development-lifecycle-ai-dlc-dvt214-32b>
[^kim]: Seonwoo Kim, "I Ran AWS AI-DLC Workflows on a Real Project", AWS Builder Center, September 22, 2026. <https://builder.aws.com/content/3Jf8J3oSE6d92kkduSWNrmcAmAg/i-ran-aws-ai-dlc-workflows-on-a-real-project>
[^hmsw]: H.M.SystemWorks, "The code is faster, but releases aren't. What AI-DLC actually accelerates", note.com, August 18, 2026. <https://note.com/hmsw_note/n/n008f1c4779d9?hl=en>
[^superpowers]: Jesse Vincent, obra/superpowers README. <https://github.com/obra/superpowers>
[^ponytail]: DietrichGebert/ponytail README. <https://github.com/DietrichGebert/ponytail>
[^pocock]: Matt Pocock, mattpocock/skills. <https://github.com/mattpocock/skills>
[^koelog]: abe-kazuki/KoeLog, pull request 26, "Add: AI-DLC v2 (aidlc-workflows 2.11.5) for Claude Code", December 5, 2026. <https://github.com/abe-kazuki/KoeLog/pull/26>
[^taskmigo-in]: taskmigo/taskmigo, pull request 547, "Use only AWS AI-DLC with Claude Code and remove the custom delivery process", merged December 17, 2026. <https://github.com/taskmigo/taskmigo/pull/547>
[^taskmigo-out]: taskmigo/taskmigo, pull request 579, "Remove AWS AI-DLC from the repository", merged December 20, 2026. <https://github.com/taskmigo/taskmigo/pull/579>
[^ghapp]: github/app, issue 6848, "App instructions conflict with AWS Labs' AI-DLC around questions", December 19, 2026. <https://github.com/github/app/issues/6848>
