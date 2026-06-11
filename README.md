# Subset Sum Algorithms — Analysis & Implementation

> A rigorous study of the **Subset Sum problem**: two algorithms (exact Brute Force and FPTAS approximation) implemented in Python, with formal correctness proofs, complexity analysis, and experimental benchmarking.  
> Developed for CS 301 — Algorithms (Spring 2025/2026) · Group 16.

---

## Table of Contents

- [Problem Overview](#problem-overview)
- [Algorithms](#algorithms)
  - [Brute Force (Exact)](#1-brute-force-exact)
  - [FPTAS (Approximation)](#2-fptas-approximation)
- [Key Results](#key-results)
- [Repository Structure](#repository-structure)
- [How to Use](#how-to-use)
  - [Prerequisites](#prerequisites)
  - [Run the Notebook](#run-the-notebook)
- [Complexity Summary](#complexity-summary)
- [Course Context](#course-context)
- [License](#license)

---

## Problem Overview

Given a set of integers `S = {s₁, s₂, …, sₙ}` and a target integer `t`, the **Subset Sum problem** asks:

- **Decision version:** Does there exist a non-empty subset `S' ⊆ S` such that the elements of `S'` sum exactly to `t`?
- **Optimization version:** Find a subset `S' ⊆ S` whose sum is maximized without exceeding `t`.

The problem is **NP-complete** (decision) and **NP-hard** (optimization), proven by polynomial-time reduction from 3-CNF-SAT. Despite its simple statement, the search space grows as `2ⁿ`, making it a fundamental benchmark for studying algorithmic trade-offs between exactness and efficiency.

**Real-world applications include:** budget planning, cryptography (Merkle-Hellman knapsack), bin packing, network scheduling, and puzzle/game design.

---

## Algorithms

### 1. Brute Force (Exact)

**Design technique:** Exhaustive search via recursion.

At each element, the algorithm branches into two recursive calls — include or exclude — exploring all `2ⁿ` possible subsets. It returns `YES` as soon as a subset summing to `t` is found, or `NO` after exhausting all paths.

| Property | Value |
|---|---|
| Correctness | Exact — guaranteed correct for all inputs |
| Time complexity | `Θ(2ⁿ)` |
| Space complexity | `Θ(n)` (recursion stack depth) |
| Practical limit | `n ≤ ~30` before runtime becomes prohibitive |

**Experimental highlight:** At `n = 30`, an unsolvable instance took **96.56 seconds**. Each additional element roughly doubles runtime — extrapolating, `n = 50` would take over **3,000 years**.

---

### 2. FPTAS (Approximation)

**Design technique:** Dynamic programming with trimmed-list pruning.

Based on the `APPROX-SUBSET-SUM` algorithm from CLRS (Cormen et al., 2009, §35.5). The algorithm iteratively builds a list `L` of reachable subset sums, then **trims** values that are too close to each other (within a factor of `δ = ε/2n`). This prevents exponential list growth while bounding the approximation error.

Given user-defined error margin `ε`, the algorithm returns a value `z` satisfying:

```
OPT / (1 + ε) ≤ z ≤ OPT
```

| Property | Value |
|---|---|
| Correctness | Approximate — always returns `z ≤ t` |
| Time complexity | `O(n² log t / ε)` |
| Space complexity | `O(n log t / ε)` |
| Practical limit | Tested up to `n = 5000` in under 2 minutes |

**Experimental highlight:** Empirical log-log regression yielded slope `2.186` with `R² = 0.993`, consistent with the `O(n² log n)` effective complexity (since `t` grows linearly with `n` in the test setup).

---

## Key Results

**Performance (FPTAS, ε = 0.1):**

| Input size (n) | Mean runtime |
|---|---|
| 10 | < 1 ms |
| 500 | ~0.5 s |
| 2000 | ~25 s |
| 5000 | ~110 s |

**Solution quality (all 320 test instances across 8 sizes × 4 ε values):**
- The theoretical bound `OPT/z ≤ 1 + ε` was satisfied in **100% of cases**
- Average approximation ratio at `ε = 0.1` was below **1.002** (within 0.2% of optimal)
- Quality did not degrade with increasing `n` — `ε` is the sole quality control

**Correctness testing:** All 29 functional test cases passed across 5 categories: boundary cases, worked examples, random instances verified against brute-force OPT, varying `ε` values, and structural edge cases.

---

## Repository Structure

```
subset-sum-algorithms/
│
├── subset-sum.ipynb      # Full implementation, experiments, and analysis (Jupyter)
├── report.pdf            # Complete project report with proofs and results
├── slides.pptx           # Presentation slides
├── LICENSE
└── README.md
```

---

## How to Use

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab
- Required libraries:

```bash
pip install numpy matplotlib scipy jupyter
```

### Run the Notebook

```bash
git clone https://github.com/<your-username>/subset-sum-algorithms.git
cd subset-sum-algorithms
jupyter notebook subset-sum.ipynb
```

The notebook is organized into the following sections — run cells sequentially or jump to any section independently:

| Section | Contents |
|---|---|
| **Problem Description** | Overview, decision/optimization variants, examples, NP-completeness |
| **Algorithm Description** | Pseudocode and design rationale for both algorithms |
| **Algorithm Analysis** | Formal correctness proofs, time & space complexity derivations |
| **Sample Generation** | Parametric instance generator (`generate_instance(n, max_value)`) |
| **Algorithm Implementations** | Python implementations with test results for both algorithms |
| **Experimental Analysis — Performance** | Runtime benchmarking of FPTAS with confidence intervals |
| **Experimental Analysis — Quality** | Approximation ratio experiments across `n` and `ε` values |
| **Correctness Testing** | 29 black-box functional tests across 5 categories |
| **Discussion** | Comparison of theory vs. experiment, limitations |

**To run your own instance:**

```python
# Generate a random instance
S, t = generate_instance(n=100, max_value=1000)

# Exact solution (feasible for small n only)
result = brute_force_subset_sum(S, t)

# Approximate solution (scales to large n)
z = fptas_subset_sum(S, t, epsilon=0.1)
print(f"FPTAS result: {z}, target: {t}")
```

---

## Complexity Summary

| Algorithm | Time | Space | Exact? | Max practical n |
|---|---|---|---|---|
| Brute Force | `Θ(2ⁿ)` | `Θ(n)` | Yes | ~30 |
| FPTAS | `O(n² log t / ε)` | `O(n log t / ε)` | No (within `ε`) | 5000+ |

---

## Course Context

This project was completed as part of **CS 301 — Algorithms** (Spring 2025/2026).

It demonstrates:

- NP-completeness theory and polynomial-time reductions (3-CNF-SAT ≤ₚ Subset Sum)
- Algorithm design techniques: exhaustive search and dynamic programming with pruning
- Formal correctness proofs (proof by contradiction, induction)
- Asymptotic analysis: recurrence relations, upper/lower bounds, `Θ` vs `O` notation
- FPTAS design and approximation ratio guarantees
- Empirical complexity analysis with statistical confidence intervals and log-log regression
- Experimental quality evaluation comparing heuristic output to brute-force optima

**Reference:** Cormen, T., Leiserson, C., Rivest, R., & Stein, C. (2009). *Introduction to Algorithms*. MIT Press.

---

## License

This project is licensed under the terms of the [LICENSE](./LICENSE) file included in this repository.
