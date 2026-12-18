# Knowledge Base Updates Log

> **Mandatory rule (`AGENTS.md` / `AGENT_MEMORY.md` §13):** Whenever **any** file under `upsc-ai-kit/knowledge/` is created, modified, renamed, or deleted, the agent/author **must** append an entry to the top of this log recording the date, summary/trigger, **exact change specifics**, and **exact repository-relative paths of all knowledge files changed**.
>
> **Order:** Reverse-chronological (newest entry at the top).

---

## 2026-12-19 — Entry #2: Establish Mandatory Knowledge Update Log & Repository Rule

- **Trigger / Context:** User instruction requiring a dedicated Markdown record of every knowledge update detailing change specifics and modified files.
- **Change Specifics:**
  - Created `upsc-ai-kit/knowledge/KNOWLEDGE-UPDATES-LOG.md` as the central reverse-chronological changelog for all `upsc-ai-kit/knowledge/` edits and backfilled Entry #1 (`1493b0c29`).
  - Added the `## Mandatory Knowledge Update Log` rule to `AGENTS.md` and `## 13. Mandatory Knowledge Update Log` to `AGENT_MEMORY.md` so every future knowledge edit mandatorily records its change specifics and file list here.
- **Files Changed:**
  - `upsc-ai-kit/knowledge/KNOWLEDGE-UPDATES-LOG.md` *(created)*
  - `AGENTS.md` *(governance rule added; outside `upsc-ai-kit/knowledge/`)*
  - `AGENT_MEMORY.md` *(governance rule added; outside `upsc-ai-kit/knowledge/`)*

---

## 2026-12-19 — Entry #1: Scope 3 & Chain-of-Custody Coverage, Nov–Dec 2026 Climate Updates, and `advanced/` Sync (`1493b0c29`)

- **Trigger / Context:** Environment & Ecology completeness/currency audit and user request to cover corporate Scope 3 certificates, chain-of-custody models, and real-world cases across canonical knowledge files.
- **Change Specifics:**
  1. **GHG Protocol & Corporate Scope 1–3 Inventory Framing:** Added GHG Protocol (WRI/WBCSD) and Scope 1/2/3 inventory definitions to Environment Topic 17 (`basic/17`), closing the 2016 Prelims Q55 lexical gap and linking to Topic 21.
  2. **Scope 3 Certificates, Carbon Insetting & Chain-of-Custody Models:**
     - Added Scope 1/2/3 definitions, *carbon offsetting vs. carbon insetting*, *Scope 3 Environmental Attribute Certificates (EACs)*, *book-and-claim*, *EU CBAM embedded-emissions vs. unbundled certificate* traps, India's CCTS 7-sector / ~490-entity FY2026–27 compliance rollout, the *Open Coalition on Compliance Carbon Markets (OCCCM)* debate, and the *GHG Protocol Land Sector & Removals (LSR) Standard v1.1* (effective 1 Jan 2027) in Environment Topic 21 (`basic/21`).
     - Added Section **5A** in `advanced/21` covering all four chain-of-custody models (**Identity Preservation**, **Segregation**, **Mass Balance**, **Book-and-Claim**) plus named cases and integrity controversies (aviation **SAFc**, **green steel/hydrogen** mass balance vs. EU CBAM, agri-food/forestry **insetting**, and the **SBTi / GHG Protocol** mitigation-hierarchy debate), and synced **CERC CCC Trading Regulations, 2026** and **OCCCM**.
  3. **Economy Value-Chain & Disclosure Sync:** Added **SEBI's 28 March 2025 BRSR Core circular** ("assessment or assurance", ≥2% partner / 75% purchase-sales cap, voluntary value-chain assurance, and voluntary Principle 6 Green Credit disclosures for the entity and top-10 partners), Scope 1–3 boundary shifting, four double-counting failure modes (double issuance, double use, double claiming, double financing), and EU CBAM certificate rules in Economy Topic 25 (`basic/25` and `advanced/25`).
  4. **Quick-Reference Distinctions & Traps:** Added pairs (*Carbon offsetting vs. carbon insetting*, *Mass balance vs. book-and-claim*, *Scope 1 vs. Scope 2 vs. Scope 3*) and Scope 3/CBAM traps to `CONFUSING-PAIRS-MASTER.md` and `Environment-and-Ecology/REVISION-CHART_Ecological-Processes-Laws-and-Distinctive-Features.md`.
  5. **November 2026 Treaty Outcomes & `advanced/` Parity Sync:**
     - Updated **UNFCCC COP31 (Antalya, 9–22 Nov 2026)** in `basic/19` and `advanced/19` (collapse of overarching cover decision over fossil-fuel language; unresolved items deferred to COP32 Addis Ababa, Nov 2027; technical decisions on Just Transition, ETF/BTRs, technology/adaptation, and Action Agenda).
     - Updated **Montreal Protocol MOP38 (Kigali, 2–7 Nov 2026)** in `basic/22` and `advanced/22` (US$695M MLF replenishment for 2027–2029, HFC-23 observational data sharing/SAP review, steam plasma arc destruction approval); synced **KMGBF 4 goals / 23 targets + India NBSAP 2024–2030 / NR-7** into `advanced/22`; and clarified the NR-7 `98` vs. 5 June 2026 `100` Ramsar count snapshot in `basic/22`.
     - Synced **SWM Rules 2026 + Delhi (biomining) vs. Indore (prevention-first)** into `advanced/15`, explicitly named **Disaster Management (Amendment) Act, 2025 (Act 10 of 2025)** in `advanced/26`, and updated `Environment-and-Ecology/README.md`.
- **Files Changed (14 modified):**
  - `upsc-ai-kit/knowledge/CONFUSING-PAIRS-MASTER.md`
  - `upsc-ai-kit/knowledge/Economy/basic/25_Climate-Economics-Green-Finance-and-Circular-Economy.md`
  - `upsc-ai-kit/knowledge/Economy/advanced/25_Climate-Economics-Green-Finance-and-Circular-Economy.md`
  - `upsc-ai-kit/knowledge/Environment-and-Ecology/README.md`
  - `upsc-ai-kit/knowledge/Environment-and-Ecology/REVISION-CHART_Ecological-Processes-Laws-and-Distinctive-Features.md`
  - `upsc-ai-kit/knowledge/Environment-and-Ecology/basic/17_Climate-Change-Science-Greenhouse-Effect.md`
  - `upsc-ai-kit/knowledge/Environment-and-Ecology/basic/19_UNFCCC-COP-Kyoto-Paris-Agreement.md`
  - `upsc-ai-kit/knowledge/Environment-and-Ecology/advanced/19_UNFCCC-COP-Kyoto-Paris-Agreement.md`
  - `upsc-ai-kit/knowledge/Environment-and-Ecology/basic/21_Carbon-Markets-CCUS-and-Direct-Air-Capture.md`
  - `upsc-ai-kit/knowledge/Environment-and-Ecology/advanced/21_Carbon-Markets-CCUS-and-Direct-Air-Capture.md`
  - `upsc-ai-kit/knowledge/Environment-and-Ecology/basic/22_Multilateral-Environmental-Conventions-CBD-Basel-Stockholm-Montreal.md`
  - `upsc-ai-kit/knowledge/Environment-and-Ecology/advanced/22_Multilateral-Environmental-Conventions-CBD-Basel-Stockholm-Montreal.md`
  - `upsc-ai-kit/knowledge/Environment-and-Ecology/advanced/15_Solid-Plastic-and-E-Waste-Rules.md`
  - `upsc-ai-kit/knowledge/Environment-and-Ecology/advanced/26_Disaster-Management-Framework-and-Sendai.md`
