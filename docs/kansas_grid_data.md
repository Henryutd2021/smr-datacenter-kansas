# Kansas county grid network from ReEDS

The proposal's map of Kansas county grid interfaces (Figure 5, reference [9]) and the US county-zone map in the pitch
are drawn from the public inputs of NLR's Regional Energy Deployment System (ReEDS). The same files give the county
network of the Kansas demonstration (step S8 in [workflow.md](workflow.md)). This file lists the files, what they
contain, and how to put them together. The figure as used in the proposal is in the proposal's Overleaf project
("SEI 2026: SMR-DataCenter Planning", owned by the PI).

- Repository: <https://github.com/ReEDS-Model/ReEDS> (BSD-3-Clause). The older address `NatLabRockies/ReEDS-2.0` is a
  previous home of the model; use `ReEDS-Model/ReEDS`.
- Input processing (how the zone files are made): <https://github.com/ReEDS-Model/ReEDS_Input_Processing>
- Model documentation: <https://www.nlr.gov/analysis/reeds>
- The facts below were checked against `main` at commit `cb7af501f5` (8 December 2026). Record the commit you use.

## Files

| File (in the ReEDS repository) | Content | Use |
| --- | --- | --- |
| `inputs/zones/z3109/county2zone.csv` | County FIPS → model zone (`p` + 5-digit FIPS); `z3109` is the 1:1 county zoning of the contiguous US | County nodes |
| `inputs/zones/z3109/hierarchy.csv` | Zone → state, interconnection, transmission group, transmission region, NERC region | Regional grouping |
| `inputs/zones/z3109/interfaces_r.csv` | Pairs of county zones connected by AC lines (`interconnect`, `interface` as `pXXXXX~~pYYYYY`) | Network edges |
| `inputs/zones/z3109/zonehash.csv` | Zone → md5 hash of its county list, and node latitude/longitude | Key into the transfer-limit table; node positions for maps |
| `inputs/transmission/itl_NARIS.csv` | Initial AC interface transfer limits in MW (`md5_from`, `md5_to`, `MW_forward`, `MW_reverse`) for all zone resolutions | Edge capacities |
| `inputs/zones/z3109/b2b.csv` | Back-to-back DC converter capacity between zones (`r`, `rr`, `MW`, `name`) | DC tie to Colorado |
| `inputs/zones/z134/county2zone.csv` | County → 134-zone (balancing-area level) zoning | Regional shading of the map |
| `inputs/zones/county_state.csv` | FIPS → county name and state | Labels |
| `inputs/disaggregation/county_state_lpf.csv` | County share of state load (`FIPS`, `state_fraction`) | Baseline county load |
| `inputs/load/EIA_loadbystate.csv`, `inputs/load/demand_AEO_*.csv` | Historical state load (MWh) and load-growth multipliers by state and year | Baseline and growth of county load |
| `inputs/remote_files.csv` | Zenodo locations of the large hourly demand and capacity-factor profiles | Hourly load shapes |
| `inputs/capacity_exogenous/ReEDS_generator_database_final_EIA-NEMS.csv` | Generator database from the EIA NEMS plant file and EIA-860M (capacity, technology, years, county `FIPS` as `pXXXXX`, coordinates) | County generation |
| `inputs/capacity_exogenous/interconnection_queues.csv` | Near-term queued capacity by county and technology | New supply in the near term |
| `inputs/transmission/transmission_cost_distance.csv` and `inputs/transmission/README.md` | Interzonal distances and costs of new lines; cost sources | Reinforcement estimates (S9) |
| `inputs/zones/README.md`, `inputs/transmission/README.md`, `inputs/load/README.md` | Definitions and sources | Read first |

The transfer limits were computed by NLR's TSC model from NARIS nodal data (Brown et al., arXiv:2308.03612). They are
planning estimates, not operating limits or firm transmission rights.

## What the Kansas data look like

- 105 Kansas counties (FIPS state code 20), all in the Eastern Interconnection and in the `SPP_South` transmission
  group of the `z3109` hierarchy.
- At the 134-zone level, Kansas is split into two zones: `p52` (23 western counties) and `p53` (82 central and eastern
  counties). These are the "Western" and "Central/eastern ReEDS region" of the proposal map.
- 200 AC interfaces touch a Kansas county: 171 between Kansas counties and 29 to counties in Missouri, Nebraska and
  Oklahoma. All 200 have transfer limits in `itl_NARIS.csv`.
- There is no AC interface to Colorado. The only link is the Lamar back-to-back converter between Prowers County, CO
  (`p08099`) and Hamilton County, KS (`p20075`), 210 MW in `b2b.csv`.
- The map colours each interface by the larger of its two directional limits, in the classes < 100 MW, 100–499 MW,
  500–999 MW and ≥ 1,000 MW.

## Recipe

1. Clone ReEDS (or download the files above) and record the commit.
2. Kansas zones: rows of `z3109/county2zone.csv` with FIPS 20001–20209.
3. Edges: rows of `z3109/interfaces_r.csv` where either end is a Kansas zone. Split the interface string at `~~`.
4. Limits: map each zone to its md5 with `z3109/zonehash.csv`; look up `(md5_a, md5_b)` in `itl_NARIS.csv`, and if
   it is stored the other way round, swap `MW_forward` and `MW_reverse`.
5. Add the B2B converter rows of `z3109/b2b.csv` that touch Kansas.
6. Nodes: county centroids or the `node_lat`/`node_lon` of `zonehash.csv`; boundaries from the Census file
   `cb_2023_us_county_500k.zip`; regional shading from `z134/county2zone.csv`.
7. County load: state load (`EIA_loadbystate.csv`) × `county_state_lpf.csv`, grown with a `demand_AEO_*` scenario;
   hourly shape from the ReEDS demand profiles (Zenodo, via `remote_files.csv`) or from EIA-930 for the SWPP
   balancing authority.
8. County generation: rows of the generator database with `FIPS` beginning `p20`, checked against EIA-860.
9. Boundary: keep the neighboring-state counties at the 29 external interfaces as boundary nodes with price or
   net-injection assumptions, or aggregate them by state.

```python
import pandas as pd

zones = "inputs/zones/z3109/"
zh = pd.read_csv(zones + "zonehash.csv").set_index("r")["md5"]
itl = pd.read_csv("inputs/transmission/itl_NARIS.csv").set_index(["md5_from", "md5_to"])
edges = pd.read_csv(zones + "interfaces_r.csv")["interface"].str.split("~~", expand=True)
ks = edges[(edges[0].str.startswith("p20")) | (edges[1].str.startswith("p20"))]

def limits(a, b):
    key = (zh[a], zh[b])
    if key in itl.index:
        return itl.loc[key, ["MW_forward", "MW_reverse"]].tolist()
    return itl.loc[(zh[b], zh[a]), ["MW_reverse", "MW_forward"]].tolist()

ks_edges = [(a, b, *limits(a, b)) for a, b in ks.itertuples(index=False)]
```

To read the limits for any zone resolution inside ReEDS itself, `inputs/transmission/README.md` documents
`reeds.inputs.get_itls(GSw_ZoneSet=...)`.

## Use in the model

- The county network is a transport (pipeline) model: flows on each interface are bounded by the forward and reverse
  limits; add losses by distance if needed.
- The campus connects to its county node; its import and export are limited by the connection agreement (S4).
- If a limit binds in the selected plan, estimate the reinforcement with the ReEDS transmission cost inputs (S9).
- Data from an external source with access to SPP planning models (CEII) can replace or check the ReEDS limits later;
  keep the ReEDS version as the public reference case.
