# GO-SHIP, CCHDO and R2R

**LTO pilot 2 in the R\* scoring project.** Status on 2026-12-02: queries prepared and fact-reviewed, **no research
runs yet.**

| | |
|---|---|
| Repo | `/Users/claude/DataRescue/lto_rstar_scoring` (private, branch `develop`, no remote) |
| Latest commits | `f61cf77` expert input, CCHDO funding history, R2R queries · `ef3992d` fact review, R2R in run sheet |
| Page | [GO-SHIP Data Chain](https://claude.ai/artifact/M1mxJXRkp6Lu8PaBcgHhvt) (private Artifact) · source `notes/go-ship-cchdo/go-ship-data-chain.html` |
| Long version | `notes/go-ship-cchdo/GO-SHIP_CCHDO_HANDOFF.md` (written for another LLM chat) |

## Contents

1. [Working with the user](#working-with-the-user)
2. [The R\* framework in one table](#the-r-framework-in-one-table)
3. [The program](#the-program)
4. [Money](#money)
5. [People](#people)
6. [Archives: CCHDO, R2R, BCO-DMO, NCEI](#archives)
7. [Instruments and suppliers](#instruments-and-suppliers)
8. [Files](#files)
9. [Run plan](#run-plan)
10. [The GO-SHIP Data Chain page](#the-go-ship-data-chain-page)
11. [Open items and next steps](#open-items-and-next-steps)

**Labels used throughout:** ✅ confirmed (award records or a published page) · 🟣 expert input (from the user) ·
🟠 to confirm (for the research runs)

---

## Working with the user

- **Steve Diggs**, Chief Data Officer, Keeling Curve Foundation. CCHDO technical director 1997 to 2023; helped build
  CCHDO. His input aims the research but is **not evidence**: scores come only from published sources.
- New to Claude Code, experienced Linux sysadmin. Wants:
  - a one-line "what, read or write, why" before any approval;
  - exact text to paste, labelled `!` command, `/` command or plain message;
  - the rule and the options when a sandbox or permission rule blocks something;
  - plain language, short steps, no em dashes.
- Reviews **one item at a time**. "Can't confirm" means keep the fact as 🟠 for the runs.
- Query files go to web search: they say "expert input" and **never name the user**. Program list emails and phones
  never go into a query.
- Never commit `.claude/lynne_allowed_sites.json`.

## The R\* framework in one table

| Group | Codes | Meaning |
|---|---|---|
| People | P-1 to P-4 | succession plan, retirement within 2 years, undocumented knowledge, single person |
| Data | D-1 to D-5 | defunded, storage single point of failure, fragile access, obsolete formats, political suppression |
| Dependencies | DIRS-1 to DIRS-5 | calibration service, aging platforms, upstream feeds, outside processing, no alternative supplier |
| Repository resilience | RRS-1 to RRS-5 | 2+ independent copies, quarterly fixity, tested DR plan, no funding threat, survived a disruption |

RRS statements are strengths: "supports" means resilient. Program readings of the definitions are in `lto/README.md`.

## The program

| | | |
|---|---|---|
| What | Full-depth CTD/rosette sections across ocean basins, each repeated about once a decade | 🟣 |
| History | WOCE (1990s) → CLIVAR/CO₂ Repeat Hydrography (2003) → international GO-SHIP (about 2007) | 🟣 |
| Scale | 13 of 55 international lines; about one US cruise a year; 14 cruises in 2021 to 2029 | 🟣 ✅ |
| US lines | `P16 A16 P06 P18 P02 I08/I09 I07 S04P A20/A22`, maybe `I05 I07W` | 🟣 |
| Line split 2021–26 | 4 NOAA-led, 9 NSF/UNOLS, 1 joint (UCSB page) | 🟠 |
| Ships | UNOLS (Scripps, WHOI, UW, others), NOAA Ronald H. Brown, and ships of 17+ nations surveying to the CLIVAR standard | 🟣 |
| Measures | CTD T/S/P/O₂; bottle salinity, O₂, nutrients; DIC, TA, pH; CFCs, SF₆; ¹⁴C; ³H/³He; DOC; LADCP; underway; float deployments | 🟣 |
| Hydrography | Scripps ODF, **only on the cruises it sails**; others to find | 🟣 |
| Carbon | NOAA PMEL and AOML, university labs | 🟣 |
| Tracers | U. Miami, Lamont-Doherty, WHOI NOSAMS, labs abroad | 🟣 |
| Methods | GO-SHIP Repeat Hydrography Manual (mostly right) + GLODAP standards | 🟣 |
| Coordination | International GO-SHIP office; OceanOPS tracking | 🟣 |
| Uses | Argo salinity correction, WOD/WOA, GLODAP, ocean heat content | 🟣 |

## Money

| Source | Detail | |
|---|---|---|
| NSF **2023545** | UC San Diego (Scripps), PI Talley; co-PIs Martz, Purkey, Rosso; $8,223,947 of $10,354,428; Physical Oceanography + ANT; PO Kennan | ✅ |
| NSF **2023500** | UC Santa Barbara, PI Carlson; co-PIs Dickson, Langdon, Hansell; $6,797,362 of $8,053,204; Chemical Oceanography + ANT; PO Canuel | ✅ |
| Both | "Collaborative Research: US GO-SHIP 2021-2026 Repeat Hydrography, Carbon and Tracers", 2021-03-01 to 2029-02-28 | ✅ |
| Separate awards | ¹⁴C (2046987 UW, 2046475 WHOI), P18 ³H/³He (1947640 WHOI, 1947822 UVA), trace metals, microstructure, floats | ✅ |
| NOAA GOMO | Co-funds GO-SHIP and CCHDO; award NA25NMFX432C0003; $170,000 to CCHDO in FY2023 | ✅ |
| NOAA GOMO scope | Staff, ship time, labs or hosting? | 🟠 |
| Ship time | Separate from science: NSF ship operations (UNOLS), NOAA fleet days | 🟣 |

## People

| Person | Role | |
|---|---|---|
| Lynne Talley, Sarah Purkey | US GO-SHIP PIs | ✅ |
| Alison Macdonald (WHOI) | Project manager, co-chair | ✅ 🟣 |
| Melissa Miller (Scripps) | Day-to-day coordination; formerly ODF chemist on many cruises; not on US GO-SHIP pages | 🟣 |
| Brendan Carter | Co-chair | ✅ |
| Karen I. Stocks | CCHDO director and PI; also leads R2R | ✅ |
| Andrew Barna | CCHDO lead developer; wrote ~all public code (97.5% of `hydro`; all of `params`, `auth`, `dpo`); Argo CTD Reference Database; `r2r_ctd` | ✅ 🟣 |
| Carolina Berys, Savannah Lewis, Elisa Aitoro, Alan Yang, Andre Dos Santos | CCHDO data managers and developer | ✅ |
| James H. Swift | CCHDO science advisor; PI 1997 to 2018 | ✅ |
| Sean C. Kennan, Elizabeth Canuel | NSF program officers | ✅ |
| David Legler | NOAA GOMO director | 🟣 |
| Terry Appelgate (Scripps) | PI of the UNOLS award CCHDO relies on (number not found yet) | 🟣 |

## Archives

### CCHDO

- **CLIVAR and Carbon Hydrographic Data Office**, Scripps, UC San Diego · cchdo.ucsd.edu 🟣
- Archive of record for CTD and bottle data · 2,500+ expeditions · WHP-Exchange and CF netCDF with WOCE flags · cruise
  pages keep submitted and merged files with history · code on GitHub `cchdo` 🟣 ✅
- **NSF 2319079**: 2023-10-01 to 2028-09-30, $3,499,264 (FY23 $655,280 · FY24 $677,684 · FY25 $1,418,698 · FY26
  $747,602) ✅
- **Funding history**, one NSF funder since 1992 ✅

  | Years | Award | Note |
  |---|---|---|
  | 1992–1997 | 9106184 | WOCE office at WHOI, PI Joyce |
  | 1997–2004 | 9634281, 0117767 | Moved to Scripps, PI Swift |
  | 2003–2019 | 0327555, 0824992, 1332917 | As CCHDO, PI Swift |
  | 2018–2028 | 1829814, 2319079 | PI Stocks |
  | 2015–2024 | 1540966, 2026776 + 2026954 | EarthCube extras |

- **Copies**: NCEI gets full holdings about 3 to 4 times a year (or did) 🟣 · OCADS and WOD · UC San Diego Library
  snapshots, DOI 10.6075/J0CCHAM8, same campus ✅ · GLODAP
- **Shared failure**: UNOLS funding supports both GO-SHIP cruises and part of CCHDO (DIRS-4, RRS-4) 🟣

### R2R

- Rolling Deck to Repository: underway data for the whole US academic fleet; submits to NCEI ✅
- Awards: 0947828 (2009–15) · 1447797 (2014–20, Columbia) · 1949707 (2019–25, Columbia) · **2439640** (2025–29,
  Scripps lead, PI Stocks; $5,433,883 of $8,988,181) ✅
- Lead moved Columbia → Scripps in 2025 (RRS-5 test). Own A1 and A2 runs (user's decision) ✅

### BCO-DMO

- Holds 82 datasets for TN303, a GEOTRACES cruise. Gets its own runs only if Part 1 finds it is the archive of
  record for something on an ordinary GO-SHIP cruise 🟠

### Example cruise TN303

CCHDO expocode `325020131025` · CTD and bottle at CCHDO · 15 underway datasets at R2R · 82 datasets at BCO-DMO.

## Instruments and suppliers

| Item | What we know | |
|---|---|---|
| CTD | Sea-Bird SBE 911plus on every GO-SHIP cruise found; RBR (6000 m CTD, ad only) and NKE named as other makers | 🟣 + web search |
| Dickson CRMs | Scripps; single supplier? | 🟠 |
| IAPSO Standard Seawater | OSIL, UK; single supplier? | 🟠 |
| Nutrient RMs | KANSO, Japan; single supplier? | 🟠 |
| Part 5 dependency list | Ships, CTDs, rosettes and LADCPs, RMs, tracer labs, ODF, floats (partner) | 🟣 complete |

CTD sources: [WHOI HLY2401 calibration report](https://aon.whoi.edu/ctd/hly2401/HLY2401_CTD_Calibration_Report.pdf) ·
[BCO-DMO MV1310](https://www.bco-dmo.org/dataset/527121/description) ·
[Sea-Bird SBE 911plus](https://www.seabird.com/products/sbe-911plus-ctd) ·
[Oceanography 32(1)](https://oceanographydigital.tos.org/flip-book/110286/305542/page/8) ·
[Dever 2024](https://rbr-global.com/wp-content/uploads/2025/10/Dever_2024_RBRargo_deep.pdf) ·
[NASA CASEI CTD](https://impact.earthdata.nasa.gov/casei/instrument/CTD)

## Files

```
lto/
├── README.md                              LTO layout and decisions
├── batches/P0_batch-02_oceans-must-save.md   run 0: directory fill, 5 ocean programs
├── programs/go-ship/
│   ├── go-ship-run-sheet.md               run order, limits, steps
│   ├── go-ship_Rstar_query_pt1.md         overview
│   ├── go-ship_Rstar_query_pt2.md         processing, calibration, QC
│   ├── go-ship_Rstar_query_pt3.md         people and funding routes
│   ├── go-ship_Rstar_query_pt4.md         threats (runs last)
│   ├── go-ship_Rstar_query_pt5.md         dependencies and alternatives
│   └── expert-input.md                    the user's input, items 1–28
└── archives/
    ├── cchdo/A1_…  A2_…                    CCHDO threats, resilience
    └── r2r/A1_…  A2_…                      R2R threats, resilience
rstar-pipeline/processing/research-queries/archive-query-plan.md   shared archive register
rstar-pipeline/input/web-research/archives/noaa-ncei/              NCEI runs, reused
notes/go-ship-cchdo/
├── go-ship-data-chain.html                the page's source
├── GO-SHIP_CCHDO_HANDOFF.md               long version
└── README.md                              this file
HANDOFF.md                                 whole-project handoff
```

## Run plan

10 sessions, about 300 minutes of limits. Rewrite with `/rewrite-research-query`, run with `/broad-web-research` in
`Rstar_query_results`.

| # | Run | Tier | Limits | Needs first |
|---|---|---|---|---|
| 0 | P0 Batch 02 | standard | 20 min / 240k | |
| 1 | Part 1 overview | standard | 20 / 240k | run 0 |
| 2 | Part 2 processing | standard | 20 / 240k | Part 1 |
| 3 | Part 3 people | standard | 25 / 320k | Part 1 |
| 4 | CCHDO A2 | standard | 40 / 320k | Part 1 |
| 5 | CCHDO A1 | deep | 40 / 320k | CCHDO A2 |
| 5a | R2R A2 | standard | 40 / 320k | Part 1 |
| 5b | R2R A1 | deep | 40 / 320k | R2R A2 |
| 6 | Part 5 dependencies | deep | 25 / 320k | Parts 1, 2 |
| 7 | Part 4 threats | deep | 25 / 320k | all others |

1. ~~Review~~ **done 2026-12-02** (expert input items 15–28)
2. Rewrite run 0, Parts 1–3 and 5, CCHDO A2, R2R A2 together; each A1 after its A2; Part 4 last
3. Replace `<date>` with real run folder names
4. Run each in its own session
5. Copy results: run 0 → `lto/web-research/p0-batches/` · Parts → `lto/web-research/go-ship/` · CCHDO, R2R →
   `rstar-pipeline/input/web-research/archives/cchdo/`, `…/r2r/`
6. Claude: contacts check, categorize the 19 subcategories, gaps note, website if wanted

## The GO-SHIP Data Chain page

**Link:** https://claude.ai/artifact/M1mxJXRkp6Lu8PaBcgHhvt (private; share from the page's Share menu)
**Source:** `notes/go-ship-cchdo/go-ship-data-chain.html`

### Sections

1. Header with a "no runs yet" notice
2. At a glance: the program, the money, the people
3. Legend: ✅ Confirmed · 🟣 Expert input · 🟠 To confirm · 🔴 Weak point
4. **Dependency tree**: seven numbered levels, 28 clickable nodes
5. Detail panel for the selected node
6. Where it could break (six weak points with R\* codes)
7. What the runs still have to answer (nine questions)

### The seven levels

```
01 Funding and coordination   NSF science · separate tracer awards · NOAA GOMO · ship-time funding⚠ · program office⚠ · NSF archive awards
02 Ships                      UNOLS⚠ · Ronald H. Brown · other nations' ships
03 Instruments and standards  CTD/rosette/LADCP⚠ · reference materials⚠ · methods and accuracy
04 At sea                     hydrography · carbon · tracers⚠ · underway · Argo deployments
05 After the cruise           calibration and QC · CCHDO data team and code⚠
06 Archives and copies        CCHDO · R2R · BCO-DMO · NCEI · UC San Diego Library⚠
07 Synthesis and analysis     GLODAP · WOD/WOA · Argo salinity correction · heat, carbon and circulation science
```

⚠ = weak point. Ship-time funding links to both the ships **and** the CCHDO team, which is the shared failure.

### How it works

- Click a node: amber lines and boxes show what it **needs**; blue shows what **would be hurt** if it failed. The
  panel lists both, with counts. Click again or "Clear selection" to reset.
- Opens with **ship-time funding** selected. Change `var sel = "shipfund"` to `null` for no default.
- Nodes live in the `N` array in the inline script: `{ id, b, nm, sb, st, risk, deps, note }`. Edges are drawn from
  `deps`. Edit facts there.
- Light and dark themes from CSS tokens; Archivo, IBM Plex Sans and IBM Plex Mono.

### Updating it

1. Read the artifact first (Artifact tool, `action: "read"`, the URL above).
2. Edit `notes/go-ship-cchdo/go-ship-data-chain.html`.
3. Publish with that `file_path` **and** the `url`. Without `url` you get a new artifact. No `icon` on updates.
4. Add no facts from model knowledge unless marked 🟠.

## Open items and next steps

- [ ] Remaining CCHDO review questions: hosting and backups, certification, ODF, R2R
- [ ] Three USCRN pilot template changes for GO-SHIP (see `HANDOFF.md`)
- [ ] Rewrite and run the 10 sessions
- [ ] BCO-DMO A1/A2 if Part 1 calls for it
- [ ] Categorize GO-SHIP; gaps note; update the page and `HANDOFF.md`
- [ ] Commit on `develop` when the user asks
