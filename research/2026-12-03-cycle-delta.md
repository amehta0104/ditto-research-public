# Cycle Delta — 2026-12-03

Window: 2026-12-01 → 2026-12-03 (last 48 hours, Thursday run)

## Provenance notes

- Worker (`ditto-slack-bot.dittobot.workers.dev`) blocked by egress proxy policy — consistent with all runs since 2026-10-22. Brand brief, pillar guides and baseline not fetched. Deduplication performed against local GitHub copies of prior deltas (latest: 2026-12-02).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-03-cycle-delta.md`
- ~20 web searches across all pillars. The 2026-12-02 delta noted "nothing dated 2026-12-02 had been indexed at run time," so the core window for new findings is Dec 2–3. Dec 3 ID Tech Digest not yet indexed at run time.
- Dates were checked at source where possible. Items announced before 2026-12-01 but reported in the window are in the backlog and are not counted.
- **Watch-item follow-ups this run:**
  - Czech eDoklady (cyberattack Nov 29): Czech news site ceskenoviny.cz carries a headline "Systém potřebný pro fungování eDokladů je dostupný" ("The system needed for eDoklady is available") but date could not be confirmed as Dec 2–3. Keep watching; watch for DIA attribution statement.
  - Czech Valetka concession signing (overdue since Nov 30): Still no confirmation.
  - AMLA SDD roundtables (concluded Dec 2): No published output found. Formal public consultation on draft SDD Guidelines expected to follow.
  - PSD3/PSR Official Journal: Still pending. December 2026 expected per prior reporting; nothing indexed as of this run.
  - TRUSTECH Paris (Dec 1–3): Event underway/concluding today. Sovereign identity and EUDI wallet interoperability on the agenda; no specific product announcements indexed yet.
  - FIDO Seoul Seminar (Dec 1): Confirmed held; no post-event announcements indexed.

---

## Override-worthy this cycle

1. **Sparkassen and Google launch wallet-based age verification for savings-bank customers across Germany — a bank's existing KYC becomes a reusable, privacy-preserving ZK credential.** Account: / company. Angle: "The bank already knows you're over 18. Now it can say so without saying who you are. One shop accepts it so far."

2. **National Bank of Belgium: value of fraudulent payments rose 35% to €369M in 2025; instant transfers are 9% of SEPA volume but 51% of fraudulent value; payer manipulation drove about 70% of transfer losses.** Account: / company. Angle: "Instant transfers: 9% of SEPA transfer value, 51% of the fraudulent value. Strong authentication doesn't help when the real customer is the one being manipulated."

---

## New findings

### Pillar 1: Banking & Payments

- **National Bank of Belgium: value of fraudulent payments rose 35% to €369M in 2025** — Belgian-based payment service providers reported about 586,400 fraudulent transactions (volume +8%). Fraudulent credit transfers reached €307M (up from about €216M in 2024), more than 83% of total value. Payer manipulation — which the NBB says includes phishing, identity theft, investment scams and invoice fraud — made up about 70% of fraudulent electronic transfer value and rose from about €153M to €207M. Instant transfers were about 9% of SEPA transfer value but 51% of fraudulent transfer value. For an identity vendor, the problem is shifting from stolen credentials to a genuine customer acting under deception.
  - Source: https://www.nbb.be/en/news/payment-fraud-value-fraudulent-transactions-rises-35-2025 (primary)
  - Date: 2026-12-02
  - Drafting caution: All figures are for calendar 2025. The NBB says they are subject to revision and do not equal final customer losses. Don't write "Belgians lost €369M". The 70% applies to electronic transfer value, not to all fraud.

### Pillar 2: Identity orchestration

(no new material. Okta's Q3 FY2027 results, reported 2026-12-02, were checked and not counted: financial results with no new identity product or orchestration news.)

### Pillar 3: EUDI / eIDAS2

- **Council and Parliament negotiators reach a provisional deal on an EU digital travel app** — Travellers to or from the Schengen area could create a digital travel credential from passport data and submit it before the trip. The app is optional and free; eu-LISA will build it; the physical passport is still required at external borders. Non-EU travellers could use the credentials for visa and ETIAS applications. There is no launch date yet, and both institutions must still endorse the deal. It is a second EU-level credential app arriving alongside the EUDI Wallet.
  - Source: https://idtechwire.com/eu-reaches-deal-on-digital-travel-app-that-lets-travelers-submit-passport-data-before-a-trip/
  - Source: https://www.consilium.europa.eu/en/press/press-releases/2026/12/01/eu-agrees-on-digital-travel-system-to-make-travel-easier-and-enhance-security-at-borders/ (Council release, as linked; returned 403, not read)
  - Date: 2026-12-01 (Council release, from its URL) / 2026-12-02 (ID Tech)
  - Drafting caution: The ID Tech article does not mention the EUDI Wallet. The link between the two is our framing. Read the Council release and the regulation text before claiming they will or won't interoperate.

### Pillar 4: KYC / AML compliance

(no new material verified. Bloomberg reported on 2026-12-02 on scrutiny of UBS's US bank charter; the article returned 403 and the underlying $125M FinCEN penalty dates from 2026-08-03, so it was not counted. See Backlog.)

### Pillar 5: Customer onboarding

- **Brazil's Senate Constitution and Justice Committee (CCJ) approves biometric birth registry bill in its second round vote** — The CCJ voted on 2026-12-02 in a second-round (supplementary) vote on PL 1.447/2026, requiring all hospitals and maternities to collect the mother's fingerprint and the newborn's footprint at birth and link them to the birth declaration. Aimed at preventing baby switching, irregular adoption and child trafficking. The CAS approved it on 2026-06-10 and the CCJ in first round on 2026-08-12; the Dec 2 vote clears the CCJ stage and sends it to a full Senate floor vote. Rio de Janeiro state reportedly already requires this practice. The digital record ties into Brazil's civil identification infrastructure. For identity vendors, it represents Brazil taking biometric capture to Day 0 of a citizen's identity record.
  - Source: https://idtechwire.com/id-tech-digest-december-2-2026/ (ID Tech Digest Dec 2)
  - Source: https://www12.senado.leg.br/noticias/materias/2026/08/12/ccj-aprova-biometria-de-mae-e-bebe-em-maternidades (CCJ first-round primary source, Aug 12)
  - Date: 2026-12-02 (CCJ second round)
  - Drafting caution: Bill is not yet law — it still needs a full Senate floor vote and House review. Do not describe it as enacted.

- **Philippines extends digital National ID PPP competitive challenge bid deadline from January 11 to February 11, 2027** — The PSA's bidding committee granted a one-month extension for the ₱2.48B (~$43M) build-transfer-operate PPP upgrading the Philippine Identification System back-end. The ICC-CC cleared the project in September 2026. The 20-year concession extension suggests either low early interest or complexity in bidding.
  - Source: https://idtechwire.com/id-tech-digest-december-2-2026/ (ID Tech Digest Dec 2)
  - Date: 2026-12-02 (extension announced)
  - Drafting caution: Check procurement.psa.gov.ph (Bid Bulletin No. 6) before quoting the Feb 11 date.

### Pillar 6: Identity verification (IDV)

- **Chile commits to formal implementation of the US BITMAP biometric migration-alert program under three border and customs agreements signed Dec 1** — The original BITMAP letter of intent was signed in July 2025; a pilot phase was extended to April 2026. The December agreements move BITMAP from an LoI to a binding implementation track, covering biometric ID equipment, forensic training and cross-border criminal tracking. Chile's January 2027 Visa Waiver eligibility review is a secondary driver.
  - Source: https://idtechwire.com/id-tech-digest-december-2-2026/ (ID Tech Digest Dec 2)
  - Date: 2026-12-01 (agreements signed) / 2026-12-02 (reported)
  - Drafting caution: No DHS or Chilean government press release confirmed the Dec 1 signing or the "three agreements" framing. Verify against dhs.gov or gob.cl before citing.

(no other new IDV material. RealSenseID's Dec 2 spin-off with up to $19M led by dormakaba is mainly physical access control; not counted. The UK passport tender was covered in the 2026-12-02 delta.)

### Pillar 7: Fraud / Deepfakes

- **Visa's Fall 2026 threats report: third-party incidents up 62% globally as criminals use AI to scale existing fraud** — The report covers January to June 2026. Visa says its Scam Disruption work identified more than US$1.4B in potential fraud. In a separate survey of 1,040 Canadian adults, 48% met at least one of six AI-enabled scam types in the past year, and 15% of Gen Z lost money to one, against 7% of all adults. Supplier compromise widens the identity problem beyond the bank's own login.
  - Source: https://finance.yahoo.com/technology/ai/articles/visa-report-ai-enabled-fraud-130000824.html (Visa Canada release via GlobeNewswire)
  - Date: 2026-12-01 (Canadian release)
  - Drafting caution: This is Visa's own data. The release calls the global report "recently released" without a date, and the report itself was not read. The survey is Canada only.

### Pillar 8: Mobile trust & app security

- **CloudSEK documents an Android trojan that steals OTPs and redirects bank verification calls from Indian bank customers** — Fake card-service apps copy the SMS inbox and new messages, including OTPs, to attacker-run Firebase databases. On command the malware dials a call-forwarding code, so the attacker can answer the bank's verification call. CloudSEK lists 11 Firebase databases and 6 GitHub accounts. The builds date from 2026-11-05 to 2026-11-13 and were still being updated on 2026-11-23. One infected phone defeats both the SMS code and the bank's call-back.
  - Source: https://www.cloudsek.com/blog/fake-card-service-android-apps-target-indian-bank-customers (primary research)
  - Date: 2026-12-03
  - Drafting caution: Bank names are redacted and no victim count was found. This is separate from CloudSEK's Flying Eagle report (2026-11-27 delta).

### Pillar 9: Passwordless / split-key

- **UK NCSC keeps its post-quantum migration advice unchanged after Anthropic's lattice research** — Anthropic published a theoretical quantum attack on certain module-lattice problems related to ML-KEM and ML-DSA. The NCSC says the research "does not represent a threat" to either standard. The Cryptography Incident Review Group (statement dated 2026-11-30) says the attack "falls far short of compromising the current NIST standards" and recommends continuing the transition with hybrids and agile designs. For authentication and credential-signing vendors, the practical lesson is crypto-agility.
  - Source: https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research (primary)
  - Source: https://cirg.org/statements/1/ (primary)
  - Source: https://www.biometricupdate.com/202612/anthropics-findings-leave-digital-identitys-post-quantum-transition-on-track
  - Date: 2026-12-01 (NCSC, modified 2026-12-03) / 2026-12-02 (Biometric Update)
  - Drafting caution: Don't write "post-quantum crypto broken". The papers were not read. Disclosure: this delta was prepared with an Anthropic model, so rely on the NCSC and CIRG wording. Make no claim about Ditto's own cryptography without checking internally.

### Pillar 10: ZKPs in practice

(no separate finding. The Sparkassen/Google launch under Pillar 11 is the ZKP item this cycle and is counted once.)

### Pillar 11: Age assurance & privacy attributes

- **Sparkassen and Google launch wallet-based age verification for savings-bank customers across Germany** — Customers create an age proof through Sparkasse online banking, approve it with pushTAN or chipTAN, and save it to Google Wallet. The Sparkassen say it confirms only that the user is at least 16 or 18; name, birth date, address, account data and the specific Sparkasse are not passed on. Google says the system is FSM-certified and uses open standards and zero-knowledge cryptography in Android and Chrome. A bank's existing KYC becomes a reusable privacy-preserving attribute, about a month before the d-you wallet's 2027-01-02 target.
  - Source: https://blog.google/intl/de-de/produkte/android-chrome-mehr/google-pay-sparkasse/ (primary, German)
  - Source: https://www.heise.de/news/Sparkassen-und-Google-starten-Altersverifikation-per-Wallet-11546057.html (German, part paywalled)
  - Source: https://idtechwire.com/sparkassen-and-google-launch-wallet-based-age-verification-across-germany/
  - Date: 2026-12-02
  - Drafting caution: Only raucherpause.de accepts it at launch, and heise found it not yet working at Sparkasse Göttingen and Sparkasse Hannover. The zero-knowledge claim is Google's and the page gives no technical detail. It needs Android 9+ and Chrome 143+. The partnership was first announced in July 2025; only the launch is new. Heise says the d-you date depends on a BSI security assessment.

- **EU Justice Commissioner warns biometric identification features in smart glasses could fall under AI Act prohibited-practice rules** — EU Justice Commissioner Michael McGrath confirmed on or around 2026-12-02 that features enabling biometric identification of individuals in public spaces — such as facial recognition built into smart glasses — could fall under the AI Act's prohibition on real-time remote biometric identification (Article 5(1)(h)). The statement responds to MEP questions about Meta's Ray-Ban smart glasses as the EDPB finalises its "social acceptability of smart glasses" report (target: summer 2026, now overdue). The gap between hardware already on market and AI Act prohibited-practice rules (applied since February 2025) is becoming actionable.
  - Source: https://www.biometricupdate.com/202612/ (Biometric Update Dec 2 article, exact URL not confirmed in search snippet)
  - Date: 2026-12-02 (reported)
  - Drafting caution: Article title and Commissioner quote not fully confirmed from search snippet. Verify on biometricupdate.com before citing McGrath directly. The AI Act prohibition on "real-time" RIBS applies to live video streams, not necessarily stored images; the distinction matters for glass hardware.

---

## Backlog (announced outside window, no match in prior deltas)

- **FinCEN investigating unauthorised access to a limited subset of its systems (announced 2026-11-24).** Order FIN-2026-R002 moves certain filing deadlines to 2026-12-30. https://pasqualepillitteri.it/en/news/37014/us-treasury-hacked-fincen-takes-some-systems-offline
- **FinCEN's $125M penalty against UBS Financial Services (2026-08-03).** From search summaries; not read at source. https://www.amlintelligence.com/2026/08/breaking-ubs-fined-record-125m-by-fincen-over-willful-aml-breaches/
- **Microsoft names Reality Defender one of four synthetic-media detection partners for Teams (vendor post 2026-11-20; Biometric Update 2026-12-02).** https://www.realitydefender.com/insights/realmeeting-microsoft-teams-deepfake-detection
- **Natech takes a minority stake in norbloc, linking KYC to core banking (2026-11-26).** https://theindustryspread.com/natech-stake-in-norbloc-ties-onboarding-to-the-core/
- **Colorado's myColorado app offline since 2026-11-18 after unusual activity was flagged; about 100,000 people to be notified.** https://www.biometricupdate.com/202612/us-mobile-drivers-license-rollouts-lag-as-reader-authentication-advances

---

## Watch items (next 7–30 days)

- **Today, 2026-12-03:** South Korea's phone-activation decree takes effect.
- **Pending:** AMLA SDD roundtable output. No summary surfaced in this run.
- **Overdue:** Czech Valetka concession signing (expected by 2026-11-30).
- **2026-12-04:** FIDO Tokyo Seminar — passkeys and FIDO2 in Japan.
- **2026-12-07:** FIDO Hong Kong Seminar.
- **2026-12-08:** Singapore CCS consultation on Amadeus–IDEMIA Public Security closes. UK passport NDA deadline. Future Identity Festival Austin begins.
- **2026-12-08–09:** Future Identity Festival + FTT Fintech Festival North America, Austin.
- **2026-12-10:** DHS S&T "Human Digital Twins Verification" SBIR opens. UK passport bidder briefing.
- **2026-12-14 (indicative):** PSD3/PSR Parliament second-reading vote.
- **2026-12-15:** UN General Assembly informal plenary on responsible AI.
- **2026-12-19:** US State Dept CLOUD Act push deadline for diplomats.
- **2026-12-24:** EUDI wallet availability deadline (21 days). Dutch court ruling on Meta smart glasses also expected by this date.
- **2026-12-30:** Extended FinCEN filing deadline.
- **Near-term:** EDPB "social acceptability of smart glasses" report (overdue since summer 2026).
- **2027-01-02:** Germany d-you EUDI Wallet expected launch (subject to BSI assessment per heise).
- **2027-01-05:** IDV firms' responses due to US congressional letters.

---

## Summary

- **Findings by pillar:** Banking 1 | Orchestration 0 | EUDI 1 | KYC/AML 0 | Onboarding 2 | IDV 1 | Fraud 1 | Mobile trust 1 | Passwordless 1 | ZKP 0 | Age/AI Act 2 | **Total: 10 across 7 pillars**
- **Override-worthy:** Sparkassen/Google ZK age credential in Germany; NBB payment-fraud figures (instant transfers = 51% of fraud value)
- **Delta path:** `research/2026-12-03-cycle-delta.md`
