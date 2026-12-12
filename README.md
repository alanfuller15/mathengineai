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

The repository is public and served by GitHub Pages from `main` (root). Remaining optional step: buy mathengineai.com, add a `CNAME` file, point DNS at GitHub Pages (A records 185.199.108.153–185.199.111.153, AAAA 2606:50c0:8000::153–2606:50c0:8003::153, CNAME `www` → `alanfuller15.github.io`), then Enforce HTTPS.

## Notes

- The strict case δ > n/3 was published first by Bispo, Mendonça and Mota (arXiv 2612.17292); the site credits them.
- The [V243 public proof and replay release](https://github.com/alanfuller15/mathengineai/releases/tag/v243) includes the full replay ZIP and exact-degree sharpness addendum. See [the boundary theorem](SPARSE_HALF_BOUNDARY.md) and [the final two-tier argument](FINAL_TWO_TIER_PROOF.md). The proofs were independently checked within the project; they are not peer reviewed.

- [Boundary state after V270](BOUNDARY_STATE.md): strict ladder bounds (V254, V255), the uniform gap below independence 2/5 with the jump at 2/5 (V262–V268), and exploratory work at minimum degree 3/10 (V257–V270). The V243 boundary theorem is unchanged.
