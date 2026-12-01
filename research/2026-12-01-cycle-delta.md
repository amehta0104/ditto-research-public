# Cycle Delta — 2026-12-01

Window: 2026-11-29 → 2026-12-01 (last 48 hours, Tuesday run)

## Provenance notes

- The worker (`ditto-slack-bot.dittobot.workers.dev`) still returns Cloudflare `error code: 1042`. The brand brief, pillar guides and baseline could not be fetched. Deduplication was done against the GitHub copies of the Oct–Nov 2026 deltas (latest: 2026-11-30).
- **Delta written to GitHub** because the worker is unavailable: `research/2026-12-01-cycle-delta.md`
- About 20 web searches across all 11 pillars, with source checks on each finding. Almost everything in the window was published on 2026-11-30.

---

## Override-worthy this cycle

1. **Taiwan's FSC wants every bank to replace SMS OTPs with biometrics for transfers by Q1 2027, starting with eight state-controlled banks.** Account: / company. Angle: "Regulators have stopped asking whether SMS OTP is weak. Taiwan's is setting a date. The question for banks now is what replaces it without just moving the secret somewhere else."
2. **Czechia takes its eDoklady digital ID app offline after a Citizen Portal hack; police tell people to carry physical ID.** Account: company. Angle: "One defaced CMS page and a national digital ID goes dark for 1M+ users and 48,000 verifiers. Resilience is part of trust. 23 days before the EUDI deadline, that's the lesson."
3. **Docaposte (La Poste) launches Wallet Ready, an EUDI Wallet verification and attestation-issuance platform for banks, insurers and public bodies.** Account:. Angle: "Second relying-party intermediary in a week (after Hopae). The verifier layer between wallet and bank is turning into a market."

---

## New findings

### Pillar 1: Banking & Payments

(no new material. No EBA, AMLA, ECB, FCA/PSR or DORA publication found for 2026-11-29 → 12-01. The PSD3/PSR plenary is still indicative for 2026-12-14. Taiwan's bank authentication change is under Pillar 9.)

### Pillar 2: Identity orchestration

(no new material. The Docaposte relying-party platform under Pillar 3 is also an orchestration-layer item.)

### Pillar 3: EUDI / eIDAS2

- **Docaposte launches Wallet Ready so organisations can verify EUDI Wallet credentials and issue their own attestations** — Docaposte, La Poste's digital subsidiary, says the platform is available now. Verification checks authenticity and validity and keeps a record. The issuance side turns data an organisation already holds into wallet attestations. Customers can use Docaposte's hosting in France or install it on their own infrastructure, and it carries the "Ready for France Identité" badge. Named early uses are bank remote account opening, credit based on certified income proof, insurance and public administration. Romain Santini, Docaposte's Wallet and eIDAS 2 programme director, is quoted. Docaposte takes part in the POTENTIAL and WE BUILD large-scale pilots. This follows Hopae's intermediary briefing note (2026-11-30 delta): a second vendor in a week positioning itself as the relying-party layer between the wallet and the bank, ahead of the 2027-12-24 private-sector acceptance deadline.
  - Source: https://idtechwire.com/docaposte-launches-wallet-ready-for-organizations-preparing-for-the-eu-digital-identity-wallet/
  - Source: https://www.lemondeinformatique.fr/cybersecurite-conformite/identite-numerique-docaposte-lance-wallet-ready (as cited by ID Tech; not fetched)
  - Date: 2026-11-30
  - Drafting caution: No Docaposte press release was found. Check docaposte.com before quoting Santini. Docaposte is competitor-adjacent, so use it as evidence the market is forming.

- **Czechia's DIA takes eDoklady, the Citizen Portal and the Public Administration Portal offline after a cyberattack** — An attacker got into the Citizen Portal's content management system and defaced pages ("HACKED BY GOTHIC PANDA ENTERPRISES"; not attributed by authorities). The Digital and Information Agency took the portal down and, as a precaution, the eDoklady digital ID app and the Public Administration Portal too. DIA says the CMS is separate from citizen-data systems and no data leak has been found. As of Monday 2026-11-30 there was no restoration timeline, although DIA says all three services are technically ready to restart. NCTEKK is leading the criminal investigation with NÚKIB. Police told people to carry physical ID because officers cannot read electronic documents through eDoklady. eDoklady passed 1M users in May, and 48,568 organisations (7,751 of them public authorities) are registered to verify it. The Valetka EUDI wallet was not involved. A secondary attack on a peripheral web system took down the verification path a whole country relies on.
  - Source: https://www.dia.gov.cz/cs/aktuality/pokus-o-kyberneticky-utok-na-portal-obcana (DIA statement, 2026-11-29, in Czech)
  - Source: https://www.biometricupdate.com/202611/czech-digital-id-app-edoklady-goes-offline-after-citizen-portal-hack
  - Source: https://idtechwire.com/czechia-takes-digital-id-app-and-citizen-portal-offline-after-cyberattack/
  - Date: 2026-11-29 (attack; DIA statement) / 2026-11-30 (coverage)
  - Drafting caution: Don't call it a data breach, because DIA says no data leaked. The attack date is Saturday 2026-11-28 or Sunday 2026-11-29 depending on the source; DIA's page is dated 2026-11-29 and says "this morning". Check whether service has been restored before posting.

- **Sweden's state e-ID, SverigeID, opens for applications on 2026-12-01 with few services connected and no banks** — The Swedish Police accept applications at passport offices from today. It is issued with a new national ID card at eIDAS assurance level High, needs the SverigeID app plus a QR scan, and costs nothing beyond the card fee. Cards issued before 2026-12-01 can't be used. At launch only a few government agencies accept it. The Tax Agency, Transport Administration and Social Insurance Agency have asked to stay out for now, citing cost and design concerns. Police expect most agencies to be connected by spring 2027. BankID, by comparison, has 8.8M users and about 8,000 connected organisations. Registered residents without citizenship can get a non-travel ID card, which the Swedish Bankers' Association expects to help about 800,000 people get BankID. It is a test of whether a state eID can break into a market dominated by a bank-run scheme.
  - Source: https://polisen.se/en/services-and-permits/passport-and-national-id-card/sverigeid/
  - Source: https://idtechwire.com/swedens-state-e-id-opens-for-applications-with-few-services-connected/
  - Date: 2026-12-01 (launch); coverage 2026-11-30
  - Drafting note: Sweden reportedly does not plan an EUDI Wallet before 2028 (secondary source, unverified). Check before contrasting the two.

### Pillar 4: KYC / AML compliance

- **Denmark weighs tighter rules on company access to the CPR population register after a second breach in under two months** — Monitoring added after the September incident detected and stopped irregular searches on 2026-11-23, after about 11,000 people's records had been accessed. The September breach exposed names, addresses and CPR numbers of about 8.8M people (roughly 80% of the register) through one company's authorised access, with close to 15M lookups. A ministry preliminary review is due before Christmas. The Danish Resilience Agency warns that a CPR number alone should not authorise transactions. The weak point here is the authorised commercial lookup channel that KYC and onboarding flows depend on, not the register itself. If access is tightened, data-check-based KYC in Denmark gets harder.
  - Source: https://www.biometricupdate.com/202611/denmark-weighs-tighter-company-access-to-population-register-after-second-breach
  - Source: https://fudm.dk/aktuelt/pressemeddelelser/2026/november/trusselsbilledet-skaerper-krav-til-cpr-systemet/ (ministry press release, as linked; not fetched)
  - Date: 2026-11-30 (coverage); second incident detected 2026-11-23
  - Drafting caution: Danish press has named the company in the September breach, but officials have not confirmed it. Don't name it. The September breach was not in prior deltas but is outside the window, so use it only as context.

### Pillar 5: Customer onboarding

(no new material. Australia's myID opened to private-sector businesses and providers today, 2026-12-01, as planned. The policy was covered in earlier deltas; see Watch items.)

### Pillar 6: Identity verification (IDV)

- **Kenya eCitizen: hackers begin leaking records of 32M people, including passport copies, ID numbers, KRA PINs and fingerprints** — This escalates the claim held in the 2026-11-30 backlog. The Nation reviewed files covering 32,128,394 people published by a group calling itself "ByteToBreach". The group claims 600GB of KYC documents, 100GB of database content and 40GB of source code. Logs suggest access on 2026-11-15 through a file-upload flaw in a database used for electronic identity checks. The State Department for Immigration and Citizen Services said on 2026-11-24 that it was investigating, but has not confirmed what was taken. eCitizen fronts more than 22,000 services. Alongside the US driver's-licence image leak (2026-11-27 delta), it is another case of a central store of identity documents becoming the target.
  - Source: https://idtechwire.com/hackers-leak-kenyan-ecitizen-records-including-fingerprints-after-claimed-breach/
  - Source: https://nation.africa/kenya/news/ecitizen-hackers-begin-leaking-data-of-32-million-kenyans-on-dark-web-5687214 (as cited; not fetched)
  - Date: 2026-11-30
  - Drafting caution: The government has not confirmed the breach scope. Say "claimed" and "reported by the Nation". Don't present the 600GB/32M figures as confirmed.

### Pillar 7: Fraud / Deepfakes

(no new material. No new Sumsub, iProov, Veriff, Onfido or Entrust report found for 2026-11-29 → 12-01. The Taiwan fake-app SMS-hijack fraud is under Pillar 9.)

### Pillar 8: Mobile trust & app security

(no new standalone material. The Taiwan item under Pillar 9 involves a sideloaded fake video app that took over SMS and the screen. Godfather Tech/Flying Eagle follow-on coverage on 2026-11-30 was already in the 2026-11-27 delta.)

### Pillar 9: Passwordless / split-key

- **Taiwan's FSC targets Q1 2027 for banks to replace SMS OTPs with face or fingerprint authentication for transfers** — FSC chairman Peng Jin-lung told the Legislative Yuan Finance Committee on 2026-11-30 that the eight large state-controlled banks will move first. The FSC wrote to the Bankers Association on May 18 asking it to review SMS OTPs, and the association's report is expected around February. The trigger was a wave of fraud in which victims sideloaded a fake short-video drama app that took over SMS and the screen. As of 2026-11-21 police had more than 100 reports and losses above NT$17.42M across 18 banks, a securities firm and three e-payment providers. A separate 2026-11-03 incident at Bank SinoPac involved NT$41.76M in unauthorised transfers, which Peng blamed on a supplier's software flaw. Lawmakers raised the problem of older phones without biometrics. This is another regulator putting a date on OTP retirement (after the UAE and India), and it follows a malware pattern that defeats SMS by owning the device.
  - Source: https://idtechwire.com/taiwan-regulator-wants-banks-to-replace-sms-codes-with-biometrics-in-early-2027/
  - Source: https://www.chinatimes.com/realtimenews/20261130002129-260410 (as cited; not fetched)
  - Source: https://udn.com/news/story/7239/9910419 (as cited; not fetched)
  - Date: 2026-11-30
  - Drafting caution: No FSC press release or Focus Taiwan/CNA piece was found. It is a stated target at a hearing, not a regulation. Note that on-device biometrics on a compromised phone don't fully solve the fake-app problem; that is Ditto's angle, and the article does not make that claim.

### Pillar 10: ZKPs in practice

(no new material. No OpenID4VP/VCI, mDL or bank ZKP pilot announcement found for 2026-11-29 → 12-01. EUDI ARF Iteration 6 is still expected in early January 2027.)

### Pillar 11: Age assurance & privacy attributes

- **Ofcom fines four porn providers £875,000 in total for missing age checks; three of the four blocked UK users instead of complying** — Decisions were issued on 2026-11-27 and published on 2026-11-30. Web Prime Inc (five sites) received £400,000 plus £30,000 for ignoring an information request. The Porntrex provider received £250,000 plus £35,000, Cyberitic £50,000 plus £20,000, and ZD Media (ten sites) £90,000. Web Prime and the Porntrex provider also face £200/day penalties until they provide the information, or until 2027-01-26. ZD Media added age checks. Web Prime, the Porntrex provider and Cyberitic geo-blocked the UK. Ofcom wouldn't explain why the amounts differ, and collection from offshore firms is still unresolved. Ofcom's George Lusty: "Porn sites cannot ignore their responsibility to carry out effective age checks for UK users." This lands days after the "2 of 11 fines collected" story (2026-11-27 delta). The pattern is that enforcement produces UK exits more often than it produces age assurance.
  - Source: https://www.ofcom.org.uk/online-safety/illegal-and-harmful-content/ofcom-issues-fines-totalling-875000-to-four-porn-sites (returned 403 to the fetcher; figures cross-checked against two secondary sources)
  - Source: https://www.theregister.com/security/2026/11/30/ofcom-slaps-porn-providers-with-875k-in-fines-for-skipping-age-checks/5313325
  - Source: https://idtechwire.com/ofcom-fines-four-porn-providers-875000-over-age-check-failures/
  - Date: 2026-11-30
  - Drafting note: Provisional notices against Web Prime and ZD Media appeared in the 2026-10-01/02 deltas. Only the final fines are new.

---

## Backlog (outside window, not in prior deltas)

- **Peru's Reniec starts issuing a free digital DNI (DNId) through the ID Perú app (announced 2026-11-18).** Enrolment reads the card's MRZ and uses fingerprint and face verification. Users can share only the attributes a procedure needs, authorised by biometrics or PIN. It is free and voluntary, and organisations cannot require it as the only ID. Earlier deltas (Aug 2026) covered the legal framework; the rollout is new. Good material. https://www.biometricupdate.com/202611/peru-rolls-out-free-digital-id-with-biometric-verification

---

## Watch items (next 7–14 days)

- **2026-12-01 (today):** Australia myID opens to private-sector businesses and accredited providers. The per-transaction fee is subject to a 28-day consultation, and businesses pay from 2027-01-01 at the latest.
- **2026-12-01 (today):** SverigeID applications open (see Pillar 3).
- **Ongoing:** Czech eDoklady restoration. Watch for a DIA update and any attribution.
- **Overdue:** The Czech Valetka concession signing was expected by 2026-11-30. No signing confirmation found as of this run.
- **2026-12-02:** AMLA SDD roundtables conclude.
- **2026-12-08:** Singapore CCS consultation on Amadeus–IDEMIA Public Security closes.
- **2026-12-14 (indicative):** PSD3/PSR Parliament second-reading vote.
- **2026-12-15:** UN General Assembly informal plenary on responsible AI (agentic identity context).
- **Mid-December:** Germany i-Kfz digital driving licence goes live.
- **2026-12-17:** Florida ID.me mandate for SNAP/TANF/Medicaid begins.
- **2026-12-24:** EUDI wallet availability deadline (23 days).
- **2027-01-05:** IDV firms' responses due to the US congressional letters.

---

## Summary

- **Findings by pillar:** Banking 0 | Orchestration 0 | EUDI 3 | KYC/AML 1 | Onboarding 0 | IDV 1 | Fraud 0 | Mobile trust 0 | Passwordless 1 | ZKP 0 | Age assurance 1 | **Total: 7 across 5 pillars**
- **Override-worthy:** Taiwan FSC SMS-OTP-to-biometrics target; Czech eDoklady outage; Docaposte Wallet Ready
- **Delta path:** `research/2026-12-01-cycle-delta.md`
