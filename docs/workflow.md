# Workflow of the techno-economic analysis (TEA)

This file turns the project plan of the funded proposal into working steps for the techno-economic part: the coupled
SMR–campus model, the integrated planning model and the Kansas demonstration. Each step lists its inputs, the model
or tool to use, what it hands on, and where existing code can be reused. Data sources are in
[data_sources.md](data_sources.md), the Kansas county network in [kansas_grid_data.md](kansas_grid_data.md) and the
literature in [references.md](references.md).

The proposal organizes the project into four tasks:

| Task | Lead | TEA involvement |
| --- | --- | --- |
| 1. Social acceptance modeling and planning inputs | social team | Receives the county screening (grid team pilot, step S1) and hands community preferences to the planning model (step S6) |
| 2. Coupled physical models and operating limits | nuclear/thermal team | Joint work: the reduced-order SMR, campus and grid relations used by the planning model (steps S2–S4) |
| 3. Integrated power and thermal planning | grid team | Core TEA: lifecycle-cost planning model, scenarios and solution method (steps S5–S7) |
| 4. Kansas regional deployment and grid-impact demonstration | grid team | Core TEA: Kansas county case, deployment choice and grid and customer impacts (steps S8–S9) |

The evaluation plan (model consistency, planning insights, service continuity) is step S10.

## Timeline and milestones (calendar 2027)

| Quarter | Planned work | TEA steps |
| --- | --- | --- |
| Q1 (Jan–Mar) | Model interfaces fixed; physical modeling starts mid-quarter; candidate-county pilot for the survey | S0, S1, S2 and S3 start |
| Q2 (Apr–Jun) | Component models verified; first version of the coupled physical model; planning formulation; end-to-end test of the workflow | S2–S5, S7 starts |
| Month 6 | Kansas demonstration starts | S8 |
| Q3 (Jul–Sep) | Community preferences and refined physical limits enter planning; three to five pathways prepared for stakeholder review | S4, S6, S7, S9 |
| Mid-Q4 | Community analysis and integrated planning concluded | S7, S9 |
| Q4 (Oct–Dec) | Independent simulation checks, stakeholder-driven revisions, prototype and teaching exercise released, external proposal prepared | S9, S10 |

Milestones are at months 3, 6, 9 and 12. The SEI final report is due within 60 days of the project end date
(31 December 2027).

Risk control from the proposal: test the end-to-end workflow in Q2 with energy-balance and cost checks, and if
computing time is a problem, prioritize one SMR design and two core cases and use reduced models that keep the
operating limits relevant to planning.

---

## S0. Setup, data dictionary and model interfaces (Q1)

- **Environment.** Python 3.10 or newer; Pyomo or linopy for the optimization models; Gurobi (free academic licence)
  with HiGHS as the open fallback; pandas, geopandas and pyarrow for data; matplotlib for figures. The two reference
  frameworks in the README use exactly this stack.
- **Data dictionary.** Keep one register of every input: path, source URL, version, retrieval date, SHA-256,
  licence and whether the file can be redistributed. Use the schema of `data/provenance/manifest.yaml` in
  [smr-datacenter-deployment](https://github.com/Henryutd2021/smr-datacenter-deployment) (one entry per source).
  Record units and the base-year dollar for every cost parameter.
- **Interfaces with the other teams.** Agree early, in writing, on:
  - with the nuclear/thermal team: the reduced-order relations of S2–S3 (variables, units, linearization ranges,
    temperature levels), and which parameters they own;
  - with the social team: the form of the community inputs of S6 (which counties, which preference measures, and
    whether they enter as hard limits, penalties or weights);
  - within the grid team: time resolution (hourly operation, representative periods for planning), the county network
    of S8, and the cost-accounting conventions of S5.
- **Repository.** Start a code repository for the project model. Follow the layout of the reference frameworks
  (`src/`, `config/`, `data/` with a provenance register, `scripts/`, `tests/`, `docs/formulation.md`).

## S1. Candidate-county pilot for Task 1 (Q1)

The grid team screens Kansas counties for a shortlist with high potential for an SMR-paired data center, based on
economic and technical conditions. The social team then uses its survey to narrow the shortlist to the counties with
the highest community acceptance, which become the candidate sites of the planning model.

- **Technical screens.** Access to high-voltage transmission and substations; AC interface capacity of the county in
  the ReEDS county network ([kansas_grid_data.md](kansas_grid_data.md)); existing nuclear and coal plant sites as
  brownfield options; water availability for heat rejection; exclusion layers (population density, protected land,
  flood and seismic hazard).
- **Economic screens.** Retail service territory and tariff (Evergy Large Load Power Service in Evergy's Kansas
  territories); existing and announced data-center activity; nearby heat users (S3).
- **Reuse.** The national SMR siting screen in `siting/` of smr-datacenter-deployment covers most exclusion layers
  for the contiguous US and can be filtered to Kansas (FIPS state code 20). Its source list is in
  `siting/config/catalog.yaml`.
- **Output.** A ranked county shortlist with the screen values and their sources, handed to the social team, and a
  short note on the criteria.

## S2. SMR power and heat module (Task 2.1, Q1–Q2, with the nuclear/thermal team)

Goal: reduced-order relations for the reactor and steam cycle that the planning model can use, verified against a
detailed heat balance.

- **Starting point.** The crossover-extraction model of the ECM study: a BWRX-300 with high- and low-pressure
  turbines, steam extracted at the HP–LP crossover, a Willans-line turbine with an extraction penalty, and
  condensate return. The mathematics is in `docs/formulation.md` of
  [smr-datacenter-cogeneration](https://github.com/Henryutd2021/smr-datacenter-cogeneration); the study parameters
  are in `config/plant_case1.yaml`, `config/plant_case2.yaml` and `data/perf/turbine_hr.csv` of
  [Nuclear-DC-public](https://github.com/Henryutd2021/Nuclear-DC-public).
- **Extensions required by the proposal.**
  1. Extraction heat exchanger feeding the absorption chiller, thermal storage and external heat delivery, with
     their temperature levels.
  2. Condenser-side (low-grade) heat recovery where delivery temperatures allow it.
  3. Auxiliary (house) load and unrecovered heat; moisture separation and reheating and feedwater heating in aggregate.
  4. Loss of low-pressure turbine output with extraction, and return of extraction condensate.
  5. Scheduled refueling, maintenance and inspection periods as supply-interruption cases (feed S9 and S10).
- **Tools.** Steam properties from IAPWS-IF97 (CoolProp or the `iapws` package); a steam-cycle model in TESPy or a
  Modelica library (INL HYBRID, ORNL TRANSFORM) to produce and check the reduced-order fits. Design data from the
  BWRX-300 UK GDA documents and IAEA ARIS.
- **Output.** A parameter table and piecewise-linear relations: electric output as a function of thermal power and
  extraction flow, extraction limits, heat available at each temperature level, minimum load and ramp limits, and an
  outage calendar. Include a sensitivity ranking of the parameters that most affect available output.
- **Checks.** Energy-balance closure of the fitted relations against the detailed heat balance across the operating
  range.

## S3. Campus workload, cooling and heat-use module (Task 2.2, Q1–Q2)

Goal: the campus side of the coupled model.

- **IT load and workload scheduling.** Hourly IT power from measured AI workload profiles (training, fine-tuning,
  inference; colocation shape) scaled to the campus. Represent schedulable work as an energy backlog with processing
  capacity and deadlines, so that part of the load can shift in time. The NLR generative-AI profiles give the power
  shapes; public cluster traces (Google, Alibaba, Azure) give job arrivals and durations for the flexible share. The
  ECM repo has a pre-built hourly profile and the script that builds it (`data/_raw/build_real_ai_workload.py`).
- **Campus scale and phasing.** Use the Osawatomie Project Catalyst announcement (multi-phase, more than 500 MW of
  planned interconnection) as the reference campus. Phase the load in steps and keep IT load (MW-IT) and facility load
  apart.
- **Heat and cooling chain.** IT heat minus useful data-center heat recovery gives the cooling demand. One absorption
  chiller serves it, with a COP that depends on the driving-heat temperature and on the cooling-water temperature
  (wet-bulb based). Include campus auxiliary electricity and heat rejection. Start from the absorption and electric
  chiller part-load curves of the ECM study (`data/perf/ab_cop.csv`, `data/perf/ec_cop.csv` in Nuclear-DC-public) and
  the crystallization limit of its formulation. Add a single-effect option if the driving temperature is lower than
  in the ECM case.
- **Thermal storage and backup heat.** Size chilled-water (or hot-water) storage and backup heat (for example a gas or
  electric boiler) so that cooling continues through reactor supply interruptions.
- **External heat users.** Industrial and agricultural heat demand in the candidate counties, matched by temperature
  level to extraction heat, condenser heat or data-center heat, with transfer losses. Cooling and external heat
  delivery draw on the same extraction heat, so their demands must be coordinated in one balance.
- **Weather.** Hourly dry-bulb, humidity and wet-bulb temperature for each candidate county (Open-Meteo ERA5;
  wet bulb from the Stull formula, as in the ECM pipeline `data/_raw/fetch_open_meteo_houston.py`, which only needs
  new coordinates).
- **Output.** Campus balance equations (electricity, heat by temperature level, cooling), workload backlog and
  deadline constraints, storage dynamics, and parameter tables.

## S4. Grid exchanges and coupled operating envelope (Task 2.3, Q2–Q3)

- Connect the campus model to the regional power balance: the campus bus exchanges power with its county zone, and
  county zones exchange power over interfaces with transfer limits ([kansas_grid_data.md](kansas_grid_data.md)).
- Apply the connection agreement: import and export limits, demand charges, minimum bills and contract terms of the
  Evergy Large Load Power Service tariff (KCC docket 25-EKME-315-TAR) where the site is in Evergy territory, or the
  local utility's terms elsewhere. Record which terms are modeled and which are only screened.
- Keep the accounting consistent: SMR extraction losses, and electricity used for cooling and heat delivery, appear
  once in the balances and once in the costs.
- Carry storage inventories and workload backlogs between periods so that current operation is linked to later
  service requirements.
- **Output.** The full set of coupled operating constraints for S5, tested on one year at hourly resolution for one
  configuration (energy balances closed, costs recomputed independently).

## S5. Planning model formulation (Task 3.1, Q2–Q3)

A multiperiod mixed-integer model chooses staged investments `x` and operation `u` over a 20-year service horizon
(other horizons as sensitivity):

```text
min_{(x,u) in F(θ)}  C_LC(x, u; θ)
C_LC = C_cap + C_O&M + C_fuel + C_grid + C_repl + C_term
```

- **Investments `x`.** Site (county) of the SMR–data center pair, SMR capacity and commissioning year, absorption
  chiller, thermal storage, battery, backup generation and heat, heat-delivery links and grid connection; each with a
  construction lead time that sets when the capacity becomes available.
- **Operation `u`.** Power, heat and cooling dispatch, storage, workload shifting and grid exchange on the
  representative periods.
- **Parameters `θ`.** Costs, demand forecasts and build times, with scenario sets for uncertain demand and SMR
  delivery.
- **Cost terms.** Capital including connection infrastructure; fixed and variable O&M; fuel; grid transactions
  (energy, demand charges and permitted export revenue under the applicable contract); replacements; terminal value
  net of retirement cost. All terms in present value and common base-year dollars, and shared power and heat costs
  counted once.
- **Constraints `F(θ)`.** The physical limits of S2–S4; service requirements (IT, cooling and heat demand, critical load
  during outages); legal and contractual conditions; construction and commissioning; storage and workload states
  linked across periods; community limits from S6.
- **Time structure.** Investment stages over the horizon; operation on representative days or weeks chosen by time
  series aggregation (for example the `tsam` package), plus explicit outage and peak periods. Link storage and backlog
  across representative periods (inter-period linking as in Kotzur et al., 2018).
- **Cost data.** SMR capital and O&M from the NLR ATB (2024 and 2025 editions) and the INL cost meta-analysis
  (INL/RPT-24-77048); other technologies from the ATB and the EIA capital cost study; fuel and finance as listed in
  data_sources.md. The financial conventions of the ECM study (`data/economics/financial_parameters.yaml` in
  Nuclear-DC-public; capital recovery, Section 45Y credit) are a tested starting point. For SMR capital that falls with
  deployment, the cost-account and learning modules of smr-datacenter-deployment (`src/smr_dc_learning/learning/`,
  `src/smr_dc_learning/commercialization/costs.py`) show how the INL cost accounts are read and aggregated.
- **Output.** `docs/formulation.md` of the project model (sets, parameters with units and sources, variables,
  equations) and a solved deterministic base case.

## S6. Community and policy inputs to the planning model (with the social team, Q3)

The social team's analysis estimates how factors such as knowledge, trust, perceived benefits and risks,
demographics, policies and local conditions affect acceptance, and evaluates preferences on facility scale and
location. The planning model uses:

- preferred or acceptable data-center size (measured by electricity demand), land area and distance from residential
  areas, as hard limits, penalty terms or alternative scenarios;
- county acceptance results to restrict or weight the candidate counties;
- policy screening results (local regulation and governance) as feasibility conditions.

Run the planning model with and without these inputs, and with alternative ways of including them, because results
can be sensitive to how social data enter the model (Wen et al., 2025).

## S7. Scenario reduction and solution approach (Task 3.2, Q2–Q4)

- **Scenarios.** Demand growth and phasing (campus ramp, regional load growth), SMR delivery (on time and delayed),
  cost ranges and grid access.
- **Reduction.** Keep the scenarios that change investment choices or threaten service adequacy (for example fast
  forward selection after Heitsch and Römisch, 2003, with a distance measured on the decisions or costs that matter).
- **Decomposition.** Coordinate staged investments with scenario operation by Benders decomposition (investment master
  problem, operation subproblems) or progressive hedging (Pyomo `mpi-sppy`).
- **Refinement.** Check each candidate plan with the full-resolution coupled physical model (hourly, full year), and
  refine the reduced relations where thermal limits bind.
- **Output.** Three to five deployment pathways for stakeholder review in Q3, and the final pathways for S9 by mid-Q4.

## S8. Kansas county case (Task 4.1, from month 6)

- Build the county network from ReEDS (county zones, AC interface transfer limits, back-to-back converter, neighboring
  states), with baseline county load and generation: the full recipe and the figure behind the proposal map are in
  [kansas_grid_data.md](kansas_grid_data.md).
- Add hourly prices and system data for the SPP footprint (SPP Integrated Marketplace, EIA-930) and the retail tariff
  of the serving utility.
- Place the campus model of S3–S4 in each candidate county from S1, with local weather and local heat users.
- **Output.** A validated Kansas data set and a base operating run with no campus.

## S9. Deployment optimization and grid impacts (Task 4.2, Q3–Q4)

1. **Deployment choice.** Apply the planning model of S5 to choose the county, the system size and the commissioning
   schedule under the existing interface capacities.
2. **Fixed-location comparisons.** Solve with the site fixed to each candidate county to show what the location
   choice is worth.
3. **Baselines.** Compare the selected plan with a grid-supplied data center (no SMR) and with no campus. Report the
   changes in power exchanges, regional supply cost and the cost to existing customers (who pays for the incremental
   supply and network costs under the tariff rules). The ratepayer accounting of the CoDE framework
   ([code-delayed-energization](https://github.com/Henryutd2021/code-delayed-energization)) is a useful template
   for keeping developer, ratepayer and social costs apart.
4. **Sensitivity.** Uncertain demand, SMR delivery delay and community preferences: does the preferred plan change?
5. **Reinforcement.** If interface limits restrict deployment, estimate reinforcement needs and costs (ReEDS
   transmission cost inputs; MISO transmission cost estimation guide).
6. **Outage tests.** Simulate supply interruptions during SMR maintenance and inspection: does the campus backup
   preserve campus service without degrading service to existing loads?
7. **Review.** After energy-balance and cost checks, review the results with stakeholders through the digital
   prototype and turn them into regional recommendations for later interconnection studies.

## S10. Evaluation and deliverables (Q4)

- **Model consistency.** Energy-balance residuals recomputed from every solution; an independent recalculation of
  every cost term; component parameters compared with reference values; assumptions on coupled operation documented.
  The ECM repository's `results/verification.json` (cost identities and solver gaps) is the model for this.
- **Planning insights.** Compare supply options by the cost of meeting the same service requirements; use
  sensitivity analysis to find the conditions that change the preferred investment (for example delayed SMR
  delivery).
- **Service continuity.** Simulate SMR maintenance and inspection interruptions for the selected plans; shortfalls
  show where capacity and backup are insufficient and give the additional backup, and its cost, needed to serve
  critical demand.
- **Deliverables.** Coupled SMR–data center models; the planning method; Kansas cases and deployment
  recommendations; a digital prototype; a teaching exercise; at least two peer-reviewed papers; input for follow-on
  proposals (NSF EPCL, DOE CINR/NEUP, NSF Transport Phenomena, NSF EPSCoR E-RISE); the SEI final report.

## Handover checklist

- [ ] Read the final proposal (Sections D, I, J, K), this file and the two reference repositories. The proposal source
      is the Overleaf project "SEI 2026: SMR-DataCenter Planning" (owner: the PI, Buxin She); a compiled PDF is in the
      project's OneDrive folder (`proposal/`).
- [ ] Run `examples/minimal.py` of smr-datacenter-cogeneration and `make all` of Nuclear-DC-public to see the
      cogeneration model and its checks working.
- [ ] Set up the provenance register (S0) and fetch the Kansas inputs that need no partner data: ReEDS county network,
      SPP prices, EIA-930, EIA-860/861, weather for the candidate counties.
- [ ] Agree on interfaces with the nuclear/thermal and social teams (S0).
- [ ] Deliver the county screening table to the social team (S1).
- [ ] Ask Honglin Li for access to the internal materials listed in the README.
