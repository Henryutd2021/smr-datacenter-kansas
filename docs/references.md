# References for the TEA

## Prior work of the project team (start here)

1. H. Li, B. She and J. Zhang. Techno-economic boundary analysis of small modular reactor cogeneration for hyperscale
   data center IT and cooling loads. *Energy Conversion and Management* 372 (2027) 122376.
   doi:[10.1016/j.enconman.2026.122376](https://doi.org/10.1016/j.enconman.2026.122376). Preprint
   [arXiv:2608.10999](https://arxiv.org/abs/2608.10999) (v1 numbers differ from the published version).
   Study code, inputs and results: <https://github.com/Henryutd2021/Nuclear-DC-public>.
   Framework and full formulation: <https://github.com/Henryutd2021/smr-datacenter-cogeneration>.
   This is the "Texas campus model" of the proposal (reference [5]): BWRX-300 dispatch, crossover steam extraction,
   absorption cooling and grid exchange co-optimized hour by hour.
2. National SMR–data center deployment study (manuscript in preparation). Code and data:
   <https://github.com/Henryutd2021/smr-datacenter-deployment> (to be made public). Relevant parts for this project:
   INL cost-account workbook and cost aggregation, data-center inventory and demand build, wholesale price and EIA-861
   fetchers, national SMR siting screen, provenance register.
3. H. Li and B. She. Quantifying the Cost of Delayed Grid Energization (CoDE) for AI Data Centers. *2026 North American
   Power Symposium (NAPS)*. Framework: <https://github.com/Henryutd2021/code-delayed-energization> (developer,
   ratepayer and social cost accounts; staged service and bridge power).
4. H. Li et al. Rethinking the economics and flexibility of U.S. nuclear power through hydrogen integration and policy
   support. *Nature Communications* 17, 7090 (2026).
   doi:[10.1038/s41467-026-73630-y](https://doi.org/10.1038/s41467-026-73630-y). Framework:
   <https://github.com/Henryutd2021/nuclear-hydrogen-integration> (nuclear steam and electricity use, discounted cash
   flow, MACRS and federal credits).

## References cited in the proposal

1. Alcove Development, "Project Catalyst," proposed data-center campus, Osawatomie, Kansas; City of Osawatomie press
   release, 29 May 2026.
2. Kansas Corporation Commission, "KCC approves large load rate plan with consumer protections," 6 Nov 2025
   (Evergy Large Load Power Service; docket 25-EKME-315-TAR). <https://www.kcc.ks.gov/news-11-6-25>
3. P. Talbot et al. *Navigating Integration: Key Challenges for Data Centers, Nuclear Stakeholders, and Utility
   Operators*. INL/RPT-25-87663, Idaho National Laboratory, Aug. 2025.
   <https://csdet.inl.gov/content/uploads/45/2025/11/Navigating-Integration-report.pdf>
4. O. Van Geet and D. Sickinger. *Best Practices Guide for Energy-Efficient Data Center Design*. DOE/FEMP, rev. July
   2024. <https://www.energy.gov/sites/default/files/2024-07/best-practice-guide-data-center-design.pdf>
5. Li, She and Zhang (2027), item 1 above.
6. X. Wen et al. High sensitivity to methodological choices when integrating social acceptance data in electricity
   system modeling. *Applied Energy* 402 (2025) 126893. doi:10.1016/j.apenergy.2025.126893
7. T. Valencia Zuluaga, S. Pang and J.-P. Watson. Nodal capacity expansion planning with flexible large-scale load
   siting. arXiv:2510.19781v2 (2026). doi:10.48550/arXiv.2510.19781
8. GE Hitachi Nuclear Energy. *BWRX-300 UK Generic Design Assessment, Chapter 23: Reactor Chemistry*. NEDO-34195,
   Rev. C, July 2025, Sec. 23.1.1.
9. ReEDS-Model, ReEDS: county-level zones and transmission interfaces, county input data, interface transfer limits.
   <https://github.com/ReEDS-Model/ReEDS>
10. NSF, Energy, Power, Control, and Learning (EPCL), NSF 26-514.
11. DOE, FY2026 Consolidated Innovative Nuclear Research, DE-FOA-0003538, Part 1, Amendment 3 (Apr. 2026).
12. DOE, FY2026 CINR, DE-FOA-0003538, Part 2, Amendment 1 (Jan. 2026), Appendix A, Topic Area 1.
13. NSF, Transport Phenomena, NSF 26-518.
14. NSF, EPSCoR Research Incubators for STEM Excellence (E-RISE), NSF 25-522.

Items 10–14 are the follow-on funding targets, not inputs of the TEA.

## Data and cost reports

- A. Shehabi et al. *2024 United States Data Center Energy Usage Report*. LBNL-2001637, Lawrence Berkeley National
  Laboratory, Dec. 2024; *2025 Update* (doi:10.71468/P1RP4F).
- A. Abou-Jaoude et al. *Meta-Analysis of Advanced Nuclear Reactor Cost Estimations*. INL/RPT-24-77048 Rev. 1, Idaho
  National Laboratory, 2024. doi:10.2172/2371533
- NLR (formerly NREL). *Annual Technology Baseline*, electricity, 2024 and 2025 editions. <https://atb.nlr.gov>
- R. Vercellino et al. Measurement of generative AI workload power profiles for whole-facility data center
  infrastructure planning. arXiv:2604.07345 (2026); dataset <https://data.nlr.gov/submissions/312>.
- C. McMillan et al. NREL industrial heat data sets (county-level industrial energy use; manufacturing thermal energy
  use by temperature), <https://data.nrel.gov/submissions/118>, <https://data.nrel.gov/submissions/97>.
- P. Brown et al. arXiv:2308.03612: the method behind the ReEDS interface transfer limits (`itl_NARIS.csv`), as
  cited in the ReEDS `inputs/transmission/README.md`.
- Idaho National Laboratory. *Nuclear Power for Data Centers Playbook* (2026).
  <https://inl.gov/content/uploads/2026/04/data-center-playbook.pdf>
- NERC. *Reliability Guideline: Risk Mitigation for Emerging Large Loads* (2026); *Incident Review: Considering
  Simultaneous Voltage-Sensitive Load Reductions* (2025).
- T. Norris et al. *Rethinking Load Growth: Assessing the Potential for Integration of Large Flexible Loads in US
  Power Systems*. Nicholas Institute for Energy, Environment & Sustainability, Duke University, 2025.

## Methods

- Absorption cooling: K. E. Herold, R. Radermacher and S. A. Klein. *Absorption Chillers and Heat Pumps*, 2nd ed. CRC
  Press, 2016. J. M. Gordon and K. C. Ng. *Cool Thermodynamics*. Cambridge International Science Publishing, 2000.
- Wet-bulb temperature: R. Stull. Wet-bulb temperature from relative humidity and air temperature. *Journal of
  Applied Meteorology and Climatology* 50 (2011) 2267–2269.
- Flexible data-center workloads: A. Radovanović et al. Carbon-aware computing for datacenters. *IEEE Transactions on
  Power Systems* 38(2) (2023) 1270–1280.
- Representative periods with storage: L. Kotzur, P. Markewitz, M. Robinius and D. Stolten. Time series aggregation
  for energy system design: modeling seasonal storage. *Applied Energy* 213 (2018) 123–135. Package `tsam`:
  <https://github.com/FZJ-IEK3-VSA/tsam>
- Scenario reduction: H. Heitsch and W. Römisch. Scenario reduction algorithms in stochastic programming.
  *Computational Optimization and Applications* 24 (2003) 187–206.
- Decomposition: J. F. Benders. Partitioning procedures for solving mixed-variables programming problems.
  *Numerische Mathematik* 4 (1962) 238–252. R. T. Rockafellar and R. J.-B. Wets. Scenarios and policy aggregation in
  optimization under uncertainty. *Mathematics of Operations Research* 16(1) (1991) 119–147. Software: Pyomo
  `mpi-sppy` <https://github.com/Pyomo/mpi-sppy>.

## Software

| Tool | Use | Link |
| --- | --- | --- |
| Pyomo / linopy | Optimization modeling (the ECM study used Pyomo; the public frameworks use linopy) | <https://www.pyomo.org>, <https://github.com/PyPSA/linopy> |
| Gurobi / HiGHS | MILP solvers (Gurobi academic licence is free) | <https://www.gurobi.com/academia/>, <https://highs.dev> |
| TESPy | Steam-cycle and heat-exchanger models for S2 | <https://github.com/oemof/tespy> |
| CoolProp / iapws | Steam and water properties | <http://www.coolprop.org>, <https://pypi.org/project/iapws/> |
| INL FORCE (HERON, RAVEN, TEAL, HYBRID) | INL's open tools for techno-economics of nuclear integrated energy systems; useful cross-check | <https://github.com/idaholab/HERON>, <https://github.com/idaholab/raven>, <https://github.com/idaholab/TEAL>, <https://github.com/idaholab/HYBRID> |
| ORNL TRANSFORM | Modelica library for nuclear and thermal systems | <https://github.com/ORNL-Modelica/TRANSFORM-Library> |
| gridstatus | ISO market data, including SPP | <https://github.com/gridstatus/gridstatus> |
| geopandas | County maps and spatial joins | <https://geopandas.org> |
