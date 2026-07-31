# Global Broadcast Equity in Esports Tournament Scheduling

A multi-method optimisation study comparing exact and heuristic approaches to scheduling
global esports tournaments, where every time-slot decision trades off broadcast value against
timezone fairness for teams spread across five continents.

## The problem

Esports tournaments run on shared digital platforms with teams from Korea, China, North
America, Europe, and Brazil competing simultaneously. A slot scheduled for European prime
time can fall at 3am for Korean audiences — every scheduling decision privileges some
region at another's expense. This project treats that trade-off as a formal optimisation
problem rather than an ad hoc scheduling choice.

## Data

Three public Kaggle datasets: 928 teams across 10 game titles, 1,000 top players across 56
countries, and a 262-country continent lookup — merged into a per-team **Broadcast
Viability Score** combining prize-money-weighted audience size, tournament frequency, and
timezone overlap with peak broadcast hours.

## Methods

| Method | Scale | Approach | Result |
|---|---|---|---|
| LP/MIP (`Rglpk`) | 20 teams, 30 matches | Exact branch-and-bound | Optimal TZ penalty = 72.4 hrs |
| Simulated Annealing | 100 teams, 50 matches | Metaheuristic | 20.8% cost reduction vs. naive baseline |
| Genetic Algorithm | 40 teams, 15 matches | Evolutionary | Best fitness = 197.38 |
| Chebyshev Goal Programming | 20 teams, 2 objectives | Exact LP extension | Δ = 1.5607 (balanced solution) |
| NSGA-II (`mco`) | 100 teams, 3 objectives | Evolutionary multi-objective | 23 Pareto-optimal schedules |

The five methods form a deliberate hierarchy: exact optimisation where the problem is
tractable, metaheuristics where it isn't, and multi-objective analysis where trade-offs need
to be understood rather than collapsed into a single number.

## Key finding

Optimising for broadcast value alone produces a timezone penalty 366% worse than the
timezone-optimal schedule. The Chebyshev Goal Programme closes that gap to within 1.56
weighted units — a genuinely balanced compromise exists and is efficiently findable.

## Stack

R · Rglpk · GLPK · `mco` (NSGA-II) · Quarto (report generation) · ggplot2

## Files

- `report.qmd` — full source (Quarto) — data pipeline, all five model formulations, code
- `report.pdf` — rendered report with figures

## Context

Developed as part of MSc Data Science coursework (Simulation & Optimisation) at the
University of Cape Town.
