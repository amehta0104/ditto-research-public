# Cycle Delta — 2026-12-21

Window: 2026-12-18 → 2026-12-21 (72 hours, Monday run)

## Provenance notes

- The worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. The brand brief, pillar guides and baseline could not be fetched. Deduplication was done against the GitHub copies of the Nov–Dec 2026 deltas (latest: 2026-12-18).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-21-cycle-delta.md`
- About 12 web searches, plus article-level fetches of the Biometric Update and ID Tech index pages and the candidate articles. All in-window material is dated 2026-12-18 (afternoon) or 2026-12-19. Nothing dated 2026-12-20 or 2026-12-21 had been indexed at run time.
- **Checked, not counted:** The 12-18 ID Tech items already in prior deltas: Kiwi Access, Toss FacePay, Innovatrics Level 3 PAD and Infinite/Socure. Veridas's 5,102-spoof CLR result is a vendor certification dated 2026-12-01, with a technical disclosure on 12-16. Handwave's palm payments in Riga are a single-office pilot. Germany's intelligence-reform facial recognition is off-pillar. Darwinium's CEO change is a personnel move. Sumsub South Africa (IOL, 2026-12-19) returned HTTP 403 and could not be verified; Sumsub's report is already in prior deltas. UIDAI's "30M deceased Aadhaar numbers deactivated" (ID Tech, 2026-12-18): the cited primary sources only support the earlier 25M figure, so it is unverified.

---

## Override-worthy this cycle

1. **FinCEN: $319B of identity-related suspicious activity reported by US institutions in 2025. Account-takeover value rose 425% since 2019, to $25.14B across about 237,000 reports.** Account: / company. Angle: "FinCEN's own SAR data says the attack has moved from onboarding to the session. ATO reports nearly quadrupled in six years while the average loss per report went from $74K to $106K. Verifying someone once at the door is no longer the control that matters."
2. **Booking.com warns that ID images, document details and check results may have been accessed at its unnamed third-party identity-verification provider.** Account: company. Angle: "Every selfie-plus-passport check builds a honeypot somewhere. The breach wasn't at Booking.com. It was at the verifier. Reusable, selectively disclosed credentials mean there is less to steal in the first place."
3. **Palo Alto Networks agrees to buy Clutch Security (about $500M per Calcalist), and Transmit Security buys RainGuard AI, both for AI-agent identity, on the same day.** Account:. Angle: "Two more agent-identity acquisitions in one day. Workforce security is buying agent discovery, and CIAM is buying agent profiling. Nobody yet owns the link between the agent and the verified human who delegated to it."

---

## New findings

### Pillar 1: Banking & Payments

- **FinCEN Financial Trend Analysis: identity-related suspicious activity reached $319B in 2025, and account-takeover value is up 425% since 2019** — The analysis covers about 28.5M Bank Secrecy Act reports filed from 2019 to 2025 and was produced with DHS S&T. ATO reports rose from about 64,000 (2019) to about 237,000 (2025), and their value rose from about $4.8B to $25.14B. The average per report rose from about $74K to $106K. Authentication-exploitation value rose 42.8% year on year to about $131B, across about 805,000 reports (+17.3%). This is the regulator's own data showing fraud moving past onboarding into authentication and session control, and it is the US counterpart to PSD3/PSR's impersonation-liability shift.
  - Source: https://www.fincen.gov/sites/default/files/100/FTA-Fraud-Dominates-Threat-Landscape.pdf (FinCEN PDF, as linked; not fetched)
  - Source: https://www.biometricupdate.com/202612/fincen-finds-319b-in-identity-related-suspicious-activity-as-account-takeovers-surge
  - Date: 2026-12-18 (release, per "released Friday"; inferred) / 2026-12-19 (Biometric Update)
  - Drafting caution: The dollar figures are the value of activity flagged as suspicious, not confirmed losses. SAR categories overlap. Synthetic-ID counts come from keyword searches, while ATO has a dedicated checkbox. Confirm the release date and the exact title in the FinCEN PDF before citing. FinCEN's January 2024 identity analysis is the earlier baseline.

### Pillar 2: Identity orchestration

- **Palo Alto Networks agrees to acquire Clutch Security, and Transmit Security acquires RainGuard AI: two agent-identity deals on 2026-12-18** — Clutch discovers and governs non-human identities through an "Identity Lineage Graph". Its research found agents used an average of 15 distinct credentials and that 73% of observed agent tool use happened outside MCP; one example was four coding agents on one laptop reaching 29 tools with 88 credentials. Palo Alto will fold Clutch into Prisma AIRS and Idira (from the CyberArk acquisition), with closing expected in fiscal Q3 2027. Terms are undisclosed, and Calcalist estimates about $500M. RainGuard (Tel Aviv) profiles AI agents in live web traffic. Its co-founders Ron Akkerman and Itay Nadir will lead the new Transmit Agentic Labs, following Transmit's Agentic Trust launch. Agent identity is being consolidated into both the workforce-security and CIAM stacks.
  - Source: https://www.biometricupdate.com/202612/transmit-security-palo-alto-networks-expand-ai-agent-security-with-acquisitions
  - Source: https://idtechwire.com/palo-alto-networks-agrees-to-buy-clutch-security-to-track-ai-agent-identities/
  - Source: https://www.calcalistech.com/ctechnews/article/46krmv61s (Calcalist, the valuation estimate; not fetched)
  - Date: 2026-12-18
  - Drafting caution: The Clutch deal is announced, not closed. The $500M figure is a press estimate. No Transmit or Palo Alto release was linked, so find the company releases before quoting. Transmit's earlier agent-identity coverage is in the 12-10, 12-11 and 12-15 deltas; this acquisition is new.

### Pillar 3: EUDI / eIDAS2

(no new material. No member-state wallet launch or Commission statement dated 2026-12-18 → 12-21 was found. The 2026-12-24 availability deadline is three days away. Ukraine's Diia EU-format beta and Bulgaria's BG Wallet are already in prior deltas.)

### Pillar 4: KYC / AML compliance

(no new material dated in window. HM Treasury's 2025–26 AML/CTF supervision report (£128M in fines across the 25 UK supervisors, up from £59.5M) and AMLA's crypto-asset risk report (2026-12-15) surfaced via the KYC360 roundup of 2026-12-18. See the backlog.)

### Pillar 5: Customer onboarding

(no new material.)

### Pillar 6: Identity verification (IDV)

- **Booking.com tells customers that ID images, document details and verification results may have been accessed at its third-party identity-verification provider** — In a notice seen by BleepingComputer, Booking.com says its own systems were not affected. It says the unnamed supplier has contained the incident and added security measures. The notice does not confirm that passport copies were taken, and customers are warned about follow-on phishing, including fake hotel calls demanding payment within 24 hours. This is a live example of the data-retention risk in document-plus-selfie IDV: the verifier holds the most sensitive copy.
  - Source: https://idtechwire.com/booking-com-warns-of-breach-at-identity-verification-provider/
  - Source: https://www.bleepingcomputer.com/news/security/bookingcom-warns-of-third-party-breach-exposing-id-verification-data/ (as linked; not fetched)
  - Date: 2026-12-18 (reported; notice date not stated)
  - Drafting caution: The provider is unnamed. Don't speculate which IDV vendor it is. Don't say "passports leaked". Say "may have been accessed".

- **A top-10 US credit union signs a multiyear deal for Intellicheck ID checks at branch transactions (up to 1M checks in year one)** — The southeastern credit union, which has more than 1M members, is unnamed. First-year value is "high six figures". Checks run on existing branch hardware at three high-risk moments: large cash withdrawals, wire transfers and non-member transactions. This is in-person, transaction-time re-verification, not onboarding.
  - Source: https://idtechwire.com/us-credit-union-picks-intellicheck-for-up-to-a-million-id-checks/
  - Date: 2026-12-18
  - Drafting caution: Low priority. The customer is unnamed and the figures are vendor-reported. Intellicheck appeared in the 2026-11-27 delta in another context.

### Pillar 7: Fraud / Deepfakes

- **NIST issues an RFI for its "Guardians of Forensic Evidence" deepfake-detection project, with responses due 2027-02-16** — The Federal Register notice (doc 2026-25733, 2026-12-17) asks forensic experts about 15 areas. NIST is also surveying the OSAC network of more than 800 examiners. A challenge kit is planned for 2027. The project was named in America's AI Action Plan (July 2025) as a "deepfake evaluation program". This is the first step towards a US government benchmark for deepfake evidence, which IDV and bank-fraud vendors will eventually be measured against.
  - Source: https://www.federalregister.gov/documents/2026/12/17/2026-25733/forensic-practices-in-deepfake-detection (as linked; not fetched)
  - Source: https://www.biometricupdate.com/202612/nist-advances-deepfake-detection-initiative-to-strengthen-forensic-evidence
  - Date: 2026-12-17 (Federal Register) / 2026-12-18 (analysis)
  - Drafting caution: The project is forensic and evidential, not focused on real-time KYC liveness. Don't present it as a liveness standard.

### Pillar 8: Mobile trust & app security

(no new material. No new banking-malware disclosure was confirmed for 2026-12-18 → 12-21. Godfather Tech is already in prior deltas.)

### Pillar 9: Passwordless / split-key

(no new material. FIDO's SMS-OTP and phone-possession initiatives are already in the 12-04 → 12-09 deltas.)

### Pillar 10: ZKPs in practice

- **UK GDS and DVLA test digital driving licence sharing and verification with registered DVS providers ahead of a 2027 GOV.UK Wallet launch** — The session on 2026-12-09 used simulated licences in a controlled environment, and providers explored identity and age verification. iProov is the only participant named in coverage. Further testing is planned for 2027, and physical licences remain an option. The UK's mDL will reach private relying parties through certified DVS providers rather than directly, which matters for selective disclosure (age-only checks) at private-sector verifiers.
  - Source: https://gds.blog.gov.uk/2026/12/16/testing-digital-driving-licences-with-verification-providers/ (GDS blog, as linked; not fetched)
  - Source: https://www.biometricupdate.com/202612/uk-tests-digital-driving-licenses-with-identity-providers-ahead-of-2027-rollout
  - Date: 2026-12-16 (GDS blog) / 2026-12-18 (analysis); test held 2026-12-09
  - Drafting caution: The GDS post is two days before the window but is in no prior delta. Get the full participant list from the GDS post before naming providers.

- **"Briber's Paradise" preprint: the cryptographic evidence that makes verifiable credentials trustworthy also lets bribes be automated** — Researchers from Aarhus, Bocconi, Vienna, Princeton, SBA Research and BME (arXiv 2612.11956, dated 2026-12-07, submitted to IEEE S&P 2027) present four proofs of concept: personal data, drug prescriptions, Austrian citizens' initiatives and peer review. A briber's software can verify that an action happened and release payment automatically. Device binding doesn't prevent it. Restricting who can verify, or making presentations deniable to outsiders, mitigates specific attacks, but there is no generic fix. This is a counterpoint to "verifiable = trustworthy" and an argument for designated-verifier and unlinkable presentations.
  - Source: https://arxiv.org/abs/2612.11956
  - Source: https://www.biometricupdate.com/202612/verifiable-digital-credentials-could-make-bribery-easier-to-automate-researchers-warn
  - Date: 2026-12-18 (coverage); preprint dated 2026-12-07
  - Drafting caution: This is a preprint, not peer-reviewed. The preprint predates the window; the coverage is the in-window hook.

### Pillar 11: Age assurance & privacy attributes

- **Massachusetts enacts a law letting social media users decline age checks and keep minor-default settings; at least one verification option must need no government ID or biometrics** — Governor Healey signed the bill (S.3315 per the linked legislature page). It directs the Attorney General to write age-determination rules. Users who opt out get no addictive feeds, autoplay, infinite scroll or push notifications between midnight and 6am. Services where at least 10% of minor daily users average an hour or more a day must set a minimum account age of 14. Verification data must be deleted, keeping only the age result. The provisions take effect 2028-01-01. This is a US state writing data minimisation ("age result only") and a non-ID option into statute.
  - Source: https://www.mass.gov/news/governor-healey-signs-legislation-implementing-school-cell-phone-ban-strengthening-social-media-protections-for-young-people (as linked; not fetched)
  - Source: https://idtechwire.com/massachusetts-gives-social-media-users-a-way-to-opt-out-of-age-checks/
  - Date: 2026-12-18 (reported; signing date not stated)
  - Drafting caution: Confirm the signing date and bill number on mass.gov or malegislature.gov. The same act also covers a school phone ban.

---

## Backlog (outside window, not in prior deltas)

- **HM Treasury AML/CTF supervision report 2025–26: £128M in fines across the UK's 25 supervisors (up from £59.5M). It also plans to move legal, accountancy and TCSP supervision to the FCA, subject to legislation.** Publication date unconfirmed. https://www.gov.uk/government/publications/anti-money-laundering-and-countering-the-financing-of-terrorism-supervision-report-2025-26/anti-money-laundering-and-counter-terrorist-financing-supervision-report-2025-26 (via https://kyc360.com/knowledge-hub/resources/aml-roundup-18th-december-2026-uk-aml-supervisors-issued-128m-in-fines-during-2025-26)
- **AMLA crypto-asset sector ML/TF risk report (2026-12-15): fraud is "the most prevalent threat", and CDD weaknesses recur.** https://www.amla.europa.eu/amla-crypto-report-assessing-mltf-risks-eu-crypto-assets-sector_en
- **CVE-2026-77456: the open-source `openid4vp` library (before 0.9.0) accepted presentations without holder proof-of-possession (SD-JWT VC KB-JWT optional; mDOC DeviceAuth never verified), enabling replay. Published 2026-12-04.** angle on verifier-side implementation risk. https://cve.day/CVE-2026-77456
- **BCB security incident (2026-12-16): Pix key and CPF data of 530 people exposed via a Paraná Public Ministry system.**, low priority. https://seucreditodigital.com.br/vazamento-dados-pix-banco-central-parana/

---

## Watch items (next 7–14 days)

- **2026-12-21 (today):** Fórum Pix fraud-criteria checkpoint with the BCB.
- **2026-12-21 → 2027-01-10:** EES holiday peak. Airlines and airports have asked for partial-suspension powers (ID Tech, 2026-12-18).
- **2026-12-23:** AMLA supervisory-colleges RTS written comments due.
- **2026-12-24:** EUDI wallet availability deadline (3 days). FCA CP26/38 comments due. Poland mObywatel EUDI pilot expected. Australia AML/CTF amendments (unverified).
- **Pending:** PSD3/PSR signature and Official Journal publication. FATF Mexico report. Booking.com IDV supplier identity.
- **End of 2026:** Ingenico/ANTS tabac age-verification pilot. EU age-verification app recommendation (2026-12-31).
- **2027-01-01:** India SIM binding for new messaging accounts. California Digital Age Assurance Act. TSA CMAP airline fee.
- **2027-01-02:** Germany d-you EUDI wallet expected launch.
- **2027-01-05:** IDV firms' responses due to the US congressional letters.
- **2027-01-09:** FinCEN MEXC Global order effective date (extended).
- **2027-01-14:** Romania RO Wallet launch.
- **2027-01-15:** UIDAI post-quantum (ML-KEM) deadline for Aadhaar ASAs.
- **January 2027:** Bulgaria BG Wallet launch.
- **2027-02-01:** Microsoft Entra ID retires SMS/voice codes for users with no other method (unconfirmed).
- **2027-02-16:** NIST Guardians of Forensic Evidence RFI responses due.

---

## Summary

- **Findings by pillar:** Banking 1 | Orchestration 1 | EUDI 0 | KYC/AML 0 | Onboarding 0 | IDV 2 | Fraud 1 | Mobile trust 0 | Passwordless 0 | ZKP 2 | Age assurance 1 | **Total: 8 across 6 pillars**
- **Override-worthy:** FinCEN $319B identity-SAR analysis (ATO +425%); Booking.com IDV-provider breach; Palo Alto–Clutch and Transmit–RainGuard agent-identity deals
- **Delta path:** `research/2026-12-21-cycle-delta.md`
