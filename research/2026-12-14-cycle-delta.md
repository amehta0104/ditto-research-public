# Cycle Delta — 2026-12-14

Window: 2026-12-11 → 2026-12-14 (72 hours, Monday run covering the weekend)

## Provenance notes

- The worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. The brand brief, pillar guides and baseline could not be fetched. Duplicates were checked against the GitHub copies of the Nov–Dec 2026 deltas (latest: 2026-12-11).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-14-cycle-delta.md`
- About 15 web searches across all 11 pillars, plus article-level reads of the ID Tech digest for 2026-12-11, the ID Tech homepage, the ANPD release (gov.br) and the relevant ID Tech articles. The 2026-12-14 ID Tech digest returned 404 at run time. Nothing dated 12-12 or 12-13 (weekend) was indexed on-pillar.
- **Run-over from the 12-11 run:** The 12-11 run could not read the 12-11 ID Tech digest (404 at the time). Several items below were published or reported on 2026-12-10 → 12-11 and are logged here because no prior delta covers them. Each carries its own date.
- **Checked, not counted:**
  - PSD3/PSR plenary vote (indicative 2026-12-14, one source says 12-15): no outcome reported at run time. Left in watch items.
  - AMLA guidelines on business-wide risk assessment and ongoing monitoring (2026-12-02) are already in a prior delta.
  - Bazuka Android banker: disclosure date not confirmed.
  - No new FIDO, OTP-sunset, mDL/OpenID4VP, deepfake-report or AML enforcement item was found for the window.

---

## Override-worthy this cycle

1. **EU Council and Parliament strike a provisional deal on European Business Wallets (2026-12-11): verified company attributes, signatures and role-based mandates for employees and representatives, built on the EUDI framework.** Account:. Angle: "The EUDI Wallet answers 'who is this person?'. The Business Wallet answers 'who may act for this company, and with what authority?'. That is the same delegation question the agent-identity launches have been circling for a month, now as EU law."
2. **Brazil's ANPD publishes its age-assurance guide under the ECA Digital (2026-12-09): self-declaration is banned for high-risk services, a bare CPF or RG number doesn't count, and verifiable digital credentials are a named method. Providers have until 2027-03-17.** Account: / company. Angle: "Brazil just wrote down what most age-check debates skip: typing a CPF number proves you know a CPF number, not that you hold it. The guide asks for layered assurance, from least intrusive up."
3. **Unico launches Human Token globally (reported 2026-12-11) and its white paper claims fewer than 5% of accounts (the duplicates) drive 78% of post-onboarding fraud.** Account: / company. Angle: "If one face opens 30 accounts, the problem is not the first onboarding, it is the second. Duplicate detection without keeping the photo is where onboarding and privacy meet."

---

## New findings

### Pillar 1: Banking & Payments

(no new material. The PSD3/PSR plenary vote was scheduled, on an indicative basis, for 2026-12-14, but no result had been reported at run time. ECON approved the second-reading recommendations on 2026-12-01, and that is already covered. See watch items.)

### Pillar 2: Identity orchestration

- **EU Council and Parliament reach a provisional agreement on European Business Wallets** — The deal was reached early on Friday 2026-12-11, per Renew Europe as reported by ID Tech. Business Wallets sit on the European Digital Identity framework. A business can:
  - request, receive, store and selectively present verified attributes about itself (official certificates, proof of business attributes);
  - identify and authenticate the company and the people authorised to act for it;
  - use legally recognised electronic signatures, timestamps and a secure electronic delivery service;
  - give employees or representatives role-based permissions, revoke them and track who did what;
  - export its wallet data and activity records in a machine-readable format so it can switch providers.

  Providers must meet common EU security, functionality and reliability requirements and are subject to EU cybersecurity rules and high-risk-supplier safeguards. The text provides for interoperability with trusted international partners. Ireland's Minister Peter Burke: the wallets "will give companies a simple, secure and trusted way to interact digitally with public authorities and one another." Both institutions must still formally adopt the text after legal-linguistic revision. For an identity vendor, this extends the EUDI stack from natural persons to legal-entity representation and mandates, which is exactly the "who may act on whose behalf" problem in KYB and in agentic flows.
  - Source: https://www.consilium.europa.eu/en/press/press-releases/2026/12/11/european-business-wallets-council-and-parliament-strike-deal-on-digital-tools-to-simplify-interactions-with-public-authorities/ (Council press release, as linked; 403 to automated fetch)
  - Source: https://idtechwire.com/eu-council-and-parliament-reach-provisional-deal-on-european-business-wallets/
  - Date: 2026-12-11
  - Drafting caution: The Council release was not read directly (403). Open it in a browser before quoting scope or any application dates; ID Tech gives no deadlines. Earlier deltas mention business-wallet pilots and the regulation as "expected late 2026"; the provisional agreement is new.

### Pillar 3: EUDI / eIDAS2

(no new material. No member-state wallet launch indexed for 2026-12-11 → 12-14, ten days before the 2026-12-24 deadline. The Business Wallet deal is logged under Pillar 2.)

### Pillar 4: KYC / AML compliance

(no new material. No AMLA, FATF, FinCEN or FCA enforcement action found for 2026-12-11 → 12-14.)

### Pillar 5: Customer onboarding

- **Unico launches Human Token globally: a selfie becomes a reusable identifier and the photo is deleted. Its white paper says fewer than 5% of accounts (the duplicates) drive 78% of post-onboarding fraud** — Human Token turns a selfie into a vector and an alphanumeric identifier so a business can recognise a returning person without keeping a face image. Unico says the source selfie is "permanently deleted" once the vector is extracted. It is patent-pending in the US and aimed at banks, fintechs and e-commerce. Other white-paper claims, per ID Tech: 949 IDs traced to one bad actor, one fraudster targeting up to 30 companies, and sophisticated attacks up tenfold in 2025. CTO Gabriela Dias: Human Token "sets a new bar by authenticating the person mathematically and continuously." For onboarding, the point is that repeat and duplicate identities, not first-time fakes, carry most downstream fraud.
  - Source: https://idtechwire.com/unico-announces-global-launch-of-human-token-which-turns-a-selfie-into-a-reusable-identifier/
  - Source: https://unico.io/human-centered-safety (Unico white paper, as linked; 403 to automated fetch)
  - Date: 2026-12-11
  - Drafting caution: The 5%/78% figures and other stats are Unico's own network data and could not be checked against the white paper (403). Unico first announced the token in late October; the global launch is what's new. The article gives conflicting country counts (more than 30 vs over 20), so don't cite either. Unico is a potential competitor in LATAM; check competitors.md before naming it in a post.

- **Buenos Aires Province passes an online-betting law requiring real-time facial biometrics with liveness at registration, login and withdrawal** — The provincial Senate approved the law unanimously in general, without changes to the Chamber of Deputies' text (most sources date the vote 2026-12-10). It now goes to Governor Axel Kicillof for signature. It also bans cash and credit-card play and payments from social-welfare benefits, caps continuous play at 60 minutes (180 for live play) and restricts advertising. Gambling is one of the sectors where regulators are moving from document checks to continuous, biometric re-verification of the account holder.
  - Source: https://idtechwire.com/buenos-aires-province-passes-online-betting-law-requiring-real-time-face-checks/
  - Source: https://www.palabrasdelderecho.com.ar/articulo/7158/El-Senado-bonaerense-aprobo-la-ley-de-prevencion-y-regulacion-de-las-apuestas-en-linea
  - Source: https://www.tiempoar.com.ar/ta_article/ludopatia-senado-bonaerense-aprobo-la-ley-que-establece-reconocimiento-facial-y-restringe-publicidades/
  - Date: 2026-12-10 (vote) / 2026-12-11 (ID Tech)
  - Drafting caution: The law number and official text were not found. Check that the governor has signed it before calling it law in force. The opposition disputes the advertising-levy clause because it may conflict with national law.

### Pillar 6: Identity verification (IDV)

- **Mitek reports record fiscal 2026 revenue of $200.6M, and fraud and identity is now the majority of its sales** — Revenue for the year to 2026-09-30 rose 12%. Fraud and identity SaaS revenue rose 24% to $89.5M. Net income was $24.6M ($0.50 per diluted share), and fiscal 2027 guidance is $209M–$219M (4–9% growth). CEO Ed West: fraud and identity "now represents the majority of our revenue." A listed IDV vendor's mix shifting from check processing to identity and fraud is a market-size signal for the category.
  - Source: https://finviz.com/news/432528/mitek-reports-record-fiscal-2026-revenue-of-over-200-million-fraud-and-identity-revenue-grows-22 (company release via Finviz)
  - Source: https://idtechwire.com/mitek-reports-record-200-6-million-in-fiscal-2026-revenue-as-fraud-and-identity-becomes-majority-of-sales/
  - Date: 2026-12-10 (results) / 2026-12-11 (ID Tech)
  - Drafting caution: The release headline says fraud and identity revenue grew 22%; ID Tech gives 24% for the SaaS sub-line. Keep the two figures apart. Low priority; use as market colour only.

- **Nigeria confirms a 2025 breach of its immigration systems, and the UK investigates possible exposure of British passport data (follow-up to the 12-11 delta)** — Nigeria confirmed that a 2025 cyberattack hit its immigration systems during maintenance upgrades. Researcher Eaton Zveare published partially redacted passport images of public figures, and the UK government is checking whether British data was exposed. The country list now also includes Fiji and Zambia.
  - Source: https://idtechwire.com/nigeria-confirms-2025-immigration-breach-as-uk-investigates-possible-exposure-of-british-passport-data/
  - Date: 2026-12-11
  - Drafting caution: This is an update to the 12-11 item; only Nigeria's confirmation and the UK investigation are new. ID Tech's attribution of a UK minister's title looked inconsistent, so don't name the UK official without checking a primary source.

### Pillar 7: Fraud / Deepfakes

(no new material. No new deepfake or synthetic-ID report or named bank case found for 2026-12-11 → 12-14. ID Tech's 12-11 "AI attacks on jobless benefit systems in at least 17 states" is public-sector benefits fraud; see backlog.)

### Pillar 8: Mobile trust & app security

(no new material. No dated banking-malware disclosure in the window.)

### Pillar 9: Passwordless / split-key

(no new material. No FIDO publication or regulator OTP-sunset announcement in the window.)

### Pillar 10: ZKPs in practice

(no new material. No OpenID4VP/VCI, mDL or bank ZK pilot announcement in the window. The NIST SP 1800-42 comment deadline (12-20) stays on watch.)

### Pillar 11: Age assurance & privacy attributes

- **Brazil's ANPD publishes its age-assurance guide under the ECA Digital: self-declaration banned for high-risk services, a bare document number doesn't count, and verifiable digital credentials are an accepted method** — ANPD published the guide on 2026-12-09. Providers have until 2027-03-17 (one year after the ECA Digital took effect) to adapt, and enforcement checks start on 2027-03-18. The final text followed 74 consultation contributions (2026-05-22 → 07-09). Three risk tiers:
  - **Low risk:** no age check needed, to avoid unnecessary data processing.
  - **Moderate risk:** age ratings, parental tools and safety by design; age assurance "may" be needed.
  - **High risk** (pornography, alcohol sales, loot boxes): highly reliable age verification is mandatory before access.

  Self-declaration is not acceptable for prohibited content, and supplying only a CPF, RG or other document number does not prove the person holds it. Accepted mechanisms are verification (official documents or verifiable digital credentials), estimation (biometric or behavioural) and inference (contextual data). The guide recommends layering: start with the least intrusive method that fits the risk and escalate if the result is inconclusive. ANPD's Miriam Wimmer (translated): age assurance is "not an end in itself, but an instrument." For a credential vendor, a named regulatory slot for verifiable digital credentials, plus an explicit rejection of "knowledge of a number", is a strong case for privacy-preserving age attributes in LATAM's largest market.
  - Source: https://www.gov.br/anpd/pt-br/assuntos/noticias/anpd-publica-guia-sobre-mecanismos-de-afericao-de-idade-e-estende-prazo-para-plataformas-se-adaptarem-a-implantacao-dessas-solucoes (ANPD, read)
  - Source: https://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes/guia-mecanismos-de-afericao-de-idade.pdf (guide PDF, as linked; not fetched)
  - Source: https://idtechwire.com/brazils-anpd-publishes-age-assurance-guide-gives-providers-until-march-2027-to-adapt/
  - Date: 2026-12-09 (ANPD) / 2026-12-11 (ID Tech)
  - Drafting caution: Published two days before the window opened; logged here because the 12-11 run missed it. ID Tech's claims about safety margins for estimation and an app-store "lower age prevails" signal were not confirmed on the ANPD page, so check the guide PDF before using them. Earlier ANPD items in prior deltas (Paraná school biometrics) are a separate matter.

- **Australia registers the Children's Online Privacy Code 2026: services likely to be used by children must check whether a user is a child, and must destroy government IDs collected for the check** — Information Commissioner Elizabeth Tydd made the code on 2026-12-08, and the OAIC registered it on 2026-12-10, per ID Tech. It takes effect 12 months after registration, alongside eSafety's under-16 social media ban. Covered services (social media, relevant electronic services, designated internet services) must take reasonable steps to find out whether a user is a child before collecting their personal information. Sensitive information, government identifiers and ID documents collected for the check must be destroyed "as soon as practicable" unless a law requires otherwise. Under-15s generally cannot consent. OAIC scope guidance is due this quarter, and age-assurance and consent guidance in Q1 2027. Mandating destruction of the ID used for an age check is a regulator writing data minimisation into age assurance.
  - Source: https://www.oaic.gov.au/privacy/privacy-guidance-for-organisations-and-government-agencies/childrens-online-privacy-code (OAIC, as linked; 403 to automated fetch)
  - Source: https://idtechwire.com/australia-registers-childrens-online-privacy-code-requiring-services-to-check-whether-users-are-children/
  - Date: 2026-12-10 (registered) / 2026-12-11 (ID Tech)
  - Drafting caution: The dates rest on ID Tech only (OAIC returned 403). Confirm the registration date and the exact commencement date on the Federal Register of Legislation before citing them.

---

## Backlog (outside window or off-pillar, not in prior deltas)

- **DHS adds Thales DIS USA, IDEMIA NSS and Archer to its biometric capture device vehicle: 25 awards across 14 companies, ceiling up to $440.7M through 2031-12-06 (ID Tech, 2026-12-11).** https://idtechwire.com/dhs-adds-thales-idemia-nss-and-archer-to-440-7-million-biometric-capture-device-contract/
- **TRACE Act (Reps. Gottheimer and Moolenaar) would make AI-model platforms such as Hugging Face and GitHub collect verified identity from uploaders and register downloaders of covered models, with penalties up to $50,000 per violation (ID Tech, 2026-12-11).** A KYC-for-developers angle; introduction date not confirmed. https://idtechwire.com/trace-act-would-require-ai-model-platforms-to-collect-ids-from-uploaders-and-register-downloaders/
- **AI attacks reported on jobless-benefit systems in at least 17 US states (ID Tech, 2026-12-11).** Public-sector fraud; not read. https://idtechwire.com/ai-update-ai-attacks-reported-on-jobless-benefit-systems-in-at-least-17-states/
- **Secunet to supply biometric border control (EES) for Cyprus ahead of Schengen accession (ID Tech digest, 2026-12-11).** https://idtechwire.com/secunet-to-supply-biometric-border-control-systems-for-cyprus-ahead-of-schengen-accession/

---

## Watch items (next 7–30 days)

- **2026-12-14/15:** PSD3/PSR plenary second-reading vote (Strasbourg, 14–17 Dec). Confirm the outcome on europarl.europa.eu. AMLA supervisory-colleges RTS hearing.
- **2026-12-15:** Paraná's defence due in the ANPD school-biometrics case. Kenya IEBC tender petition mention.
- **2026-12-16:** GOV.UK One Login delivery-partner supplier webinar.
- **2026-12-17:** Florida ID.me mandate for SNAP/TANF/Medicaid begins. Hearing on Google's request against California AB 1709 (San Jose, per a secondary source).
- **Mid-December:** Germany i-Kfz digital driving licence go-live. FATF–GAFILAT Mexico evaluation (unconfirmed 12-17).
- **2026-12-19:** US State Department CLOUD Act deadline for diplomats.
- **2026-12-20:** NIST SP 1800-42 (mDL) comment deadline.
- **2026-12-21:** Fórum Pix fraud-criteria checkpoint with the BCB.
- **2026-12-23:** AMLA supervisory-colleges RTS written comments due.
- **2026-12-24:** EUDI wallet availability deadline (10 days). FCA CP26/38 feedback due. Poland mObywatel EUDI pilot expected.
- **Pending:** Buenos Aires betting law signature by Governor Kicillof. Formal adoption of the Business Wallets text.
- **2027-01-01:** California Digital Age Assurance Act. Costa Rica IDC acceptance mandatory.
- **2027-01-02:** Germany d-you EUDI wallet expected launch.
- **2027-01-05:** IDV firms' responses due to the US congressional letters. GOV.UK One Login delivery-partner ITT.
- **2027-01-09 (unverified):** Reported new effective date of the FinCEN MEXC Global order.
- **2027-03-17/18:** Brazil ANPD age-assurance adaptation deadline, then enforcement.
- **Pending/overdue:** AMLA SDD roundtable output; Czech Valetka signing; Commission reply to Estonia on P-256; Salesforce Agent Identity GA confirmation.

---

## Summary

- **Findings by pillar:** Banking 0 | Orchestration 1 | EUDI 0 | KYC/AML 0 | Onboarding 2 | IDV 2 | Fraud 0 | Mobile trust 0 | Passwordless 0 | ZKP 0 | Age assurance 2 | **Total: 7 across 4 pillars**
- **Override-worthy:** EU Business Wallets provisional deal; Brazil ANPD age-assurance guide; Unico Human Token duplicate-fraud data
- **Delta path:** `research/2026-12-14-cycle-delta.md`
