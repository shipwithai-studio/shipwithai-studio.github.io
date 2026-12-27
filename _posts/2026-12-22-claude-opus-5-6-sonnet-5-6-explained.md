---
layout: post
title: "Claude Opus 5.6 and Sonnet 5.6 explained: what got better, what didn't, which to use"
description: "Anthropic says its two new Claude models are better at coding, analysis and design, with strong safeguards. We checked each claim against the numbers, including the places where the new models lose."
tags: [Claude, AI models, AI coding]
reel_slug: claude-opus-sonnet-5-6
---
On December 21, 2026, Anthropic launched Claude Opus 5.6 and Claude Sonnet 5.6. Its launch post calls them "two much more intelligent models for coding, analysis, and design, with strong safeguards in high-risk areas."[^tweet]

That sentence makes four claims. This post checks them one at a time, then covers where the new models fall short and which one to pick. It's the long version of our reel.

*Claude helped draft this post, and Anthropic makes Claude. We've marked which numbers are Anthropic's own and which come from outside.*

<div class="stills">
  <img src="/assets/blog/claude-opus-sonnet-5-6/hook.jpg" alt="Reel slide: same jigsaw, old Claude 0 out of 5, new Claude 5 out of 5." loading="lazy">
  <img src="/assets/blog/claude-opus-sonnet-5-6/coding.jpg" alt="Reel slide: coding jumped, Opus 5.6 at 56% and Sonnet 5.6 at 47% on FrontierCode 2.0." loading="lazy">
  <img src="/assets/blog/claude-opus-sonnet-5-6/short.jpg" alt="Reel slide: where they fall short, long office tasks and automation." loading="lazy">
</div>

## The short answer

| Claim | What the numbers say | Who measured it |
|---|---|---|
| Better at coding | Large jump for both models | Anthropic |
| Better at analysis | Sonnet caught 94% of planted errors, up from 65% | An outside tester Anthropic doesn't name |
| Better at design | Opus finished a jigsaw its predecessor couldn't; Sonnet fixed 34% more design bugs | Anthropic |
| Strong safeguards | Stricter, and some normal work gets caught | Anthropic's estimates, plus user reports |
| Better at everything? | No. Both scored lower on long office-style work | Artificial Analysis (independent) |

## Coding: the biggest jump

FrontierCode 2.0 is a test of agentic coding, where the model works through a programming task by itself. At medium effort, Opus went from 31% to 56% and Sonnet from 15% to 47%.[^launch]

<div class="diagram" role="img" aria-label="FrontierCode 2.0 at medium effort. Opus 5.5 31 percent, Opus 5.6 56 percent. Sonnet 5.5 15 percent, Sonnet 5.6 47 percent.">
<svg viewBox="0 0 860 300" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect width="860" height="300" rx="14" fill="#0B1024"/>
  <text x="30" y="38" font-size="17" font-weight="800" fill="#E2E8F0">FrontierCode 2.0 score, medium effort</text>
  <g font-size="16" font-weight="700" fill="#E2E8F0">
    <text x="30" y="85">Opus 5.5</text><rect x="150" y="64" width="186" height="30" rx="6" fill="#334155"/><text x="350" y="85">31%</text>
    <text x="30" y="127">Opus 5.6</text><rect x="150" y="106" width="336" height="30" rx="6" fill="#F97316"/><text x="500" y="127">56%</text>
    <text x="30" y="189">Sonnet 5.5</text><rect x="150" y="168" width="90" height="30" rx="6" fill="#334155"/><text x="254" y="189">15%</text>
    <text x="30" y="231">Sonnet 5.6</text><rect x="150" y="210" width="282" height="30" rx="6" fill="#2DD4BF"/><text x="446" y="231">47%</text>
  </g>
  <text x="30" y="278" font-size="13" fill="#94A3B8">Reported by Anthropic, December 21, 2026. Bars are to scale.</text>
</svg>
</div>

The cost moved in different directions. Anthropic says Opus 5.6 got its score at a lower cost per attempt than Opus 5.5. Sonnet 5.6 costs more per attempt than Sonnet 5.5 at the same setting, $0.59 against $0.37.[^launch]

Against rivals at their listed settings, Anthropic's table puts Opus 5.6 at 57.6% on FrontierCode, GPT-6.3 Astra at 44.1% and Gemini 4 Neon at 46.2%. On Terminal-Bench 4.1, the same three score 73.0%, 67.3% and 65.2%.[^launch]

## Analysis: 540 pages, with mistakes planted inside

An outside tester gave Sonnet 5.6 a 540-page set of company documents to audit. It found 94% of the planted errors. Sonnet 5.5 found 65%.[^launch]

That still means it missed about 1 in 17. If you use it for contracts or accounts, treat it as a strong first pass and have a person check what matters.

Independent testing points the same way on made-up answers. On Artificial Analysis' AA-Omniscience test, Opus 5.6's hallucination rate fell to 31% from 50% for Opus 5.5. Gemini 4 Neon is much lower, at 14%.[^officechai]

## Design: it builds pictures by writing code

Opus 5.6 isn't an image or video model. It makes visuals by writing software that draws them, which is how it produces web pages, 3D models and even video.[^siliconangle] Both models also support Claude 3D Builds, a new way to describe an object, refine the model and export it for building or 3D printing.[^siliconangle]

The clearest before-and-after is a jigsaw. Anthropic had both Opus versions solve one on a computer, with the same time limit and no guide image. Opus 5.6 finished all five runs in 13 to 17 minutes. Opus 5.5 finished none.[^launch] It's a small test, five runs of one task, but it shows the change in how well the model sees where things go.

For Sonnet, Anthropic says it fixed 34% more design bugs than Sonnet 5.5.[^launch]

Developer Simon Willison asked Opus 5.6 to animate an airport's terminals into a stomping robot. He wrote that it took the physics in his prompt "*very* seriously."[^simon]

## Safeguards: stricter, with false alarms

Both models run filters that watch for risky requests. A caught request usually goes to an older Claude model. Blocked images are simply refused.[^launch]

<div class="diagram" role="img" aria-label="A request reaches the filter. Most go to the new model. A small share goes to an older model, and blocked images are refused.">
<svg viewBox="0 0 860 270" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <defs><marker id="ar" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 Z" fill="#94A3B8"/></marker></defs>
  <rect width="860" height="270" rx="14" fill="#0B1024"/>
  <g fill="none" stroke="#94A3B8" stroke-width="3" marker-end="url(#ar)">
    <path d="M200,130 H290"/><path d="M450,115 C500,80 510,60 555,60"/><path d="M450,130 H555"/><path d="M450,145 C500,180 510,205 555,205"/>
  </g>
  <g font-size="16" font-weight="800" text-anchor="middle">
    <rect x="30" y="100" width="170" height="60" rx="10" fill="#14233F" stroke="#E2E8F0" stroke-width="2"/><text x="115" y="136" fill="#E2E8F0">Your request</text>
    <rect x="295" y="100" width="155" height="60" rx="10" fill="#14233F" stroke="#F97316" stroke-width="2"/><text x="372" y="136" fill="#FDBA74">Filter</text>
    <rect x="560" y="32" width="270" height="56" rx="10" fill="#0F2A2A" stroke="#2DD4BF" stroke-width="2"/><text x="695" y="66" fill="#2DD4BF">New model answers (most)</text>
    <rect x="560" y="102" width="270" height="56" rx="10" fill="#14233F" stroke="#F97316" stroke-width="2"/><text x="695" y="136" fill="#FDBA74">Older model answers</text>
    <rect x="560" y="177" width="270" height="56" rx="10" fill="#2A1420" stroke="#EF4444" stroke-width="2"/><text x="695" y="211" fill="#F87171">Refused (harmful images)</text>
  </g>
  <text x="30" y="255" font-size="13" fill="#94A3B8">Simplified from Anthropic's launch post.</text>
</svg>
</div>

| Area | What gets caught | Share of sessions (Anthropic's estimate) |
|---|---|---|
| Biology | Some advanced research, such as virology and toxicology | Under 0.5% |
| Cybersecurity | Malware analysis, penetration testing, reverse engineering | Under 0.5% |
| Codebreaking and related maths | Most cryptography and number theory research | Under 0.1% |
| AI pretraining (Opus only) | Work on training data, tokenizers and model architectures | Under 0.1% |
| Harmful images | Adult and nonconsensual images | Under 0.1% |

Secure software development, health questions and maths coursework should work as usual.[^launch]

Early users are hitting false alarms. One Hacker News poster said Opus 5.6 stopped while researching their family tree, and a commenter there said it refused to look at crash logs and to change a VAT number on an invoice.[^family] These are individual reports, so they can't tell us how common the problem is. Anthropic says the filters are "conservative" and "might prevent some users from doing valuable work."[^launch]

If a normal request gets caught, use the older model for that step, or try Sonnet 5.6 if the topic is AI pretraining, since only Opus has that filter. Security defenders can apply to Anthropic's Cyber Verification Program.[^launch]

### The argument over the pretraining block

Blocking AI pretraining research has been the most disputed part of the launch. Hugging Face CEO Clément Delangue called it "a very bad decision that makes the world much more unsafe." Critics also called it anticompetitive and pointed out that Anthropic's own researchers aren't covered.[^siliconangle] Co-founder Sam McCandlish wrote before launch, "We expect this approach to be unpopular."[^quartz]

Anthropic says it still thinks the block is right. It also says it has delayed its own next major pretraining run by at least six weeks.[^launch]

## Where they fall short

- **Long office-style work.** On AA-Briefcase, an independent test of this kind of task, Opus went from 1,789 to 1,758 and Sonnet from 1,804 to 1,732. The Opus drop is small but outside the test's margin of error.[^officechai]
- **Automation.** On AutomationBench 1.5, Gemini 4 Neon scores 71% and Opus 5.6 scores 63%. This is in Anthropic's own table.[^launch]
- **Reading dense PDFs, for Sonnet.** On the GDP.pdf test, Sonnet fell from 44% to 39%, while Opus rose from 39% to 42%.[^officechai]

Overall, Opus 5.6 still ranks first on the Artificial Analysis Intelligence Index with 65, ahead of Claude Fable 5.2 at 62 and GPT-6.3 Astra at 61. Sonnet 5.6 scores 59.[^officechai]

## Which one should you use?

| | Sonnet 5.6 | Opus 5.6 |
|---|---|---|
| Best for | Everyday work and high volume | Long, hard jobs |
| In the Claude app | Default on the free plan | Paid plans |
| API price per million tokens | $2 in, $10 out[^sonnetdocs] | $4 in, $20 out[^opusdocs] |
| Context window | 1 million tokens[^sonnetdocs] | 1 million tokens[^opusdocs] |

Prices per token are the same as the previous versions.[^quartz] Your bill can still change, because the models use a different number of tokens per task.

Before you switch, take a task the old model got wrong, run it on the new one and check the answer yourself. If your work is mostly long office documents, compare old and new side by side first, since that's where both slipped.

For setting up your coding agent well, read our [starter pack post](/blog/2026/12/onboard-your-ai-coding-agent/).

## References

[^tweet]: Claude on X, December 21, 2026. [Launch post](https://x.com/claudeai/status/2135097185549070631).
[^launch]: Anthropic, December 21, 2026. [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6). Unless we say otherwise, these are Anthropic's own tests.
[^officechai]: OfficeChai, December 2026, reporting Artificial Analysis results. [Claude Opus 5.6 Tops Artificial Analysis Intelligence Index With 3-Point Lead Over Fable 5.2](https://officechai.com/ai/claude-opus-5-6-tops-artificial-analysis-intelligence-index-with-3-point-lead-over-fable-5-2/). The Decoder reports [the same regressions](https://the-decoder.com/anthropic-launches-claude-opus-5-6-and-sonnet-5-6-with-improved-computer-use-and-spatial-reasoning/).
[^siliconangle]: SiliconANGLE, December 21, 2026. [Anthropic ships Claude Opus 5.6 and Sonnet 5.6 amid backlash over its pretraining block](https://siliconangle.com/2026/12/21/anthropic-ships-claude-opus-5-6-and-sonnet-5-6-amid-backlash-over-its-pretraining-block/).
[^quartz]: Quartz, December 2026. [Anthropic launches Claude Opus 5.6 and Sonnet 5.6 amid backlash](https://qz.com/anthropic-claude-opus-sonnet-5-6-launch-safeguards-122126).
[^simon]: Simon Willison, December 21, 2026. [Post on Claude 5.6](https://simonwillison.net/2026/Dec/21/claude-5-6/).
[^family]: Hacker News, December 22, 2026. [Anthropic and Opus 5.6 safeguards block researching your own family tree](https://news.ycombinator.com/item?id=51000903).
[^opusdocs]: Claude Platform Docs. [Claude Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/overview).
[^sonnetdocs]: Claude Platform Docs. [Claude Sonnet 5.6](https://platform.claude.com/docs/en/models/sonnet-5-6/overview).
