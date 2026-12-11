# Sparse halves at minimum degree one third

**The boundary theorem.** Let G be a finite triangle-free graph, with
nonnegative vertex masses of sum one, in which every positive-mass vertex
has weighted degree at least 1/3. There is a fractional half of cost
at most 1/50: masses 0≤x_v≤w_v of sum 1/2 with
Σ_{uv∈E(G)} x_u x_v≤1/50, counting unordered edges once.

Consequently a triangle-free n-vertex graph of minimum degree at least
n/3 has a floor(n/2)-vertex set inducing at most n²/50 edges. This does
not settle the sparse-half conjecture without its degree hypothesis.
The result at independence mass exactly 1/3 is stronger (sharp 1/54,
V200). The coefficient 1/50 is asymptotically sharp at exact degree n/3; see [the sharpness addendum](EXACT_DEGREE_SHARPNESS.md).

## 1. Reductions and outside theorems

Delete zero masses. Saturate by adding triangle-free edges. Every new
half is at least as expensive in the saturated graph as it was
originally. Next merge equal open neighborhoods. A twin class is
independent, interclass panels are empty or complete, and the sum of the
quotas in each class exactly preserves cost. Every quotient quota lifts.

Use [Bispo–Mendonça–Mota](https://arxiv.org/abs/2612.17292v1) for strict
minimum degree **above** 1/3. For rational masses take an even-order
blow-up; for real weights approximate in the open strict region and
pass to a convergent subsequence of halves. If the quotient has any
weighting giving strict degree, first mix the original weighting with
it, then let the mixing coefficient tend to zero. This closes the
tiltable branch. For independence mass at least 2/5, use
[Razborov](https://arxiv.org/abs/2104.09406); in approximating a real
weight at equality, preserve the closed rational halfspace of a
witnessing independent set. The unconditional 27/1024 bound from the
same paper enters the heavy-tier argument, not this theorem's final
cap. The weighted
[Bedenknecht–Mota–Reiher–Schacht](https://arxiv.org/abs/1609.05712)
Andrásfai-homomorphism gate is used explicitly below.
[Łuczak–Polcyn–Reiher](https://arxiv.org/abs/2406.10745) provides the
Andrásfai/Vega structural result under D4; it is not invoked as an
unconditional classification at equality.

## 2. Non-3-colourable and low-alpha cases

The V200 composition closes the complete non-3-colourable branch.
The V187 short-lock reduction gives an exact-twice C6 or uniform induced
Chvátal frame after the locked and non-3-colourable assumptions.
The latter closes by V164. For the former the all-order rank
classification in V200 routes to V180 (single-split ladders) or V192
(double-split); these half bounds cover all legal weights, not just the
weights in the censuses. The theorem does not rely on a prediction
about counts modulo three.

In the 3-colourable case use the positive ordered singleton/hexagon
representation (V116–V117, separately audited). An all-singleton word
is Andrásfai-homomorphic. V117–V118 close any tier of mass at least
11/30. V209 and its predecessors cover all 3-colourable hosts with
independence mass at most 59/150. Thus it suffices to consider
3/50<η=α−1/3<1/15 and strictly light tiers.

## 3. The high-alpha ordered case

- One tier: V231 and its two companion congruence cases cover all
  physical singleton lengths.
- Three tiers: V179 across the whole band. Four or more: V168 through
  1/16 in η; V158 and V166 from 1/16. There is no gap between guards.
- Two tiers with exactly one empty singleton arc: V211/V213. If both
  arcs are empty, the tight-tier seam equalities give A_i+B_i
  constant and B_i+A_(i−1) constant. Subtraction after summing over
  colours shows each width vector constant. The balanced V123 gate
  applies.
- Two tiers with both singleton arcs nonempty: use the same
  minimum-spread physical tier A as the start in each orientation.
  Its width-pair inequality excludes it from either cut window.
  A common dummy tier uses V211; a sole-partial dummy tier uses V242.
  When both dummy windows avoid tiers, route any genuine positive
  spill of a true signed cutoff through V234. If both orientations
  instead keep their true moves inside their crossing singleton
  blocks, use the reversal inequality in [the reversal proof](FINAL_TWO_TIER_PROOF.md). It bounds the
  average of twelve actual halves, with no finite-order truncation.
  At cutoff ties use the closed form from the appropriate side at the
  actual rank, as detailed in [the reversal proof](FINAL_TWO_TIER_PROOF.md) and the independent audit;
  no perturbation of the host's weights is required.

These placements exhaust all numbers of light tiers. In each case at
least one feasible half has cost at most 1/50, and this conclusion
lifts through saturation and the twin quotient.

## 4. Integral halves for a uniform host

With two interior quota coordinates, move equal mass from one to the
other until one hits its bound. Cost is affine on that segment for a
nonedge and concave for an edge. Thus some segment endpoint has cost
no greater than the start. Iterating leaves at most one fractional
coordinate. Under uniform weights it leaves none for even n; for odd
n, drop the one half-vertex. Multiplying the weighted cost by n²
gives the asserted bound for the number of induced edges.

## Proof materials

The original-graph binding, the normalized reversal calculation, the
independent analytic and routing audits, frozen exact checks, and
predecessor packets are in this archive. The proof statements are
universal on their hypotheses. Numerical exploration, SAT catalogue
sizes, coverage percentages and the stress tests are not substitutes
for the geometry and exhaustive case dispatch. Prior packet sections
called “open” are preserved as historical records.

Attribution: Sidorenko's G(6r,r) and the Chvátal graph are existing
examples, not newly constructed. The weighted results and selectors on
their specific scopes are separate from the global boundary conclusion.
The strict theorem is a preprint, not a claim of an independently
published boundary theorem.
