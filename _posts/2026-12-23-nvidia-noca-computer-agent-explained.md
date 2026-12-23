---
layout: post
title: "Nvidia NOCA explained: the AI agent that has to prove it did the job"
description: "NOCA is Nvidia's open source toolkit for AI agents that use a whole computer. How its proof check works, what it scored, where the check misses things, and how to try it."
tags: [Nvidia, AI agents, Open source]
reel_slug: nvidia-noca
---
Ask an AI agent to do something on your computer and it will usually finish by telling you it's done. You then have to work out whether that's true.

In December 2026, Nvidia released NOCA, short for NVIDIA-Labs Open Computer Agent. In NOCA, "done" isn't up to the AI model alone. A task only counts as finished when every requirement points to something the agent recorded along the way.[^paper] This post explains how that works, how well the agent did, and what the check can't catch. It's the long version of our reel.

*Claude helped draft this post. Most of Nvidia's published test runs used Claude models, which Anthropic makes. All the scores below are Nvidia's own.*

<div class="stills">
  <img src="/assets/blog/nvidia-noca/hook.jpg" alt="Reel slide: AI says done. Prove it." loading="lazy">
  <img src="/assets/blog/nvidia-noca/box.jpg" alt="Reel slide: the agent works in a sandbox, with the keys kept outside." loading="lazy">
  <img src="/assets/blog/nvidia-noca/catch.jpg" alt="Reel slide: it said changed, but it wasn't." loading="lazy">
</div>

## The short answer

| Question | Answer |
|---|---|
| What is it? | An experimental toolkit for researchers studying AI agents that use desktop apps, browsers and terminals[^readme] |
| Is it a new Nvidia AI model? | No. You connect your own model, and no model weights are included[^readme] |
| What does it cost? | The code is free under the Apache 2.0 license. Your model provider may charge for requests[^readme][^quickstart] |
| How good is it? | It fully finished 317 of 360 everyday tasks and 48 of 108 long ones, in Nvidia's own tests[^paper] |
| Should you put it on your main computer? | We wouldn't. It's version 0.0.1, and it can do whatever the account you give it can do[^paper] |

## Who does what

NOCA splits the work across three places. Your computer, the host, keeps the keys to your AI provider. The agent runs in a sandbox. A third machine, the target, is the one whose screen, browser and terminal the agent uses.[^paper]

<div class="diagram" role="img" aria-label="Three boxes. The host keeps the keys and sends model requests. The sandbox runs the agent. The target is the computer the agent uses.">
<svg viewBox="0 0 860 270" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <defs><marker id="na" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94A3B8"/></marker></defs>
  <rect width="860" height="270" rx="14" fill="#0B1024"/>
  <g fill="none" stroke="#94A3B8" stroke-width="3" marker-end="url(#na)" marker-start="url(#na)"><path d="M262,125 H318"/><path d="M542,125 H598"/></g>
  <g text-anchor="middle">
    <rect x="30" y="50" width="228" height="150" rx="12" fill="#2A2410" stroke="#FBBF24" stroke-width="2"/>
    <text x="144" y="86" font-size="19" font-weight="800" fill="#FBBF24">Your computer</text>
    <text x="144" y="122" font-size="15" fill="#E2E8F0">Keeps the AI keys</text><text x="144" y="148" font-size="15" fill="#E2E8F0">Passes requests to</text><text x="144" y="170" font-size="15" fill="#E2E8F0">the AI model</text>
    <rect x="322" y="50" width="216" height="150" rx="12" fill="#14290F" stroke="#A3E635" stroke-width="2"/>
    <text x="430" y="86" font-size="19" font-weight="800" fill="#A3E635">Sandbox</text>
    <text x="430" y="122" font-size="15" fill="#E2E8F0">Runs the agent</text><text x="430" y="148" font-size="15" fill="#E2E8F0">Stores the plan</text><text x="430" y="170" font-size="15" fill="#E2E8F0">and the evidence</text>
    <rect x="602" y="50" width="228" height="150" rx="12" fill="#14233F" stroke="#38BDF8" stroke-width="2"/>
    <text x="716" y="86" font-size="19" font-weight="800" fill="#7DD3FC">Target machine</text>
    <text x="716" y="122" font-size="15" fill="#E2E8F0">Desktop apps</text><text x="716" y="148" font-size="15" fill="#E2E8F0">Browser</text><text x="716" y="170" font-size="15" fill="#E2E8F0">Terminal</text>
  </g>
  <text x="30" y="244" font-size="13" fill="#94A3B8">Simplified from Figure 1 of the NOCA paper.</text>
</svg>
</div>

If the agent is tricked or goes wrong, the paper says code in the sandbox can't get the host's keys, can't reach any target but its own, and can only connect to approved network addresses.[^paper]

## How "prove it" works

The paper walks through one request: export the April 2026 sales report as a PDF, then check that its month and total match the sales dashboard.[^paper]

1. A browser step reads the dashboard and records the total, $184,320.
2. A terminal step checks that the folder exists and the file name is free.
3. A desktop step opens the report and saves the PDF.
4. A terminal step opens the PDF's contents and compares its month and total with the dashboard.

A model called the assessor then goes through the requirements one at a time and names the recorded evidence for each. Ordinary code, outside the model, checks that every requirement has evidence and that the evidence came from a step that really finished. If something is missing, the agent has to go back to work, ask a person, or fail.[^paper]

<div class="diagram" role="img" aria-label="Work produces recorded evidence. The assessor matches evidence to each requirement. If every requirement has evidence the task is done, otherwise the agent goes back to work.">
<svg viewBox="0 0 860 250" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <defs><marker id="nb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 Z" fill="#94A3B8"/></marker></defs>
  <rect width="860" height="250" rx="14" fill="#0B1024"/>
  <g fill="none" stroke="#94A3B8" stroke-width="3" marker-end="url(#nb)"><path d="M190,85 H226"/><path d="M394,85 H430"/><path d="M628,85 H664"/><path d="M531,122 V175 H110 V126"/></g>
  <g font-size="16" font-weight="800" text-anchor="middle">
    <rect x="30" y="50" width="160" height="70" rx="10" fill="#14233F" stroke="#38BDF8" stroke-width="2"/><text x="110" y="91" fill="#7DD3FC">Do a step</text>
    <rect x="230" y="50" width="164" height="70" rx="10" fill="#14233F" stroke="#38BDF8" stroke-width="2"/><text x="312" y="91" fill="#7DD3FC">Record it</text>
    <rect x="434" y="50" width="194" height="70" rx="10" fill="#2A2410" stroke="#FBBF24" stroke-width="2"/><text x="531" y="80" fill="#FBBF24">Evidence for</text><text x="531" y="102" fill="#FBBF24">each requirement?</text>
    <rect x="668" y="50" width="162" height="70" rx="10" fill="#14290F" stroke="#A3E635" stroke-width="2"/><text x="749" y="91" fill="#A3E635">Yes: done</text>
    <text x="320" y="166" fill="#E2E8F0">No: back to work</text>
  </g>
  <text x="30" y="226" font-size="13" fill="#94A3B8">Simplified from Section 3 of the NOCA paper.</text>
</svg>
</div>

## The other guard rails

- **It asks first.** By default, looking at the screen is allowed. Desktop actions that can change something, unfamiliar commands and every browser call need approval.[^paper]
- **An approval covers one action.** If the target has changed since you said yes, that approval no longer counts.[^paper]
- **Old clicks are refused.** If a window moved after the agent looked at the screen, a desktop click based on the old view is rejected.[^paper]
- **It doesn't blindly retry.** If the connection drops halfway through an action, the agent checks what happened, so it doesn't do the same thing twice.[^paper]

Some of these belong to NOCA's own agent. You can also drive the same target with Codex or send commands directly, and then the approvals and the evidence check don't apply.[^paper]

## How well does it do?

Nvidia ran five sets of tests. Every task got one attempt.[^paper]

| Test | Model used | Fully done | Notes |
|---|---|---|---|
| OSWorld 1.0, everyday desktop tasks | Claude Opus 5.5 | 317 of 360 (88.1%) | 90.8% with partial credit |
| OSWorld 2.1, long workflows | Claude Opus 5.5 | 48 of 108 (44.4%) | 83.0% with partial credit |
| WebArena-Verified, websites | Claude Opus 5.5 | 518 of 678 (76.4%) | 134 more tasks weren't run |
| MyPCBench, personal assistant tasks | Claude Opus 4.8 | 63.6% of 184 | 60.3% with GPT-5.6-sol |
| WeaveBench, apps plus command line | Claude Opus 4.7 | 42.1% of 114 | Pass mark is a score of 0.80 |

The long workflows are hard for people too. A skilled person takes a median of about 1.6 hours for each one.[^epoch][^snorkel] Nvidia says NOCA's 83.0% was the highest average partial credit among the leaderboard entries it reviewed on December 2, 2026, although those entries used different setups.[^paper]

The paper warns against comparing the five results with each other, because the models, tools and settings changed between them.[^paper] We found no independent repeat of these tests as of December 23, 2026.

## What the proof check misses

The check confirms that the evidence is real. It doesn't confirm that the evidence supports the claim, and the paper says so directly:

> The evidence gate therefore does not prove that a success claim is correct.[^paper]

Nvidia found cases of this in its own runs. In the website tests, one task "reported success without making the change." In OSWorld 1.0, one task finished even though its own assessment had found the result incomplete.[^paper] Those are two tasks out of more than a thousand across the two tests. They still show why a person should look at work that matters.

There are other gaps:

- **Your account sets the limits.** On the target machine, the agent can do anything its account is allowed to do.[^paper]
- **Trick websites haven't been measured.** A web page can hide instructions meant for an AI. The paper doesn't report how well NOCA resists them and says those experiments are still running.[^paper]
- **Speed cost is unknown.** Nvidia hasn't separately measured how much the extra checks slow a task down.[^paper]

## If you want to try it

You'll need an Apple silicon Mac, a Linux machine, or Windows with WSL2. You also need Docker and an API key for a model. On Mac and Linux, the guide creates a separate Ubuntu desktop for the agent to use. On Windows, you bring your own.[^quickstart]

Our suggestions:

1. Let it use a virtual or spare machine, and keep your everyday computer out of it.
2. Give it a test account with no access to email, banking or work files.
3. Leave approvals on.
4. Start with a job whose result you can check in a minute.
5. Set a spending limit with your model provider.

## Use the idea without installing anything

Whatever AI tool you use, ask for evidence with the result. For example:

> Do the task. Then list each thing I asked for, and next to it show me what proves it's done: the file path, the number you read, or the test output. If you couldn't check something, say so.

The model can still get that list wrong, so open one or two of the items yourself.

For another way to give an agent its own computer, read our [post on Grok's cloud Macs](/blog/2026/12/grok-build-mac-vm-explained/).

## References

[^paper]: Xuelin Li and others, NVIDIA, December 17, 2026. [NVIDIA-Labs Open Computer Agent (NOCA): Secure, Scalable Computer Use](https://arxiv.org/abs/2612.29645), arXiv 2612.29645. The evidence check is in Section 3.4, approvals in Section 3.2, the sales report example in Section 3.7, and the results and failures in Section 9.
[^readme]: NVIDIA. [NOCA code and README](https://github.com/NVIDIA/NOCA), GitHub, read December 23, 2026.
[^quickstart]: NVIDIA. [Run your first NOCA task](https://github.com/NVIDIA/NOCA/blob/main/hosted_docs/docs/quickstart/index.mdx), read December 23, 2026.
[^epoch]: Epoch AI. [OSWorld 2.0 benchmark page](https://epoch.ai/benchmarks/osworld-2), read December 23, 2026.
[^snorkel]: Snorkel AI. [OSWorld 2.1: long-horizon computer-use evaluation](https://snorkel.ai/osworld-2-1-long-horizon-computer-use-evaluation/). Version 2.1 is a bug-fix release with the same 108 workflows.
