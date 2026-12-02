# Cycle Delta — 2026-12-02

Window: 2026-11-30 → 2026-12-02 (last 48 hours, Wednesday run)

## Provenance notes

- The worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. The brand brief, pillar guides and baseline could not be fetched. Deduplication was done against the GitHub copies of the Aug–Dec 2026 deltas (latest: 2026-12-01).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-02-cycle-delta.md`
- About 15 web searches across all 11 pillars, plus article-level checks on each finding. Nearly everything in the window was published on 2026-12-01. Nothing dated 2026-12-02 had been indexed at run time.

---

## Override-worthy this cycle

1. **Four vendors (Oscilar, SEON, Vouched, SailPoint) ship "Know Your Agent" controls on the same day, and Oscilar's data shows 15% of AI-agent sessions carry no identifying header or signature.** Account:. Angle: "KYA has gone from a conference slide to a SKU in one quarter. But every launch bolts agent checks onto an existing fraud or access tool. The question nobody is answering: whose identity is the agent carrying, and who verified it?"
2. **Visa closes its $2.4B BioCatch acquisition. Behavioural biometrics is now part of a card network's value-added services.** Account: / company. Angle: "When the network owns the fraud signal, the bank is a data source, not the decision-maker. Orchestration matters more when the best signals sit with someone else."
3. **Spain's first national vote with the MiDNI digital ID: QR codes took up to 4 minutes, after €7M of rented verifiers and a Supreme Court challenge.** Account: company. Angle: "A digital ID is only as good as the verification moment. 61,603 readers, under 5% adoption, and the bottleneck was still the handshake at the table."

---

## New findings

### Pillar 1: Banking & Payments

- **European and Asian banks raise "data repatriation" spending as Washington pushes back on digital-sovereignty rules** — Reuters (2026-11-30) reports banks increasing sovereign-cloud spending. Everpure projects repatriation spend rising 51% a year to an average of $196M per bank by 2029. Separately, a 2026-11-23 cable from Secretary of State Rubio, reviewed by Reuters, tells US diplomats to counter objections to the CLOUD Act by 2026-12-19, naming France's SecNumCloud and the EU's proposed Cloud and AI Development Act. Biometric Update links this to identity procurement: the Netherlands blocked Kyndryl's acquisition of Solvinity, which supports DigiD (ban reaffirmed 2026-10-13, per Kyndryl's SEC filing). For an identity vendor selling to EU banks, data-residency and non-US-control questions are moving into RFPs.
  - Source: https://www.biometricupdate.com/202612/us-defense-of-cloud-act-puts-digital-id-procurement-in-focus
  - Source: https://www.reuters.com/legal/litigation/european-asian-banks-boost-spending-data-repatriation-loosen-dependence-us-2026-11-30/ (as linked; not fetched)
  - Source: https://www.reuters.com/legal/litigation/rubio-tells-diplomats-defend-us-data-access-law-concern-over-american-reach-2026-11-30/ (as linked; not fetched)
  - Date: 2026-11-30 (Reuters) / 2026-12-01 (Biometric Update analysis)
  - Drafting caution: The $196M figure is an Everpure projection, a vendor estimate. Reuters is paywalled. Cite it as "Reuters reported". The CLOUD Act appeared in the 2026-09-08 delta in another context; the cable and the bank spending figures are new.

### Pillar 2: Identity orchestration

- **Oscilar, SEON, Vouched and SailPoint all ship AI-agent ("Know Your Agent") controls inside existing fraud and access tools on 2026-12-01** — Oscilar's Agentic Intelligence found 198,538 agent sessions among 53.3M monitored web sessions between 2026-09-01 and 2026-10-22, and 15% of them had no identifying header or signature. SEON now lets businesses approve trusted agents in real time instead of blocking them. Vouched put more than 100 "Know Your Agent" signals on the FICO Marketplace to verify the human behind an agent. SailPoint made its AWS AgentCore integrations (Agentic Fabric) generally available. Four same-day launches show agent verification being absorbed into the existing fraud and IAM stack rather than appearing as a separate category. That is an orchestration problem: which human, which delegation, and which assurance level sit behind each agent call.
  - Source: https://idtechwire.com/new-launches-from-oscilar-seon-vouched-and-sailpoint-put-ai-agent-checks-inside-existing-fraud-and-access-tools/
  - Source: https://www.financialcontent.com/article/bizwire-2026-12-1-oscilar-launches-agentic-intelligence-to-bring-know-your-agent-into-real-time-risk-decisions (Oscilar release)
  - Source: https://www.vouched.id/learn/vouched-joins-fico-marketplace-to-help-enterprises-verify-the-humans-behind-ai-agents (Vouched)
  - Source: https://www.prnewswire.com/news-releases/sailpoint-collaborates-with-aws-to-secure-and-govern-ai-agent-identities-in-real-time-302953375.html (SailPoint)
  - Date: 2026-12-01
  - Drafting caution: The 15% and 198,538 figures are Oscilar's own data from its customer base. Oscilar's earlier coverage was in the 2026-10-28 delta; this launch is new.

- **Visa completes its $2.4B cash acquisition of BioCatch** — The deal, agreed in August with Permira-advised funds and other shareholders, has closed, earlier than the fiscal Q2 2027 timing Visa gave at signing. BioCatch's behavioural biometrics join Visa's Value-Added Services. BioCatch is used by more than 400 financial institutions and analyses more than 3,000 data points per session across 20B sessions a month, covering more than 760M users on 1.8B devices. Visa's Andrew Torre and BioCatch CEO Gadi Mazor say modelling will be combined "over the coming months". A card network now owns one of the main session-level fraud signals that banks have used in their own orchestration stacks.
  - Source: https://corporate.visa.com/en/sites/visa-perspectives/newsroom/visa-completes-biocatch-acquisition.html (Visa newsroom, as linked)
  - Source: https://idtechwire.com/visa-completes-2-4-billion-acquisition-of-biocatch/
  - Date: 2026-12-01 (reported; exact closing date not stated)
  - Drafting note: The August deal announcement is in many prior deltas. Only the completion is new.

### Pillar 3: EUDI / eIDAS2

- **Spain's first nationwide vote with the MiDNI digital ID: QR verification delays of up to 4 minutes, after a Supreme Court challenge and €7M of rented readers** — On 2026-11-29, voters using only the MiDNI app waited up to four minutes for the QR code that polling officials had to scan. The Interior Ministry, as reported by EFE, says the National Police fixed the issue by late morning. The Junta Electoral Central had lifted its suspension of MiDNI on 2026-11-05 after the ministry rented 61,603 verification devices for just over €7M. Iustitia Europa challenged this, and on 2026-11-18 the Supreme Court gave the ministry two days to certify the devices. About 1.75M Spaniards had activated the digital ID before the vote, fewer than 5% of eligible voters. Spain is one of the member states whose EUDI rollout builds on the national eID, and the vote is a live-fire test of in-person verification of a mobile credential at scale, 22 days before the 2026-12-24 wallet deadline.
  - Source: https://www.biometricupdate.com/202612/spains-nationwide-digital-id-voting-debut-exposes-the-cost-of-tighter-verification
  - Source: https://efe.com/espana/2026-11-29/dni-digital-voto-elecciones-29n/ (EFE, as linked; not fetched)
  - Date: 2026-11-29 (vote) / 2026-12-01 (analysis)
  - Drafting caution: Earlier MiDNI/JEC stages may be in the 2026-11-09 to 11-23 deltas (Spain appears there). Check the angle doesn't repeat them. The voting-day delays are new.

### Pillar 4: KYC / AML compliance

(no new material. No AMLA, FATF, FinCEN, FCA or national AML enforcement action found for 2026-11-30 → 12-02. AMLA's SDD roundtables were due to finish today, 2026-12-02; no output published yet.)

### Pillar 5: Customer onboarding

- **South Korea's cabinet lets mobile subscribers activate phone lines with two private authentication methods instead of a mandatory face scan** — The amendment to the Enforcement Decree of the Telecommunications Business Act, approved on 2026-12-01, takes effect on 2026-12-03 and applies in full from March 2027. Subscribers can combine two methods such as SMS, a one-won bank-account check, a credit card or the PASS app, and government mobile IDs remain valid on their own. Voice-phishing cases fell to 8,584 in the first eight months of 2026, from 16,765 a year earlier. Carriers must end a retail outlet's contract if fraudulent contracts reach 0.05% over six months. A regulator is backing away from a single biometric gate in high-volume onboarding in favour of combined signals, while holding outlets to a fraud-rate threshold.
  - Source: https://idtechwire.com/south-korea-approves-alternatives-to-face-scans-for-mobile-phone-activation/
  - Source: https://www.itdaily.kr/news/articleView.html?idxno=243362 (IT Daily, Korean; as linked)
  - Date: 2026-12-01
  - Drafting caution: No Ministry of Science and ICT release has been found. Check msit.go.kr before citing the 0.05% threshold. Korea's original face-verification requirement may be in Oct 2026 deltas; only the cabinet amendment is new.

- **Australia's government Digital ID System (myID) opens to businesses and private providers as scheduled** — Organisations can now apply for one of four roles. Business fees apply from 2027-01-01. The 2026–27 budget allocates AUD 654.3M over four years, and the system handled more than 113M verified transactions in the 12 months to 2026-04-30. Using it to verify customers is optional for businesses.
  - Source: https://idtechwire.com/australia-opens-its-government-digital-id-system-to-businesses-and-private-providers/
  - Date: 2026-12-01
  - Drafting note: This was a watch item in the 2026-11-27 → 12-01 deltas. The opening is now confirmed, and the budget and transaction figures are new.

### Pillar 6: Identity verification (IDV)

- **UK Home Office opens a fourth market-engagement round for the passport contract, worth up to £575M** — The contract is estimated at £400M–£575M excluding VAT, and the incumbent is Thales. It would run from 2028-08-01 to 2040-07-31. Bidders must submit an NDA by 2026-12-08, a briefing follows on 2026-12-10 and the tender notice is expected on 2027-01-18. The physical document is still the root credential behind NFC chip-reading IDV, including GOV.UK One Login's Signicat NFC component (2026-11-27 delta).
  - Source: https://idtechwire.com/uk-opens-fourth-supplier-round-for-passport-contract-worth-up-to-575-million/
  - Date: 2026-12-01
  - Drafting caution: This came from the ID Tech digest summary, and the Find a Tender notice was not fetched. Check the notice on find-tender.service.gov.uk before citing the dates.

### Pillar 7: Fraud / Deepfakes

(no new material. No new Sumsub, iProov, Veriff, Onfido or Entrust report found for 2026-11-30 → 12-02. A Biometric Update piece on UK performers seeking rights over deepfakes of their likeness (2026-12-01) is off-pillar for bank fraud and was not included.)

### Pillar 8: Mobile trust & app security

(no new material. No new banking-malware disclosure found for 2026-11-30 → 12-02. Flying Eagle/Godfather Tech was covered in the 2026-11-27 delta.)

### Pillar 9: Passwordless / split-key

(no new material. No FIDO Alliance publication or regulator OTP-sunset announcement found for 2026-11-30 → 12-02. The Taiwan FSC target was covered on 2026-12-01.)

### Pillar 10: ZKPs in practice

- **ONEPROOF launches Reader Auth PKI and an open trust list (RICAL) for mobile driver's licence readers** — ONEPROOF, based in Chicago, now runs a managed PKI that issues certificates to mDL readers, plus a signed Reader Identity Certificate Authority List that qualifying certificate authorities can join. It is aligned with the draft second edition of ISO/IEC 18013-5. Reader authentication is optional under the 2021 edition. Certificates renew annually, and keys are held in HSMs. The services are included with active ONEPROOF licences. Reader authentication is what lets a holder's wallet know who is asking before it releases attributes. It is the verifier-side prerequisite for meaningful selective disclosure and an mDL equivalent of the EUDI relying-party registration certificates.
  - Source: https://www.prnewswire.com/news-releases/oneproof-launches-reader-trust-services-for-mobile-drivers-licenses-a-managed-reader-auth-pki-and-an-open-rical-302952631.html
  - Source: https://idtechwire.com/oneproof-launches-certificate-service-and-open-trust-list-for-mobile-drivers-license-readers/
  - Date: 2026-12-01
  - Drafting note: Check the "draft second edition" status of ISO/IEC 18013-5 before describing reader authentication as becoming mandatory.

- **North Carolina delays its NC Wallet mobile ID from December 2026 to spring 2027** — NCDMV pushed the launch back, as reported by WXII, and Apple, Google and Samsung wallet support follows later in 2027. At launch it will be accepted at more than 250 airports, and the physical card stays. This is another US mDL slipping behind schedule.
  - Source: https://idtechwire.com/north-carolina-delays-nc-wallet-mobile-id-launch-to-spring-2027/
  - Date: 2026-12-01
  - Drafting caution: Low priority. The only underlying source is WXII local TV.

### Pillar 11: Age assurance & privacy attributes

- **Big Brother Watch/YouGov poll: 52% of social media users would be unlikely to stay on their main platform if asked to upload a passport or driving licence; 73% don't trust third-party age checkers with their documents** — The sample was 2,155 UK social media users. Biometric Update argues the campaign overstates the risk, because Ofcom names several age-assurance methods capable of high effectiveness and only photo-ID upload requires an identity document at the point of check. The poll arrives as the UK prepares under-16 social media restrictions. The finding that users accept age checks but not document uploads makes the case for privacy-preserving age attributes ("over 16 = yes") over document-based checks.
  - Source: https://bigbrotherwatch.org.uk/wp-content/uploads/2026/11/Polling-for-publication.pdf (poll PDF)
  - Source: https://www.biometricupdate.com/202612/how-big-brother-watch-turned-an-age-check-into-a-social-media-exodus
  - Date: 2026-12-01 (analysis); the poll was published in November 2026, exact date not confirmed
  - Drafting caution: Big Brother Watch is a campaign group. Report the poll's question wording as published, and check the fieldwork dates in the PDF before citing it.

---

## Backlog (outside window, not in prior deltas)

- **UK PM rules out joining the EU Digital Identity Wallet (Hansard, 2026-11-23); UK–EU Digital Partnership announced 2026-11-20, to launch in early 2027, covering wallets/credentials and trust services.** Strong material on UK–EU interoperability without membership. https://www.biometricupdate.com/202611/uk-rules-out-joining-eu-digital-identity-wallet-as-digital-partnership-takes-shape. Primary source: https://hansard.parliament.uk/Commons/2026-11-23/debates/3F3236A5-D1ED-4FD0-8678-B7950D74FD7B/details
- **Andorra sets 16 as the minimum age for social media accounts (General Council, 2026-11-26; reported 2026-12-01).** https://www.biometricupdate.com/202612/andorra-sets-16-years-as-minimum-age-for-having-a-social-media-account
- **IBIA letter (2026-11-20) opposing NYC Int. 213-A, which would ban consensual biometric customer authentication in public accommodations.** https://www.biometricupdate.com/202612/ibia-urges-new-york-city-to-preserve-opt-in-biometric-authentication

---

## Watch items (next 7–14 days)

- **2026-12-02 (today):** AMLA SDD roundtables conclude. Watch for an output summary.
- **2026-12-03:** South Korea's phone-activation decree takes effect.
- **Ongoing:** Czech eDoklady restoration and attribution. Check for a DIA update.
- **Overdue:** Czech Valetka concession signing (expected 2026-11-30). Still no confirmation.
- **2026-12-08:** Singapore CCS consultation on Amadeus–IDEMIA Public Security closes. The UK passport contract NDA is also due.
- **2026-12-08–09:** Future Identity Festival, Austin.
- **2026-12-10:** DHS S&T "Human Digital Twins Verification" SBIR opens. UK passport bidder briefing.
- **2026-12-14 (indicative):** PSD3/PSR Parliament second-reading vote.
- **Mid-December:** Germany i-Kfz digital driving licence goes live.
- **2026-12-17:** Florida ID.me mandate for SNAP/TANF/Medicaid begins.
- **2026-12-19:** Deadline in the US State Department cable for diplomats to raise CLOUD Act objections with foreign counterparts.
- **2026-12-24:** EUDI wallet availability deadline (22 days).
- **2027-01-05:** IDV firms' responses due to the US congressional letters.

---

## Summary

- **Findings by pillar:** Banking 1 | Orchestration 2 | EUDI 1 | KYC/AML 0 | Onboarding 2 | IDV 1 | Fraud 0 | Mobile trust 0 | Passwordless 0 | ZKP 2 | Age assurance 1 | **Total: 10 across 7 pillars**
- **Override-worthy:** Same-day KYA launches from four vendors; Visa closes BioCatch; Spain's MiDNI voting debut
- **Delta path:** `research/2026-12-02-cycle-delta.md`
