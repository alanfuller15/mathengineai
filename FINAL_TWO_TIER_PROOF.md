# V243: reversal averaging for the final two-tier branch

## Hypotheses and result
Consider an ordered separated two-light-tight-tier saturated
three-colourable positive host of total mass one with
3/50≤η=α−1/3<1/15. Normalize every mass and rank by η, writing
N=1/η. Let A be a tier of smaller half-width spread (ties arbitrary).
Compare the order starting at A with the reversed order starting at
the same A. If both dummy windows are no-partial and both true signed
moves in each orientation are owned by their crossing singleton
block, the mean of the two genuine six-plan costs is at most 1/50.
The words, ranks and physical lengths need not be the same. With
audited earlier cases, the result finishes the separated two-tier
branch. The boundary composition is stated separately from this lemma.

## Equivalence of orders and absolute cuts
In the order starting before A, proper colour i has initial shifted
rank s_i=τ−M_i/2, where τ is A's common midpoint and M is its width
triple. Write C_i for total colour masses in this frame. The V125/V128
terminal rank identity is s_i+C_i=s_(i−1)+N/3 and real half-cut
threshold b_i^−=s_i+N/2−C_(i+1)=τ+N/6−M_(i+1)/2.
Moving the full A from head to tail and cycling its colours by +1 is
a legal rotation of the ordered graph (old earlier-later colour
difference 1 is equivalent to new earlier-later difference 1).
Then reverse all blocks and negate all colour labels (reverse the
labels on each six-cycle likewise). This preserves the interblock
adjacency predicate and returns the same physical A to the first
position, so it is still a minimum-spread tier. Reversal preserves
the set of six genuine whole-colour plus ranked greedy refill costs:
either compute on the unchanged graph after relabelling, or use the
complementary colour-prefix expression for the reversed order.

In original absolute coordinates of the unchanged suffix after A,
the after-A rotation has cutoff b_i^+=b_i^−+M_(i+1)
(the common translation −sum M/3 is removed from all ranks).
If m=median M, the two dummy levels and true displacements are
c_−=τ+N/6−m/2, c_+=τ+N/6+m/2, and
b_i^−−c_−=−Δ_i, b_i^+−c_+=Δ_i,
where Δ_i=(M_(i+1)−m)/2. Let d=max Δ_i and r=−min Δ_i,
so d,r≥0, e=d+r and Σ Δ_i=d−r. The common quadratic rebate
is P=d²+dr+r². All the signed intervals are in this same physical
unwrapped suffix. Indeed b_i^− is higher than the post-A rank
τ+M_i/2 by the width-pair bound; b_i^+ is lower than the wrapped
A-entry rank τ+N/3−M_(i−1)/2 by the same bound. For the dummy
levels the corresponding all-coordinate comparisons use
m+max M<N/3. These strict comparisons follow from light tier mass
≤11N/30 and half-spread e≤1 (at α<2/5, in original masses).

## Average normalized costs
For either orientation the exact charged bracket above η/2 in the
six-plan identity is
Q_±=K_±+I_±−P−(T_A+T_B+D_all)/2.
Here T_A,T_B are actual normalized tier masses; D_all is the
total singleton height deficit on the original graph; the six-plan
mean equals 1/72+(η/2+η² Q_±)/6. I_± is the sum of true signed
integrals from that dummy to the three actual true cutoffs. In the
aligned absolute physical before/after-A frames, the common
translations cancel in G'_i(x)=sum of other midpoint ranks−2x.
The dummies both lie in singleton triplets X,Y,Z in their respective
physical active runs. For each orientation, use u,v,a,b,H=u+v,
where X ends v above the dummy and Z starts u below, and
K=3uv+av+bu. By V122/V221 the actual total reserve satisfies
(T_A+T_B+D_all)/2 ≥ H+(T_A+T_B)/4: active variation pays H after
the two facing seam debits, each at most its tier's quarter mass;
inactive singleton deficit is nonnegative. It follows also with
average (H_−+H_+)/2, just by averaging these two inequalities.
No physical deficit or tier surplus is charged twice. Moreover
T_A=3m+2(d−r), T_B≥2(d+r), so (T_A+T_B)/4≥3m/4+d.

Let p_i^± be the derivative of G_i at each dummy on its actual
owning singleton side. Both actual signed moves are within their
own crossing blocks, so
I_−=Σ(−p_i^− Δ_i−Δ_i²), I_+=Σ(p_i^+ Δ_i−Δ_i²).
For each i set J_i=p_i^+−p_i^−+2m. The sum of the two other
midpoint ranks in its owning block is nondecreasing along the
unwrapped order of actual blocks, including through the second tier.
Hence J_i≥0 and J_i≤6+2m from p_i^±∈[−3,3].
Only Δ=d can be positive; the negative Δ=−r helps in a J term.
Thus the average signed integral minus rebate is bounded by
−m(d−r)+(6+2m)d/2−(2d²+dr+2r²)
=3d+mr−(2d²+dr+2r²).

If the triplet is the same at both dummies, all J_i=0. Here K(d)
along the common triplet has quadratic coefficient −3, so
average K=K((c_−+c_+)/2)−3m²/4, with K(mid)−H≤3/4.
Extra reserve beyond H may be omitted. Complete the square:
m(r−d)−3m²/4≤(r−d)²/3≤2d²+dr+2r².
The average Q is at most 3/4 in this case.

If the triplets differ, put x=v_− and y=u_+. The end of the old
X block is at most the beginning of the new Z block. If they are
in the same singleton run, the old X ends at the start of the
next same-colour singleton (three positions later), and the new
Z is at least that far in the run. The consecutive actual start
ranks are nondecreasing there by the rank height identity
R_(j+1)−R_j=h_(j−1)≥0. If the triplets are in different runs,
the old X ends no later than the second tier's start in its colour,
and the new Z starts no earlier than that tier's end in its colour;
both are ordered by the common second-tier midpoint. Hence
x+y≤c_+−c_−=m. At either dummy K−H≤3uv, so the averaged local
charge after the H credit is ≤1.5(x+y)−.75(x+y)². For m≤1 this
is at most 1.5m−.75m². For m≥1 use the universal separate cap
3/4 at each dummy.

Now subtract the extra 3m/4+d reserve and use the signed bound.
For 0≤m≤1 the result is
.75m−.75m²+2d+mr−2d²−dr−2r²
≤.5+.75m−.625m²≤29/40.
For m≥1 it is at most
1.25−.75m+.125m²≤5/8,
because m≤T_A/2≤55/18 and the quadratic is convex with both
endpoints ≤5/8. These bounds use 2d−2d²≤1/2, mr−2r²≤m²/8.
Thus both cases give average actual Q≤3/4. Since
1/72+(η/2+3η²/4)/6≤1/50, at least one of the twelve genuine
plans has the required cost on the original weighted graph.

## Closing cutoff charts and composition
At rank ties use the closed adjacent chart inequalities at the
actual exact median (not a claim of weight perturbations meeting
all constraints). The earlier V211/V242/V234 packets supply the
common-tier, solely-partial and true positive-spill closures
with their closed clipping limits. A zero shift contributes no
price and may use either adjacent side; if the price has a jump
use the actual owning side for every nonzero shift. In the
both-owned comparison the physical dummy levels are distinct because
A is positive and m>0. The selected physical owner order is monotone,
including the admissible one-sided charts at singleton seams. If a positive-length
transfer must leave either chosen owner, use the genuine
no-partial spill route instead. The final independent tie audit
is part of the proof assembly.

For the user's remaining class choose the same minimum-spread A
in both reversal orientations. Its width inequalities force A
out of both cut windows. The other tier is common dummy, sole
partial, or outside the dummy window. The first two cases
route to existing all-order V211/V242. If both are outside and
one orientation has an actual spill, route to V234. Otherwise
both are owned and the just-proved reversal inequality applies.
None of these uses V237's unrestricted split rotation or an
arbitrary half on a compressed graph. Combine with V213 for
consecutive tiers, V231 for one tier, and the separately
audited lower/other-colour/heavy/many-tier gates to reach the
weighted minimum-degree-one-third boundary statement.
