# Cycle Delta — 2026-12-11

Window: 2026-12-08 → 2026-12-11 (72 hours, Friday run)

## Provenance notes

- The worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. The brand brief, pillar guides and baseline could not be fetched. Duplicates were checked against the GitHub copies of the Sep–Dec 2026 deltas (latest: 2026-12-10).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-11-cycle-delta.md`
- About 20 web searches across all 11 pillars, plus article-level reads of the ID Tech digest for 2026-12-10 (the 2026-12-11 digest returned 404 at run time), Biometric Update, Ping Identity's newsroom and Brazil's Secom. The 2026-12-08 → 12-10 range was already scanned by the 12-10 run, so this run looked for items that run missed and for anything published on 12-10 or 12-11.
- **Checked, not counted:**
  - FinCEN reportedly pushed the effective date of its MEXC Global order from 2026-12-10 to 2027-01-09, but this comes from a single secondary source, conflicts with other reports, and the FinCEN and Steptoe pages failed (403/404). It goes to watch items instead.
  - Ubank's passkeys for online banking is a 2025-10-30 release (the page shows today's date as site chrome).
  - Veriff Presence Verification launched on 2026-11-05.
  - Saviynt Agent Identity Authority, Transmit Agent Identity Firewall and iProov agent approval are already in the 12-09 and 12-10 deltas.
  - Salesforce Agent Identity was announced on 2026-12-03 with GA scheduled for 12-08, but GA is not confirmed by any source read.
  - Nothing new found in the window for: AMLA, FCA or FinCEN enforcement; banking malware (Zimperium's 2026 heist report is from August); FIDO publications; mDL/OpenID4VP; deepfake reports.
- **Correction to 12-10 delta:** The Transmit Security release URL in the 12-10 delta was a placeholder (`20261209XXXXXXXX`). The real release is dated 2026-12-08: https://www.businesswire.com/news/home/20261208026256/en/Transmit-Security-Launches-Agent-Identity-Firewall-to-Safely-Let-AI-Agents-In-Not-Just-Block-Them. The 12-10 delta also lacked the Ofcom primary link; the ID Tech article cites https://www.ofcom.org.uk/online-safety/protecting-children/raising-the-age-for-children-to-access-social-media-ofcom-sets-out-practical-industry-guidance-on-age-checks-at-16 (403 to automated fetch; open in a browser before citing).

---

## Override-worthy this cycle

1. **The agent-identity wave reaches banks and retail checkouts: Entersekt launches "adaptive authentication for agentic banking", Ping extends Identity for AI to agents acting for consumers, and Trulioo/LoginID issue a "Digital Agent Passport" for shopping agents (2026-12-08 → 12-10).** Account:. Angle: "Last week's agent launches were about workforce agents and inbound bot traffic. This week the question moved to the customer's side: an agent wants to pay from my account. Ping's own framing is the right one: who does the agent represent, what did the customer authorise, and should this request proceed? That is a delegation and assurance problem, not a bot-detection problem."
2. **UK banks are heading for two digital-identity regimes: EU wallet acceptance from late 2027 on one side, and on the other a separate UK track (UK Finance's new Digital Verification Working Group, a bank-backed verification service and GOV.UK Wallet).** Account:. Angle: "A bank operating in London and Amsterdam will have to accept the EUDI Wallet in one and a UK-only scheme in the other. Two regimes means two integrations unless something sits in the middle."
3. **Brazil's ITI uses locally-run AI to check national ID cards (CIN): inspection time drops from more than 30 minutes ("caliper and magnifying glass") to under 5, with about 70M cards issued.** Account: / company. Angle: "Brazil has issued 70 million new ID cards and only now automated quality control at the issuer. Every downstream KYC check inherits the quality of the document. Root of trust starts at issuance."

---

## New findings

### Pillar 1: Banking & Payments

- **Biometric Update analysis: banks face two digital-identity regimes as the UK stays out of the EU wallet** — The article sets the EU track, where covered banks must accept EUDI Wallets at the customer's request from late 2027, against a separate UK track:
  - UK Finance's new Digital Verification Working Group first met on 2026-11-23.
  - A bank-powered verification service is backed by Barclays, HSBC, Lloyds, Nationwide, NatWest and Santander (announced June 2026). Select ID is building it and Norway's BankID is advising.
  - GOV.UK Wallet will carry a digital driving licence from 2027.

  On the EU side, the article notes that the scope of the wallet-acceptance obligation for payment authentication is disputed. The EPC's SCARLET scheme (board-approved 2026-09-24) covers the PSD2 angle, with a first rulebook due December 2027 and a consultation planned for summer 2027. The article quotes the Prime Minister telling the Commons "the UK is not joining the EU digital identity wallet," and also cites a new Euro Banking Association/Capgemini whitepaper on the wallet's potential for financial institutions. For a bank serving both markets, this means two acceptance stacks, which is an orchestration argument.
  - Source: https://www.biometricupdate.com/202612/banks-face-two-digital-identity-regimes-as-uk-stays-out-of-eu-wallet
  - Source: https://www.ukfinance.org.uk/news-and-insight/blog/digital-identity-wallets-developments-in-europe-and-uk (UK Finance blog, as linked; not fetched)
  - Source: https://www.abe-eba.eu/wp-content/uploads/2026/11/Potential-of-the-EUDI-Wallet-for-Financial-Institutions.pdf (EBA Clearing/Euro Banking Association + Capgemini, November 2026; not fetched)
  - Date: 2026-12-10
  - Drafting caution: This is an analysis piece. The new elements are the UK Finance working group and the side-by-side framing. The UK's refusal to join the wallet was in the 12-02 backlog, and SCARLET was in the 10-21 and 10-23 deltas, so don't present those as news. "EBA" in the whitepaper URL is the Euro Banking Association (ABE-EBA), not the European Banking Authority; don't conflate them.

### Pillar 2: Identity orchestration

- **Agent-identity controls move to the customer side: Entersekt, Ping Identity and Trulioo/LoginID launch products for AI agents acting for consumers and bank customers (2026-12-08 → 12-10)** — The three launches are below. ID Tech grouped them with Transmit and iProov (already covered 12-09 and 12-10) under the theme of "letting agents in rather than blocking them". The shift from the 12-02 KYA wave (detecting agents in traffic) is that these products bind an agent to a specific customer's consent and step up when the action is consequential. For a bank, that means identity assurance is needed at the delegation moment, not only at login.
  - **Ping Identity (2026-12-08):** Ping extended Identity for AI to agents acting for consumers. It captures consent, sets boundaries and requires confirmation for consequential actions, and at the point of action it can allow, deny, step up or revoke, keeping a decision record. It cites its own 2026 consumer survey: 71% worry an agent could misrepresent them. CPO Peter Barker: enterprises "need to know who the AI agent represents, what the customer authorized, and whether the request should proceed."
  - **Entersekt (2026-12-10):** Entersekt announced an adaptive authentication platform "for the era of agentic banking", aimed at banks and credit unions (CPO Yuval Marco).
  - **Trulioo and LoginID (2026-12-09):** Trulioo's Know Your Agent issues a "Digital Agent Passport", available now. LoginID's Agent Identity Gateway is in beta. The target is retailers deciding whether to trust AI shopping agents.
  - Source: https://press.pingidentity.com/2026-12-08-Ping-Identity-Expands-Identity-for-AI-to-Detect-and-Control-Agents-Acting-on-Behalf-of-Consumers (Ping release, read)
  - Source: https://www.globenewswire.com/news-release/2026/12/10/3419155/0/en/entersekt-announces-adaptive-authentication-platform-for-the-era-of-agentic-banking.html (Entersekt release, as linked; 403 to fetch)
  - Source: https://www.businesswire.com/news/home/20261209121935/en/Trulioo-and-LoginID-Partner-to-Help-Retailers-Know-When-to-Trust-AI-Shopping-Agents (as linked; 403 to fetch)
  - Source: https://idtechwire.com/new-launches-from-transmit-ping-entersekt-trulioo-and-iproov-aim-to-let-ai-agents-in-rather-than-block-them/
  - Date: 2026-12-08 / 12-09 / 12-10
  - Drafting caution: The Entersekt and Trulioo releases were not read directly, so describe them only at the level of ID Tech's summary. The 71% figure is Ping's own survey. Trulioo's Bureau partnership was in the 11-20 delta; KYA/Digital Agent Passport is new. Entersekt and Ping are potential competitors in bank authentication, so check competitors.md positioning before naming them in a post.

### Pillar 3: EUDI / eIDAS2

(no new material in the window. The UK/EU two-regime analysis is logged under Pillar 1. There was no Commission reply to Estonia on P-256 and no new member-state wallet launch indexed for 2026-12-10 → 12-11.)

### Pillar 4: KYC / AML compliance

(no new material. No AMLA, FATF, FCA or FinCEN enforcement action was verified for 2026-12-08 → 12-11. The FinCEN MEXC Global effective-date delay is unverified; see watch items. The AMLA supervisory-colleges RTS hearing (12-14) was covered on 12-10.)

### Pillar 5: Customer onboarding

(no new material. Indonesia's Perlinsos Digital (face recognition for social-assistance recipients, ID Tech 2026-12-10) is government benefits, not customer onboarding; see backlog.)

### Pillar 6: Identity verification (IDV)

- **Brazil's ITI deploys Aval.IA.CIN, a locally-run AI tool that checks the physical quality of the new national identity card. Inspection time drops from more than 30 minutes to under 5, with about 70M cards issued** — The National Institute of Information Technology (ITI, under the Ministry of Management and Innovation) built the tool with the University of Brasília. It checks Carteira de Identidade Nacional (CIN) samples on paper or polycarbonate:
  - It verifies dimensions, marks, security elements and the placement of mandatory data.
  - It produces a report that logs the parameters used.
  - The open-source models run locally, so document images don't leave the government.

  Next steps are a service platform, more security elements and a multi-spectral capture device. ITI president Enylson Camolesi said that before this, checks were done "com paquímetro e lupa" (with a caliper and a magnifying glass). The CIN is the document that Brazilian onboarding and KYC flows increasingly rely on, so quality control at issuance is upstream of every document-based IDV check.
  - Source: https://www.gov.br/secom/pt-br/acompanhe-a-secom/noticias/2026/12/governo-federal-utiliza-ia-para-reforcar-controle-de-qualidade-da-carteira-de-identidade-nacional (Secom, 2026-12-09, read)
  - Source: https://idtechwire.com/brazil-turns-to-ai-to-check-national-identity-cards-cutting-inspection-time-from-over-30-minutes-to-under-five/
  - Date: 2026-12-09
  - Drafting caution: This is an issuer-side quality-control tool for physical card samples, not a relying-party verification product. Don't say banks use it.

- **Security researcher shows flaws that exposed millions of passport and visa applications in Nigeria, Ethiopia, Ghana, Sri Lanka and two other countries. In Nigeria he could approve passport applications** — Eaton Zveare presented at Black Hat Europe in London on 2026-12-10 and says all the flaws are now fixed. Figures by country:
  - **Nigeria:** 2.47M domestic passport applications, hundreds of thousands of applications from 54 embassies (which he could approve), a border watchlist of 1,278 people, 5M advance-passenger records, and eGate data on nearly 189,000 people.
  - **Ethiopia:** an e-visa admin portal built by Ethiopian Airlines exposed 1.3M applications, each with a passport attached.
  - **Ghana:** up to 1.5M applications, with passwords stored as unsalted MD5.

  The Nigeria issue was reported to US CISA in December 2025. If someone can approve applications at the issuer, a genuine document can be issued to the wrong person, and document-authenticity checks downstream would pass it. That is an argument for binding identity to more than the document.
  - Source: https://eaton-works.com/2026/12/10/god-mode-at-the-border/ (researcher write-up, as linked; not fetched)
  - Source: https://idtechwire.com/researcher-says-flaws-exposed-millions-of-passport-and-visa-applications-in-nigeria-ethiopia-and-four-other-countries/
  - Date: 2026-12-10
  - Drafting caution: This is a single researcher's claims, reported by ID Tech, and no government response was found. Say "a researcher says". There is no evidence the flaws were exploited, so don't imply that fraudulent passports were issued.

### Pillar 7: Fraud / Deepfakes

(no new material. No new deepfake or synthetic-ID report or named bank case was found for 2026-12-08 → 12-11. The Entrust 2027 report was in the 12-09 delta.)

### Pillar 8: Mobile trust & app security

(no new material. No new banking-malware disclosure in the window.)

### Pillar 9: Passwordless / split-key

(no new material. The Ubank passkeys item that surfaced is a 2025 release. No FIDO publication or regulator OTP-sunset announcement in the window.)

### Pillar 10: ZKPs in practice

(no new material. No OpenID4VP/VCI, mDL or bank ZK pilot announcement in the window.)

### Pillar 11: Age assurance & privacy attributes

- **Ofcom under-16 draft guidance, additional data (update to the 12-10 override): about 150,000 UK 16–17-year-olds hold neither a passport nor a driving licence, while about 90% of 16–17-year-olds have a bank account** — ID Tech's full write-up of the 2026-12-10 draft adds CitizenCard data:
  - About 94% of people aged 16 and over hold a passport or driving licence.
  - About 150,000 16–17-year-olds have neither.
  - About 90% of 16–17-year-olds have a bank account.

  Ofcom's Andrew Breeze: "prepare now, meet the deadline, or face enforcement action." Large services must notify Ofcom by 2027-04-29. The figures make a concrete case that a bank-derived "over 16" attribute reaches the teenagers that document-based checks miss.
  - Source: https://idtechwire.com/ofcom-draft-guidance-rules-out-parental-consent-and-age-inference-for-uks-under-16-social-media-checks/
  - Source: https://www.ofcom.org.uk/online-safety/protecting-children/raising-the-age-for-children-to-access-social-media-ofcom-sets-out-practical-industry-guidance-on-age-checks-at-16 (as linked; 403 to fetch)
  - Date: 2026-12-10
  - Drafting caution: This is an update, not a new event; the methods list was the 12-10 override. Attribute the figures to CitizenCard data as cited by Ofcom/ID Tech, and check them in the Ofcom consultation document before posting.

- **HarmonEyes launches an age-assurance model that estimates age bands (under 13/16/18/21) from eye movements, with no image, ID or biometric stored, and claims more than 99% accuracy** — It is part of the company's Theia model, trained on consented data from more than 1M people (published in Brain Sciences). Data is discarded once the result is delivered. CEO Adam Gross: "The way our eyes move can reveal our age without revealing who we are." Duke's Nita Farahany: "A platform that only needs somebody's age shouldn't walk away knowing or storing anything else about them." It is another sign the market is moving toward age attributes without identity, though Ofcom's 12-10 draft lists only facial age estimation among estimation methods.
  - Source: https://www.prnewswire.com/news-releases/harmoneyes-unveils-eye-tracking-ai-that-gives-websites-a-way-to-check-visitor-ages-without-selfies-ids-or-building-profiles-302962743.html (as linked; not fetched)
  - Source: https://idtechwire.com/harmoneyes-launches-age-assurance-model-that-estimates-age-from-eye-movements/
  - Date: 2026-12-10 (ID Tech); the release date was not confirmed
  - Drafting caution: The 99% figure is the vendor's claim and has not been independently tested. Low priority; use only as colour.

- **New Jersey Senate committee advances an adult-site age-verification bill 11-0, with a $50,000 civil penalty** — The bill, sponsored by Sen. Troy Singleton, now covers sites where more than one-third of the material is sexually explicit (narrowed by amendment). Covered companies must "create an age-verification system", possibly tied to the Motor Vehicle Commission. It goes to the full Senate, and Gov. Mikie Sherrill is reported willing to sign. The US state patchwork keeps growing.
  - Source: https://wisevoter.com/world/us/nj/2026/12/10/new-jersey-age-verification-bill-advances (citing The Philadelphia Inquirer)
  - Date: 2026-12-10
  - Drafting caution: The bill number and committee name were not given. Find the bill on njleg.state.nj.us before citing it. Adult-content scope only; this is not a social media law.

---

## Backlog (outside window, not in prior deltas)

- **Alabama: a federal judge stayed CCIA's challenge to HB 161 (app-store age verification) on 2026-11-20 while AG Steve Marshall writes rules. Comments close 2027-01-08 and the rules won't take effect before July 2027.** https://www.decaturdaily.com/news/other_news/state/judge-grants-stay-in-app-store-age-verification-lawsuit-as-marshall-seeks-public-input-on/article_79faac49-f4ff-4ef4-a073-a9d717ef1faa.html
- **Acuity Market Intelligence 2026 Prism report: eight "Resilient Trust Leaders" from 390 organisations (Apple, Experian, FIDO Alliance, Incode, Paravision, Prove, SITA, Visa). This is the last first-generation Prism before Acuity Spectrum in Q1 2027.** Publication date not confirmed. https://idtechwire.com/acuitys-2026-flagship-prism-report-names-eight-resilient-trust-leaders-from-390-organizations/
- **Indonesia launches Perlinsos Digital: face recognition for social-assistance checks, 32M+ families enrolled, and processing cut from 75–200 days to 5–10 minutes. The government puts aid mistargeting at more than 45%.** https://idtechwire.com/indonesia-launches-perlinsos-digital-adding-face-recognition-to-checks-on-social-assistance-recipients/
- **Badge extends its Palo Alto Networks (Idira) partnership to AI agents. Agents inherit only the human sponsor's just-in-time entitlements, with no stored password, key or biometric template.** Announcement date not given. https://idtechwire.com/badge-expands-palo-alto-networks-partnership-to-cover-ai-agents/

---

## Watch items (next 7–30 days)

- **2026-12-14 (indicative):** PSD3/PSR plenary vote (14–17 Dec Strasbourg session). AMLA supervisory-colleges RTS hearing.
- **2026-12-15:** Paraná's defence due in the ANPD school-biometrics case. Kenya IEBC tender petition mention.
- **2026-12-16:** GOV.UK One Login delivery-partner supplier webinar.
- **Mid-December:** Germany i-Kfz digital driving licence go-live. FATF–GAFILAT Mexico evaluation (unconfirmed 12-17).
- **2026-12-17:** Florida ID.me mandate for SNAP/TANF/Medicaid begins.
- **2026-12-19:** US State Department CLOUD Act deadline for diplomats.
- **2026-12-20:** NIST SP 1800-42 (mDL) comment deadline.
- **2026-12-21:** Fórum Pix fraud-criteria checkpoint with the BCB.
- **2026-12-23:** AMLA supervisory-colleges RTS written comments due.
- **2026-12-24:** EUDI wallet availability deadline (13 days). Watch for the Commission's reply to Estonia on P-256. FCA CP26/38 feedback due. Poland mObywatel EUDI pilot expected.
- **End of 2026:** Hong Kong CorpID launch target.
- **2027-01-01:** California Digital Age Assurance Act. Costa Rica IDC acceptance mandatory.
- **2027-01-02:** Germany d-you EUDI wallet expected launch.
- **2027-01-05:** IDV firms' responses due to the US congressional letters. GOV.UK One Login delivery-partner ITT.
- **2027-01-09 (unverified):** Reported new effective date of the FinCEN MEXC Global order; confirm on fincen.gov.
- **Spring 2027:** Ofcom final under-16 guidance.
- **Pending/overdue:**
  - AMLA SDD roundtable output
  - Czech Valetka signing
  - ESSPASS Council press release
  - Interac regulator follow-up
  - Australian High Court ruling on Reddit's challenge
  - Salesforce Agent Identity GA confirmation

---

## Summary

- **Findings by pillar:** Banking 1 | Orchestration 1 | EUDI 0 | KYC/AML 0 | Onboarding 0 | IDV 2 | Fraud 0 | Mobile trust 0 | Passwordless 0 | ZKP 0 | Age assurance 3 | **Total: 7 across 4 pillars**
- **Override-worthy:** Customer-side agent-identity wave (Entersekt, Ping, Trulioo); UK banks face two digital-ID regimes; Brazil automates CIN quality control (70M cards)
- **Delta path:** `research/2026-12-11-cycle-delta.md`
