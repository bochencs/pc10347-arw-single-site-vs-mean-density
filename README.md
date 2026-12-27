# PC-10347: Single-Site Versus Mean Sleeper Density and $L^2$ Bulk Convergence for Wired Activated Random Walk on $\mathbb{Z}^d$

Complete unconditional resolution of **PC-10347** (*Single-site versus mean sleeper density in wired activated random walk*) in every dimension $d \ge 1$ and for every finite sleep rate $\lambda > 0$.

## Main Result

For $V_n = \{-n, \dots, n\}^d$ (and any sequence of finite sets with vanishing boundary-to-volume ratio), let $F_n$ denote the fraction of sites of $V_n$ holding a sleeper under the wired stationary law $\pi_{V_n}$. We prove that
$$\pi_{V_n}(\eta_0 = 1) - \mathbb{E}[F_n] \longrightarrow 0 \qquad (n \to \infty),$$
and moreover that $F_n \to \rho = \nu(\eta_0 = 1)$ in $L^2$.

## Contents

- `paper.pdf`, `paper/main.pdf`, `paper/main.tex` — Compiled self-contained manuscript (8 pages).
- `MONOTONICITY.md`, `EXHAUSTIONS.md`, `BULK_DENSITY.md` — Complete mathematical proofs.
- `scripts/marked.py` — Standalone standard-library exact rational check of the marked stabilization coupling (Python 3.9+).
- `AI_TRAJECTORY.md`, `trace/session_trace.jsonl` — Sanitized research trajectory and session trace.
- `CITATION.cff`, `SHA256SUMS` — Citation metadata and SHA-256 checksums.

## Reproduction

```bash
python3 -I -B -W error scripts/marked.py
shasum -a 256 -c SHA256SUMS
```
