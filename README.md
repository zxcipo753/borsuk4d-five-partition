# Five-partitions of sets in four dimensions with prescribed circumradius

**Version 2.0.0** (December 6, 2026)

**Authors:** Qian Peng (`qianpeng@student.unimelb.edu.au`, ORCID [0009-0009-2486-2485](https://orcid.org/0009-0009-2486-2485)) and Peiwei Wu (ORCID [0009-0008-3096-1669](https://orcid.org/0009-0008-3096-1669)).

## Summary of Main Results

For every bounded diameter-one set $X \subset \mathbb{R}^4$ with minimum enclosing radius $R$ ($r = R^2$), exact rational certificates establish $d_5(X) < 1$ in the following regimes:

- **Unconditional circumradius bounds (Theorem 1.1):** $R < R_L = \sqrt{30838030240000/99998775830997} \approx 0.5553233991$ or $r \ge 759/2000 = 0.3795$ ($R \ge 0.6160357133\ldots$), using five open balls of radius $1/2$ on the right band (with $d_5(X) < 0.99$ for $R \le 0.5485$ or $r \ge 0.383$). The closed band $[0.3795, 0.38]$ is certified by 6,202 terminal boxes and 363 rational free-center matrices.
- **One-support criteria at and below $r = 3/8$ (Proposition 4.10, Corollary 4.11):** Weighted pair contraction covers $s \le 0.054$ throughout $r \ge 3/8$ and $s \le 0.05$ down to $r \ge 0.3749$; at $r = 3/8$, any metric with two lightest contact weights summing to $\le 0.2536$ admits $d_5(X) < 1$.
- **Prescribed five-contact families through $r = 3/8$ (Theorem 3.8, Corollary 3.9, directional partition):** Full coverage and open weight neighborhoods for $(9,9,10,11,11)/50$ (five open balls of diameter $0.9975$) and $(120,140,246,247,247)/1000$ (one directional support giving $d_5(X) < 0.999751$).
- **Sharp stability & exact boundary:** Uniform tolerance $(3-s)/(8-3s) - r \le 3.5 \times 10^{-5}$ ($350{,}000\times$ wider than v1.0.0), tilted fifth-contact factor $1.07$ ($1.10$ for $h \le 0.045$), sharp balanced cubic root $r_b \approx 0.366834327$, and exact Reuleaux simplex Voronoi diameter $(\sqrt{10}-\sqrt{2})/2$.

The general four-dimensional Borsuk number $b_4 \in \{5, 6\}$ remains open on $[R_L, \sqrt{0.3795})$.

## Repository Contents

- `paper/main.tex` — AMS-LaTeX source (28 pages).
- `paper/main.pdf` — Compiled preprint (`SHA-256: b08c26b11ea5f477c66dc31a56890c495944674cb0e9a8abb24c240824993c00`).
- `verify.py` — Self-contained Python 3 standard-library exact verifier bundling all certificates and the LRAT proof (`python3 -B verify.py`, 154 jobs, max 2 child workers, peak RSS ~60 MiB; `--extract DIR` unpacks readable data).

## Author contributions and use of AI

Qian Peng and Peiwei Wu conceived the research program, posed the four-dimensional Borsuk five-partition problem, directed the proof strategy, and take full responsibility for the mathematical content of the paper. AI assistants (Codex and Antigravity) contributed substantially to proof exploration, verification scripting, and manuscript drafting.
