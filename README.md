# Five-partitions of sets in four dimensions with prescribed circumradius

**Authors:** Qian Peng (corresponding author, `qianpeng@student.unimelb.edu.au`, ORCID [0009-0009-2486-2485](https://orcid.org/0009-0009-2486-2485)) and Peiwei Wu (ORCID [0009-0008-3096-1669](https://orcid.org/0009-0008-3096-1669))

**Current release:** `v3.0.0` (31 pages, dated 6 December 2026)  
**PDF:** `paper/main.pdf` (SHA-256 `12d217b0ebb8022d62003ead66c83a0d7b843b8c2ad67fb811541db89e2bf0bc`)

## Main results

Let $X \subset \mathbb{R}^4$ be a bounded set of diameter $1$ with minimum enclosing radius $R$, and write $r = R^2$. Using exact integer and rational polyhedral certificates (Theorem 1.1, Theorem 2.1, Proposition 4.7), we establish:

| Diameter bound on all 5 parts | Small circumradius (strict upper bound) | Large squared circumradius (included lower bound) |
| --- | --- | --- |
| `< 1` | $R < \sqrt{308380302400000000000000 / 999987371290886611946347} \approx 0.5553235065$ | **$R^2 \ge 187/500 = 0.374$** |
| `< 0.99` | $R < \sqrt{364031222500 / 1209964837267} \approx 0.5485079699$ | **$R^2 \ge 189/500 = 0.378$** |

- **Complete closure of the forced five-contact interval & push below `3/8`:** The unit-diameter right threshold drops by `0.0055` from `v2.0.0` (`759/2000 = 0.3795`) and by `19/4000 = 0.00475` below the directed floating-point interval bound `303/800 = 0.37875` reported by ProofAtlas, covering the entire forced five-contact range $r > 3/8$, the exact endpoint $r = 3/8$ with all admissible weights and edge lengths, and both four- and five-contact configurations down to $r = 187/500 = 0.374$.
- **Direct contact-lens partition:** The proof tests the five reflected facet cones of a contact simplex first (proving a sharp single-cone limit $5/2 - 3\sqrt{2}/2 \approx 0.37867966$). Whenever a facet fails every edge-deficit test, its four sites define a tetrahedral polar frame in which an affine cut in face height and three ordered horizontal coordinate gaps carves out a central fifth piece, and the largest horizontal coordinate assigns the remaining four pieces. Across four closed bands plus two pure-cone comparisons, the certificate covers 40 graph cases, 35 height intervals, 26,877 cone vertices, and 11,712 chamber vertices (separate from the inherited five-open-ball certificate for $r \ge 0.3795$).
- **Open scope:** The unrestricted four-dimensional Borsuk number remains open; the unresolved circumradius interval is $0.5553235065\ldots \le R < \sqrt{187/500} \approx 0.6115553941$.

## Standalone verification

`verify.py` is a single-file Python 3 standard-library verifier (optional `--extract DIR` unpacks all embedded sources and rational certificates). Run:

```bash
python3 -B verify.py
```

All **160/160** verification jobs pass with at most 2 concurrent children and peak child RSS ~57.3 MiB (~60.1 MB).

## Author contributions and use of AI

Qian Peng and Peiwei Wu conceived the research program, posed the four-dimensional Borsuk five-partition problem, directed the proof strategy, and take responsibility for the content of the paper. AI assistants (Codex and Antigravity) contributed to proof exploration, verification scripting, and manuscript drafting.
