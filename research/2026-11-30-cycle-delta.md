# Cycle Delta — 2026-11-30

Window: 2026-11-27 → 2026-11-30 (last 72 hours — Monday run covering the weekend)

## Provenance notes

- Worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042` on every path, including `/health`. Brand brief, pillar guides and baseline could not be fetched. Deduplication was done against the GitHub copies of the Oct–Nov 2026 deltas (latest: 2026-11-27).
- **Delta written to GitHub** (worker unavailable): `research/2026-11-30-cycle-delta.md`
- About 20 web searches across all 11 pillars, plus source checks on each finding. Most items in this window were published on 2026-11-27, after the 2026-11-27 run. Nothing new was found for 2026-11-28 → 30 (weekend).

---

## Override-worthy this cycle

1. **Hopae briefing note: banks can use intermediaries to verify EUDI Wallet credentials for AMLR-compliant remote onboarding.** Account:. Angle: "Banks won't each build an EUDI Wallet verifier. The relying-party layer becomes an orchestration market, and the December 2027 acceptance deadline is when it gets priced."
2. **Persona: selfies missing camera sensor metadata fail verification at 3x the normal rate, and 75% of injection attacks don't use AI-generated faces.** Account: company. Angle: "Everyone is staring at the deepfake. The real tell is the pipe it came through."

---

## New findings

### Pillar 1: Banking & Payments

(no new material. No EBA, AMLA, ECB, FCA/PSR or DORA publication found 2026-11-27 → 30. PSD3/PSR plenary is still indicative for 2026-12-14.)

### Pillar 2: Identity orchestration

- **Authsignal launches Flows, a no-code builder for customer and AI-agent authentication journeys** — The New Zealand authentication platform added a visual builder on top of its rules engine. Apps start a journey with a Start Flow API and confirm the result with a Verify Flow API, so step-up logic moves out of application code. It sits on top of existing identity providers instead of replacing them. Founder Justin Soong framed the launch around AI agents acting for customers. Authsignal says it handles more than 12M authentication events a month across 17 countries. This is another "orchestration as a layer over the IdP" launch, with agentic authentication as the selling point.
  - Source: https://idtechwire.com/authsignal-launches-flows-a-no-code-builder-for-authentication-journeys/
  - Date: 2026-11-27
  - Drafting caution: The only underlying source is SecurityBrief NZ. No Authsignal press release is linked, so check authsignal.com before quoting the figures.

### Pillar 3: EUDI / eIDAS2

- **Hopae publishes a briefing note on intermediaries verifying EUDI Wallet credentials for bank remote onboarding** — The 17-page note is the first in a series, written by digital identity lawyer Richard Oliphant. It sets out how banks can rely on intermediaries to verify EUDI Wallet presentations for AMLR remote onboarding. AMLR applies from 2027-07-10, and regulated private relying parties must accept EUDI Wallets by 2027-12-24. Hopae is targeting Luxembourg QTSP registration in Q1 2027 so it can issue qualified address attestations (QEAAs). This is the clearest vendor framing so far of a relying-party/verifier intermediary market between the wallet and the bank, which is the layer Ditto plays in.
  - Source: https://www.biometricupdate.com/202611/hopae-pitches-eudi-wallet-intermediaries-for-bank-onboarding
  - Date: 2026-11-27
  - Drafting note: Hopae is a competitor-adjacent vendor. Use it as evidence that the market is forming, not as an endorsement.

- **Germany's digital driving licence goes live in the i-Kfz app from mid-December; the Bundesrat puts the d-you EUDI Wallet at 2027-01-02** — The licence is valid only in Germany at first. Until the app can show the holder's photo, drivers must still carry an ID card or passport. The Bundesrat rollout summary gives no date for adding the licence to d-you. This means Germany's national credential is launching in a separate app days before its EUDI Wallet. Heise argues d-you is the one that matters.
  - Source: https://www.biometricupdate.com/202611/digital-driving-license-to-debut-in-germanys-i-kfz-app-in-december
  - Date: 2026-11-27
  - Drafting note: This misses the 2026-12-24 EU wallet deadline by about a week. Germany joins Romania (2027-01-14 public launch) in the "just after the deadline" group.

- **Greece expects to launch GReID, a hardware-bound eID in the GOV.GR Wallet, in early 2027 after notifying it under eIDAS** — GReID is notified at Levels of Assurance Substantial and High (High adds a remote QSCD and a separate PIN). It replaces TAXISnet username/password logins with a smartphone-bound multifactor credential. Notification means other member states must accept it for cross-border public services.
  - Source: https://www.biometricupdate.com/202611/greece-plans-early-2027-launch-for-digital-id-that-works-across-eu-borders
  - Date: 2026-11-27
  - Drafting caution: The 2026-11-04 notification date comes from a vendor case study (SpearIT), not an EU or Greek government source. Check the Commission's list of notified eID schemes before citing it.

### Pillar 4: KYC / AML compliance

(no new material. AMLR timelines feature in the Hopae item under Pillar 3.)

### Pillar 5: Customer onboarding

- **Florida will require ID.me verification for SNAP, TANF and Medicaid applications and renewals from 2026-12-17** — Current recipients are not removed straight away; they must verify at their next recertification. Verification uses a smartphone, government ID, SSN and a video selfie, with an assisted "Trusted Referee" video call as the fallback. ID.me holds nearly $15M in Florida state contracts. Tampa advocates raised concerns about access for people without smartphones. Combined with the congressional letters to ID.me in the 2026-11-27 delta, this shows the tension between mandated single-vendor IDV for benefits and inclusion.
  - Source: https://idtechwire.com/florida-to-require-id-me-verification-for-snap-medicaid-and-cash-assistance/
  - Date: 2026-11-27
  - Drafting caution: The only underlying source is Bay News 9. Find the Florida DCF notice before citing the start date.

### Pillar 6: Identity verification (IDV)

- **Persona: selfies missing camera sensor metadata fail verification at more than 3x the normal rate** — Persona studied more than 7M selfie verifications in one month across 50 organisations facing heavy injection attacks. 26% of the 202,360 selfies without sensor metadata failed, against 8% of normal submissions. 21.4% got high-risk liveness results, against 0.79%. Persona's H1 2026 data puts injection attacks at about 14% of fraud attempts, and 75% of those did not use AI-generated selfies. Persona warns against rejecting on missing metadata alone, because some legitimate devices omit it. The takeaway is that device and capture-pipeline integrity is a stronger signal than judging what the face looks like.
  - Source: https://www.biometricupdate.com/202611/persona-links-missing-camera-metadata-to-higher-selfie-verification-failure-rates
  - Date: 2026-11-27
  - Drafting caution: This is vendor research from a competitor. Cite it as "Persona's data" and keep Persona's own caveat about legitimate devices.

### Pillar 7: Fraud / Deepfakes

(no new material. See the Persona injection-attack item under Pillar 6.)

### Pillar 8: Mobile trust & app security

(no new material. No new banking-malware disclosure found 2026-11-27 → 30.)

### Pillar 9: Passwordless / split-key

- **MobiKwik's Zaakpay adds Visa Payment Passkey, replacing SMS OTP with on-device biometrics or PIN at Indian online checkout** — The integration is built on FIDO standards and follows Visa Payment Passkey rollouts with Checkout.com and Adyen. It sits under the RBI's September 2025 authentication directions, in force since 2026-04-01, which require two factors, one of them dynamic, for card-not-present payments. This is evidence that OTP replacement is now moving through payment gateways, not only through large issuers.
  - Source: https://idtechwire.com/mobikwiks-zaakpay-adds-visa-payment-passkey-for-online-checkout-in-india/
  - Date: 2026-11-27
  - Drafting caution: The only underlying source is The Paypers. No Visa or MobiKwik release is linked.

### Pillar 10: ZKPs in practice

(no new material. EUDI ARF Iteration 6 is still expected in early January 2027.)

### Pillar 11: Age assurance & privacy attributes

- **Australia's Senate passes the Digital Duty of Care bill, with fines of up to 5% of global revenue and a private right of action; Ofcom and eSafety to sign an enforcement MoU** — The Greens amendments that Labor accepted raised the maximum penalty from a flat A$109.2M to 5% of global revenue (BiometricUpdate/Philippines coverage says "whichever is higher"). They also added a private right of action and made platforms treat infinite scroll, autoplay and gamification as safety risks. The Coalition voted against. The bill goes back to the House of Representatives, and duties start after a 12-month transition. Ofcom's Melanie Dawes and eSafety's Julie Inman Grant were due to sign a cooperation MoU the same week, ahead of the UK's under-16 social media restrictions.
  - Source: https://idtechwire.com/australias-senate-passes-digital-duty-of-care-bill-as-ofcom-and-esafety-sign-cooperation-pact/
  - Source: https://www.biometricupdate.com/202611/australia-passes-digital-duty-of-care-with-fines-tied-to-global-revenue
  - Date: 2026-11-27 (reported; exact Senate vote date not stated)
  - Drafting caution: Check the vote date and the final penalty wording on aph.gov.au. The bill still needs House agreement to the Senate amendments, so don't call it law.

- **Philippines DICT signs a child-safety MoU with Meta while officials weigh using PhilSys national ID for privacy-preserving age checks** — The MoU covers child protection, age-appropriate experiences, scams, impersonation and deepfakes. The Philippine Statistics Authority has suggested PhilSys could support age assurance, and Roblox agreed in August to add PhilSys to its age-assurance stack. Together with Smart's PhilSys selfie checks for SIM registration (2026-11-27 delta), PhilSys is becoming a general-purpose attribute source.
  - Source: https://www.biometricupdate.com/202611/philippines-signs-meta-safety-pact-as-it-weighs-national-id-for-age-checks
  - Source: Philippine News Agency (pna.gov.ph), as cited in the article
  - Date: 2026-11-27

---

## Backlog (outside window, not in prior deltas)

- **NIST FATE age-estimation update (2026-11-06; BiometricUpdate analysis 2026-11-26):** Only idemia-003 keeps every tested false-positive rate below 1% across 10 threshold combinations, and rankings change by use case. https://www.biometricupdate.com/202611/nist-age-estimation-results-show-why-rankings-change-by-use-case
- **Vietnam passes the Law on Electronic Identification and Authentication (2026-11-20; in force 2027-07-01):** Requires risk-tiered eID verification for high-risk accounts (social media, ecommerce, banking). Source: THINK Digital Partners roundup 2026-11-30. Find a primary source before using.
- **Kenya eCitizen 740GB breach claim (claim 2026-11-22; BiometricUpdate 2026-11-27):** Unconfirmed. It allegedly includes about 600GB of KYC documents and access to eCitizen's OAuth/SSO. Hold it until the government confirms.

---

## Watch items (next 7–14 days)

- **2026-11-30 (today):** Israel draft digital ID strategy consultation closes. The drafter window has now passed unless a post goes out today.
- **2026-11-30:** Czech DIA expected to sign the Valetka concession. No signing confirmation found as of this run.
- **2026-12-01:** Australia myID opens to private-sector providers (accepted applicants go on the AGDIS Register; business charging from 2027-01-01 at the latest).
- **2026-12-02:** AMLA SDD roundtables conclude.
- **2026-12-08:** Singapore CCS consultation on Amadeus–IDEMIA Public Security closes.
- **2026-12-10:** DHS S&T "Human Digital Twins Verification" SBIR solicitation opens (proposals due 2027-01-20).
- **2026-12-14 (indicative):** PSD3/PSR Parliament second-reading vote.
- **Mid-December:** Germany i-Kfz digital driving licence goes live.
- **2026-12-17:** Florida ID.me mandate for SNAP/TANF/Medicaid begins.
- **2026-12-22:** Romania RO Wallet v1 MVP certification and limited beta (public launch 2027-01-14).
- **2026-12-24:** EUDI wallet availability deadline (24 days).
- **2027-01-02:** Germany d-you EUDI Wallet launch (per Bundesrat).
- **2027-01-05:** IDV firms' responses due to the US congressional letters.

---

## Summary

- **Findings by pillar:** Banking 0 | Orchestration 1 | EUDI 3 | KYC/AML 0 | Onboarding 1 | IDV 1 | Fraud 0 | Mobile trust 0 | Passwordless 1 | ZKP 0 | Age assurance 2 | **Total: 9 across 6 pillars**
- **Override-worthy:** Hopae on EUDI Wallet intermediaries for bank onboarding; Persona camera-metadata injection-attack data
- **Delta path:** `research/2026-11-30-cycle-delta.md`
