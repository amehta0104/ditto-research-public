# Cycle Delta — 2026-12-09

Window: 2026-12-07 → 2026-12-09 (last 48 hours, Wednesday run)

## Provenance notes

- The worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. The brand brief, pillar guides and baseline could not be fetched. Deduplication was done against the GitHub copies of the Nov–Dec 2026 deltas (latest: 2026-12-08).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-09-cycle-delta.md`
- About 15 web searches across all 11 pillars, index-page sweeps of Biometric Update, ID Tech and Finextra, and article-level fetches of 13 pages. Nearly all in-window coverage is dated 2026-12-07 or 12-08. Nothing dated 2026-12-09 had been indexed at run time.
- **Checked, not counted:** No AMLA/FCA/FinCEN enforcement action, FIDO publication, new banking-malware disclosure (Godfather Tech was in the 2026-11-27 delta) or orchestration M&A in window. PSD3/PSR plenary is still indicative for the 14–17 Dec Strasbourg session; the plenary amendment deadline was 2026-12-08 at 13:00 and no rejection motion was reported. Malaysia's Finance Ministry statement on phased MyDigital ID eKYC integration is dated 2026-12-04 (outside window; see Backlog). Lower-value in-window items left out: Innovatrics OSIA qualification, DHS $440.7M biometric-capture IDIQ awards, IDEMIA/Massachusetts RMV licence redesign, Sri Lanka SL-UDI (Infosys lowest bidder).

---

## Override-worthy this cycle

1. **iProov adds biometric human approval for high-risk AI-agent actions: the agent pauses, a named employee proves presence, and the approval is cryptographically bound to the action.** Account:. Angle: "Last week four vendors shipped 'Know Your Agent'. This week the question moved one step further: not just which human is behind the agent, but which human said yes to this specific payment. Delegation needs a receipt."
2. **Interac discloses an "AI-assisted" intrusion into back-office reporting tools used by Canadian financial institutions. Detected 2026-11-23 and disclosed 2026-12-05, with contact data of several thousand FI customers and staff exposed.** Account: company /. Angle: "The payment rails were fine. The reporting tools around them were not. Attackers with AI don't go for the vault; they go for the side door that holds the customer list."
3. **The EU amends the Digital Europe Programme to fund "an EU-wide age verification system" under the forthcoming KIDS Act, while CDT Europe objects to tying age assurance to the EUDI Wallet.** Account: company. Angle: "Brussels is funding one age check for the whole EU and asking member states to wait for it. The fight is no longer whether to verify age, but whether the wallet is the right place to do it."

---

## New findings

### Pillar 1: Banking & Payments

- **Interac discloses an AI-assisted breach of non-critical administrative reporting tools used by financial institutions** — Interac, which runs Canada's debit and e-Transfer network, detected the incident on 2026-11-23 and disclosed it on 2026-12-05. It says an unauthorised party used "AI-assisted methods" to reach "non-critical administrative reporting tools", and that Interac Debit, e-Transfer and Interac Verified were not affected. Interac says it contained the incident within 24 hours. Reported exposure covers basic contact information for fewer than 3,600 FI customers and fewer than 4,300 FI employees (some outlets total this as "nearly 8,000"). The disclosure came about two weeks after detection; one outlet reports the Globe and Mail said Interac brought its statement forward after the paper's inquiry. For an identity vendor, the takeaway is that AI-assisted attacks are reaching the back-office systems around payment rails, and the stolen contact data feeds the next round of bank-impersonation fraud.
  - Source: https://www.bnnbloomberg.ca/business/company-news/2026/12/07/interac-confirms-ai-assisted-data-security-incident/
  - Source: https://www.moneysense.ca/news/cyberattack-data-breach-interac/
  - Source: https://www.finextra.com/newsarticle/48865/canadas-interac-hit-by-ai-assisted-security-incident (2026-12-07; returned 403, not read)
  - Date: 2026-12-05 (disclosure) / 2026-12-07 (main coverage)
  - Drafting caution: The disclosure date falls just outside the window, but no prior delta has it. Some outlets say partial card numbers were exposed and others don't; Interac's own statement could not be fetched. Don't claim card data was exposed, and use Interac's wording ("non-critical administrative reporting tools"). Exposure counts differ by outlet.

### Pillar 2: Identity orchestration

- **iProov adds biometric approval for high-risk actions started by enterprise AI agents** — iProov's Workforce Solution Suite now pauses an agent-initiated action when company policy requires a human sign-off. It checks the approver's identity and physical presence with Genuine Presence, applies role-based permissions to decide who can approve, records who approved, and cryptographically links the approval to the action. The worked example is a supplier-invoice payment held for approval. CEO Andrew Bud calls it "a proof that an agent can't fake." It builds on iProov's recent human-authorisation service based on the Human Approval and Presence Specification (HAPS). Biometric Update cites Zapier (71% of enterprise respondents had AI agents in production in 2026, up from 40% in 2025) and a Deloitte survey of 3,235 leaders (21% report mature agentic-AI governance). This adds a step-up to the 2026-12-02 KYA launches: per-action human authorisation, not just identifying the agent's principal. That is an orchestration decision about when to require it, at what assurance level, and for which actions.
  - Source: https://www.biometricupdate.com/202612/iproov-adds-biometric-approval-for-high-risk-ai-agent-actions
  - Source: https://www.iproov.com/workforce-solution-suite (vendor product page)
  - Date: 2026-12-08
  - Drafting caution: This is a vendor launch. HAPS is described as an "open framework", but no specification was linked, so check its governance before calling it a standard. The Zapier and Deloitte figures are third-party surveys quoted by Biometric Update.

### Pillar 3: EUDI / eIDAS2

(no new material in its own right. The EU age-verification funding action and CDT Europe's objection to linking age assurance to the EUDI Wallet are under Pillar 11. ESSPASS and Regula EUDI were in the 2026-12-08 delta. EUDI wallet deadline 2026-12-24 is 15 days away.)

### Pillar 4: KYC / AML compliance

(no new material. No AMLA, FATF, FinCEN, FCA or national AML enforcement action found for 2026-12-07 → 12-09. The AMLA SDD roundtable output is still unpublished.)

### Pillar 5: Customer onboarding

- **Hong Kong targets a year-end launch for CorpID, a digital corporate identity for about 1.58M local companies** — In a submission to the Legislative Council, the Digital Policy Office says the Digital Corporate Identity (CorpID) Platform should launch by the end of 2026. Corporate digital certificates act as the electronic equivalent of company chops, issued by recognised certification authorities under the Electronic Transactions Ordinance. The first phase supports about 200 e-services, bureaux must enable CorpID within 18 months of launch, and all business-related government digital services are expected to support it by 2028. The platform includes centralised authorisation management (who may act for the company) and a document wallet built on DIDs and verifiable credentials. LegCo approved HK$300M (US$38M) in June 2024. Fees will be user-pays, with SME affordability in mind. This is a government-issued business identity with delegated authority built in. It is Asia's counterpart to the EU Business Wallet and LPID work and is relevant to KYB onboarding.
  - Source: https://www.biometricupdate.com/202612/hong-kong-targets-year-end-launch-for-corpid
  - Source: https://sb.corpid.gov.hk/?lang=en (official CorpID site)
  - Date: 2026-12-08
  - Drafting caution: The LegCo paper itself was not linked or fetched. Cite it as "according to a government submission to LegCo, reported by Biometric Update". The launch date is a target.

- **Bangladesh approves BRIDGE, a Tk9,193 crore (about Tk91.9bn) project to give 180M citizens a unified digital identity and wallet** — Bangladesh's ECNEC approved the five-year project (January 2027 to December 2031), to be implemented by the Bangladesh Computer Council under the ICT Division. Funding is Tk5,153.26 crore from the government and Tk4,039.75 crore from a proposed World Bank IDA loan. The card package (creation, personalisation, printing, biometric capture and distribution) takes Tk7,251.30 crore, 78.87% of the total. Citizen data will be stored domestically, with a second national data centre, a DR site and a 24-hour SOC. Low priority for European bank audiences. It is relevant as a large World Bank-backed national ID-plus-wallet build where nearly 79% of the budget still goes to physical cards.
  - Source: https://idtechwire.com/bangladesh-approves-tk9193-crore-project-to-give-every-citizen-a-digital-identity-and-wallet/
  - Source: https://tob.news/tk9193cr-digital-id-project-for-citizens-gets-ecnec-nod/ (Daily Times of Bangladesh, as linked; not fetched)
  - Date: 2026-12-08
  - Drafting caution: The World Bank loan is "proposed". Check that it isn't already approved before writing "World Bank-funded".

### Pillar 6: Identity verification (IDV)

- **Brazil's Twyn passes BixeLab Level 1 injection-attack detection testing (CEN/TS 18099:2024) on Android and iOS** — On Android (T4FastID SDK v1.0, tested 6–8 October), all 20 genuine transactions succeeded, and all 30 injection attacks were detected and rejected: 15 using OBS virtual camera on an emulator and 15 using VCam on a rooted device. On iOS (SDK v0.3.5, report issued 2026-11-30), device-integrity controls blocked all 20 attack transactions, and 28 of 30 genuine transactions succeeded, with 2 rejected for low-quality capture. BixeLab notes that the tested iOS build did not enforce certificate or public-key pinning, which it did observe on Android. Independent IAD testing against CEN/TS 18099 is becoming a procurement line item next to ISO 30107-3 PAD (iBeta) results. Twyn already holds iBeta Level 2 PAD. It is a LATAM IDV vendor publishing its IAD letters of conformance.
  - Source: https://www.biometricupdate.com/202612/twyn-completes-bixelab-level-1-injection-attack-testing-on-android-and-ios
  - Source: https://bixelab.com/wp-content/uploads/2026/12/LoC_26_BXL077_Injection_Android.pdf (primary, letter of conformance)
  - Source: https://bixelab.com/wp-content/uploads/2026/12/LoC_26_BXL077_Injection_iOS.pdf (primary, letter of conformance)
  - Date: 2026-12-08
  - Drafting caution: This is Level 1 ("Basic") with small sample sizes (20–30 transactions per test). Don't present it as proof of robustness against advanced injection. The letters of conformance were not fetched directly.

### Pillar 7: Fraud / Deepfakes

- **iDenfy: selfie-to-ID mismatch rate at hosting and proxy providers doubled during Black Week, 2.03% vs a 0.98% baseline** — In iDenfy's data, weekly facial mismatches at infrastructure providers rose from an average of 102 to 222 during Black Week (2026-11-23 to 11-29), while verification volume rose only 5%. Verifications with at least one fraud indicator rose from 6.95% to 9.49%, and suspicious document submissions from 3.93% to 5.08%. The dataset is 834,403 verifications from 7 September to 30 November, 10,960 of them at hosting and proxy providers during Black Week. Other industries saw a 9% rise in mismatch rates. Registrations spiked 52% on the Tuesday and 71% on the Sunday, more than on Black Friday (+11%) or Cyber Monday (+12%). CEO Domantas Ciulde notes that the data shows when suspicious activity happened, not why, and that some flags are cleared on manual review. Fraudsters are onboarding at proxy and hosting providers to get the infrastructure they need to attack banks, so KYC at infrastructure providers is upstream fraud prevention.
  - Source: https://www.biometricupdate.com/202612/idenfy-finds-selfie-to-id-mismatches-doubled-at-hosting-and-proxy-providers
  - Source: https://www.fbi.gov/investigate/cyber/alerts/2026/evading-residential-proxy-networks-protecting-your-devices-from-becoming-a-tool-for-criminals (FBI residential-proxy alert, context)
  - Date: 2026-12-08
  - Drafting caution: This is vendor data from iDenfy's own customer base, and no standalone report is linked. Mismatches are flags, not confirmed fraud.

- **Entrust 2027 Identity Fraud Report (published November 2026): deepfake attacks +165% YoY, one detected every 3 minutes in financial services** — Entrust's annual report (data: Sep 2025–Sep 2026) records a 165% year-on-year rise in deepfake attacks across its identity-verification platform, equal to one deepfake detected every three minutes during 2026. Financial services accounts for 94% of all deepfakes detected globally. Attacks on digital-first banks specifically rose 714% YoY. Account takeovers now account for 52% of banking fraud. Entrust CEO argues for continuous trust verification replacing one-time onboarding checks. Figures cover only Entrust platform traffic, not market-wide data.
  - Source: https://www.biometricupdate.com/202611/entrust-identity-fraud-is-moving-beyond-one-time-verification
  - Date: 2026-11 (published)
  - Drafting caution: Platform-specific figures. Do not present as market-wide. The 714% digital-first banks figure is striking but covers a narrow subset.

### Pillar 8: Mobile trust & app security

(no new material. No new banking-malware disclosure found for 2026-12-07 → 12-09. F6's ZloyRAT (Russian banking apps) was reported around 2026-12-04, outside the window, and is low relevance to EU and LATAM banks.)

### Pillar 9: Passwordless / split-key

- **FIDO Alliance launches Phone Number Possession Verification (PNPV) standard effort to replace SMS OTPs — 3 December 2026** — FIDO Alliance announced a new subgroup inside its FIDO2 Technical Working Group to build a carrier-backed cryptographic alternative to SMS one-time passwords. The design uses carrier attestations combined with zero-knowledge proofs so a service can confirm phone possession without storing the number unless required. Rationale: 83% of US adults who enable MFA use SMS OTP (Consumer Reports, cited by FIDO). CEO Andrew Shikiar: SMS codes are easily phished and intercepted yet remain the default for phone possession checks. Collaborators: W3C, Linux Foundation, mobile carriers. This is a standards-track start, not a shipping product; no deployment timeline given.
  - Source: https://www.businesswire.com/news/home/20261203334305/en/FIDO-Alliance-Launches-Effort-to-End-Industry-Reliance-on-Phishable-SMS-OTPs
  - Source: https://fidoalliance.org/fido-alliance-launches-effort-to-end-industry-reliance-on-phishable-sms-otps/
  - Source: https://thepaypers.com/fraud-and-fincrime/news/fido-alliance-launches-effort-to-replace-phishable-sms-otps
  - Date: 2026-12-03 (announcement; first analysis coverage 2026-12-07/08)
  - Drafting caution: Standards-track start only — no shipping timeline. 83% OTP figure is from Consumer Reports via FIDO; verify before treating as independent data.

- **authID announces Quantum Signature: post-quantum signatures (SLH-DSA, FIPS 205) with the signing key derived from the signer's face at signing time and then discarded** — authID says the private key is never stored on a device, in a vault or in the cloud. The product extends its PrivacyKey platform (April 2026) and will be available to enterprise customers and partners from January 2027. authID cites the NSA's 2026-12-02 advisory urging national security system owners to speed up PQC migration. CEO Thomas Szoke: "A signature only proves that a key was used. It does not prove who used it." Keyless, biometric-bound key derivation is one answer to stored-key risk. It sits close to split-key approaches and raises the same questions about template protection and revocation.
  - Source: https://www.globenewswire.com/news-release/2026/12/08/3417068/0/en/authid-introduces-post-quantum-pki-powered-by-the-human-face.html (authID release)
  - Source: https://idtechwire.com/authid-introduces-post-quantum-signature-product-that-derives-signing-keys-from-the-signers-face/
  - Date: 2026-12-08
  - Drafting caution: These are vendor claims and there is no independent evaluation. "Derived from the face" does not mean deterministic from a raw image. Don't describe the mechanism beyond what the release says. Not yet generally available.

### Pillar 10: ZKPs in practice

- **UIDAI launches Aadhaar Verifiable Credentials ID'athon 2.0 with a Rs 19 lakh prize pool** — The second edition invites startups, enterprises and developers to build on Aadhaar Verifiable Credentials through the Aadhaar app. It pushes past existing use cases (hotel check-in, age verification, gig-worker verification) toward sectors with low VC adoption, and explicitly encourages agentic-AI use of Aadhaar-based verification. Prizes: Rs 5 lakh for the winner, Rs 3 lakh for each of three first runners-up and Rs 1 lakh for each of five second runners-up. The world's largest ID system is now actively seeding a relying-party ecosystem for selective-disclosure credentials, and it names AI agents as presenters.
  - Source: https://tennews.in/aadhaar-idathon-2-0-uidai-rolls-out-innovation-challenge-with-rs-19-lakh-prize-pool (IANS wire)
  - Date: 2026-12-08
  - Drafting caution: The only source is an IANS wire copy, and there is no UIDAI or PIB release link. Check uidai.gov.in or pib.gov.in before citing the prize details. Aadhaar encryption was in the 2026-12-07 delta in a different context.

### Pillar 11: Age assurance & privacy attributes

- **EU amends the Digital Europe Programme 2025–2027 to add "a new action on an EU-wide age verification system" aligned with the forthcoming KIDS Act; CDT Europe objects to linking it to the EUDI Wallet** — The amendment funds a single EU age-verification system, in line with the Keeping Internet Digital Spaces Accountable and Trustworthy (KIDS) Act. Biometric Update reports that the Commission has asked member states to pause national social-media age-check rules until the KIDS Act sets a unified approach. In its consultation response, CDT Europe objects to tying age assurance to the EUDI Wallet and the EU Age Verification Scheme. It argues that ZKPs are not a complete privacy solution and that requiring age assurance to be "reliable, secure, robust, non-intrusive, privacy-preserving and non-discriminatory" all at once is not attainable. This is the policy fight over whether the EUDI Wallet becomes the default age-attribute carrier.
  - Source: https://digital-strategy.ec.europa.eu/en/news/digital-europe-programme-amended-support-deployment-innovative-digital-capacities-across-eu (Commission, primary; not fetched)
  - Source: https://cdt.org/insights/cdt-europes-submission-to-european-commission-consultation-on-the-draft-keeping-internet-digital-spaces-accountable-and-trustworthy-regulation-kids-act/ (CDT Europe; not fetched)
  - Source: https://www.biometricupdate.com/202612/push-for-eu-wide-age-verification-policy-continues-but-so-do-objections
  - Date: 2026-12-07
  - Drafting caution: The Commission page's own publication date was not confirmed. The Biometric Update piece is partly opinion that pushes back on CDT, so keep reporting and commentary separate. Check the KIDS Act's current status (it is a draft regulation under consultation).

- **Reddit applies default teen protections based on an age-prediction model, with Persona for verification and k-ID from 2027** — Reddit now restricts accounts it knows or has "good reason to believe" belong to under-18s: limits on chat, public profiles and followers, mandatory Safe Search, and in some regions including the US, notification quiet hours from midnight to 6 a.m. The model starts from account age and email, then looks at posts, comments and subscriptions if needed. Users who dispute the result go to Persona for verification, and a k-ID partnership starts in 2027. k-ID says it powers age-appropriate experiences for more than 50M users and that OpenAge AgeKeys have been used more than 5M times. Reddit is one of the platforms the UK expects to be in scope of the 2027-05-26 under-16 ban (2026-12-08 delta). Its answer is inference first and document checks only on appeal.
  - Source: https://www.biometricupdate.com/202612/reddit-rolls-out-default-protections-for-users-it-identifies-as-teens
  - Date: 2026-12-08
  - Drafting caution: Biometric Update does not link Reddit's own announcement. Check Reddit's newsroom before quoting the feature list. The k-ID figures are k-ID's own.

- **Incode and Vyanams Strategies publish a free Age Assurance Procurement Framework** — It has nine stages with RFP worksheets, a scoring rubric and a vendor question bank. It covers self-declaration, estimation, verification, inference, reusable tokens and digital wallets, and scores vendors on privacy, accuracy, integrity, integration and equity. It references Australia's AATT, the DSA, Ofcom's highly-effective age-assurance guidance, NIST FRTE/FATE, ISO/IEC 27566 and IEEE 2089.1. Buyers are formalising age-assurance procurement, and reusable tokens and wallets are now standard RFP options.
  - Source: https://www.biometricupdate.com/202612/incode-and-vyanams-strategies-publish-age-assurance-procurement-guide
  - Source: https://incode.com/reports-guides/age-assurance-procurement-framework/ (vendor; not fetched)
  - Date: 2026-12-08
  - Drafting caution: This is a vendor-authored framework (Incode is a competitor in IDV). Low priority. Useful as context, not as a headline.

---

## Backlog (outside window, not in prior deltas)

- **Malaysia's Finance Ministry says MyDigital ID is being integrated into the financial sector in phases, as an extra eKYC check subject to testing and risk assessment, and compulsory use is "not in consideration just yet" (2026-12-04).** The Phase 2 sandbox has involved 18 banks since January 2026. https://www.businesstoday.com.my/2026/12/04/govt-integrates-mydigitalid-into-financial-sector-to-curb-identity-fraud/; https://www.nst.com.my/amp/news/nation/2026/12/1592316/govt-integrating-mydigital-id-financial-sector-phases-%E2%80%93-mof (Related: the Malaysia Cybercrimes Bill was in the 2026-12-08 delta.)

---

## Watch items (next 7–30 days)

- **2026-12-09 (today):** Future Identity Festival / FTT Fintech Festival, Austin, final day.
- **2026-12-10:** DHS S&T "Human Digital Twins Verification" SBIR opens. UK passport bidder briefing. Peru–US BITMAP pilot starts. Next Home Office LFR deployment in Manchester.
- **2026-12-14 (indicative):** PSD3/PSR plenary vote (14–17 Dec Strasbourg session; amendment deadline passed 2026-12-08).
- **2026-12-15:** Paraná's defence due in the ANPD school-biometrics case. Kenya IEBC tender petition mention (Laxton challenge to the Miru award).
- **Mid-December:** Germany i-Kfz digital driving licence go-live. FATF–GAFILAT Mexico evaluation (unconfirmed 12-17).
- **2026-12-17:** Florida ID.me mandate for SNAP/TANF/Medicaid begins.
- **2026-12-19:** US State Department CLOUD Act deadline for diplomats.
- **2026-12-20:** NIST SP 1800-42 (mDL) comment deadline.
- **2026-12-21:** Fórum Pix fraud-criteria checkpoint with the BCB.
- **2026-12-24:** EUDI wallet availability deadline (15 days). FCA CP26/38 feedback due. Poland mObywatel EUDI pilot expected.
- **End of 2026:** Hong Kong CorpID launch target.
- **2027-01-02:** Germany d-you EUDI wallet expected launch.
- **2027-01-05:** IDV firms' responses due to the US congressional letters.
- **January 2027:** authID Quantum Signature availability.
- **2027-04-29 / 05-07 / 05-26:** UK under-16 ban: self-referral deadline / Ofcom list / ban in force.
- **Pending/overdue:** AMLA SDD roundtable output; Czech Valetka signing; ESSPASS Council press release; Interac regulator follow-up (OPC/OSFI).

---

## Summary

- **Findings by pillar:** Banking 1 | Orchestration 1 | EUDI 0 | KYC/AML 0 | Onboarding 2 | IDV 1 | Fraud 2 | Mobile trust 0 | Passwordless 2 | ZKP 1 | Age assurance 3 | **Total: 13 across 8 pillars** *(+2 from second researcher pass: Entrust deepfake report P7; FIDO PNPV P9)*
- **Override-worthy:** iProov per-action biometric approval for AI agents (Orchestration); Interac AI-assisted back-office breach (Banking); EU funds EU-wide age verification under the KIDS Act, with CDT objecting to the EUDI link (Age assurance)
- **Delta path:** `research/2026-12-09-cycle-delta.md`
- **Worker status:** `ditto-slack-bot.dittobot.workers.dev` was unreachable in this session (HTTP 403 — host blocked by egress proxy). Delta is on GitHub main branch; mirror workflow will push to public research repo. Worker write should be retried in the next session.
