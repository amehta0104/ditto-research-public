# Cycle Delta — 2026-12-04

Window: 2026-12-01 → 2026-12-04 (72 hours, Friday run)

## Provenance notes

- Worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. Brand brief, pillar guides and baseline not fetched. Deduplication was done against the GitHub copies of the Sep–Dec 2026 deltas (latest: 2026-12-03).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-04-cycle-delta.md`
- Dec 1–2 material is mostly covered by the 12-02 and 12-03 deltas, so this run is mainly Dec 3 material. The ID Tech Digest for 2026-12-04 returned 404 at run time, and nothing dated Dec 4 had been indexed.
- About 15 web searches plus article-level reads of each finding.
- **Checked, not counted:**
  - LexisNexis Risk Solutions "Know Your Agent" for healthcare (ThreatMetrix/BehavioSec, reported 2026-12-03): healthcare vertical, not read at source. KYA wave already logged on 12-02.
  - AMLA final draft ITS on STR/transaction-record formats submitted to the Commission (reported 2026-12-01 by Wisevoter, citing The Paypers): no AMLA primary source found.
  - CBP "Verify My Exit" selfie departure confirmation and INTERPOL/IDEMIA Biometric Hub stats (both 2026-12-03): off-pillar.
- **Watch-item follow-ups:** The AMLA SDD roundtables produced no published output yet. Czech Valetka signing is still unconfirmed. FIDO Tokyo Seminar runs today, with no announcements indexed. PSD3/PSR plenary is still indicative for 2026-12-14.

---

## Override-worthy this cycle

1. **FIDO Alliance launches work on Phone Number Possession Verification (PNPV) to replace SMS OTPs with carrier-backed cryptographic attestations and zero-knowledge proofs.** Account:. Angle: "The industry's answer to SMS OTP isn't 'another code'. It's a cryptographic statement from the carrier, scoped per service. The phone number stops being a secret and becomes an attribute."
2. **The EU's roadworthiness deal makes mobile vehicle registration certificates the default, issued through the EUDI Wallet.** Account: company /. Angle: "The first EU sectoral law to make the wallet the *default* channel isn't about banking. It's about your car. Relying parties should watch which credentials land in the wallet first."
3. **Mercari uses the My Number Card on the phone, via the Digital Credentials API, to protect passkey recovery for 15M+ passkey users.** Account:. Angle: "Passkeys fixed login. Recovery is the new weak point. Mercari's answer is a government credential presented from the same phone."
4. **EU Parliament ECON endorsed PSD3/PSR second-reading positions Dec 1 (PSR 45:2, PSD3 43:2) — the Dec 14 plenary is the last gate before OJEU publication and the 21-month VoP clock.** Account:. Angle: "ECON's near-unanimous vote tells you what Dec 14 will almost certainly say. The moment this hits the OJ, every bank has a 21-month clock on VoP for all credit transfers — not just instant."

---

## New findings

### Pillar 1: Banking & Payments

- **EU Parliament's ECON committee endorsed PSD3 and PSR second-reading positions on December 1 by near-unanimous margins (PSR 45:2, PSD3 43:2 with 2 abstentions) — the Dec 14 plenary is now the last gate before OJEU publication** — The committee approved without amendments following legal-linguistic revision; at second reading, the full Parliament can only reject or amend with an absolute majority, so the near-unanimous ECON result makes passage near-certain. Once Parliament approves, both texts are signed and published in the OJEU. The PSR applies 21 months after entry into force; PSD3's 18-month transposition clock starts on the same day. For an identity vendor, the event that actually starts the clock — the OJEU date — is now one parliamentary ballot away. Prior deltas tracked Dec 14 as "indicative"; the Dec 1 ECON vote is now confirmed and missed by the earlier Dec 4 run.
  - Source: https://thepaypers.com/regulations/news/eu-parliament-committee-backs-psd3-and-psr-ahead-of-plenary-vote
  - Source: https://www.regulationtomorrow.com/2026/11/econ-draft-recommendations-for-second-reading-on-proposed-psd3-and-psr/
  - Source: https://www.fintechweekly.com/magazine/articles/psd3-psr-final-vote-fraud-liability-timeline-2026
  - Date: 2026-12-01 (ECON vote)
  - Drafting caution: Verify the Dec 14 plenary on europarl.europa.eu Legislative Observatory (procedures 2023/0209(COD) for PSD3, 2023/0210(COD) for PSR) the week of Dec 14 before citing a confirmed date. Fraud-liability rules under PSR Article 83 apply only 21 months after entry into force — do not write "fraud rules apply in 2026."

### Pillar 2: Identity orchestration

(no new material counted. See provenance note on LexisNexis KYA for healthcare.)

### Pillar 3: EUDI / eIDAS2

- **Sweden opens SverigeID state e-ID applications on December 1 — the first EU government-issued e-ID at the highest LoA, initially connected to only a handful of agencies** — The Act on Government Electronic Identification entered into force December 1, 2026, allowing citizens and registered residents (from age nine) to apply for SverigeID via their national ID card. At launch, SverigeID is accepted by a small number of government agencies; most agencies, banks and private services are expected to connect through spring 2027. BankID coexists and is unaffected. The key distinction: SverigeID meets the EU's highest Level of Assurance, which BankID does not. SverigeID is also the PID source from which a Swedish citizen's EUDI Wallet PID will be issued.
  - Source: https://idtechwire.com/swedens-state-e-id-opens-for-applications-with-few-services-connected/
  - Source: https://polisen.se/tjanster-tillstand/pass-och-nationellt-id-kort/statlig-e-legitimation-sverigeid/ (primary, Swedish)
  - Date: 2026-12-01 (applications open)
  - Drafting caution: No post-launch usage report or confirmed relying-party list has been indexed. Check polisen.se for the current list. Do not describe SverigeID as an EUDI Wallet — it is the PID source for one.

- **EU roadworthiness deal: mobile vehicle registration certificates and electronic roadworthiness certificates become the default, issued through the EUDI Wallet** — Council and Parliament negotiators reached a provisional agreement late on 2026-12-02, announced by Irish transport minister Seán Canney for the Council presidency. Member states must also keep vehicle data in electronic registers, and authorities must check the issuing country's stolen-vehicle records before re-registration. This is sectoral EU law that names the wallet as the default issuance channel for an official document, a signal of which credentials will populate wallets after the 2026-12-24 deadline.
  - Source: https://idtechwire.com/eu-deal-makes-mobile-vehicle-registration-certificates-the-default-issued-through-the-digital-identity-wallet/
  - Source: https://www.consilium.europa.eu/en/press/press-releases/2026/12/02/roadworthiness-package-council-and-parliament-agree-on-updated-eu-rules-on-inspections-of-vehicles-and-their-registration/ (Council release, as linked; not fetched)
  - Date: 2026-12-02 (deal) / 2026-12-03 (reported)
  - Drafting caution: This is a provisional agreement that still needs formal endorsement by Council and Parliament. Application dates were not given in the article, so read the Council release before stating when "default" takes effect. Don't overstate it as "the first" sectoral law using the wallet without checking.

- **Finland's Patent and Registration Office (PRH) picks Procivis to issue Legal Person Identification Data (LPID) for companies in the EUDI ecosystem** — Built on Procivis One, it includes a company request portal, a PRH admin portal and a backend linked to Suomi.fi and a payment service. DVV (the Digital and Population Data Services Agency) signs the LPIDs. Contract value was not disclosed. Organisational wallets and LPID are the business-identity half of eIDAS2 and matter for KYB and corporate onboarding at banks.
  - Source: https://idtechwire.com/finland-picks-procivis-to-issue-digital-identities-for-companies-in-the-eu-wallet-system/
  - Source: https://www.tradingview.com/news/eqs:2e6cf3b30094b:0-procivis-selected-by-finland-s-patent-and-registration-office-to-deliver-its-national-legal-person-identification-data-solution/ (EQS syndication of the company release, not fetched)
  - Date: 2026-12-03 (reported; selection date not stated)
  - Drafting caution: This is vendor-announced. Procivis was flagged in the 2026-09-08 delta as an EUDI-stack vendor not on competitors.md, so check naming policy before using the company name. Earlier Procivis coverage (09-08) is a different story; the LPID contract is new.

### Pillar 4: KYC / AML compliance

- **AMLA publishes final guidelines on business-wide ML/TF risk assessment and on ongoing monitoring of business relationships** — Published 2026-12-02 under AMLR Articles 10(4) and 26(5). The risk-assessment guidelines set four minimum requirements across sectors, scaled to an entity's size, nature and complexity. The monitoring guidelines cover detecting unusual or suspicious transactions and keeping customer information up to date. Both apply from 2028-01-01, and business-wide risk assessments are due by 2028-12-31. Firms are expected to adjust policies from 2027-07-10, when the AMLR applies. AMLA and the EBA will say before then which EBA guidelines are replaced. "Keeping customer information up to date" makes perpetual KYC and refresh-on-trigger a supervisory expectation rather than a vendor pitch.
  - Source: https://www.amla.europa.eu/press-release-amla-publishes-guidelines-assessing-and-monitoring-money-laundering-risks_en (primary)
  - Date: 2026-12-02
  - Drafting caution: The perpetual-KYC framing is our interpretation. Read the ongoing-monitoring final report before quoting specific refresh requirements. The 12-02 and 12-03 deltas reported "no AMLA output"; this release was missed then and is new.

### Pillar 5: Customer onboarding

- **Costa Rica: banks, businesses and public bodies must accept the digital ID card (IDC) from 2027-01-01, and cannot demand the physical cédula alongside it** — The Supreme Electoral Tribunal (TSE) offers free offline verifier software for Windows, which takes about five days to issue through its commercial services department. It also offers a free "Verificador IDC" app for iOS and Android that works over Bluetooth, NFC, QR or camera without internet. So far 90 public and private entities have licences. The TSE's offices close for the holidays from December 22. The IDC is voluntary for citizens, costs ₡2,600 and is valid four years. A national mandate to accept a mobile credential at onboarding, with a government-supplied verifier.
  - Source: https://idtechwire.com/costa-rican-banks-businesses-and-agencies-must-accept-the-digital-id-card-from-january-1/
  - Source: https://delfino.cr/2026/12/tse-insta-a-entidades-publicas-y-privadas-a-solicitar-verificador-gratuito-de-cedula-digital-antes-de-enero (Delfino.cr, Spanish; not fetched)
  - Date: 2026-12-03 (reported)
  - Drafting caution: The 90-licence count and the "can't demand the physical card" wording come via ID Tech. Check the TSE's own IDC page before quoting. Costa Rica appeared in the 2026-09-10 delta only for airport eGates (off-ICP); the IDC acceptance mandate is new.

### Pillar 6: Identity verification (IDV)

- **Spain's AEPD publishes a guide on biometrics for access control** — The guide separates one-to-many identification from one-to-one authentication. It requires a necessity and proportionality test against less intrusive alternatives, and says explicit consent is valid only if freely given with a real non-biometric alternative, especially at work. The AEPD says the GDPR's special protection for biometrics is "not a general prohibition". This follows its earlier position that a one-to-one facial check for remote onboarding can pass GDPR tests. For IDV vendors selling into Spain, 1:1 verification with an alternative path is the defensible design.
  - Source: https://idtechwire.com/spains-data-protection-agency-sets-out-when-biometrics-can-be-used-for-access-control/
  - Source: https://www.infobae.com/espana/agencias/2026/12/03/proteccion-de-datos-fija-los-criterios-para-usar-la-biometria-en-los-controles-de-acceso/ (EFE via Infobae, Spanish; not fetched)
  - Date: 2026-12-03
  - Drafting caution: The guide is about physical access control, not remote onboarding, so don't present it as onboarding guidance. Find the guide on aepd.es before quoting. Remember the AEPD naming rule from the 2026-09-10 delta (don't name the age-assurance provider fined earlier).

### Pillar 7: Fraud / Deepfakes

(no new material. No new Sumsub, iProov, Veriff, Onfido or Entrust report, and no named bank deepfake case, dated 2026-12-03/04.)

### Pillar 8: Mobile trust & app security

(no new material. The CloudSEK Indian-bank OTP trojan was covered in the 12-03 delta, and Godfather Tech/Flying Eagle on 11-27.)

### Pillar 9: Passwordless / split-key

- **FIDO Alliance launches an effort to standardise Phone Number Possession Verification (PNPV) as a replacement for SMS OTPs** — A new subgroup of the FIDO2 Technical Working Group will standardise a protocol in which the carrier gives a cryptographic attestation that the user holds a number. It combines this with zero-knowledge proofs and gives each service a stable identifier unique to it, with optional disclosure of the number. It starts from Google's Android work and aims to work across iOS, Android and the web, coordinating with the W3C, the Linux Foundation and carriers. Andrew Shikiar (CEO): "SMS one-time passcodes are one of the most exploited weak points in online security today." This is a standards path for the "phone possession" factor that banks still lean on for step-up and recovery.
  - Source: https://fidoalliance.org/fido-alliance-launches-effort-to-end-industry-reliance-on-phishable-sms-otps/ (FIDO, as linked; not fetched)
  - Source: https://www.financialcontent.com/article/bizwire-2026-12-3-fido-alliance-launches-effort-to-end-industry-reliance-on-phishable-sms-otps (Business Wire syndication)
  - Source: https://idtechwire.com/fido-alliance-takes-aim-at-sms-codes-with-plan-for-carrier-backed-phone-number-verification/
  - Date: 2026-12-03
  - Drafting caution: This is a working-group launch, not a published standard, and there is no timeline. Don't say FIDO is "phasing out SMS". The Business Wire original returned 403, so the quote is from ID Tech. Taiwan's FSC SMS-to-biometrics move was covered 12-01.

### Pillar 10: ZKPs in practice

- **Mercari verifies the smartphone My Number Card through the Digital Credentials API to protect account and passkey recovery** — Japan's largest flea-market app now asks users to present the My Number Card on their phone, approved with the device's biometrics, when recovering or resetting an account or passkey. Mercari says passkey-registered users passed 15 million in November and plans to extend the check to more flows. It is a live consumer deployment of the W3C Digital Credentials API with a government credential and selective attribute disclosure, aimed squarely at the recovery gap that passkeys leave open.
  - Source: https://about.mercari.com/press/news/articles/20261203_dcapi/ (Mercari release, as linked; not fetched)
  - Source: https://idtechwire.com/mercari-adds-smartphone-my-number-card-checks-to-stop-passkey-recovery-fraud/
  - Date: 2026-12-03
  - Drafting caution: The "selective disclosure" detail is from ID Tech's summary. Read the Mercari release (Japanese) for which attributes are requested before claiming minimal disclosure. Mercari appeared in the 10-16 delta only as a Passkey Index contributor.

### Pillar 11: Age assurance & privacy attributes

- **Apple adds selfie-based age estimation to iOS 27.2 for adult confirmation in Australia, Brazil, Singapore and the UK** — This sits alongside the existing credit-card and government-ID options. Apple says the selfie isn't accessible to anyone, "not even Apple", and is deleted after the age is confirmed. Apple applies age confirmation in six places: these four plus South Korea and Texas. Debit and gift cards aren't accepted, and passport scans are limited to the four countries plus Texas. With the UK under-16 social media rules coming, the OS vendor is now offering facial age estimation itself, which squeezes standalone age-assurance vendors and pushes the age signal to the device layer.
  - Source: https://support.apple.com/en-us/125666 (Apple Support, as linked; not fetched)
  - Source: https://9to5mac.com/2026/12/02/ios-27-2-introduces-new-age-verification-feature-using-selfie/ (9to5Mac, as linked; not fetched)
  - Source: https://idtechwire.com/iphone-users-in-four-countries-can-now-confirm-theyre-adults-with-a-selfie/
  - Date: 2026-12-02 (first reported) / 2026-12-03
  - Drafting caution: The feature shipped with iOS 27.2 "this fall", and only its discovery is new. Read the Apple Support page before describing where or for what it's used (App Store/account-level adult confirmation, not third-party apps).

---

## Backlog (outside window or off-pillar, not in prior deltas)

- **Colombian police have bought Clearview AI licences since 2024, about COP 6B (~US$1.7M) over four years (El Espectador/CLIP via SECOP records; ID Tech 2026-12-03).** Possible privacy/governance angle. https://idtechwire.com/colombian-police-have-been-buying-clearview-ai-licenses-since-2024-contract-records-show/
- **FCA Financial Crime Guide consultation CP26/38 lists APP-fraud indicators including changes in behavioural biometrics and negative Confirmation of Payee results; feedback is due 2026-12-24.** Published in October and not found in prior deltas. https://www.fca.org.uk/publication/consultation/cp26-38.pdf

---

## Watch items (next 7–30 days)

- **2026-12-07:** FIDO Hong Kong Seminar.
- **2026-12-08:** Singapore CCS consultation on Amadeus–IDEMIA closes. UK passport NDA deadline.
- **2026-12-08–09:** Future Identity Festival / FTT Fintech Festival, Austin.
- **2026-12-10:** DHS S&T "Human Digital Twins Verification" SBIR opens. UK passport bidder briefing.
- **2026-12-14 (indicative):** PSD3/PSR plenary vote.
- **December:** PSR consultation on APP reimbursement refinements (planned).
- **Mid-December:** Germany i-Kfz digital driving licence go-live.
- **2026-12-17:** Florida ID.me mandate for SNAP/TANF/Medicaid begins.
- **2026-12-19:** US State Department CLOUD Act deadline for diplomats.
- **2026-12-22:** Costa Rica TSE holiday closure, the practical cutoff for verifier licences before the 2027-01-01 IDC acceptance mandate.
- **2026-12-24:** EUDI wallet availability deadline (20 days). FCA CP26/38 feedback due.
- **2027-01-01:** Costa Rica IDC acceptance mandatory.
- **2027-01-02:** Germany d-you EUDI wallet expected launch (subject to the BSI assessment).
- **2027-01-05:** IDV firms' responses due to the US congressional letters.
- **Pending/overdue:** AMLA SDD roundtable output; Czech Valetka signing; formal endorsement of the roadworthiness deal.

---

## Summary

- **Findings by pillar:** Banking 1 | Orchestration 0 | EUDI 3 | KYC/AML 1 | Onboarding 1 | IDV 1 | Fraud 0 | Mobile trust 0 | Passwordless 1 | ZKP 1 | Age assurance 1 | **Total: 10 across 8 pillars**
- **Override-worthy:** FIDO PNPV (SMS OTP replacement); EU roadworthiness deal makes the EUDI Wallet the default for vehicle registration; Mercari DC API recovery; ECON PSD3/PSR Dec 1 endorsement (Dec 14 plenary is the final gate)
- **Delta path:** `research/2026-12-04-cycle-delta.md`
