# Modeling the Spread of Misinformation: Echo Chambers and Individual Adoption Thresholds

An agent-based model in **NetLogo** that studies how echo chambers (homophily) and individual adoption thresholds jointly shape the spread of misinformation in a population.

*Individual project for the course Project Socially Aware Computing, Vrije Universiteit Amsterdam.*

## Research question
To what extent does homophily affect the diffusion of misinformation under individual adoption thresholds?

## The model
- **100 agents** move freely in a two-dimensional environment; 5% start as believers of a piece of misinformation.
- Each agent has an **individual adoption threshold**: the number of believing neighbours needed before it adopts the belief itself. Thresholds are spread around a global threshold (−1, 0, +1) to model different levels of scepticism in the population.
- **Homophily** is modelled as movement: non-believers tend to move towards other non-believers, forming echo chambers.
- A simulation stops after 500 ticks, or earlier once every agent has become a believer. The output is the number of believers at the end.

## Experiments
| Experiment | Varied parameters | Runs |
|---|---|---|
| Baseline | `global-threshold` ∈ {2, 3, 4} | 50 per condition |
| Homophily | `global-threshold` ∈ {2, 3, 4} × `homophily-urge` ∈ {1, 2, 3} | 50 per condition |

Differences between homophily conditions were tested with a **Kruskal–Wallis test** for each threshold.

## Key findings
- **The adoption threshold drives the outcome.** With a low threshold (2) misinformation reaches the entire population; with a high threshold (4) it barely spreads (≈ 5 believers).
- **Intermediate thresholds are unpredictable.** At threshold 3, outcomes vary strongly between runs (standard deviation > 30).
- **Homophily had no significant effect** on the final number of believers (threshold 3: H = 0.310, p = 0.857; threshold 4: H = 4.027, p = 0.134), but it may increase the variability of outcomes under intermediate thresholds.

## Limitations and future work
Homophily is modelled through spatial movement rather than explicit network connections, only a small range of homophily values was tested, and only the final number of believers was analysed. Natural extensions are explicit network structures, a wider parameter range and analysis of how the spread develops over time.

## Repository contents
| File | Description |
|---|---|
| `misinformation_model.nlogox` | The NetLogo model |
| `simulation_results.xlsx` | BehaviorSpace output and summary tables for both experiments |
| `statistical_analysis.ipynb` | Kruskal–Wallis tests and boxplots in Python |

## How to run
1. Install [NetLogo 7](https://ccl.northwestern.edu/netlogo/) (needed for the `.nlogox` format).
2. Open `misinformation_model.nlogox`.
3. Set `population-size`, `initial-believers`, `global-threshold` and `homophily-urge` with the sliders, then press **setup** and **go**.
4. The experiments can be reproduced with **BehaviorSpace** (Tools → BehaviorSpace).
5. For the statistical analysis, export the BehaviorSpace results as a table CSV and run `statistical_analysis.ipynb`.

## Tools
NetLogo · BehaviorSpace · Python (pandas, SciPy, matplotlib) · Jupyter Notebook

## Author
Yohana Zemlay
