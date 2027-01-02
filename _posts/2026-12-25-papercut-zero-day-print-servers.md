---
layout: post
title: "PaperCut zero-day: the fix is out. What schools and offices should do"
tags: [Security, AI, News]
reel_slug: papercut-zero-day
description: "PaperCut has fixed the flaws attackers used against NG and MF print servers. Which version to install, how to check a server for a break-in, and what we know about the AI claim."
last_modified_at: 2027-01-02
---
**Updated January 2, 2027:** PaperCut released the fix on December 28 (December 29 in Australia). Install **26.0.8** or **25.0.15**, and check your server for signs of a break-in even if you've already updated. [^bulletin] Our reel came out on December 25, before the fix, so it says there isn't one yet.

On December 24, 2026, PaperCut told customers that attackers were targeting its NG and MF print servers through security flaws that didn't have a fix yet. [^papercut] [^thn] A flaw that is attacked before a fix exists is called a *zero-day*.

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
| Run PaperCut NG or MF, and it can be reached from the internet | Keep internet access blocked, install the fix, then check for signs of a break-in before you reconnect it [^bulletin] |
| Run it on an internal network only | Install the fix too. PaperCut calls internal servers "safer but not safe" [^bulletin] |
| Run version 24 or older | Move to 26.0.8. There's no fix for these versions [^bulletin] |
| Use PaperCut Hive, Pocket, Mobility Print or Print Deploy | PaperCut says these aren't affected [^bulletin] |
| Only print at school or work | Nothing to change on your own printer. Ask your IT team whether the PaperCut server has the update, and whether it can be reached from the internet |

## Which versions need the fix

| Version you have | Version you need |
|---|---|
| 26.0.7 or earlier 26.x | 26.0.8 |
| 25.0.14 or earlier 25.x | 25.0.15 |
| 24 or earlier | 26.0.8 (there's no fix for these versions) |

The versions from PaperCut's December 10 update, 26.0.7 and 25.0.14, don't include these fixes. On Linux or macOS, PaperCut recommends 26.0.8, because 25.0.15 leaves out some earlier print provider fixes for those systems. [^bulletin]

**Before you install,** read PaperCut's upgrade checklist, which is linked from its bulletin. Some features work differently now. Release Stations on separate computers stop connecting unless you've set up their new security steps, and custom card number scripts have to be approved first. [^bulletin] [^release]

## What was fixed

PaperCut's bulletin lists seven flaws. It says attackers chained up to four vulnerabilities to run their own code on a server. It hasn't confirmed that every flaw on the list was used. [^bulletin]

| Flaw | What it allows | PaperCut's score | On CISA's exploited list |
|---|---|---|---|
| CVE-2026-160619 | Running code on the server, if the attacker can also write a file to it | 9.2 | Yes |
| CVE-2026-160620 | Registering a username that the system treats as an administrator's | 9.2 | Not in the December 30 alert |
| CVE-2026-160621 | Running code through unapproved card number scripts | 7.5 | Not in the December 30 alert |
| CVE-2026-160616 | Changing restricted settings from an ordinary account | 7.1 | Yes |
| CVE-2026-160617 | Reading sensitive settings | 7.1 | Not in the December 30 alert |
| CVE-2026-150054 | Viewing, redirecting or cancelling held print jobs | 6.3 | Not in the December 30 alert |
| CVE-2026-160618 | Writing files to folders on the server | 5.9 | Yes |

CISA, the US government's cyber agency, keeps a list of flaws it knows attackers have used. On December 30 it added three of these seven, plus CVE-2026-94182, a PaperCut flaw from the December 10 update. [^cisa]

## Why the internet connection matters

PaperCut says it knows of a small number of attacks, on servers that could be reached from the internet. Keep incoming internet connections blocked until the fix is installed and you've checked the server. PaperCut recommends not putting the server on the internet at all if you can avoid it. [^bulletin]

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

1. **Keep incoming internet connections blocked** to the PaperCut Application Server, including anything that passes through a reverse proxy. [^bulletin]
2. **Read the upgrade checklist and check you have a current backup.** If you already suspect a break-in, follow your incident plan before you change the server. [^bulletin]
3. **Install 26.0.8 or 25.0.15** on the Application Server and all Site Servers together, and update secondary print servers too. Then confirm the version on the About page. [^bulletin]
4. **Check the server** against the list below, even if you've already updated. [^bulletin]
5. **Use a VPN** for remote admin access. [^bulletin]

## Signs to look for

This is PaperCut's list. It added the unfamiliar devices sign on December 30, so check again if you looked before then. [^bulletin]

- Accounts your team doesn't recognise, names that mimic an administrator's, accounts created and quickly deleted, or unexpected changes to admin rights
- Scan actions, Site Servers or settings nobody on your team added or changed
- Unexpected plugin files in `[install dir]/server/lib-ext/`
- A `server.log` file that is missing, shortened or altered
- Service restarts nobody can explain, or security alerts involving the server
- Devices you didn't add, with random-looking names, shown as "Development/Beta Generic Device". PaperCut is still verifying this one
- Connections from the server to addresses you don't recognise, including `89.124.117.240`

Search the logs for these messages:

```
created a new scan action: "Scan to Archive"
server "pcsite" (pcsite.local)
New internal user account created via card self-registration
```

Not finding that address doesn't clear a server. PaperCut says to give more weight to odd accounts, settings, files and log entries. [^bulletin]

If you find any of these, installing the fix won't be enough. PaperCut's advice is to secure your backups, wipe and rebuild the Application Server, and restore a clean backup from before the suspicious activity. [^bulletin] A clean log doesn't prove a clean server, because an edited log is one of the signs. [^socradar]

## Why to update soon

Once a fix is public, attackers can compare the old and new versions to work out what was wrong. PaperCut says the industry is seeing bots do this within 24 to 48 hours. [^papercut] That window has passed.

As of its December 30 update, PaperCut hadn't confirmed a new wave of attacks since the release, and added: "We aren't treating that as the end of it." It also says more security updates are likely. [^bulletin]

<div class="diagram" role="img" aria-label="Timeline: December 24 PaperCut warns customers, December 28 the fix ships, December 30 CISA lists four PaperCut flaws as exploited, now install the fix and check the server.">
<svg viewBox="0 0 880 200" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect width="880" height="200" rx="14" fill="#0B1024"/>
  <path d="M60,90 H820" stroke="#334155" stroke-width="6" stroke-linecap="round"/>
  <g stroke="#0B1024" stroke-width="4"><circle cx="110" cy="90" r="15" fill="#FACC15"/><circle cx="330" cy="90" r="15" fill="#22C55E"/><circle cx="550" cy="90" r="15" fill="#F43F5E"/><circle cx="770" cy="90" r="15" fill="#22C55E"/></g>
  <g text-anchor="middle" font-size="17" font-weight="800" fill="#F1F5F9"><text x="110" y="52">Dec 24</text><text x="330" y="52">Dec 28</text><text x="550" y="52">Dec 30</text><text x="770" y="52">Now</text></g>
  <g text-anchor="middle" font-size="15" fill="#CBD5E1"><text x="110" y="134">PaperCut warns</text><text x="110" y="154">customers</text><text x="330" y="134">Fix ships:</text><text x="330" y="154">26.0.8 and 25.0.15</text><text x="550" y="134">CISA lists 4 PaperCut</text><text x="550" y="154">flaws as exploited</text><text x="770" y="134">Install the fix,</text><text x="770" y="154">check the server</text></g>
</svg>
</div>

## Is AI really behind this?

PaperCut's December 24 notice describes "complex AI generated multi-step attacks". It says that comes from confidential briefings by security intelligence groups and Anthropic's security research lab, and that it can't share more detail yet. [^papercut] The December 29 bulletin names the flaws, but it doesn't say what showed that the attacks were AI generated. [^bulletin] So this is still PaperCut's account.

AI was used on the defending side too. PaperCut says Anthropic's researchers noticed the activity through their own detection, then used Claude to identify possible exploits and reproduce them in a lab. [^papercut] The bulletin credits Anthropic's team, assisted by Claude, with two of the seven flaws. It credits researcher Aharon Shuvax with the initial report. [^bulletin]

## The September attacks

There is better evidence for an earlier wave. Security firm GreyNoise studied a campaign that launched on September 1, 2026, and found: [^greynoise]

- At least **440** PaperCut servers compromised, belonging to 395 identified organisations in 48 countries
- **204** of the 440 were in education
- Hundreds of AI agents, run with OpenAI's Codex tool and a DeepSeek model
- At least 11 organisations compromised in 26 seconds once the attack was launched
- Full control of the wider network (domain admin) at 12 organisations

That campaign used two flaws PaperCut has since fixed, CVE-2026-81578 and CVE-2026-82078. [^cybersixt] PaperCut doesn't know who is behind the December attacks or whether it's the same group. [^socradar]

## What we don't know yet

- Exactly how many servers were broken into. PaperCut says "a small number"
- Which of the seven flaws were used in each attack
- Who is responsible

For the wider picture, read [our guide to this month's AI cyber attacks]({% post_url 2026-12-18-ai-cyber-attacks-explained %}).

## References

[^papercut]: PaperCut, [Advance notice: PaperCut NG/MF security update scheduled for Tuesday, 29 December 2026](https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/), December 24, 2026.
[^bulletin]: PaperCut, [PaperCut NG/MF Security Bulletin (29 Dec 2026)](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/), last updated December 31, 2026.
[^release]: PaperCut, [PaperCut MF 26.0 release history](https://www.papercut.com/products/mf/release-history/26-0/), version 26.0.8, December 29, 2026.
[^cisa]: The Hacker News, [CISA flags 8 actively exploited flaws in Trellix HX, VMware vCenter, and PaperCut](https://thehackernews.com/2026/12/cisa-flags-8-actively-exploited-flaws.html), December 2026, reporting [CISA's December 30 alert](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog).
[^certfr]: CERT-FR, [CERTFR-2026-ALE-025: Multiples vulnérabilités dans les produits Papercut](https://cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-025/) (in French, based on PaperCut's notice), December 24, 2026.
[^thn]: The Hacker News, [PaperCut warns of active exploitation of multiple unpatched flaws in internet-facing NG/MF servers](https://thehackernews.com/2026/12/papercut-warns-of-ai-generated-attacks.html), December 24, 2026.
[^cybersixt]: CyberSIXT, [PaperCut NG/MF zero-day attacks: no patch until 28 December](https://cybersixt.com/originals/papercut-zero-day-december-2026), December 25, 2026.
[^socradar]: SOCRadar, [PaperCut NG/MF zero-days hit by AI-generated attacks](https://socradar.io/blog/papercut-ng-mf-ai-generated-attacks-zero-day/), December 25, 2026.
[^greynoise]: GreyNoise, [AI-orchestrated campaign against PaperCut NG/MF](https://www.greynoise.io/blog/ai-orchestrated-campaign-against-papercut-ng-mf), September 2026.
[^users]: PaperCut, [PaperCut Software celebrates 25 years of planet-saving print management](https://prnewswire.com/news-releases/from-startup-to-beyond-papercut-software-celebrates-25-years-of-planet-saving-print-management-301955789.html), October 13, 2023.
