# sanh2o

Independent open-data systems research, browser simulators, and empirical audits across **water, infrastructure, law, engineering standards, energy grids, medicine, supply chains, and public economics**.

Every live tool runs directly in the browser with **zero paywall and zero login** — backed by reproducible source code, primary public datasets, and explicit uncertainty bounds.

> **Interactive portfolio:** [sanh2o.github.io](https://sanh2o.github.io/) · **309 classified repositories** · **1547 bundled hub studies** · **306 live GitHub Pages apps**

---

## Tier Hierarchy

Repositories on this profile are organized with native GitHub topics (`tier-0` → `tier-3`, `open-calc-hub`, and `cat-*`) plus themed `open-calc-*` hub monorepos for Tier 3 studies:

| Tier | What Lives Here | GitHub Filter | Web Index |
|---|---|---|---|
| **Tier 0** | Original research & frontier benchmarks *(reserved — 1 step ahead of GlobalFloodBench)* | [`topic:tier-0`](https://github.com/sanh2o?tab=repositories&q=topic%3Atier-0) | — |
| **Tier 1** | **16** flagship systems, atlases & empirical audits (standalone) | [`topic:tier-1`](https://github.com/sanh2o?tab=repositories&q=topic%3Atier-1) | [`/tier/1/`](https://sanh2o.github.io/tier/1/) |
| **Tier 2** | **45** simulators, benchmarks & domain observatories (standalone) | [`topic:tier-2`](https://github.com/sanh2o?tab=repositories&q=topic%3Atier-2) | [`/tier/2/`](https://sanh2o.github.io/tier/2/) |
| **Tier 3** | **10** themed hubs (**1547** studies) + **234** standalone studies & tools | [`topic:open-calc-hub`](https://github.com/sanh2o?tab=repositories&q=topic%3Aopen-calc-hub) · [`topic:tier-3`](https://github.com/sanh2o?tab=repositories&q=topic%3Atier-3) | [`/tier/3/`](https://sanh2o.github.io/tier/3/) |

---

## Tier 0 — Original Research *(Reserved)*

Reserved for serious, original frontier research and formal benchmarks (**one step ahead of `GlobalFloodBench`**) — each published as a standalone repository with a formal working paper/artifact, reproducible evaluation suite, and GitHub Pages site.

| Repository | Live | Domain | Scope | Summary |
|---|---|---|---|---|
| [`fare-wedge-play`](https://github.com/sanh2o/fare-wedge-play) | [Live](https://sanh2o.github.io/fare-wedge-play/) | Mobility, Transit & Logistics | US, Global | Tier 0 empirical audit of 292.5M NYC TLC Uber/Lyft trips (2019-2026), exact 3-way fare bridge, Jan-2025 CBD fee, rain-shock pass-through, 3-solver 263-zone spatial self-play (prereg-v1, H1-H3 falsified), and exploratory 60s-batch Pareto frontier (YMMV). |
| [`pillar-two-play`](https://github.com/sanh2o/pillar-two-play) | [Live](https://sanh2o.github.io/pillar-two-play/) | Civic Systems, Housing, Tax & Economy | Global | Tier 0: exact Decimal + Numba OECD Pillar Two (GloBE) engine, Z3 cliff catalog (C1-C8), 250k-MNE 55-country Stackelberg-Nash self-play vs prereg-v1 (H1 not settled, H2 falsified) and 6-mechanism Pareto frontier (H3 supported). Corrected 2026-12-25: the world revenue result is withdrawn. |
| [`signal-cap-play`](https://github.com/sanh2o/signal-cap-play) | [Live](https://sanh2o.github.io/signal-cap-play/) | Civic Systems, Housing, Tax & Economy | US, Global | Tier 0: two-sided matching congestion, SEC 10-K subsidy withdrawal (MTCH 2-CIK stitch 0.000000% diff), 3-solver equilibria (H1-H3 falsified vs prereg-v1), exploratory k* Pareto frontier (Hiring k=15, Partner k=20+SLA), and 68.4% SpeedDating YMMV latent variance. |

---

## Tier 1 — Flagship Systems, Atlases & Empirical Audits (16)

Multi-dataset flagship observatories, forensic screens, and urban/infrastructure systems · [Filter on GitHub](https://github.com/sanh2o?tab=repositories&q=topic%3Atier-1) · [Matrix View](https://sanh2o.github.io/tier/1/)

| Repository | Live | Domain | Scope | Summary |
|---|---|---|---|---|
| [`bullwhip-ledger`](https://github.com/sanh2o/bullwhip-ledger) | [Live](https://sanh2o.github.io/bullwhip-ledger/) | Manufacturing, Food | US, Global | FRED/Census M3 bullwhip ratios & backlog walls (1992–2026), SEC EDGAR 23-firm 4-echelon DIO/CCC panel, Moody's BAA Double Squeeze & Beer-Game lab. |
| [`chokepoint-atlas`](https://github.com/sanh2o/chokepoint-atlas) | [Live](https://sanh2o.github.io/chokepoint-atlas/) | Manufacturing, Food | Global | Global maritime, land-border, and hydro-climate supply-chain chokepoint observatory and cascade lab. |
| [`esg-screen`](https://github.com/sanh2o/esg-screen) | [Live](https://sanh2o.github.io/esg-screen/) | Civic Systems, Housing, Tax | India, US, Global | Zero-LLM deterministic forensic integrity screen & browser-local XBRL linter for corporate sustainability filings (India SEBI BRSR n=2,395, prereg-v1, aggregate-only). |
| [`fsi-atlas`](https://github.com/sanh2o/fsi-atlas) | [Live](https://sanh2o.github.io/fsi-atlas/) | Mobility, Transit | India | 5-city Indian building stock, occupancy & real FSI atlas (1.89M buildings, 20.36B sq ft) across Mumbai, Pune, Bengaluru, Hyderabad & Chennai. |
| [`indian-cinema-observatory`](https://github.com/sanh2o/indian-cinema-observatory) | [Live](https://sanh2o.github.io/indian-cinema-observatory/) | Languages, Tooling | India | More than a century of Indian films by language, year, director and composer, from Wikidata. |
| [`itat-case-atlas`](https://github.com/sanh2o/itat-case-atlas) | [Live](https://sanh2o.github.io/itat-case-atlas/) | Civic Systems, Housing, Tax | India | How 7,777 income-tax appeals ended at India's Income Tax Appellate Tribunal, in totals only. |
| [`kar-kaaran`](https://github.com/sanh2o/kar-kaaran) | [Live](https://sanh2o.github.io/kar-kaaran/) | Civic Systems, Housing, Tax | India | Kar aur Kaaran: sourced network map of India's direct and indirect tax state (43 bodies, 80 links, 89 quoted statutory provisions, deadwood analysis, and draft paper). |
| [`koyna-atlas`](https://github.com/sanh2o/koyna-atlas) | [Live](https://sanh2o.github.io/koyna-atlas/) | Hydrology, Climate | India | Koyna's used hydropower water for Mumbai: five routes, eight criteria, Pen/Alibag comparison, and desalination at ₹10–20/kL by 2045. |
| [`margagrid`](https://github.com/sanh2o/margagrid) | [Live](https://sanh2o.github.io/margagrid/) | Mobility, Transit | Global, US, Canada, India | MargaGrid \| Continental open geospatial road spine, empirical mobility/crash/actuarial reality ledger, and WIP-capped deterministic lenses (UrbanAVSim v2 & Actuarial Gap Lab). |
| [`mumbai-atlas`](https://github.com/sanh2o/mumbai-atlas) | [Live](https://sanh2o.github.io/mumbai-atlas/) | Mobility, Transit | India | Mumbai to Alibag under the harbour: interactive rail-tunnel, ridership, jobs ratio, cost, and land-use study. |
| [`nagara-atlas`](https://github.com/sanh2o/nagara-atlas) | [Live](https://sanh2o.github.io/nagara-atlas/) | Mobility, Transit | Global, India | Nine cities at one 48 km scale: eight real metros compared alongside a tested car-free design for 10 million people in a hot, humid desert. |
| [`paper-atlas`](https://github.com/sanh2o/paper-atlas) | [Live](https://sanh2o.github.io/paper-atlas/) | Languages, Tooling | Global | PaperAtlas: sanitized public sanh2o synthesis monograph (12 pp., 106 refs), 29 public manuscripts with embedded PDFs, 6-axis publish-worthiness audit, 590 deduplicated citations with symmetric backlinks, and D3 v7 force-directed network. |
| [`power-law-atlas`](https://github.com/sanh2o/power-law-atlas) | [Live](https://sanh2o.github.io/power-law-atlas/) | Languages, Tooling | Global | Tier 1 Power Law Bibliography & Atlas: 68 empirical tail distributions (186 fits) across global, Africa, South America, and SE Asia datasets plus 225 API-verified references. |
| [`setu`](https://github.com/sanh2o/setu) | [Live](https://sanh2o.github.io/setu/) | Civic Systems, Housing, Tax | India | Open, deterministic bridge between India's Income-tax Act, 1961 and Income-tax Act, 2025 — word-level concordance, chapter redlines, and zero-upload statutory clock explorer |
| [`terabharatframe`](https://github.com/sanh2o/terabharatframe) | [Live](https://sanh2o.github.io/terabharatframe/) | Civic Systems, Housing, Tax | India | Who governs what in India: 21 areas of government tied to constitutional entries and ministries, with the route of an income-tax appeal. |
| [`tier-two-blindspot`](https://github.com/sanh2o/tier-two-blindspot) | [Live](https://sanh2o.github.io/tier-two-blindspot/) | Manufacturing, Food | Global | Empirical audit of global supply-chain concentration, TiVA 2026 Assembly Illusion, US-vs-EU tariff divergence, and USGS 2026 critical minerals. |

---

## Tier 2 — Simulators, Benchmarks & Domain Observatories (45)

Domain-scale simulators, multi-jurisdiction benchmarks, and regional atlases · [Filter on GitHub](https://github.com/sanh2o?tab=repositories&q=topic%3Atier-2) · [Matrix View](https://sanh2o.github.io/tier/2/)

| Repository | Live | Domain | Scope | Summary |
|---|---|---|---|---|
| [`ans`](https://github.com/sanh2o/ans) | [Live](https://sanh2o.github.io/ans/) | Heritage, Astronomy | India | ANS (Archaeological, Astronomical & Lore-Audit Studies): reproducible open-data audits of Indian heritage & lore (Nautapa monsoon, Konark wheels, 5 Surya Tilak temples, Thanjavur shadow, Sumerpur lapwings, Samrat Yantra) with offline explorers and LaTeX preprints. |
| [`canada-no-vacancy`](https://github.com/sanh2o/canada-no-vacancy) | [Live](https://sanh2o.github.io/canada-no-vacancy/) | Civic Systems, Housing, Tax | Canada | No Vacancy: animated municipality-level picture of Canada's people vs. homes (2006–2025) from Statistics Canada and CMHC open data. |
| [`executable-standards`](https://github.com/sanh2o/executable-standards) | [Live](https://sanh2o.github.io/executable-standards/) | Civic Systems, Housing, Tax | Global | Works in X, fails in Y: openly published engineering codes of 7 jurisdictions as pint unit-checked Python, clause cards and tests. Research and education, not for design. |
| [`finance-atlas`](https://github.com/sanh2o/finance-atlas) | [Live](https://sanh2o.github.io/finance-atlas/) | Civic Systems, Housing, Tax | US | How 37 large US companies turn revenue into cash and what they spend it on, from their own SEC filings. |
| [`money-atlas`](https://github.com/sanh2o/money-atlas) | [Live](https://sanh2o.github.io/money-atlas/) | Civic Systems, Housing, Tax | Canada | MoneyAtlas — Follow a Canadian bakery loan through bank settlement, production, trade and offshore dollars in an interactive accounting lab. |
| [`ris-india`](https://github.com/sanh2o/ris-india) | [Live](https://sanh2o.github.io/ris-india/) | Civic Systems, Housing, Tax | India | Research Integrity Screen India: open checks for numbers, references and text that do not add up in research papers. |
| [`south-asian-media-audit`](https://github.com/sanh2o/south-asian-media-audit) | [Live](https://sanh2o.github.io/south-asian-media-audit/) | Civic Systems, Housing, Tax | Global, India, US, Canada | 15-year empirical audit (2012-2026) of South Asian vs. Indian media attribution bias and selective non-naming across 6 Western English-language regions. |
| [`worldsim`](https://github.com/sanh2o/worldsim) | [Live](https://sanh2o.github.io/worldsim/) | Civic Systems, Housing, Tax | Global | Browser game of the world economy: about 180 countries from IMF figures for 2026, central-bank, government and household seats, 14 historical crises, shared multiplayer worlds. |
| [`bharata-bhasha-atlas`](https://github.com/sanh2o/bharata-bhasha-atlas) | [Live](https://sanh2o.github.io/bharata-bhasha-atlas/) | Languages, Tooling | India | Indian-languages observatory exploring phonology, scripts, loanwords, dialects, grammar, and etymology. |
| [`hilberts-kitchen`](https://github.com/sanh2o/hilberts-kitchen) | [Live](https://sanh2o.github.io/hilberts-kitchen/) | Languages, Tooling | Global | An endless 3D tiled wall of 354 foods and 63 techniques yielding 16.8 nonillion 5-pick dishes, each rebuilt from a single room number. |
| [`hilberts-wardrobe`](https://github.com/sanh2o/hilberts-wardrobe) | [Live](https://sanh2o.github.io/hilberts-wardrobe/) | Languages, Tooling | Global | An endless 3D cloakroom of 189 garments and 48 colours yielding 11.7 octillion 5-piece outfits, each rebuilt from a single ticket number. |
| [`knowledge-atlas`](https://github.com/sanh2o/knowledge-atlas) | [Live](https://sanh2o.github.io/knowledge-atlas/) | Languages, Tooling | India, Global | Unbroken evolutionary knowledge graph (Pre-School S0 to Frontier S9) comparing 13 Indian curricula vs 7 global benchmarks, 5Q mastery gates, and 12 languages. |
| [`rickshaw-raja`](https://github.com/sanh2o/rickshaw-raja) | [Live](https://sanh2o.github.io/rickshaw-raja/) | Languages, Tooling | India | Drive an auto-rickshaw through one working day in a small Indian town: eight passengers, haggling, a horn that matters and cows that do not care. A 3D browser game in one file. |
| [`test-cricket-atlas`](https://github.com/sanh2o/test-cricket-atlas) | [Live](https://sanh2o.github.io/test-cricket-atlas/) | Languages, Tooling | India, Global | Interactive Longhand Test Cricket Atlas: 25 iconic Test series (2001-2025) with factual keen-eye motifs, 3 WTC Finals (2021/2023/2025), both Tied Tests (1960 & 1986), and 5 classic standalone Tests with interactive Test Cards and verified Cricsheet recount provenance. |
| [`canada-grid-sim`](https://github.com/sanh2o/canada-grid-sim) | [Live](https://sanh2o.github.io/canada-grid-sim/) | Electric Grids & Energy | Canada | Pan-Canada electric grid observatory across all 13 provinces & territories with 71-bus linearized DC power flow and stress tests. |
| [`grid-atlas`](https://github.com/sanh2o/grid-atlas) | [Live](https://sanh2o.github.io/grid-atlas/) | Electric Grids & Energy | Japan | Satellite-to-socket East Japan 50 Hz island grid observatory (500 kV HVDC to 3 kW cooktop, market curtailment, swing-equation blackout & black-start labs). |
| [`ayurveda-atlas`](https://github.com/sanh2o/ayurveda-atlas) | [Live](https://sanh2o.github.io/ayurveda-atlas/) | Health, Medicine | India | A source-cited atlas of 76 conditions in Ayurveda: classical sources, pharmacology and safety, and what trials found, kept in separate tiers. |
| [`canada-healthcare-access`](https://github.com/sanh2o/canada-healthcare-access) | [Live](https://sanh2o.github.io/canada-healthcare-access/) | Health, Medicine | Canada | Pan-Canada Healthcare Access Observatory & audited 2024 Statistics Canada adult specialist-wait survey explorer (strict CIHI licensing firewall). |
| [`hospital-sim`](https://github.com/sanh2o/hospital-sim) | [Live](https://sanh2o.github.io/hospital-sim/) | Health, Medicine | India, Canada | Real-time browser-based hospital operations simulator, Role-Play Studio, and 160-case Doctor's Ladder. |
| [`medicine-atlas`](https://github.com/sanh2o/medicine-atlas) | [Live](https://sanh2o.github.io/medicine-atlas/) | Health, Medicine | India, Global | Comprehensive medicines observatory & 20 sub-dashboards (Drug Atlas, Playbacks, Trials vs Burden, Quality & Shortages, Pharma R&D, Hospital COO). |
| [`medscope-workbench`](https://github.com/sanh2o/medscope-workbench) | — | Health, Medicine | Global | Side-by-side open-weight medical AI evaluation workbench (CXR, dermatology, imaging, clinical text) with consensus, RadEval scoring, de-identification, and Solvability Atlas. |
| [`opendrug-supply-radar`](https://github.com/sanh2o/opendrug-supply-radar) | [Live](https://sanh2o.github.io/opendrug-supply-radar/) | Health, Medicine | Global | Official medicine shortage, recall and quality-alert records (FDA, EMA, CDSCO) matched exactly to 50 WHO essential medicines. Research and education only. |
| [`placebo-atlas`](https://github.com/sanh2o/placebo-atlas) | [Live](https://sanh2o.github.io/placebo-atlas/) | Health, Medicine | Global | A source-cited atlas of 62 conditions: what homeopathy textbooks prescribe, what dilution leaves in the bottle, what placebo research explains, and what trials found. |
| [`trialwatch`](https://github.com/sanh2o/trialwatch) | [Live](https://sanh2o.github.io/trialwatch/) | Health, Medicine | Global, US | Aggregate clinical-trial reporting lag, survival curves, disease coverage & early terminations from official NIH/NLM ClinicalTrials.gov v2. |
| [`ward-runner`](https://github.com/sanh2o/ward-runner) | [Live](https://sanh2o.github.io/ward-runner/) | Health, Medicine | Global | A retro browser game about one nurse on six hospital floors: answer the call bells with the right item, keep your hands clean, hand over and take the lift up. One file, works on phones. |
| [`drought-interp-lab`](https://github.com/sanh2o/drought-interp-lab) | [Live](https://sanh2o.github.io/drought-interp-lab/) | Hydrology, Climate | US | 2012 TAMU Thesis Revisited: 13-method spatial drought interpolation benchmark across 7 indices, 3 CONUS networks (USHCN, NWS COOP, USCRN), conformal intervals, and Mineral Editorial observatory. |
| [`global-flood-bench`](https://github.com/sanh2o/global-flood-bench) | [Live](https://sanh2o.github.io/global-flood-bench/) | Hydrology, Climate | Global, India, US, Canada | Compare five historical floods, inspect model failures and test a watershed with local data, OpenStreetMap and transparent evidence ratings. |
| [`hydrogis-solve`](https://github.com/sanh2o/hydrogis-solve) | — | Hydrology, Climate | Global | Open problems, cross-field rediscovery atlas, certified benchmarks, and Left to Solve proposal packets in hydrology and GIS. |
| [`india-agri-sim`](https://github.com/sanh2o/india-agri-sim) | [Live](https://sanh2o.github.io/india-agri-sim/) | Hydrology, Climate | India | IndiaAgriSim: 641-district, 8-crop daily FAO-56 soil-moisture, NASA POWER PAR, IMD terminal-heat & yield-gap simulator coupled to IndiaLithoSoil and GRACE-FO. |
| [`india-geo-harness`](https://github.com/sanh2o/india-geo-harness) | [Live](https://sanh2o.github.io/india-geo-harness/) | Hydrology, Climate | India | Non-destructive Pan-India geospatial base-layer explorer: elevation, OSM spine, IMD climate, and tunnel/desal pumping counterfactuals. |
| [`india-litho-soil`](https://github.com/sanh2o/india-litho-soil) | [Live](https://sanh2o.github.io/india-litho-soil/) | Hydrology, Climate | India | IndiaLithoSoil: Unified Soil, Geology, Subsurface & Satellite Observatory for India (18 SGFUs, SoilGrids v2.0 + WRB, Bedrock/Regolith Depth, GLiM 250 m, GRACE-FO TWS trend, 12 Sentinel-2 L2A chips, 511-basin & 641-district crosswalks). |
| [`india-monsoon-water`](https://github.com/sanh2o/india-monsoon-water) | [Live](https://sanh2o.github.io/india-monsoon-water/) | Hydrology, Climate | India | 125-year (1901-2025) IMD rainfall atlas across 641 districts with interactive rainwater harvesting & managed aquifer recharge simulator. |
| [`india-water-sim`](https://github.com/sanh2o/india-water-sim) | [Live](https://sanh2o.github.io/india-water-sim/) | Hydrology, Climate | India | Hybrid All-India daily hydrology simulator: 511 sub-basins (CAMELS-IND + Copernicus DEM), calibrated HBV-light water balance & rule-curve reservoirs running in the browser. |
| [`retro-engineering`](https://github.com/sanh2o/retro-engineering) | [Live](https://sanh2o.github.io/retro-engineering/) | Hydrology, Climate | India | Historical engineering studies of Indian infrastructure. Khadakwasla gate storage, archival accounts, reproducible tests and an interactive field guide. |
| [`ten-thousand-monsoons`](https://github.com/sanh2o/ten-thousand-monsoons) | [Live](https://sanh2o.github.io/ten-thousand-monsoons/) | Hydrology, Climate | Global | A small 3D island lives through 10,000 monsoons in about seven minutes. Rain carves the rivers, towns rise along them and vanish, and a chronicle writes it down. Stream-power erosion and D8 river routing in one page. |
| [`facility-atlas`](https://github.com/sanh2o/facility-atlas) | [Live](https://sanh2o.github.io/facility-atlas/) | Manufacturing, Food | Global | Modular facility operations simulator comparing humans-only, hybrid, and robot-only building workflows. |
| [`farm-to-table-atlas`](https://github.com/sanh2o/farm-to-table-atlas) | [Live](https://sanh2o.github.io/farm-to-table-atlas/) | Manufacturing, Food | Global | Farm-to-table supply-chain observatory and game across an 8-stage food spine. |
| [`manufacturing-atlas`](https://github.com/sanh2o/manufacturing-atlas) | [Live](https://sanh2o.github.io/manufacturing-atlas/) | Manufacturing, Food | India, Global | Atlas of how things are made, where their raw materials come from and what India can climb into, with four industries end to end: cars, petrochemicals, steel and medicines. |
| [`robot-atlas`](https://github.com/sanh2o/robot-atlas) | [Live](https://sanh2o.github.io/robot-atlas/) | Manufacturing, Food | Global | Physical automation & robotics capabilities observatory breaking real-world workflows into atomic physics primitives. |
| [`subsurface-quarry`](https://github.com/sanh2o/subsurface-quarry) | [Live](https://sanh2o.github.io/subsurface-quarry/) | Manufacturing, Food | India, Global | Mining Your Own City's Bedrock: autonomous TBM tunneling, robotic quarries & earth-moving physics for India's 10–20× concrete boom (2040–2060). |
| [`canada-logistics-sim`](https://github.com/sanh2o/canada-logistics-sim) | [Live](https://sanh2o.github.io/canada-logistics-sim/) | Mobility, Transit | Canada | Pan-Canada postal, rail, air, ferry, and last-mile delivery network simulator spanning all 13 provinces & territories (1,643 FSAs). |
| [`india-bus-atlas`](https://github.com/sanh2o/india-bus-atlas) | [Live](https://sanh2o.github.io/india-bus-atlas/) | Mobility, Transit | India | Pan-India 20-year electric bus transition atlas across 26 Indian states & UTs (74 GTFS feeds, 68,066 routes, 5,158 hill routes, Top 40 NH swap/solar hubs). |
| [`india-rail-sim`](https://github.com/sanh2o/india-rail-sim) | [Live](https://sanh2o.github.io/india-rail-sim/) | Mobility, Transit | India | Browser-only simulator of the Indian Railways network (8,986 stations and 9,999 trains, NTES timetable of 2026). |
| [`indian-rail-electrification-payback`](https://github.com/sanh2o/indian-rail-electrification-payback) | [Live](https://sanh2o.github.io/indian-rail-electrification-payback/) | Mobility, Transit | India | Indian Railways electrification, traction, doubling & signalling payback (2000-2026): tonnage-adjusted counterfactual, 12 worked examples, Marhowra friction stress test, 4-pillar audit, and reproducible PDF paper. |
| [`urban-av-sim`](https://github.com/sanh2o/urban-av-sim) | [Live](https://sanh2o.github.io/urban-av-sim/) | Mobility, Transit | Global | Real OpenStreetMap urban traffic & autonomous mobility simulator across Singapore, Barcelona, and San Francisco. |

---

## Tier 3 — Themed Open-Calculation Hubs (10 hubs · 1547 studies)

All new Tier 3 single-question open-data calculations bundle into these 10 themed hub repositories (scrollable index at `/`, each study at `/<slug>/`) · [Filter Hubs on GitHub](https://github.com/sanh2o?tab=repositories&q=topic%3Aopen-calc-hub) · [Matrix View](https://sanh2o.github.io/tier/3/)

| Hub Repository | Theme | Studies | Live Hub | Summary |
|---|---|---:|---|---|
| [`open-calc-energy-grid`](https://github.com/sanh2o/open-calc-energy-grid) | Energy & the grid | **142** | [Live](https://sanh2o.github.io/open-calc-energy-grid/) | 142 interactive open-data calculation studies covering load-shedding, diesel gensets, solar dust, cooling peaks, EVs, transmission losses, heat pumps, and new grid loads. |
| [`open-calc-finance-ops`](https://github.com/sanh2o/open-calc-finance-ops) | Money, finance & ops | **146** | [Live](https://sanh2o.github.io/open-calc-finance-ops/) | 146 interactive open-data calculation studies covering payment rails, remittances, inflation half-life, shrinkflation, bond duration, mortgages, pensions, and sovereign debt math. |
| [`open-calc-health-medicine`](https://github.com/sanh2o/open-calc-health-medicine) | Health & medicine | **150** | [Live](https://sanh2o.github.io/open-calc-health-medicine/) | 150 interactive open-data calculation studies covering blood banks, hospital queues, cataract workflows, drug pricing, diagnostics, noise dose, and textbook epidemiology. |
| [`open-calc-industry-food`](https://github.com/sanh2o/open-calc-industry-food) | Manufacturing & supply chains | **164** | [Live](https://sanh2o.github.io/open-calc-industry-food/) | 164 interactive open-data calculation studies covering pallets, containers, e-waste, LCA, cold chains, fertilizers, factory BOMs, and supply-chain bottlenecks. |
| [`open-calc-language-culture`](https://github.com/sanh2o/open-calc-language-culture) | Language, education & media | **170** | [Live](https://sanh2o.github.io/open-calc-language-culture/) | 170 interactive open-data calculation studies covering translations, SMS character taxes, cinema loudness, admission selectivity, research integrity, chess Elo, penalties, and DLS curves. |
| [`open-calc-law-governance`](https://github.com/sanh2o/open-calc-law-governance) | Law, tax & governance | **130** | [Live](https://sanh2o.github.io/open-calc-law-governance/) | 130 interactive open-data calculation studies covering statute inflation, tax float, tribunal backlogs, stamp duties, electoral formulas, copyright terms, and land fragmentation. |
| [`open-calc-mobility`](https://github.com/sanh2o/open-calc-mobility) | Mobility & cities | **142** | [Live](https://sanh2o.github.io/open-calc-mobility/) | 142 interactive open-data calculation studies covering transit queues, speed breakers, parking, BRT corridors, ferries, canals, and urban mobility across India, Africa, Latin America, Europe, and North America. |
| [`open-calc-patterns-systems`](https://github.com/sanh2o/open-calc-patterns-systems) | Patterns & digital systems | **190** | [Live](https://sanh2o.github.io/open-calc-patterns-systems/) | 190 interactive open-data calculation studies covering subsea cable latency, funnel plots, Simpson's paradox, Wright's law, Kingman queues, Benford's law, LEO reentry, Zipf cities, and network cascades. |
| [`open-calc-time-heritage`](https://github.com/sanh2o/open-calc-time-heritage) | Time, calendars & lore | **150** | [Live](https://sanh2o.github.io/open-calc-time-heritage/) | 150 interactive open-data calculation studies covering ancient aqueducts, qanats, terraces, pyramids, calendar drift, star compasses, and folk weather forecasts. |
| [`open-calc-water-climate`](https://github.com/sanh2o/open-calc-water-climate) | Water, earth & climate | **163** | [Live](https://sanh2o.github.io/open-calc-water-climate/) | 163 interactive open-data calculation studies covering reservoirs, groundwater, subsidence, floods, heat islands, glaciers, rivers, and coastal risks worldwide. |

> **Standalone Tier 3 archive (234 repos):** Earlier single-study repositories and focused tools are indexed natively via [`topic:tier-3`](https://github.com/sanh2o?tab=repositories&q=topic%3Atier-3) (combine with any domain topic below, e.g. `topic:tier-3 topic:cat-hydrology-geo`).

---

## Browse by Domain (8 GitHub Topic Filters)

| Domain | Topic Filter | Repos | Tier 1 Subset |
|---|---|---:|---|
| **Mobility, Transit & Logistics** | [`cat-mobility-transit`](https://github.com/sanh2o?tab=repositories&q=topic%3Acat-mobility-transit) | 52 | [`tier-1 + cat-mobility-transit` (4)](https://github.com/sanh2o?tab=repositories&q=topic%3Atier-1+topic%3Acat-mobility-transit) |
| **Electric Grids & Energy** | [`cat-energy-grids`](https://github.com/sanh2o?tab=repositories&q=topic%3Acat-energy-grids) | 35 | — |
| **Manufacturing, Food & Automation** | [`cat-industry-automation`](https://github.com/sanh2o?tab=repositories&q=topic%3Acat-industry-automation) | 32 | [`tier-1 + cat-industry-automation` (3)](https://github.com/sanh2o?tab=repositories&q=topic%3Atier-1+topic%3Acat-industry-automation) |
| **Health, Medicine & Medical AI** | [`cat-health-medicine`](https://github.com/sanh2o?tab=repositories&q=topic%3Acat-health-medicine) | 36 | — |
| **Hydrology, Climate & Geospatial** | [`cat-hydrology-geo`](https://github.com/sanh2o?tab=repositories&q=topic%3Acat-hydrology-geo) | 46 | [`tier-1 + cat-hydrology-geo` (1)](https://github.com/sanh2o?tab=repositories&q=topic%3Atier-1+topic%3Acat-hydrology-geo) |
| **Heritage, Astronomy & Lore Audits (ANS)** | [`cat-ans-audits`](https://github.com/sanh2o?tab=repositories&q=topic%3Acat-ans-audits) | 21 | — |
| **Civic Systems, Housing, Tax & Economy** | [`cat-civic-economy`](https://github.com/sanh2o?tab=repositories&q=topic%3Acat-civic-economy) | 52 | [`tier-1 + cat-civic-economy` (5)](https://github.com/sanh2o?tab=repositories&q=topic%3Atier-1+topic%3Acat-civic-economy) |
| **Languages, Tooling & Portfolio Hub** | [`cat-culture-meta`](https://github.com/sanh2o?tab=repositories&q=topic%3Acat-culture-meta) | 35 | [`tier-1 + cat-culture-meta` (3)](https://github.com/sanh2o?tab=repositories&q=topic%3Atier-1+topic%3Acat-culture-meta) |

---

_Auto-generated from `github_topics.json`, live public GitHub repository metadata, and `open-calc-*/site/data/catalog.json`._
