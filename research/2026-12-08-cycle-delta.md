# Cycle Delta — 2026-12-08

Window: 2026-12-06 → 2026-12-08 (last 48 hours, Tuesday run)

## Provenance notes

- The worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. The brand brief, pillar guides and baseline could not be fetched. Deduplication was done against the GitHub copies of the Nov–Dec 2026 deltas (latest: 2026-12-07).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-08-cycle-delta.md`
- About 16 web searches across all 11 pillars, plus article-level fetches of 9 pages. Most in-window coverage is Biometric Update's and ID Tech's Dec 7 output. Several stories have an underlying event date of Dec 3–4 but were first reported on Dec 7 and are not in the 2026-12-07 delta; each is flagged.
- **Checked, not counted:** No December AMLA/FCA/FinCEN enforcement action, new deepfake vendor report, banking-malware disclosure, FIDO announcement or identity-orchestration deal was found in window. PSD3/PSR plenary is still indicative for 2026-12-14.
- **Watch-item resolved:** Swiss e-ID status (pending since the 12-07 delta) — the Federal Council now frames e-ID trust infrastructure as a 2027 priority (see Pillar 3).

---

## Override-worthy this cycle

1. **UK confirms under-16 social media ban from 26 May 2027 with "highly-effective age checks"; regulations laid 8 December.** Account: company /. Angle: "The UK just put a date on it: 26 May 2027. Around a dozen major platforms have five months to check the age of every UK account holder, without turning sign-up into a passport upload. That is an attribute problem ("over 16: yes"), not an identity problem."
2. **EU Council backs ESSPASS, putting social-security documents (EHIC, A1) into the EU Digital Identity Wallet across ~3,500 institutions in 32 countries.** Account:. Angle: "Another use case lands on the wallet before the wallet lands on most phones. Every new credential type makes the relying-party side, the verifier, the bottleneck."
3. **Regula adds EUDI Wallet credential verification to its IDV platform and Document Reader SDK (Dec 8).** Account:. Angle: "Document-IDV vendors are adding wallet presentation as one more input. Banks won't run two onboarding stacks, so wallet and document flows end up behind one decision layer."

---

## New findings

### Pillar 1: Banking & Payments

(no new material. PSD3/PSR plenary still indicative for 2026-12-14; no new central-bank fraud data in window.)

### Pillar 2: Identity orchestration

(no new material. No vendor M&A, analyst report or agentic-identity launch dated 2026-12-06 → 12-08 found.)

### Pillar 3: EUDI / eIDAS2

- **EU Council agrees its negotiating position on the European Social Security Pass (ESSPASS), letting citizens hold social-security documents such as the EHIC and the A1 posted-worker form in the EU Digital Identity Wallet** — According to ID Tech, the position covers about 3,500 social-security institutions in 32 countries and was announced by Ireland's Minister Dara Calleary. ESSPASS adds a cross-border, high-frequency credential (A1 checks hit employers and labour inspectors, not just citizens) to the wallet's catalogue, alongside PID and mDL. For identity vendors, it widens the set of relying parties that will need wallet verification, beyond banks and government portals.
  - Source: https://idtechwire.com/eu-council-backs-digital-social-security-pass-for-the-eu-digital-identity-wallet/
  - Source: https://idtechwire.com/id-tech-digest-december-7-2026/
  - Date: 2026-12-07 (reported); Council decision date not confirmed
  - Drafting caution: This is a Council negotiating position, not adopted law; trilogues with Parliament follow. Check consilium.europa.eu for the press release and exact date before citing. Don't call it live.

- **Switzerland makes e-ID trust infrastructure a 2027 priority and will issue e-IDs only once security measures are in place** — The Federal Council lists the e-ID as one of four priorities in the Digital Switzerland Strategy for 2027, alongside digital sovereignty, post-quantum cryptography and AI in education. ELCA Informatique has been contracted for its AV System for online identity verification and a Face Deepfake Detector module for Fedpol. This resolves the open question in the 12-07 delta: Swiss e-ID issuance is now a 2027 event, gated on deepfake-resistant onboarding. A non-EU, eIDAS-aligned wallet country is explicitly delaying issuance until remote identity proofing can resist AI impersonation.
  - Source: https://www.biometricupdate.com/202612/switzerland-makes-e-id-infrastructure-a-2027-priority
  - Source: https://www.bj.admin.ch/en/newnsb/ig0xCrG9CHIh (Digital Switzerland Strategy 2027, as linked; not fetched)
  - Date: 2026-12-07
  - Drafting caution: Read the Federal Council text before saying issuance is "delayed to 2027"; the article says trust infrastructure is introduced in 2027 and issuance starts when security is ready, with no date.

### Pillar 4: KYC / AML compliance

(no new material. AUSTRAC's levy consultation (opened 2026-11-23, closes 2026-12-18) is outside window and off-pillar.)

### Pillar 5: Customer onboarding

- **Ethiopia: Fayda national digital ID now integrated with all 30 Ethiopian banks; Faydaverse introduces 36-digit sector-specific tokens so banks don't store full ID numbers** — Samina Seyfu of Faydaverse told a UNECA-co-hosted webinar that Fayda has 55.5M+ registrations, 218M authentications and 115 integrated institutions. The tokenisation design, a per-sector pseudonymous identifier instead of the national number, is the same data-minimisation pattern EUDI uses with relying-party-specific identifiers, applied to bank KYC at national scale.
  - Source: https://biometricupdate.com/202612/ethiopias-banks-turn-to-fayda-digital-id-for-customer-verification
  - Source: https://www.uneca.org/session-2-digital-identity-ekyc (webinar page)
  - Date: 2026-12-07
  - Drafting caution: The figures are a speaker's claims on a conference panel, not an NIDP or National Bank of Ethiopia release. Attribute them to Faydaverse.

- **Vietnam: Decision 2368/QD-TTg (approved 2026-12-03) requires electronic identity verification for all online sellers, livestream sellers and affiliate marketers in 2027–2028** — The anti-counterfeiting plan ties seller verification to VNeID and targets at least a 20% annual rise in enforcement actions over 2026 levels. Phase two (2029–2030) requires e-commerce intermediaries and social networks to build data-sharing with authorities. This extends mandatory eID checks from consumers to the merchant side of platforms, a business-onboarding (KYB-lite) mandate at national scale. It follows Vietnam's Law on Electronic Identification and Authentication (2026-11-20 entry in prior deltas); the decision is new.
  - Source: https://www.biometricupdate.com/202612/vietnam-targets-online-sellers-for-digital-id-checks-in-anti-counterfeit-push
  - Source: https://idtechwire.com/vietnam-to-require-electronic-identity-verification-for-all-online-sellers-and-livestreamers/
  - Source: https://en.vneconomy.vn/vietnam-to-require-electronic-id-verification-for-all-online-sellers.htm (VnEconomy, as linked; not fetched)
  - Date: 2026-12-03 (decision) / 2026-12-07 (reported)
  - Drafting caution: Decision date is outside the window but the story was not in the 12-03/12-04/12-07 deltas. No government URL found; cite VnEconomy.

- **South Africa: from 2026-12-04, naturalised citizens and permanent residents must pass an online selfie-plus-passport biometric eligibility check before applying for a Smart ID** — The check runs on myhomeaffairsonline.dha.gov.za and is meant to screen out ineligible applicants and holders of fraudulent green ID books. Green ID Book production stops by 2027-03-31 and the book stops being valid ID by 2028-03-31. Home Affairs says Smart ID service points rose 423%, from 214 to 1,120, after 906 bank branches were added. A government is putting remote biometric pre-verification in front of in-person issuance, and banks are now a large share of the ID issuance network.
  - Source: https://www.dha.gov.za/index.php/statements-speeches/2119-next-phase-smart-id-card-rollout-for-naturalised-citizens-and-permanent-residents (DHA, as linked)
  - Source: https://www.africa-newsroom.com/press/home-affairs-launches-next-phase-of-smart-identification-card-id-card-rollout-for-naturalised-citizens-and-permanent-residents?lang=en (DHA release via APO, fetched)
  - Source: https://www.biometricupdate.com/202612/south-africa-requires-online-biometric-checks-for-smart-id-applicants
  - Date: 2026-12-04 (effective, primary release) / 2026-12-07 (reported)
  - Drafting caution: Primary date is outside the window; included because it was missed by the 12-04 and 12-07 deltas. The green ID book end dates matter for any SA bank KYC angle.

### Pillar 6: Identity verification (IDV)

- **Regula adds EUDI Wallet credential verification to its IDV Platform and Document Reader SDK** — The 2026-12-08 release says Regula now supports verifying digital credentials presented through EU Digital Identity Wallets, and also describes new risk predictors and case-management tools. A major document-IDV vendor is folding wallet presentation into the same SDK that reads passports and ID cards, 16 days before the 2026-12-24 wallet deadline. Expect this to become table stakes across document-IDV vendors; the differentiation moves to how wallet and document results are combined into one decision.
  - Source: https://www.globenewswire.com/news-release/2026/12/08/3416941/0/en/regula-adds-eudi-wallet-credential-support-to-its-identity-verification-solutions.html
  - Date: 2026-12-08
  - Drafting caution: The GlobeNewswire page returned 403 to our fetcher; details come from the search-result summary only. Read the release (or regulaforensics.com) for which protocols (OpenID4VP, ISO/IEC 18013-5/-7, SD-JWT VC) and which credential types are supported before citing specifics. Regula is a competitor-adjacent IDV vendor.

- **Colombia's National Civil Registry adds facial biometrics for citizens whose fingerprints can't be read, and extends certificate validity from one month to 12 months** — Presented by National Registrar Hernán Penagos. The ANI archive holds one billion fingerprints and more than 60 million facial records. For Colombian banks and fintechs that validate against the Registraduría, a facial fallback changes the failure path for elderly and manual-labour customers whose fingerprints fail.
  - Source: https://idtechwire.com/colombias-civil-registry-adds-facial-biometrics-for-citizens-whose-fingerprints-cant-be-read/
  - Date: 2026-12-07 (reported)
  - Drafting caution: Check the Registraduría (registraduria.gov.co) release for whether the facial fallback is exposed to private-sector validation services or only to in-person procedures; which "certificate" was extended also needs confirming.

### Pillar 7: Fraud / Deepfakes

- **Malaysia's Parliament passes the Cybercrimes Bill 2026: sharing access to a MyDigital ID or using another person's credentials for a crime carries up to RM100,000 and three years; repeat offences up to RM300,000 and five years** — The bill replaces the Computer Crimes Act 1997 and is expected to take effect in early 2027. MyDigital ID has 14.8M registrations and is in phased sandbox testing with banks (Phase 2, announced January 2026, involves 18 banks). Criminalising credential lending targets the mule-account and "rent-your-identity" pattern directly. It is the legal backstop a national ID needs before banks rely on it for onboarding.
  - Source: https://www.biometricupdate.com/202612/malaysias-cybercrime-bill-sets-penalties-for-mydigital-id-misuse
  - Date: 2026-12-07
  - Drafting caution: No government source linked; the article relies on Malay Mail, NST, The Edge and The Vibes. Check the bill's passage stage (Dewan Rakyat vs Dewan Negara) before saying "passed into law".

### Pillar 8: Mobile trust & app security

(no new material. No new banking-malware disclosure found for 2026-12-06 → 12-08.)

### Pillar 9: Passwordless / split-key

- **Greece to extend two-factor authentication to more public services after an intrusion into GSIS systems; officials warn Taxisnet password-reset messages are phishing** — The Digital Governance Ministry said on 2026-12-04 that the attack on servers run by the General Secretariat for Information Systems and Digital Governance was detected that week, with intruders inside for several days. Fraudulent messages urging Taxisnet password resets followed; no data leak had been confirmed. The response is to add a second factor, not to remove the password, two months before Greece launches its hardware-bound GReID in the GOV.GR Wallet. The fake reset wave shows the recovery step being attacked as soon as an incident is public.
  - Source: https://biometricupdate.com/202612/greece-to-expand-two-factor-checks-for-public-services-after-cyberattack
  - Date: 2026-12-07
  - Drafting caution: No government source linked in the article (it cites Kathimerini, ERTnews, BBC). Don't claim a data breach; only the intrusion is confirmed. GReID's notification is in a prior delta; only the attack and 2FA response are new.

### Pillar 10: ZKPs in practice

(no new material. NIST NCCoE's updated SP 1800-42 mDL guidance has a comment deadline of 2026-12-20; its release date was not confirmed in window, so it is listed under Watch items.)

### Pillar 11: Age assurance & privacy attributes

- **UK sets 26 May 2027 for its under-16 social media ban; in-scope services must use "highly-effective age checks"** — The GOV.UK release (published 2026-12-07; says regulations were laid in Parliament on Tuesday 8 December) covers platforms where users see others' content and have an infinite feed or persuasive features (likes, stories, recommender algorithms) plus the ability to interact. The government expects YouTube, X, Facebook, Instagram, Snapchat, TikTok, Reddit, Threads, Twitch, Discord and Pinterest to be in scope. The largest services must refer themselves to Ofcom by 2027-04-29, and Ofcom publishes the in-scope list by 2027-05-07. Fines: up to £18M or 10% of qualifying worldwide revenue, whichever is greater. Exemptions include messaging, gaming, audio streaming, e-commerce, education and health services. Further rules on stranger contact, livestreaming and curfews for 16–17s follow by May 2027. Ofcom's October assessment named photo-ID matching, digital identity services, bank-based checks and facial age estimation as methods able to meet the standard (per news coverage, not the GOV.UK page). With the Big Brother Watch poll (2026-12-02 delta) showing users reject document uploads, this is a five-month window for reusable, attribute-only age credentials.
  - Source: https://www.gov.uk/government/news/childhood-first-government-raises-social-media-age-to-16-from-may-2027 (primary, fetched)
  - Source: https://www.rte.ie/news/uk/2026/1207/1602074-uk-social-media-ban/
  - Date: 2026-12-07 (announced) / 2026-12-08 (regulations laid)
  - Drafting caution: The GOV.UK page doesn't name the four methods; attribute them to Ofcom's October guidance. Prior deltas only said the UK was "preparing" restrictions; the date, scope and fines are new. VPN-blocking is reported by press, not confirmed on GOV.UK.

- **Japan government panel rejects a social media age limit but recommends mandatory age verification, using credentials such as the My Number Card or carrier contract records** — Chief Cabinet Secretary Minoru Kihara said the government will review the recommendation. Japan is choosing verification without a ban, the opposite of the UK and Australia, and naming the national ID card and telco KYC records as the evidence. Paired with Mercari's Digital Credentials API use of the smartphone My Number Card (2026-12-04 delta), Japan's age checks could run on the phone-held national credential.
  - Source: https://idtechwire.com/japan-panel-rejects-social-media-age-limit-but-calls-for-mandatory-age-verification/
  - Date: 2026-12-07 (reported)
  - Drafting caution: This is an advisory panel recommendation, not policy. Find the panel's name and report date (Children and Families Agency or Digital Agency) before citing.

---

## Backlog (outside window or low priority, not in prior deltas)

- **Turkey's KVKK orders universities to stop fingerprint and facial-recognition attendance checks and delete or anonymise biometric records (Law No. 6698; reported 2026-12-07).** Pairs with Brazil's ANPD Paraná case (12-07 delta) for a "biometrics need a necessity case" angle. https://idtechwire.com/turkeys-data-protection-authority-tells-universities-to-stop-biometric-attendance-checks/
- **iFAST Global Bank launches In-App Calls so customers can confirm whether a caller is really from the bank (2026-12-08).** Bank-impersonation (APP) control; release not fetched (403). https://www.globenewswire.com/news-release/2026/12/08/3416959/0/en/ifast-global-bank-introduces-in-app-calls-to-strengthen-protection-against-bank-impersonation-scams.html
- **UK Home Office uses live facial recognition vans for immigration enforcement in Manchester (25–26 Nov; another round 2026-12-10).** Off-pillar for banking. https://idtechwire.com/home-office-uses-live-facial-recognition-to-find-immigration-offenders-in-manchester/
- **Brazil BCB: Fórum Pix subgroup on minimum fraud-suspicion criteria started 2026-12-01; checkpoints 2026-12-21 and 2027-01-11, final proposal 2027-01-31; a real-time per-transaction fraud-probability indicator is planned for 2027.** material; verify on bcb.gov.br. https://diariodocomercio.com.br/financas/pix-2027-bc-novas-medidas/

---

## Watch items (next 7–30 days)

- **2026-12-08 (today):** Singapore CCS Amadeus–IDEMIA consultation closes; UK passport NDA deadline. Future Identity Festival, Austin (to 12-09).
- **2026-12-10:** DHS S&T "Human Digital Twins Verification" SBIR opens. UK passport bidder briefing. Peru–US BITMAP pilot starts. Next Home Office LFR deployment, Manchester.
- **2026-12-14 (indicative):** PSD3/PSR plenary vote (14–17 Dec Strasbourg session).
- **2026-12-15:** Paraná's defence due in the ANPD school-biometrics case. Kenya IEBC tender petition mention.
- **Mid-December:** Germany i-Kfz digital driving licence go-live. FATF–GAFILAT Mexico evaluation (unconfirmed 12-17).
- **2026-12-17:** Florida ID.me mandate for SNAP/TANF/Medicaid begins.
- **2026-12-19:** US State Department CLOUD Act deadline for diplomats.
- **2026-12-20:** NIST SP 1800-42 (mDL) comment deadline.
- **2026-12-21:** Fórum Pix fraud-criteria checkpoint with BCB.
- **2026-12-24:** EUDI wallet availability deadline (16 days). FCA CP26/38 feedback due. Poland mObywatel EUDI pilot expected.
- **2027-01-02:** Germany d-you EUDI wallet expected launch.
- **2027-01-05:** IDV firms' responses due to the US congressional letters.
- **2027-04-29 / 05-07 / 05-26:** UK under-16 ban: self-referral deadline / Ofcom list / ban in force.
- **Pending/overdue:** AMLA SDD roundtable output; Czech Valetka signing; ESSPASS Council press release.

---

## Summary

- **Findings by pillar:** Banking 0 | Orchestration 0 | EUDI 2 | KYC/AML 0 | Onboarding 3 | IDV 2 | Fraud 1 | Mobile trust 0 | Passwordless 1 | ZKP 0 | Age assurance 2 | **Total: 11 across 7 pillars**
- **Override-worthy:** UK under-16 ban date and rules (Age assurance); EU Council backs ESSPASS in the EUDI Wallet (EUDI); Regula adds EUDI wallet verification (IDV)
- **Delta path:** `research/2026-12-08-cycle-delta.md`
