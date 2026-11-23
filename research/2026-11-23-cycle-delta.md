# Cycle Delta — 2026-11-23

Window: 2026-11-20 → 2026-11-23 (last 72 hours — Monday, covering Fri–Mon weekend)

## Provenance notes

- Worker (`ditto-slack-bot.dittobot.workers.dev`) blocked by egress proxy policy — consistent with all runs since 2026-10-22. Brand brief, pillar guides, and baseline not fetched. Deduplication performed against local GitHub copies of prior deltas (Nov 2–20).
- **Delta written to GitHub** (worker unavailable): `research/2026-11-23-cycle-delta.md`
- 16 web searches executed across all 7 pillars + watch-item follow-ups.
- Weekend cycle: typically thin. All findings below are either new material within the Nov 20–23 window or watch-item status updates.

---

## Watch-item follow-ups this run

- **EUDI ARF Iteration 6 (highest priority):** Confirmed still not released. The ARF discussion-topics page lists Iteration 6 as running 2026-09-23 → 2026-11-18. Prior cycles assumed a "check Monday" cadence, but the standard lag between iteration close and ARF release is approximately seven weeks — which puts the expected release in **early January 2027**, not late November. Downgrading urgency of daily checks; recommend weekly check from now on. Latest release remains v3.0.0 (2026-07-21).
  - Source: https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/blob/main/docs/discussion-topics/README.md

- **KuppingerCole CIAM Impact Day Frankfurt (Nov 18):** No post-event recap, blog post, or analyst note indexed 5 days after the event. John Erik Setsaas's session ("Someone else might be You: the eID Binding Problem") and its core argument — that eID services cannot distinguish who is actually using an eID in daily use — remain unconfirmed in a citable post-event source. **Watch: kuppingercole.com/frontier-talk and #CIAMID2026 through end of week.**
  - Source (pre-event): https://www.kuppingercole.com/watch/2026-ciamid-speaker-spotlight-john-erik-setsaas

- **AMLA central AML/CFT database RTS hearing summary:** Hearing was 2026-11-03 (20 days ago). No post-hearing conclusion note published on amla.europa.eu as of this run. AMLA's past practice is to publish a conclusion note; check amla.europa.eu/policy/public-consultations/ weekly.

- **KuppingerCole Access Management Leadership Compass:** Still not confirmed published. 2025 edition is the latest on vendor pages (Ping Identity, Okta). Watch for vendor press releases citing placement.

- **Australia myID private sector (Dec 1):** Confirmed by June 2026 ministerial release that private sector providers may participate from 1 December 2026. Businesses begin cost-sharing from 1 January 2027. 8 days away; no pre-launch approval list announcement found.
  - Source: https://ministers.finance.gov.au/financeminister/media-release/2026/06/26/digital-id-expands-private-sector

- **Israel digital ID strategy consultation:** Consultation closes 2026-11-30 (7 days). No new coverage found this week. The strategy (National Cyber Directorate + National Digital Directorate) would open the government login system to banks, insurers, health providers, and telecoms, and would add a national wallet. **Drafter action: cover this week — only the IDTechWire article has covered it; no prior delta writing done on it.**
  - Source: https://idtechwire.com/israels-draft-digital-id-strategy-would-open-the-government-login-to-banks-and-add-a-national-wallet/

- **EUDI wallet Dec 24 deadline (31 days away):** No major change. Fewer than one third of member states meet readiness benchmarks (Corbado/Politecnico di Milano assessment). Germany confirmed Jan 2 2027 (d-you/youniqx). ARF Iteration 6 now expected January 2027, so no EUDI wallet will be Iteration-6 conformant by Dec 24. The Commission certification scheme (ENISA draft v0.5.614) is still not final. Practical reality: Dec 24 will produce some live wallets — Denmark AltID already live, Italy IT-Wallet available, others in pilot — but widespread certified, interoperable wallets are a 2027 story.

- **PSD3/PSR Parliament second-reading vote:** Still no confirmed date. Remains the only formal step before OJ publication.

---

## Override-worthy this cycle

(none)

Weekend cycles with no major regulator publication, conference keynote, or vendor report rarely produce override-worthy material. The drafter backlog below contains two items that have been pending for two or more cycles.

---

## New findings

### Pillar 1: Banking & Payments

(no new material in window. No new EBA report, ECB SREP, FCA/PSR ruling, or DORA enforcement action found 2026-11-20–23. PSD3/PSR Parliament vote: still pending. AMLA hearing summary: still pending.)

### Pillar 2: EUDI / eIDAS2

(no new material in window beyond watch-item updates above. ARF Iteration 6 not released; ENISA certification scheme still in draft. No new member-state announcement found 2026-11-20–23.)

### Pillar 3: Fraud / Deepfakes

(no new material in window. Sumsub Identity Fraud Report 2026-2027 covered in Nov 20 delta. No new iProov, Veriff, or Onfido release found 2026-11-20–23.)

### Pillar 4: ZKPs in practice

(no new material in window. No OpenID4VP, mDL, or bank ZKP pilot announcement found 2026-11-20–23.)

### Pillar 5: Passwordless / split-key

(no new material in window. IPQS passkey re-enrollment advisory covered in Nov 20 delta. No new FIDO Alliance publication found 2026-11-20–23. South Korea PIPC passkey guidance from Nov 2025 — older; likely in baseline.)

### Pillar 6: LATAM

(no new primary-source material in window. No Drex, CNBV, Superfinanciera, CMF, SBS, or BCB announcement found 2026-11-20–23.)

### Pillar 7: Identity ecosystem

- **Namirial acquires Send2Sign — expanding European e-signature coverage into Spain** — Namirial, the Italian trust-services and digital identity group, acquired Barcelona-based Send2Sign during the week of 2026-11-16–22. Send2Sign provides electronic signature and digital document workflow services, primarily to Spanish and Southern European enterprises. The acquisition extends Namirial's e-signature footprint into the Iberian market, where relying-party demand for EUDI-compatible signature services is expected to accelerate around the Dec 2026 wallet deadline. For identity vendors: a consolidation signal — incumbent European trust-services providers are acquiring regional e-signature specialists ahead of the EUDI relying-party readiness wave.
  - Source: https://maweekly.substack.com/p/week-47-2026-in-m-and-a-and-private
  - Date: Week of 2026-11-16–22 (exact announcement date unconfirmed; not in prior deltas)
  - Drafting caution: M&A Weekly substack is a secondary source. Confirm Namirial primary announcement before citing. Exact acquisition terms not disclosed.

---

## Drafter backlog (items confirmed not covered in any prior delta)

1. **IBM acquires AuthMind (2026-11-12)** — Confirmed new: IBM acquired AuthMind (Nov 12) to extend governance over human, machine, and AI agent identity credential use within HashiCorp Vault. The IBM team describes it as addressing shadow agents and excessive-permission exposure from agentic AI. Carry-forward from Nov 19 and Nov 20 deltas. Source: https://idtechwire.com/ibm-acquires-authmind-to-watch-how-ai-agents-use-their-credentials/ — Pillar 7 / company angle: "agentic identity governance." Recommend this as the content priority for the week ahead given overlap with Sumsub's AI-agent fraud finding from Nov 17.

2. **Israel draft digital ID strategy (published ~2026-11-08)** — Confirmed new: not covered in any delta. National Cyber Directorate released draft strategy to open government identity verification to banks, insurers, health providers, telecoms, and to add a national wallet. Consultation closes Nov 30. Source: https://idtechwire.com/israels-draft-digital-id-strategy-would-open-the-government-login-to-banks-and-add-a-national-wallet/ — Pillar 7 / angle: a non-EU country building a reusable national identity trust layer for financial services — same architecture Ditto advocates.

3. **FBI FaceStealer $400M deepfake crypto-theft (2026-11-12)** — Carry-forward from Nov 20 delta. Source noted by prior cycle. Pillar 3.

---

## Upcoming watch items (next 7 days)

- **2026-11-30:** Israel draft digital ID strategy consultation closes — **drafter deadline**: post this week before it closes
- **2026-12-01:** Australia myID opens to private sector providers — 8 days. Watch for approved-provider list and ministerial announcement
- **2026-12-02:** AMLA SDD roundtables conclude
- **Early January 2027 (new estimate):** EUDI ARF Iteration 6 release — revised from "check Monday Nov 23"
- **Ongoing:** KuppingerCole CIAM Impact Day post-event recaps — Setsaas eID-binding angle still unconfirmed in citable source
- **Ongoing:** KuppingerCole Access Management Leadership Compass — still unconfirmed
- **Ongoing:** PSD3/PSR Parliament second-reading vote
- **2026-12-24:** EUDI wallet availability deadline — 31 days
- **Q4 2026:** Vista Equity / HID PKI deal expected to close

---

## Summary

- **Findings by pillar:** Banking & Payments: 0 | EUDI/eIDAS2: 0 | Fraud/Deepfakes: 0 | ZKP: 0 | Passwordless: 0 | LATAM: 0 | Identity ecosystem: 1 | Total: 1
- **Override-worthy:** None (weekend cycle; no major publication)
- **Top drafter priority this week:** IBM/AuthMind (agentic identity governance) + Israel digital ID strategy (closes Nov 30)
- **Delta path:** `research/2026-11-23-cycle-delta.md`
