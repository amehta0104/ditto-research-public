# Cycle Delta — 2026-12-17

Window: 2026-12-15 → 2026-12-17 (last 48 hours, Thursday run)

## Provenance notes

- The worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. The brand brief, pillar guides and baseline could not be fetched. Deduplication was done against the GitHub copies of prior deltas (latest: 2026-12-16).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-17-cycle-delta.md`
- About 14 web searches plus article-level fetches. The ID Tech digest for 2026-12-17 returned 404 at run time. Most items in the window are dated 2026-12-15 or 2026-12-16.
- **Checked, not counted:** Meta's 2026-12-16 "strongest standard for teens" post lists more age-assurance measures from February 2027 but names no method (https://about.fb.com/news/2026/12/introducing-strongest-standard-teens-instagram-and-facebook/). Bulgaria's BG Wallet January 2027 launch appeared only in a search snippet (not verified). Poland's mObywatel pensioner ID and surveyor qualifications (Biometric Update, 2026-12-16) are incremental, and its draft EUDI law was covered in November. Precise Biometrics' PQC-ready FPC AllKey Ultra, SEALSQ's $150M offering and Kenya's JKIA e-gates are off-pillar or low-signal. No AMLA, FATF, FinCEN or FCA enforcement action, no new banking-malware disclosure and no LATAM regulator action were found in the window.

---

## Override-worthy this cycle

1. **The European Parliament gives final approval to PSD3 and the PSR (2026-12-15): full refunds for bank-impersonation fraud, payee name checks on all credit transfers, and platforms liable to banks when they ignore fraud notices.** Account: / company. Angle: "Europe has now written into law that when a fraudster convincingly pretends to be your bank, the bank pays. That makes the authenticity of every channel, including calls, messages and app sessions, a balance-sheet item. The clock starts at Official Journal publication, which leaves about 21 months."
2. **SentiLink reaches a $1B valuation in a $70M secondary. It is profitable, has raised no primary capital since 2021, and serves 14 of the 15 largest US banks (2026-12-16).** Account:. Angle: "A synthetic-identity specialist reached unicorn status without new primary money. The risk signal is the business, and it sits as one input inside the bank's decision stack, which is exactly why orchestration matters."
3. **Rakuten Mobile replaces SMS one-time passwords for SIM reissuance with an NFC chip read of the ID plus a face check (2026-12-16).** Account: company. Angle: "A carrier is admitting that an OTP can't protect the thing the OTP is delivered to. SIM swap is where 'something you have' stops working, and the fix was a document chip plus a face."

---

## New findings

### Pillar 1: Banking & Payments

- **European Parliament approves PSD3 and the Payment Services Regulation at second reading, completing adoption** — Parliament approved the Council's first-reading position on Tuesday 2026-12-15 during the 14–17 December Strasbourg session, so no further plenary vote is needed. The texts now go to signature and Official Journal publication. Under the PSR, a payment service provider must refund the full amount to a victim of bank-impersonation fraud if the customer reports it to the police and informs the provider. A transaction initiated or altered by a fraudster counts as unauthorised. Payee names must be checked against the account identifier before a credit transfer. Building on the Digital Services Act, online platforms that are told about fraudulent content and fail to remove it are liable to PSPs that reimbursed customers. PSPs must ensure strong customer authentication and offer spending limits and blocking. Customers get access to human support, not only chatbots. The texts enter into force 20 days after publication, and most provisions apply 21 months after that, with some at 27 months. Analysts put the fraud rules at late 2028 at the earliest. This shifts impersonation-fraud losses onto banks and makes the authenticity of the bank's own channels a liability question.
  - Source: https://www.europarl.europa.eu/news/en/press-room/20261210IPR49330/new-eu-payment-rules-for-better-protection-against-fraud-and-hidden-fees (EP press release, as cited by PPC Land; not fetched directly)
  - Source: https://news.europawire.eu/european-parliament-approves-payment-reforms-to-strengthen-fraud-protection-and-fee-transparency/2026/12/17/02/51/04/195228/ (repost of the EP release text)
  - Source: https://ppc.land/eu-forces-platforms-to-repay-banks-for-scams-they-fail-to-take-down/
  - Source: https://www.onesafe.io/blog/eu-adopts-psd3-psr-what-changes-for-companies-paying-in-euros
  - Date: 2026-12-15
  - Drafting caution: None of the sources read gives plenary vote counts. The ECON committee figures (PSR 45-2, PSD3 43-2-2) are from the 2026-12-01 committee vote. Secondary sources disagree on whether the payee name check applies at 21 or 27 months. The telecoms anti-spoofing duty and article numbers come only from FinTech Weekly via PPC Land. Confirm wording on EUR-Lex once published. This has been a watch item in deltas since 11-23; the adoption itself is new.

### Pillar 2: Identity orchestration

- **SentiLink reaches a $1B valuation in a $70M secondary sale led by Fifth Down Capital, with FTV Capital** — Fifth Down's CEO Andy Spellman joins the board as an observer. Co-founder and CEO Naftali Harris is keeping all of his shares. SentiLink says it is profitable and has raised no primary capital since its $70M Series B in August 2021. It serves more than 500 institutions, including 14 of the 15 largest US banks, and processes more than 3M identity applications a day, flagging more than 150,000 fraud attempts. Recent milestones include a Florida Medicaid provider-screening selection (June 2026), FedRAMP certification (November 2026) and a Repute Score for alternative finance (October 2026). A profitable single-signal vendor (synthetic and identity-theft risk) at unicorn valuation shows how much value banks place on specialist signals plugged into their onboarding stack.
  - Source: https://www.sentilink.com/resources/news/fifth-down-leads-secondary-transaction-valuing-sentilink-at-1-billion (company release, as cited)
  - Source: https://idtechwire.com/sentilink-reaches-1-billion-valuation-in-70-million-secondary/
  - Date: 2026-12-16
  - Drafting caution: The profitability, volume and customer figures are company claims. It is a secondary sale, so no new capital went to the company.

### Pillar 3: EUDI / eIDAS2

- **Germany's digital driving licence goes live in the i-Kfz app, without a photo, ahead of EUDI Wallet integration in early 2027** — The licence launched later than the planned late-November date. The app was built by the Kraftfahrt-Bundesamt (KBA) and Bundesdruckerei for the Federal Transport Ministry and has more than 2M downloads. The licence carries no photo or signature because its data comes from the Central Driving Licence Register (ZFER), so drivers must still show their physical Personalausweis at roadside checks. Activation needs NFC, Android 12 or iOS 17 or later, and an online-eID-enabled Personalausweis. Huawei devices are not supported. The legal basis was set in October 2026. An EU-harmonised digital licence is not expected before 2029–2030. It is a national credential that cannot stand alone for identity, launched eight days before the EUDI deadline.
  - Source: https://www.kba.de/EN/Themen_en/ZentraleRegister_en/iKfz_App_en/ikfz_app_node_en.html (KBA)
  - Source: https://idtechwire.com/germany-launches-digital-drivers-license-in-i-kfz-app-without-photo/
  - Date: 2026-12-16
  - Drafting note: This was a "mid-December" watch item in the 12-11 → 12-16 deltas. The go-live and its details are new. Exact go-live day per COMPUTER BILD ("ab heute"): check before citing.

### Pillar 4: KYC / AML compliance

(no new material. No AMLA, FATF, FinCEN, FCA or LATAM AML action found for 2026-12-15 → 12-17. The TRACE Act (KYC for AI model downloads) was in the 12-14 delta.)

### Pillar 5: Customer onboarding

(no new material in window.)

### Pillar 6: Identity verification (IDV)

- **Honey Badger acquires Fior Data, adding more than 300M UK consumer records to its identity, age and KYC checks** — Honey Badger HQ bought Fior Data, a trading name of Horizon Landings Limited, for an undisclosed sum. The deal brings a network of data partners with more than 300M continuously updated UK records. Honey Badger plans to fold them into its Fraud Score, Identity Matching (including age verification) and KYC workflows "over the coming weeks", on top of more than 150 data feeds it already orchestrates. It is another sign of UK data-match IDV consolidating while the UK builds its own digital-verification track outside the EU wallet.
  - Source: https://www.prnewswire.com/news-releases/honey-badger-acquires-fior-data-to-bring-uk-identity-data-directly-into-its-risk-platform-302968727.html
  - Source: https://idtechwire.com/honey-badger-acquires-fior-data-to-add-300-million-uk-identity-records/
  - Date: 2026-12-16
  - Drafting caution: Low priority. The 300M record count is a company claim and exceeds the UK population (records, not people).

### Pillar 7: Fraud / Deepfakes

- **BioCatch: US community banks and credit unions stopped nearly $200M in attempted fraud from January to October 2026, while scam attempts rose 71% year on year in October** — The data covers more than 250 mid-market institutions using BioCatch through their digital-banking providers. About $178M was stopped in Q1–Q3, up 27% year on year. Reported account-takeover rates fell 36% across 121 tracked institutions, while digital-banking activity rose 16.5%. The card and digital-wallet share of fraud rose from 13% to 21%. Median reported losses were about $4,600 for scams versus $4,500 for account takeover. ATO is falling while authorised scams rise, which matches Alloy's 12-14 finding and points to the APP refund rules now coming in the EU.
  - Source: https://www.biocatch.com/blog/biocatch-and-u.s.-mid-market-institutions-stop-nearly-200-million-in-fraud-in-2026
  - Source: https://idtechwire.com/biocatch-u-s-mid-market-banks-stopped-nearly-200m-in-fraud-in-2026/
  - Date: 2026-12-16
  - Drafting caution: Vendor data from BioCatch's own customer base. BioCatch is now owned by Visa (deal closed, 12-02 delta).

- **Liminal synthetic-identity index for banking: 70% of banks say no detection investment measurably cut synthetic-ID losses last year, and only 7% route more than half of new accounts through an authoritative check such as eCBSV** — Liminal Buyer Survey 2026 (N=84, data as of September 2026). 56% say deposit account opening is where synthetic-ID detections grew fastest, and 72% of banks that reviewed charge-offs found real synthetic content. 47% rate deepfake detection a high priority against 41% with it deployed. Continuous KYC/KYB adoption is 28% today, projected at 63% within 12 months. The gap between investment and results makes the case for authoritative, issuer-backed attributes at onboarding.
  - Source: https://liminal.co/reports/synthetic-identity-fraud-detection-index-2026
  - Date: 2026-12-15 (page says "Published 15 December 2026"; the citation block says 2026-11-24)
  - Drafting caution: Paywalled. The figures come from the free preview page. The sidebar says 50 solutions evaluated and the body says 70 vendors. Confirm the publication date before citing it as new.

### Pillar 8: Mobile trust & app security

- **Rakuten Mobile drops SMS one-time passwords for online SIM reissuance in Japan and requires an NFC ID-chip read plus face verification** — From 2026-12-16 the change covers physical SIM reissue, eSIM reissue and conversions between the two. Customers use "Easy Identity Verification with Smartphone" in the my Rakuten Mobile portal or Rakuten Link app, reading the IC chip of a My Number Card or driving licence (Residence Card or Special Permanent Resident Certificate for foreign nationals). Results usually arrive in about three minutes. Customers without a compatible phone can apply by post with a certificate of residence issued in the last six months. A carrier is treating OTP as unfit to protect the SIM itself, the anchor of SMS-based bank authentication.
  - Source: https://idtechwire.com/rakuten-mobile-scraps-one-time-passwords-for-sim-reissuance-in-japan/
  - Source: https://finance.biggo.com/news/02f18d76-dcbf-4c58-b38a-e09fdd913313 (BigGo Finance, as cited)
  - Date: 2026-12-16
  - Drafting caution: No Rakuten notice was linked. Check network.mobile.rakuten.co.jp before citing. Rakuten Wallet's image-upload exit (10-12 delta) is a separate business.

### Pillar 9: Passwordless / split-key

- **Imprivata and FIDO Alliance research: 70% of UK organisations saw confirmed or suspected unauthorised account-recovery attempts in the past year, and only 14% say frontline authentication is mostly or fully passwordless** — Sapio Research surveyed 150 UK IT and security decision-makers at organisations with 500+ employees in August 2026, part of a 700-respondent study across the US, UK, France and Germany. 66% saw social-engineering attempts against service desks and 57% reported AI-assisted or deepfake impersonation. 85% use shared frontline devices. Recovery, not login, is the weak point, which is where passkeys plus verified re-binding matter.
  - Source: https://www.globenewswire.com/news-release/2026/12/15/3421339/0/en/authentication-issues-disrupt-uk-frontline-workers-and-increase-security-risks-new-imprivata-and-fido-alliance-research-finds.html
  - Source: https://idtechwire.com/imprivata-fido-alliance-70-of-uk-firms-saw-unauthorized-recovery-attempts/
  - Date: 2026-12-15
  - Drafting caution: These are organisational estimates, with a small UK sample (150) and a workforce (not customer) focus.

### Pillar 10: ZKPs in practice

(no new material. No OpenID4VP/VCI or mDL standards update found for 2026-12-15 → 12-17.)

### Pillar 11: Age assurance & privacy attributes

- **UK vs Australia: AVPA says Australia's "reasonable steps" let teens through, citing testers who opened 50 accounts declaring age 16 and were not asked to prove it on nine of ten platforms** — Biometric Update reports Culture Secretary Lisa Nandy saying the UK learned from Australia, where it was "too easy for young people to get around" the rules. The AVPA's Iain Corby contrasts the UK's "highly effective" standard with Australia's "reasonable steps". A DW interview cites about 85% of Australian teens still using restricted platforms. About 60 countries are exploring age-assurance or online-safety laws.
  - Source: https://www.biometricupdate.com/202612/uk-builds-on-australian-social-media-restrictions-with-tougher-age-assurance-requirements
  - Date: 2026-12-15
  - Drafting caution: The UK's 2027-05-26 date was already covered (12-08 delta). Only the KJR test result and the 85% figure are new; both are second-hand (AVPA, DW). Find the KJR source before citing.

---

## Watch items (next 7–14 days)

- **2026-12-17 (today):** Florida ID.me mandate for SNAP/TANF/Medicaid begins. Hearing on Google's challenge to California AB 1709.
- **Pending:** PSD3/PSR signature and Official Journal publication (expected late December or Q1 2027).
- **2026-12-19:** US State Department CLOUD Act deadline for diplomats.
- **2026-12-20:** NIST SP 1800-42 (mDL) comment deadline.
- **2026-12-21:** Fórum Pix fraud-criteria checkpoint with the BCB.
- **2026-12-23:** AMLA supervisory-colleges RTS written comments due.
- **2026-12-24:** EUDI wallet availability deadline (7 days). FCA CP26/38 comments due. Poland mObywatel EUDI pilot expected.
- **End of 2026:** Ingenico/ANTS tabac age-verification pilot start. EU age-verification app recommendation date (2026-12-31).
- **2027-01-01:** India SIM binding for new messaging accounts. California Digital Age Assurance Act. TSA CMAP airline fee.
- **2027-01-02:** Germany d-you EUDI wallet expected launch.
- **2027-01-05:** IDV firms' responses due to the US congressional letters.
- **2027-01-09:** FinCEN MEXC Global order effective date (extended).
- **2027-01-15:** UIDAI post-quantum (ML-KEM) deadline for Aadhaar ASAs.
- **Early 2027:** Germany i-Kfz digital licence EUDI Wallet integration. Bulgaria BG Wallet launch (unverified).
- **Pending:** Buenos Aires betting law signature. Formal adoption of the Business Wallets text. Maldives presidential ratification of the digital ID bills.

---

## Summary

- **Findings by pillar:** Banking 1 | Orchestration 1 | EUDI 1 | KYC/AML 0 | Onboarding 0 | IDV 1 | Fraud 2 | Mobile trust 1 | Passwordless 1 | ZKP 0 | Age assurance 1 | **Total: 9 across 8 pillars**
- **Override-worthy:** PSD3/PSR final adoption (impersonation refunds, platform liability); SentiLink $1B; Rakuten Mobile replaces OTP with chip + face for SIM reissue
- **Delta path:** `research/2026-12-17-cycle-delta.md`
