# Sparse-half boundary: strict ladder bounds through V254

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
