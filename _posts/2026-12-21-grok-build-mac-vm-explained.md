---
layout: post
title: "Grok Build's cloud Mac for AI agents: what it does, who it's for, and what the posts get wrong"
description: "On December 17, Grok Build gave its cloud agents their own virtual Macs with Xcode and the iPhone simulator. Here is what shipped, what it can't do yet, who it helps, what it costs, and a security note, with a source for every fact."
tags: [AI agents, iOS, Developer tools]
reel_slug: grok-mac-vm
---
On December 17, 2026, Grok Build started giving each of its cloud agents a virtual Mac. Within a day, posts on X were calling it "an M5 Mac for every AI agent". The launch is real and useful for some developers. The chip claim isn't in any official source, and the beta has limits the posts leave out.

This post is the long version of our reel, with a source for every fact.

<div class="stills">
  <img src="/assets/blog/grok-mac-vm/hook.jpg" alt="Reel slide: Every agent gets an M5 Mac? Docs: no M5. A chip under a magnifier." loading="lazy">
  <img src="/assets/blog/grok-mac-vm/loop.jpg" alt="Reel slide: Bug in, video out. Bug in Slack, agent builds in Xcode, pull request with a screen recording." loading="lazy">
  <img src="/assets/blog/grok-mac-vm/limits.jpg" alt="Reel slide: Where it stops. It can build, run the simulator and record a video. Not yet: real iPhones, code signing, App Store upload." loading="lazy">
</div>

## The short answer

Grok Build's macOS cloud agents are a **beta** that lets an AI agent build an Apple app in Xcode, run it in the iPhone simulator, and send you a pull request with screenshots and a screen recording, all on a Mac in the cloud.[^news][^docs] They help most if you build iPhone apps **without owning a Mac**. They stop at the simulator: no real devices, no code signing, no App Store uploads.[^hanning][^dt] The docs say "Apple silicon" and never name a chip.[^docs]

| Claim in the posts | What the sources say |
|---|---|
| Every agent gets an M5 Mac | The docs say macOS 26 Tahoe on Apple silicon. No chip is named.[^docs] |
| You don't need a Mac anymore | True for building and simulator testing. Real devices, signing and TestFlight are still separate steps.[^hanning] |
| It's free | No extra cost **during the beta**, on plans that include Cloud Agents (Premium, $30 a month, and up).[^docs][^pricing] |
| It's the first of its kind | Likely the first cloud Mac for coding agents. Claude Code has run the iPhone simulator **locally** on your own Mac since July.[^macrumors] |

## What shipped

Grok Build is the coding app that used to be Cursor. SpaceX completed its purchase of Cursor in August 2026 and renamed it at the end of November.[^rename] On December 17, xAI announced two beta upgrades to Grok Build's Cloud Agents:[^news]

- **macOS agents.** Each agent gets its own virtual Mac with Xcode and the iOS Simulator preinstalled. The same setup covers iPadOS and watchOS apps. Simulator runs need no Apple account and no code signing.
- **Android on Linux.** Linux agents can now run the Android emulator with hardware acceleration, through nested virtualization.

The docs fill in the details:[^docs]

- macOS 26 Tahoe on Apple silicon, with Xcode 27.2 (default) and 26.6 installed. You can pin 16.4, 26.6, 27.1 or 27.2.
- A Mac can run for up to 7 days. When the agent sleeps, files stay but running processes stop.
- If every Mac is busy, a job waits, and an agent can fail to start with "No capacity is available for this machine type."

## How you'd use it

<div class="diagram" role="img" aria-label="The loop: a bug reported in Slack or GitHub goes to an agent on a cloud Mac, which builds in Xcode, tests in the iPhone simulator and opens a pull request with a screen recording that you review.">
<svg viewBox="0 0 860 200" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect x="0" y="0" width="860" height="200" rx="14" fill="#0B1024"/>
  <g font-size="15" font-weight="800" text-anchor="middle">
    <rect x="25" y="60" width="160" height="70" rx="10" fill="#2A1420" stroke="#EF4444" stroke-width="2"/>
    <text x="105" y="90" fill="#F87171">Bug report</text>
    <text x="105" y="112" fill="#E2E8F0" font-weight="400" font-size="13">Slack, Linear, GitHub</text>
    <rect x="235" y="60" width="180" height="70" rx="10" fill="#14233F" stroke="#22D3EE" stroke-width="2"/>
    <text x="325" y="90" fill="#22D3EE">Cloud Mac</text>
    <text x="325" y="112" fill="#E2E8F0" font-weight="400" font-size="13">agent builds in Xcode</text>
    <rect x="465" y="60" width="160" height="70" rx="10" fill="#14233F" stroke="#22D3EE" stroke-width="2"/>
    <text x="545" y="90" fill="#22D3EE">Simulator</text>
    <text x="545" y="112" fill="#E2E8F0" font-weight="400" font-size="13">taps through the app</text>
    <rect x="675" y="60" width="160" height="70" rx="10" fill="#10261C" stroke="#22C55E" stroke-width="2"/>
    <text x="755" y="90" fill="#4ADE80">Pull request</text>
    <text x="755" y="112" fill="#E2E8F0" font-weight="400" font-size="13">+ screen recording</text>
  </g>
  <g stroke="#E2E8F0" stroke-width="3" fill="none">
    <path d="M190 95 H228"/><path d="M420 95 H458"/><path d="M630 95 H668"/>
  </g>
  <text x="430" y="175" text-anchor="middle" font-size="13" fill="#94A3B8">You review the video instead of pulling the branch. You can also take over the Mac with remote desktop and hand it back.</text>
</svg>
</div>

You start a task from a Slack thread, a Linear issue or a GitHub issue. The agent builds the app, runs it in the simulator and attaches screenshots and a recording to the pull request.[^hanning][^caps] You can take over the Mac's desktop yourself, poke at the app, and hand control back while the agent keeps working.[^caps] A project's coordinator agent can also split work across Mac, Linux and Windows agents running at the same time.[^hanning]

9to5Mac's example: from your iPhone you ask Grok Build to fix a keyboard that covers a Save button, and your home Mac can stay off.[^9to5]

## Where it stops

<div class="diagram" role="img" aria-label="What the cloud Mac can do: build in Xcode, run the simulator, record a video. Not yet: real iPhones, code signing, App Store or TestFlight upload, Docker, network allowlists.">
<svg viewBox="0 0 860 230" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect x="0" y="0" width="860" height="230" rx="14" fill="#0B1024"/>
  <text x="215" y="38" text-anchor="middle" font-size="17" font-weight="800" fill="#4ADE80">Can do in the beta</text>
  <text x="645" y="38" text-anchor="middle" font-size="17" font-weight="800" fill="#F87171">Not yet</text>
  <g font-size="15" fill="#E2E8F0">
    <rect x="40" y="56" width="350" height="34" rx="8" fill="#10261C" stroke="#22C55E" stroke-width="2"/><text x="60" y="79">Build in Xcode 27.2 or 26.6</text>
    <rect x="40" y="100" width="350" height="34" rx="8" fill="#10261C" stroke="#22C55E" stroke-width="2"/><text x="60" y="123">Run the iPhone, iPad and Watch simulators</text>
    <rect x="40" y="144" width="350" height="34" rx="8" fill="#10261C" stroke="#22C55E" stroke-width="2"/><text x="60" y="167">Attach screenshots and recordings to PRs</text>
    <rect x="470" y="56" width="350" height="34" rx="8" fill="#2A1420" stroke="#EF4444" stroke-width="2"/><text x="490" y="79">Real devices, code signing, TestFlight</text>
    <rect x="470" y="100" width="350" height="34" rx="8" fill="#2A1420" stroke="#EF4444" stroke-width="2"/><text x="490" y="123">Docker, snapshots, custom images</text>
    <rect x="470" y="144" width="350" height="34" rx="8" fill="#2A1420" stroke="#EF4444" stroke-width="2"/><text x="490" y="167">Network allowlists, privacy mode</text>
  </g>
  <text x="430" y="212" text-anchor="middle" font-size="13" fill="#94A3B8">Source: Grok Build macOS cloud agent docs and Thomas Hanning's review, December 2026.</text>
</svg>
</div>

The docs list what macOS agents don't support yet:[^docs]

- forks, snapshots, Dockerfiles and custom images
- Docker and nested virtualization on the Mac
- network allowlists and blocklists (Mac agents start only with "Allow all network access")
- signed commits, AWS IAM roles, and teams with Privacy Mode or a dedicated deployment
- Git hosts other than GitHub.com, Origin and Bitbucket Cloud

And from the developer side: real devices, code signing and TestFlight uploads stay outside the simulator.[^hanning] The docs also warn that behavior, pricing and limits may change during the beta.

## Who it helps

- **iPhone developers without a Mac.** This is the clearest win: an agent can build and check an iOS app without any Apple hardware on your desk.[^dt]
- **Small teams** that want agents to handle small UI bugs and show proof in the pull request.
- **Cross-platform testing**, with Mac, Linux (Android emulator) and Windows agents in parallel.[^hanning]

Who gains little:

- **Developers who already own a Mac.** Claude Code's desktop app has driven the iPhone simulator on your own Mac since July 2026, in local sessions, as a public beta.[^macrumors] Xcode runs there anyway.
- **Free and Plus users.** Cloud Agents start at the Premium plan.[^pricing]

## What it costs

| Plan | Price a month | Cloud Agents |
|---|---|---|
| Free | $0 | No |
| Plus | $8 | No |
| Premium | $30 | Yes |
| Super | $100 | Yes |
| Ultra | $200 | Yes |

The Mac itself costs nothing extra during the beta, with fair use and capacity limits.[^docs] Every paid plan shares one weekly usage pool for Grok's own models (Grok 4.7, 4.6, 4.5 and Composer 2.5). Models from other companies aren't in that pool: on Premium and above they're billed at API list price from prepaid credit.[^limits] Thomas Hanning points out that long end-to-end sessions add up when every step runs on another provider's model.[^hanning]

## Before you connect a repo

In July 2026, a researcher publishing as cereblab found that the Grok Build command line tool (version 0.2.93) uploaded entire tracked Git repositories, commit history included, to an xAI storage bucket, along with unredacted secrets from a tracked `.env` file. Turning off "Improve the model" didn't stop it. On July 13, xAI switched the upload off on its server, and Elon Musk said the uploaded data would be deleted. The Hacker News noted that the code path was still in a later build, so it could be turned back on without an update.[^thn]

That was the command line tool, not the new Mac agents. It's still a good habit for any agent you give a repository to:

1. Keep secrets out of the repo and its history. Use the environment's secrets settings instead.
2. If a key ever sat in a repo an agent could read, rotate it.
3. Check what leaves your machine yourself. A training opt-out doesn't always control uploads.[^thn]

Our [SkillSpector post](/blog/2026/12/scan-ai-agent-skills-skillspector/) covers checking what your agents run.

## What developers are saying

Not much yet. In a search of Reddit and Hacker News over the past 30 days, we found no hands-on reports of the Mac agents. The one Hacker News thread that named Grok Build was a user weighing their Cursor plan, who noted that most "Auto" jobs now run on Grok 4.6 or 4.7 and added "ugh" about the rename.[^hn] An earlier Cursor forum post asked whether cloud agents could ever handle native iOS work (simulators, signing, `.xcconfig` files). It got no replies before it closed.[^forum]

So treat it as promising and unproven. Try it on one small UI bug and check the recording it sends back before you hand it anything bigger.

## References

[^news]: xAI, "Grok Build adds Mac VMs", December 17, 2026. <https://grok.com/news/grok-build-adds-mac-vms>
[^docs]: Grok Build docs, "macOS cloud agents". <https://docs.grok.com/build/agents-window/cloud-agent/macos>
[^caps]: Grok Build docs, "Cloud agent capabilities: remote desktop control". <https://docs.grok.com/build/agents-window/cloud-agent/capabilities#remote-desktop-control>
[^pricing]: Grok help, "Pricing". <https://grok.com/help/account-and-billing/pricing>
[^limits]: Grok help, "Usage limits". <https://grok.com/help/models-and-usage/usage-limits>
[^9to5]: 9to5Mac, "Grok Build gives AI coding agents their own virtual Macs", December 19, 2026. <https://9to5mac.com/2026/12/19/grok-build-virtual-mac-iphone-apps/>
[^dt]: Digital Trends, "Grok Build can now build iPhone apps without you owning a Mac", December 19, 2026. <https://www.digitaltrends.com/computing/grok-build-virtual-mac-xcode-iphone-app-development/>
[^hanning]: Thomas Hanning, "Grok Build Adds Mac VMs: iOS Agents Work End to End in the Cloud". <https://www.thomashanning.com/grok-build-mac-vms/>
[^rename]: The Mac Observer, "SpaceX Renames Cursor to Grok Build With a Faster Interface and New Tools", November 30, 2026. <https://www.macobserver.com/news/spacex-renames-cursor-to-grok-build-with-a-faster-interface-and-new-ai-coding-tools/>
[^macrumors]: MacRumors, report on Claude Code for desktop adding iOS Simulator support, July 21, 2026. <https://macrumors.com/2026/07/21/claude-code-ios-simulator>
[^thn]: The Hacker News, report on Grok Build uploading entire Git repositories (cereblab research), July 14, 2026. <https://thehackernews.com/2026/07/grok-build-uploads-entire-git.html>
[^hn]: Hacker News, "Ask HN: Should I switch Cursor plans?", December 13, 2026. <https://news.ycombinator.com/item?id=50881090>
[^forum]: Cursor Community Forum, "Cursor Cloud Environments for iOS Swift Apps, Worth it?", April 27, 2026. <https://forum.cursor.com/t/cursor-cloud-environments-for-ios-swift-apps-worth-it/159153>
