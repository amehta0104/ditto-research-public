# Cycle Delta — 2026-11-27

Window: 2026-11-24 → 2026-11-27 (last 72 hours — Friday run; 2026-11-26 had no cycle)

## Provenance notes

- Worker (`ditto-slack-bot.dittobot.workers.dev`) returning Cloudflare `error code: 1042` on every path including `/health`. Brand brief, pillar guides and baseline not fetched. Deduplication done against the GitHub copies of the Oct–Nov 2026 deltas (latest: 2026-11-25).
- **Delta written to GitHub** (worker unavailable): `research/2026-11-27-cycle-delta.md`
- ~16 web searches across all 11 pillars, plus source verification of each finding.

---

## Override-worthy this cycle

1. **iProov wins up-to-£45M GOV.UK One Login biometric contract; Veriff, Signicat and Equifax also named in the stack** — The UK's 23M-user government identity system has published its whole vendor stack in the open. Account: / company. Angle: "A government login is never one vendor. It's an orchestrated stack, and the UK just published the bill of materials."
2. **US lawmakers write to ID.me, Persona, Clear, Intellicheck and IDScan.net over 150M stolen driver's-licence images** — Bipartisan letters ask how long IDV firms keep document images and who they share them with. Answers are due 2027-01-05. Account: / company. Angle: "The biggest IDV risk isn't a bad check. It's the archive of every good one. Verify-and-forget beats verify-and-store."

---

## New findings

### Pillar 1: Banking & Payments

(no new material in window. No EBA, AMLA, ECB, FCA/PSR or DORA publication found 2026-11-24–27. PSD3/PSR plenary still indicative for 2026-12-14; see 2026-11-25 delta.)

### Pillar 2: Identity orchestration

- **BTS and Veridas sign a reciprocal global partnership pairing telecom network signals with document and biometric IDV** — Zaragoza-based BTS will resell and integrate Veridas identity verification through its S1 Platform. Veridas will build BTS mobile-network authentication into its own flows. The deal covers Europe, Latin America and North America. Veridas cites more than 85M verification processes for one Mexican telco, with peaks of 1M checks a day. This is another orchestration-layer move: network (SIM/number) signals and biometrics combined into a single decision. The partnership arrives weeks after Veridas's merger with Fourthline (covered in earlier deltas).
  - Source: https://bts.io/blog/bts-and-veridas-partner/
  - Source: https://idtechwire.com/bts-and-veridas-partner-to-pair-telecom-signals-with-biometric-checks
  - Date: 2026-11-26

- **Singapore's competition regulator opens public consultation on Amadeus's acquisition of IDEMIA Public Security** — The CCS accepted the merger application on 2026-11-16 and is taking market feedback until 2026-12-08, 17:00 SGT. The overlaps it names are biometric front-end border control, passenger-flow facilitation and API/PNR systems. This is the first antitrust scrutiny found for the deal. It signals that consolidation of government-grade biometric identity is now big enough to draw regulator review.
  - Source: https://www.ccs.gov.sg/media-and-events/newsroom/announcements-and-media-releases/ccs-consults-on-the-proposed-acquisition-by-amadeus-it-group-of-idemia-public-security/
  - Source: https://idtechwire.com/singapore-opens-antitrust-review-of-amadeus-idemia-security-deal
  - Date: 2026-11-26
  - Drafting note: The original Amadeus–IDEMIA deal (€1.2B) appeared in the 2026-10-02 delta. Only the CCS review step is new.

### Pillar 3: EUDI / eIDAS2

- **Italy's Council of Ministers gives preliminary approval to a decree limiting each citizen to one personal SPID identity** — Today an Italian can hold several SPID identities from different providers. The decree would cap that at one personal SPID, cross-checked against the ANPR national population register, to curb fraud using duplicate identities. It was proposed under Law No. 167 of November 2025 and still needs review by Parliament and the Conference of Regions. It matters because SPID is one of the eID schemes Italy's EUDI wallet is built on, and "one person, one identity" is the binding problem that eID-based onboarding relies on.
  - Source: https://www.governo.it/en/node/33190
  - Source: https://idtechwire.com/italys-cabinet-moves-to-limit-citizens-to-one-personal-spid-identity/
  - Date: 2026-11-26 (reported; exact Council of Ministers sitting date not stated)
  - Drafting caution: Check the Council of Ministers communiqué for the sitting date before citing it.

- **Moldova passes an EUDI-modelled digital identity wallet bill at first reading** — Moldova's Parliament approved a draft law on electronic identification and trust services modelled on the EUDI Wallet framework. It requires at least one free wallet (use is voluntary) built on the government's EVO app, and free non-professional qualified e-signatures. The law takes effect 12 months after publication and now goes to second reading. It shows EU candidate countries adopting the eIDAS2 model ahead of accession.
  - Source: https://www.moldpres.md/rom/oficial/introducerea-portofelelor-digitale-de-identitate-pentru-cetateni-si-mediul-de-afaceri-sustinuta-in-prima-lectura
  - Source: https://idtechwire.com/moldova-advances-free-voluntary-digital-identity-wallet-bill-on-evo
  - Date: 2026-11-26 (reported)

### Pillar 4: KYC / AML compliance

(no new material in window. GFSC's £1.96M Skipton International fine was published 2026-11-20, outside this window and not in prior deltas. The drafter may treat it as backlog if useful: https://fincrimecentral.com/skipton-international-gfsc-aml-sanctions-fine/)

### Pillar 5: Customer onboarding

- **Smart (Philippines) becomes the first operator to add PSA National ID selfie authentication to SIM registration, cutting onboarding from ~3 minutes to under 1** — Smart Communications built the Philippine Statistics Authority's national ID authentication service into its SIM registration portal. This is a government-anchored biometric check replacing document upload in a high-volume onboarding flow.
  - Source: https://idtechwire.com/smart-adds-philippine-national-id-selfie-checks-to-sim-registration
  - Date: 2026-11-26

- **Japan's Ashikaga Bank deploys Panasonic Connect face-recognition ID terminals in all 134 branches from December 2026** — The rollout comes ahead of the 2027-04-01 amendments to Japan's Act on Prevention of Transfer of Criminal Proceeds, which tighten identity verification for account opening. It is an example of a regulatory deadline driving biometric checks into in-person onboarding, not only digital channels.
  - Source: https://idtechwire.com/id-tech-digest-november-26-2026/
  - Date: 2026-11-26
  - Drafting caution: Secondary source only. Find the Ashikaga Bank or Panasonic Connect release before citing.

### Pillar 6: Identity verification (IDV)

- **GOV.UK One Login awards iProov up to £45M for biometric verification. Contract notices name Veriff and Signicat in the stack and give Equifax £5.18M for fraud checks** — The Government Digital Service awarded iProov a three-year contract (with a one-year extension option) worth up to £45M; the Contracts Finder notice estimates £33.5M for the first three years. Signicat provides NFC chip reading. Veriff is named in the contract notice as the optical document-checking subcontractor; iProov's own announcement does not name it. Equifax separately won up to £5.18M for identity fraud checks (2026-10-28 → 2029-10-27). One Login has more than 23M users across 256 services. This is the clearest public view yet of how a national identity system is put together from several vendors: biometric liveness, NFC, optical document checks and data-based fraud signals.
  - Source: https://www.iproov.com/press/gov-uk-one-login-contract-45-million
  - Source: https://www.contractsfinder.service.gov.uk/notice/5b731625-adb1-41da-8fc7-bc46afcee053 (iProov)
  - Source: https://www.contractsfinder.service.gov.uk/notice/d4a83e83-8e14-47f3-9087-456a8e27fa65 (Equifax)
  - Source: https://idtechwire.com/equifax-wins-5-2-million-gov-uk-one-login-fraud-checks-contract-iproov-deal-names-veriff-as-subcontractor/
  - Date: 2026-11-26

- **Bipartisan US lawmakers write to ID.me, Persona, Clear Secure, Intellicheck and IDScan.net over 150M stolen driver's-licence images** — Senators Schatz, Blackburn, Kim and Britt and Representatives Mfume and Sessions sent inquiries asking each firm for its data-retention schedule, third-party sharing practices and breach history. Responses are due 2027-01-05. The letters follow a threat actor called "Nexus" offering more than 150M driver's-licence images on the dark web in September. The FBI is reportedly investigating months-long exfiltration from a major IDV provider, and Canada's privacy commissioner is investigating IDScan.net. Document-image retention is becoming a regulatory liability for IDV vendors and their relying parties.
  - Source: https://idtechwire.com/lawmakers-press-id-me-persona-clear-intellicheck-and-idscan-net-over-150-million-stolen-drivers-license-images/
  - Source: https://www.vitallaw.com/news/id-verification-services-face-congressional-queries-about-stolen-document-images/cspd016efe24d013244cdcb37759b57878c3fd
  - Date: 2026-11-25 (reported; letter date not stated)
  - Drafting caution: The primary letters are not linked in either source. Check the senators' press pages (e.g. schatz.senate.gov) before quoting. The 2026-11-09 delta covered an earlier stage of the driver's-licence leak. The congressional letters are new.

### Pillar 7: Fraud / Deepfakes

(no new material in window. Entrust 2027 Identity Fraud Report and the $129M deepfake-CEO indictment were covered in earlier deltas. No new Sumsub, iProov, Veriff or Onfido report found 2026-11-24–27.)

### Pillar 8: Mobile trust & app security

- **CloudSEK exposes "Flying Eagle" Android fraud toolkit with fake screens for 182 banks in 56 countries and 38 crypto/payment apps** — It is sold commercially on Telegram by a seller called "Godfather Tech" (1,037 subscribers in November 2026; CloudSEK says the seller is separate from the Godfather banking-trojan family). The RAT steals credentials, intercepts OTPs, captures PINs and takes remote control of the device. It uses AI-based SMS analysis to rank victims by wealth, and its operators used AI coding assistants to build it. CloudSEK recovered more than 149,000 files and 102 lure-page templates. The codebase is resold under several brands (Flying Eagle, Octopus Goes Overseas, Galaxy V6, Fisher, PandaV7, Mighty Eagle 2.0). OTP interception at this scale is another argument against SMS-based step-up.
  - Source: https://www.cloudsek.com/blog/182-banks-38-crypto-platforms-one-toolkit-the-godfather-tech-android-fraud-arsenal
  - Date: 2026-11-26
  - Drafting caution: CloudSEK says appearing in the catalogue does not mean a bank was breached or successfully targeted. Don't name individual banks as victims. The country breakdown is only in images in the report, so check it before making a LATAM claim.

### Pillar 9: Passwordless / split-key

- **1Password discloses backend breach via a hijacked employee GitHub account; account metadata and some recovery/invitation tokens exposed** — An attacker took over an employee's corporate GitHub account, got into private repositories and CI/CD, and pushed code that extracted administrative account records for a subset of customers. 1Password began investigating on 2026-11-19. Exposed data includes names, sign-in emails, account identifiers, public keys, SRP parameters and some emailed invitation/recovery tokens. Vaults, master passwords and Secret Keys were not accessed. 1Password changed its email verification codes from 6 digits to 10 alphanumeric characters. Even with a strong authentication design, account recovery and the vendor's own build pipeline remain the soft targets.
  - Source: https://1password.com/blog/update-on-nov-2026-security-incident
  - Source: https://idtechwire.com/1password-discloses-github-linked-backend-breach-exposing-metadata
  - Date: 2026-11-26
  - Drafting caution: Don't call this a vault or password breach; 1Password says vaults were untouched. Bitwarden's native passkey-provider release (2026-11-18) is outside the window.

### Pillar 10: ZKPs in practice

(no new material in window. No OpenID4VP/VCI, mDL or bank ZKP pilot announcement found 2026-11-24–27. EUDI ARF Iteration 6 still expected early January 2027.)

### Pillar 11: Age assurance & privacy attributes

- **Chile's Chamber of Deputies passes bill barring under-14s from social media and requiring age verification, 132 in favour, 1 abstention** — The Safe Digital Environments bill passed the lower house on 2026-11-24 and now goes to the Senate. It would make Chile one of the first LATAM jurisdictions with a statutory age-verification duty for platforms, which creates a new market for privacy-preserving age attributes in the region.
  - Source: https://www.pauta.cl/actualidad/2026/11/24/camara-aprueba-restricciones-a-redes-sociales-para-menores-de-14-anos-y-proyecto-avanza-al-senado.html
  - Source: https://idtechwire.com/chiles-lower-house-passes-bill-barring-under-14s-from-social-media-and-requiring-age-verification/
  - Date: 2026-11-24
  - Drafting caution: Check the bill's Spanish name and number on camara.cl before citing.

- **Ofcom has collected only 2 of 11 Online Safety Act fines (~£7M total); Culture Secretary Lisa Nandy says "the jury's out" on the regulator** — Most fined firms are offshore adult sites with no UK assets. Nine of the 11 have either left the UK or added the required protections. Nandy made her comment on Sky News on 2026-11-25. Political pressure on enforcement suggests the next phase will target payment providers, app stores and ISPs rather than unreachable offshore sites. That raises the stakes for age assurance done at the infrastructure layer.
  - Source: https://www.techtimes.com/articles/331580/20261126/ofcom-online-safety-fines-only-two-11-paid-lisa-nandy-questions-regulator.htm
  - Source: https://www.ofcom.org.uk/online-safety/illegal-and-harmful-content/what-happens-when-a-company-doesnt-pay-a-fine
  - Date: 2026-11-26 (Nandy remark 2026-11-25)
  - Drafting caution: The "2 of 11 paid" figure comes from Melanie Dawes speaking on LBC on 2026-10-29. Credit LBC as the original source.

---

## Watch items (next 7 days)

- **2026-11-30:** Israel draft digital ID strategy consultation closes. This is the last chance to post; it has been in the drafter backlog since ~2026-11-08.
- **2026-11-30:** Czech DIA expected to sign the Valetka (EUDI wallet) concession. Watch for the contract value.
- **2026-12-01:** Australia myID opens to private-sector providers.
- **2026-12-02:** AMLA SDD roundtables conclude.
- **2026-12-08:** CCS consultation on Amadeus–IDEMIA Public Security closes.
- **2026-12-14 (indicative):** PSD3/PSR Parliament second-reading vote.
- **2026-12-24:** EUDI wallet availability deadline (27 days).
- **2027-01-05:** IDV firms' responses due to the US congressional letters.
- **To verify:** A Puente LATAM digest reports Chile's Law 21.855 (Diario Oficial 2026-11-23) postpones the new data-protection law 21.719 from 2026-12-01 to 2027-10-15. It is outside the window and not yet confirmed against the Diario Oficial: https://puentelatam.substack.com/p/puente-latam-weekly-digest-november-8f8

---

## Summary

- **Findings by pillar:** Banking 0 | Orchestration 2 | EUDI 2 | KYC/AML 0 | Onboarding 2 | IDV 2 | Fraud 0 | Mobile trust 1 | Passwordless 1 | ZKP 0 | Age assurance 2 | **Total: 12 across 7 pillars**
- **Override-worthy:** iProov/GOV.UK One Login multi-vendor stack; US Congress letters to five IDV firms over stolen licence images
- **Delta path:** `research/2026-11-27-cycle-delta.md`
