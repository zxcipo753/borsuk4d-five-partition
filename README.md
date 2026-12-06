# Five-partitions of sets in four dimensions with prescribed circumradius

**Preprint (v1.0.0):** Qian Peng and Peiwei Wu (December 6, 2026)

## Main Results

Let $X \subset \mathbb{R}^4$ be a bounded set of diameter $1$ and circumradius $R$ ($r = R^2$), and let $d_5(X) = \inf_{X = X_1 \cup \dots \cup X_5} \max_i \operatorname{diam} X_i$.

1. **Two-sided unconditional circumradius bounds (Theorem 1.1).**
   - $d_5(X) < 1$ whenever $R < R_L = \sqrt{6162498162000/19998023013011} = 0.5551174371\ldots$ or $R^2 \ge 0.381$ ($R \ge 0.61725197\ldots$).
   - $d_5(X) < 0.99$ whenever $R \le 0.5485$ or $R^2 \ge 0.383$.
   - For $R^2 \ge 0.386014$ (and $0.386827$ for $d = 0.99$, $0.391112$ for $d = 0.95$), a one-variable Bernstein polynomial test gives a short direct proof (Proposition 2.2).

2. **Contact-metric polytope and forced five-contact strip $3/8 < R^2 < 0.381$.**
   - **Exact contact-metric polytope (Theorem 3.1):** Characterizes all admissible five-contact metrics at prescribed weights as nonnegative edge weights on $K_5$ with fixed weighted degrees, whose vertices correspond to 162 unicyclic odd-cycle basis graphs, and exhibits a full-dimensional cyclic contact simplex crossing $R^2 = 3/8$ with all five weights equal to $1/5$ and squared edges $\{1, 7/8\}$ (Proposition 4.4).
   - **Equal and nearly equal weights (Theorem 4.6 & Corollary 4.7):** Five open balls of radius $1/2$ centered at $a_i/2$ cover every equal-weight contact lens for $R^2 > r_b = 0.3668343270649\ldots$ (unique root of $13225 r^3 - 14800 r^2 + 5326 r - 615 = 0$), sharp via an explicit seven-point obstruction defeating every nonnegative common contraction $\alpha a_i$ at $r = r_b$, and extending continuously to $\max_i|\lambda_i - 1/5| \le (R^2 - r_b)/20$ (plus explicit bands up to $\varepsilon = 0.008$ in Theorem 4.5).
   - **Sharp minimum contact weight and axial stability (Proposition 4.9 & Proposition 4.11):** Proves the sharp lower bound $\lambda_i \ge h_*/(R + h_*)$ ($h_* = \sqrt{r - 3/8}$), with equality forcing a regular tetrahedron plus axial fifth contact, shows $d_5(X) < 0.95$ across the entire extremal family, and establishes $d_5(X) < 1$ under $0.025$-perturbations of all five contact sites (and whenever $R\ell/(1-\ell) \le 1.0007 h_*$).
   - **Sharp shortest-edge bound and nine-unit-edge family (Theorem 4.8, Proposition 4.9, Corollary 4.10):** Proves $r \le r(s) = (3-s)/(8-3s)$ for any contact edge of squared length $s$, with equality iff the remaining nine edges have unit length, proves $d_5(X) < 0.9999$ across the entire nine-unit-edge family ($< 0.997$ for $s \le 0.15$, $< 0.99$ for $s \ge 0.22$), and extends $d_5(X) < 1$ to the tube $r(s) - r \le 10^{-10}$.
   - **Four-contact and three-contact stability (Proposition 4.3 & Proposition 4.12):** Extends four-contact covers down to $R^2 = 0.37333$ ($d_5(X) < 0.999530$), gives quantitative approximate-tetrahedron criteria, and treats three contacts with large transverse projection.

3. **Sharp obstructions and exact Jung-bound diameter (Section 6 & Theorem 7.1).**
   - Exhibits explicit obstructions for five contact-line ball covers at $r = 4923/12769$, interior Voronoi unit chords on $3/8 < r \le 1079/2837$, a 1,225-point non-5-colorable unit-distance graph inside the centered ten-direction support template (verified by 18,148 RUP steps), and sharp positive/negative ranges for 7-fan and 12-fan systems.
   - Proves that each vertex Voronoi cell of the four-dimensional regular Reuleaux simplex has exact diameter $D_* = (\sqrt{10} - \sqrt{2})/2$, bounding $d_5 \le D_*$ for all unit-diameter completions at Jung's radius.

## Repository Contents

- [`paper/main.tex`](paper/main.tex) and [`paper/main.pdf`](paper/main.pdf) - AMS LaTeX source and compiled PDF manuscript (20 pages).
- [`verify.py`](verify.py) - standalone Python 3 standard-library verifier embedding all 31 verification modules and exact rational certificates (`python3 verify.py` runs all 23 jobs; `python3 verify.py --extract <dir>` unpacks all readable modules and JSON/LRAT data).
- [`CITATION.cff`](CITATION.cff), [`.zenodo.json`](.zenodo.json), and [`LICENSE`](LICENSE) - citation, archive metadata, and CC-BY-4.0 license.

## Reproduction

Compile the manuscript with Tectonic (or standard `pdflatex`):

```bash
tectonic -X compile paper/main.tex
```

Run the complete standalone verification suite (Python 3 standard library only, peak RSS < 85 MiB):

```bash
python3 -B verify.py
```

## Author Contributions and Use of AI

Qian Peng and Peiwei Wu conceived the research program, posed the four-dimensional Borsuk five-partition problem, directed the proof strategy, and take full responsibility for the mathematical content of the paper. AI assistants (Codex and Antigravity) contributed substantially to proof exploration, verification scripting, and manuscript drafting.
