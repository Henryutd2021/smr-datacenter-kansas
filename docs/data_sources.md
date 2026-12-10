# Data sources for the TEA

Where to get every input of the techno-economic part. Nothing is downloaded into this repository: each entry gives the
official page or archive, what the data are used for (the step numbers refer to [workflow.md](workflow.md)), and
whether a cleaned version or a fetch script already exists in one of the reference repositories:

- **NDC**: [Nuclear-DC-public](https://github.com/Henryutd2021/Nuclear-DC-public) (code, inputs and results of the ECM study)
- **COGEN**: [smr-datacenter-cogeneration](https://github.com/Henryutd2021/smr-datacenter-cogeneration) (framework of the ECM study)
- **DEPLOY**: [smr-datacenter-deployment](https://github.com/Henryutd2021/smr-datacenter-deployment) (national SMR deployment study; to be made public; until then ask Honglin Li for access)

Record every download in the provenance register (S0): URL, version, retrieval date, SHA-256, licence. Web pages,
trackers and dashboards change; the hash shows whether a new download matches the old one.

URLs were checked in December 2026. NREL was renamed the National Laboratory of the Rockies (NLR) in 2025; some pages
moved from `nrel.gov` to `nlr.gov` and old links usually redirect.

## A. Data-center campus and load

| Data | Use | Source | Ready-made / notes |
| --- | --- | --- | --- |
| Reference campus: Project Catalyst, Osawatomie (Miami County), multi-phase, more than 500 MW planned interconnection, 283-acre site | Campus size and phasing (S3); Kansas case (S8) | City of Osawatomie press release, 29 May 2026: <https://www.osawatomieks.org/sites/g/files/vyhlif7581/f/news/project_catalyst_press_release_5.29.2026.pdf> | Earlier tracker listings give smaller figures (about 150 MW); use the city and developer announcement and record the date |
| Generative-AI workload power profiles (training, fine-tuning, inference; facility scaling; colocation shape) | Hourly IT load (S3) | NLR, *Dataset of Generative AI Workload Power Profiles*: <https://data.nlr.gov/submissions/312>, mirror <https://data.openei.org/submissions/8651>; paper arXiv:2604.07345; cited as doi:10.7799/3025227 in NDC | NDC `data/workload/` (200 MW hourly profile) and `data/_raw/build_real_ai_workload.py`; raw files not redistributed (see NDC `data/workload/raw_nlr_colocation/README.md`) |
| Cluster job traces (arrivals, durations, resource use) | Flexible share, backlog and deadlines of the workload model (S3) | Google: <https://github.com/google/cluster-data>; Alibaba: <https://github.com/alibaba/clusterdata>; Microsoft Azure: <https://github.com/Azure/AzurePublicDataset> | Use as shapes for deferrable work, not as campus power |
| Existing and announced data centers | Kansas activity for the county screen (S1) | PNNL IM3 Open Source Data Center Atlas: <https://github.com/IMMM-SFA/datacenter-atlas> (doi:10.57931/3017294, ODbL-1.0); Cleanview tracker: <https://www.cleanview.co/data-centers/us> | DEPLOY `src/smr_dc_learning/datacenters/` and `data/provenance/manifest.yaml`; ODbL share-alike applies to derived databases |
| National demand outlook | Regional demand scenarios (S5, S7) | LBNL, *2024 United States Data Center Energy Usage Report* (LBNL-2001637); LBNL *2025 Update*: <https://www.energy.gov/documents/united-states-data-center-energy-usage-report-2025-update> (doi:10.71468/P1RP4F); EPRI *Powering Intelligence* (state level): <https://powering-intelligence.epri.com/>; EIA *Annual Energy Outlook 2026*: <https://www.eia.gov/outlooks/aeo/> | DEPLOY `data/inputs/datacenter_forecasts/` (source register, normalized values, fetch script `scripts/fetch_datacenter_forecasts.py`) |
| Data-center design practice (PUE, cooling architectures, heat reuse, electrical design) | Campus parameters (S3) | DOE FEMP / NREL, *Best Practices Guide for Energy-Efficient Data Center Design* (rev. July 2024): <https://www.energy.gov/sites/default/files/2024-07/best-practice-guide-data-center-design.pdf>; ASHRAE TC 9.9 thermal guidelines (purchase) | |
| Hourly weather (dry bulb, humidity, wet bulb) per candidate county | Chiller COP, heat rejection (S3, S8) | Open-Meteo historical API (ERA5, CC BY 4.0): <https://open-meteo.com/en/docs/historical-weather-api>; NOAA Integrated Surface Database: <https://www.ncei.noaa.gov/products/land-based-station/integrated-surface-database> | NDC `data/_raw/fetch_open_meteo_houston.py` (change the coordinates; wet bulb by Stull, 2011) |

## B. SMR and steam cycle

| Data | Use | Source | Ready-made / notes |
| --- | --- | --- | --- |
| BWRX-300 design (heat balance, steam and power conversion, reactor chemistry, operating modes) | Reduced-order SMR module (S2) | GE Vernova Hitachi BWRX-300 UK GDA Preliminary Safety Report chapters, e.g. Chapter 23 Reactor Chemistry (NEDO-34195, proposal ref. [8]): <https://gevernova.com/content/dam/gevernova-nuclear/global/en_us/documents/uk-smr/en/43.pdf> (other chapters in the same document library); ONR Step 2 assessment reports: <https://www.onr.org.uk/> | |
| BWRX-300 parameters of the ECM study (thermal rating, net output, minimum load, ramp, outage window, extraction penalty, turbine heat rate) | Starting values for S2 | NDC `config/plant_case1.yaml`, `config/plant_case2.yaml`, `data/perf/turbine_hr.csv`, `data/reactor/bwrx300_economic.yaml` | Sources listed in the Supplementary Information of the ECM article |
| SMR designs and parameters | Alternative designs, cross-checks (S2) | IAEA Advanced Reactors Information System (ARIS): <https://aris.iaea.org> | |
| Operating experience, load factors, outages | Outage calendar and availability (S2, S10) | IAEA PRIS: <https://pris.iaea.org>; NRC daily power reactor status reports: <https://www.nrc.gov/reading-rm/doc-collections/event-status/reactor-status/> | |
| Nuclear–data center integration practice | Assumptions and framing (S2–S4) | INL, *Navigating Integration* (INL/RPT-25-87663, 2025): <https://csdet.inl.gov/content/uploads/45/2025/11/Navigating-Integration-report.pdf>; INL, *Nuclear Power for Data Centers Playbook* (2026): <https://inl.gov/content/uploads/2026/04/data-center-playbook.pdf> | |
| Decommissioning cost | Terminal cost term (S5) | NRC 10 CFR 50.75 funding formula: <https://www.nrc.gov/reading-rm/doc-collections/cfr/part050/part050-0075.html> | |
| Steam and water properties | Heat balance and fits (S2) | CoolProp: <http://www.coolprop.org>; `iapws` (IAPWS-IF97): <https://pypi.org/project/iapws/> | |

## C. Heat users (industrial and agricultural, Kansas)

| Data | Use | Source | Notes |
| --- | --- | --- | --- |
| Manufacturing thermal energy use by county, end use and temperature (2014) | External heat demand and temperature matching (S3) | NREL/NLR data catalog: <https://data.nrel.gov/submissions/118> (doi:10.7799/1570008) | Includes hourly heat load shapes by NAICS |
| County-level industrial energy use (manufacturing, agriculture, construction, mining) | Same | <https://data.nrel.gov/submissions/97> (doi:10.7799/1481899) | |
| Industrial process heat demand characterization (facility level) | Same | <https://data.nrel.gov/submissions/91> (doi:10.7799/1461488) | |
| Facility combustion emissions (proxy for fuel use and heat demand) | Locate large heat users | EPA GHGRP FLIGHT: <https://ghgdata.epa.gov/ghgp/> | |
| Fuel ethanol plants and capacities | Kansas ethanol plants as steam users | EIA: <https://www.eia.gov/petroleum/ethanolcapacity/> | |
| Manufacturing end-use energy by temperature class | Cross-check | EIA MECS: <https://www.eia.gov/consumption/manufacturing/> | |
| Agricultural operations (greenhouses, livestock, processing) by county | Low-temperature heat users | USDA NASS Census of Agriculture: <https://www.nass.usda.gov/AgCensus/> | |
| Natural gas prices (Kansas industrial; Henry Hub daily) | Value of displaced heat; backup fuel (S3, S5) | EIA Kansas prices: <https://www.eia.gov/dnav/ng/ng_pri_sum_dcu_SKS_m.htm>; Henry Hub daily (series NG.RNGWHHD.D): <https://www.eia.gov/dnav/ng/hist/rngwhhdd.htm> | NDC `data/_raw/fetch_henry_hub.py` |

## D. Costs, fuel and finance

| Data | Use | Source | Ready-made / notes |
| --- | --- | --- | --- |
| SMR capital, O&M and fuel cost (moderate, conservative, advanced) | `C_cap`, `C_O&M`, `C_fuel` (S5) | NLR Annual Technology Baseline: 2024 <https://atb.nrel.gov/electricity/2024/nuclear>, 2025 <https://atb.nlr.gov/electricity/2025/nuclear> | NDC `data/reactor/bwrx300_economic.yaml` holds the three capital scenarios of the ECM study |
| SMR cost by GN-COA account (meta-analysis of advanced reactor cost estimates) | Bottom-up capital and its split by account (S5) | INL/RPT-24-77048 Rev. 1 (doi:10.2172/2371533), companion workbook: <https://gain.inl.gov/content/uploads/4/2024/06/INL-RPT-24-77048-R1.xlsx> | DEPLOY `data/inputs/components/` and `src/smr_dc_learning/learning/inl_workbook.py`; INL has since revised the report, check the report page for the latest version |
| Batteries, gas turbines, combined cycle, boilers | Backup supply and storage (S3, S5) | ATB (same site); EIA, *Capital Cost and Performance Characteristics for Utility-Scale Electric Power Generating Technologies*: <https://www.eia.gov/analysis/studies/powerplants/capitalcost/> | |
| Absorption chiller and thermal storage cost | Campus thermal equipment (S3, S5) | Surveyed price ranges in the ECM article (Table 2 and SI); PNNL Energy Storage Cost and Performance Database: <https://www.pnnl.gov/projects/esgc-cost-performance>; vendor quotes | |
| Uranium and fuel-cycle prices | Fuel cost (S5) | EIA Uranium Marketing Annual Report: <https://www.eia.gov/uranium/marketing/>; ATB fuel cost | |
| Financing and tax credits (WACC, capital recovery, Section 45Y / 48E) | Present values and policy cases (S5) | NDC `data/economics/financial_parameters.yaml`; IRS 45Y: <https://www.irs.gov/credits-deductions/clean-electricity-production-credit>; IRS 48E: <https://www.irs.gov/credits-deductions/clean-electricity-investment-credit> | Check the current law: the 2025 budget legislation changed the 45Y/48E rules |
| Real electricity price trend | Escalation of grid prices over the horizon (S5) | EIA AEO2026 Table 3: <https://www.eia.gov/outlooks/aeo/excel/aeotab3.xlsx> | DEPLOY `data/inputs/datacenter_forecasts/price_index.csv` |

## E. Grid, market and tariffs (Kansas / SPP)

| Data | Use | Source | Ready-made / notes |
| --- | --- | --- | --- |
| Evergy Large Load Power Service (LLPS) tariff, loads of 75 MW and above (approved 6 Nov 2025) | Grid cost terms, contract terms, export rights (S4, S5, S9) | Tariff (Kansas Central): <https://www.evergy.com/-/media/documents/billing/kansas-central/commercial-and-industrial/ekc_large-load-power-service.pdf>; KCC release: <https://www.kcc.ks.gov/news-11-6-25>; docket 25-EKME-315-TAR in KCC eStar: <https://estar.kcc.ks.gov> | Evergy also runs a "Path to Power" review for new loads of 25 MW or more; outside Evergy territory use the local utility's tariff (EIA-861 identifies the utility) |
| SPP large-load interconnection (High Impact Large Load, HILL) | Connection process and timing assumptions (S4, S9) | SPP board approval (Sept 2025): <https://spp.org/news-list/southwest-power-pool-board-approves-accelerated-pathway-for-large-load-connection/>; FERC docket ER26-247-000; SPP tariff Attachments AE and BA | |
| SPP day-ahead and real-time LMPs by settlement location | Hourly energy prices (S4, S8) | SPP Integrated Marketplace data portal: <https://portal.spp.org> (file browser datasets such as `da-lmp-by-location`, `rtbm-lmp-by-location`); `gridstatus` (class `SPP`): <https://github.com/gridstatus/gridstatus> | Neither reference repo fetches SPP yet; adapt NDC `data/_raw/fetch_ercot_dam.py` or DEPLOY `scripts/fetch_native_zonal_da_lmp.py` |
| Hourly demand, generation by fuel and interchange (balancing authority SWPP) | Regional profiles, carbon intensity (S8) | EIA-930 / Hourly Electric Grid Monitor: <https://www.eia.gov/electricity/gridmonitor/> | NDC `data/_raw/fetch_eia930_erco.py` and `build_real_carbon_intensity.py` (change the BA) |
| Utility sales, revenue, customers, reliability (SAIDI/SAIFI) | Retail prices, existing-customer impacts (S1, S9) | EIA-861: <https://www.eia.gov/electricity/data/eia861/> | DEPLOY `src/smr_dc_learning/data/eia861.py` |
| Generators (capacity, location, status) | County generation (S8) | EIA-860: <https://www.eia.gov/electricity/data/eia860/>; EIA-860M: <https://www.eia.gov/electricity/data/eia860m/>; EIA-923 (generation and fuel): <https://www.eia.gov/electricity/data/eia923/> | Cross-check with the ReEDS generator database |
| Emission factors | Carbon accounting (optional) | EPA eGRID: <https://www.epa.gov/egrid> | |
| Generation interconnection queues | Pipeline of new supply (S8) | LBNL *Queued Up*: <https://emp.lbl.gov/queues> | DEPLOY provenance entry for the 2026 edition |
| Transmission lines and substations (map context, screen) | County screen (S1), maps | HIFLD layers as recorded in DEPLOY `siting/config/catalog.yaml` | Check availability; HIFLD services have moved in the past |
| Large-load reliability guidance | Stress tests (S9, S10) | NERC, *Reliability Guideline: Risk Mitigation for Emerging Large Loads* (2026); NERC incident review on simultaneous voltage-sensitive load reductions (2025): <https://www.nerc.com> | |
| Detailed SPP planning models (power flow) | Not needed for the seed study | SPP, CEII access only | ReEDS interface limits are the public substitute |

## F. County network, maps and site screening

| Data | Use | Source | Notes |
| --- | --- | --- | --- |
| ReEDS county zones, AC interface transfer limits, B2B converters, county load shares, generator database, load growth | Kansas county network and proposal map (S8) | <https://github.com/ReEDS-Model/ReEDS> (BSD-3-Clause) | File-by-file recipe in [kansas_grid_data.md](kansas_grid_data.md) |
| County and state boundaries | Maps, spatial joins | US Census cartographic boundaries: <https://www2.census.gov/geo/tiger/GENZ2023/shp/cb_2023_us_county_500k.zip>, <https://www2.census.gov/geo/tiger/GENZ2023/shp/cb_2023_us_state_5m.zip> | Public domain |
| Siting exclusion layers (land cover, protected areas, population, flood, seismic, faults, wetlands, water, dams, airports, energy communities, ...) | County screen (S1) | Full list with URLs in DEPLOY `siting/config/catalog.yaml` and `data/provenance/manifest.yaml` | National raw layers are large (about 200 GB); clip to Kansas |
| Kansas GIS and water rights | Local screens (S1) | Kansas Data Access and Support Center: <https://www.kansasgis.org>; Kansas Geological Survey (WIMAS water-rights data): <https://www.kgs.ku.edu> | |
| Demographics | Community context (S6) | US Census ACS: <https://data.census.gov> | |

## G. Community and policy inputs (from Task 1)

These come from the project's social team, not from public sources: county acceptance results, preferred facility
scale (electricity demand), land area and distance from residential areas, and policy screening results. Agree on the
format in S0; see S6 in [workflow.md](workflow.md). Survey data stay with the social team under the IRB protocol; the
planning model receives only de-identified, aggregated parameters.
