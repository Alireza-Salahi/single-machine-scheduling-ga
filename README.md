# Single-Machine Scheduling with Sequence-Dependent Setup Times (GA)

A permutation-based **Genetic Algorithm (GA)** implemented from scratch in Python to solve the **single-machine scheduling problem with sequence-dependent setup times**, minimizing total weighted completion time (*Evolutionary Algorithms, Fall 2025 — Shiraz University*).

All **9 combinations** of three permutation crossovers (**OX**, **PMX**, **CX**) and three permutation mutations (**Swap**, **Inversion**, **Scramble**) are evaluated and compared against convergence curves and population diversity behavior.

---

## Problem Formulation

Given $n = 7$ independent jobs, each job $i \in \{1, \dots, 7\}$ has a processing time $p_i$ and a priority weight $w_i$. Switching the machine from job $i$ to job $j$ ($i \neq j$) incurs an asymmetric sequence-dependent setup time $s_{i,j}$.

For a job permutation $X = [x_1, x_2, \dots, x_n]$, completion times are computed recursively:

$$
C_{x_1} = p_{x_1}, \qquad C_{x_k} = C_{x_{k-1}} + s_{x_{k-1}, x_k} + p_{x_k} \quad (k = 2, \dots, n)
$$

The objective is to minimize the **total weighted completion time** $T(X)$:

$$
T(X) = \sum_{k=1}^{n} w_{x_k} C_{x_k}
$$

To formulate this as a maximization problem for the GA, individual fitness is defined as the reciprocal cost:

$$
\text{fitness}(X) = \frac{1}{T(X)}
$$

### Instance Data

- **Processing times ($p_i$):** `[12, 7, 15, 5, 9, 11, 8]` (for jobs 1 through 7)
- **Weights ($w_i$):** `[4, 9, 3, 7, 5, 6, 8]` (for jobs 1 through 7)
- **Dataset:** No external dataset download is needed — the 7-job instance data and $7 \times 7$ setup-time matrix are embedded directly in the notebook.

---

## Genetic Algorithm Design

| Component | Configuration / Operators |
|---|---|
| **Representation** | Permutation of jobs (0-based `[0..6]` internally, reported 1-based `[1..7]`) |
| **Population Size** | `50` |
| **Max Generations** | `100` |
| **Parent Selection** | Tournament Selection (`k = 3`, picking top 2 parents) |
| **Elitism** | `2` best individuals copied directly to the next generation |
| **Crossover Operators** | Order Crossover (`OX`), Partially Mapped Crossover (`PMX`), Cycle Crossover (`CX`) — always applied (`2` offspring) |
| **Mutation Operators** | `Swap`, `Inversion`, `Scramble` — applied per mating with probability `0.3` |

---

## Results & Discussion

All 9 crossover-mutation combinations converged to the global optimal job sequence **`[2, 5, 4, 7, 6, 1, 3]`** with minimum total weighted completion time **`1596.0`** (fitness `0.000627`). Full mathematical analysis and discussion are provided in [`report/Scheduling_GA_Report.pdf`](report/Scheduling_GA_Report.pdf).

![GA Performance Grid](figures/ga_performance_grid.png)

### Seeded Notebook Run Summary (`RANDOM_SEED = 42`)

| # | Crossover | Mutation | Best Cost | Best Fitness | Found Gen | Best Sequence (1-based) |
|---:|---|---|---:|---:|---:|---|
| 1 | `OX` | `Swap` | 1596.0 | 0.000627 | 38 | `[2, 5, 4, 7, 6, 1, 3]` |
| 2 | `OX` | `Inversion` | 1596.0 | 0.000627 | 17 | `[2, 5, 4, 7, 6, 1, 3]` |
| 3 | `OX` | `Scramble` | 1596.0 | 0.000627 | 19 | `[2, 5, 4, 7, 6, 1, 3]` |
| 4 | `PMX` | `Swap` | 1596.0 | 0.000627 | 18 | `[2, 5, 4, 7, 6, 1, 3]` |
| 5 | `PMX` | `Inversion` | 1596.0 | 0.000627 | 8 | `[2, 5, 4, 7, 6, 1, 3]` |
| 6 | `PMX` | `Scramble` | 1596.0 | 0.000627 | 12 | `[2, 5, 4, 7, 6, 1, 3]` |
| 7 | `CX` | `Swap` | 1596.0 | 0.000627 | 11 | `[2, 5, 4, 7, 6, 1, 3]` |
| 8 | `CX` | `Inversion` | 1596.0 | 0.000627 | 18 | `[2, 5, 4, 7, 6, 1, 3]` |
| 9 | `CX` | `Scramble` | 1596.0 | 0.000627 | 10 | `[2, 5, 4, 7, 6, 1, 3]` |

### Key Takeaways
- **OX (High Diversity / Disruptive Exploration):** Keeps average population fitness noticeably below maximum fitness because its repair ordering shifts gene positions, maintaining diversity while elitism preserves the global optimum once discovered.
- **PMX & CX (Strong Exploitation):** Average fitness rapidly climbs toward maximum fitness, preserving relative/absolute job positions effectively and homogenizing the population quickly.
- **Search Space Effect:** With $n = 7$ ($7! = 5{,}040$ permutations), elitism enables every operator pair to reach the global minimum (`1596.0`).

---

## Project Structure

```text
.
├── notebooks/
│   └── scheduling_ga.ipynb         # Modular, runnable GA notebook across all 9 combinations
├── report/
│   └── Scheduling_GA_Report.pdf    # Full analytical report
├── figures/
│   └── ga_performance_grid.png     # 3×3 convergence comparison grid
├── requirements.txt
├── .gitignore
└── README.md
```

*(Course handouts, early drafts/results, submission archives, and third-party reference files are stored in `archive/` and excluded via `.gitignore`.)*

---

## Getting Started

1. **Install dependencies:**
   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate
   # Linux/macOS: source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Run the notebook:**
   ```bash
   jupyter notebook notebooks/scheduling_ga.ipynb
   ```
