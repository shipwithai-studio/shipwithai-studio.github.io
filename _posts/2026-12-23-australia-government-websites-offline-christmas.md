---
layout: post
title: "Why Australia switched off government websites for Christmas"
tags: [Security, AI, News]
reel_slug: australia-offline
description: "Which Australian government services went offline over Christmas 2026, which still work, how much of it is about AI, and how to use the same idea at home."
---
On December 23, 2026, Australia's company regulator closed its online registers and portals until January 4. The tax office, the Treasury and several other agencies are pausing services over the same holiday period. Nobody forced them off. They chose to do it.

Some headlines make this sound like a national blackout. It isn't one. The internet in Australia works, and so do many government services. This post covers what is off, what is on, why the agencies did it, and what you can copy at home.

<div class="stills">
  <img src="/assets/blog/australia-offline/hook.jpg" alt="Reel slide: Australia switched gov sites off. On purpose." loading="lazy">
  <img src="/assets/blog/australia-offline/doors.jpg" alt="Reel slide: some sites off, back January 4" loading="lazy">
  <img src="/assets/blog/australia-offline/office.jpg" alt="Reel slide: empty desks, slower alarms" loading="lazy">
</div>

## What is off, and until when

| Who | What is paused | Dates |
|---|---|---|
| ASIC (company regulator) | Online registers, portals and lodgements | 5pm Dec 23 to 9am Jan 4 [^asic] |
| Tax office (ATO) | Some services, including applying for and managing ABNs (business numbers) and director IDs, and online tax file number applications | Dec 24 to Jan 4 [^ato] |
| Department of Finance | AusTender, the government tender site | 5pm Dec 24 to 5pm Jan 3 [^itnews] |
| Treasury | Foreign investment portal | Until Jan 4 [^sbs] |
| business.gov.au | Grants portal, Business Registration Service, Employment Contract Tool | Until Jan 4 [^sbs] |
| Employment department | Apprenticeship data system, Commonwealth Prac Payments portal, Trades Recognition portal and others | From Dec 24, no end date given [^sbs] [^abc] |

One group of tax office services, those for non-residents, is off "until further notice". [^ato]

This table is a selection. On December 24 the federal opposition said more than 100 government services had been taken offline. We haven't found an official list or count to confirm that number. Agencies call the pauses precautionary. [^count]

## What still works

- You can still lodge and pay tax online. ATO online services for individuals, businesses and agents stay up. [^atomedia]
- ASIC's main website and its Moneysmart site stay up, and its market surveillance continues. [^asic]
- ASIC says it won't pursue late fees or take regulatory action when a deadline is missed because of the pause. [^asic]

If you need a particular service, check that agency's own page. Dates can change.

## Were they hacked?

The tax office says no: "There have been no breaches of ATO systems." [^ato] ASIC describes its pause as precautionary. It says the aim is "to reduce its attack surface, exposure to cyber threats, and protect the information held on its systems," following advice from the Australian Signals Directorate (ASD), the country's cyber agency. [^asic]

Other Australian organisations have been hit. ABC reports that more than 50 businesses have been affected, including Woolworths and Australia Post. [^abc]

## Why Christmas?

Two reasons come up in the reporting. Staffing is low over the holidays, so there are fewer people to notice and stop a break-in. [^abc] And attacks are up: ASD received **1,089** cyber incident reports from July 1 to December 21, compared with **639** in the same period last year. That is a rise of about 70%. [^sbs]

These are reports made to the agency. They are not a count of successful hacks.

## How much of this is AI?

Some of it. At a press conference on December 22, ASD director-general Abigail Bradshaw said: "Some of these incidents are enabled or accelerated by artificial intelligence tools and capabilities." She added that "AI has made it easier to make scams look realistic." [^pm]

She also made two points that calm the story down:

- Almost all the publicly known incidents are caused by "well-resourced and capable cyber criminals", and she described them as criminal syndicates, "not state based actors". [^pm]
- "We do not believe that the increase in attacks is part of a deliberate strategy to target Australia." [^pm]

## Why switching things off helps

Every login page, portal and server that faces the internet is a way in that someone has to watch. Security people call the total your *attack surface*. A portal that is offline can't be reached from the internet, so there is less to guard with a small holiday team.

<div class="diagram" role="img" aria-label="Before: six internet-facing services to guard. After: two services left on, so the same small team has less to watch.">
<svg viewBox="0 0 880 300" xmlns="http://www.w3.org/2000/svg" font-family="Inter,system-ui,sans-serif">
  <rect x="10" y="10" width="410" height="280" rx="16" fill="#0F1A33" stroke="#F97316" stroke-width="2"/>
  <rect x="460" y="10" width="410" height="280" rx="16" fill="#0F1A33" stroke="#22C55E" stroke-width="2"/>
  <g text-anchor="middle" font-size="20" font-weight="800"><text x="215" y="46" fill="#F97316">Normal week: all on</text><text x="665" y="46" fill="#22C55E">Holiday: only what's needed</text></g>
  <g font-size="15" font-weight="700" text-anchor="middle" fill="#0B1220">
    <g fill="#FFD166"><rect x="34" y="70" width="112" height="70" rx="8"/><rect x="159" y="70" width="112" height="70" rx="8"/><rect x="284" y="70" width="112" height="70" rx="8"/><rect x="34" y="156" width="112" height="70" rx="8"/><rect x="159" y="156" width="112" height="70" rx="8"/><rect x="284" y="156" width="112" height="70" rx="8"/><rect x="484" y="70" width="112" height="70" rx="8"/><rect x="609" y="70" width="112" height="70" rx="8"/></g>
    <g fill="#26335C"><rect x="734" y="70" width="112" height="70" rx="8"/><rect x="484" y="156" width="112" height="70" rx="8"/><rect x="609" y="156" width="112" height="70" rx="8"/><rect x="734" y="156" width="112" height="70" rx="8"/></g>
    <text x="90" y="110">Lodge tax</text><text x="215" y="110">Pay tax</text><text x="340" y="110">Registers</text><text x="90" y="196">Tenders</text><text x="215" y="196">Grants</text><text x="340" y="196">ABN admin</text>
    <text x="540" y="110">Lodge tax</text><text x="665" y="110">Pay tax</text>
    <g fill="#94A3B8"><text x="790" y="110">Registers</text><text x="540" y="196">Tenders</text><text x="665" y="196">Grants</text><text x="790" y="196">ABN admin</text></g>
  </g>
  <g text-anchor="middle" font-size="16" fill="#E2E8F0"><text x="215" y="264">Every lit box needs watching</text><text x="665" y="264">Same small team, less to watch</text></g>
</svg>
</div>

The boxes are a simplified example. The approach matches the Australian Cyber Security Centre's holiday advice. It tells critical infrastructure owners to "disconnect systems that aren't essential or don't have an identified owner", and small businesses to turn off internet access for devices that don't need it. [^acsc]

There is a cost. People can't register a company or search the registers until January, and ASIC acknowledged that the pause may affect people's ability to meet deadlines. [^abc]

## Other places are doing it too

- **Japan:** the medicines agency, PMDA, plans to pause its electronic application system and its side-effect reporting sites from December 28 to January 4. It says it has less capacity to respond over New Year, and that the dates are tentative. [^pmda]
- **Switzerland:** the canton of Basel-Stadt has blocked access to its online services from abroad since December 22, expected to last until January 4. People in Switzerland can still use them. Its notice mentions attacks by AI agents that search for weak spots around the clock. [^basel]

## Four things to do at home this week

1. **Unplug or disconnect what you don't use.** An old camera, a spare router or a forgotten smart plug is one more thing to keep updated.
2. **Install updates** on your phone and computer. [^acsc]
3. **Turn on passkeys**, or two-step login where passkeys aren't offered. Australia's prime minister gave the same advice at the December 22 briefing. [^pm]
4. **Hang up and call back.** If someone calls about a breach, end the call and look up the number yourself. Australia's cyber security coordinator, Michelle McGuinness, advises finding "an independent number to call that organisation". [^pm]

In Australia, the 24-hour cyber hotline is 1300 CYBER1 (1300 292 371). [^acsc]

For the full account checklist, read [our guide to locking down your accounts]({% post_url 2026-12-16-lock-your-accounts %}).

## References

[^asic]: ASIC, [Statement: temporary changes to ASIC online services](https://www.asic.gov.au/about-asic/news-centre/news-items/asic-statement-temporary-changes-to-asic-online-services), December 23, 2026.
[^ato]: Australian Taxation Office, [ATO systems December 2026 to January 2027](https://www.ato.gov.au/online-services/ato-systems-december-2026-to-january-2027), updated December 24, 2026.
[^atomedia]: Australian Taxation Office, [ATO takes precautionary steps to strengthen system security](https://www.ato.gov.au/media-centre/ato-takes-precautionary-steps-to-strengthen-system-security), updated December 23, 2026.
[^itnews]: iTnews, [ASIC, Finance, ATO to pause some online services for over a week](https://www.itnews.com.au/news/asic-finance-ato-to-pause-some-online-services-for-over-a-week-631249), December 2026.
[^sbs]: SBS News, [Government services to go offline over Christmas amid heightened cyber attack risk](https://www.sbs.com.au/news/article/government-services-to-go-offline-over-christmas-amid-heightened-cyber-attack-risk/qvylkmb56), December 23, 2026.
[^abc]: ABC News, [ASIC, government agencies to go offline to avoid cyber attack over holiday period](https://www.abc.net.au/news/2026-12-23/asic-government-agencies-offline-cyber-attack-holiday/107531722), December 23, 2026.
[^pm]: Prime Minister of Australia, [Press conference, Sydney](https://www.pm.gov.au/media/press-conference-sydney-42), December 22, 2026.
[^acsc]: Australian Cyber Security Centre, [Get cyber ready before Christmas](https://www.cyber.gov.au/news/get-cyber-ready-before-christmas).
[^count]: Internewscast, [100 government services offline after cyberattacks, Albanese pressed](https://internewscast.com/news/100-government-services-offline-after-cyberattacks-albanese-pressed/), December 24, 2026.
[^pmda]: PMDA (Japan), [Notice on online service suspensions over New Year](https://www.pmda.go.jp/about-pmda/news-release/0110.html) (in Japanese), December 21, 2026.
[^basel]: Canton of Basel-Stadt, [Access to online services from abroad limited over the holidays](https://www.bs.ch/medienmitteilungen/2026-kanton-basel-stadt-schraenkt-ueber-die-festtage-den-zugriff-auf-online-dienste-aus-dem-ausland-ein) (in German), December 22, 2026.
