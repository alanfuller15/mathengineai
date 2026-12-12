# Sparse-half boundary: state after V288

The [V243 boundary theorem](SPARSE_HALF_BOUNDARY.md) gives a fractional half of edge cost at most $1/50$ at minimum weighted degree $1/3$. It covers both ladder families at every rank. The results below improve the bound on parts of that domain. The theorem and its [V243 replay release](https://github.com/alanfuller15/mathengineai/releases/tag/v243) are unchanged.

## Strict bounds for the two ladder families

- **Low parity:** V247 gives a bound of $1991/100000=0.01991$ at every rank in its scope.
- **High parity:** V253 gives a bound of $199999/10000000=0.0199999$ for every rank $k\ge34$. V254 extends that bound to ranks $26\le k\le33$ for both the single- and double-split ladders.
- **Still open in the strict follow-up:** high-parity ranks $2\le k\le25$. The original non-strict bound applies there.

V250 shows that the worst parameter point for the earlier degree-load bound is realizable, but a different half at that point costs less than $0.0193$. The later proofs use actual shell prices. V254 switches which core color it takes in full and credits the edges removed when trimming the initial plan. Its exact rational cover has 817 leaves, checked separately from the host controls.

These findings do not settle the sharp constant or characterize equality for saturated hosts with independence mass below $2/5$. This work is computer-assisted and has not been peer reviewed.

## Replay

Download [the V254 replay ZIP](V254_Ladder_Endpoint_Switch.zip), extract it to a fresh directory, and run `bash verify.sh`. The archive includes the predecessor packets for the strict ladder bounds.

SHA-256: `0df7925eca0bde56c5d2641ac8335384dff003770a4539b94546f97f7ec1d160`.

## V255: strict bounds at every rank

The [V255 proof and exact replay](https://github.com/alanfuller15/mathengineai/releases/tag/v255) supersede the remaining-ranks list above. Under the degree and independence hypotheses in the proof, both ladder families have a fractional half of cost at most $1997/100000=0.01997$ for every rank $k\ge2$. The proof uses the original shell capacities, with a separate ranked refill for the rank-two single-split case. The V243 theorem and release are unchanged.

## Uniform gap below independence 2/5 (V262–V268)

**Theorem (computer-assisted, not peer reviewed).** Let $\gamma=7/40{,}000{,}000{,}000$. If a weighted triangle-free graph has every positive-weight degree at least $1/3$ and independence mass below $2/5$, it has a fractional half of cost at most $1/50-\gamma$. No saturation hypothesis is needed. In edge counts: a triangle-free graph with $\delta(G)\ge n/3$ and $\alpha(G)<2n/5$ has $\lfloor n/2\rfloor$ vertices spanning at most $(1/50-\gamma)n^2$ edges.

- **Assembly (V267).** Every branch of the V243 dispatch carries an explicit margin: Andrásfai hosts $968/50625$ (V262), Vega hosts $3313/165888$ (V263–V264), Chvátal locks $40373/2073600$, both ladders $1997/100000$ (V255), and the ordered three-colourable branches (V265–V267). The binding case is the consecutive no-partial two-tier placement.
- **Without saturation (V268).** If saturation raises the minimum degree above $1/3$, the Łuczak–Polcyn–Reiher classification gives an Andrásfai or Vega blow-up, whose caps are stronger.
- **Jump.** The supremum under an independence cap $\alpha\le a$ equals $1/50$ at $a=2/5$ (the deleted-edge pentagon sequence) but its left limit is at most $1/50-\gamma$. The saturated supremum at $a=2/5$ and the optimal gap remain open.

## Exploratory work at minimum degree 3/10 (no general theorem)

- **Clebsch template (V257).** Every Clebsch blow-up with all fibers present and degree floor $3/10$ has a half of cost at most $3/160$, via degree extremes and symmetry averaging.
- **Template transfer (V258).** The same method closes 144 of 151 vertex-transitive triangle-free templates through order 24 at floor $3/10$. Full-fiber Hajnal templates have an independent half (cost zero) at degree floor $3/11$ for $m\ge3$, and at $1/4$ when $m\ge4$ and $N>2m$.
- **Two near-equality neighborhoods (V259, V261).** Near the balanced pentagon and near balanced Petersen, saturated hosts at exact degree $3/10$ with independence below $2/5$ approach $1/50$. On the local Petersen–star template the slope in the independence deficit is exactly $-1/30$.
- **Flag-selector route (V262, V269–V270): closed.** The two-neighborhood proxy is sharp at Clebsch ($27/1024$); unconditioned roots fail through twin collisions in blow-ups; fixed four-root plans on induced-matching or path roots fail on the controls; two-comparison decision lists fail a frozen holdout. These are obstructions to specific selector objectives, not counterexamples.

## Frame reduction at minimum degree 3/10 (V271–V286)

- **Routing.** For saturated hosts, failing the Andrásfai (BMRS) gate is equivalent to containing an induced hexagon (Brandt; Bodirsky–Guzmán-Pro), and in a saturated host an induced hexagon yields an induced $K_1+2K_2$. The census of 357 saturated records agrees. Each induced hexagon has a common neighbor for each opposite pair; these three witnesses span zero, one or two edges. Two edges give $S_9$, the Petersen graph with one edge contracted, which is the obstruction in Brandt's theorem at minimum degree $n/3$.
- **Petersen branch, proved (V278).** A saturated weighted triangle-free host with minimum degree at least $3/10$ that contains an induced Petersen graph but no induced $S_9$ is a balanced Petersen blow-up, so its independence mass is $2/5$ and Razborov's theorem applies.
- **Partial results.** A Petersen-frame branch closes under trace conditions (V272); the empty- and one-edge-witness seeds are excluded on all supports in the pilot through order 19 (V279); saturation-aware branching, an exact SAT–LP solver with LRAT and Farkas certificates, and generated small-pattern degree cuts exclude many panel states over their whole weight domains (V280–V284).
- **Endpoint-conditioned saturation (V287–V288).** Requiring saturation at the endpoints of actual edges, not only at type representatives, excluded the V286 survivor at every weighting (a forced triangle) and rejects most earlier solver proposals. A matched rerun under the same frozen cap still reached a new relaxation survivor (not a counterexample) by call 24, so the lane was stopped.
- **Stopped (V286).** A frozen two-packet budget for the full one-edge seed ended with one sampled panel state still open. The empty- and one-edge-witness seeds, and so an extension of Brandt's theorem to $3n/10$, remain open. No sparse-half theorem at $3/10$ is claimed.

Replay ZIPs for V257–V288 are held privately pending a release.
