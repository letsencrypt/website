---
title: Chains of Trust
linkTitle: Chains of Trust (Root and Intermediate Certificates)
slug: certificates
lastmod: 2026-12-02
show_lastmod: 1
---

This page describes all of the current and relevant historical Certification Authorities operated by Let's Encrypt. Note that a CA is most correctly thought of as a key and a name: any given CA may be represented by _multiple_ certificates which all contain the same Subject and Public Key Information. In such cases, we have provided the details of all certificates which represent the CA. If you're looking for the Trust Anchor IDs associated with these CAs, see our page on [Object Identifiers](/docs/oids).

[![ISRG Certificate Hierarchy Diagram, as of July 2026](/images/isrg-hierarchy.png)](/images/isrg-hierarchy-full.png)

# Root CAs

Our root key material is kept safely offline. We issue end-entity certificates to subscribers from the intermediates described in the next section.

Note that Root CAs don't have expiration dates in quite the same way that other certificates do. Although their self-signed certificates do contain a `notAfter` date, Root Programs and Trust Stores may decide to trust a Root CA beyond that date, or terminate trust in it before that date. As such, the end-of-validity dates given below are approximate, based on current Root Program policies.

* **ISRG Root X1**
  * Subject: `C=US, O=Internet Security Research Group, CN=ISRG Root X1`
  * Key type: `RSA 4096`
  * Trusted until: 2030-06-04 (generated 2015-06-04)
  * CA details: [crt.sh](https://crt.sh/?caid=7394), [issued certs](https://crt.sh/?Identity=%25&iCAID=7394)
  * Certificate details (self-signed): [crt.sh](https://crt.sh/?id=9314791), [ctlogs.dev](https://ctlogs.dev/ca/96bcec06264976f37460779acf28c5a7cfe8a3c0aae11a8ffcee05c0bddf08c6), [der](/certs/isrgrootx1.der), [pem](/certs/isrgrootx1.pem), [txt](/certs/isrgrootx1.txt)
  * Certificate details (cross-signed by DST Root CA X3): [crt.sh](https://crt.sh/?id=3958242236), [ctlogs.dev](https://ctlogs.dev/ca/6d99fb265eb1c5b3744765fcbc648f3cd8e1bffafdc4c2f99b9d47cf7ff1c24f), [der](/certs/isrg-root-x1-cross-signed.der), [pem](/certs/isrg-root-x1-cross-signed.pem), [txt](/certs/isrg-root-x1-cross-signed.txt) (retired)
  * CRL hostname: `x1.c.lencr.org`
  * Test websites: [valid](https://valid.x1.test-certs.letsencrypt.org/), [revoked](https://revoked.x1.test-certs.letsencrypt.org/), [expired](https://expired.x1.test-certs.letsencrypt.org/)
* **ISRG Root X2**
  * Subject: `C=US, O=Internet Security Research Group, CN=ISRG Root X2`
  * Key type: `ECDSA P-384`
  * Trusted until: 2035-09-04 (generated 2020-09-04)
  * CA details: [crt.sh](https://crt.sh/?caid=183269), [issued certs](https://crt.sh/?Identity=%25&iCAID=183269)
  * Certificate details (self-signed): [crt.sh](https://crt.sh/?id=3335562555), [ctlogs.dev](https://ctlogs.dev/ca/69729b8e15a86efc177a57afb7171dfc64add28c2fca8cf1507e34453ccb1470), [der](/certs/isrg-root-x2.der), [pem](/certs/isrg-root-x2.pem), [txt](/certs/isrg-root-x2.txt)
  * Certificate details (cross-signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=26318342271), [ctlogs.dev](https://ctlogs.dev/ca/ee5f7abd6981bb0255632cd8f49283451b4b18844d12040b44ee00f07b8fe2c6), [der](/certs/gen-y/root-x2-by-x1.der), [pem](/certs/gen-y/root-x2-by-x1.pem), [txt](/certs/gen-y/root-x2-by-x1.txt)
  * CRL hostname: `x2.c.lencr.org`
  * Test websites: [valid](https://valid.x2.test-certs.letsencrypt.org/), [revoked](https://revoked.x2.test-certs.letsencrypt.org/), [expired](https://expired.x2.test-certs.letsencrypt.org/)

These roots have been submitted for inclusion in Root Program Trust Stores, but are not yet widely trusted:

* **ISRG Root YE**
  * Subject: `C=US, O=ISRG, CN=Root YE`
  * Key type: `ECDSA P-384`
  * Trusted until: N/A (generated 2025-09-03)
  * CA details: [crt.sh](https://crt.sh/?caid=430535), [issued certs](https://crt.sh/?Identity=%25&iCAID=430535)
  * Certificate details (self-signed): [crt.sh](https://crt.sh/?id=20878464462), [ctlogs.dev](https://ctlogs.dev/ca/e14ffcad5b0025731006caa43a121a22d8e9700f4fb9cf852f02a708aa5d5666), [der](/certs/gen-y/root-ye.der), [pem](/certs/gen-y/root-ye.pem), [txt](/certs/gen-y/root-ye.txt)
  * Certificate details (cross-signed by ISRG Root X2): [crt.sh](https://crt.sh/?id=26318342272), [ctlogs.dev](https://ctlogs.dev/ca/0fc0901cca2bae9e9fdbb02d50d02f1094f7b36672086991b9e897626dc485f0), [der](/certs/gen-y/root-ye-by-x2.der), [pem](/certs/gen-y/root-ye-by-x2.pem), [txt](/certs/gen-y/root-ye-by-x2.txt)
  * CRL hostname: `ye.c.lencr.org`
  * Test websites: [valid](https://valid.ye.test-certs.letsencrypt.org/), [revoked](https://revoked.ye.test-certs.letsencrypt.org/), [expired](https://expired.ye.test-certs.letsencrypt.org/)
* **ISRG Root YR**
  * Subject: `C=US, O=ISRG, CN=Root YR`
  * Key type: `RSA 4096`
  * Trusted until: N/A (generated 2025-09-03)
  * CA details: [crt.sh](https://crt.sh/?caid=430543), [issued certs](https://crt.sh/?Identity=%25&iCAID=430543)
  * Certificate details (self-signed): [crt.sh](https://crt.sh/?id=20878464596), [ctlogs.dev](https://ctlogs.dev/ca/e57b7e6f150c419102e8d5c055729ff967b9d1a829bf00cec89ca604ebf4a86f), [der](/certs/gen-y/root-yr.der), [pem](/certs/gen-y/root-yr.pem), [txt](/certs/gen-y/root-yr.txt)
  * Certificate details (cross-signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=26318342273), [ctlogs.dev](https://ctlogs.dev/ca/072639d0b140d5bffae16ad9c3f6cc6086040621f51ee61a6d46a8915c07cf76), [der](/certs/gen-y/root-yr-by-x1.der), [pem](/certs/gen-y/root-yr-by-x1.pem), [txt](/certs/gen-y/root-yr-by-x1.txt)
  * CRL hostname: `yr.c.lencr.org`
  * Test websites: [valid](https://valid.yr.test-certs.letsencrypt.org/), [revoked](https://revoked.yr.test-certs.letsencrypt.org/), [expired](https://expired.yr.test-certs.letsencrypt.org/)

For additional information on the compatibility of our root certificates with various devices and trust stores, see [Certificate Compatibility](/docs/cert-compat).

# Subordinate (Intermediate) CAs

We currently maintain four intermediates in active rotation. Subscriber certificates containing an ECDSA public key will be issued from one of the ECDSA intermediates; similarly, Subscriber certificates containing an RSA public key will be issued from one of the RSA intermediates.

* **Let's Encrypt YE1**
  * Subject: `C=US, O=Let's Encrypt, CN=YE1`
  * Key type: `ECDSA P-384`
  * Valid until: 2028-09-02
  * CA details: [crt.sh](https://crt.sh/?caid=432952), [issued certs](https://crt.sh/?Identity=%25&iCAID=432952)
  * Certificate details: [crt.sh](https://crt.sh/?id=21202439416), [ctlogs.dev](https://ctlogs.dev/ca/a2372d06431e9716365eeed47ec020351497d182fcc038e457e58168a03cac07), [der](/certs/gen-y/int-ye1.der), [pem](/certs/gen-y/int-ye1.pem), [txt](/certs/gen-y/int-ye1.txt)
  * CRL hostname: `ye1.c.lencr.org`
  * Chains:
    * EE ← YE1 ← Root YE ← ISRG Root X2 ← ISRG Root X1 (Default)
    * EE ← YE1 ← Root YE ← ISRG Root X2
    * EE ← YE1 ← Root YE
* **Let's Encrypt YE2**
  * Subject: `C=US, O=Let's Encrypt, CN=YE2`
  * Key type: `ECDSA P-384`
  * Valid until: 2028-09-02
  * CA details: [crt.sh](https://crt.sh/?caid=431054), [issued certs](https://crt.sh/?Identity=%25&iCAID=431054)
  * Certificate details: [crt.sh](https://crt.sh/?id=20947047102), [ctlogs.dev](https://ctlogs.dev/ca/97658de8c68dfa98ace1e5028a63d54a1aae911b3e21471076c6850cd08cbab4), [der](/certs/gen-y/int-ye2.der), [pem](/certs/gen-y/int-ye2.pem), [txt](/certs/gen-y/int-ye2.txt)
  * CRL hostname: `ye2.c.lencr.org`
  * Chains:
    * EE ← YE2 ← Root YE ← ISRG Root X2 ← ISRG Root X1 (Default)
    * EE ← YE2 ← Root YE ← ISRG Root X2
    * EE ← YE2 ← Root YE
* **Let's Encrypt YR1**
  * Subject: `C=US, O=Let's Encrypt, CN=YR1`
  * Key type: `RSA 2048`
  * Valid until: 2028-09-02
  * CA details: [crt.sh](https://crt.sh/?caid=432476), [issued certs](https://crt.sh/?Identity=%25&iCAID=432476)
  * Certificate details: [crt.sh](https://crt.sh/?id=21135538541), [ctlogs.dev](https://ctlogs.dev/ca/13949634d99cd6fd6aa80bc034fefacceb1969feef986586713ecdbb05758d3f), [der](/certs/gen-y/int-yr1.der), [pem](/certs/gen-y/int-yr1.pem), [txt](/certs/gen-y/int-yr1.txt)
  * CRL hostname: `yr1.c.lencr.org`
  * Chains:
    * EE ← YR1 ← Root YR ← ISRG Root X1 (Default)
    * EE ← YR1 ← Root YR
* **Let's Encrypt YR2**
  * Subject: `C=US, O=Let's Encrypt, CN=YR2`
  * Key type: `RSA 2048`
  * Valid until: 2028-09-02
  * CA details: [crt.sh](https://crt.sh/?caid=432477), [issued certs](https://crt.sh/?Identity=%25&iCAID=432477)
  * Certificate details: [crt.sh](https://crt.sh/?id=21135538542), [ctlogs.dev](https://ctlogs.dev/ca/238b85a0099c65b970477d5724f1a1d475ce5058cffe4efa8733899bdb863c47), [der](/certs/gen-y/int-yr2.der), [pem](/certs/gen-y/int-yr2.pem), [txt](/certs/gen-y/int-yr2.txt)
  * CRL hostname: `yr2.c.lencr.org`
  * Chains:
    * EE ← YR2 ← Root YR ← ISRG Root X1 (Default)
    * EE ← YR2 ← Root YR

Click below for details on additional intermediates which are not part of the active issuance hierarchy:

<details>
<summary>Backup</summary>

These intermediate CAs have currently-valid certificates, but are not being issued from. We may begin issuing Subscriber certificates from them at any time, without warning.

* **Let's Encrypt YE3**
  * Subject: `C=US, O=Let's Encrypt, CN=YE3`
  * Key type: `ECDSA P-384`
  * Valid until: 2028-09-02
  * CA details: [crt.sh](https://crt.sh/?caid=432914), [issued certs](https://crt.sh/?Identity=%25&iCAID=432914)
  * Certificate details: [crt.sh](https://crt.sh/?id=21198235460), [ctlogs.dev](https://ctlogs.dev/ca/82bcfc482cc19f71e6f98f4a027616ebda6d47096d408b336160d1c0ef8b995a), [der](/certs/gen-y/int-ye3.der), [pem](/certs/gen-y/int-ye3.pem), [txt](/certs/gen-y/int-ye3.txt)
  * CRL hostname: `ye3.c.lencr.org`
* **Let's Encrypt YR3**
  * Subject: `C=US, O=Let's Encrypt, CN=YR3`
  * Key type: `RSA 2048`
  * Valid until: 2028-09-02
  * CA details: [crt.sh](https://crt.sh/?caid=432480), [issued certs](https://crt.sh/?Identity=%25&iCAID=432480)
  * Certificate details: [crt.sh](https://crt.sh/?id=21135539529), [ctlogs.dev](https://ctlogs.dev/ca/35500cb63b8d9769528d65d87220f51c069807a595acbf2fb6eca38fbe0a4bd2), [der](/certs/gen-y/int-yr3.der), [pem](/certs/gen-y/int-yr3.pem), [txt](/certs/gen-y/int-yr3.txt)
  * CRL hostname: `yr3.c.lencr.org`

</details>

<details>
<summary>Retired</summary>

These intermediate CAs are no longer being used to issue Subscriber certificates. Those which issued any certificates will continue producing CRLs until they expire.

* **Let's Encrypt E5**
  * Subject: `C=US, O=Let's Encrypt, CN=E5`
  * Key type: `ECDSA P-384`
  * Valid until: 2027-03-12
  * CA details: [crt.sh](https://crt.sh/?caid=295810), [issued certs](https://crt.sh/?Identity=%25&iCAID=295810)
  * Certificate details (signed by ISRG Root X2): [crt.sh](https://crt.sh/?id=12396132891), [ctlogs.dev](https://ctlogs.dev/ca/e788d14b0436b5120bbee3f15c15badf08c1407fe72568a4f16f9151c380e1e3), [der](/certs/2024/e5.der), [pem](/certs/2024/e5.pem), [txt](/certs/2024/e5.txt)
  * Certificate details (cross-signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=12396132892), [ctlogs.dev](https://ctlogs.dev/ca/5dfdb3cf31b26f23d87c09f3a0cef642f64069a9fb7cfe29270bb5dc0f1e16bb), [der](/certs/2024/e5-cross.der), [pem](/certs/2024/e5-cross.pem), [txt](/certs/2024/e5-cross.txt)
  * CRL hostname: `e5.c.lencr.org`
* **Let's Encrypt E6**
  * Subject: `C=US, O=Let's Encrypt, CN=E6`
  * Key type: `ECDSA P-384`
  * Valid until: 2027-03-12
  * CA details: [crt.sh](https://crt.sh/?caid=295819), [issued certs](https://crt.sh/?Identity=%25&iCAID=295819)
  * Certificate details (signed by ISRG Root X2): [crt.sh](https://crt.sh/?id=12396132905), [ctlogs.dev](https://ctlogs.dev/ca/065ab7d2a050f947587121765d8d070c0e1330d5798faa42c2072749ed293762), [der](/certs/2024/e6.der), [pem](/certs/2024/e6.pem), [txt](/certs/2024/e6.txt)
  * Certificate details (cross-signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=12396132904), [ctlogs.dev](https://ctlogs.dev/ca/76e9e288aafc0e37f4390cbf946aad997d5c1c901b3ce513d3d8fadbabe2ab85), [der](/certs/2024/e6-cross.der), [pem](/certs/2024/e6-cross.pem), [txt](/certs/2024/e6-cross.txt)
  * CRL hostname: `e6.c.lencr.org`
* **Let's Encrypt E7**
  * Subject: `C=US, O=Let's Encrypt, CN=E7`
  * Key type: `ECDSA P-384`
  * Valid until: 2027-03-12
  * CA details: [crt.sh](https://crt.sh/?caid=295813), [issued certs](https://crt.sh/?Identity=%25&iCAID=295813)
  * Certificate details (signed by ISRG Root X2): [crt.sh](https://crt.sh/?id=12396132900), [ctlogs.dev](https://ctlogs.dev/ca/54715420224c5b65beed018dc3940d7338c577e322d5488f633d8c6a8fed61b2), [der](/certs/2024/e7.der), [pem](/certs/2024/e7.pem), [txt](/certs/2024/e7.txt)
  * Certificate details (cross-signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=12396132895), [ctlogs.dev](https://ctlogs.dev/ca/aeb1fd7410e83bc96f5da3c6a7c2c1bb836d1fa5cb86e708515890e428a8770b), [der](/certs/2024/e7-cross.der), [pem](/certs/2024/e7-cross.pem), [txt](/certs/2024/e7-cross.txt)
  * CRL hostname: `e7.c.lencr.org`
* **Let's Encrypt E8**
  * Subject: `C=US, O=Let's Encrypt, CN=E8`
  * Key type: `ECDSA P-384`
  * Valid until: 2027-03-12
  * CA details: [crt.sh](https://crt.sh/?caid=295809), [issued certs](https://crt.sh/?Identity=%25&iCAID=295809)
  * Certificate details (signed by ISRG Root X2): [crt.sh](https://crt.sh/?id=12396132890), [ctlogs.dev](https://ctlogs.dev/ca/ac1274542267f17b525535b5563bf731febb182533b46a82dc869cb64eb528c0), [der](/certs/2024/e8.der), [pem](/certs/2024/e8.pem), [txt](/certs/2024/e8.txt)
  * Certificate details (cross-signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=12396132901), [ctlogs.dev](https://ctlogs.dev/ca/83624fd338c8d9b023c18a67cb7a9c0519da43d11775b4c6cbdad45c3d997c52), [der](/certs/2024/e8-cross.der), [pem](/certs/2024/e8-cross.pem), [txt](/certs/2024/e8-cross.txt)
  * CRL hostname: `e8.c.lencr.org`
* **Let's Encrypt E9**
  * Subject: `C=US, O=Let's Encrypt, CN=E9`
  * Key type: `ECDSA P-384`
  * Valid until: 2027-03-12
  * CA details: [crt.sh](https://crt.sh/?caid=295812), [issued certs](https://crt.sh/?Identity=%25&iCAID=295812)
  * Certificate details (signed by ISRG Root X2): [crt.sh](https://crt.sh/?id=12396132899), [ctlogs.dev](https://ctlogs.dev/ca/4185df97806c2ba76f1d79823f112ffa639a49ccdc990908102067ab6412b886), [der](/certs/2024/e9.der), [pem](/certs/2024/e9.pem), [txt](/certs/2024/e9.txt)
  * Certificate details (cross-signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=12396132894), [ctlogs.dev](https://ctlogs.dev/ca/fde88f2d4f8913d3dc1664d5f8de51e07fe2abfed93b45acad5a29bfebaa23fb), [der](/certs/2024/e9-cross.der), [pem](/certs/2024/e9-cross.pem), [txt](/certs/2024/e9-cross.txt)
  * CRL hostname: `e9.c.lencr.org`
* **Let's Encrypt R10**
  * Subject: `C=US, O=Let's Encrypt, CN=R10`
  * Key type: `RSA 2048`
  * Valid until: 2027-03-12
  * CA details: [crt.sh](https://crt.sh/?caid=295814), [issued certs](https://crt.sh/?Identity=%25&iCAID=295814)
  * Certificate details (signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=12396132896), [ctlogs.dev](https://ctlogs.dev/ca/9d7c3f1aa6ad2b2ec0d5cf1e246f8d9ae6cbc9fd0755ad37bb974b1f2fb603f3), [der](/certs/2024/r10.der), [pem](/certs/2024/r10.pem), [txt](/certs/2024/r10.txt)
  * CRL hostname: `r10.c.lencr.org`
* **Let's Encrypt R11**
  * Subject: `C=US, O=Let's Encrypt, CN=R11`
  * Key type: `RSA 2048`
  * Valid until: 2027-03-12
  * CA details: [crt.sh](https://crt.sh/?caid=295815), [issued certs](https://crt.sh/?Identity=%25&iCAID=295815)
  * Certificate details (signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=12396132897), [ctlogs.dev](https://ctlogs.dev/ca/591e9ce6c863d3a079e9fabe1478c7339a26b21269dde795211361024ae31a44), [der](/certs/2024/r11.der), [pem](/certs/2024/r11.pem), [txt](/certs/2024/r11.txt)
  * CRL hostname: `r11.c.lencr.org`
* **Let's Encrypt R12**
  * Subject: `C=US, O=Let's Encrypt, CN=R12`
  * Key type: `RSA 2048`
  * Valid until: 2027-03-12
  * CA details: [crt.sh](https://crt.sh/?caid=295816), [issued certs](https://crt.sh/?Identity=%25&iCAID=295816)
  * Certificate details (signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=12396132898), [ctlogs.dev](https://ctlogs.dev/ca/131fce7784016899a5a00203a9efc80f18ebbd75580717edc1553580930836ec), [der](/certs/2024/r12.der), [pem](/certs/2024/r12.pem), [txt](/certs/2024/r12.txt)
  * CRL hostname: `r12.c.lencr.org`
* **Let's Encrypt R13**
  * Subject: `C=US, O=Let's Encrypt, CN=R13`
  * Key type: `RSA 2048`
  * Valid until: 2027-03-12
  * CA details: [crt.sh](https://crt.sh/?caid=295817), [issued certs](https://crt.sh/?Identity=%25&iCAID=295817)
  * Certificate details (signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=12396132902), [ctlogs.dev](https://ctlogs.dev/ca/d3b128216a843f8ef1321501f5df52a5df52939ee2c19297712cd3de4d419354), [der](/certs/2024/r13.der), [pem](/certs/2024/r13.pem), [txt](/certs/2024/r13.txt)
  * CRL hostname: `r13.c.lencr.org`
* **Let's Encrypt R14**
  * Subject: `C=US, O=Let's Encrypt, CN=R14`
  * Key type: `RSA 2048`
  * Valid until: 2027-03-12
  * CA details: [crt.sh](https://crt.sh/?caid=295818), [issued certs](https://crt.sh/?Identity=%25&iCAID=295818)
  * Certificate details (signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=12396132903), [ctlogs.dev](https://ctlogs.dev/ca/24d45aa9b8d6053d281f3842c8cc0c6c1af7ccdfd42dd5c12f6a74fa9323f7a2), [der](/certs/2024/r14.der), [pem](/certs/2024/r14.pem), [txt](/certs/2024/r14.txt)
  * CRL hostname: `r14.c.lencr.org`

</details>

<details>
<summary>Expired</summary>

These intermediate CAs cannot issue Subscriber Certificates.

* **Let's Encrypt Authority X1**
  * Subject: `C=US, O=Let's Encrypt, CN=Let's Encrypt Authority X1`
  * Key type: `RSA 2048`
  * Valid until: 2020-06-04 (expired)
  * CA details: [crt.sh](https://crt.sh/?caid=7395), [issued certs](https://crt.sh/?Identity=%25&iCAID=7395)
  * Certificate details (signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=9314792), [ctlogs.dev](https://ctlogs.dev/ca/bdee0d7c8f9c278f14ea9b6a4f90ed665a9f56db0a56b1cdda6765912f398a5e), [der](/certs/letsencryptauthorityx1.der), [pem](/certs/letsencryptauthorityx1.pem), [txt](/certs/letsencryptauthorityx1.txt)
  * Certificate details (cross-signed by IdenTrust): [crt.sh](https://crt.sh/?id=10235198), [ctlogs.dev](https://ctlogs.dev/ca/7fdce3bf4103c2684b3adbb5792884bd45c75094c217788863950346f79c90a3), [der](/certs/lets-encrypt-x1-cross-signed.der), [pem](/certs/lets-encrypt-x1-cross-signed.pem), [txt](/certs/lets-encrypt-x1-cross-signed.txt)
* **Let's Encrypt Authority X2**
  * Subject: `C=US, O=Let's Encrypt, CN=Let's Encrypt Authority X2`
  * Key type: `RSA 2048`
  * Valid until: 2020-06-04 (expired)
  * CA details: [crt.sh](https://crt.sh/?caid=9745), [issued certs](https://crt.sh/?Identity=%25&iCAID=9745)
  * Certificate details (signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=12721505), [ctlogs.dev](https://ctlogs.dev/ca/e4eb54a7ffa552ef64d8e1ae338b69be909c29e6af57170a2f6f44df225e5a14), [der](/certs/letsencryptauthorityx2.der), [pem](/certs/letsencryptauthorityx2.pem), [txt](/certs/letsencryptauthorityx2.txt)
  * Certificate details (cross-signed by IdenTrust): [crt.sh](https://crt.sh/?id=10970235), [ctlogs.dev](https://ctlogs.dev/ca/ec0c6ca496a67a13342fec5221f68d4b3e53b1bc22f6e4bccc9c68f0415cdea4), [der](/certs/lets-encrypt-x2-cross-signed.der), [pem](/certs/lets-encrypt-x2-cross-signed.pem), [txt](/certs/lets-encrypt-x2-cross-signed.txt)
* **Let's Encrypt Authority X3**
  * Subject: `C=US, O=Let's Encrypt, CN=Let's Encrypt Authority X3`
  * Key type: `RSA 2048`
  * Valid until: 2021-10-06 (expired)
  * CA details: [crt.sh](https://crt.sh/?caid=16418), [issued certs](https://crt.sh/?Identity=%25&iCAID=16418)
  * Certificate details (signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=47997543), [ctlogs.dev](https://ctlogs.dev/ca/731d3d9cfaa061487a1d71445a42f67df0afca2a6c2d2f98ff7b3ce112b1f568), [der](/certs/letsencryptauthorityx3.der), [pem](/certs/letsencryptauthorityx3.pem), [txt](/certs/letsencryptauthorityx3.txt)
  * Certificate details (cross-signed by IdenTrust): [crt.sh](https://crt.sh/?id=15706126), [ctlogs.dev](https://ctlogs.dev/ca/25847d668eb4f04fdd40b12b6b0740c567da7d024308eb6c2c96fe41d9de218d), [der](/certs/lets-encrypt-x3-cross-signed.der), [pem](/certs/lets-encrypt-x3-cross-signed.pem), [txt](/certs/lets-encrypt-x3-cross-signed.txt)
* **Let's Encrypt Authority X4**
  * Subject: `C=US, O=Let's Encrypt, CN=Let's Encrypt Authority X4`
  * Key type: `RSA 2048`
  * Valid until: 2021-10-06 (expired)
  * CA details: [crt.sh](https://crt.sh/?caid=16429), [issued certs](https://crt.sh/?Identity=%25&iCAID=16429)
  * Certificate details (signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=47997546), [ctlogs.dev](https://ctlogs.dev/ca/5de9152bed31fa0515dd1fc746133f1327562ef72a84cf2d2403e748a604d0d4), [der](/certs/letsencryptauthorityx4.der), [pem](/certs/letsencryptauthorityx4.pem), [txt](/certs/letsencryptauthorityx4.txt)
  * Certificate details (cross-signed by IdenTrust): [crt.sh](https://crt.sh/?id=15710291), [ctlogs.dev](https://ctlogs.dev/ca/a74b0c32b65b95fe2c4f8f098947a68b695033bed0b51dd8b984ecae89571bb6), [der](/certs/lets-encrypt-x4-cross-signed.der), [pem](/certs/lets-encrypt-x4-cross-signed.pem), [txt](/certs/lets-encrypt-x4-cross-signed.txt)
* **Let's Encrypt E1**
  * Subject: `C=US, O=Let's Encrypt, CN=E1`
  * Key type: `ECDSA P-384`
  * Valid until: 2025-09-15 (expired)
  * CA details: [crt.sh](https://crt.sh/?caid=183283), [issued certs](https://crt.sh/?Identity=%25&iCAID=183283)
  * Certificate details (signed by ISRG Root X2): [crt.sh](https://crt.sh/?id=3334671964), [ctlogs.dev](https://ctlogs.dev/ca/46494e30379059df18be52124305e606fc59070e5b21076ce113954b60517cda), [der](/certs/lets-encrypt-e1.der), [pem](/certs/lets-encrypt-e1.pem), [txt](/certs/lets-encrypt-e1.txt)
  * CRL hostname: `e1.c.lencr.org`
* **Let's Encrypt E2**
  * Subject: `C=US, O=Let's Encrypt, CN=E2`
  * Key type: `ECDSA P-384`
  * Valid until: 2025-09-15 (expired)
  * CA details: [crt.sh](https://crt.sh/?caid=183284), [issued certs](https://crt.sh/?Identity=%25&iCAID=183284)
  * Certificate details (signed by ISRG Root X2): [crt.sh](https://crt.sh/?id=3334671963), [ctlogs.dev](https://ctlogs.dev/ca/bacde0463053ce1d62f8be74370bbae79d4fcaf19fc07643aef195e6a59bd578), [der](/certs/lets-encrypt-e2.der), [pem](/certs/lets-encrypt-e2.pem), [txt](/certs/lets-encrypt-e2.txt)
  * CRL hostname: `e2.c.lencr.org`
* **Let's Encrypt R3**
  * Subject: `C=US, O=Let's Encrypt, CN=R3`
  * Key type: `RSA 2048`
  * Valid until: 2025-09-15 (expired)
  * CA details: [crt.sh](https://crt.sh/?caid=183267), [issued certs](https://crt.sh/?Identity=%25&iCAID=183267)
  * Certificate details (signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=3334561879), [ctlogs.dev](https://ctlogs.dev/ca/67add1166b020ae61b8f5fc96813c04c2aa589960796865572a3c7e737613dfd), [der](/certs/lets-encrypt-r3.der), [pem](/certs/lets-encrypt-r3.pem), [txt](/certs/lets-encrypt-r3.txt)
  * Certificate details (cross-signed by IdenTrust): [crt.sh](https://crt.sh/?id=3479778542), [ctlogs.dev](https://ctlogs.dev/ca/730c1bdcd85f57ce5dc0bba733e5f1ba5a925b2a771d640a26f7a454224dad3b), [der](/certs/lets-encrypt-r3-cross-signed.der), [pem](/certs/lets-encrypt-r3-cross-signed.pem), [txt](/certs/lets-encrypt-r3-cross-signed.txt)
  * CRL hostname: `r3.c.lencr.org`
* **Let's Encrypt R4**
  * Subject: `C=US, O=Let's Encrypt, CN=R4`
  * Key type: `RSA 2048`
  * Valid until: 2025-09-15 (expired)
  * CA details: [crt.sh](https://crt.sh/?caid=183268), [issued certs](https://crt.sh/?Identity=%25&iCAID=183268)
  * Certificate details (signed by ISRG Root X1): [crt.sh](https://crt.sh/?id=3334561877), [ctlogs.dev](https://ctlogs.dev/ca/1a07529a8b3f01d231dfad2abdf71899200bb65cd7e03c59fa82272533355b74), [der](/certs/lets-encrypt-r4.der), [pem](/certs/lets-encrypt-r4.pem), [txt](/certs/lets-encrypt-r4.txt)
  * Certificate details (cross-signed by IdenTrust): [crt.sh](https://crt.sh/?id=3479778543), [ctlogs.dev](https://ctlogs.dev/ca/5a8f16fda448d783481cca57a2428d174dad8c60943ceb28f661ae31fd39a5fa), [der](/certs/lets-encrypt-r4-cross-signed.der), [pem](/certs/lets-encrypt-r4-cross-signed.pem), [txt](/certs/lets-encrypt-r4-cross-signed.txt)
  * CRL hostname: `r4.c.lencr.org`

</details>

<p><!-- to get the right line spacing after a block element --></p>

# Chains

When an ACME client downloads a newly-issued certificate from Let's Encrypt's ACME API, that certificate comes as part of a "chain" that also includes one or more intermediates. Usually this chain consists of just the end-entity certificate and one intermediate, but it could contain additional intermediates. The idea is that, by presenting this whole chain of certificates to a website visitor's browser, the browser will be able to validate the signatures all the way up to a root that the browser trusts without having to download any additional intermediates.

Sometimes there's more than one valid chain for a given certificate: for example, if an intermediate has been cross-signed, then either one of those two certificates could be the second entry, "chaining up to" either of two different roots. In this case, different website operators may want to select different chains depending on the properties that they care about the most.

Each of the active intermediates above documents which chain is offered by default, and which (if any) additional chains may be requested by ACME clients. In general, chains which terminate at ISRG Root X1 have the largest size but also the greatest compatibility with older clients. Chains which terminate at ISRG Root X2 (only offered for ECDSA certificates) are smaller, but will only work with clients that have received an update to their trust store after 2022 or so. Chains which terminate at Root YE or Root YR are not expected to work with any of the major trust stores, as those roots have not yet been incorporated.

Subscribers who wish to use one of the alternate chains can reference their ACME client's documentation for instructions on how to request the alternate chain (for example, [certbot's `--preferred-chain` flag](https://eff-certbot.readthedocs.io/en/stable/using.html#certbot-command-line-options)).
