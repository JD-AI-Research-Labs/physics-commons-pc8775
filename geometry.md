# Which directions allow an outward ray?

Write $\mu$ for the time norm, $\mu^*$ for its dual and $H(x)=T(0,x)$ for the rate-one passage field. A support of a $\mu$-unit vector $v$ means a dual unit vector $p$ with $p(v)=1$. All vector distances below use the relevant norm. Round points to nearest lattice points by a fixed coordinate rule.

## 1. A local condition on either sphere

For $\nu=\mu$ or $\nu=\mu^*$ and a relatively open patch $U$ on its unit sphere, write
$$
 \omega_U(t)=\sup\left\{\nu(u-w):u,w\in U,\quad 1-\nu((u+w)/2)\le t\right\}.
$$
Call $U$ regular if
$$
 \sum_{j\ge0}\omega_U\left(\exp[-(6/5)^j]\right)<\infty .
 \tag{1}
$$
This includes any patch on which the midpoint deficit is bounded below by a positive constant times a fixed positive power of chord length. Write $S_\nu$ for the compact set left after removing all regular patches. For any point $v$ of this sphere write $C_\nu(v)$ for its connected component in $S_\nu$ if it belongs to that set, and $\{v\}$ otherwise. These conventions allow the entire sphere or the empty set as $S_\nu$.

Here is the directional test for the strong-to-weak speed ratio $\lambda>1$. A primal unit vector $v$ passes if at least one of the following holds.

* Every support $q$ of every $u\in C_\mu(v)$ satisfies $q(v)>1/\lambda$.
* For some support $p$ of $v$, every $q\in C_{\mu^*}(p)$ satisfies $q(v)>1/\lambda$.

For example, if the components of either exceptional set all have diameter less than $1-1/\lambda$, every direction passes. Indeed use $q(v)\ge1-\mu(v-u)$ in the first test or $q(v)\ge1-\mu^*(q-p)$ in the second.

**Chain observation.** Consider finite lists of $\nu$-unit vectors with initial points converging to $v$, indexed in a sequence $n\to\infty$. Suppose the midpoint deficits of the successive pairs can be assigned distinct indices $j\ge0$ so that
$$
 1-\nu((u+w)/2)\le \exp[-b_n (6/5)^j],\qquad b_n\to\infty .
 \tag{2}
$$
The indices may be assigned in any order. Any subsequential limit of the terminal points belongs to $C_\nu(v)$.

Indeed join each pair by the radial projection of its chord to the sphere. All points on the chord have norm at least $1-2t$ if the midpoint deficit is $t$, by a supporting functional at the midpoint. The same functional takes values at least $1-2t$ on the projected arc, so **any two** points of that arc have midpoint deficit at most $2t$. Take a subsequential Hausdorff limit of the compact connected traces on the compact sphere. It is connected and contains $v$. If it meets a regular patch $U$, take a small ball about such a meeting point with closure in $U$. Starting from a nearby trace point in that ball, the distance travelled in either direction up to first exit, measured by the sum of endpoint distances of the successive arc pieces, is at most
$$
 \sum_{j\ge0}\omega_U(2\exp[-b_n(6/5)^j])=o(1).
$$
This follows by comparison with tails of (1). Thus no exit is possible and the limit is a singleton. Otherwise the entire limit lies in $S_\nu$, as required.

## 2. Metric estimates at one center

For a fixed large $R$ call a lattice site $y$ good if for every real $r\ge R$ and all $a,b$ with $\mu(a-y),\mu(b-y)\le10r$,
$$
 |T(a,b)-\mu(b-a)|\le 2 r^{3/4}. \tag{3}
$$
[The path estimate](paths.md) shows why even a path chosen using the full environment must encounter such centers.

**Ray lemma.** If $v$ passes, there are a neighborhood $U_v$ on the primal sphere, a constant $\beta>1/\lambda$ and a threshold $R_0$ with the following property. For any $R\ge R_0$, any good $y\ne0$ with $v_y=y/\mu(y)\in U_v$, and every real $s\ge R$,
$$
 H(\lfloor y+s v_y\rceil)-H(y)\ \ge\ \beta s .
 \tag{4}
$$
Here $\lfloor\cdot\rceil$ denotes the stipulated rounding.

We prove the lemma sequentially. Take $R\to\infty$, such good centers with $v_y\to v$, arbitrary $s\ge R$, and put $z=\lfloor y+s v_y\rceil$. Set $r_0=s^{6/5}$ and $D=\mu(z)$. If $D\le r_0$, (3) at radius $2r_0$ gives
$$
 H(z)-H(y)\ge s-O(1)-O(r_0^{3/4})=s-o(s).
$$
Otherwise take a minimizing path from zero to $z$. Following it backwards, mark its first crossings of radii
$$
 r_0,\quad r_1=r_0^{6/5},\quad r_2=r_1^{6/5},\quad\ldots
$$
around $z$ strictly below $D$, and finally mark zero. Radii can overshoot by at most a fixed lattice constant. A repeated last mark can be omitted. For a mark $w_j$ write
$$
 l_j=\mu(z-w_j),\qquad u_j=(z-w_j)/l_j .
$$
End the list with $u_m=z/D$. For consecutive marks take any support $p_{j+1}$ of $u_{j+1}$. The exact geodesic equality between $w_{j+1},w_j,z$, with (3) at radius $2r_j^{6/5}$, gives
$$
 \begin{aligned}
 l_j(1-p_{j+1}(u_j))
 &\le l_j+\mu(w_j-w_{j+1})-l_{j+1}\\
 &\le C r_j^{9/10}.
 \end{aligned}
 \tag{5}
$$
Thus the midpoint deficits of both $u_j,u_{j+1}$ and their arbitrary supports $p_j,p_{j+1}$ are at most $C r_j^{-1/10}$. For the primal pair test by $p_{j+1}$ and for the dual pair by $u_j$. These bounds have form (2) for the lists read from the last mark backwards, with $b_n$ a small constant times $\log s$.

Let $q$ support the direction of $y-w_0$, which differs from $u_0$ by $O(s/r_0)=o(1)$. In the first directional test, any limit of $u_0$ lies in $C_\mu(v)$ by the chain observation. Hence any limiting $q$ supports a member of this component. In the second test, the designated support $p$ of $v$ and $p_m$ have dual midpoint deficit tending to zero, by evaluation at $u_m\to v$. So do $p_0$ and $q$ by evaluation at $u_0$. Prepend and append these pairs to the dual chain. This still satisfies (2) by increasing the old indices by two, using indices zero and one for the two new pairs and reducing $b_n$ if necessary, still with $b_n\to\infty$. Hence any limiting $q$ belongs to $C_{\mu^*}(p)$.

In both cases the possible limiting values of $q(v_y)$ are bounded below by a constant strictly greater than $1/\lambda$, by compactness in the relevant test. Finally
$$
 \begin{aligned}
 H(z)-H(y)
 &\ge T(w_0,z)-T(w_0,y)\\
 &\ge\mu(z-w_0)-\mu(y-w_0)-O(r_0^{3/4})\\
 &\ge q(z-y)-o(s)=s q(v_y)-o(s).
 \end{aligned}
$$
Choose $\beta$ strictly between $1/\lambda$ and the smaller of one and that compact minimum. A failure for arbitrarily large $R$ and shrinking neighborhoods would contradict the sequential result. This proves (4).
