# Bus Fleet Minimization: Optimizing Madison Metro Bus Routes via Integer Programming

**CS/ISyE 524 – Introduction to Optimization | UW-Madison**

**Authors:** Declan Stanton (dstanton2@wisc.edu), Calvin Yong (cyong4@wisc.edu), Zhenyu Qi (qi68@wisc.edu)

---

## Overview

This project develops an integer linear program to determine the **minimum number of buses** needed to serve Madison Metro's five busiest routes while satisfying passenger demand. The goal is to avoid over-provisioning fleet resources while keeping wait times within 15 minutes at every stop.

Routes analyzed: **80, A, B, C, D** across three time periods: **morning, midday, and afternoon**.

Data sourced from the [MadDOT OpenData portal](https://data-cityofmadison.opendata.arcgis.com/).

---

## Problem Formulation

**Type:** Integer Linear Program (Network Flow)

### Sets
| Symbol | Description |
|--------|-------------|
| R | Set of routes |
| S | Set of stops |

### Parameters
| Symbol | Description |
|--------|-------------|
| c | Bus capacity (60 passengers) |
| d_j | Net demand at stop j (boarding − alighting) |
| A_rj | Incidence matrix: 1 if route r serves stop j |

### Decision Variables
| Variable | Description |
|----------|-------------|
| x_r ∈ ℤ⁺ | Number of buses assigned to route r |
| a_rj ≥ 0 | Available capacity on route r at stop j |
| f_rj ≥ 0 | Passenger flow on route r at stop j |

### Objective
Minimize total buses across all routes:

$$\min \sum_{r \in R} x_r$$

### Key Constraints
- **Capacity propagation:** Available capacity evolves sequentially along each route
- **Demand satisfaction:** Total capacity at each stop meets net passenger demand (demand can be split across routes that share a stop)
- **Integrality:** x_r must be a non-negative integer (whole buses)

The integer constraint makes the feasible region non-convex, requiring an IP solver rather than a standard LP solver.

---

## Results

### Buses Required by Period

| Period | Buses | Demand (passengers) | Avg Load Factor |
|--------|-------|---------------------|-----------------|
| Morning | **174** | 10,234 | 98.0% |
| Midday | **70** | 4,110 | 97.9% |
| Afternoon | **104** | 6,066 | 97.2% |

### Morning Breakdown by Route

| Route | Buses |
|-------|-------|
| 80 | 71 |
| B | 32 |
| C | 32 |
| A | 26 |
| D | 13 |

### Sensitivity Analysis – Bus Capacity (Morning)

| Capacity (seats) | Total Buses |
|-----------------|-------------|
| 40 | 261 |
| 50 | 209 |
| 60 | 174 (baseline) |
| 70 | 149 |
| 80 | 131 |

Upgrading from 60- to 70-seat buses reduces the required fleet by ~14%, with significant cost implications for transit planning.

---

## Repository Structure

```
.
├── data/
│   ├── top5_routes_morning_only.csv    # Morning passenger counts by stop
│   ├── top5_routes_midday_only.csv     # Midday passenger counts by stop
│   └── top5_routes_afternoon_only.csv  # Afternoon passenger counts by stop
├── bus_fleet_minimization.ipynb        # Full analysis: model, code, results, discussion
├── Network_Flow.png                    # Network flow diagram
├── Project.toml                        # Julia package dependencies
├── .gitignore
└── README.md
```

To install all Julia dependencies, open a Julia REPL in this directory and run:

```julia
using Pkg
Pkg.instantiate()
```

---

## Technical Stack

| Tool | Purpose |
|------|---------|
| Julia | Primary programming language |
| JuMP | Optimization modeling framework |
| HiGHS / GLPK | Integer programming solvers |
| CSV, DataFrames | Data ingestion and processing |
| SparseArrays | Efficient incidence matrix representation |
| Plots | Visualization |

---

## Limitations

- **Demand allocation:** The model assumes passengers at a shared stop will board any route serving it. In reality, passengers may require a specific route. This is most acceptable at campus stops where multiple routes lead to similar destinations.
- **Aggregate data only:** The CSV data provides total boarding/alighting counts per stop — not individual passenger origin-destination pairs — which makes route-specific demand allocation an approximation.

---
