# Secure Power for Kansas Data Centers: techno-economic analysis guide

Handover guide for the techno-economic analysis (TEA) of the Kansas State University Secure Energy Initiative (SEI)
seed project **"Secure Power for Kansas Data Centers: Socio-Techno-Economic Pathways for SMR Deployment and Grid
Integration."**

- **Status:** funded (selected in November 2026); project period 1 January – 31 December 2027.
- **PI:** Buxin She (K-State, Electrical and Computer Engineering). Eight investigators from five K-State units, in
  three teams: grid, nuclear/thermal and social science.
- **TEA lead:** [Honglin Li](https://henryutd2021.github.io/) (co-PI): coupled models, optimization, economics and
  software for the integrated SMR–data center system (SMR power and heat, data-center cooling, heat recovery, backup
  supply, grid exchange).

This repository contains documentation only: where to get the data, which models and code to start from, and the
step-by-step plan for the TEA part. It does not contain code, data or the proposal itself.

## The project in one paragraph

Data-center campuses of several hundred megawatts are being proposed in Kansas (Project Catalyst in Osawatomie plans
more than 500 MW). The project designs and plans a small modular reactor (SMR) paired with a data center: SMR
electricity serves the computing load, extracted steam drives absorption cooling and heat storage, recoverable heat
serves nearby industrial and agricultural users, and the grid, batteries and backup keep services running through
reactor outages. Four connected tasks link community evidence and physical modeling to planning: (1) community and
policy analysis, (2) coupled physical models of the SMR, thermal processes and campus, (3) integrated power and
thermal planning that minimizes lifecycle cost under uncertain demand and reactor delivery, and (4) a county-level
Kansas demonstration that selects where, how large and when to build, and what it does to regional power exchanges and
to existing customers.

## Contents

| Path | Content |
| --- | --- |
| [docs/workflow.md](docs/workflow.md) | **Start here.** Steps S0–S10 of the TEA: inputs, models, outputs, reusable code, timeline, checks, handover checklist |
| [docs/data_sources.md](docs/data_sources.md) | Every input with its official source or ISO/agency URL, its use, and where a cleaned version or fetch script already exists |
| [docs/kansas_grid_data.md](docs/kansas_grid_data.md) | The Kansas county grid network (and the proposal's county map) from ReEDS: files, facts, recipe |
| [docs/references.md](docs/references.md) | Prior work of the team, the proposal's references, data reports, method papers and software |

The project's K-State OneDrive folder has two more folders, which are not published here:

| Folder (OneDrive only) | Content |
| --- | --- |
| `proposal/` | `SEI_2026__SMR_DataCenter_Planning.pdf`: the final full proposal (the reference for scope and tasks); `SEI_2026_Pitch_SMR_DataCenter.pptx`: the pitch (October 2026) |
| `proposal/earlier_stages/` | Pre-proposal brief (August 2026), poster for the SEI Technical Interchange Meeting (2 September 2026), and the "Ideas and data needs" deck (2 September 2026) |
| `sei_program/` | SEI seed funding RFP and proposal instructions |

The full proposal is maintained on Overleaf as the project **"SEI 2026: SMR-DataCenter Planning"**, owned by the PI
(Buxin She). It is the authoritative source for the full text, the task descriptions, the figures and the reference
list; the PDF in `proposal/` is compiled from it. Ask the PI for access.

The earlier-stage documents framed the project as grid–gas–SMR portfolio planning for a representative campus with
four coupling architectures. The final proposal replaced that framing; follow the final proposal. The earlier
documents are still useful for their lists of data needs and candidate partners.

## Start from existing code

The TEA builds on three repositories of the TEA lead. Read their documentation before writing new code.

| Repository | What it is | Reuse for |
| --- | --- | --- |
| [smr-datacenter-cogeneration](https://github.com/Henryutd2021/smr-datacenter-cogeneration) | Documented framework of the ECM study: hourly MILP of a BWRX-300 with crossover steam extraction to a LiBr absorption chiller, electric chiller, battery and grid exchange; runs with HiGHS or Gurobi; tests | Full formulation (`docs/formulation.md`), data pipeline (`docs/data_pipeline.md`), the SMR and cooling relations of steps S2–S4 |
| [Nuclear-DC-public](https://github.com/Henryutd2021/Nuclear-DC-public) | Code, inputs and results of the published study (Li, She and Zhang, *Energy Conversion and Management* 372 (2027) 122376): Houston, ERCOT, 200 MW campus, four supply cases | Parameter files, performance curves, fetch scripts (ERCOT, EIA-930, Open-Meteo, Henry Hub, AI workload), scenario runner, verification of cost identities |
| [smr-datacenter-deployment](https://github.com/Henryutd2021/smr-datacenter-deployment) | Code and data of the national SMR–data center deployment study (manuscript in preparation; the repository is cited in the manuscript and will be public on release; until then ask for access) | INL cost-account workbook and cost aggregation, data-center inventory and demand build, price and EIA-861 fetchers, national siting screen (filter to Kansas), provenance register |

Two more public frameworks of the TEA lead help with specific parts:
[code-delayed-energization](https://github.com/Henryutd2021/code-delayed-energization) (developer, ratepayer and
social cost accounts of large-load energization; for the existing-customer impacts of step S9) and
[nuclear-hydrogen-integration](https://github.com/Henryutd2021/nuclear-hydrogen-integration) (nuclear steam and
electricity use with lifecycle cash-flow analysis and federal credits).

For the Kansas grid: [ReEDS](https://github.com/ReEDS-Model/ReEDS) county zones and interface transfer limits
([docs/kansas_grid_data.md](docs/kansas_grid_data.md)).

## Workflow at a glance

| Step | Work | When (2027) |
| --- | --- | --- |
| S0 | Environment, data dictionary and provenance register, interfaces with the other teams | Q1 |
| S1 | Candidate-county screen for the community survey | Q1 |
| S2 | SMR power and heat module: crossover and condenser-side heat, auxiliary load, outage calendar (with the nuclear/thermal team) | Q1–Q2 |
| S3 | Campus module: AI workload scheduling, absorption cooling, thermal storage, backup heat, external heat users | Q1–Q2 |
| S4 | Grid exchanges and the coupled operating envelope; tariff and connection terms | Q2–Q3 |
| S5 | Multiperiod mixed-integer planning model, 20-year horizon, lifecycle cost `C_cap + C_O&M + C_fuel + C_grid + C_repl + C_term` | Q2–Q3 |
| S6 | Community and policy inputs from the social team into the planning model | Q3 |
| S7 | Scenarios, scenario reduction, decomposition, refinement against the physical model; 3–5 pathways for stakeholder review | Q2–Q4 |
| S8 | Kansas county case from ReEDS, SPP and EIA data | from month 6 |
| S9 | Deployment county, size and timing; fixed-location comparisons; grid-only and no-campus baselines; impacts on existing customers; outage tests | Q3–Q4 |
| S10 | Consistency checks, planning insights, service-continuity tests; prototype, teaching exercise, papers, final report | Q4 |

Details for each step are in [docs/workflow.md](docs/workflow.md).

## Most-used data sources

| Data | Source |
| --- | --- |
| AI workload power profiles | NLR generative-AI workload dataset, <https://data.nlr.gov/submissions/312> |
| SMR and other technology costs | NLR Annual Technology Baseline, <https://atb.nlr.gov>; INL/RPT-24-77048 cost workbook |
| BWRX-300 design data | GE Vernova Hitachi BWRX-300 UK GDA documents; parameter files of Nuclear-DC-public |
| SPP market prices | SPP Integrated Marketplace portal, <https://portal.spp.org>, or `gridstatus` |
| Hourly grid data | EIA-930, <https://www.eia.gov/electricity/gridmonitor/> |
| Large-load tariff | Evergy Large Load Power Service, KCC docket 25-EKME-315-TAR |
| Kansas county network | ReEDS `inputs/zones/z3109/` and `inputs/transmission/itl_NARIS.csv` |
| Weather (wet bulb) | Open-Meteo historical API (ERA5) |
| Industrial heat demand | NREL/NLR county-level industrial heat data sets |
| Utility and generator data | EIA-861, EIA-860, EIA-923 |

The full list, with URLs, uses and licences, is in [docs/data_sources.md](docs/data_sources.md).

## Internal materials (access on request)

Ask the PI (Buxin She) for access to:

- the full proposal source: Overleaf project "SEI 2026: SMR-DataCenter Planning".

Ask Honglin Li for access to:

- the proposal documents in the project's OneDrive folder;
- the private development repositories of the two earlier studies (`Nuclear-DC`, `SMR-DC-Learning`) and their data
  and run outputs on the group's Lambda workstation (`~/Nuclear-DC`; `~/SMR-DC-Learning`, including the raw national
  siting downloads and the processed siting layers, which take hours to rebuild);
- the release of smr-datacenter-deployment, if it is not yet public.

## Key dates

- Project period: 1 January – 31 December 2027; milestones at months 3, 6, 9 and 12.
- Kansas demonstration starts at month 6; stakeholder review of three to five pathways in Q3.
- SEI final report: within 60 days of the project end date.

## Licence

The documentation in this repository is licensed under [CC BY 4.0](LICENSE). Data and software linked from it keep
the licences of their providers.
