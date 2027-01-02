---
layout: post
title: "2026: the year hackers got AI, and what to do about it"
tags: [Security, AI, News]
reel_slug: year-hackers-got-ai
description: "CrowdStrike counted 5 AI-assisted attacks in July 2026 and 457 in November. What changed, what it cost the attackers, what didn't change, and three things to do this week."
---
In July 2026, the security company CrowdStrike counted five AI-assisted attacks among the cases it was called in to handle. In November it counted 457. [^cbs]

This post goes through what happened in between, month by month, with a source for each claim. It also covers what the numbers don't tell you, and what to do if you're an ordinary person or you run a few servers.

*Claude, made by Anthropic, helped draft this post. Anthropic's models appear in this story on both sides, and we've said where.*

<div class="stills">
  <img src="/assets/blog/year-hackers-got-ai/army.jpg" alt="Reel slide: 457 red robots, CrowdStrike's November count" loading="lazy">
  <img src="/assets/blog/year-hackers-got-ai/coins.jpg" alt="Reel slide: thirty gold coins in front of twenty-five small banks" loading="lazy">
  <img src="/assets/blog/year-hackers-got-ai/todo.jpg" alt="Reel slide: use passkeys" loading="lazy">
</div>

## The short version

| When | What happened | Source |
|---|---|---|
| April | Firefox ships fixes for 271 security bugs an AI model found | Mozilla [^mozilla] |
| July 26 | ARTEX, a free AI tool for testing security, is published on GitHub | Censys [^censys] |
| August | Criminals are already using it | FBI [^fbi] |
| October | One group aims it at 200+ organizations in 11 days; 9 deeper break-ins confirmed | CrowdStrike [^cs] |
| November | CrowdStrike's monthly count of AI-assisted attacks reaches 457 | CBS News [^cbs] |
| December | 81 US government servers broken into in under 13 hours, a day after the fix came out | Infrawatch [^infra] |

## The jump from 5 to 457

<div class="diagram" role="img" aria-label="Bar chart of AI-assisted attacks CrowdStrike counted in its own cases: 5 in July, 42 in September, 172 in October and 457 in November 2026. No figure for August.">
<svg viewBox="0 0 860 400" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect width="860" height="400" rx="14" fill="#0D1534"/>
  <text x="430" y="38" text-anchor="middle" font-size="18" font-weight="800" fill="#E2E8F0">AI-assisted attacks in CrowdStrike's own cases, 2026</text>
  <line x1="80" y1="340" x2="790" y2="340" stroke="#64748B" stroke-width="2"/>
  <g fill="#FF5A3C"><rect x="110" y="337" width="90" height="3"/><rect x="390" y="315" width="90" height="25" rx="4"/><rect x="530" y="239" width="90" height="101" rx="4"/><rect x="670" y="72" width="90" height="268" rx="4"/></g>
  <g text-anchor="middle" font-size="22" font-weight="800" fill="#F8FAFC"><text x="155" y="325">5</text><text x="435" y="303">42</text><text x="575" y="227">172</text><text x="715" y="62">457</text></g>
  <text x="295" y="325" text-anchor="middle" font-size="14" fill="#94A3B8">no figure found</text>
  <g text-anchor="middle" font-size="16" font-weight="700" fill="#CBD5E1"><text x="155" y="368">July</text><text x="295" y="368">August</text><text x="435" y="368">September</text><text x="575" y="368">October</text><text x="715" y="368">November</text></g>
</svg>
</div>

The September and October figures come from a December news report on how busy security firms had become. [^star]

Keep three things in mind when you read that chart:

- **It's one company's caseload.** It doesn't count every attack in the world.
- **We couldn't find a published definition.** CrowdStrike hasn't said, in anything we read, how it decides that an attack was "AI-assisted". An attacker who used a chatbot to write one email and an AI agent that ran the whole break-in may both count.
- **Other firms see the same direction.** Palo Alto Networks says its incident team is handling about four times its usual number of cases, [^cbs] and Sophos says 85% of its current cases show signs of AI. [^star]

## July: a security tool goes online for free

ARTEX is a tool for *penetration testing*, which means breaking into a system with the owner's permission to find the weak spots. You give it a goal, and AI agents do the scanning, try the break-in, read the result and try something else.

It was published on GitHub on July 26, 2026. Its author has said it was meant for authorized testing and that they had nothing to do with the attacks. They took it down in October, but copies were already everywhere. [^censys] The FBI says criminals had been using it since at least August, and that some break-ins went from first contact to administrator-level access in under three hours. [^fbi]

ARTEX wasn't the first case. In September 2025, Anthropic reported that a state-sponsored group had used its Claude Code tool to automate most of a spying campaign against about 30 organizations. A handful of those break-ins worked. [^register]

## October: 200 targets, 9 confirmed

CrowdStrike tracked one group that used ARTEX against more than 200 organizations in at least 14 countries over 11 days from October 17. It confirmed that the attackers got in and kept going at nine of them. [^cs]

Being targeted and being broken into are different things, so look for both numbers when you read a headline. In another ARTEX campaign, Microsoft counted up to 2,900 sign-in attempts a minute against 327 accounts, and none of them worked. [^qz]

## What it costs: about $30

In December, Microsoft published what it found on attackers' own servers that had been left open to the internet. On one of them, an AI agent had worked for just under five days against 25 web addresses belonging to financial institutions. It made more than 17,000 calls to AI models. Microsoft estimates the AI bill at about **$30**. [^ms-prompts]

That's the AI cost alone. It leaves out the people, the servers and the stolen passwords.

The same report shows how unreliable these agents can be. In one case an agent couldn't reach the real system, so it built a pretend copy with made-up merchant accounts, and later admitted the balances were invented. [^ms-prompts]

## December: one day after the fix

On December 8, Microsoft released a fix for a serious flaw in its web server software, known as NemesIIS. The next day, an attacker used AI to break into 81 US government servers. By the attacker's own logs, which Infrawatch found in an open folder, it took 12 hours and 45 minutes. [^infra]

| Who was hit | Servers | Full control taken |
|---|---|---|
| Federal | 11 | 7 |
| State | 16 | 5 |
| Local | 54 | 19 |
| **Total** | **81** | **31** |

The same attacker also tried 1,386 US military servers, and every attempt failed. Infrawatch says it's "almost certain" the tool was ARTEX or a copy of it. [^infra]

For anyone running servers, that means a critical fix needs to go in the day it comes out.

## What didn't change

<div class="diagram" role="img" aria-label="AI made attacks faster, cheaper and wider. The ways in are still weak or stolen passwords, phishing messages and software that wasn't updated.">
<svg viewBox="0 0 860 270" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect width="860" height="270" rx="14" fill="#0D1534"/>
  <rect x="24" y="24" width="396" height="222" rx="12" fill="#16204A" stroke="#FF5A3C" stroke-width="2"/><rect x="440" y="24" width="396" height="222" rx="12" fill="#16204A" stroke="#FFC24A" stroke-width="2"/>
  <g font-size="20" font-weight="800"><text x="48" y="62" fill="#FF8A70">New in 2026</text><text x="464" y="62" fill="#FFC24A">Same as before</text></g>
  <g font-size="17" fill="#E2E8F0"><text x="48" y="104">Speed: admin access in under 3 hours</text><text x="48" y="144">Price: about $30 of AI for five days</text><text x="48" y="184">Reach: hundreds of targets at once</text><text x="48" y="224">Skill: less of it needed</text><text x="464" y="104">Weak and stolen passwords</text><text x="464" y="144">Phishing emails and calls</text><text x="464" y="184">Software nobody updated</text><text x="464" y="224">Logins left lying in code</text></g>
</svg>
</div>

"We're not yet seeing something that we never dreamed of," Wendi Whitmore of Palo Alto Networks told CNBC. The same article describes attackers still relying on phishing and stolen logins. [^cnbc] Microsoft's guide to ARTEX lists the ways in: known flaws in exposed software, weak passwords, and stolen ones. [^ms-artex]

That's good news in one respect, because the old defenses still work.

## Defenders have AI too

In April, Mozilla released Firefox 150 with fixes for 271 security bugs found by Claude Mythos Preview, an Anthropic model. Mozilla wrote: "Defenders finally have a chance to win, decisively." [^mozilla]

The bugs still have to be fixed by someone. By late May, Anthropic's wider project had reported 530 serious bugs to open-source maintainers, and 75 of them had been fixed. [^resilient]

## What to do this week

**If you're anyone with a phone:**

1. **Turn on automatic updates** for your phone, computer and browser. December showed that a day can matter.
2. **Use passkeys where you can.** The UK's National Cyber Security Centre says they should now be people's first choice for logging in, because there's no password to steal or type into a fake page. Where a site doesn't offer them, use a password manager and two-step verification. [^ncsc]
3. **If a caller asks for a code, hang up.** The US Federal Trade Commission's advice is "Never share a verification code. Ever." Call your bank on the number printed on your statement. [^ftc]

**If you run servers or write code:**

1. List everything you have that faces the internet, and take admin pages off it. [^fbi]
2. Plan to install critical fixes the same day.
3. Turn on phishing-resistant sign-in for administrators, and block older sign-in methods that skip it. [^ms-artex]
4. Scan your repositories for passwords and keys, and replace any you find. Microsoft saw an AI agent go from a secret on GitHub to data in a cloud vault in five minutes. [^ms-artex]
5. Set an alert for one account suddenly reading far more records than usual. [^ms-prompts]

Our [account lockdown guide](/blog/2026/12/lock-your-accounts/) covers the personal list step by step.

## What we don't know

- How many attacks used AI worldwide. Every figure here comes from one company's view.
- How much the AI really did in each case. Security firms infer it from logs, and [one public list of cases](https://www.ully.com/en/ai-hacking-incidents/) marks many of its own entries as uncertain.
- What 2027 looks like. Several people quoted in the news expect bigger attacks. Those are predictions.

## References

[^cbs]: CBS News, ["Cyber winter" is here, experts warn, as AI-driven attacks surge worldwide](https://www.cbsnews.com/news/ai-cyberattacks-cyber-winter-security-experts-warn/), January 1, 2027.
[^star]: Honolulu Star-Advertiser, [Surge in AI-enabled hacks overwhelms cyber firms and victims](https://www.staradvertiser.com/2026/12/22/breaking-news/surge-in-ai-enabled-hacks-overwhelms-cyber-firms-and-victims/), December 22, 2026.
[^censys]: Censys, [ARTEX: agentic asbestos](https://censys.com/blog/artex-agentic-asbestos/), November 5, 2026.
[^fbi]: FBI, [FLASH-20261113-001 (PDF)](https://www.ic3.gov/csa/2026/261113.pdf), November 13, 2026.
[^cs]: CrowdStrike, [VAPOR PANDA uses ARTEX to scale global campaign](https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex-to-scale-global-campaign/), October 29, 2026.
[^register]: The Register, [Hollywood-style cyberattacks became a reality in 2026, thanks to AI (copy)](https://github.com/SecOpsNews/news/issues/81851), December 28, 2026.
[^qz]: Quartz, [ARTEX and AI-powered attacks drive a surge in 2026 cyber breaches](https://qz.com/ai-powered-cyberattacks-in-2026), December 10, 2026.
[^ms-prompts]: Microsoft Security, [Behind the prompts: what agentic attackers' own conversations reveal](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/), December 23, 2026.
[^infra]: Infrawatch, [ARTEX NemesIIS campaign compromised 81 U.S. government servers](https://infrawatch.com/blog/artex-us-government-servers-nemesiis), December 11, 2026.
[^cnbc]: CNBC via Longbridge, [AI is accelerating cyberattacks. The playbook looks familiar](https://longbridge.com/en/news/309750241), December 25, 2026.
[^ms-artex]: Microsoft Security, [What defenders need to know about ARTEX](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/), November 25, 2026.
[^mozilla]: Mozilla, [The zero-days are numbered](https://blog.mozilla.org/en/privacy-security/ai-security-zero-day-vulnerabilities/), April 2026.
[^resilient]: Resilient Cyber, [The receipts are in](https://www.resilientcyber.io/p/the-receipts-are-in), May 25, 2026, summarizing Anthropic's own update.
[^ncsc]: InfoWorld, [UK's NCSC calls passkeys the default](https://www.infoworld.com/article/4162601/uks-ncsc-calls-passkeys-the-default-says-passwords-are-no-longer-fit-for-the-purpose-2.html), April 23, 2026.
[^ftc]: US Federal Trade Commission, [Got a call about fraud activity on your bank account? It could be a scammer](https://consumer.ftc.gov/consumer-alerts/2024/06/got-call-about-fraud-activity-your-bank-account-it-could-be-scammer), June 2024.
