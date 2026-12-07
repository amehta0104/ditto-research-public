# Cycle Delta — 2026-12-07

Window: 2026-12-04 → 2026-12-07 (72 hours, Sunday/weekend run)

## Provenance notes

- The worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. The brand brief, pillar guides and baseline could not be fetched. Deduplication was done against the GitHub copies of the Nov–Dec 2026 deltas (latest: 2026-12-04).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-07-cycle-delta.md`
- **Two research passes merged** into this delta. First pass: ~20 web searches across all 11 pillars with article-level fetches. Second pass: ~15 additional searches targeting Dec 5–7 coverage and missed Dec 3 items. Combined: ~35 searches.
- Search coverage for Dec 5–7 (weekend) was thin. First-pass findings are all dated Dec 4. Second pass added two Dec 3 items missed by both the Dec 3 and Dec 4 deltas, and one Dec 6/7 item.
- **Checked, not counted:** The EU AI Act high-risk delay to 2027-12-02 is a May 2026 political deal, not new. Swiss e-ID: no confirmation that it launched on 2026-12-01; one source says the launch was postponed indefinitely on 2026-06-30. No December Ofcom age-assurance fine and no new banking-malware disclosure were found.
- **Watch-item follow-ups:** FIDO Hong Kong Seminar (Dec 7) held at The Concentric — no post-event announcements indexed. PSD3/PSR plenary still Dec 14. Czech Valetka signing (overdue since Nov 30) still unconfirmed. AMLA SDD guidelines — roundtables concluded Dec 2, formal consultation "at a later stage," nothing published.

---

## Override-worthy this cycle

1. **Italy opens IT-Wallet to all citizens and residents, 20 days before the EUDI deadline.** Account: company /. Angle: "Italy didn't wait for 24 December. Driving licence, health card and degrees are in a government wallet now, activated with the chip ID card. The question for banks is no longer *if* a wallet shows up at onboarding, it's whether they have a verifier ready."
2. **Google joins the CAMARA board days after FIDO's SMS-OTP replacement effort.** Account:. Angle: "Two moves in one week: FIDO writes the standard for carrier-attested phone possession, and Google takes a board seat at the telco API project that would carry it. SMS OTP's replacement now has a standards body *and* a distribution channel."
3. **Central Bank of Ireland primary source (Dec 4): APP fraud hit €74.8M in 2025 — now 45% of all Irish payment fraud by value, up from 35%; banks must investigate proactively.** Account: / company. Angle: "The fraud crisis isn't that passwords are being stolen. It's that the real customer is being manipulated into sending the money themselves. Two central bank reports in four days say the same thing — NBB on Monday, CBI on Thursday."

---

## New findings

### Pillar 1: Banking & Payments

- **India reportedly urges UIDAI (Aadhaar) and NPCI to strengthen encryption over AI-driven threats to cryptography** — Moneycontrol, citing an unnamed senior official, reports that MeitY has alerted CERT-In, the Controller of Certifying Authorities and STQC, with the National Cyber Security Secretariat involved, and that UIDAI and NPCI have been asked to raise encryption standards. The trigger cited is Anthropic's 2026-11-30 lattice research, which Anthropic itself says is not practical against ML-KEM and ML-DSA. Under the National Quantum Mission, India plans to move banking, telecom and defence networks to post-quantum algorithms by 2029. This is the national ID system and the UPI rail, which together sit beneath most Indian bank onboarding and payments, being told to treat crypto-agility as a near-term task. It contrasts with the UK NCSC's "no change" position (2026-12-03 delta).
  - Source: https://idtechwire.com/india-presses-aadhaar-and-npci-to-strengthen-encryption-over-ai-threat-to-cryptography-report-says/
  - Source: https://www.moneycontrol.com/news/india/govt-puts-aadhaar-npci-on-alert-seeks-stronger-encryption-amid-ai-quantum-computing-threat-14095613.html (Moneycontrol, as linked; not fetched)
  - Date: 2026-12-04
  - Drafting caution: This rests on a single anonymous official via Moneycontrol, with no MeitY, UIDAI or NPCI statement. Frame it as "reportedly". Don't imply the Anthropic research broke anything.

- **Central Bank of Ireland publishes cross-sectoral APP fraud thematic review — €74.8M in APP losses, now 45% of payment fraud by value, up from 35% in 2024; banks must investigate proactively, not wait for a complaint** — The review covered Ireland's main retail banks and a sample of payments firms, together accounting for 43% of fraudulent payments recorded by Irish PSPs in 2025. The CBI found that firms have invested in prevention but expects more in four areas: prompt investigation of suspected cases, active tracing of funds, fair compensation where bank controls contributed to losses, and tailored support for vulnerable customers. The regulator noted that "more than 10% of the Irish population suffered fraud in 2026." Taken with the National Bank of Belgium's Dec 2 data (payer manipulation = ~70% of transfer losses), this is a cross-border convergence pointing to manipulation detection and confirmation-step integrity as the real gap — not credential theft.
  - Source: https://www.centralbank.ie/news/article/press-release-firms-must-do-more-to-protect-customers-as-payment-fraud-continues-to-rise-4-december-2026 (primary)
  - Date: 2026-12-04
  - Drafting caution: The €74.8M is 2025 data for a subset of PSPs. Do not write "Irish banks lost €74.8M." The CBI says findings are supervisory expectations, not enforcement determinations.

- **EPC publishes 2026 Payment Threats and Fraud Trends Report — AI-driven payment fraud "industrialised and multi-rail"; attackers chain social engineering, digital-wallet provisioning fraud, NFC relay and mobile malware into one operation; no single institution can see the full chain** — Developed by the EPC's Payment Security Support Group and its Fraud Information Distribution Arrangement Task Force. Key threat categories: AI-enhanced social engineering and APP fraud; advanced persistent threats; DDoS; third-party and supply-chain compromise; NFC relay attacks; digital-wallet provisioning fraud; and the transition to post-quantum cryptography. For an identity vendor, the wallet-provisioning fraud category is the entry point — the attack on the identity check at wallet issuance, not at payment time.
  - Source: https://www.europeanpaymentscouncil.eu/document-library/reports/2026-payment-threats-and-fraud-trends-report (primary)
  - Source: https://thepaypers.com/fraud-and-fincrime/news/epc-report-finds-ai-and-impersonation-are-reshaping-payment-fraud
  - Date: 2026-12-03 (missed by Dec 3 and Dec 4 deltas)
  - Drafting caution: Full report not read; details from the EPC press release and secondary coverage. The "multi-rail" framing is in secondary coverage, not confirmed from the primary document. Read the EPC report before citing specific statistics.

### Pillar 2: Identity orchestration

(no new material)

### Pillar 3: EUDI / eIDAS2

- **Italy opens IT-Wallet in the IO app to all citizens and residents** — After a gradual rollout to randomly selected IO users from late November, the public wallet is now open to everyone. Activation requires the Electronic Identity Card (CIE). Documents available: driving licence (usable as an ID document), health card (doubles as the EHIC), European Disability Card, certificate of residence, school qualifications and attendance records, and academic degrees and enrolment. Verification works in person through the Valida Documenti app and online through an "Entra con IT-Wallet" login button that will roll out progressively. Records come from the Ministry of Infrastructure and Transport, INPS and the Interior Ministry, and PagoPA builds the wallet. The older "Documenti su IO" stays available until July 2027. Italy is now one of the few member states with a general-availability government wallet before the 2026-12-24 deadline, and the online login button is the relying-party surface banks and fintechs will face.
  - Source: https://idtechwire.com/italy-opens-it-wallet-in-the-io-app-to-all-citizens-and-residents/
  - Source: https://innovazione.gov.it/notizie/articoli/it-wallet-su-io-il-portafoglio-pubblico-digitale-e-disponibile-per-tutti (Department for Digital Transformation, as linked; not fetched)
  - Date: 2026-12-04
  - Drafting caution: Prior deltas (2026-11-05, 11-23) only called IT-Wallet "available"/"most advanced". The opening to all users is new. Don't call IT-Wallet a *certified* EUDI Wallet; no certification has been reported. Check the PID/national ID credential status on innovazione.gov.it before claiming the wallet holds the identity card itself.

### Pillar 4: KYC / AML compliance

(no new material in window. See the Backlog for the FATF US evaluation (2026-12-01) and AMLA's final draft ITS on suspicious-activity reporting format (page updated 2026-12-02), neither of which is in a prior delta.)

### Pillar 5: Customer onboarding

- **UK Data Act section 45 commenced 3 December 2026 — the statutory code of practice for public authorities sharing information with registered digital verification services (DVS) now has legal force; 68 services and 51 providers on the register as of 4 December** — The House of Commons approved the Code of Practice on 2 December 2026; a commencement SI brought section 45 of the Data (Use and Access) Act 2025 into force on 3 December. Under section 45, public authorities may share identity data with certified, registered DVS providers acting on behalf of an individual, subject to the Code. The Code requires authorities to verify the service is on the government's DVS register and that it is currently certified; fees must be cost-neutral. This is the activation of the data-sharing gateway in the UK's digital identity infrastructure — the first time DVS providers have a statutory basis to request government identity data for identity-document verification.
  - Source: https://www.gov.uk/government/publications/code-of-practice-for-public-authorities-sharing-information-with-digital-verification-services/code-of-practice-for-public-authorities-sharing-information-with-digital-verification-services (primary)
  - Source: https://idtechwire.com/uk-lays-draft-code-for-sharing-public-data-with-digital-verification-services/
  - Date: 2026-12-03 (commenced; missed by Dec 3 and Dec 4 deltas)
  - Drafting caution: The commencement date and 68-service figure come from a secondary source (recordinglaw.com). Verify section 45 commencement on legislation.gov.uk and the register count on the DSIT DVS register page before citing. This is UK-specific and applies to public authorities, not private relying parties (private acceptance is a separate track).

### Pillar 6: Identity verification (IDV)

- **Regula's UAE identity explainability study (Dec 6/7): 92% of UAE businesses have been asked by regulators, courts or auditors to explain an identity decision — but only 59% can fully reconstruct the verification process** — The finding comes from 100 fraud-prevention and financial-crime decision-makers in UAE organisations, part of Regula's 2026 global identity threats study. Top threats cited: counterfeit/altered/stolen documents (37%), deepfake or AI-generated impersonation (35%), biometric spoofing (34%). Nearly half (46%) report regulatory or compliance exposure from incorrect identity decisions; 34% report financial losses (globally: 38% and 39% respectively). The explainability gap — a successful match on record, but no audit trail of how — is a supervisory risk as AMLA and DORA each impose operational accountability. For identity vendors, audit-trail completeness and decision reconstruction are becoming product requirements, not features.
  - Source: https://www.globenewswire.com/news-release/2026/12/07/3416022/0/en/92-of-uae-businesses-had-to-explain-identity-decisions-but-only-59-could-fully-reconstruct-them.html (primary)
  - Date: 2026-12-06 (GlobeNewswire) / 2026-12-07 (widely syndicated)
  - Drafting caution: Survey is vendor-commissioned (n=100 UAE respondents). The global 82% figure is from a September 2026 Regula study; the Dec 2026 release is the UAE chapter. Do not combine percentages from the two studies. Use as corroborating industry data, not primary regulatory evidence.

### Pillar 7: Fraud / Deepfakes

(no new material. No new vendor report or named bank deepfake case found for 2026-12-04 → 12-07.)

### Pillar 8: Mobile trust & app security

(no new material)

### Pillar 9: Passwordless / split-key

- **Google joins CAMARA, the Linux Foundation's open telco-API project, as a Premier Member, with a seat on the Governing Board** — Christiaan Brand, Google's Director of Identity and Security, joins the board. The announcement explicitly ties the move to replacing SMS codes and follows the FIDO Alliance's Phone Number Possession Verification (PNPV) effort (2026-12-04 delta). Brand says moving the internet past "phishable SMS codes" takes the whole industry, and the Linux Foundation's Arpit Joshipura calls it "an important milestone". FIDO is writing the attestation standard and CAMARA defines the carrier network APIs that would deliver it, so Google now sits in both places. That is the path by which banks' "phone possession" factor for step-up and recovery could move from SMS to a carrier-signed attestation.
  - Source: https://idtechwire.com/google-joins-camara-board-as-carriers-and-platforms-line-up-behind-sms-code-replacement/
  - Source: https://www.prnewswire.com/news-releases/camara-welcomes-google-as-a-premier-member-to-advance-open-interoperable-network-apis-302956705.html (CAMARA release, as linked; not fetched)
  - Date: 2026-12-04
  - Drafting caution: Don't claim CAMARA has adopted PNPV. The link between the two is ID Tech's framing and the timing, not a joint announcement.

### Pillar 10: ZKPs in practice

(no new material)

### Pillar 11: Age assurance & privacy attributes

- **Brazil's ANPD opens a sanctions case against Paraná's education secretariat over facial-recognition attendance in public schools** — The data protection authority says the biometric roll call processed the data of about one million children and adolescents, plus more than 100,000 staff. Alleged LGPD breaches: unnecessary, disproportionate large-scale processing of sensitive data, processing against children's best interests, and no adequate legal basis. ANPD began inspecting in 2024 and ordered the system suspended statewide on 2026-08-06. SEED must file its defence by 2026-12-15. The LGPD has no fines for public bodies, so the possible outcomes are a warning, publication of the infraction, data blocking or deletion, or a processing ban. This is Brazil's regulator drawing a line on children's biometrics that applies to private deployments too: a biometric check needs a necessity case and a less intrusive alternative.
  - Source: https://idtechwire.com/brazils-data-protection-agency-opens-sanctions-case-over-facial-recognition-roll-calls-in-parana-schools/
  - Source: https://www.gov.br/anpd/pt-br/assuntos/noticias/anpd-instaura-processo-sancionador-contra-governo-do-parana-por-coleta-de-biometria-dos-estudantes (ANPD, as linked; not fetched)
  - Date: 2026-12-04
  - Drafting caution: No sanction has been applied yet; it's an opened proceeding. Check the ANPD release for the exact opening date before citing it. It pairs with Spain's AEPD biometrics guide (2026-12-04 delta) for a "1:1 with an alternative path" angle.

---

## Backlog (outside window, not in prior deltas)

- **FATF places the US in "enhanced follow-up" after its 2026 mutual evaluation (2026-12-01).** It rates the US "Low" on transparency and beneficial ownership and on non-financial sector supervision, citing the BOI exemption for domestic companies. There is a three-year roadmap of Key Recommended Actions. FATF President Giles Thomson still calls the system "strong, effective, and in many aspects world-leading". https://www.amlintelligence.com/2026/12/breaking-fatf-places-us-into-enhanced-follow-up-cites-gutting-corporate-transparency-act/. Verify on fatf-gafi.org before citing. "Risk of grey listing" is AML Intelligence's framing.
- **AMLA final report on draft ITS for the format of suspicion reports and transaction records (AMLR Art. 69(3)), listed as "Final report published" on a page updated 2026-12-02.** KYC360 (2026-12-04) reports datasets tailored by entity type and phased implementation from 2031. That detail is not verified against the PDF. https://www.amla.europa.eu/policy/regulatory-instruments_en
- **Trident's DRC unit and ANCE sign an agreement defining roles in RDC Pass (2026-12-03).** Tridentity registers and verifies, while ANCE keeps the authority to set certification standards. https://idtechwire.com/tridents-congolese-unit-signs-agreement-with-certification-authority-defining-its-role-in-the-rdc-pass-digital-id/
- **UK PSR fined KEB Hana Bank's London branch £193,700 for Confirmation of Payee failures (reported Dec 3).** Single secondary source (Payments:Unpacked newsletter); not confirmed from PSR. Watch for official PSR notice.
- **US SEDI 6-state digital identity consortium (Colorado, Delaware, Massachusetts, Oklahoma, Utah, Wyoming) launched on W3C Verifiable Credentials and Kantara Initiative governance (Nov 18/28, 2026).** Outside window; relevant angle on the US non-ISO-18013 path. https://wisevoter.com/world/us/ut/2026/11/28/six-states-form-digital-identity-consortium

---

## Watch items (next 7–30 days)

- **2026-12-07 (today):** FIDO Hong Kong Seminar.
- **2026-12-08:** Singapore CCS consultation on Amadeus–IDEMIA closes. UK passport NDA deadline.
- **2026-12-08–09:** Future Identity Festival / FTT Fintech Festival, Austin.
- **2026-12-10:** DHS S&T "Human Digital Twins Verification" SBIR opens. UK passport bidder briefing. Peru–US BITMAP biometric data-sharing pilot starts (ID Tech, 2026-12-04).
- **2026-12-14 (indicative):** PSD3/PSR plenary vote.
- **2026-12-15:** Paraná's defence due in the ANPD school-biometrics case.
- **Mid-December:** Germany i-Kfz digital driving licence go-live. FATF–GAFILAT mutual evaluation of Mexico expected to be published (one report says 2026-12-17; unconfirmed). Strong material if it lands.
- **2026-12-17:** Florida ID.me mandate for SNAP/TANF/Medicaid begins.
- **2026-12-19:** US State Department CLOUD Act deadline for diplomats.
- **2026-12-22:** Costa Rica TSE holiday closure.
- **2026-12-24:** EUDI wallet availability deadline (17 days). FCA CP26/38 feedback due. Poland's mObywatel EUDI pilot is expected around this date.
- **2027-01-01:** Costa Rica IDC acceptance mandatory.
- **2027-01-02:** Germany d-you EUDI wallet expected launch.
- **2027-01-05:** IDV firms' responses due to the US congressional letters.
- **Pending/overdue:** AMLA SDD roundtable output; Czech Valetka signing; formal endorsement of the roadworthiness deal; Swiss e-ID launch status.

---

## Summary

- **Findings by pillar:** Banking 3 | Orchestration 0 | EUDI 1 | KYC/AML 0 | Onboarding 1 | IDV 1 | Fraud 0 | Mobile trust 0 | Passwordless 1 | ZKP 0 | Age assurance & privacy 1 | **Total: 8 across 6 pillars**
- **Override-worthy:** Italy IT-Wallet open to all (EUDI, Dec 4); Google joins CAMARA board (Passwordless, Dec 4); Central Bank of Ireland APP fraud review — €74.8M, 45% of fraud value (Banking, Dec 4)
- **Delta path:** `research/2026-12-07-cycle-delta.md`
