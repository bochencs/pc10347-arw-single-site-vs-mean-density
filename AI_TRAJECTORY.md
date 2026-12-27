# AI Research Trajectory

This repository contains the solution package for OpenPhysics Commons problem **PC-10347** (*Single-site versus mean sleeper density in wired activated random walk*), produced with assistance from the **GPT-6 series** models under human supervision by Bo Chen (University of Hong Kong).

## Summary of Workflow

1. **Finite-graph monotonicity & mixing (`MONOTONICITY.md`, `EXHAUSTIONS.md`)**: Proved exact stochastic domination under single-particle addition and restoration of killed jumps, establishing the unique stationary local limit $\nu$ and mixing.
2. **Bulk density equality & $L^2$ convergence (`BULK_DENSITY.md`)**: Combined interior cube monotonicity $\rho_m \le \pi_V(\eta_x = 1) \le \rho$ (for sites at distance $> dm$ from the boundary) with mixing and ordered coupling below $\nu|_V$ to prove $\pi_{V_n}(\eta_0 = 1) - \mathbb{E}[F_n] \to 0$ and $F_n \to \rho$ in $L^2$ for all $d \ge 1$ and $\lambda > 0$.
3. **Verification & packaging (`scripts/marked.py`)**: Verified the marked coupling algebra in exact rational arithmetic across Python 3.9 and 3.15 (`-I -B -W error`), compiled `paper.pdf` with stripped metadata, and sanitized `trace/session_trace.jsonl` (23 events).
