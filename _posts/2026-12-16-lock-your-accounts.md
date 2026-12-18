---
layout: post
title: "AI cyberattack in 60 days? Lock your accounts tonight"
description: "Microsoft's president warns we're living on borrowed time. You can't guard the grid, but four locks protect your bank, email and investment accounts, and every one is backed by data."
tags: [Security, Passkeys]
reel: https://www.instagram.com/reel/DhBxqwzx5OQ/
reel_slug: lock-your-accounts
---
In December 2026, Microsoft President Brad Smith warned that an AI-related cyber incident "could disrupt critical infrastructure within the next 60 days", naming water systems, food distribution and the power grid. "We're living on borrowed time," he told Fortune.[^smith]

You can't guard the grid. But the same AI tools that worry Smith are making attacks on ordinary accounts cheaper and faster, and that part you *can* do something about tonight. Here are four locks for your bank, email and investment accounts, and the evidence behind each one.

## Why this matters now

- **Account takeover is already big business.** From January to November 2025 the FBI received more than 5,100 complaints of account takeover fraud, with losses above **$262 million**. Most involved criminals posing as bank support and asking for login details and one-time codes.[^fbi-ato]
- **AI-powered scams cost Americans about $893 million in 2025**, across 22,364 complaints. Total reported cybercrime losses neared $21 billion.[^malwarebytes][^securityweek]
- **It's on track to get worse.** Deloitte forecasts that generative AI could push US fraud losses from $12.3 billion in 2023 to **$40 billion by 2027**.[^deloitte] Gartner predicts that by 2027, AI agents will **cut the time it takes to exploit exposed accounts by 50%**.[^gartner]

These last two are forecasts, not measurements. The point is the direction: attacks are getting cheaper, so the basics matter more.

## Lock 1: A different password everywhere

When one site leaks, attackers try that email and password everywhere else. This is called credential stuffing. Verizon's 2025 breach report found that in the median case, only **49%** of a person's passwords were unique, and stolen credentials were the way in for **22%** of breaches.[^verizon]

**Do this:** let your phone create and remember passwords. The **Passwords** app on iPhone generates strong ones, stores passkeys and warns you about leaked passwords.[^apple-pw] **Google Password Manager** does the same on Android, with Password Checkup.

## Lock 2: A second check at login (2FA)

Even a stolen password is useless without the second factor. Microsoft researchers found that MFA cut the risk of account compromise by **99.22%**.[^msft]

Not all second factors are equal. In Google's study:[^google]

- a **text message code** blocked 100% of automated bots, 96% of bulk phishing and **76%** of targeted attacks
- an **on-device prompt** blocked 100% of bots, 99% of bulk phishing and **90%** of targeted attacks

Text codes can be stolen through a **SIM swap**, where a criminal moves your phone number to their own SIM. That's why CISA calls SMS the weakest MFA option.[^cisa] A text code is still far better than nothing. An authenticator app or a phone prompt is better.

## Lock 3: Passkeys

A passkey replaces the password with your face, fingerprint or device PIN. The key behind it is tied to the real website, so a look-alike phishing page can't use it. CISA calls FIDO passkeys the only widely available **phishing-resistant** sign-in.[^cisa]

![Login protection ladder: password only, SMS code blocked 76% of targeted attacks, phone prompt 90%, passkey phishing-resistant]({{ '/assets/blog/lock-your-accounts/ladder.svg' | relative_url }})

![With a password, a fake site can capture and replay your login; a passkey is bound to the real domain, so the fake site gets nothing]({{ '/assets/blog/lock-your-accounts/passkey-phishing.svg' | relative_url }})

They're easier, too. In the FIDO Alliance's October 2026 Passkey Index, passkey sign-ins succeeded **93%** of the time against 78% for passwords plus traditional MFA. They were **2.8 times faster**, and every company that measured it reported fewer successful phishing attacks.[^fido]

**Do this:** in your bank, email and brokerage settings, look for "passkey" or "sign in with face / fingerprint" under Security.

## Lock 4: A way back in

Attackers increasingly go after account *recovery*. Make sure that you control it:

- a current **recovery email and phone number** on every important account
- **backup codes** saved somewhere safe (your password manager or printed at home)
- a **PIN or number lock on your mobile carrier account**, so nobody can port your number to a new SIM.[^ftc]

FINRA gives investors the same list for brokerage accounts: unique passwords, MFA, current contact details, and checking your statements.[^finra]

## Bonus: updates and warnings

Keep your phone and browser updated. Apple's iOS 26 and macOS 26 already use hybrid quantum-secure key exchange (X25519MLKEM768) for TLS by default.[^apple-pq] Never tap past a browser certificate warning. Certificate changes are the website's job, and a warning means something is wrong.

## The golden rule

**Your bank will never ask for your code.** The FBI's advice: if someone calls claiming to be your bank, hang up and call the number on your card. Reach login pages through a bookmark, not a search ad.[^fbi-ato]

Share this with your family. The people most likely to get that phone call are the ones who'll never read a security blog.

## References

[^smith]: Yahoo News, report on Brad Smith's Fortune interview, December 14, 2026. <https://www.yahoo.com/news/us/articles/next-60-days-ai-related-213005334.html>. See also Seoul Economic Daily, December 15, 2026: <https://en.sedaily.com/business/2026/12/15/microsoft-president-warns-power-water-food-could-be-cut>
[^fbi-ato]: FBI Internet Crime Complaint Center (IC3), public service announcement on account takeover fraud, November 25, 2025. <https://www.ic3.gov/PSA/2025/PSA251125>
[^malwarebytes]: Malwarebytes, on the FBI's 2025 figures for AI-powered scams, June 2026. <https://www.malwarebytes.com/blog/news/2026/06/americans-lost-nearly-900-million-to-ai-powered-scams-fbi-says>
[^securityweek]: SecurityWeek, on the FBI's 2025 cybercrime loss figures. <https://www.securityweek.com/fbi-cybercrime-losses-neared-21-billion-in-2025/amp/>
[^deloitte]: Deloitte Insights, on deepfake and generative-AI banking fraud. <https://www.deloitte.com/us/en/insights/industry/financial-services/deepfake-banking-fraud-risk-on-the-rise.html>
[^gartner]: Gartner press release, March 18, 2025. <https://www.gartner.com/en/newsroom/press-releases/2025-03-18-gartner-predicts-ai-agents-will-reduce-the-time-it-takes-to-exploit-account-exposures-by-50-percent-by-2027>
[^verizon]: Verizon, credential stuffing research from the 2025 Data Breach Investigations Report. <https://www.verizon.com/business/resources/articles/credential-stuffing-attacks-2025-dbir-research/>
[^apple-pw]: Apple Support, Passwords app. <https://support.apple.com/en-gb/120758>
[^msft]: L. A. Meyer et al. (Microsoft), "How effective is multifactor authentication at deterring cyberattacks?", arXiv:2305.00945, 2023. <https://arxiv.org/abs/2305.00945>
[^google]: Google Security Blog, research on basic account hygiene and hijacking, May 2019. <https://security.googleblog.com/2019/05/new-research-how-effective-is-basic.html>
[^cisa]: CISA, fact sheet on implementing phishing-resistant MFA. <https://cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf>
[^fido]: FIDO Alliance, "Passkey Index", October 2026. <https://fidoalliance.org/wp-content/uploads/2026/10/Passkey-Index-October-2026.pdf>
[^ftc]: US Federal Trade Commission, consumer advice on SIM swap scams. <https://consumer.ftc.gov/node/76732>
[^finra]: FINRA, investor insights on customer account takeovers. <https://www.finra.org/investors/insights/customer-account-takeovers>
[^apple-pq]: Apple Support, quantum-secure encryption in Apple operating systems. <https://support.apple.com/en-gb/122756>
