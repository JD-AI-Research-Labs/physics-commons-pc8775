# Good sites along all long paths

Consider nearest-neighbor first-passage percolation on $\mathbb Z^d$, $d\ge2$, with independent rate-one exponentials on the unoriented edges. Its distance is $T$ and its time norm is $\mu$. We only need estimates with room in the exponent. The following two inputs are unconditional for these laws.

* Uniformly for $\|x\|_1\ge2$, $\Pr(|T(0,x)-\mathbb E T(0,x)|>u\sqrt{\|x\|_1})\le C e^{-cu}$ for $u\ge0$. See [Auffinger, Damron and Hanson, Theorem 3.11](https://arxiv.org/pdf/1511.03262#page=47), which has an additional logarithmic improvement.
* $\mathbb E T(0,x)-\mu(x)=O(\sqrt{\|x\|_1\log(2+\|x\|_1)})$ uniformly as $\|x\|_1\to\infty$. See [the mean-ball estimate (3.24)](https://arxiv.org/pdf/1511.03262#page=58), taking the enclosing radius to be $\mu(x)+C\sqrt{\mu(x)\log(2+\mu(x))}$ for the upper bound. The lower bound is subadditivity.

Passage times between neighbors have a rate-one exponential upper bound in stochastic order. All metric minima exist almost surely. From each fixed vertex the probability of some simple $k$-edge path costing at most $t$ is at most $(2d)^kt^k/k!$, by integrating the edge densities over a simplex. So each bounded time admits only finitely many candidate paths, simultaneously for all vertices. The same count with rate $\lambda$ bounds the speed of the two-type process in the sense of nonexplosion.

**Claim.** For every sufficiently large dyadic $R$, almost surely every sufficiently long simple path starting at a prescribed vertex has at least half its sites good in the sense of [(3)](geometry.md). Also the probability a specified site is good tends to one as $R\to\infty$.

First test all lattice pairs in the $\mu$-ball of radius $10L$ about a given site $y$ at dyadic $L\ge R$, with tolerance $L^{3/4}$. Passing these tests suffices for (3), by rounding $r$ up to the next dyadic value. We use a local sufficient test. Restrict paths to the ball of radius $100L$, check the same inequalities for restricted distances and also check that from the radius-$10L$ ball the restricted time to the internal vertex boundary of the larger ball is greater than $30L$. On success the pair distances agree with the unrestricted ones. By the two inputs and a union bound, unrestricted pair distances throughout the larger ball are within $L^{3/4}$ of their norms except with probability
$$
 p_L\le C e^{-c L^{1/4}} .
$$
On this event of metric accuracy, reaching the internal boundary from the smaller ball costs more than $30L$ even unrestricted, so the local test succeeds. Thus its failure probability also satisfies the displayed upper bound. Failures are independent on lists of sites at pairwise $\ell^1$ distances exceeding $C_0 L$, for a fixed $C_0$. This proves the single-site assertion.

Take paths of $n$ edges starting at the prescribed vertex. If some simple path meets at least $n L^{-2}$ failed sites at scale $L$, one can greedily choose a separated sublist of size $k=\lceil c_0 n L^{-d-2}\rceil$, since each choice discards at most $C L^d$ sites. For large $n,L$ we have $1\le k\le n$. In visiting order the sites $z_i$ of such a list satisfy $\sum_{i=1}^k\|z_i-z_{i-1}\|_1\le n$ with $z_0$ the start. The number of lists is at most
$$
 e^k\left(\sum_{z\in\mathbb Z^d}e^{-(k/n)\|z\|_1}\right)^k
 \le (C(n/k)^d)^k .
$$
Apply independence before dropping the separation condition from the count. The probability of such a list is at most
$$
 (C L^{d(d+2)}p_L)^k \le 2^{-k}
$$
for $R$ large. Sum for dyadic $L\le n^{1/(2d+4)}$, where $k\ge c_0\sqrt n$. For larger dyadic $L$, simply sum $C n^d p_L$ over the scales, covering all possible sites of the paths. These bounds are summable over $n$. By Borel–Cantelli, eventually each path has fewer than $n\sum_{L\ge R}L^{-2}<n/2$ possibly bad sites. This proves the claim without any independence assumption between the path and the edge weights.
