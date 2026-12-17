---
layout: post
title: "1 in 4 AI agent skills has a security hole. Scan them first"
tags: [AI agents, Security, Claude]
reel: https://www.instagram.com/reel/Dg-Viv9hsuM/
reel_slug: skillspector
---
Agent skills are the easiest way to teach an AI agent a new trick: a `SKILL.md` with instructions, often with a script beside it. Grab one from GitHub, drop it in, done.

Here's the catch: **that script runs as you.** Your shell, your API keys, your files.

## The numbers

Researchers checked more than 31,000 public skills (Liu et al., 2026, via the SkillSpector README):

- **26%** had a vulnerability
- about **5%** looked likely malicious

## Scan before you install

[SkillSpector](https://github.com/NVIDIA/skillspector) is a free, open-source scanner from NVIDIA. It looks for prompt injection, data leaks and key theft, and gives each skill a risk score from 0 to 100.

```bash
pip install skillspector
skillspector scan ./my-skill
```

**Above 50? Skip it.** Below that, still read the script before you run it. It takes a minute, and it's your machine.

## A habit worth keeping

- Install skills from people and repos you can trace.
- Pin a version; don't auto-update a skill that runs code.
- Re-scan when a skill updates.
