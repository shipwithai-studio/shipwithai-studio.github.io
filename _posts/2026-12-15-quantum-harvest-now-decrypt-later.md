---
layout: post
title: "Hackers are stealing your data now, to read it later"
description: "Why attackers record encrypted traffic today, what changed for RSA and elliptic-curve crypto in 2026, and a four-step post-quantum checklist for your business."
tags: [Security, Quantum, Encryption]
reel: https://www.instagram.com/reel/Dg-TNBeAigY/
reel_slug: rsa-ecc-quantum
---
Why would anyone steal data they can't read? Because they're betting the math that protects it, RSA and elliptic-curve cryptography (ECC), will eventually break. Record the encrypted traffic today, decrypt it later. Security people call this **harvest now, decrypt later**, and it's the reason the move to post-quantum cryptography is urgent even though no one has broken RSA yet.

This post is the long version of our 60-second reel: what actually happened in 2026, where RSA and ECC hide inside a normal business, and what to do this quarter.

![Harvest now, decrypt later: an attacker records encrypted traffic today and decrypts it once quantum computers break RSA and ECC]({{ '/assets/blog/quantum-harvest-now-decrypt-later/harvest.svg' | relative_url }})

## Two kinds of encryption, and only one is in trouble

Almost every secure connection uses two kinds of cryptography together:

- **Public-key cryptography** (RSA, ECC) lets two strangers agree on a secret key and proves who's who with signatures. This is the part at risk.
- **Symmetric encryption** (AES) then encrypts the actual data with that shared key. AES is not broken. In July 2026, Anthropic reported that Claude found a faster attack on a *reduced 7-round* version of AES-128, but the company stressed that it is "completely impractical" and "does not break the full cipher" (real AES-128 has 10 rounds).[^anthropic-aes]

So the question is not "is my data encrypted?" It's "how was the key agreed?" If an attacker can later break the RSA or ECC key exchange in a recording, they get the AES key, and with it everything in the session.

## What happened in 2026

- **Late November:** rumours that RSA-2048 had been broken went viral. No factorisation was ever published, and former NSA cybersecurity director Rob Joyce said plainly: "There is no break of RSA."[^hackindex]
- **December 2:** the NSA urged an immediate push to post-quantum cryptography, alongside a joint ONCD/NSA/CISA statement that AI companies had disclosed discoveries affecting "some cryptography currently in use", with no immediate widespread threat.[^nsa]
- **December 3:** Google announced that Chrome intends to stop trusting certificate authority keys that use ECDSA P-256 from **March 15, 2027**, showing a full-page warning on affected sites, and urged sites to adopt hybrid ML-KEM key agreement (X25519MLKEM768).[^chrome]
- **December:** OpenAI and Anthropic said in a joint statement that their researchers "separately found weaknesses in some of the cryptography that protects the internet". The weaknesses are in the underlying math, "do not affect NIST's post-quantum standards", and "aren't an immediate threat to the public". Both labs moved their own migration up "to the first half of 2027".[^joint]

The algorithm affected has not been named publicly. That's why we say "weaknesses in the math" rather than guessing.

## Where RSA and ECC live in your business

| Where | What breaks if RSA/ECC falls |
|---|---|
| **HTTPS / TLS** on your sites and APIs | Recorded sessions can be decrypted; certificates can be forged |
| **VPN and SSH** | An attacker can impersonate your gateway or servers |
| **SSO tokens** (JWTs signed RS256 / ES256) | Logins and identities can be faked |
| **Code and firmware signing** | Malware can look like a genuine, signed update |
| **Email** (S/MIME, PGP) | Old archives can be decrypted, messages spoofed |
| **Long-lived data** (health, finance, IP) | Anything that must stay secret 5+ years is exposed to harvest-now-decrypt-later today |

**Who gets hurt:** employees (faked VPN or SSO logins, old emails decrypted) and customers (recorded sessions and personal data leaking, fake "signed" app updates). For the business that means breach notifications, regulatory exposure and lost trust. These are "could" risks, not a present-day break, but recordings made today don't expire.

## The fix already exists

In August 2024, NIST published the first three post-quantum standards:[^nist-fips]

- **ML-KEM** (FIPS 203) for key exchange
- **ML-DSA** (FIPS 204) and **SLH-DSA** (FIPS 205) for digital signatures

They're built on lattice and hash-based math, which has no known quantum shortcut. The practical way to deploy them today is **hybrid** key exchange, X25519 plus ML-KEM-768, so you're protected as long as *either* algorithm holds. Chrome moved its post-quantum key exchange to ML-KEM in Chrome 131, back in late 2024.[^chrome-mlkem] Cloudflare reports that 73% of browser connections to it are already post-quantum encrypted, and it brought its fully post-quantum target forward from 2029 to 2027.[^cloudflare]

![Timeline: NIST post-quantum standards 2024, Chrome P-256 cutoff March 2027, labs migrate first half of 2027, NIST deprecates RSA/ECC after 2030 and disallows after 2035]({{ '/assets/blog/quantum-harvest-now-decrypt-later/timeline.svg' | relative_url }})

NIST's migration roadmap (IR 8547) will **deprecate quantum-vulnerable public-key cryptography after 2030** and **disallow it after 2035**.[^nist-ir]

## Do this now

1. **Inventory every RSA and ECC key.** Certificates, SSH keys, signing keys, VPN configs, and the libraries that use them. This "crypto bill of materials" is the foundation for everything else.
2. **Turn on hybrid post-quantum TLS** (X25519MLKEM768) at your CDN, load balancer and clients. Many CDNs offer it as a setting, and Google recommends it for every site.[^chrome]
3. **Check certificate chains for ECDSA P-256 CA keys** and reissue before **March 15, 2027**, or Chrome users will see a full-page warning.[^chrome]
4. **Ask your vendors** (cloud, VPN, identity provider, HSM, payments) for their post-quantum roadmap, and write it into contracts.

**Also worth doing:** build *crypto agility*, so an algorithm can be swapped by configuration rather than a rewrite. Prioritise long-lived secrets and firmware signing first. And budget early for hardware, such as HSMs and smart cards, that can't simply be patched.

## References

[^anthropic-aes]: Anthropic research post on discovering cryptographic weaknesses, July 2026. <https://www.anthropic.com/research/discovering-cryptographic-weaknesses>
[^hackindex]: HackIndex, research note on whether RSA-2048 is cracked, 2026. <https://hackindex.io/research/is-rsa-2048-cracked>. See also Nanosek's timeline: <https://www.nanosek.com/blog/post-quantum-encryption-fact-check-2026>
[^nsa]: The Quantum Insider, on the NSA's push for faster post-quantum migration, December 2, 2026. <https://thequantuminsider.com/2026/12/02/nsa-faster-post-quantum-cryptography-migration/>
[^chrome]: Google, on keeping HTTPS connections safe in Chrome (P-256 CA distrust), December 2026. <https://blog.google/security/keeping-https-connections-safe-in-chrome/>
[^joint]: OpenAI and Anthropic, joint statement on recent advances in cryptography, December 2026. <https://openai.com/index/joint-statement-recent-advances-cryptography/>
[^nist-fips]: NIST, "NIST releases first 3 finalized post-quantum encryption standards", August 13, 2024. <https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards>
[^chrome-mlkem]: Google Security Blog, "A new path for Kyber on the web", September 13, 2024. <https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html>
[^cloudflare]: Cloudflare blog, Project Quantum Leap, 2026. <https://blog.cloudflare.com/project-quantum-leap/>
[^nist-ir]: Help Net Security, on NIST IR 8547 and the post-quantum migration roadmap, October 28, 2026. <https://www.helpnetsecurity.com/2026/10/28/nist-post-quantum-cryptography-migration-roadmap/>
