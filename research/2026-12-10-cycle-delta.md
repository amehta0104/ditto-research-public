# Cycle Delta — 2026-12-10

Window: 2026-12-08 → 2026-12-10 (last 48 hours, Thursday run)

## Provenance notes

- The worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. The brand brief, pillar guides and baseline could not be fetched. Duplicates were checked against the GitHub copies of the Nov–Dec 2026 deltas (latest: 2026-12-09).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-10-cycle-delta.md`
- About 18 web searches across all 11 pillars, plus article-level reads of the ID Tech digests for 2026-12-08 and 2026-12-09, Biometric Update and PA/Yahoo. The ID Tech digest for 2026-12-10 returned 404 at run time.
- **Checked, not counted:** Bangladesh BRIDGE and authID Quantum Signature were already in the 2026-12-09 delta. The UK under-16 ban date and scope were already in the 2026-12-08 delta; only Ofcom's new draft guidance is counted below. No AMLA, FCA or FinCEN enforcement action was found in the window. AMLA's latest items, the 12-02 guidelines and a 12-03 Central Contact Point report, fall before the window. There was no new banking-malware disclosure in the window: Godfather Tech was covered 2026-11-27 and CloudSEK's Indian card-service trojan 2026-12-03. There was also no FIDO publication, no LATAM regulator action (CNBV, SFC, CMF, BCB) and no orchestration M&A.
- **Watch-item follow-ups:** The PSD3/PSR plenary is still indicative for the 14–17 Dec session. There is still no AMLA SDD roundtable output and no Czech Valetka signing. The UK passport bidder briefing is today. Nothing published yet.

---

## Override-worthy this cycle

1. **Ofcom's draft under-16 guidance names "banking-based checks" and digital ID wallets as capable of being highly effective at 16. Self-declaration, parental consent and age inference are ruled out, and credit card, email and mobile checks only prove over-18.** Account: company /. Angle: "The UK regulator just put the bank and the wallet on the shortlist for proving age. The bank already knows the customer is 16. The question is whether it can say so without sending the platform anything else."
2. **Estonia's digital minister asks the Commission whether the EUDI Wallet plans "remain appropriate" because the eIDAS 2.0 specs rely on pre-quantum P-256. epicenter.works wants the launch paused, two weeks before the 2026-12-24 deadline.** Account:. Angle: "Europe's most digital state is asking whether the wallet is being built on yesterday's cryptography. Crypto-agility is a requirement now, and so is an architecture that doesn't hard-wire one curve."
3. **Satispay: zero confirmed account takeovers in two years after moving to passive liveness. 80% of onboarding applications are auto-approved in under 10 minutes, and 90% of credential recoveries complete automatically.** Account: company. Angle: "Account recovery is the backdoor most account takeovers use. Satispay applied the onboarding-grade check to recovery as well, and the takeovers stopped."

---

## New findings

### Pillar 1: Banking & Payments

- **X9 publishes X9.84-2026, "Biometric Information Management and Security", the first revision of the financial-services biometric security standard since 2018** — The ANSI-accredited body says the update sets clearer requirements for device-based biometrics, which typically cannot meet the standard's enrolment, verification and identification requirements. It separates biometric transmission from storage and cuts the annexes from eight to five. Jeff Stapleton, chair of X9's cybersecurity and cryptography working group, says it "provides improved biometrics security requirements specifically for the financial services industry." For a bank, this sharpens the line between on-device biometrics (a passkey or phone unlock) and server-side biometric verification that X9.84 governs. That line matters when deciding where a biometric check sits in an authentication flow.
  - Source: https://www.businesswire.com/news/home/20261209783287/en/X9-Issues-Updated-Standard-for-Biometric-Information-Increasing-Security-and-Usability (X9 release, as linked; not fetched)
  - Source: https://idtechwire.com/x9-publishes-revised-biometric-security-standard-for-financial-services-its-first-update-since-2018/
  - Source: https://webstore.ansi.org/standards/ascx9/ansix9842026 (ANSI webstore listing)
  - Date: 2026-12-09
  - Drafting caution: The standard itself is paywalled and was not read. Attribute the "device-based biometrics" point to X9's release and ID Tech's summary. Don't claim X9.84 bans device biometrics.

### Pillar 2: Identity orchestration

- **LexisNexis Risk Solutions launches "Know Your Agent" intelligence for insurers through ThreatMetrix for Insurance and BehavioSec. It says agentic traffic grew more than 750% in H1 2026** — The KYA layer separates human, automated and AI-agent activity inside existing digital-identity and risk workflows. LexisNexis says its network analysed more than 116B transactions in 2025 and detected 4.9B automated bot attacks, up 59% year on year. This is another case of agent detection added to an incumbent fraud stack rather than sold as a separate product. It continues the 12-02 KYA wave (Oscilar, SEON, Vouched, SailPoint), and LexisNexis is now rolling it out vertical by vertical.
  - Source: https://insurance-edge.net/2026/12/08/lexisnexis-risk-solutions-launches-know-your-agent/
  - Date: 2026-12-08
  - Drafting caution: Insurance vertical. The healthcare variant was logged as not counted on 2026-12-04. The 750%, 116B and 4.9B figures are LexisNexis's own network data, reported secondhand; the LexisNexis release was not fetched. Best used as supporting evidence in a KYA post, not as the lead.

### Pillar 3: EUDI / eIDAS2

- **Estonia asks the European Commission whether EU Digital Identity Wallet plans "remain appropriate" given eIDAS 2.0's reliance on P-256 elliptic-curve cryptography** — Digital minister Liisa-Ly Pakosta, speaking at a Brussels conference on Monday 2026-12-07 according to Politico, called P-256 "the old one, the pre-quantum one." A draft letter asks the Commission to treat the post-quantum transition as "a matter of strategic priority and urgency" and warns against spending on pre-quantum technology. Thomas Lohninger (epicenter.works) called for pausing the launch, and Dutch MEP Bart Groothuis (Renew) backs a legislative debate. The Commission did not comment. Estonia is one of the EU's most digitally advanced states and is now questioning the wallet's cryptographic foundations 15 days before the 2026-12-24 availability deadline. For relying parties and wallet vendors, crypto-agility is becoming a procurement question.
  - Source: https://www.politico.eu/article/encryption-crisis-blows-hole-in-europes-digital-id-plans/ (Politico, as linked; not fetched)
  - Source: https://idtechwire.com/estonia-questions-eu-digital-identity-wallet-plans-over-warnings-about-p-256-cryptography/
  - Date: 2026-12-07 (remarks) / 2026-12-08–09 (reported)
  - Drafting caution: The letter is described as a *draft*, so don't say Estonia "formally objected". Don't write "P-256 is broken". Related background in earlier deltas: the NCSC post-quantum statement (2026-12-03) and India's Aadhaar/NPCI encryption push (2026-12-07). Disclosure: the 12-03 delta noted the Anthropic lattice paper; keep this post about P-256 and migration timelines, not about that paper.

### Pillar 4: KYC / AML compliance

(no new material. No AMLA, FATF, FinCEN, FCA or national AML action found for 2026-12-08 → 12-10. AMLA's 12-02 guidelines and 12-03 CCP report fall before the window, and the guidelines were already in the 12-04 delta.)

### Pillar 5: Customer onboarding

- **Satispay reports zero confirmed account takeovers in two years after switching to Innovatrics passive liveness for onboarding and credential recovery** — The Italian mobile-payment network (more than 6.5M users and more than 450K merchants) replaced an active head-turn check with passive liveness matched against the signup profile photo. Now 80% of onboarding applications are approved automatically in under 10 minutes, and 90% of credential-recovery requests that need liveness complete automatically. Chief Financial Crime Officer Claudia Pusceddu: "we achieved this without adding friction on our users or additional workload on our operations teams." The setup is framed against the EBA remote-onboarding guidelines. The useful point is that the same biometric check covers onboarding and account recovery, which is the usual route for account takeover.
  - Source: https://www.innovatrics.com/references/satispay-maintains-zero-account-takeovers-with-passive-liveness/ (vendor case study)
  - Source: https://www.innovatrics.com/news/innovatrics-helps-satispay-tighten-fraud-controls-without-adding-friction/
  - Source: https://idtechwire.com/satispay-reports-no-confirmed-account-takeovers-in-two-years-with-innovatrics-passive-liveness/
  - Date: 2026-12-09
  - Drafting caution: This is a vendor case study. Say "Satispay reports" or "according to Innovatrics". "Zero *confirmed* ATOs" is the exact claim. Innovatrics is an IDV vendor, so check competitors.md positioning before naming it.

### Pillar 6: Identity verification (IDV)

- **UK GDS plans five GOV.UK One Login delivery-partner contracts worth up to £350M before VAT (£420M with VAT), including a £59.4M "fraud and data" lot** — A preliminary market-engagement notice posted to Find a Tender on 2026-12-07 sets out five lots. In £M before VAT, they are mobile 87.5, scaled agile 71.875, architecture & design 71.875, SRE/DevOps 59.375, and fraud & data 59.375. All figures are maximums with no committed spend. One Login serves 271 services and more than 15M identity-proofed people, and its app has more than 20M downloads. The ITT is planned for 2027-01-05 under CCS DOS7 Lot 2, with contracts running 2027-07-14 → 2029-07-13 (possible extension to 2030). There is a supplier webinar on 2026-12-16. The UK is putting more money into its government identity platform as the GOV.UK Wallet and the digital-verification-services trust framework develop alongside it.
  - Source: https://www.find-tender.service.gov.uk/Notice/115587-2026 (notice, as linked; not fetched)
  - Source: https://idtechwire.com/uk-plans-five-gov-uk-one-login-delivery-partner-contracts-worth-up-to-420-million/
  - Date: 2026-12-07 (notice) / 2026-12-09 (reported)
  - Drafting caution: This is a pre-market engagement notice, not a tender. The notice date falls one day before the window, but the first coverage is inside it. One Login was in the 11-27 delta (Signicat NFC) and the 12-02 delta (passport contract); the delivery-partner contracts are new.

### Pillar 7: Fraud / Deepfakes

- **South Africa's revenue service (SARS) starts enforcing facial biometric verification with liveness for eFiling and MobiApp profiles flagged after fraud or suspected compromise** — The check comes first for profiles needing extra verification after fraud incidents. Three failed attempts block the profile for five minutes. Taxpayers without a camera can use branch kiosks, and the wider rollout to all eFiling users will come in batches. SARS calls it "an additional layer of protection against unauthorised access and profile hijacking." It is part of Modernisation 3.0. Here a government agency uses biometric step-up as a remediation control after account takeover, not at onboarding, which is the pattern banks use for high-risk recovery.
  - Source: https://dailynews.co.za/news/2026-12-09-sars-introduces-facial-biometric-checks-for-selected-efiling-users/
  - Source: https://idtechwire.com/south-africas-sars-begins-facial-biometric-checks-for-selected-efiling-users/
  - Date: 2026-12-08 (announced "on Tuesday") / 2026-12-09 (reported)
  - Drafting caution: No SARS primary release was found. Check sars.gov.za before citing the five-minute lockout. Best paired with Satispay (P5) as "biometrics at recovery, not just onboarding".

### Pillar 8: Mobile trust & app security

(no new material. No new banking-malware disclosure dated 2026-12-08 → 12-10. Godfather Tech (11-27) and CloudSEK's Indian card-service trojan (12-03) were already covered. Google's Android 18 Beta 1 contactless-payment permissions (reported 2026-12-04) fall before the window and were not read at source.)

### Pillar 9: Passwordless / split-key

(no new material. FIDO PNPV was already in the 12-04 and 12-09 deltas, and the 12-07 coverage is a repeat. No regulator OTP-sunset announcement in the window.)

### Pillar 10: ZKPs in practice

(no new material. No OpenID4VP/VCI, mDL or bank ZK pilot announcement found for 2026-12-08 → 12-10.)

### Pillar 11: Age assurance & privacy attributes

- **Ofcom publishes draft guidance for the UK under-16 social media restriction: photo-ID matching, banking-based checks, digital ID services (wallets) and facial age estimation are "capable of being highly effective at 16"** — Ofcom published the draft guidance for consultation on Thursday 2026-12-10, with an in-scope assessment guide. It proposes that self-declaration, verified parental consent and age inference are *not* capable of being highly effective. Credit-card, email and mobile-number checks only establish over-18, not over-16, though providers may still rely on them for users they prove are over 18. About 200 platforms are expected to be in scope. Final guidance follows in spring 2027, ahead of the 2027-05-26 start. Andrew Breeze, Ofcom's director for online social media restrictions, called highly effective age checks "the critical cornerstone" and suggested lighter-touch checks for long-standing adult accounts. Ofcom concedes that circumvention "cannot be entirely eliminated". This is the first UK rulebook where a bank-derived age attribute and a digital ID wallet are named as top-tier methods at the 16 threshold, which is the use case for a reusable "over 16 = yes" credential.
  - Source: https://uk.news.yahoo.com/ofcom-reveals-guidance-online-platforms-081939071.html (PA Media, 2026-12-10)
  - Source: https://www.ofcom.org.uk/online-safety/protecting-children (Ofcom section; consultation page not located at run time)
  - Date: 2026-12-10
  - Drafting caution: Link the Ofcom consultation document itself before publishing. The consultation close date isn't in the PA report. The ban date, scope and fines were in the 12-08 delta, so lead with the *methods*.

- **ICO completes its review of 14 age-assurance providers: 13 minimise data, all 167 recommendations accepted in full or in part, and more than 84% implemented. It flags unclear accountability when several organisations are in the chain** — The ICO also raised concerns about providers reusing personal information, including for product development, and about the choice users get over that. It says providers must better assess bias and discrimination in AI age estimation. Katie Searle, ICO director of children's strategy: "more work to be done." The "who is responsible" finding is a direct orchestration and data-processor question for any multi-party age check (platform → aggregator → bank or wallet).
  - Source: https://todaysfamilylawyer.co.uk/government-announces-when-social-media-ban-for-under-16s-will-take-effect-as-ico-reveals-outcome-of-online-age-assurance-review
  - Date: 2026-12-10 (reported; the ICO publication date was not confirmed)
  - Drafting caution: This is a secondary legal-news source. Find the ICO's own publication on ico.org.uk before citing the 167 and 84% figures.

- **Australia's eSafety Commissioner issues TikTok an A$364,000 infringement notice for failing to provide documents on how it keeps under-16s off the platform, the first penalty a year into the ban** — The notice concerns information-gathering requests, not a finding that TikTok's age checks failed. TikTok can pay without admitting fault, or eSafety can go to court. In the evaluation, the share of 10–15-year-olds with a restricted-platform account fell from about 52% to 42%, and recent use fell from 86% to 82%. Deactivations reached almost 30% in six months. The High Court has reserved judgment on Reddit's challenge. PM Albanese: "the first time our laws have been used to hold big tech to account." The first year shows that enforcement starts with evidence of age-assurance processes, not with headline accuracy.
  - Source: https://www.politico.com/news/2026/12/09/tiktok-fined-by-australias-esafety-regulator-over-teen-social-media-ban-01200911 (as linked; not fetched)
  - Source: https://idtechwire.com/australias-esafety-issues-tiktok-a364000-notice-over-documents-on-under-16-age-restrictions/
  - Date: 2026-12-09
  - Drafting caution: Don't describe it as a fine for failed age checks. Earlier eSafety items in the 11-30 delta (Digital Duty of Care, Ofcom MoU) are different stories.

---

## Backlog (outside window, not in prior deltas)

- **World Bank guidance note "Digital Identity for People: A Guidance Note on the Use of ID Systems in Health, Social Policy, and Education" (published 2026-12-04; Biometric Update 2026-12-09).** Five principles include foundational ID as shared infrastructure, sector-specific tokenised identifiers, authentication proportionate to risk, and no denial of service for lacking a digital ID. Türkiye cut social-assistance documents from 17 to one. https://www.biometricupdate.com/202612/world-bank-urges-governments-to-share-digital-id-infrastructure-across-public-services
- **Sri Lanka names Infosys master system integrator for SLUDI (LKR 32.05B; ~17.5M enrolments by 2030; banks and telcos to test eID verification in phase 1; Indian grant LKR 24.89B).** https://idtechwire.com/sri-lanka-signs-infosys-as-master-system-integrator-for-national-digital-id-backed-by-indian-grant/
- **Exposed reverse-face-search database: ~115M facial embeddings, likely Brazilian operator (Cybernews, closed 2026-10-26).** Possible privacy angle. https://idtechwire.com/face-search-engine-left-115-million-facial-embeddings-exposed-in-open-database-researchers-say/
- **Alberta Court of Appeal upholds the finding that Clearview AI breached PIPA (decision 2026-12-04).** https://idtechwire.com/alberta-court-of-appeal-rules-clearview-ai-breached-privacy-law-by-collecting-biometric-data-without-consent/

---

## Watch items (next 7–30 days)

- **2026-12-10 (today):** UK passport bidder briefing. DHS S&T "Human Digital Twins Verification" SBIR opens. Peru–US BITMAP pilot starts. One Login webinar registration closes.
- **2026-12-14 (indicative):** PSD3/PSR plenary vote (14–17 Dec Strasbourg session).
- **2026-12-15:** Paraná's defence due in the ANPD school-biometrics case. Kenya IEBC tender petition mention.
- **2026-12-16:** GOV.UK One Login delivery-partner supplier webinar.
- **Mid-December:** Germany i-Kfz digital driving licence go-live. FATF–GAFILAT Mexico evaluation (unconfirmed 12-17).
- **2026-12-17:** Florida ID.me mandate for SNAP/TANF/Medicaid begins.
- **2026-12-19:** US State Department CLOUD Act deadline for diplomats.
- **2026-12-20:** NIST SP 1800-42 (mDL) comment deadline.
- **2026-12-21:** Fórum Pix fraud-criteria checkpoint with the BCB.
- **2026-12-24:** EUDI wallet availability deadline (14 days). Watch for the Commission's reply to Estonia on P-256. FCA CP26/38 feedback due. Poland mObywatel EUDI pilot expected.
- **End of 2026:** Hong Kong CorpID launch target.
- **2027-01-02:** Germany d-you EUDI wallet expected launch.
- **2027-01-05:** IDV firms' responses due to the US congressional letters. GOV.UK One Login delivery-partner ITT.
- **Spring 2027:** Ofcom final under-16 guidance.
- **2027-04-29 / 05-07 / 05-26:** UK under-16 ban: self-referral deadline / Ofcom list / ban in force.
- **Pending/overdue:** AMLA SDD roundtable output; Czech Valetka signing; ESSPASS Council press release; Interac regulator follow-up; Australian High Court ruling on Reddit's challenge.

---

## Summary

- **Findings by pillar:** Banking 1 | Orchestration 1 | EUDI 1 | KYC/AML 0 | Onboarding 1 | IDV 1 | Fraud 1 | Mobile trust 0 | Passwordless 0 | ZKP 0 | Age assurance 3 | **Total: 9 across 7 pillars**
- **Override-worthy:** Ofcom draft guidance names banking-based checks and digital ID wallets for age 16; Estonia questions the EUDI wallet's P-256 crypto; Satispay reports zero ATOs with passive liveness at onboarding and recovery
- **Delta path:** `research/2026-12-10-cycle-delta.md`
