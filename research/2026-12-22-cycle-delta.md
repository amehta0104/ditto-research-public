# Cycle Delta — 2026-12-22

Window: 2026-12-20 → 2026-12-22 (48 hours, Tuesday run)

## Provenance notes

- The worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. The brand brief, pillar guides and baseline could not be fetched. Deduplication was done against the GitHub copies of the Nov–Dec 2026 deltas (latest: 2026-12-21).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-22-cycle-delta.md`
- About 14 web searches, plus fetches of the ID Tech digest for 2026-12-21, the ID Tech homepage and Biometric Update's news listing (pages 1–2), and article-level fetches for each finding. Everything in window was published on 2026-12-21. Nothing dated 2026-12-20 or 2026-12-22 had been indexed at run time; the ID Tech digest for 2026-12-22 returned 404.
- **Checked, not counted:** Veridas's High-level PAD certification (Biometric Update, 2026-12-21) is the same 5,102-attempt CLR Labs result already noted in the 2026-12-21 delta. New detail worth knowing: ETSI TS 119 461 v2.1.1 expects TSPs to complete accredited PAD/IAD testing by the end of December 2026 and becomes the eIDAS identity-proofing reference from 2027-08-19. Massachusetts age assurance, the FinCEN $319B analysis and Intellicheck are already in the 2026-12-21 delta. PSD3/PSR final adoption is in the 2026-12-17 delta. Off-pillar: UK live facial recognition on public transport, Germany's intelligence reform, Nepal passport supply, DRC ID enrolment, South Korea smart-glasses guidance, HeyGen likeness protection. Low priority and not counted: Home Office £134M IABS preliminary notice, Royal Mint IDV contract estimate raised to £750K, Union Biometrics OfficeGuard, Punjab draft Biometric Act, OCR Studio active liveness.

---

## Override-worthy this cycle

1. **Coinbase drops AU10TIX after a breach exposed names, dates of birth, ID numbers and links to ID images and selfies. Booking.com reported a breach at its own unnamed IDV provider days earlier.** Account: company /. Angle: "Two IDV-supplier breaches in one week. The weak point in KYC isn't the check. It's the archive of passports and selfies the check leaves behind. Verifying an attribute without keeping the document is a security decision, not just a privacy feature."
2. **Poland's Sejm passes the EU Digital Identity Wallet bill (238–22, 168 abstentions), days before the 2026-12-24 deadline. Certification and Commission notification are still pending.** Account: company. Angle: "Poland has 13.5M mObywatel users and 108 organisations queuing to test. But passing the law is not the same as having a notified wallet. 24 December is a legal date, not a launch."
3. **Alan Turing Institute workshop warns that DPI operators may weaken identity controls to let AI agents in, unless they separate human authentication from delegated authority.** Account:. Angle: "The fix proposed is not more verification. It is recording when the authentication was delegated, with task and time limits. That's an orchestration problem: who authorised the agent, for what, and until when."

---

## New findings

### Pillar 1: Banking & Payments

- **Commonwealth Bank offers customers a free year of Truyu, which alerts users when a business checks their identity details in an application** — CommBank customers aged 18+ get a one-year subscription. Truyu works with GBG and monitors access to Experian credit files. CommBank says nearly a third of subscribers have used it to place temporary credit-report bans since the May 2024 launch. After the promotion it costs A$45 a year after three free months. A major bank is handing customers a real-time view of who is verifying them, which turns identity checks into a fraud signal the customer can act on.
  - Source: https://idtechwire.com/commbank-offers-a-free-year-of-truyu-identity-alerts/
  - Date: 2026-12-21 (reported)
  - Drafting caution: Low priority. The "nearly a third" figure is the bank's claim. No CommBank release was linked, so find it before quoting.

### Pillar 2: Identity orchestration

- **Turing Institute workshop: AI agents expose gaps in digital public infrastructure trust frameworks** — At a 2026-12-17 Cyber Threat Observatory workshop (Alan Turing Institute, Trustworthy Digital Infrastructure initiative), researchers warned that DPI operators may have to weaken identity controls for legitimate AI agents unless trust frameworks separate human authentication from delegated authority. Christo Panchev (University of Warwick) proposed delegation with task limits, time limits and authorised actions, and wants regulators to require relying parties to record whether an authentication was delegated. The workshop also introduced DPI-HarmBench (Abhishek Kumar and Carsten Maple; 20 harm categories, 58 subcategories), in which five of 10 LLMs gave unsafe responses in a surveillance-related test. This is a public-sector research voice arguing for a delegation layer between the verified human and the agent.
  - Source: https://www.biometricupdate.com/202612/ai-agents-expose-gaps-in-digital-public-infrastructure-trust-frameworks
  - Source: https://www.turing.ac.uk/events/workshop-cyber-threat-observatory-emerging-cyber-threats-and-ai-risks-digital-public (workshop page, as linked; not fetched)
  - Date: 2026-12-17 (workshop) / 2026-12-21 (coverage)
  - Drafting caution: The Entrust 2027 figures quoted in the article (document fraud +1,870%, injection +224%, deepfakes +165%) are already in prior deltas; don't re-present them as new. The Denmark CPR "8.8 million" figure is attributed to the Observatory, not to Danish authorities.

### Pillar 3: EUDI / eIDAS2

- **Poland's Sejm passes the European Digital Identity Wallet bill** — The lower house voted 238–22 with 168 abstentions, and the bill goes to the Senate. It makes the Minister of Digital Affairs responsible for the EU wallet, branded mObywatel Europa, and keeps existing mObywatel functions for more than 13.5M users. By 2026-12-17, 108 organisations (81 in Poland, 27 elsewhere in the EU) had applied to join relying-party tests opened in September. Deputy PM and Digital Affairs Minister Krzysztof Gawkowski said certification and notification to the European Commission are still ahead. One of the EU's largest national ID apps is still finishing primary legislation days before the 2026-12-24 availability deadline.
  - Source: https://idtechwire.com/polands-sejm-passes-european-digital-identity-wallet-bill/
  - Source: https://www.gov.pl/web/cyfryzacja/sejm-uchwalil-ustawe-o-europejskim-portfelu-tozsamosci-cyfrowej (Ministry of Digital Affairs, as linked; not fetched)
  - Source: https://api.sejm.gov.pl/sejm/term10/votings/72/74/pdf (Sejm roll call, as linked; not fetched)
  - Date: vote "on Friday", most likely 2026-12-18 (inferred) / 2026-12-21 (reported)
  - Drafting caution: Confirm the vote date from the Sejm roll call before citing. "Poland mObywatel EUDI pilot expected 2026-12-24" has been a watch item since mid-December; the Sejm vote is new.

### Pillar 4: KYC / AML compliance

(no new material dated in window. AMLA's draft Guidelines on risk factors (2026-12-18) were missed by the prior delta; see the backlog.)

### Pillar 5: Customer onboarding

(no new material.)

### Pillar 6: Identity verification (IDV)

- **Coinbase terminates AU10TIX after a breach exposed customer ID records** — In a 2026-12-18 letter to affected customers (filed with the California AG), Coinbase says it stopped sending data to AU10TIX on learning of the incident and moved in-flight checks to its other IDV providers. The attacker may have accessed names, dates of birth, ID numbers and links to the government-ID photo and comparison selfie; it is unclear whether the links were opened. AU10TIX's 2026-12-05 update says the attack started with "legitimate verification links issued through one of our customer accounts" and exploited a flaw that let the attacker reach other clients' data; AU10TIX says it fixed the flaw within hours of finding it on 2026-11-25. Coinbase reports no evidence that passwords or bank account numbers were exposed and offers IDX monitoring. Together with Booking.com's IDV-provider breach (2026-12-21 delta), this shows that stored document and selfie images held by IDV suppliers are now a direct target.
  - Source: https://idtechwire.com/coinbase-drops-au10tix-after-breach-of-customer-id-records/
  - Source: https://oag.ca.gov/system/files/Cover%20Letter%20Attachment%20and%20U.S.%20Individual%20Notice%20Letter%20%28combined%29_0.pdf (Coinbase notice letter, as linked; not fetched)
  - Source: https://www.au10tix.com/blog/security-incident-update (AU10TIX, as linked; not fetched)
  - Date: 2026-12-18 (Coinbase letter) / 2026-12-21 (reported)
  - Drafting caution: No affected-customer count is given. Don't link this to the Booking.com breach: Booking.com's provider is unnamed. AU10TIX's 2024 exposed-credentials incident (in the Aug 2026 deltas) is a separate event. The AU10TIX 2026-12-05 update predates the window, but no prior delta covered it.

- **EVS launches AssureFaceMatch: selfie re-verification for password resets, sensitive account changes and large withdrawals** — Electronic Verification Systems compares a live selfie to the photo captured at onboarding and returns a 0–100 match score that its BlueAssure platform maps to approve, reject or manual-review thresholds. EVS president Eric Knapp cites FinCEN data showing account-takeover filings up 268.5% from 2019 to 2025. Another vendor is repositioning IDV from a one-time onboarding check to a session-level step-up control.
  - Source: https://idtechwire.com/evs-launches-selfie-checks-for-withdrawals-and-account-recovery/
  - Date: 2026-12-21 (reported)
  - Drafting caution: Low priority; vendor launch. Re-verifying against a stored onboarding selfie assumes the provider retains biometric templates, which is the same retention risk as the AU10TIX breach.

### Pillar 7: Fraud / Deepfakes

(no new material. No new Sumsub, iProov, Veriff, Onfido or Entrust report found for 2026-12-20 → 12-22.)

### Pillar 8: Mobile trust & app security

(no new material. No new banking-malware disclosure found for 2026-12-20 → 12-22.)

### Pillar 9: Passwordless / split-key

(no new material. No FIDO Alliance publication or regulator OTP-sunset announcement found for 2026-12-20 → 12-22.)

### Pillar 10: ZKPs in practice

- **Authsignal launches a portable Identity Terminal that verifies mobile credentials in person with selective disclosure** — The terminal reads credentials over NFC, Bluetooth and QR (ISO/IEC 18013-5 and 18013-7, OpenID4VP), verifies e-passports and supports optional on-device face matching (iProov) and payments. Selective disclosure confirms attributes such as "over 18" without revealing date of birth or address. Cryptographic, issuer and revocation checks run on Authsignal's servers, and the device works standalone or through a POS Terminal API. Hospitality software provider Bustle will add age verification at checkout. It is in early access, with no price or ship date. The context is New Zealand's regulations permitting digital credentials for alcohol sales, with Kiwi Access Digital Credential and a Cuscal Paymark rollout expected in March 2027. Verifier hardware at the point of sale is the missing piece for selective disclosure in the physical world.
  - Source: https://www.biometricupdate.com/202612/authsignal-introduces-digital-id-verification-terminal-for-in-person-transactions
  - Source: https://www.authsignal.com/identity-terminal (Authsignal, as linked; not fetched)
  - Date: 2026-12-21
  - Drafting caution: Kiwi Access is already in the 2026-12-18 delta; only the Authsignal terminal is new. Server-side verification means the verifier contacts Authsignal for every check, so check what is logged before calling it privacy-preserving end to end. Authsignal Flows (2026-11-30 delta) is a separate product.

### Pillar 11: Age assurance & privacy attributes

- **India's NCPCR publishes draft age-assurance guidelines for social media and gaming platforms** — The National Commission for Protection of Child Rights released the draft on 2026-12-18 for comment until 2027-01-20. Platforms would have to use more than one signal to estimate age. Changing a birth date to an adult one, or trying to reach adult features, would trigger age verification or estimation. Accounts whose age is not established would default to settings for ages 13–15 (private accounts, no suggestions to unknown adults); 16–17-year-olds get the same default but can change it with a parent. Services for under-13s would need verifiable parental consent. The world's largest online population would get a risk-triggered model of age assurance (checks at the moment of escalation) rather than a check at sign-up.
  - Source: https://idtechwire.com/india-proposes-age-checks-for-social-media-and-gaming-platforms/
  - Source: https://www.pib.gov.in/PressReleseDetailm.aspx?PRID=2351929&lang=2&reg=48 (PIB, as linked; not fetched)
  - Source: https://ncpcr.gov.in/public/viewPdf/17975890186b25081ac891f_draft-guidelines-social-media-gaming.pdf (draft PDF, as linked; not fetched)
  - Date: 2026-12-18 (draft) / 2026-12-21 (reported)
  - Drafting caution: These are draft guidelines, not binding rules. Check how they relate to the DPDP Rules' parental-consent provisions before describing them as new obligations.

---

## Backlog (outside window, not in prior deltas)

- **AMLA consults on draft Guidelines on risk factors under the AMLR (2026-12-18; comments due 2027-03-19).** These will shape when simplified and enhanced due diligence apply, and so how much identity evidence onboarding flows must collect. https://www.regulationtomorrow.com/2026/12/amla-consults-on-draft-guidelines-on-risk-factors/ (secondary; confirm on amla.europa.eu)
- **ETSI TS 119 461 v2.1.1: TSPs doing remote identity proofing must complete accredited PAD/IAD testing by the end of December 2026, repeated at least every two years; it becomes the eIDAS reference for identity proofing before qualified certificates from 2027-08-19 (per Biometric Update, 2026-12-21).** https://www.etsi.org/deliver/etsi_ts/119400_119499/119461/02.01.01_60/ts_119461v020101p.pdf

---

## Watch items (next 7–14 days)

- **2026-12-23:** AMLA supervisory-colleges RTS comments due.
- **2026-12-24:** EUDI wallet availability deadline (2 days). Watch for Commission statements and member-state launches. Poland: Senate vote on the wallet bill. FCA CP26/38 comments due. Australia AML/CTF amendments (unverified).
- **End of December:** ETSI TS 119 461 PAD/IAD testing expectation for TSPs.
- **Pending:** PSD3/PSR signature and Official Journal publication. FATF Mexico report. Booking.com IDV supplier identity. AU10TIX affected-customer count and other affected clients.
- **End of 2026:** Ingenico/ANTS tabac age-verification pilot. EU age-verification app recommendation (2026-12-31).
- **2027-01-01:** India SIM binding for new messaging accounts. California Digital Age Assurance Act. TSA CMAP airline fee.
- **2027-01-02:** Germany d-you EUDI wallet expected launch.
- **2027-01-05:** IDV firms' responses due to the US congressional letters.
- **2027-01-09:** FinCEN MEXC Global order effective date (extended).
- **2027-01-14:** Romania RO Wallet launch.
- **2027-01-15:** UIDAI post-quantum (ML-KEM) deadline for Aadhaar ASAs.
- **2027-01-20:** India NCPCR age-assurance draft comments close.
- **January 2027:** Bulgaria BG Wallet launch.
- **2027-02-16:** NIST Guardians of Forensic Evidence RFI responses due.
- **2027-03-19:** AMLA risk-factor guidelines comments due.

---

## Summary

- **Findings by pillar:** Banking 1 | Orchestration 1 | EUDI 1 | KYC/AML 0 | Onboarding 0 | IDV 2 | Fraud 0 | Mobile trust 0 | Passwordless 0 | ZKP 1 | Age assurance 1 | **Total: 7 across 6 pillars**
- **Override-worthy:** Coinbase drops AU10TIX after an IDV-supplier breach; Poland's Sejm passes the EUDI wallet bill; Turing workshop on agent delegation in DPI
- **Delta path:** `research/2026-12-22-cycle-delta.md`
