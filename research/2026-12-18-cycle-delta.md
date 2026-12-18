# Cycle Delta — 2026-12-18

Window: 2026-12-15 → 2026-12-18 (72 hours, Friday run)

## Provenance notes

- The worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. The brand brief, pillar guides and baseline could not be fetched. Deduplication was done against the GitHub copies of prior deltas (latest: 2026-12-17).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-18-cycle-delta.md`
- About 12 web searches plus article-level fetches. The 12-15 and 12-16 items were already logged in the 12-15 → 12-17 deltas, so this delta is mostly material from 2026-12-17 and 2026-12-18.
- **Checked, not counted:** FATF's report on Mexico (Reuters via US News, 2026-12-17: https://usnews.com/news/world/articles/2026-12-17/mexico-must-beef-up-money-laundering-fight-says-global-finance-crime-watchdog). The page timed out twice and the FATF release was not found, so it is unverified. It belongs to the FATF–GAFILAT Mexico evaluation watch item; confirm on fatf-gafi.org. Europol's 2026 financial and economic crime threat assessment (2026-12-16) appeared only via a FinCrime Central headline that returned 403. FINTRAC's CAD 20M penalty regime appeared only as a headline. Sofia Globe (Bulgaria) returned 403, so ID Tech's write-up was used. Also checked: the London Met's static facial recognition cameras, Innovatrics' CLR Level 3 liveness, IIFL's gold-loan face checks, Interbio's Indonesia ABIS order and Bangladesh's wallet programme (in 12-09/10). All are off-pillar or low-signal. No new banking-malware disclosure and no OpenID4VP/VCI publication were found in the window.

---

## Override-worthy this cycle

1. **Block admits criminal Bank Secrecy Act violations and pays $964M (DOJ, 2026-12-17). Cash App gave users unlimited attempts to verify their identity and had no cap on accounts per person until January 2023.** Account: / company. Angle: "Nearly a billion dollars, and the root cause is in the first paragraph: unlimited identity-verification retries and no limit on accounts per person. Onboarding growth tuned for conversion turned into a laundering channel. The verification moment is a control, not a funnel step."
2. **The Texas–Meta settlement puts numeric false-positive ceilings on age assurance: no more than 3% of 13–15-year-olds and 10% of 16–17-year-olds misclassified as adults by commercial tools, with an independent auditor (2026-12-17).** Account: company. Angle: "Age assurance just got an SLA written by a state attorney general. Once error rates are contractual, 'good enough' estimation has to compete with an attribute that is simply true: over 16, yes or no."
3. **Liminal's ATO index: 94% of banks where passkeys handle most logins still saw ATO losses hold flat or rise. Session hijacking is the fastest-growing entry vector (page dated 2026-12-15).** Account:. Angle: "Passkeys fixed the login. The attackers moved to the session, the recovery flow and the call centre. Authentication is not one event, and the identity has to be re-proven where the risk actually moves."

---

## New findings

### Pillar 1: Banking & Payments

- **Toss FacePay passes 10M cumulative users in South Korea** — Viva Republica's facial-recognition payment service, in beta from February 2025 and launched commercially in September 2025, now has more than 10M users. That is about one in five Koreans and roughly a third of Toss's 30M app users. It reached the mark faster than Toss Bank or Toss Securities. In November 2026, paying users were up 18-fold year on year, monthly transaction value was up 40-fold, and about two-thirds of first-time users paid by face again the following month. About 500,000 locations accept it through Toss Place terminals, and 33% of volume now comes from outside the Seoul metro area. Face as the payment credential is at mass scale in one market, which shows consumers will accept biometric authentication at checkout when it is faster than the card.
  - Source: https://idtechwire.com/toss-facial-recognition-payments-surpass-10-million-users-in-south-korea/
  - Date: 2026-12-17
  - Drafting caution: The figures are company data via Korea JoongAng Daily and BigGo Finance, which were not fetched. Low priority for Ditto unless the angle is biometric payment authentication.

### Pillar 2: Identity orchestration

- **Accenture acquires Montreal IAM specialist Indigo Consulting** — Accenture bought Indigo Canada Technologies (Indigo Consulting, founded 2006) for undisclosed terms. Indigo covers IGA, PAM, CIAM, architecture and 24/7 managed identity services. The team joins Accenture's Canadian cybersecurity business. It follows Accenture's 2025 purchase of Toronto-based IAMConcepts and is its 28th cybersecurity acquisition or majority investment since 2015. Accenture's Harpreet Sidhu calls identity controls "foundational for enterprise AI growth". Global integrators keep buying identity implementation capacity, so integration and orchestration work is moving to services firms as much as to platforms.
  - Source: https://idtechwire.com/accenture-acquires-montreal-iam-specialist-indigo-consulting/
  - Date: 2026-12-17
  - Drafting caution: Low priority. No Accenture newsroom release was fetched, and the article names no platforms or headcount.

### Pillar 3: EUDI / eIDAS2

- **Bulgaria's parliament passes the EU Digital Identity Wallet law at second and final reading** — The law passed with a large majority. Only Vuzrazhdane opposed it at both readings. It sets rules for certifying wallets, supervising providers and handling vulnerabilities. The wallet is voluntary and free, supports qualified electronic signatures, and creates no new state register. Personal data stays on the user's device. Minister of Innovation and Digital Transformation Ivan Vassilev said "your identity card and important documents will be stored on your mobile phone and will be valid throughout the European Union." Officials say the wallet will "streamline electronic customer identification, remote service delivery, and verified data exchange." The BG Wallet launch is reported for January 2027, so Bulgaria joins the member states with a legal basis in place but an app arriving after the 2026-12-24 deadline.
  - Source: https://idtechwire.com/bulgarias-parliament-approves-eu-digital-identity-wallet-law/
  - Source: https://sofiaglobe.com/2026/12/16/bulgarias-parliament-approves-bill-on-eu-digital-identity-wallet (as cited; returned 403)
  - Source: https://biometricupdate.com/202612/bulgaria-to-launch-bg-wallet-in-january-2027-as-european-digital-id-rollout-gathers-pace (January 2027 launch, not fetched)
  - Date: 2026-12-16 (vote) / 2026-12-17 (report)
  - Drafting caution: No vote count or operator was given. The January 2027 launch was "unverified" in the 12-17 delta and has still only been seen in a headline. The law's passage is new.

### Pillar 4: KYC / AML compliance

- **Block admits criminal BSA violations over Cash App and enters a three-year deferred prosecution agreement, with $964,432,110 in forfeiture and penalties** — The DOJ release (2026-12-17, No. 26-1503) sets out $764,432,110 in forfeiture and a $200,000,000 criminal penalty, with credit for $200M Block paid in 2025 to settle regulatory investigations. The conduct ran from at least November 2019 to about March 2023. The onboarding failures named are specific. Customers got "unlimited attempts to verify their identity before opening an account", which could be beaten with stolen information and fake documents. There was no cap on accounts per customer until January 2023, when it was set at 10 per SSN, even though management knew users with five or more accounts were mostly engaged in questionable activity. Block also removed the "hardblock" that stopped terminated users from re-opening accounts and the "denylist propagation" that closed linked accounts. About 47% of Bitcoin peer-to-peer volume from January 2022 to February 2023 ($423,958,224) was tied to suspended or terminated customers, and at least 50% of ACH transfers into Cash App from September 2020 to May 2021 involved fraud proceeds. Criminals used Cash App to steal and launder "more than half a billion dollars" from state governments and other victims. This is the clearest regulator statement yet that verification retry limits, one-person-many-accounts controls and re-onboarding blocks are AML controls, not UX settings.
  - Source: https://www.justice.gov/opa/pr/block-inc-agrees-964m-penalty-following-anti-money-laundering-compliance-failures-resulted
  - Date: 2026-12-17
  - Drafting caution: No monitor was imposed. The release says annual compliance reports instead. It does not name the 2025 regulators behind the $200M credit. Unico's duplicate-account data (12-14 delta) is a natural pairing.

### Pillar 5: Customer onboarding

- **Abu Dhabi's Smart Check-In links 106 hotels to the federal UAEKYC face-matching system** — DCT Abu Dhabi and ICP launched it in August 2026, and it is live in 106 hotels with 173 targeted by the end of 2026. As of 2026-12-05 it had verified more than 93,000 guests and processed more than 61,000 check-ins. Front-desk identity verification fell from 13.5 minutes to under two, pre-checked guests are identified in 48 seconds, and police data submission fell from 4–24 hours to 10 minutes. Guests scan an Emirates ID or passport and do a liveness check before arrival, and are face-matched against ICP records at the desk. Hotels need only a camera and a tablet, and DCT holds no biometric database of its own. This is a government-run verification utility that a private sector plugs into, the same model as myID or the EUDI wallet.
  - Source: https://idtechwire.com/abu-dhabi-rolls-out-uaekyc-biometric-hotel-check-in-across-106-properties/
  - Date: 2026-12-17
  - Drafting caution: The underlying source is WAM (state news agency), which was not fetched. The figures are official claims.

- **quirion (Quirin Privatbank's robo-advisor, €3B+ AUM) moves retail onboarding to a mobile app on Fourthline** — A single API covers eID with biometrics, IDV with a qualified electronic signature, and bank account verification. The app becomes quirion's primary onboarding channel ahead of a government-subsidised retirement account in 2027. This is the first named German customer win reported since Fourthline merged with Veridas in November 2026.
  - Source: https://idtechwire.com/german-wealth-manager-quirion-picks-fourthline-for-mobile-biometric-onboarding/
  - Date: 2026-12-17
  - Drafting caution: Low priority. This is competitor news (Fourthline). Use only as market context.

### Pillar 6: Identity verification (IDV)

(no new material. Innovatrics' CLR Level 3 liveness certification (2026-12-17) is a vendor certification and Innovatrics was already covered on 12-16.)

### Pillar 7: Fraud / Deepfakes

(no new material. No new Sumsub, iProov, Veriff, Onfido or Entrust report dated 2026-12-15 → 12-18 was found. The Entrust 2027 report and Sumsub's report are already in prior deltas.)

### Pillar 8: Mobile trust & app security

(no new material in window. The UK NCSC SIM-swap/passkeys advisory is dated 2026-12-14, outside the window, and was only seen on a secondary site.)

### Pillar 9: Passwordless / split-key

- **Liminal Account Takeover Prevention Index (Banking) 2026: passkeys aren't stopping ATO losses** — According to Liminal, 94% of banks where passkeys handle most logins saw ATO losses hold flat or rise. Session hijacking is "the fastest-growing entry vector". 44% say more than a quarter of confirmed ATO cases involve MFA bypass or stolen session cookies. 69% expect session-risk monitoring spend to grow faster than login authentication spend over 24 months, against 15% expecting the reverse. Digital login still produces three times as many confirmed ATO cases as the contact centre. 83% report a confirmed or suspected ATO case tied to a compromised or impersonated AI agent, and 47% have confirmed at least one. 49% estimate AI agents and scripted tools make up 6% or more of digital-banking traffic. This sits alongside the Imprivata/FIDO finding (12-17 delta) that recovery, not login, is the weak point.
  - Source: https://liminal.co/reports/account-takeover-prevention-index-2026-2
  - Date: 2026-12-15 (page metadata "Published 15 December 2026"; the citation block says 2026-11-24)
  - Drafting caution: Paywalled. Figures come from the free preview. The survey base given is N=75 bank decision-makers (August 2026), but the page does not tie each headline stat to it. Use "confirmed or suspected" with 83% and "confirmed" with 47%. Liminal's paired synthetic-ID index was in the 12-17 delta, and this ATO index is a separate report. It has the same date conflict, so confirm before calling it new.

### Pillar 10: ZKPs in practice

- **New Zealand launches its first accredited digital photo ID, the Kiwi Access Digital Credential, which proves "over 18" without revealing date of birth** — Hospitality New Zealand and NEC built the smartphone version of the Kiwi Access Card (formerly the 18+ Card). It is the first digital photo ID accredited under the government's Digital Identity Services Trust Framework. It is issued into the Govt.nz app wallet and checked by staff with the government's NZ Verify app at supermarkets, liquor stores, bars and restaurants, following May 2026 alcohol-rule changes that accept accredited digital credentials as proof of age. Per the government site, credentials are encrypted on the device with no central record and can be presented offline. It costs NZD 70. This is a live, government-accredited example of attribute-only disclosure at a physical point of sale.
  - Source: https://www.1news.co.nz/2026/12/18/new-zealands-first-accredited-digital-photo-id-unveiled
  - Date: 2026-12-18
  - Drafting caution: The article does not name a standard (mDL/ISO 18013-5) or NEC's exact role. Check digital.govt.nz before claiming standards alignment. "Over 18 without DOB" is the 1News description, so don't call it a zero-knowledge proof.

### Pillar 11: Age assurance & privacy attributes

- **Texas–Meta settlement sets numeric false-positive ceilings and an independent auditor for age checks on Facebook and Instagram** — The 10-year assurance of voluntary compliance, signed by Attorney General Ken Paxton, guarantees Texas $1.05B, with another $285M contingent on industry adoption of teen time limits and payment duties for covered companies earning more than $10B a year. Meta denies wrongdoing. Meta must apply commercial or in-house age checks to all Texas users by 2027-08-27. Commercial tools such as facial age estimation may misclassify at most 3% of 13–15-year-olds and 10% of 16–17-year-olds as adults. Meta's own methods get 7% and 14% in year one, tightening to 5% and 10% in year two. Users who circumvent checks are excluded from the calculation. Only certified commercial methods get a presumption of compliance. Meta must build and test an under-13 detection prototype and use OS and app-store age signals from Apple and Google. This is the first regulator-set accuracy SLA for age assurance in the US.
  - Source: https://idtechwire.com/texas-meta-settlement-sets-hard-false-positive-ceilings-for-age-assurance/
  - Source: https://www.texasattorneygeneral.gov/news/releases/attorney-general-ken-paxton-signs-avc-finalizing-settlement-over-1-billion-and-securing-industry (Texas AG, as linked; not fetched)
  - Source: https://www.texasattorneygeneral.gov/sites/default/files/images/press/20261214%20Meta%20AVC%202.pdf (settlement PDF, as linked; not fetched)
  - Date: 2026-12-17 (report); the settlement PDF filename suggests 2026-12-14
  - Drafting caution: ID Tech corrected its article on 2026-12-17 because it had overstated which users face teen restrictions and omitted the condition on the $285M. Cite the thresholds from the AVC PDF, not the article. The 12-04 delta's Texas mention was unrelated.

---

## Watch items (next 7–14 days)

- **2026-12-19:** US State Department CLOUD Act deadline for diplomats.
- **2026-12-20:** NIST SP 1800-42 (mDL) comment deadline.
- **2026-12-21:** Fórum Pix fraud-criteria checkpoint with the BCB.
- **2026-12-23:** AMLA supervisory-colleges RTS written comments due.
- **2026-12-24:** EUDI wallet availability deadline (6 days). FCA CP26/38 comments due. Poland mObywatel EUDI pilot expected. Australia's AML/CTF amendments take effect (per SMS Magazine, unverified).
- **Pending:** PSD3/PSR signature and Official Journal publication. FATF Mexico report: confirm on fatf-gafi.org.
- **End of 2026:** Ingenico/ANTS tabac age-verification pilot start. EU age-verification app recommendation date (2026-12-31). Abu Dhabi Smart Check-In target of 173 hotels.
- **2027-01-01:** India SIM binding for new messaging accounts. California Digital Age Assurance Act. TSA CMAP airline fee.
- **2027-01-02:** Germany d-you EUDI wallet expected launch.
- **2027-01-05:** IDV firms' responses due to the US congressional letters.
- **2027-01-09:** FinCEN MEXC Global order effective date (extended).
- **2027-01-14:** Romania RO Wallet launch.
- **2027-01-15:** UIDAI post-quantum (ML-KEM) deadline for Aadhaar ASAs.
- **January 2027:** Bulgaria BG Wallet launch (law now passed).
- **2027-02-01:** Microsoft Entra ID retires SMS/voice codes for users with no other method (secondary sources; confirm on Microsoft Learn).
- **2027-08-27:** Meta's age-check deadline for all Texas users.
- **Pending:** Buenos Aires betting law signature. Formal adoption of the Business Wallets text. Maldives presidential ratification of the digital ID bills.

---

## Summary

- **Findings by pillar:** Banking 1 | Orchestration 1 | EUDI 1 | KYC/AML 1 | Onboarding 2 | IDV 0 | Fraud 0 | Mobile trust 0 | Passwordless 1 | ZKP 1 | Age assurance 1 | **Total: 9 across 8 pillars**
- **Override-worthy:** Block $964M DOJ resolution (unlimited IDV retries, no account caps); Texas–Meta age-assurance false-positive ceilings; Liminal ATO index (passkeys don't stop ATO losses)
- **Delta path:** `research/2026-12-18-cycle-delta.md`
