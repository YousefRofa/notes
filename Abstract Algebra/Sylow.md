# The Sylow Theorems

[Lagrange](Lagrange.md) only goes one way: subgroup orders divide $\lvert G \rvert$, but a divisor of $\lvert G \rvert$ doesn't have to show up as a subgroup order ($A_4$ has order $12$ and no subgroup of order $6$, [Lagrange §3.2](Lagrange.md)). The Sylow theorems say the converse **is** true for prime powers, and they're proved entirely with [group actions](GroupActions.md): pick a clever set, let $G$ act on it, and count orbits mod $p$.

## 1. Warm-up: Cauchy's theorem

**Theorem (Cauchy).** If $G$ is finite and the prime $p$ divides $\lvert G \rvert$, then $G$ has an element of order $p$.

_Proof._ Let $n = \lvert G \rvert$ and take the set of $p$-tuples whose product is $1$:
$$S = \{\, (a_1, a_2, \dots, a_p) \in G^p : a_1 a_2 \cdots a_p = 1 \,\}.$$
You can choose $a_1, \dots, a_{p-1}$ freely, and then $a_p = (a_1 \cdots a_{p-1})^{-1}$ is forced, so $\lvert S \rvert = n^{p-1}$, which is divisible by $p$.

Now let $C_p$ act on $S$ by cyclically shifting, $(a_1, a_2, \dots, a_p) \mapsto (a_2, \dots, a_p, a_1)$. This stays in $S$: if $a_1 w = 1$ with $w = a_2 \cdots a_p$, then $w = a_1^{-1}$, so $w a_1 = 1$ too.

By [Orbit–Stabilizer](GroupActions.md), each orbit has size dividing $p$, so size $1$ or $p$. A tuple is alone in its orbit exactly when shifting doesn't change it, i.e. it's constant, $(a, a, \dots, a)$ with $a^p = 1$. Counting,
$$n^{p-1} = \lvert S \rvert = (\text{number of } a \text{ with } a^p = 1) + p \cdot (\text{number of big orbits}),$$
so the number of $a$ with $a^p = 1$ is a multiple of $p$. It's at least $1$ (because of $a = 1$), so it's at least $p \ge 2$. So some $a \neq 1$ has $a^p = 1$, and since $p$ is prime, $\lvert a \rvert = p$. $\blacksquare$

Same trick as for [$p$-groups](GroupActions.md): orbits come in sizes $1$ and $p$, so mod $p$ only the fixed points count.

### 1.1 Example: $S_3$

Here $n = 6$, and both primes $2$ and $3$ divide it. Let's actually count the fixed points:

| $p$ | $\lvert S \rvert = 6^{p-1}$ | fixed tuples $(a, \dots, a)$ with $a^p = 1$ | big orbits |
| --- | --------------------------- | ------------------------------------------- | ---------- |
| $2$ | $6$ | $a = 1, y, xy, x^2y$: $4$ of them | $\{(x, x^2), (x^2, x)\}$: $1$ |
| $3$ | $36$ | $a = 1, x, x^2$: $3$ of them | $33/3 = 11$ |

Both fixed-point counts are multiples of $p$ ✓, and the non-identity ones are exactly the elements of order $p$ ([Groups §8.3](Groups.md)).

> Cauchy is **only** for primes. $V_4$ has order $4$ and no element of order $4$ ([Cyclic Groups §4.3](CyclicGroups.md)), and $A_4$ has order $12$ but its elements only have orders $1$, $2$, $3$ ([Lagrange §3.2](Lagrange.md)), so no element of order $6$.
