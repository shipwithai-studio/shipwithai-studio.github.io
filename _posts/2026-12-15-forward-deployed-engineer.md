---
layout: post
title: "Forward deployed engineer: AI's hottest job right now"
description: "What a forward deployed engineer does, how it differs from a software engineer, what it pays, who is hiring, and how to make the jump. Every number sourced."
tags: [Careers, AI]
reel: https://www.instagram.com/reel/Dg_D7YQs0Yv/
reel_slug: forward-deployed-engineer
---
There's an AI job most engineers can't name yet, and it pays about $40K more than a typical software engineering role: the **forward deployed engineer**, or FDE.

AI companies have the models. What they're short of is people who can make those models work inside a real company, with its messy data, old systems and security reviews. That's the FDE's job.

## Where the role came from

The role was created at Palantir in the early 2010s, where FDEs were called **"Deltas"**. Palantir framed the difference neatly: a regular developer works on "one capability, many customers", while a Delta works on "one customer, many capabilities". Until around 2016, Palantir had more FDEs than regular software engineers.[^pragmatic]

![A software engineer builds one capability for many customers; a forward deployed engineer solves many problems for one customer]({{ '/assets/blog/forward-deployed-engineer/roles.svg' | relative_url }})

## What an FDE actually does

An FDE is a software engineer embedded with a customer. They work out what actually needs building, build it on the customer's own infrastructure, and feed what they learn back into the core product. At Palantir, roughly a quarter of an FDE's time is spent on site with customers.[^pragmatic]

A Palantir job listing quoted by Fortune puts it this way: "your responsibilities look similar to those of a startup CTO". A single day can include architecture discussions, large-scale data work, building a custom web app, and talking to the customer's executives.[^fortune]

| | Software engineer | Forward deployed engineer |
|---|---|---|
| Starts from | A roadmap ticket | A customer's messy, ambiguous problem |
| Builds | One feature for many customers | Many solutions for one customer |
| Works in | Your company's codebase | The customer's real systems and data |
| Judged on | Features shipped | Customer outcomes |
| Also does | Code review, design docs | Discovery, communication, owning the relationship |

## Why it's booming

**Demand.** Job postings for forward-deployed engineers rose **more than 1,000%** from January to August 2026, compared with the same months of 2025, and more than **4,600%** compared with 2023, according to Lightcast data. Tech job postings overall grew 13% over the same period.[^fortune]

**Pay.** The median advertised salary for FDEs was **more than $188,000**, against roughly **$145,000** for traditional software engineers, also from Lightcast data (shared by Dice). That's a gap of about $43K.[^fortune]

**Who's hiring.** Microsoft, Meta, Google, OpenAI and Anthropic all had FDE openings, and Palantir had about four dozen.[^fortune] But a December 2026 snapshot of 99 US "forward deployed" job ads found that most were *not* at AI labs:[^fwmba]

- 39 at AI-native and software startups
- 24 at consultancies and staffing firms (for example Deloitte, EY and Capgemini)
- 23 at established companies outside software (for example Boeing, Target and United Airlines)
- 8 at Google, Microsoft and Meta
- 5 at frontier labs and AI infrastructure companies

## One title, two jobs

Read the job description carefully. A former Palantir FDE writing in CIO points out that "FDE" now covers two different roles:[^cio]

- **Product builder:** discovers what to build and writes real software for the customer. This is the Palantir original.
- **Platform operator:** configures the core platform, manages the account and drives adoption. That's closer to technical customer success, and it's what most startups mean by FDE.

Neither is better. They just suit different people.

## Want to make the jump?

You'll enjoy the role if you:

- like talking to users as much as writing code
- are comfortable starting from an ambiguous problem with no spec
- can work in someone else's codebase, data and security rules
- get a kick out of seeing your work used the same week you build it

**Good preparation:** build an end-to-end AI integration against a real, messy data source. Get comfortable with evals, retrieval and agent tooling such as MCP servers. And practise explaining technical trade-offs to non-engineers.

Feature work or customer work: which would you pick?

## References

[^pragmatic]: The Pragmatic Engineer, on forward deployed engineers. <https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers>
[^fortune]: Fortune, on forward-deployed engineers as a fast-growing six-figure job, September 3, 2026 (Lightcast data). <https://fortune.com/2026/09/03/forward-deployed-engineers-fast-growing-six-figure-silicon-valley-job-integrate-ai-with-customers-tech-careers-palantir/>
[^fwmba]: FourWeekMBA, analysis of 99 US forward deployed job ads, December 2026. <https://fourweekmba.com/ai-only-5-of-99-forward-deployed-job-ads-were-at-ai-labs/>
[^cio]: Kabir Sial, CIO, on the two different roles called FDE, August 7, 2026. <https://www.cio.com/article/4206312/there-are-two-completely-different-roles-called-fde.html>
