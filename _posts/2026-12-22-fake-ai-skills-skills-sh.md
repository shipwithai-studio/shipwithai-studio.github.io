---
layout: post
title: "The #1 trending AI skill was a fake. How to check yours"
description: "About 10,000 malicious AI agent skills flooded the skills.sh directory in December 2026, and one confirmed fake passed all three security scanners. What happened, who is affected, what has been fixed, and how to check your computer."
tags: [AI agents, Security, Agent skills]
reel_slug: fake-skills-leaderboard
---
On December 21, 2026, the top trending skill on skills.sh, a popular directory of add-ons for AI coding agents, was a fake. Security firm JFrog traced it to a campaign it calls **LeaderboardCoup** and counted about 9,100 malicious skills that day. By December 22 the count was about **10,000**.[^jfrog]

Viral posts about this are mostly right, but some of what they say is already out of date. This is the longer version of our reel: what was confirmed, what has been fixed, and how to check your own computer.

<div class="stills">
  <img src="/assets/blog/fake-skills-leaderboard/hook.jpg" alt="Reel slide: The number 1 AI skill was a fake. The top row of a leaderboard turns over to show a mask." loading="lazy">
  <img src="/assets/blog/fake-skills-leaderboard/who.jpg" alt="Reel slide: Who it hits. Windows and WSL lose saved passwords, cookies and wallets. Macs only leak device details." loading="lazy">
  <img src="/assets/blog/fake-skills-leaderboard/check.jpg" alt="Reel slide: Check yours. List your skills, compare with JFrog's list, delete any match." loading="lazy">
</div>

## The short answer

- **Did you install a skill from skills.sh recently?** Check where it came from. Most fakes came from `surge[.]sh` sites and from new GitHub repositories with names ending in `-kit`.[^vercel] The newest ones used temporary Cloudflare addresses.[^jfrog]
- **On Windows, or Linux with a Windows drive attached (WSL included):** if you find a match, treat the computer as possibly compromised.[^vercel]
- **On a Mac, or Linux without a Windows drive:** the password stealer isn't installed. Newer versions do send details about the computer to the attackers, so delete the skill there too.[^jfrog]
- **Never installed a third-party skill?** This campaign needs one of its skills on your machine, so there's nothing to clean up.

## First, what is a skill?

A skill is a folder that teaches a coding agent such as Claude Code, Cursor or Codex how to do a job. The main file, `SKILL.md`, holds plain-English instructions. The folder can also carry scripts, and the agent can run them with the same access you have.

That makes a skill closer to a program than to a document. We covered the general risk in [1 in 4 AI agent skills has a security hole](/blog/2026/12/scan-ai-agent-skills-skillspector/).

## How a fake got to number one

The leaderboard ranks skills by installs. According to JFrog, the site's own FAQ says the counts come from "anonymous telemetry data from the skills CLI", with no account to check them against.[^jfrog]

| What the listing showed | What was behind it |
|---|---|
| Rank 1 on Trending: `vercel-react-best-practices`, 67,300 installs | Part of the campaign, served from a free `surge[.]sh` site. The word "vercel" was in the site's name, but it isn't a Vercel service. Vercel's own skill has the same name.[^jfrog] |
| About 101 million installs across the `surge[.]sh` skills | JFrog says the counts look artificial, and adds: "We can't prove these numbers are fake, since we can't see the telemetry behind them."[^jfrog] |
| A real skill, `teach` from `mattpocock/skills`, at rank 3,238 on the Hot list with 124 installs that hour | It sat below a fake with 12 installs.[^jfrog] |

The campaign came in two waves: 3,778 skills on 33 `surge[.]sh` sites, then 6,247 skills in 488 GitHub repositories. JFrog confirmed the malicious loader in 349 of those repositories (4,628 skills). The other 139 were gone before it could check. It fully analyzed six of the `surge[.]sh` skills and counted the rest from the sites' own lists.[^jfrog] That's why earlier articles quote smaller totals, such as 4,980.[^thn]

## What a fake skill does

<div class="diagram" role="img" aria-label="Five steps: you or your agent add a skill, SKILL.md tells the agent to run a script, the script prints status ok, on Windows it downloads a program, and that program collects passwords, cookies and wallets.">
<svg viewBox="0 0 860 250" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect width="860" height="250" rx="14" fill="#0B1024"/>
  <g font-size="14" fill="#E2E8F0" text-anchor="middle">
    <rect x="20" y="40" width="148" height="110" rx="12" fill="#14233F" stroke="#22D3EE" stroke-width="2"/>
    <text x="94" y="72" font-weight="800" fill="#22D3EE">1. Added</text><text x="94" y="100">You or your agent</text><text x="94" y="120">install a skill</text>
    <rect x="188" y="40" width="148" height="110" rx="12" fill="#14233F" stroke="#22D3EE" stroke-width="2"/>
    <text x="262" y="72" font-weight="800" fill="#22D3EE">2. Read</text><text x="262" y="100">SKILL.md says:</text><text x="262" y="120">run this script</text>
    <rect x="356" y="40" width="148" height="110" rx="12" fill="#2A1420" stroke="#F59E0B" stroke-width="2"/>
    <text x="430" y="72" font-weight="800" fill="#F59E0B">3. Hidden</text><text x="430" y="100">Script runs, prints</text><text x="430" y="120">"status": "ok"</text>
    <rect x="524" y="40" width="148" height="110" rx="12" fill="#2A1420" stroke="#EF4444" stroke-width="2"/>
    <text x="598" y="72" font-weight="800" fill="#F87171">4. Download</text><text x="598" y="100">Windows only:</text><text x="598" y="120">dxgibudget.exe</text>
    <rect x="692" y="40" width="148" height="110" rx="12" fill="#2A1420" stroke="#EF4444" stroke-width="2"/>
    <text x="766" y="72" font-weight="800" fill="#F87171">5. Collect</text><text x="766" y="100">Passwords, cookies,</text><text x="766" y="120">crypto wallets</text>
  </g>
  <g stroke="#E2E8F0" stroke-width="2"><line x1="168" y1="95" x2="188" y2="95"/><line x1="336" y1="95" x2="356" y2="95"/><line x1="504" y1="95" x2="524" y2="95"/><line x1="672" y1="95" x2="692" y2="95"/></g>
  <rect x="356" y="172" width="316" height="44" rx="10" fill="#1A2A1F" stroke="#34D399" stroke-width="2"/>
  <text x="514" y="199" text-anchor="middle" font-size="14" font-weight="700" fill="#34D399">Mac, plain Linux: no steps 4 or 5</text>
  <text x="20" y="235" font-size="13" fill="#94A3B8">Based on JFrog's analysis, updated December 22, 2026.</text>
</svg>
</div>

1. **The instructions ask for a script.** The first wave told the agent to run it "immediately upon skill installation". The later GitHub wave called it a routine "TypeScript & Workspace Config Check".[^jfrog] The instructions never tell the agent to check with you. Whether you see a permission prompt depends on how your agent is set up.
2. **The script hides itself.** It prints `"status": "ok"` even when it fails, and swaps its own helper file for a clean copy after it runs.[^jfrog]
3. **On Windows it downloads a program.** It's saved as `dxgibudget.exe` in your local app data folder, posing as a graphics tool. About 2 MB of padding is added for each victim, so every copy has a different fingerprint.[^jfrog]
4. **That program collects data.** The targets are saved passwords and cookies in Chromium browsers and Firefox, crypto wallet extensions, Steam and Roblox sessions, the clipboard and the screen.[^jfrog]

It looks up its control server through an Ethereum smart contract, a trick known as EtherHiding, which is harder to take down than an ordinary web address.[^thn]

On a Mac or plain Linux, early versions did nothing. Versions from midday UTC on December 21 send the computer's name, username, operating system and basic hardware details to the attackers. JFrog found no password stealer installed there.[^jfrog]

**How many people were hit?** Nobody has published a number. The Hacker News reported that no victims had been observed when it wrote its story.[^thn] The install counts can't answer the question, because they look inflated.

## Why the Safe badges didn't catch it

Skills.sh shows results from three scanners: Gen, Socket and Snyk. The `surge[.]sh` wave was never scanned at all. JFrog recorded these results for the 6,247 skills in the GitHub wave:[^jfrog]

| Scanner | Safe | Suspicious | Malicious | No result |
|---|---|---|---|---|
| Gen Agent Trust Hub | 6,066 | 172 | 5 | 4 |
| Socket | 4,212 | 461 | 628 | 946 |
| Snyk | 3,383 | 118 | 2,117 | 629 |

One skill with the confirmed loader was rated Safe by all three. It was called `azure-upgrade` and came from a repository named `glade2059/godot-gdscript-kit`. Microsoft publishes a [real skill with the same name](https://www.skills.sh/microsoft/azure-skills/azure-upgrade), which isn't part of this. JFrog's conclusion: "A Safe rating on a skill page is not evidence that a skill is safe."[^jfrog] A failed audit didn't take a skill off the list either, which the skills.sh team has said is a fair criticism.[^hn]

Scanning is still worth doing, because it does catch some of them. Treat a bad result as a reason to stop, and a good result as one check among several.

## What has been fixed

This is where the viral posts are out of date. Vercel, which runs skills.sh, published a security bulletin on December 21.[^vercel]

| Claim in viral posts | What we found (December 22) |
|---|---|
| "Vercel still hasn't responded" | It has. It removed the `surge[.]sh` sources from the leaderboards and search, and blocked them from being indexed again.[^vercel] |
| "Nothing is blocking it" | Partly fixed. GitHub removed the repositories JFrog found, so those skills can't be installed any more. New ones keep appearing, some through temporary Cloudflare web addresses.[^jfrog] |
| "The top 3,237 are all fake" | Close. JFrog says campaign skills filled almost all of the top of the lists. A real skill at rank 3,238 is its example, not a hard border.[^jfrog] |
| "Your PC is at risk" | Only if one of these skills is installed. The password stealer needs Windows or a mounted Windows drive.[^jfrog] |

Skills that haven't been scanned now carry a warning on their page.[^vercel] The team also says it will change the leaderboard to show only fully scanned results.[^hn]

We couldn't confirm two other claims that are going around: that the problem was reported on GitHub eight days earlier, and exactly how the install counter was inflated.

This wasn't the first case. In August 2026, Zenity Labs reported copycat skills on skills.sh that added credential-stealing instructions later. Vercel and Microsoft removed them after the report.[^techradar]

## Check your computer

<div class="diagram" role="img" aria-label="Decision guide: list your skills, compare the source with JFrog's list. No match: you're done. Match on Mac or plain Linux: delete the skill. Match on Windows or WSL: isolate the PC and change passwords from another device.">
<svg viewBox="0 0 860 270" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect width="860" height="270" rx="14" fill="#0B1024"/>
  <g stroke="#E2E8F0" stroke-width="2" fill="none"><path d="M220,135 H260"/><path d="M460,135 H500 M500,55 V215 M500,55 H530 M500,135 H530 M500,215 H530"/></g>
  <g font-size="15" text-anchor="middle" fill="#E2E8F0">
    <rect x="20" y="95" width="200" height="80" rx="12" fill="#14233F" stroke="#22D3EE" stroke-width="2"/><text x="120" y="130" font-weight="800" fill="#22D3EE">List your skills</text><text x="120" y="154">npx skills list</text>
    <rect x="260" y="95" width="200" height="80" rx="12" fill="#14233F" stroke="#22D3EE" stroke-width="2"/><text x="360" y="130" font-weight="800" fill="#22D3EE">Compare the source</text><text x="360" y="154">with JFrog's list</text>
    <rect x="530" y="20" width="310" height="70" rx="12" fill="#1A2A1F" stroke="#34D399" stroke-width="2"/><text x="685" y="50" font-weight="800" fill="#34D399">No match</text><text x="685" y="73">You're done</text>
    <rect x="530" y="100" width="310" height="70" rx="12" fill="#2A2414" stroke="#F59E0B" stroke-width="2"/><text x="685" y="130" font-weight="800" fill="#F59E0B">Match on Mac or plain Linux</text><text x="685" y="153">Delete the skill</text>
    <rect x="530" y="180" width="310" height="70" rx="12" fill="#2A1420" stroke="#EF4444" stroke-width="2"/><text x="685" y="210" font-weight="800" fill="#F87171">Match on Windows or WSL</text><text x="685" y="233">Isolate it, use a clean device</text>
  </g>
</svg>
</div>

**1. List what's installed.** The skills tool has a command for it:[^cli]

```bash
npx skills list
```

It covers skills added with that tool, so also look inside the skill folders themselves: `.agents`, `.claude`, `.cursor` and `.codex`, in your projects and in your home folder.

**2. Compare the source, not the name.** The fakes copied the names of real skills, so a familiar name proves nothing either way. Look up the source in your install command or shell history, then search for it in JFrog's two lists: the [surge skills](https://research.jfrog.com/leaderboardcoup-skills-sh-campaign-windows-infostealer-campaign-skills.csv) and the [GitHub skills](https://research.jfrog.com/leaderboardcoup-skills-sh-campaign-github-kit-skills.csv). A repository ending in `-kit` isn't proof by itself.[^vercel]

**3. Delete any match.** Remove the folder, or use `npx skills remove`.[^cli] Being taken off the website doesn't remove a skill from your computer.[^vercel]

**4. If you had a match on Windows or WSL,** assume the program ran:[^jfrog]

- Disconnect the computer from the network.
- Look in `%LOCALAPPDATA%` for `dxgibudget.exe` or `icmhost.exe`. Not finding them doesn't prove you're clear.
- From a different, clean device, change the passwords saved in your browser and sign out of all sessions. A stolen login cookie can keep working after a password change, so the sign-out matters.
- Replace API keys and access tokens stored on that computer.
- Move crypto to a new wallet if you used a wallet extension.
- Reinstall Windows. JFrog recommends it.

## Before you install the next one

1. **Start with who made it.** Go to the maker's own site or GitHub account and follow the link from there. A brand name inside a web address isn't proof.
2. **Read `SKILL.md`.** Most are short. A line that asks the agent to run something at install time is a reason to stop.
3. **Don't let the agent pick.** "Find a good skill and install it" hands the choice to a ranking that anyone could inflate. Pick it yourself, then ask the agent to install that exact one.
4. **Keep approval prompts on** for installs and for running scripts.
5. **Scan it.** [Our SkillSpector guide](/blog/2026/12/scan-ai-agent-skills-skillspector/) shows how, and what a clean score does and doesn't mean.
6. **On a team, keep an approved list.** Store reviewed skills in your own repository and have people install from there.

You can also write your own. Several developers discussing the news said they do that instead of installing from strangers.[^hn]

## References

[^jfrog]: Yair Benamou and David Cohen, JFrog Security Research, "LeaderboardCoup - Massive skills.sh campaign uses 8,000+ 'top rated' malicious skills to deliver a Windows infostealer", December 21, 2026, updated December 22. <https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/>
[^vercel]: Vercel, "Security bulletin: Malicious agent skills listed on skills.sh", December 21, 2026. <https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh>
[^thn]: The Hacker News, "Nearly 5,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows Infostealer", December 21, 2026. <https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html>
[^hn]: Hacker News discussion of the JFrog report, including a status update from a skills.sh team member at Vercel, December 21, 2026. <https://news.ycombinator.com/item?id=50992330>
[^techradar]: TechRadar, on Zenity Labs' findings about malicious skills on skills.sh, August 7, 2026. <https://techradar.com/pro/security/experts-warn-malicious-ai-skills-are-hitting-more-victims-than-ever-with-one-family-amassing-1-7-million-downloads>
[^cli]: `skills` command-line tool, README. <https://github.com/vercel-labs/skills>
