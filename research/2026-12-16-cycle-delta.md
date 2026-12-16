# Cycle Delta — 2026-12-16

Window: 2026-12-14 → 2026-12-16 (last 48 hours, Wednesday run)

## Provenance notes

- The worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. The brand brief, pillar guides and baseline could not be fetched. Deduplication was done against the GitHub copies of the Oct–Dec 2026 deltas (latest: 2026-12-15).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-16-cycle-delta.md`
- About 20 web searches across the pillars, a full read of the ID Tech digest for 2026-12-15 and the Biometric Update news index, and article-level reads of each finding. The ID Tech digest for 2026-12-16 returned 404, and nothing dated 2026-12-16 had been indexed at run time.
- **Run-overs:** UIDAI's circular (dated 2026-12-09) and NIST's morph-detection results (published 2026-12-09) were first reported on 2026-12-14 → 12-15 and are in no prior delta. The 12-07 delta covered only the *reported* MeitY push on Aadhaar encryption, not this circular. Both items carry their own dates.
- **Checked, not counted:** PSD3/PSR plenary second-reading outcome (14–17 Dec session): not confirmed on europarl.europa.eu at run time. There was no AMLA, FATF, FinCEN or FCA enforcement action, and no new banking-malware disclosure in the window. The UK's 2027-05-26 under-16 date and Entersekt's adaptive authentication were already covered (12-08 and 12-11 deltas). SecuGen's Unity 20 FIDO2 fingerprint key launched commercially (Biometric Update, 2026-12-15), but its FIDO certification was logged in October and the launch is low-signal. IDENTOS/2Keys, the Ukraine Diia EUDI beta and TSA CMAP were already in the 12-15 delta.

---

## Override-worthy this cycle

1. **TeleSign's co-founders launch FaceSign with $3.7M to verify the human intent behind AI-agent requests. On the same day, Prava ships Mastercard Agent Pay with Verifiable Intent, letting users set per-merchant, amount, frequency and duration rules (2026-12-15).** Account:. Angle: "The agent-identity stack is splitting into layers. Agent credentials say what is calling, payment networks say what was authorised, and a new layer is trying to prove a live human actually meant it. Three different vendors, and no one owns the binding between them. That binding is the orchestration problem."
2. **Ingenico and France's ANTS will pilot EUDI-wallet age verification at a Paris tabac from the end of 2026, for about three months. France Identité has 4M+ users (reported 2026-12-15).** Account: company /. Angle: "Nine days before the wallet deadline, the first real relying party is not a bank. It's a tobacconist with a payment terminal. Over-18 at the counter is the use case that proves selective disclosure works in the physical world."
3. **UIDAI orders every Aadhaar Authentication Service Agency to move to ML-KEM post-quantum key establishment over TLS 1.3 by 2027-01-15 (Circular 12 of 2026).** Account:. Angle: "The world's largest ID system just gave its verifiers five weeks to go post-quantum on the wire. Estonia is asking Brussels whether P-256 holds for the EUDI wallet. India decided."

---

## New findings

### Pillar 1: Banking & Payments

(no new material. The PSD3/PSR plenary vote was indicatively listed for the 14–17 Dec Strasbourg session, but the outcome was not confirmed at run time. Carry to watch items.)

### Pillar 2: Identity orchestration

- **FaceSign launches commercially with $3.7M seed to verify "human intent" behind authentication and AI-agent requests** — Investors are FGV Capital, Collide Capital, Dreamit Ventures and Tenon Ventures. The founders are David Gonen, Luke Abrams (CEO) and Darren Berkovitz, and Gonen, Berkovitz and CPO Stacy Stubblefield co-founded TeleSign. "Speak" is a 15–30-second AI-avatar conversation, available via API and in production at one bank. "Nod" is per-request approval of agent actions, in preview. The company claims talks with more than 70 companies and lists partners including Silverfort, Trusona and Arkose Labs (Agent Trust Manager). Biometric data is retained for at most 24 months after the last interaction. This is a new layer in the agent stack: not "is this agent legitimate?" but "did a live, verified human mean this specific request?"
  - Source: https://www.biometricupdate.com/202612/facesign-raises-3-7m-to-address-the-human-intent-gap-in-authentication
  - Source: https://idtechwire.com/facesign-raises-3-7m-for-live-video-verification-behind-ai-agents/
  - Date: 2026-12-15
  - Drafting caution: The 70-company pipeline and the bank production claim are company statements. The bank is not named.

- **Prava integrates Mastercard Agent Pay and the Verifiable Intent framework for US merchants** — Prava (San Francisco) offers it via API and SDK. It is live in the US subject to issuer participation and network availability, and Asia Pacific is next. Users approve a single purchase with one tap, or set standing rules that limit merchant, amount, frequency and duration. Quotes come from Prava CEO Sushant Pandey and Mastercard's Seema Chibber (EVP Core Products, North America). A standing mandate with scoped limits is a delegation credential. Combined with Emirates NBD's per-agent limits (12-15 delta), consumer-side agent authorisation is converging on "mandates with ceilings".
  - Source: https://idtechwire.com/prava-integrates-mastercard-agent-pay-and-verifiable-intent-for-ai-commerce/
  - Source: https://www.jsonline.com/press-release/story/279911/prava-integrates-mastercard-agent-pay-and-verifiable-intent-to-enable-trusted-user-authorized-payments-with-ai-agents/ (EIN Presswire release)
  - Date: 2026-12-15
  - Drafting note: Mastercard Agent Pay and Verifiable Intent themselves appear in Oct 2026 deltas (10-02 onward). Only Prava's integration and its rule controls are new.

### Pillar 3: EUDI / eIDAS2

- **Ingenico pilots EUDI-wallet age verification at a Paris tobacconist with ANTS / France Identité** — Ingenico's head of innovation, Arnaud Dubreuil, told mind.eu.com (interview, via Biometric Update) that the proof of concept starts by the end of 2026 and runs about three months. It is built with ANTS, which runs France Identité (more than 4M users). Ingenico is separately planning a palm-vein payment pilot in an Italian supermarket after finding that "European users found facial recognition too intrusive". This is the first named in-person, point-of-sale relying-party pilot for a wallet attribute in France, timed to the 2026-12-24 availability deadline, and it runs on a payment terminal that is already on the counter.
  - Source: https://www.biometricupdate.com/202612/ingenico-pilots-eudi-wallet-age-verification-in-france-palm-vein-payments-in-italy
  - Date: 2026-12-15
  - Drafting caution: The only source is an interview. There is no Ingenico or ANTS release. Don't name the shop or claim it is live until the pilot starts.

### Pillar 4: KYC / AML compliance

- **Infinite routes its B2B stablecoin onboarding (180+ countries) through Socure RiskOS, with AI agents handling complex reviews** — A single RiskOS call pulls KYB data from Middesk, Kyckr and Baselayer, plus identity, fraud and sanctions checks. The workflow is automated rules, then AI-agent review of complex cases, then approve, escalate or request more information. Quotes come from Infinite CEO Nikhil Srinivasan and Socure's Steve Goldstein (Head of Blockchain, Crypto and Digital Payments). It is a concrete example of the orchestration model applied to stablecoin KYB, ahead of GENIUS Act and MiCA-era AML expectations.
  - Source: https://www.prnewswire.com/news-releases/infinite-integrates-socure-riskos-to-enhance-identity-verification-and-risk-decisioning-for-stablecoin-payments-302967301.html
  - Source: https://idtechwire.com/infinite-integrates-socure-riskos-for-automated-stablecoin-compliance/
  - Date: 2026-12-15
  - Drafting caution: This is a vendor integration announcement with no volumes or outcomes. Use it as an example, not as evidence.

### Pillar 5: Customer onboarding

- **Maldives parliament passes the Digital Identity Bill and the Maldives 2.0 Digital Transformation Bill (64 votes each) and a Personal Data Protection Bill (64–13)** — The People's Majlis passed the bills on Monday 2026-12-14. Committee amendments extend digital ID to foreign residents, not just citizens, and create a Digital Identity Technical Advisory Committee. The transformation bill creates a Maldives Digital Service under the Ministry of Homeland Security and Technology. Opposition amendments were defeated. The bills take effect on presidential ratification. The package targets full digitisation of state systems by 2027.
  - Source: https://idtechwire.com/maldives-parliament-passes-digital-identity-and-digital-transformation-bills/
  - Source: https://www.biometricupdate.com/202612/maldives-passes-digital-id-bill-with-stronger-biometric-data-safeguards
  - Source: https://maldivesinsight.com/majlis-passes-digital-transformation-and-identity-bills/ (as cited; not fetched)
  - Date: 2026-12-14 (vote) / 2026-12-15 (reported)
  - Drafting caution: Low priority for Ditto's markets. Not yet law until ratified.

### Pillar 6: Identity verification (IDV)

- **UIDAI orders all Aadhaar Authentication Service Agencies to adopt ML-KEM post-quantum key establishment by 2027-01-15** — Circular 12 of 2026 was issued under Section 23A of the Aadhaar Act and dated 2026-12-09 (posted 2026-12-10, reported 2026-12-14 → 12-15). It requires "ML-KEM-based (hybrid, as applicable) key establishment over TLS 1.3" (FIPS 203), IPsec VPN tunnels over existing MPLS links, a review of every TLS termination point, a named technical nodal officer, and a readiness plan within seven days. It does not cover digital signatures, certificates or stored data, and Aadhaar holders need do nothing. This is the first large national ID system to put a hard post-quantum date on its verifier network. It contrasts with the open question Estonia raised about P-256 for the EUDI wallet (12-09 delta).
  - Source: https://www.biometricupdate.com/202612/uidai-orders-post-quantum-cryptography-upgrade-for-aadhaar-authentication-infrastructure
  - Source: https://idtechwire.com/uidai-sets-january-15-deadline-for-post-quantum-aadhaar-encryption/
  - Date: 2026-12-09 (circular) / 2026-12-15 (reported)
  - Drafting caution: No UIDAI document link was found. Check the circular on uidai.gov.in (authentication documents page) before quoting it. Sources disagree on whether it was issued on 12-09 or posted on 12-10. Scope is transport only, so don't call it a "post-quantum Aadhaar".

- **Innovatrics ranks first on single-image morph detection in NIST FATE MORPH (Manual 39.6% and Lincoln 44.4% miss rates)** — The algorithm innovatrics_000 was submitted on 2026-12-05 and published by NIST on 2026-12-09. Innovatrics says it leads 12 other organisations on average across four main datasets, ranking first on Manual and Lincoln and second on Print+Scanned (14.5%) and DST (26.9%), all at a 0.3% false-alarm rate. On automated morph sets the miss rate is 0.1%. Morphed photos are a document-issuance attack: one passport photo matches two people. Even the best single-image detector misses 40%+ of manual morphs, which argues for checking the chip and comparing against the issuing source rather than trusting the photo.
  - Source: https://face.nist.gov/fate/reportcards/morph/innovatrics_000_1.html (NIST report card)
  - Source: https://pages.nist.gov/frvt/html/frvt_morph.html (NIST FATE MORPH)
  - Source: https://idtechwire.com/innovatrics-tops-single-image-scores-in-nist-morph-detection-evaluation/
  - Date: 2026-12-09 (NIST) / 2026-12-14 (reported)
  - Drafting caution: The "beats 12 organisations on average" framing is Innovatrics'. Cite the NIST report-card numbers directly. Innovatrics appeared in the 12-10 delta (Satispay liveness), which is a different topic.

### Pillar 7: Fraud / Deepfakes

- **Shufti launches likeness detection that scans content libraries and live streams for enrolled creators' faces and checks whether the uploader is authorised** — The tool uses 1:N matching against more than 10M facial profiles and seven forensic checks for face swaps and synthetic generation, without relying on watermarks. It also checks whether the uploader's verified identity and account are authorised for that creator, and can run in the customer's cloud. The context: YouTube extended likeness detection to signed-in adults, TikTok uses Jumio, and Denmark passed a digital-replica amendment to its Copyright Act. Deepfake defence is moving from "is this face real?" to "is this person allowed to publish this face?", which is an authorisation question tied to verified identity.
  - Source: https://www.biometricupdate.com/202612/shufti-brings-biometric-likeness-detection-to-social-media-and-streaming-platforms
  - Date: 2026-12-15
  - Drafting caution: There is no Shufti release link, and the 10M-profile figure is the vendor's. This is media and creator use, not bank fraud. Shufti's KYA launch was in October deltas, and this product is separate.

### Pillar 8: Mobile trust & app security

(no new material. No new banking-malware disclosure found for 2026-12-14 → 12-16. Bazuka was logged on 12-14 with its date unconfirmed. Apple's iOS 27.3 face unlock on the foldable iPhone cannot authorise payments (ID Tech, 2026-12-15). It was noted but not counted.)

### Pillar 9: Passwordless / split-key

(no new material. SecuGen Unity 20 launch noted under "Checked, not counted". No FIDO Alliance publication or regulator OTP-sunset announcement in window.)

### Pillar 10: ZKPs in practice

- **Oracle Labs open-sources two crypto-agile verifiable-credential prototypes (Apache 2.0): Verifiable Credential Abstraction (VCA) and Composable Committed Components (CCC)** — The researchers are Harold Carr and Mark Moir, with Oracle's blockchain and digital-assets team. VCA lets an application switch between AnonCreds v2 cryptography and Dock Network crypto by configuration, and removes the need for revocation "tails" files. The release is framed around NSA, CISA and ONCD post-quantum migration guidance. Crypto-agility in the credential layer means ZK/selective-disclosure schemes can be swapped as post-quantum options mature, without re-issuing the whole stack. That is the same pressure as the UIDAI item, from the credential side.
  - Source: https://blogs.oracle.com/blockchain/two-open-source-projects-from-oracle-for-crypto-agile-verifiable-credentials (Oracle blog, as cited)
  - Source: https://idtechwire.com/oracle-open-sources-two-tools-for-crypto-agile-verifiable-credentials/
  - Date: 2026-12-15
  - Drafting caution: These are prototypes, not products. The GitHub URL was not given in the article. Get it from the Oracle blog before linking.

### Pillar 11: Age assurance & privacy attributes

(no new material beyond the Ingenico/ANTS wallet age-check pilot logged under Pillar 3. The UK 2027-05-26 under-16 restrictions analysis (Biometric Update, 2026-12-15) restates the 12-08 delta.)

---

## Backlog (outside window or unverified, not in prior deltas)

- **Socure survey on agent traffic (via Biometric Update analysis, 2026-12-15):** 252 respondents, 216 at firms receiving agent traffic. 75% let at least some agents through, and 76% cannot fully distinguish agent traffic from bots and humans. The report's publication date and URL are unconfirmed (the link goes to a company page). Strong stat if verified. https://www.biometricupdate.com/202612/ai-agent-identity-and-authorization-emerge-as-priorities-for-digital-commerce-in-2027
- **J.P. Morgan Payments: AI agents in banking principles ("autonomy is a permission, not a destination").** Date unconfirmed. https://www.jpmorgan.com/payments/newsroom/ai-agents-banking-principles
- **Xage Security raises $65M (led by GI Partners; $155M total).** Date and release unconfirmed. Mentioned in the same Biometric Update analysis.
- **ECOWAS leaders confirm biometric ID for regional travel from January 2027 (Biometric Update, 2026-12-15).** The 2027 deadline was noted (outside window) in the 11-16 delta, and the summit confirmation is new. Low priority. https://www.biometricupdate.com/202612/ecowas-leaders-confirm-biometric-id-for-regional-travel-from-january-2027

---

## Watch items (next 7–30 days)

- **2026-12-16 → 12-17:** PSD3/PSR plenary second-reading vote outcome (Strasbourg session). Confirm on europarl.europa.eu.
- **2026-12-16:** GOV.UK One Login delivery-partner supplier webinar.
- **2026-12-17:** Florida ID.me mandate for SNAP/TANF/Medicaid begins. Hearing on Google's challenge to California AB 1709.
- **Mid-December:** Germany i-Kfz digital driving licence go-live.
- **2026-12-19:** US State Department CLOUD Act deadline for diplomats.
- **2026-12-20:** NIST SP 1800-42 (mDL) comment deadline.
- **2026-12-21:** Fórum Pix fraud-criteria checkpoint with the BCB.
- **2026-12-23:** AMLA supervisory-colleges RTS written comments due.
- **2026-12-24:** EUDI wallet availability deadline (8 days). FCA CP26/38 comments due. Poland mObywatel EUDI pilot expected.
- **End of 2026:** Ingenico/ANTS tabac age-verification pilot start.
- **2027-01-01:** India SIM binding for new messaging accounts. California Digital Age Assurance Act. TSA CMAP airline fee.
- **2027-01-02:** Germany d-you EUDI wallet expected launch.
- **2027-01-05:** IDV firms' responses due to the US congressional letters.
- **2027-01-09:** FinCEN MEXC Global order effective date (extended).
- **2027-01-15:** UIDAI post-quantum (ML-KEM) deadline for Aadhaar ASAs.
- **Pending:** Buenos Aires betting law signature. Formal adoption of the Business Wallets text. Maldives presidential ratification of the digital ID bills.

---

## Summary

- **Findings by pillar:** Banking 0 | Orchestration 2 | EUDI 1 | KYC/AML 1 | Onboarding 1 | IDV 2 | Fraud 1 | Mobile trust 0 | Passwordless 0 | ZKP 1 | Age assurance 0 | **Total: 9 across 7 pillars**
- **Override-worthy:** FaceSign + Prava/Mastercard (the human-intent layer for agents); Ingenico/ANTS EUDI age check at a Paris tabac; UIDAI post-quantum deadline
- **Delta path:** `research/2026-12-16-cycle-delta.md`
