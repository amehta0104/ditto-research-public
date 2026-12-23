# Cycle Delta — 2026-12-23

Window: 2026-12-21 → 2026-12-23 (48 hours, Wednesday run)

## Provenance notes

- The worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. The brand brief, pillar guides and baseline could not be fetched. Deduplication was done against the GitHub copies of the Nov–Dec 2026 deltas (latest: 2026-12-22).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-23-cycle-delta.md`
- About 17 web searches, plus fetches of the ID Tech digest for 2026-12-22, the ID Tech homepage, two Biometric Update articles and article-level fetches for each finding. Everything in window was published on 2026-12-21 or 2026-12-22. Nothing dated 2026-12-23 had been indexed at run time, and the ID Tech digest for 2026-12-23 returned 404.
- **Run-over:** The JMLSG consultation is dated 2026-12-18 on jmlsg.org.uk but was first reported on 2026-12-22 and is in no prior delta, so it is included.
- **Checked, not counted:** Fórum Pix's 2027 real-time fraud-probability indicator dates from 2026-11-26 and is in the 2026-12-08 delta. The EU Business Wallets political agreement (Cyprus Mail, 2026-12-19) is already tracked as "formal adoption pending". There was no Poland Senate vote on the EUDI wallet bill and no Commission statement on wallet availability at run time. Off-pillar: CBP three-row exit cameras RFI, ICE licence-plate data, BND biometric searches, ICO/B&M/Facewatch, Digi Yatra 125M journeys, Acheter-Louer.fr's 10% stake in Talao, and micro1–OpenHands (agent orchestration, not identity).

---

## Override-worthy this cycle

1. **JMLSG proposes that UK banks can use DVS-certified digital ID without it counting as outsourcing or Regulation 39 reliance, but the firm "remains responsible", must re-check the register, and should add a binding check such as face match with liveness.** Account: company /. Angle: "Certification doesn't move liability. The bank still owns the identity decision, so it needs to see the assurance level, the evidence and the provider's register status for every check it consumes."
2. **The AU10TIX breach widens: Saxo Bank and Payoneer told customers that ID copies and selfies were viewed or downloaded, FXCM dropped its IDV provider, and a proposed class action was filed in Texas.** Account: company. Angle: "One vulnerability in one IDV platform reached several regulated firms' customers. Concentrated selfie-plus-passport stores are a systemic risk. Verify once, then stop holding the document."
3. **A Texas judge rules that TikTok violated the SCOPE Act because Family Pairing never verified the parent's identity or relationship to the child.** Account: company. Angle: "Age assurance gets the attention, but the court went after the other half: proving who the adult is and that they hold authority over the child. Delegated authority is an identity problem, whether it's a parent or an AI agent."

---

## New findings

### Pillar 1: Banking & Payments

- **NRW.BANK extends its tender for about 28,000 customer identity checks after receiving no bids. Scope covers video ident, eID and the EUDI Wallet, and excludes AutoIdent** — The German state development bank moved the bid deadline to 2027-01-15 in a TED amendment published on 2026-12-22, after no offers came in before the original deadline. The contract covers customers and people acting on their behalf over seven years, with an initial term to 2031-01-15 and automatic one-year renewals to January 2034. In scope: video identification (already in use), electronic ID and the European Digital Identity Wallet. The bank has ruled out automated video identification (AutoIdent), and PostIdent is not included. The provider runs checks on its own system and returns identity data and a verification record for later import into the bank's KYC software. The bank keeps audit rights and AML responsibility. Scoring is 30% price and 70% quality. A public bank is writing the EUDI Wallet into a seven-year IDV procurement and still drew zero bids at first.
  - Source: https://idtechwire.com/nrw-bank-extends-bid-deadline-for-28000-customer-identity-checks/
  - Source: https://ted.europa.eu/en/notice/893306-2026/pdf (TED notice, as linked; not fetched)
  - Date: 2026-12-22
  - Drafting caution: The TED notice was not fetched. Confirm the AutoIdent exclusion and the 2027-01-15 date there before citing. Don't speculate about why there were no bids.

### Pillar 2: Identity orchestration

- **Airia binds every model and tool call to a verified AI-agent identity with a named owner, and signs agent-to-agent handoffs** — Agents are verified through Microsoft Entra ID or Okta, or receive Airia-issued credentials. The release names OAuth 2.0 Token Exchange, ID-JAG and DPoP. Agents get temporary tool access without seeing the underlying credentials. Each delegation between agents is digitally signed, and the receiving agent can only do what it was asked and already has permission for. An agent can be suspended and its delegated authority revoked without disrupting unrelated agents. It is included in all subscriptions and supports agents built with Copilot Studio, LangChain and Claude Code, among others. CEO Kevin Kiley: "As agents delegate work to other agents, enterprises need to know whose authority travels with that work and where it ends." This adds to the agent-delegation thread (Turing workshop, 2026-12-22 delta; Palo Alto–Clutch and Transmit–RainGuard, 2026-12-21 delta). The open question is still where the human principal's verified identity enters the chain.
  - Source: https://idtechwire.com/airia-adds-identity-checks-for-ai-agents-making-tool-calls/
  - Source: https://www.globenewswire.com/news-release/2026/12/21/3425542/0/en/airia-extends-its-ai-control-plane-to-agent-identity.html (release, as linked; returned 403)
  - Date: 2026-12-21
  - Drafting caution: These are vendor claims with no independent testing. Supporting coverage questioned what Airia adds beyond Microsoft's own agent identity.

### Pillar 3: EUDI / eIDAS2

(no new material. Tomorrow, 2026-12-24, is the wallet availability deadline. At run time there was no Commission statement, no published list of certified wallets and no Poland Senate vote. A Polish report of 2026-12-21 says Poland's wallet will be a separate app, "mObywatel Europa". This is low-confidence and was not counted.)

### Pillar 4: KYC / AML compliance

- **JMLSG consults on guidance for firms using DVS-certified digital identity services in customer due diligence (dated 2026-12-18; comments due 2027-02-26)** — The draft covers providers certified under the UK Digital Verification Services Trust Framework and listed on the government register. According to ID Tech's summary of the draft paragraphs:
  - Firms must check that the certification covers the specific service and identity elements they rely on.
  - They must check the register before use and at intervals, and reassess earlier checks if a provider is removed.
  - Using a certified service is neither outsourcing nor reliance on a third party under Regulation 39 of the MLRs, and "the firm remains responsible for being reasonably satisfied as to the customer's identity."
  - Firms can set a minimum confidence level by risk.
  - Firms should add a check linking the online applicant to the claimed identity, such as face matching with liveness detection or a one-time code to a verified phone, and should test presentation-attack detection.
  - Firms must be able to retrieve evidence for the full record-keeping period, even if the provider holds it.

  This is the UK industry guidance that operationalises HMT's 2025 "certified digital ID is suitable" position for banks.
  - Source: https://www.jmlsg.org.uk/consultations/jmlsg-consultation-december-2026/
  - Source: https://www.jmlsg.org.uk/wp-content/uploads/2026/12/DI_paras-5.3.29-5.3.53B_Board-approved.pdf (draft paragraphs on identity checks)
  - Source: https://www.jmlsg.org.uk/wp-content/uploads/2026/12/DI_paras-5.3.85-5.3.89_Board-approved.pdf (draft paragraphs on fraud safeguards)
  - Source: https://idtechwire.com/jmlsg-proposes-guidance-for-uk-banks-using-certified-digital-id/
  - Date: 2026-12-18 (consultation) / 2026-12-22 (reported)
  - Drafting caution: The consultation page and PDFs were not fetched, and the quotes come from ID Tech's summary. Quote from the PDFs before publishing. This is draft guidance, not final.

- **Central Bank of Kuwait pilots a national unified eKYC platform** — The CBK owns the platform and its data. Kuwait Credit Information Network Company (Ci-Net) operates it under central-bank supervision. Institutions can verify identity and update customer information without repeated document requests. Testing covers inter-institution connections and user experience, and services will expand in stages. The release cites Kuwait's 2013 AML/CFT law and FATF recommendations. This is another central bank building shared, reusable KYC infrastructure (compare the UAEKYC hotel link-up in the 2026-12-18 delta).
  - Source: https://www.cbk.gov.kw/ar/cbk-news/announcements-and-press-releases/press-releases/2026/12/202612210730-cbk-announces-the-pilot-launch-of-the-national-unified-electronic-know-your (CBK release, Arabic, as linked; not fetched)
  - Source: https://idtechwire.com/kuwaits-central-bank-begins-testing-national-ekyc-platform/
  - Date: 2026-12-21
  - Drafting caution: No pilot start date or participant list is given.

### Pillar 5: Customer onboarding

- **Brazil: more than 2M digital National Identity Cards (CIN) for children up to age six added to gov.br wallets, after the "Govinho" early-childhood launch** — The federal government announced the figure on 2026-12-21 (Agência Brasil). Govinho, launched by MGI this month under the national early-childhood policy, covers children born from 2019-07-01, and Secretary of Digital Government Rogério Mascarenhas says more than 1M people used it in its first 20 days. That is about 11% of the roughly 18.3M children aged 0–6. A January 2026 Agência Gov piece said the CIN makes it easier for parents to open bank accounts for minors. A government-issued digital credential for minors in the national wallet is a building block for parent-and-child onboarding in Brazilian finance.
  - Source: https://www.acessa.com/noticias/2026/12/346678-numero-de-identidades-digitais-de-criancas-chega-a-2-milhoes-no-pais.html (Agência Brasil, republished)
  - Source: https://idtechwire.com/brazil-reports-over-2-million-downloads-of-childrens-digital-id-cards/
  - Source: https://agenciagov.ebc.com.br/noticias/202601/cin-facilita-vida-de-pais-que-desejam-abrir-conta-bancaria-para-filhos-menores-de-idade (bank-account context, January 2026)
  - Date: 2026-12-21
  - Drafting caution: The figure counts digital CINs added to wallets, not physical issuances. The January 2026 piece also cited about 2M children but described them as up to age four. Don't present the 2M as growth since January without checking.

### Pillar 6: Identity verification (IDV)

- **The AU10TIX breach reaches more regulated firms: Saxo Bank, Payoneer and (unconfirmed) FXCM, plus a proposed class action** — This follows the Coinbase item in the 2026-12-22 delta. AU10TIX's 2026-12-05 security update says unauthorised access was identified on 2026-11-25. The attacker used legitimate verification links issued through one customer account, then exploited a platform vulnerability to reach data of a "limited number" of other customer organisations. AU10TIX has not given counts. Saxo Bank told some customers on 2026-12-11 that ID copies, selfies, signatures and Dutch national ID numbers may have been viewed or downloaded. Payoneer told customers ID copies and selfies were downloaded, mostly between 2026-11-10 and 11-25, per FrenchBreaches. Coinbase's filing reports 17,382 affected Texans. FXCM ended its relationship with an unnamed IDV provider and notified the ICO. Neither FXCM nor Booking.com has confirmed AU10TIX, although AU10TIX lists both as customers or partners. A Booking.com host filed a proposed class action in federal court in Texas on 2026-12-18. A single platform flaw exposed several banks' and fintechs' stored identity documents, making this the strongest concentration-risk case for not retaining raw ID images.
  - Source: https://www.biometricupdate.com/202612/au10tix-breach-exposes-the-risks-of-concentrated-identity-data
  - Source: https://www.au10tix.com/blog/security-incident-update/ (AU10TIX statement, as linked; not fetched)
  - Source: https://oag.ca.gov/ecrime/databreach/reports/sb24-634701 (Coinbase California AG filing, as linked)
  - Date: 2026-12-22 (analysis); underlying disclosures 2026-12-05 → 12-18
  - Drafting caution: Don't name AU10TIX as Booking.com's or FXCM's provider. The Payoneer detail comes via FrenchBreaches (secondary). The class-action claims are untested. Avoid gloating about a competitor. Frame it as a structural risk.

- **Japan's Digital Agency takes Mynaportal-linked systems offline after unauthorised access, suspending online passport applications** — Unauthorised access to two systems linked to Mynaportal (resident applications to local governments, and company set-up procedures) was detected. Both were shut down and cut off on 2026-12-19, and Digital Minister Toshihiro Furukawa disclosed the incident on Tuesday 2026-12-22. Suspended services include online passport applications and the passport-photo tool, moving-out notices, registering a bank account for government payments, electronic family-register certificates and healthcare e-signature applications. The agency had not said whether personal data was disclosed, and no restart date has been given. The national ID front door went down, taking downstream services, including bank-account registration, with it.
  - Source: https://idtechwire.com/japan-suspends-online-passport-applications-after-unauthorized-access/
  - Source: https://www.itmedia.co.jp/news/article/2612/22/2000004286/ (ITmedia, Japanese; as linked)
  - Source: https://www.city.niigata.lg.jp/shisei/seisaku/it/keikaku/infosys2026122201.html (Niigata City notice)
  - Date: 2026-12-19 (shutdown) / 2026-12-22 (disclosed)
  - Drafting caution: There is no evidence that My Number Card authentication itself was compromised, and the cause is unknown. Check the Digital Agency (digital.go.jp) for updates before posting. Earlier My Number items (2026-12-04, 12-08 and 12-17 deltas) are separate events.

### Pillar 7: Fraud / Deepfakes

(no new material. No new Sumsub, iProov, Veriff, Onfido, Entrust or Pindrop report found for 2026-12-21 → 12-23. Sumsub's 2026–27 report was in November.)

### Pillar 8: Mobile trust & app security

(no new material. No new banking-malware disclosure was confirmed as dated in window. RemControl, Rokarolla, Bazuka, Copybara/N26 vishing and TrickMo/TON surfaced, but none had a first-report date confirmed as 2026-12-21 → 12-23.)

### Pillar 9: Passwordless / split-key

(no new material. The FIDO SMS-replacement initiative dates from 2026-12-03.)

### Pillar 10: ZKPs in practice

(no new material)

### Pillar 11: Age assurance & privacy attributes

- **A Texas judge finds TikTok violated the SCOPE Act because Family Pairing never verified the parent** — Travis County District Judge Cory Liu signed the order on 2026-12-20 (filed 2026-12-21). Family Pairing let accounts link as parent and child without checking the adult's identity or relationship to the minor. Texas established "at least one violation". The judge declined to count violations because facts are still disputed, and did not decide the claim about sharing minors' data. From the ruling: "Otherwise, a random stranger could wrongfully obtain parental authority over someone's account." A federal court had blocked parts of the SCOPE Act but left the parental-supervision provisions in place. This is a court ruling that verifying parental authority is a legal duty in its own right, separate from age assurance.
  - Source: https://idtechwire.com/texas-judge-finds-tiktok-failed-to-verify-parents-identities/
  - Source: https://news.bloomberglaw.com/ip-law/tiktok-violated-texas-parental-id-verification-law-judge-says (Bloomberg Law, as linked; paywalled)
  - Date: 2026-12-20 (signed) / 2026-12-21 (filed)
  - Drafting caution: This is partial summary judgment, not a final judgment, and penalties are undetermined. TikTok is likely to appeal.

---

## Backlog (outside window, not in prior deltas)

- **House of Lords debate on public authorities deploying AI agents (2026-12-17): "agentic flooding" of government services and delegated authority. It cites an August paper finding submission complexity rose in 9 of 10 cases.**, alongside the Turing workshop item. Hansard: https://hansard.parliament.uk/Lords/2026-12-17/debates/57267853-052E-4A9E-8432-1E626D5E03E8/PublicAuthoritiesIncreasingDeploymentofAIAgents · Analysis: https://www.biometricupdate.com/202612/uk-lawmakers-warn-ai-agents-could-overwhelm-public-services

---

## Watch items (next 7–14 days)

- **2026-12-23 (today):** AMLA supervisory-colleges RTS comments due.
- **2026-12-24:** EUDI wallet availability deadline (1 day). Watch for Commission statements and the certified-wallet list. Poland: Senate vote on the wallet bill. FCA CP26/38 comments due. Australia AML/CTF amendments (unverified).
- **End of December:** ETSI TS 119 461 PAD/IAD testing expectation for TSPs. India Digi Yatra e-passport DTC trial ends (2026-12-31). Kuwait salary-account 2FA rule (2026-12-31).
- **Pending:** PSD3/PSR signature and Official Journal publication. FATF Mexico report. AU10TIX affected-customer counts and Booking.com/FXCM provider confirmation. Japan Mynaportal restart and data-exposure findings. TikTok appeal or penalty phase in Texas.
- **End of 2026:** Ingenico/ANTS tabac age-verification pilot. EU age-verification app recommendation (2026-12-31).
- **2027-01-01:** India SIM binding for new messaging accounts. California Digital Age Assurance Act. TSA CMAP airline fee.
- **2027-01-02:** Germany d-you EUDI wallet expected launch.
- **2027-01-05:** IDV firms' responses due to the US congressional letters.
- **2027-01-09:** FinCEN MEXC Global order effective date (extended).
- **2027-01-14:** Romania RO Wallet launch.
- **2027-01-15:** UIDAI post-quantum (ML-KEM) deadline for Aadhaar ASAs. NRW.BANK IDV tender bid deadline.
- **2027-01-20:** India NCPCR age-assurance draft comments close.
- **January 2027:** Bulgaria BG Wallet launch.
- **2027-02-16:** NIST Guardians of Forensic Evidence RFI responses due.
- **2027-02-26:** JMLSG digital-ID consultation closes.
- **2027-03-19:** AMLA risk-factor guidelines comments due.

---

## Summary

- **Findings by pillar:** Banking 1 | Orchestration 1 | EUDI 0 | KYC/AML 2 | Onboarding 1 | IDV 2 | Fraud 0 | Mobile trust 0 | Passwordless 0 | ZKP 0 | Age assurance 1 | **Total: 8 across 6 pillars**
- **Override-worthy:** JMLSG certified-digital-ID guidance (the firm stays responsible); AU10TIX breach widens to Saxo and Payoneer; Texas TikTok parental-verification ruling
- **Delta path:** `research/2026-12-23-cycle-delta.md`