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

## 2. Sylow subgroups exist

Write $\lvert G \rvert = n = p^e m$ with $p \nmid m$, so $p^e$ is the biggest power of $p$ dividing $n$.

**Definition:** A _Sylow $p$-subgroup_ of $G$ is a subgroup of order exactly $p^e$.

The proof needs one fact about binomial coefficients.

**Lemma.** $p$ does not divide $\dbinom{n}{p^e}$.

_Proof._ Write it as a product of fractions,
$$\binom{n}{p^e} = \prod_{k=0}^{p^e - 1} \frac{n - k}{p^e - k}.$$
I claim $n - k$ and $p^e - k$ contain exactly the same power of $p$. For $k = 0$ both contain $p^e$ exactly (as $p \nmid m$). For $1 \le k < p^e$, say $p^v$ exactly divides $k$, so $v < e$. Then $p^v$ divides both $n - k$ and $p^e - k$, but $p^{v+1}$ divides $n$ and $p^e$ and not $k$, so it divides neither. So the top product $\prod (n - k)$ and the bottom product $\prod (p^e - k)$ contain the same power of $p$, which cancels completely, and the integer $\binom{n}{p^e}$ has no factor of $p$ left. $\blacksquare$

**Theorem (First Sylow Theorem).** $G$ has a Sylow $p$-subgroup.

_Proof._ Let $G$ act by left multiplication, $g * U = gU$, on the set $\mathcal{S}$ of all **subsets** $U \subseteq G$ with $p^e$ elements. ($gU$ still has $p^e$ elements, since $u \mapsto gu$ is injective.) By the lemma $p \nmid \lvert \mathcal{S} \rvert$. The orbits partition $\mathcal{S}$ ([Group Actions §2](GroupActions.md)), so they can't all have size divisible by $p$: pick $U$ whose orbit $O_U$ has $p \nmid \lvert O_U \rvert$, and let $H = \{\, g : gU = U \,\}$ be its stabilizer, a subgroup.

- **$\lvert H \rvert \ge p^e$.** Orbit–Stabilizer gives $p^e m = \lvert O_U \rvert \cdot \lvert H \rvert$. All $e$ factors of $p$ on the left must land in $\lvert H \rvert$, so $p^e \mid \lvert H \rvert$.
- **$\lvert H \rvert \le p^e$.** Fix $u \in U$. For $h \in H$, $hu \in hU = U$, and $h \mapsto hu$ is injective (cancel $u$). So $\lvert H \rvert \le \lvert U \rvert = p^e$.

So $\lvert H \rvert = p^e$. $\blacksquare$

The idea: we can't build the subgroup directly, so we let $G$ shuffle all candidate _subsets_ and catch one whose stabilizer is forced to have exactly the right size.

### 2.1 Examples

| $G$ | $\lvert G \rvert$ | $p^e$ | a Sylow $p$-subgroup |
| --- | ----------------- | ----- | -------------------- |
| $S_3$ | $6$ | $2$ | $\{1, y\}$ (also $\{1, xy\}$, $\{1, x^2y\}$) |
| $S_3$ | $6$ | $3$ | $A_3 = \{1, x, x^2\}$ |
| $A_4$ | $12$ | $4$ | $\{e, (1\,2)(3\,4), (1\,3)(2\,4), (1\,4)(2\,3)\} \cong V_4$ |
| $A_4$ | $12$ | $3$ | $\langle (1\,2\,3) \rangle = \{e, (1\,2\,3), (1\,3\,2)\}$, and three more like it |
| $D_4$ | $8$ | $8$ | all of $D_4$ ([Group Actions §5.1](GroupActions.md)) |

And the lemma checks out: $\binom{6}{2} = 15$ and $\binom{12}{4} = 495$ are odd, $\binom{6}{3} = 20$ and $\binom{12}{3} = 220$ aren't multiples of $3$. For $A_4$ this is a nice contrast with [Lagrange §3.2](Lagrange.md): no subgroup of order $6$, but subgroups of order $4$ and $3$ are guaranteed, because those are prime powers.
