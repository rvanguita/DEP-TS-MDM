# DEP-TS-MDM

Data for three distribution network test systems — **24, 54 and 138 nodes** — from
research on multicriteria expansion planning of power distribution systems. Each
spreadsheet describes one network: its lines, the conductor types and substation
options available for expansion, nodal demand, reliability targets and the economic
parameters of the planning problem.

The name comes from the research that uses these systems: Distribution Expansion
Planning (DEP) using Tabu Search (TS) and Multicriteria Decision Making (MDM).

## Source

The three networks are based on the test data that Jooshaki et al. published on IEEE
DataPort ([doi:10.21227/81n1-zp95](https://doi.org/10.21227/81n1-zp95)). The lines of
all three, with their end nodes and lengths, are the same as in that data.

## Repository contents

| File                    | Nodes | Lines | Substations | Conductor types |
| ----------------------- | ----: | ----: | ----------: | --------------: |
| `24-node network.xlsx`  |    24 |    33 |           4 |               2 |
| `54-node network.xlsx`  |    54 |    63 |           4 |               2 |
| `138-node network.xlsx` |   138 |   151 |           3 |               2 |

- **LICENSE** – MIT License.

## Spreadsheet structure

The three files share the same six sheets:

- **Type of Conductor** – for each conductor type: resistance, reactance, maximum
  current and investment cost, plus failure rate and interruption durations for repair
  and for restoration.
- **Line** – each line by number and end nodes, with its length (km) and initial
  conductor type.
- **Demand** – demand (MVA) and number of users at each node.
- **Substation** – for each substation bus: installation and repowering capacity (MVA),
  with the corresponding construction and repowering costs.
- **Reliability** – maximum SAIFI and SAIDI, and the costs assigned to SAIFI, SAIDI
  and EENS.
- **Base** – base voltage and power, voltage limits, system power factor, substation
  operation cost, cost of the energy supplied by the substations, loss and load
  factors, interest rate, planning horizon (years), hours per year and a tolerance.

## Related repositories

- [induscon_2025](https://github.com/rvanguita/induscon_2025) – data for the article
  _Multicriteria-Based Expansion Planning in Distribution Systems_ (R. V. Anguita
  Junior, C. A. Castro, M. Lavorato), submitted to INDUSCON 2025.
- [reliability-systems](https://github.com/rvanguita/reliability-systems) – 37-, 85-
  and 137-node test systems with reliability data.
- [Project overview](https://rvanguita.github.io/portfolio/projetos/otimizacao-eletrica/)
  (in Portuguese).

## License

Released under the [MIT License](LICENSE).

## Citation

If you use these data, please reference this repository:

> R. V. Anguita Junior. _DEP-TS-MDM: distribution network test systems_ [data set].
> GitHub, 2026. https://github.com/rvanguita/DEP-TS-MDM

The networks are based on the data of Jooshaki et al.; please cite it as well:

> M. Jooshaki, A. Abbaspour, M. Fotuhi-Firuzabad, G. Muñoz-Delgado, J. Contreras,
> M. Lehtonen and J. M. Arroyo. _Test Data and Results for Reliability-Oriented
> Distribution System Expansion Planning_ [data set]. IEEE DataPort, 2020.
> https://doi.org/10.21227/81n1-zp95
