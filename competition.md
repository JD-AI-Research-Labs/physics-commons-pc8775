# From an occupied site to a past opportunity

Take one red seed at zero and one blue seed at a distinct vertex. The rates are one and $\lambda>1$. We prove that almost surely on coexistence **no accumulation direction of blue sites at infinity passes the directional test** in [geometry.md](geometry.md).

## 1. One field for locating opportunities

Use a single rate-one exponential array to realize the process from its two seeds. Whenever an edge first joins an infected site to a vacant site, start its clock with the given weight divided by the rate of the infected endpoint. All such new clocks have the required independent laws, as the weights on these edges have never been used. With $T$ the one-color distance in that same array, put $H(u)=T(0,u)$ and let $b(u)$ denote the time of occupation by either color. Then
$$
 b(u)\le H(u),\qquad b(u)=H(u)\text{ if }u\text{ is red}. \tag{9}
$$
The first inequality follows by following a one-color geodesic, since both rates are at least one. For the second trace red ancestry back to zero. This is the coupling in [Amir, Elboim and Kozma, §2.2](https://arxiv.org/pdf/2611.30382#page=6), valid in any dimension.

The opportunity at integer time $k$ from [escape.md](escape.md) depends only on the current state. For fixed eligible $\eta,R,M$, such opportunities occur at most finitely often on coexistence, almost surely. Indeed, the conditional probability of coexistence given the process history to $k$ converges almost surely to its indicator by martingale convergence. On every state with an opportunity that probability is at most $1-a$ with the **same** $a>0$, by the Markov property. Here the history contains the observations of the occupation process only. The one-color array is used to prove existence of opportunities and is never included in the conditioning. This is why the proof of the escape estimate was free to use fresh independent arrays.

## 2. Turning a ray into an opportunity

Fix a passing direction with neighborhood $U$ and constant $\beta\in(1/\lambda,1)$ as in the ray lemma. Take rational $1/\lambda<\eta<\beta$ and a large dyadic $R$. Let $y\ne0$ be a good blue site with direction $v_y\in U$ and $b(y)\ge 8R+1$. Consider the earlier integer time
$$
 k=\lfloor b(y)-8R\rfloor.
$$
Write $W$ for the red set at $k$. We check both conditions of [escape.md](escape.md).

For $w\in W$ we have $H(w)\le k$ by (9). Hence $T(w,y)\ge8R$. By (3) at scale $R$, $\mu(w-y)\ge7R$ for large $R$. This gives the ray clearance (6) for $0\le s\le R$. For $s\ge R$ put $z=\lfloor y+s v_y\rceil$. Then by (4),
$$
 T(w,z)\ge H(z)-H(w)\ge 8R+\beta s .
$$
If $\mu(w-y-s v_y)< R+\eta s$, (3) at radius $R+s$ bounds the same distance $T(w,z)$ above by $R+\eta s+O(1)+2(R+s)^{3/4}$, a contradiction at large $R$. Thus (6) holds for the whole ray simultaneously.

Trace blue ancestry from its seed to $y$. Let $x$ be the last vertex on that path already occupied at time $k$. The segment from $x$ to $y$ avoids $W$. Every vertex $u$ on the segment **after** $x$ satisfies
$$
 T(u,y)\le\lambda(b(y)-b(u))\le\lambda(8R+1).
$$
By goodness at $y$, applied at scale $\max\{R,\mu(u-y)\}$, all these vertices lie within $\mu$-distance $C_\lambda R$ of $y$. The path is simple, so its segment has at most $M=\lceil C'_\lambda R^d\rceil$ edges for a fixed sufficiently large constant. In particular no bound on the waiting time from $x$ to its successor is required. This completes the opportunity check.

We conclude that almost surely on coexistence there are only finitely many good blue sites in this patch for any fixed sufficiently large $R$. Indeed there are only finitely many eligible times $k$, and the process is nonexplosive. The conclusion holds simultaneously for any countable collection of such patches and thresholds.

## 3. Excluding exceptional stretches of ancestry

Almost surely every sufficiently long simple path of $n$ edges from the blue seed has undivided cost at least $c n$, by the simplex bound in [paths.md](paths.md) and Borel–Cantelli with $2de c<1$. Also $H(y)\le C\mu(y)$ at all sufficiently distant $y$, for instance by a coordinate path, its exponential tail and a summable union bound. Therefore every long blue ancestry path ending at $y$ has
$$
 c n/\lambda\le b(y)\le H(y)\le C\mu(y).
$$
Sites in a bounded set have only finitely many ancestors, so this applies as $n\to\infty$.

For each passing direction choose a smaller open neighborhood whose closure lies inside its ray-lemma patch $U$. Take a countable subcover of the passing directions by these smaller neighborhoods. For a blue endpoint tending to infinity with direction in one fixed smaller neighborhood, the last $\lfloor\delta n\rfloor$ sites of its ancestry have directions in $U$ for some fixed $\delta>0$. Indeed each is at norm distance at most $\delta n$ times the maximum step norm from $y$, and $\mu(y)\ge c' n$. Choose $\delta$ also small enough that these sites all escape to infinity.

By the proof in [paths.md](paths.md), for sufficiently large fixed dyadic $R$, the total number of sites failing goodness on any such path is eventually less than $n\sum_{L\ge R}L^{-2}<\delta n/2$, the sum being dyadic. Thus arbitrarily distant such endpoints would give arbitrarily distant good blue sites in $U$, contrary to §2 on coexistence. Countability now rules out every passing accumulation direction. No branch or future path needs to be selected by the process.
