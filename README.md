# Five-partitions of sets in four dimensions with prescribed circumradius

**Authors:** Qian Peng (corresponding author, `qianpeng@student.unimelb.edu.au`, ORCID [0009-0009-2486-2485](https://orcid.org/0009-0009-2486-2485)) and Peiwei Wu (ORCID [0009-0008-3096-1669](https://orcid.org/0009-0008-3096-1669))

**Version 3.1.0**, local candidate dated 7 December 2026. The [32-page paper](paper/main.pdf) has SHA-256 `bcc8a0eb204551e8e80115e83efd49091418cf1534d0e503af5b1c3e4bb201a3`. The previous published version is [3.0.0 on Zenodo](https://doi.org/10.5281/zenodo.24895333).

## Main results

Let $X\subset\mathbb R^4$ have diameter one and minimum enclosing radius $R$. Write $r=R^2$. Theorem 1.1 gives five parts in each of the following closed ranges.

| Diameter of every part | Small circumradius | Large squared circumradius |
| --- | --- | --- |
| $<1$ | $R\le0.5553235072$ | $r\ge3739/10000=0.3739$ |
| $<0.99$ | $R\le0.5485079705$ | $r\ge189/500=0.378$ |

The large-radius construction partitions the full intersection of the enclosing ball with the unit balls about the contacts. Five contacts are forced for $r>3/8$. At $r=3/8$ both four- and five-contact minimal representations occur. The theorem covers both cases there and down to $r=0.3739$. The difference from the directed-interval endpoint $303/800$ that ProofAtlas v4, BP4-T23 reports is $97/20000=0.00485$. [ProofAtlas record](https://www.proofatlas.ai/collaboration/borsuk-problem-r4/)

The first test uses cones on the reflected facets of a contact simplex. A facet that fails its edge-deficit comparisons supplies four sites for a different partition of the lens. An affine cut in face height and ordered coordinate gaps selects a central piece. The largest horizontal coordinate selects one of four peripheral pieces. On $[0.3739,0.374]$ the largest squared-diameter bound is $0.999958848$ (rounded upward), attained by the central comparison for $1/8\le h\le13/100$. In the four-contact case the total squared-edge deficit is at most $27500/1534637<0.01792$.

Two obstructions have different scopes. On $[0.3738,0.374]$ the same outer polytope contains a central vertex more than unit distance from its reversed copy. At $r=0.373$ a realizable facet with just one edge deficit $0.133$ has an interior unit chord. A separate regular-tetrahedron construction gives an interior unit chord for $3/8<r<r_*=(5-3\sqrt2)/2$ and a closed-cone unit chord at $r_*$. Pure-cone sufficiency starts at $18933983/50000000$. The intervening gap in the pure-cone criterion is approximately $3.56\times10^{-9}$.

The small-radius bounds use the exact outward offset of every spherical tangent plane and include both previous extrapolation endpoints. The two sufficient ranges for diameter below one leave $0.5553235072<R<\sqrt{0.3739}$ between them. The unrestricted four-dimensional Borsuk problem remains open.

## Standalone verification

Run the embedded Python 3 standard-library verifier from the repository root.

```bash
python3 -B verify.py
```

All 162 jobs passed with at most two simultaneous workers. The largest worker used 55,853,056 bytes of resident memory. For the five mixed radius bands the verifier checks 50 graph patterns and 51 height intervals. Including the two pure-cone comparisons gives 33,537 cone vertices and 17,439 chamber vertices. Each mixed-band check prints both worst bounds and their attaining cases. The edge-direction check certifies nonempty vertex lists. Halfspace clipping also certifies empty polytopes.

To inspect the coefficients and Python sources, run `python3 -B verify.py --extract DIR` with an empty directory. To reproduce the PDF with Tectonic, run `SOURCE_DATE_EPOCH=1796601600 FORCE_SOURCE_DATE=1 tectonic paper/main.tex`.

## Author contributions and use of AI

Qian Peng and Peiwei Wu conceived the research program, formulated the prescribed-circumradius and contact-lens questions studied here, directed the proof strategy, and take responsibility for the content of the paper. AI assistants (Codex and Antigravity) contributed to proof exploration, verification scripting, and manuscript drafting.
