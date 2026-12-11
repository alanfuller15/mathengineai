# Sharpness at exact minimum degree one third
Private addendum to V243, 11 December 2026.

The coefficient 1/50 is asymptotically sharp among general triangle-free
graphs with minimum degree **exactly** n/3, even restricting to even order.
For every integer k≥1 there is a graph on n=30k vertices in that class
whose minimum number of edges in a half is exactly 18k²−2k; normalized
by n² this is 1/50−1/(15n).

**Construction.** Take the balanced C5 blow-up with classes A0,…,A4 of
size 6k. Pick v in A0 and delete its edges to a chosen 2k vertices of
A1. The degrees are 10k at v, 12k−1 at those 2k vertices, and 12k
elsewhere. Triangle-freeness is inherited.

**Lower bound in the balanced host.** The edge count for a half with
class counts x_i is Σ_i x_i x_(i+1), cyclically. The constraints are
0≤x_i≤6k and Σ_i x_i=15k. If two counts are interior, move equal mass
from one to the other along the feasible interval. The cost is affine
if their classes are nonadjacent and concave if adjacent. So at least
one endpoint does not increase cost and makes another count integral
at its bound. Repeat until at most one count is interior. The resulting
counts consist of two full classes and one class of size 3k. The three
occupied classes cannot be independent in C5, and any edge between
them contributes at least (6k)(3k)=18k². This argument applies to
fractional counts as well as integer counts.

**Equality after deletion.** A half can lose at most 2k edges. Taking
A0 and A3 in full and 3k vertices of A1, including the 2k nonneighbors
of v, attains 18k²−2k. The same minimum holds for fractional halves:
deleting 2k edges removes at most 2k from the unnormalized cost when
each vertex quota is in [0,1], and the integer half attains the bound.

**Scope.** The graph is not saturated (each deleted edge can be restored),
and its independence number is 12k: the union of A0 and A3 attains it.
An independent set not containing v lies in at most two classes of the
original blow-up. An independent set containing v and meeting A1 can
only use the deleted neighbors there, cannot use A2 or A4, and if it
also uses A3 then its A0 part is just v. In particular its size is at
most max(6k+2k,1+2k+6k)≤12k. Thus the example has α/n=2/5. This is a
supremum statement for the general exact-degree boundary, not a claim
of finite attainment there. It does not determine sharpness for
saturated hosts with α/n<2/5, for stacks, or at the E54 endpoint.
No claim of bibliographic novelty is made.

**Replay.** Run `sh verify.sh`. The finite checks below are regression
tests of the construction, not the proof for all k.
