---
layout: post
title: "Hackers are stealing your data now, to read it later"
tags: [Security, Quantum, Encryption]
reel: https://www.instagram.com/reel/Dg-TNBeAigY/
reel_slug: rsa-ecc-quantum
---
Why would anyone steal data they can't read? Because they're betting the math that guards it, RSA and elliptic curves (ECC), is about to break. Record the traffic today, decrypt it later. It's called **harvest now, decrypt later**.

## Why now

In December 2026, AI labs reported weaknesses in the math behind public-key crypto, and the NSA's advice was blunt: move to post-quantum now. A large enough quantum computer breaks RSA and ECC outright, and anything recorded before the switch is exposed.

## Where it hits a business

- **HTTPS** on your sites and APIs
- **VPN and SSH**, the doors your team walks through
- **Code signing**, the proof that an update really came from you
- **Long-lived data**: contracts, health records, anything that still matters in ten years

For employees, that means faked VPN or SSO logins and old emails decrypted. For your users, it means recorded sessions leaking and fake "signed" app updates.

## The fix

Post-quantum cryptography, standardised by NIST:

- **ML-KEM** for key exchange
- **ML-DSA** for signatures

The timeline: big platforms switch through 2027, NIST deprecates RSA and ECC after 2030, and they're disallowed by 2035.

## Do this now

1. **Inventory every RSA and ECC key** you own: certificates, SSH keys, signing keys, VPN.
2. **Turn on hybrid post-quantum TLS** where your load balancer or CDN supports it.
3. **Fix P-256 certificate chains before March 15, 2027**, when Chrome's change lands.
4. **Ask your vendors** for their post-quantum roadmap, in writing.
