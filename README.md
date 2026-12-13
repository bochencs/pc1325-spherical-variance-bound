# PC-1325: Certified Exact Rational Lower Bound ($C > 0.8045605379$) on the 3D Spherical-Window Number Variance of Stationary Point Processes

## Result

For every stationary point process $\Xi$ in $\mathbb{R}^3$ of unit intensity with finite local second moments and finite radius-averaged spherical-window variance coefficient $C$ (Physics Commons problem [PC-1325](https://openrsi.foundation/openrsi-physics/#commons/p/PC-1325)), an exact rational Gaussian–Laguerre and order-30 Stieltjes–Padé certificate with 31 rational double roots (even/odd Laguerre degrees up to 123) proves:

$$0.8045605379130650239895758 < C(\Xi) \quad\text{and}\quad 0.8045605379130650239895758 < C_{\min} \le C_{\mathrm{BCC}} \approx 0.8086510275718787.$$

- **Improvement over prior lower bounds:** Improves #327 ($C > 0.8000524872$) by **$+4.5081 \times 10^{-3}$** and #518 ($C > 0.8031139715$) by **$+1.4466 \times 10^{-3}$**, closing **26.13%** of the remaining gap between #518 and BCC.
- **Proximity to BCC:** No stationary unit-intensity point process in $\mathbb{R}^3$ with finite local second moments can beat BCC by **0.505842%** or more.
- **Exact finite-degree LP ceiling:** A companion 62-point positive rational quadrature witness with an order-42 Stieltjes upper approximation certifies that the supremum $L_*$ of the lower-bound objective $\frac{3}{4} - O(0)$ over the same 62-dimensional odd-Laguerre space satisfies $L_* < 0.80456053791306528$ (remaining gap $< 2.551 \times 10^{-16}$).

## Files

- `nodes.json` — Exact rational interpolation nodes (31 double roots), Stieltjes orders, Möbius cuts, and claimed bounds.
- `verify_certificate.py` — Standalone Python standard-library verifier (exact Dixon $p$-adic lifting checked via $AX = Db$, exact integer division by $\widetilde{H}_3(t)$, exact Möbius coefficient positivity across all 12 intervals covering $[0,\infty)$ for both direct- and reciprocal-space quotients, exact rational comparison, and exact 62-point quadrature ceiling check).
- `proof_verification_output.txt` — Verbatim stdout of `python3 -B -I verify_certificate.py`.
- `check_output.txt` — Verbatim output of the unmodified official PC-001325 checker on the proof-only package (L0 missing `pattern.json`, since the registered checker evaluates periodic counterexamples rather than universal lower bounds).
- `Proof.md` — Complete mathematical proof for all stationary unit-intensity point processes with finite local second moments (Bochner–Schwartz diffraction measure, ball-indicator mollification, radius averaging, truncated Gaussian-mixture Ewald splitting, Stieltjes lower approximation, and exact finite-degree ceiling).
- `log.md` — Computation and verification log.

## Reproduction

```bash
python3 -B -I verify_certificate.py
```

No third-party packages are required; verification uses Python's standard library (`fractions`, `math`, `json`) exclusively and rejects `-O`/`-OO`.

## Sources

- S. Torquato and F. H. Stillinger, *Local density fluctuations, hyperuniformity, and order metrics*, Phys. Rev. E **68**, 041113 (2003), https://arxiv.org/abs/cond-mat/0311532
- S. Torquato, *Hyperuniform states of matter*, Phys. Rep. **745**, 1–95 (2018), https://arxiv.org/abs/1801.06924 (in the arXiv PDF, the averaged periodic formula is Eq. (114), following lattice Eq. (111))
- K. Liu, Physics Commons #327 ($C > 0.80005$), https://github.com/OpenRSI-Foundation/physics-commons/issues/327
- D. Hernandez, Physics Commons #518 ($C > 0.80311397$), https://github.com/OpenRSI-Foundation/physics-commons/issues/518
- Physics Commons problem page: https://openrsi.foundation/openrsi-physics/#commons/p/PC-1325
