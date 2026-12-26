# A finite opportunity with a uniform chance of surrounding the slow type

Take red of rate one and blue of rate $\lambda>1$. The argument in this file only uses the two unconditional estimates in [paths.md](paths.md). It works in dimension $d\ge2$.

## 1. A condition on the current state

Fix $1/\lambda<\eta<1$, a sufficiently large $R$ and any finite integer $M$. Suppose the present occupied sets are finite, with red set $W\ne\varnothing$. Suppose there are a blue vertex $x$, a lattice vertex $y$, and a $\mu$-unit vector $v$ such that

* a path of at most $M$ edges from $x$ to $y$ avoids $W$,
* the entire ray satisfies
$$
 \operatorname{dist}_\mu(y+s v,W)\ \ge\ R+\eta s \qquad(s\ge0).
 \tag{6}
$$

From any such state the probability that red occupies only finitely many sites in total is at least a constant $a(\lambda,\eta,R,M,d)>0$. In particular the constant does not depend on the diameter or geometry of $W$. The state space of finite configurations is countable, so one can simply use one choice of witnesses per qualifying state.

Start the clock again at zero. By the Markov property one can use independent new rate-one exponential arrays for red and blue, dividing the second array by $\lambda$ for blue travel. This realizes the rates by starting the corresponding clock when an edge is first exposed to a vacant neighbor. Write $T_r,T_b$ for the **undivided** one-color distances in these arrays. Unopposed red times from $W$ lower bound actual red arrival times. If a route from a blue site reaches each successive site strictly before those lower bounds, then blue owns every site on the route by the prescribed times. Earlier blue occupations only help, by induction along the route.

We first show that with probability at least $1/2$ there is a finite shell surrounding $W$ and for each site of that shell a route from $y$, departing at time one, beating the unopposed red times on all its vertices including $y$. This is an event increasing in the red weights and decreasing in the blue weights. After proving it we can additionally force the initial path in the first bullet to be traversable by blue by time one. Indeed choose a simple such path and condition all red weights incident to it to be greater than two and all undivided blue weights along it to be at most $\lambda/(M+1)$. There are at most $2d(M+1)$ red and $M$ blue constraints, so their probability has a uniform positive lower bound. By coupling each variable through its uniform quantile, conditioning can only improve the shell event. Now $y$ is blue by time one and every shell site eventually belongs to blue. A nearest-neighbor red infection from $W$ can never cross that shell.

## 2. Routes reaching a shell

Work on the event that $y$ is good at threshold $R$ for both new arrays, with probability at least $1/2$ for all large dyadic $R$ by [paths.md](paths.md). Choose $h\in(0,1/10)$ small enough that
$$
 (1+3h)(1+h)/\lambda + 20h < \eta .
 \tag{7}
$$
Increase $R$ as necessary, keeping the constants independent of the current occupied sets. Put $D=\max_{w\in W}\mu(w-y)$. We construct routes centered on the ray until they are so far away that they can turn to any final direction. The intended continuous centers $c(r)$, parametrized by radius $r\ge0$, satisfy
$$
 \mu(c(r)-y)=r,\qquad
 \operatorname{dist}_\mu(c(r),W)\ge R+\eta r,\qquad
 \mu(c(r')-c(r))\le(1+h)|r'-r| .
 \tag{8}
$$

To see this take $L> (D+R)/(1-\eta)$ and use $c(r)=y+r v$ up to $L$. Beyond $L$ every direction satisfies the middle inequality by the reverse triangle inequality. Given any final direction $u$, join $v$ to $u$ on the $\mu$-unit sphere by a path of norm length at most a fixed $C_d$ (depending on the norm). For instance normalize a Euclidean great-circle arc by $\mu$, a Lipschitz operation on the Euclidean unit sphere. Follow that path with speed at most $h$ in the parameter $\log(r/L)$ and remain at $u$ after reaching it. Multiplying the direction by $r$ and adding $y$ gives (8) by integration. This is the only use of $d\ge2$ in constructing the routes.

Take $A>L\exp(C_d/h)$ and the shell of all lattice $z$ with $A\le\mu(z-y)\le A+C_*$, where $C_*$ is larger than the maximum norm of a lattice step. It separates $W$ from infinity. Use (8) for each final direction $(z-y)/\mu(z-y)$ up to radius $r_*=\mu(z-y)$. Starting with $r=0$, take successive radii
$$
 r'=\min\{r_*,r+h(R+r)\}.
$$
Join the rounded centers by blue geodesics in the new undivided array. Their successive costs are at most
$$
 (1+h)(r'-r)+C+2(R+r)^{3/4}
 \ \le\ (1+2h)h(R+r)
$$
by [(3)](geometry.md) and large $R$. These bounds apply also to the last shortened step. Each point $p$ on such a geodesic satisfies $\mu(p-c(r))\le 4h(R+r)$. Otherwise apply (3) from the starting vertex to the first vertex beyond that distance, still within radius $10(R+r)$ of $y$, to contradict the cost bound.

At any such point, the total blue time including the initial unit of time is at most
$$
 1+\lambda^{-1}(1+2h)\big(r+h(R+r)\big).
$$
All previous radial steps have their full lengths, so this follows by summation. For red, $\mu(p-w)\ge R+\eta r-4h(R+r)$ for every $w\in W$. Apply (3) at scale $b=\max\{R+r,\mu(p-w)\}$. Both endpoints are within radius $10b$ of $y$, so
$$
 T_r(w,p)\ge\mu(p-w)-2b^{3/4}
             \ge R+\eta r-5h(R+r)
$$
for large $R$. For $\mu(p-w)>R+r$ use monotonicity of $b-2b^{3/4}$ at these scales. The last bound is strictly greater than the blue time by (7). Thus the chosen paths work for the entire shell on a single good event. This proves the claimed probability.
