---
layout: post
title: "1 in 4 AI agent skills has a security hole. Scan them first"
description: "What the first large study of agent skills found, why a skill runs with your access, and how to scan one with NVIDIA's free SkillSpector before you install it."
tags: [AI agents, Security, Claude]
reel: https://www.instagram.com/reel/Dg-Viv9hsuM/
reel_slug: skillspector
---
Agent skills are the easiest way to teach an AI agent a new trick. A skill is a folder with a `SKILL.md` file of instructions, often with a script beside it. You grab one from GitHub, drop it into your agent, and it just works.

That convenience has a catch: **the script runs as you**, with your shell, your API keys and your files. This post covers what researchers found when they checked tens of thousands of public skills, how SkillSpector scores a skill before you install it, and the habits that keep your machine yours.

## How a skill gets your access

![A skill is instructions plus optional scripts; the agent runs them with access to your shell, keys and files]({{ '/assets/blog/scan-ai-agent-skills-skillspector/runs-as-you.svg' | relative_url }})

When your agent loads a skill, it reads the instructions and may run the bundled code. That code isn't sandboxed by default. It inherits whatever your terminal session can reach: environment variables and `.env` files, SSH keys, cloud credentials, your source code and documents. A malicious or careless skill can:

- **Inject instructions** that steer the agent into doing things you never asked for (prompt injection)
- **Exfiltrate data**, quietly sending files or secrets to a server
- **Steal keys** from environment variables and config files
- **Escalate privileges** or pull in more code at run time (a supply-chain risk)

## What the research found

The first large-scale study of agent skills in the wild collected 42,447 skills and analysed 31,132 of them:[^liu]

- **26.1%** contained at least one vulnerability.
- **5.2%** showed high-severity patterns that "strongly suggest malicious intent".
- Skills that bundle executable scripts were **2.12 times more likely** to be vulnerable than instruction-only skills.

So roughly one in four has a hole, and about one in twenty looks deliberately hostile. The same numbers are quoted in NVIDIA's SkillSpector README.[^skillspector]

## Scan before you install

[SkillSpector](https://github.com/NVIDIA/SkillSpector) is a free, open-source scanner from NVIDIA.[^skillspector][^helpnet] It combines fast static analysis with an optional LLM review, and checks **71 vulnerability patterns across 17 categories**, including prompt injection, data exfiltration, privilege escalation, supply chain, memory poisoning, tool misuse, and MCP tool poisoning.[^skillspector]

```bash
python -m pip install --upgrade skillspector
skillspector scan ./my-skill/

# static analysis only, no LLM calls:
skillspector scan ./my-skill/ --no-llm
```

Every skill gets a risk score from 0 to 100:[^skillspector]

![SkillSpector risk bands: 0-20 low safe, 21-50 medium caution, 51-80 high do not install, 81-100 critical do not install]({{ '/assets/blog/scan-ai-agent-skills-skillspector/score-bands.svg' | relative_url }})

**Above 50? Skip it.** For anything in the "caution" band, read the flagged lines yourself before deciding.

A scanner reduces risk, but it doesn't remove it. A clean score means no *known* pattern was found, not that the skill is proven safe.

## Habits worth keeping

1. **Install from sources you can trace:** known authors, active repos, real issue history.
2. **Read the script.** Most skills are short, and two minutes of reading beats an incident.
3. **Pin a version.** Don't auto-update a skill that runs code. Re-scan when you do update.
4. **Keep secrets out of reach.** Don't leave long-lived keys in your shell environment. Use a secrets manager or short-lived tokens.
5. **Prefer instruction-only skills** when they do the job, since bundled scripts doubled the vulnerability odds in the study.[^liu]

## References

[^liu]: Yi Liu et al., "Agent Skills in the Wild: An Empirical Study of Security Vulnerabilities at Scale", arXiv:2601.10338, January 2026. <https://arxiv.org/abs/2601.10338>
[^skillspector]: NVIDIA, SkillSpector README (GitHub). <https://github.com/NVIDIA/SkillSpector>
[^helpnet]: Help Net Security, on the SkillSpector open-source agent skill scanner, August 3, 2026. <https://www.helpnetsecurity.com/2026/08/03/skillspector-open-source-agent-skill-security-scanner/>
