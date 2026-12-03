# Cycle Delta — 2026-12-03

Window: 2026-12-01 → 2026-12-03 (last 48 hours, Thursday run)

## Provenance notes

- The worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. The brand brief, pillar guides and baseline could not be fetched from it. Deduplication was a keyword search of every file under `research/` on GitHub main (latest: 2026-12-02).
- About 20 web searches plus page-level checks on each finding. Neither Biometric Update nor ID Tech showed anything dated 2026-12-03 on its homepage at run time.
- Dates were checked at source where possible. Items announced before 2026-12-01 but reported in the window are in the backlog and are not counted.

---

## Override-worthy this cycle

1. **Germany's Sparkassen and Google launch a bank-issued age credential using zero-knowledge cryptography.** Account: / company. Angle: "The bank already knows you're over 18. Now it can say so without saying who you are. One shop accepts it so far."
2. **Belgian payment fraud rose 35% to €369M in 2025, and about 70% of fraudulent transfer value came from manipulating the payer.** Account: / company. Angle: "Instant transfers: 9% of SEPA transfer value, 51% of the fraudulent value. Strong authentication doesn't help when the real customer is the one being manipulated."

---

## New findings

### Pillar 1: Banking & Payments

- **National Bank of Belgium: value of fraudulent payments rose 35% to €369M in 2025** — Belgian-based payment service providers reported about 586,400 fraudulent transactions (volume +8%). Fraudulent credit transfers reached €307M (about €216M in 2024), more than 83% of total value. Payer manipulation, which the NBB says includes phishing, identity theft, investment scams and invoice fraud, made up about 70% of fraudulent electronic transfer value and rose from about €153M to €207M. Instant transfers were about 9% of SEPA transfer value but 51% of fraudulent transfer value. For an identity vendor, the problem is shifting from stolen credentials to a genuine customer acting under deception.
  - Source: https://www.nbb.be/en/news/payment-fraud-value-fraudulent-transactions-rises-35-2025 (primary)
  - Date: 2026-12-02
  - Drafting caution: All figures are for calendar 2025. The NBB says they are subject to revision and do not equal final customer losses. Don't write "Belgians lost €369M". The 70% applies to electronic transfer value, not to all fraud.

### Pillar 2: Identity orchestration

(no new material. Okta's Q3 FY2027 results, reported 2026-12-02, were checked and not counted: financial results with no new identity product or orchestration news.)

### Pillar 3: EUDI / eIDAS2

- **Council and Parliament negotiators reach a provisional deal on an EU digital travel app** — Travellers to or from the Schengen area could create a digital travel credential from passport data and submit it before the trip. The app is optional and free, eu-LISA will build it, and the physical passport is still required at external borders. Non-EU travellers could use the credentials for visa and ETIAS applications. There is no launch date, and both institutions must still endorse the deal. It is a second EU-level credential app arriving alongside the EUDI Wallet.
  - Source: https://idtechwire.com/eu-reaches-deal-on-digital-travel-app-that-lets-travelers-submit-passport-data-before-a-trip/
  - Source: https://www.consilium.europa.eu/en/press/press-releases/2026/12/01/eu-agrees-on-digital-travel-system-to-make-travel-easier-and-enhance-security-at-borders/ (Council release, as linked; returned 403, not read)
  - Date: 2026-12-01 (Council release, from its URL) / 2026-12-02 (ID Tech)
  - Drafting caution: The ID Tech article does not mention the EUDI Wallet. The link between the two is our framing. Read the Council release and the regulation text before claiming they will or won't interoperate.

### Pillar 4: KYC / AML compliance

(no new material verified. Bloomberg reported on 2026-12-02 on scrutiny of UBS's US bank charter. The article returned 403 and the underlying $125M FinCEN penalty dates from 2026-08-03, so it was not counted. See Backlog.)

### Pillar 5: Customer onboarding

(no new material. Natech's stake in norbloc was announced on 2026-11-26. See Backlog.)

### Pillar 6: Identity verification (IDV)

(no new material. No in-window NIST or iBeta item found. The UK passport tender was covered on 2026-12-02. RealSenseID's spin-off, reported 2026-12-02 with up to $19M led by dormakaba, is mainly physical access control and was not counted.)

### Pillar 7: Fraud / Deepfakes

- **Visa's Fall 2026 threats report: third-party incidents up 62% globally as criminals use AI to scale existing fraud** — The report covers January to June 2026. Visa says its Scam Disruption work identified more than US$1.4B in potential fraud. In a separate survey of 1,040 Canadian adults, 48% met at least one of six AI-enabled scam types in the past year, and 15% of Gen Z lost money to one, against 7% of all adults. Supplier compromise widens the identity problem beyond the bank's own login.
  - Source: https://finance.yahoo.com/technology/ai/articles/visa-report-ai-enabled-fraud-130000824.html (Visa Canada release via GlobeNewswire)
  - Date: 2026-12-01 (Canadian release)
  - Drafting caution: This is Visa's own data. The release calls the global report "recently released" without a date, and the report itself was not read. The survey is Canada only.

### Pillar 8: Mobile trust & app security

- **CloudSEK documents an Android trojan that steals OTPs and redirects bank verification calls from Indian bank customers** — Fake card-service apps copy the SMS inbox and new messages, including OTPs, to attacker-run Firebase databases. On command the malware dials a call-forwarding code, so the attacker can answer the bank's verification call. CloudSEK lists 11 Firebase databases and 6 GitHub accounts. The builds date from 2026-11-05 to 2026-11-13 and were still being updated on 2026-11-23. One infected phone defeats both the SMS code and the call-back.
  - Source: https://www.cloudsek.com/blog/fake-card-service-android-apps-target-indian-bank-customers (primary research)
  - Date: 2026-12-03
  - Drafting caution: Bank names are redacted and no victim count was found. The page does not mention accessibility-service abuse, so don't attribute that to it. This is separate from CloudSEK's Flying Eagle report (2026-11-27 delta).

### Pillar 9: Passwordless / split-key

- **UK NCSC keeps its post-quantum migration advice unchanged after Anthropic's lattice research** — Anthropic published a theoretical quantum attack on certain module-lattice problems related to ML-KEM and ML-DSA. The NCSC says the research "does not represent a threat" to either standard. The Cryptography Incident Review Group (statement dated 2026-11-30) says the attack "falls far short of compromising the current NIST standards" and recommends continuing the transition with hybrids and agile designs. For authentication and credential-signing vendors, the practical lesson is crypto-agility.
  - Source: https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research (primary)
  - Source: https://cirg.org/statements/1/ (primary)
  - Source: https://www.biometricupdate.com/202612/anthropics-findings-leave-digital-identitys-post-quantum-transition-on-track
  - Date: 2026-12-01 (NCSC, modified 2026-12-03) / 2026-12-02 (Biometric Update)
  - Drafting caution: Don't write "post-quantum crypto broken". The papers were not read. Disclosure: this delta was prepared with an Anthropic model, so rely on the NCSC and CIRG wording. Make no claim about Ditto's own cryptography without checking internally.

### Pillar 10: ZKPs in practice

(no separate finding. The Sparkassen/Google launch under Pillar 11 is the ZKP item this cycle and is counted once. Biometric Update's 2026-12-02 mDL article mostly repeats the ONEPROOF and North Carolina items from the 2026-12-02 delta.)

### Pillar 11: Age assurance & privacy attributes

- **Sparkassen and Google launch wallet-based age verification for savings-bank customers across Germany** — Customers create an age proof through Sparkasse online banking, approve it with pushTAN or chipTAN, and save it to Google Wallet. The Sparkassen say it confirms only that the user is at least 16 or 18; name, birth date, address, account data and the specific Sparkasse are not passed on. Google says the system is FSM-certified and uses open standards and zero-knowledge cryptography in Android and Chrome. A bank's existing KYC becomes a reusable privacy-preserving attribute, about a month before the d-you wallet's 2027-01-02 target.
  - Source: https://blog.google/intl/de-de/produkte/android-chrome-mehr/google-pay-sparkasse/ (primary, German)
  - Source: https://www.heise.de/news/Sparkassen-und-Google-starten-Altersverifikation-per-Wallet-11546057.html (German, part paywalled)
  - Source: https://idtechwire.com/sparkassen-and-google-launch-wallet-based-age-verification-across-germany/
  - Date: 2026-12-02
  - Drafting caution: Only raucherpause.de accepts it at launch, and heise found it not yet working at Sparkasse Göttingen and Sparkasse Hannover. The zero-knowledge claim is Google's and the page gives no technical detail. It needs Android 9+ and Chrome 143+. The partnership was first announced in July 2025; only the launch is new. Heise says the d-you date depends on a BSI security assessment.

---

## LATAM filter

No verified in-window LATAM finding. Searches covered CNBV, Superfinanciera, CMF and BCB/Pix; SBS and Drex were not searched separately. Two ID Tech items were noted and not counted as off-pillar: Chile agreeing to implement the US BITMAP biometric-sharing programme (2026-12-01), and a Brazilian Senate committee approving a newborn-biometrics bill (2026-12-02). No -specific item this cycle.

---

## Backlog (announced outside window, no match found in prior deltas)

- **FinCEN investigating unauthorised access to a limited subset of its systems (announced 2026-11-24).** Order FIN-2026-R002 moves certain filing deadlines to 2026-12-30. Read in a secondary summary only; get the order before citing. https://pasqualepillitteri.it/en/news/37014/us-treasury-hacked-fincen-takes-some-systems-offline. Order, as linked: https://www.fincen.gov/sites/default/files/100/ORDER-FIN-2026-R002.pdf
- **FinCEN's $125M penalty against UBS Financial Services (2026-08-03).** From search summaries; not read at source. https://www.amlintelligence.com/2026/08/breaking-ubs-fined-record-125m-by-fincen-over-willful-aml-breaches/
- **Microsoft names Reality Defender one of four synthetic-media detection partners for Teams (vendor post 2026-11-20; Biometric Update 2026-12-02).** https://www.realitydefender.com/insights/realmeeting-microsoft-teams-deepfake-detection
- **Natech takes a minority stake in norbloc, linking KYC to core banking (2026-11-26).** https://theindustryspread.com/natech-stake-in-norbloc-ties-onboarding-to-the-core/
- **Colorado's myColorado app offline since 2026-11-18 after unusual activity was flagged; about 100,000 people to be notified.** Exposed data was mainly uploaded documents. https://www.biometricupdate.com/202612/us-mobile-drivers-license-rollouts-lag-as-reader-authentication-advances

---

## Watch items (next 7–30 days)

- **Today, 2026-12-03:** South Korea's phone-activation decree takes effect (2026-12-02 delta; not re-checked).
- **Pending:** AMLA SDD roundtable output. No summary surfaced in this run's search.
- **2026-12-14 (indicative):** PSD3/PSR Parliament second-reading vote.
- **2026-12-24:** EUDI wallet availability deadline (21 days). A Dutch court ruling on Meta smart glasses is also expected by this date.
- **2026-12-30:** Extended FinCEN filing deadline (see Backlog).
- **2027-01-02:** d-you target launch, subject to the BSI assessment per heise.
- Other dates in the 2026-12-02 delta are carried forward and were not re-checked.

---

## Summary

- **Findings by pillar:** Banking 1 | Orchestration 0 | EUDI 1 | KYC/AML 0 | Onboarding 0 | IDV 0 | Fraud 1 | Mobile trust 1 | Passwordless 1 | ZKP 0 | Age assurance 1 | **Total: 6 across 6 pillars**
- **Override-worthy:** Sparkassen/Google age credential; NBB payment-fraud figures
- **Delta path:** `research/2026-12-03-cycle-delta.md`
