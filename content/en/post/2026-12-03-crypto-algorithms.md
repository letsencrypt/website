---
author: Josh Aas
date: 2026-12-03T00:00:00Z
slug: crypto-algorithms
title: "Cryptographic Algorithm Plans and Recommendations"
excerpt: "Guidance and plans for TLS certificate cryptographic algorithms."
display_support_us_footer: true
display_inline_newsletter_embed: false
---

In light of recent warnings regarding the security of various cryptographic algorithms, including this week’s [NSA advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), we would like to provide some information about our plans going forward.

## Post-Quantum Plans

Our engineers have been busy implementing support for post-quantum algorithms in TLS certificates. These will use the ML-DSA algorithm. Specifically, we have been building the software and infrastructure we need to issue [Merkle Tree Certificates](/2026/06/03/pq-certs.html) (MTCs).

Given recent information, we will be accelerating this work. We do not have a specific timeline to announce, but we are aiming to make MTCs generally available in early February 2027. Timing depends on both our own progress and coordination with other PKI ecosystem stakeholders including root programs and browsers.

We recommend that all ACME client developers implement support for MTCs. This includes adding support for [profiles](https://www.ietf.org/archive/id/draft-ietf-acme-profiles-03.html), ensuring ML-DSA is a supported algorithm, and adding support for acquiring [landmark relative certificates](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html#name-acme-extensions). ACME client users should make sure to upgrade to the latest version.

## ECDSA Key Sizes

[Let’s Encrypt’s ECDSA roots and intermediates](/certificates/) use 384 bit keys.

For end-entity certificates, Let’s Encrypt currently supports two different ECDSA key sizes: 256 bits and 384 bits. Which one we issue depends on which key type the ACME client requests. We recommend that all ACME clients requesting ECDSA certificates default to requesting 384 bit certificates.

## RSA Key Sizes

Let’s Encrypt’s RSA roots use 4096 bit keys and our RSA intermediates use 2048 bit keys. We may change our RSA intermediate certificates to larger key sizes, either 3072 or 4096 bits. We will announce any changes when plans are finalized.

For end-entity certificates, Let’s Encrypt currently supports three different RSA key sizes: 2048 bits, 3072 bits, and 4096 bits. Which one we issue depends on which key type the ACME client requests. We recommend that all ACME clients requesting RSA certificates default to requesting 3072 bit certificates.

## Stay Tuned

Things are moving quickly in this space, we will do our best to ensure our community stays updated.
