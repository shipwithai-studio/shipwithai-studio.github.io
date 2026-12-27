---
layout: post
title: "PaperCut zero-day: what schools and offices should do before the fix"
tags: [Security, AI, News]
reel_slug: papercut-zero-day
description: "Attackers are targeting PaperCut NG and MF print servers through flaws with no fix until December 28, 2026. Who is affected, what to do now, how to check a server, and what we know about the AI claim."
---
On December 24, 2026, PaperCut told customers that attackers are targeting its NG and MF print servers through security flaws that don't have a fix yet. [^papercut] [^thn] A flaw that is attacked before a fix exists is called a *zero-day*. The fix is due on December 28 at 3 PM Pacific. [^tenable]

PaperCut is the software many schools and offices use to manage printing. In 2023 the company said it had 100 million users across 100,000 organisations. [^users] Only some of those run a server that attackers can reach, and that is what decides how urgent this is for you.

*Claude, made by Anthropic, helped draft this post. PaperCut credits Anthropic with spotting these attacks, so we've marked which claims come from PaperCut.*

<div class="stills">
  <img src="/assets/blog/papercut-zero-day/hook.jpg" alt="Reel slide: Take it off the internet. No fix yet." loading="lazy">
  <img src="/assets/blog/papercut-zero-day/reach.jpg" alt="Reel slide: a server open to the internet gets reached, one behind a firewall doesn't" loading="lazy">
  <img src="/assets/blog/papercut-zero-day/ask.jpg" alt="Reel slide: ask IT one question" loading="lazy">
</div>

## The short version

| If you... | Do this |
|---|---|
| Run PaperCut NG or MF, and it can be reached from the internet | Block internet access now, check for signs of a break-in, and install the fix on December 28 |
| Run it on an internal network only | You still need the fix. Plan to install it when it ships [^tenable] |
| Run version 24 or older | Move to version 26 now, then install the new release. Older versions won't get this fix [^tenable] |
| Use PaperCut Hive, Pocket, Mobility Print or Print Deploy | PaperCut says these aren't affected [^certfr] |
| Only print at school or work | Nothing to change on your own printer. Ask your IT team whether the PaperCut server can be reached from the internet |

## Which versions need the fix

| Version you have | Version you need |
|---|---|
| 26.0.7 or earlier 26.x | 26.0.8 |
| 25.0.14 or earlier 25.x | 25.0.15 |
| 24 or earlier | 26.0.8 (no fix is planned for these versions) |

The versions from PaperCut's December 10 update, 26.0.7 and 25.0.14, don't include all of the coming fixes. Being up to date today isn't enough. [^certfr]

PaperCut hasn't published CVE numbers, the usual ID tags for flaws, or technical details. It says those will come with the update. [^certfr]

## Why the internet connection matters

The attacks PaperCut knows about target servers that can be reached from the internet. [^certfr] Its advice is to block incoming internet connections until the fix is installed.

<div class="diagram" role="img" aria-label="Before: the internet reaches the PaperCut server directly or through a reverse proxy. After: the firewall blocks internet traffic, and staff connect through a VPN.">
<svg viewBox="0 0 880 330" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <defs><marker id="pr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 Z" fill="#F43F5E"/></marker><marker id="pg" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 Z" fill="#22C55E"/></marker></defs>
  <rect x="10" y="10" width="415" height="310" rx="16" fill="#0F1A33" stroke="#F43F5E" stroke-width="2"/>
  <rect x="455" y="10" width="415" height="310" rx="16" fill="#0F1A33" stroke="#22C55E" stroke-width="2"/>
  <g text-anchor="middle" font-size="19" font-weight="800"><text x="217" y="46" fill="#FB7185">Still exposed</text><text x="662" y="46" fill="#4ADE80">Blocked until patched</text></g>
  <g fill="#1B2747" stroke="#64748B" stroke-width="2"><rect x="30" y="80" width="110" height="64" rx="10"/><rect x="160" y="180" width="120" height="64" rx="10"/><rect x="295" y="80" width="112" height="64" rx="10"/><rect x="475" y="80" width="110" height="64" rx="10"/><rect x="475" y="190" width="110" height="64" rx="10"/><rect x="740" y="80" width="112" height="64" rx="10"/></g>
  <rect x="644" y="70" width="26" height="84" rx="5" fill="#C2683F"/>
  <g fill="none" stroke-width="4"><path d="M142,112 H290" stroke="#F43F5E" marker-end="url(#pr)"/><path d="M85,146 V212 H155" stroke="#F43F5E" marker-end="url(#pr)"/><path d="M282,212 H350 V149" stroke="#F43F5E" marker-end="url(#pr)"/><path d="M587,112 H638" stroke="#F43F5E" marker-end="url(#pr)"/><path d="M587,222 H796 V149" stroke="#22C55E" marker-end="url(#pg)"/></g>
  <g text-anchor="middle" font-size="15" font-weight="700" fill="#E2E8F0"><text x="85" y="117">Internet</text><text x="220" y="217">Reverse proxy</text><text x="351" y="117">PaperCut</text><text x="530" y="117">Internet</text><text x="530" y="227">Your staff</text><text x="796" y="117">PaperCut</text><text x="657" y="176" fill="#FDBA74">Firewall</text><text x="690" y="212" fill="#4ADE80">VPN</text></g>
  <g text-anchor="middle" font-size="15" fill="#CBD5E1"><text x="217" y="290">A proxy still passes traffic to the server</text><text x="662" y="290">Remote staff connect through the VPN</text></g>
</svg>
</div>

Two shortcuts don't count. A reverse proxy, a middleman that forwards web traffic, still leaves the server reachable. Changing the port or hiding the address doesn't protect it either. [^certfr]

## What to do now if you run it

1. **Block incoming internet connections** to the PaperCut Application Server at the firewall. Include anything that passes through a reverse proxy. [^certfr]
2. **Use a VPN** for remote management and remote access. [^certfr]
3. **Move off version 24 or older** to version 26. [^tenable]
4. **Check the server** against the list below.
5. **Book time on December 28** to install 26.0.8 or 25.0.15. The release is planned for 3 PM Pacific, which is 23:00 UTC, or 10 AM on December 29 in Sydney. [^cybersixt]

## Signs to look for

PaperCut's list, as published by France's government cyber agency, CERT-FR: [^certfr]

- Admin or user accounts your team doesn't recognise
- Log entries showing accounts created and then deleted, or unexpected changes to admin rights
- Scan actions, Site Server changes or settings nobody on your team made
- Plugin files you didn't install in `[install dir]/server/lib-ext/`
- A `server.log` file that is missing, cut short or edited
- Service restarts nobody can explain
- Connections from the server to unfamiliar addresses
- Alerts from your security tools that involve the PaperCut server

If you find any of these, installing the fix won't be enough. The advice is to secure your backups, wipe and rebuild the Application Server, and restore a backup from before the suspicious activity. [^tenable] A clean log doesn't prove a clean server, because an edited log is one of the signs. [^socradar]

## Why the day it ships matters

Once a fix is public, attackers can compare the old and new versions to work out what was wrong. PaperCut expects bots to turn the fix into working attacks within 24 to 48 hours. [^cybersixt] A server that is patched a week later could face many more attackers than it does today.

<div class="diagram" role="img" aria-label="Timeline: December 24 warning, now block internet access, December 28 at 3 PM Pacific the fix ships, 24 to 48 hours later bots are expected to have copied it.">
<svg viewBox="0 0 880 200" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect width="880" height="200" rx="14" fill="#0B1024"/>
  <path d="M60,90 H820" stroke="#334155" stroke-width="6" stroke-linecap="round"/><path d="M590,90 H770" stroke="#F43F5E" stroke-width="10" stroke-linecap="round"/>
  <g stroke="#0B1024" stroke-width="4"><circle cx="110" cy="90" r="15" fill="#FACC15"/><circle cx="340" cy="90" r="15" fill="#FACC15"/><circle cx="590" cy="90" r="15" fill="#22C55E"/><circle cx="770" cy="90" r="15" fill="#F43F5E"/></g>
  <g text-anchor="middle" font-size="17" font-weight="800" fill="#F1F5F9"><text x="110" y="52">Dec 24</text><text x="340" y="52">Now</text><text x="590" y="52">Dec 28, 3 PM PT</text><text x="770" y="52">24 to 48 h later</text></g>
  <g text-anchor="middle" font-size="15" fill="#CBD5E1"><text x="110" y="134">PaperCut warns</text><text x="110" y="154">customers</text><text x="340" y="134">Block internet access,</text><text x="340" y="154">check the server</text><text x="590" y="134">Fix ships:</text><text x="590" y="154">install it</text><text x="770" y="134">Bots expected</text><text x="770" y="154">to copy it</text></g>
</svg>
</div>

## Is AI really behind this?

PaperCut describes "complex AI generated multi-step attacks". It says that comes from confidential briefings by security intelligence groups and Anthropic's security research lab. It hasn't named the AI tools or said what showed that the attacks were AI generated. [^cybersixt] So for now this is PaperCut's account, and outsiders can't check it.

AI was used on the defending side too. According to PaperCut, Anthropic detected the activity, then used Claude to work out likely exploits and reproduce them in a lab. When CyberSIXT checked on December 25, Anthropic's research page had nothing about it. [^cybersixt]

## The September attacks

There is better evidence for an earlier wave. Security firm GreyNoise studied a campaign that launched on September 1, 2026, and found: [^greynoise]

- At least **440** PaperCut servers compromised, belonging to 395 identified organisations in 48 countries
- **204** of the 440 were in education
- Hundreds of AI agents, run with OpenAI's Codex tool and a DeepSeek model
- At least 11 organisations compromised in 26 seconds once the attack was launched
- Full control of the wider network (domain admin) at 12 organisations

That campaign used two flaws PaperCut has since fixed, CVE-2026-81578 and CVE-2026-82078. [^cybersixt] PaperCut doesn't know who is behind the December attacks or whether it's the same group. [^socradar]

## What we don't know yet

- How many servers have been broken into this time
- When the attacks began
- How the new flaws work
- Who is responsible

PaperCut's December 28 bulletin should answer some of these. We'll update this post when it's out.

For the wider picture, read [our guide to this month's AI cyber attacks]({% post_url 2026-12-18-ai-cyber-attacks-explained %}).

## References

[^papercut]: PaperCut, [Advance notice: PaperCut NG/MF security update scheduled for Tuesday, 29 December 2026](https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/), December 24, 2026.
[^certfr]: CERT-FR, [CERTFR-2026-ALE-025: Multiples vulnérabilités dans les produits Papercut](https://cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-025/) (in French, based on PaperCut's notice), December 24, 2026.
[^thn]: The Hacker News, [PaperCut warns of active exploitation of multiple unpatched flaws in internet-facing NG/MF servers](https://thehackernews.com/2026/12/papercut-warns-of-ai-generated-attacks.html), December 24, 2026.
[^tenable]: Tenable, [Frequently asked questions about PaperCut NG/MF zero-day vulnerabilities](https://www.tenable.com/blog/frequently-asked-questions-about-papercut-ngmf-zero-day-vulnerabilities), December 24, 2026.
[^cybersixt]: CyberSIXT, [PaperCut NG/MF zero-day attacks: no patch until 28 December](https://cybersixt.com/originals/papercut-zero-day-december-2026), December 25, 2026.
[^socradar]: SOCRadar, [PaperCut NG/MF zero-days hit by AI-generated attacks](https://socradar.io/blog/papercut-ng-mf-ai-generated-attacks-zero-day/), December 25, 2026.
[^greynoise]: GreyNoise, [AI-orchestrated campaign against PaperCut NG/MF](https://www.greynoise.io/blog/ai-orchestrated-campaign-against-papercut-ng-mf), September 2026.
[^users]: PaperCut, [PaperCut Software celebrates 25 years of planet-saving print management](https://prnewswire.com/news-releases/from-startup-to-beyond-papercut-software-celebrates-25-years-of-planet-saving-print-management-301955789.html), October 13, 2023.
