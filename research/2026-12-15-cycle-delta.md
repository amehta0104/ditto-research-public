# Cycle Delta — 2026-12-15

Window: 2026-12-13 → 2026-12-15 (last 48 hours, Tuesday run)

## Provenance notes

- The worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. The brand brief, pillar guides and baseline could not be fetched. Duplicates were checked against the GitHub copies of the Nov–Dec 2026 deltas (latest: 2026-12-14).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-15-cycle-delta.md`
- About 15 web searches across all 11 pillars, plus article-level reads of the ID Tech digest for 2026-12-14 (the 12-14 run got a 404 on it), the relevant ID Tech articles, Biometric Update and the Alloy release. Nothing dated 2026-12-15 was indexed on-pillar at run time. Most items are dated 2026-12-14.
- **Run-over:** The US online passport pilot was announced on 2026-12-11 but is in no prior delta. It is logged with its own dates.
- **Checked, not counted:**
  - PSD3/PSR plenary vote (indicative 2026-12-14): no result reported at run time.
  - FinCEN said it aimed to restore BSA e-filing (SDTM) on 2026-12-14; restoration not confirmed.
  - Ofcom's draft under-16 guidance, Saviynt/Transmit/Salesforce agent identity and Godfather Tech are already in prior deltas.
  - Discord's age-assurance rollout piece is dated 2026-09-23 and is not new.
  - No AMLA, FATF or FCA enforcement action, mDL/OpenID4VP item, or age-assurance enforcement was found in the window.

---

## Override-worthy this cycle

1. **Emirates NBD lets cardholders set per-agent spending limits for AI shopping agents and adds payment passkeys at checkout (2026-12-14).** Account:. Angle: "A bank just shipped the first consumer-facing delegation console: which agent, how much per purchase, how much per month, kill switch. That is Know-Your-Agent built by the issuer, not the fraud vendor. The missing piece is still proof of which human authorised the agent in the first place."
2. **Alloy's 2027 State of Fraud report: account takeover and APP scams now lead, and synthetic identity fraud fell from first to fifth (2026-12-14).** Account: company. Angle: "The fraudster stopped inventing people and started borrowing real ones. When the account holder is real, onboarding checks are not the control. Re-verifying the person at the moment of risk is."
3. **Ukraine starts beta-testing an EUDI-standard wallet inside Diia, with PID, residence and mDL credentials, nine days before the EU's own deadline (2026-12-14).** Account: / company. Angle: "A non-EU country with 20M+ Diia users is testing the EUDI wallet before several member states will have one. Interop is being built from the edges in."

---

## New findings

### Pillar 1: Banking & Payments

(no new material. The PSD3/PSR plenary second-reading vote was indicative for 2026-12-14 (session 14–17 Dec). No outcome was reported at run time. See watch items. Emirates NBD's agent spending controls are logged under Pillar 9.)

### Pillar 2: Identity orchestration

- **IDENTOS buys 2Keys from Interac** — Interac sold Ottawa-based 2Keys, its first digital-identity acquisition (2019), to IDENTOS. The deal closed on 2026-11-30 for an undisclosed sum and was reported on 2026-12-14. About 60 staff and a bilingual service desk transfer. IDENTOS says it secures more than 30M accounts across more than 50 federal departments and agencies. ID Tech paraphrases Interac CEO Jeremy Wilmot as saying the sale lets Interac concentrate investment on identity verification. It paraphrases IDENTOS CEO Mike Cook as saying customers now have to make access decisions for software acting on behalf of people too. IDENTOS's PolicyArc (launched October) weighs role, record sensitivity and task stage before granting access, can trigger step-up verification, and lets a user delegate part of their access to an AI agent with automatic expiry. Canada's bank-network identity player is narrowing to verification while the access/delegation layer consolidates elsewhere.
  - Source: https://idtechwire.com/identos-buys-2keys-from-interac/
  - Source: https://www.identos.com/news/identos-launches-policyarc-ai-ready-access-control (IDENTOS, as linked; not fetched)
  - Date: 2026-11-30 (close) / 2026-12-14 (reported)
  - Drafting caution: There are no direct quotes in the article, so don't put the Wilmot or Cook paraphrases in quotation marks. The close date falls before the window, but the deal was first reported on 12-14 and is in no prior delta. Find the Business Wire release before citing staff numbers.

### Pillar 3: EUDI / eIDAS2

- **Ukraine opens a beta test of an EUDI-standard wallet inside Diia** — The Ministry of Digital Transformation selected three credentials: an identity document, a place-of-residence document and a mobile driving licence (only for drivers whose licence is already in Diia). Sharing works online and in person over Bluetooth. For now, testers can use the wallet only in Ukraine and only with organisations that accept the credentials. To join, testers need a verified tax number and an ID card, biometric passport or residence permit in Diia, plus a screen lock. Supported devices are iPhones on iOS 16 or later and Android phones with a trusted execution environment. Cabinet Resolution No. 689 (June 2025) makes the wallet voluntary and free and requires a high level of assurance. The EU funds the work through the DT4UA project, run by the e-Governance Academy. A candidate country is testing EUDI-format credentials before the 2026-12-24 member-state deadline, and several member states (Germany, Netherlands, Romania) have said they will miss it.
  - Source: https://idtechwire.com/ukraine-begins-testing-european-digital-identity-wallet-in-diia/
  - Source: https://diia.gov.ua/eudi-wallet (Diia, as linked; not fetched)
  - Date: 2026-12-14
  - Drafting caution: The Diia user-base size is not in the article; check it on diia.gov.ua before citing a figure. Don't claim cross-border EU acceptance, because testing is limited to Ukraine. Check the Diia page for the exact beta start date.

### Pillar 4: KYC / AML compliance

(no new material. FinCEN's BSA e-filing restoration target (2026-12-14) is unconfirmed. OFAC's CJNG designations (week of 12-14) are sanctions, not identity. No AMLA, FATF or FCA action found for 2026-12-13 → 12-15.)

### Pillar 5: Customer onboarding

- **Mashreq and RAKEZ link same-day business IBANs to Emirates Facial Recognition of authorised signatories** — Under an expanded API partnership (MoU), newly licensed companies in the Ras Al Khaimah Economic Zone can get an IBAN on the day of licensing. To qualify, their authorised signatories must be UAE residents with valid Emirates IDs who pass the government's Emirates Facial Recognition check. Mashreq still approves each account. A separate NEO BIZ Express commitment promises activation within one business day from 2026-05-17 to 2026-12-31. KYB onboarding is collapsing into a free-zone licence plus a government-backed face match of the people who act for the company, the same "who may act for this entity" question as the EU Business Wallet deal (2026-12-14 delta).
  - Source: https://idtechwire.com/mashreq-ties-same-day-business-account-numbers-to-facial-verification/
  - Source: https://rakez.com/en/media-centre/news-detail/articleid/1766/rakez-and-mashreq-neo-biz-enable-same-day-licensing-and-iban-issuance-through-enhanced-partnership (RAKEZ, as linked; not fetched)
  - Date: 2026-12-14
  - Drafting caution: Check the RAKEZ release for the MoU signing date. Don't say the account is opened without bank review.

### Pillar 6: Identity verification (IDV)

- **US State Department pilots fully online first-time passport applications (DS-11) with Login.gov remote identity proofing and a liveness check** — The pilot was announced on 2026-12-11. It formally took effect on 2026-11-16 (Federal Register) and runs to 2027-11-20 unless extended. Eligible applicants are adults in the US not travelling within 14 days, starting with naturalised citizens applying for a first passport and adults whose passports cannot be renewed the usual way. Initially more than 3M Americans could qualify. Applicants are routed to Login.gov, present a passport, passport card or state licence/ID (mobile driver's licences are excluded), provide an SSN and address, and pass a liveness check that compares a live face to the ID photo. They also record themselves reciting the passport oath. A State Department employee still reviews every application, and the $35 execution fee still applies. State processed nearly 13.9M DS-11 applications in FY2025 and estimates the online process cuts time from 85 minutes to under 30. Neither the announcement nor the notice names the biometric suppliers. The issuing authority for the root travel document now accepts remote IDV for first issuance, yet still excludes mDLs as evidence.
  - Source: https://travel.state.gov/en/newsroom/passports/2026/state-department-launches-pilot-to-expand-online-u-s--passport-a.html (State Department, as linked; not fetched)
  - Source: https://www.federalregister.gov/documents/2026/11/16/2026-23317/pilot-for-online-version-of-application-for-a-us-passport-form-ds-11
  - Source: https://www.biometricupdate.com/202612/us-turns-to-biometric-identity-verification-to-expand-online-passport-applications
  - Date: 2026-12-11 (announced) / 2026-12-14 (Biometric Update analysis)
  - Drafting caution: Run-over: the announcement predates the window but is in no prior delta. Sources differ slightly on eligibility; check the State Department page before describing who qualifies. The "most adults by summer 2027" claim is Biometric Update's, not the State Department's.

### Pillar 7: Fraud / Deepfakes

- **Alloy 2027 State of Fraud report: account takeover and authorised push payment scams now lead, and synthetic identity fraud fell from first to fifth** — Alloy surveyed more than 500 fraud decision-makers at US banks, credit unions and fintechs (Harris Poll fieldwork 2026-08-21 → 10-09). 58% reported rising fraud attempts, down from 67% a year earlier. 90% report more financial crime committed with AI, 92% say AI/ML has measurably improved their defences, 83% use or plan to use agentic AI for fraud prevention within a year, and 80% say regulatory uncertainty is slowing adoption. A separate search snippet says 61% of attempted fraud involves a real account holder; this could not be confirmed in the release text. The shift from fabricated identities to compromised or manipulated real customers moves the control point from onboarding to continuous, in-session re-verification.
  - Source: https://www.prnewswire.com/news-releases/account-takeover-and-payment-scams-now-lead-financial-fraud-even-as-ai-has-become-standard-in-prevention-new-alloy-report-finds-302966186.html
  - Source: https://www.alloy.com/reports/fraud-report-2027 (report, as linked; not fetched)
  - Date: 2026-12-14
  - Drafting caution: This is a vendor-sponsored survey, so attribute it to Alloy. Only part of the release was read verbatim; some figures came from a summary of the rest. Check every percentage against the report before citing it, and don't use the 61% figure without confirming it.

### Pillar 8: Mobile trust & app security

- **India sets out how messaging apps must enforce SIM binding from 2027-01-01** — Under the DoT's November 2025 directions to WhatsApp, Telegram, Signal and other covered services, every new account from 2027-01-01 must be bound to the SIM of the Indian number used to register it. On 2026-12-10 the Ministry of Communications asked providers to phase restrictions in for existing accounts. For accounts active on 2026-12-31, the app should check automatically that the SIM is still present. Users with dual SIMs or a swapped or removed SIM may be prompted to take an extra step. If the check still fails, the provider can restrict access in stages and eventually log the user out. Web clients keep working while linked to the registered phone. The stated reason is fraudsters who register with an Indian number, remove the SIM and run impersonation or investment scams from abroad. A government is making possession of the SIM a continuous authentication factor for messaging, the channel most scams run through.
  - Source: https://idtechwire.com/india-spells-out-january-sim-checks-for-messaging-apps/
  - Source: https://pib.gov.in/PressReleasePage.aspx?PRID=2348099 (PIB, as linked; not fetched)
  - Date: 2026-12-10 (ministry guidance) / 2026-12-14 (reported)
  - Drafting caution: The ministry guidance is dated one day before the window opened. Check the dot.gov.in PDF for the exact wording before quoting it. Don't say WhatsApp or Signal have agreed to comply.

### Pillar 9: Passwordless / split-key

- **Emirates NBD adds payment passkeys and an Agentic Control Centre with per-agent spending limits in the ENBD X app** — Cardholders can see the AI agents linked to a card and suspend, restore or remove each one. For each agent they can set a per-purchase ceiling, a monthly ceiling and a maximum number of transactions, review the agent's purchases and cut off every agent on the card at once. Separately, Visa and Mastercard customers can approve checkout with a fingerprint or face scan in place of an OTP. The passkey is device-bound, and Visa's implementation uses FIDO2, paired with tokenisation. ID Tech also notes that Checkout.com is offering Visa Payment Passkey to selected UK/EU merchants and that MobiKwik's Zaakpay completed its Visa integration in November. A bank is pairing phishing-resistant authentication of the human with explicit, revocable mandates for the agent. Those are the two halves of agentic commerce trust.
  - Source: https://idtechwire.com/emirates-nbd-adds-payment-passkeys-and-spending-limits-for-ai-agents/
  - Source: https://www.emiratesnbd.com/en/cards/payment-passkey (Emirates NBD FAQ, as linked; not fetched)
  - Date: 2026-12-14
  - Drafting caution: Check the Emirates NBD media-centre release for the launch date and the agent platforms supported. Visa Payment Passkey itself is not new; the agent controls are.

### Pillar 10: ZKPs in practice

(no new material. No OpenID4VP/VCI, mDL or bank ZK pilot announcement found for 2026-12-13 → 12-15. Ukraine's Diia wallet, which includes an mDL credential, is logged under Pillar 3. NIST SP 1800-42 comments are due 12-20.)

### Pillar 11: Age assurance & privacy attributes

(no new material. Ofcom's draft under-16 guidance is in prior deltas. The Discord global rollout article is dated 2026-09-23. No new enforcement found for 2026-12-13 → 12-15.)

---

## Backlog (outside window or off-pillar, not in prior deltas)

- **Avant (US online lender) breach: 10,986,148 people, with SSNs, government IDs and bank account numbers exposed via a vendor's credentials (access 2026-04-08 → 10-26; Oregon AG filing; notices sent 2026-12-07).** https://www.securityweek.com/avant-data-breach-impacts-close-to-11-million-people/
- **TSA completes the switch from Known Crewmember barcode cards to facial recognition (CMAP) at all 112 airports; airlines charged $19 per crew member per year from 2027-01-01 (ID Tech, 2026-12-14).** https://idtechwire.com/tsa-completes-switch-from-crew-barcode-cards-to-facial-recognition/
- **India CTET (12–13 Dec): biometric checks flag over 100 suspected impersonations (ID Tech, 2026-12-14).** https://idtechwire.com/biometric-checks-flag-over-100-suspected-impersonations-in-indias-teacher-exam/
- **Colombia SFC Carta Circular 077 (2026-11-18) on handling identity-theft reports and identifying product applicants under Ley 2573 de 2026.** angle: banks must suspend collections as soon as they are told of identity theft. https://www.superfinanciera.gov.co/publicaciones/10116246/boletin-juridico-no-123/
- **Mexico City prosecutors and CNBV trace MXN 1,850M in a mass-fraud case (14 cases, 1,980 victims) (La Jornada, 2026-12-12).** Not clearly identity-led. https://www.jornada.com.mx/2026/12/12/capital/024n1cap
- **DataSpring buys Baton Health (clinician credential monitoring) (ID Tech, 2026-12-14).** Off-pillar. https://idtechwire.com/dataspring-buys-baton-health-to-track-changes-in-clinicians-credentials/

---

## Watch items (next 7–30 days)

- **2026-12-15 → 12-17:** PSD3/PSR plenary second-reading vote outcome (Strasbourg session). FinCEN SDTM restoration confirmation.
- **2026-12-16:** GOV.UK One Login delivery-partner supplier webinar.
- **2026-12-17:** Florida ID.me mandate for SNAP/TANF/Medicaid begins. Hearing on Google's challenge to California AB 1709.
- **Mid-December:** Germany i-Kfz digital driving licence go-live.
- **2026-12-19:** US State Department CLOUD Act deadline for diplomats.
- **2026-12-20:** NIST SP 1800-42 (mDL) comment deadline.
- **2026-12-21:** Fórum Pix fraud-criteria checkpoint with the BCB.
- **2026-12-23:** AMLA supervisory-colleges RTS written comments due.
- **2026-12-24:** EUDI wallet availability deadline (9 days). FCA CP26/38 comments due. Poland mObywatel EUDI pilot expected.
- **2027-01-01:** India SIM binding for new messaging accounts. California Digital Age Assurance Act. TSA CMAP airline fee.
- **2027-01-02:** Germany d-you EUDI wallet expected launch.
- **2027-01-05:** IDV firms' responses due to the US congressional letters.
- **2027-01-09:** FinCEN MEXC Global order effective date (extended).
- **Pending:** Buenos Aires betting law signature. Formal adoption of the Business Wallets text. Ukraine Diia EUDI beta scale-up.

---

## Summary

- **Findings by pillar:** Banking 0 | Orchestration 1 | EUDI 1 | KYC/AML 0 | Onboarding 1 | IDV 1 | Fraud 1 | Mobile trust 1 | Passwordless 1 | ZKP 0 | Age assurance 0 | **Total: 7 across 7 pillars**
- **Override-worthy:** Emirates NBD per-agent spending controls + payment passkeys; Alloy report (synthetic ID falls to 5th); Ukraine Diia EUDI wallet beta
- **Delta path:** `research/2026-12-15-cycle-delta.md`
