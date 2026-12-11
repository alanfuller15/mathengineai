# mathengineai

Source for the research notes site (intended domain: mathengineai.com).

The site posts results and methods from an independent, AI-assisted project on Erdős's sparse-half conjecture for triangle-free graphs, including the minimum-degree boundary case δ = n/3.

## Layout

| File | Purpose |
|---|---|
| `index.html` | The whole site: one self-contained page, no build step |
| (no CNAME yet) | Add a `CNAME` file containing `mathengineai.com` once the domain is bought and DNS points to GitHub |
| `.nojekyll` | Serve files as-is |

## Publishing

1. Make the repository public (Settings, General, Change visibility).
2. Enable Pages (Settings, Pages, deploy from branch `main`, folder `/`).
3. Point DNS for mathengineai.com at GitHub Pages: four A records 185.199.108.153 through 185.199.111.153, four AAAA records 2606:50c0:8000::153 through 2606:50c0:8003::153, and a CNAME for `www` to `alanfuller15.github.io`.
4. Turn on Enforce HTTPS once the certificate is issued.

## Notes

- The strict case δ > n/3 was published first by Bispo, Mendonça and Mota (arXiv 2612.17292); the site credits them.
- The [V243 public proof and replay release](https://github.com/alanfuller15/mathengineai/releases/tag/v243) includes the full replay ZIP and exact-degree sharpness addendum. See [the boundary theorem](SPARSE_HALF_BOUNDARY.md) and [the final two-tier argument](FINAL_TWO_TIER_PROOF.md). The proofs were independently checked within the project; they are not peer reviewed.

- [Strict ladder follow-up through V254](BOUNDARY_STATE.md), with an exact replay. The V243 boundary theorem is unchanged.
