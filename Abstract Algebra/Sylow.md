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

**Example: $n = 12$, $p = 2$.** Here $p^e = 4$ and $m = 3$, and the product has four factors:
$$\binom{12}{4} = \frac{12}{4} \cdot \frac{11}{3} \cdot \frac{10}{2} \cdot \frac{9}{1}.$$

| $k$ | $n - k$ | $p^e - k$ | power of $2$ in both |
| --- | ------- | --------- | -------------------- |
| $0$ | $12 = 2^2 \cdot 3$ | $4 = 2^2$ | $2^2$ |
| $1$ | $11$ | $3$ | $2^0$ |
| $2$ | $10 = 2 \cdot 5$ | $2$ | $2^1$ |
| $3$ | $9$ | $1$ | $2^0$ |

Each row matches, so all the $2$s cancel row by row and $\binom{12}{4} = \dfrac{3 \cdot 11 \cdot 5 \cdot 9}{1 \cdot 3 \cdot 1 \cdot 1} = 495$, which is odd. Notice the individual fractions don't have to be integers ($\tfrac{11}{3}$ isn't); the lemma only tracks the factors of $p$. The intuition: $n - k$ and $p^e - k$ are both "$k$ steps below a multiple of $p^e$", and for $k < p^e$ that's all that decides how many $p$s they contain.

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

## 3. All Sylow $p$-subgroups are conjugate

First a lemma that packages the "count mod $p$" trick once and for all.

**Lemma (fixed points).** Let $H$ be a $p$-group acting on a finite set $S$ with $p \nmid \lvert S \rvert$. Then some $s \in S$ is fixed by every element of $H$.

_Proof._ Each orbit has size dividing $\lvert H \rvert$, a power of $p$ (Orbit–Stabilizer), so it's $1$ or a multiple of $p$. If no orbit had size $1$, then $\lvert S \rvert$ would be a sum of multiples of $p$. $\blacksquare$

**Theorem (Second Sylow Theorem).** Let $P$ be a Sylow $p$-subgroup of $G$, and let $H \le G$ have order a power of $p$. Then $H \subseteq gPg^{-1}$ for some $g \in G$. In particular, any two Sylow $p$-subgroups are conjugate.

_Proof._ Let $H$ act on the left cosets of $P$ by $h * aP = haP$. There are $[G : P] = m$ of them, and $p \nmid m$, so by the lemma some coset $gP$ is fixed: $hgP = gP$ for every $h \in H$. That says $g^{-1}hg \in P$, i.e. $h \in gPg^{-1}$. So $H \subseteq gPg^{-1}$.

Now $gPg^{-1}$ is the image of $P$ under the automorphism "conjugate by $g$" ([Isomorphisms §6](Isomorphisms.md)), so it's a subgroup of order $\lvert P \rvert = p^e$. If $H$ is a Sylow $p$-subgroup too, the two have the same size, so $H = gPg^{-1}$. $\blacksquare$

So there's really only **one** Sylow $p$-subgroup up to change of perspective. And since conjugates of a Sylow are Sylows, the Sylow $p$-subgroups are exactly the conjugates of $P$. That gives a very handy test:

**Corollary.** A Sylow $p$-subgroup $P$ is normal $\iff$ it is the only Sylow $p$-subgroup.

_Proof._ $P$ is normal iff $gPg^{-1} = P$ for all $g$ ([Homomorphisms §7](Homomorphisms.md)) iff $P$ is its only conjugate iff $P$ is the only Sylow $p$-subgroup. $\blacksquare$

### 3.1 Example: back to $S_3$ and $A_4$

In $S_3$, conjugate $P = \{1, y\}$ using $yx = x^2y$:
$$x\{1, y\}x^{-1} = \{1, x^2y\}, \qquad x^2\{1, y\}x^{-2} = \{1, x^2yx\} = \{1, x^4y\} = \{1, xy\}.$$
So the three Sylow $2$-subgroups from §2.1 really are one subgroup seen three ways, and none of them is normal. Meanwhile $A_3$ is the only subgroup of order $3$, so it's normal. Both match [Quotient Groups §4.2](QuotientGroups.md).

In $A_4$ there are only three elements of order $2$, so the $V_4$ from §2.1 is the only subgroup of order $4$, hence **normal** in $A_4$. The four subgroups of order $3$ are all conjugate, so none of them is normal.

## 4. How many Sylow subgroups are there?

§3 says the Sylow $p$-subgroups are all conjugate. Counting them turns out to be the most useful part of the whole story. Write $s_p$ for the number of Sylow $p$-subgroups, and for a subgroup $H$ let
$$N(H) = \{\, g \in G : gHg^{-1} = H \,\}$$
be its **normalizer**: the stabilizer of $H$ when $G$ acts on its subgroups by conjugation. It's a subgroup containing $H$, and $H$ is normal in $N(H)$ by construction.

**Theorem (Third Sylow Theorem).** If $\lvert G \rvert = p^e m$ with $p \nmid m$, then $s_p$ divides $m$ and $s_p \equiv 1 \pmod p$.

_Proof._ **Divides $m$.** Let $G$ act by conjugation on the set of Sylow $p$-subgroups. By §3 there's only one orbit, so Orbit–Stabilizer gives $s_p = [G : N(P)]$. Since $P \le N(P) \le G$,
$$m = [G : P] = \frac{\lvert G \rvert}{\lvert N(P) \rvert} \cdot \frac{\lvert N(P) \rvert}{\lvert P \rvert} = s_p \cdot [N(P) : P],$$
so $s_p \mid m$.

**$\equiv 1$ mod $p$.** Now let only $P$ act on the Sylow $p$-subgroups by conjugation. Orbit sizes divide $\lvert P \rvert = p^e$, so they're $1$ or multiples of $p$, and $P$ itself is a fixed point. Suppose $Q$ is fixed too: $hQh^{-1} = Q$ for every $h \in P$, i.e. $P \subseteq N(Q)$. Then $P$ and $Q$ are both subgroups of order $p^e$ in the group $N(Q)$, and $p^e$ is still the biggest power of $p$ dividing $\lvert N(Q) \rvert$, so both are Sylow $p$-subgroups **of $N(Q)$**. But $Q$ is normal in $N(Q)$, so by the corollary in §3 it's the only one there, so $P = Q$. Exactly one fixed point, everything else in chunks of $p$: $s_p \equiv 1 \pmod p$. $\blacksquare$

### 4.1 Example: predicting $S_3$ and $A_4$

The theorem gives a short list of candidates before we look inside the group at all:

| $G$ | $p$ | $m$ | $s_p \mid m$ and $s_p \equiv 1$ | actual $s_p$ |
| --- | --- | --- | ------------------------------- | ------------ |
| $S_3$ | $2$ | $3$ | $1$ or $3$ | $3$ (§3.1) |
| $S_3$ | $3$ | $2$ | only $1$ | $1$ |
| $A_4$ | $2$ | $3$ | $1$ or $3$ | $1$ (§3.1) |
| $A_4$ | $3$ | $4$ | $1$ or $4$ | $4$ |

The second row is the fun one: $2 \not\equiv 1 \pmod 3$, so the theorem **alone** proves $A_3$ is the unique, hence normal, subgroup of order $3$ in $S_3$. For the last row, $A_4$ has eight $3$-cycles and each subgroup of order $3$ holds two of them, so $s_3 = 4$, and then $[A_4 : N(P)] = 4$ means $N(P) = P$: a subgroup of order $3$ is its own normalizer.

## 5. Using the count: every group of order $15$ is cyclic

Here's the payoff. Knowing only $\lvert G \rvert$, the Sylow theorems can pin down the whole group.

**Theorem.** Every group of order $15$ is cyclic.

_Proof._ Here $15 = 3 \cdot 5$. By §4, $s_5$ divides $3$ and $s_5 \equiv 1 \pmod 5$; the divisors of $3$ are $1$ and $3$, and $3 \not\equiv 1$, so $s_5 = 1$. Likewise $s_3$ divides $5$ and $s_3 \equiv 1 \pmod 3$, and $5 \equiv 2$, so $s_3 = 1$. So there's a unique $P$ of order $3$ and a unique $Q$ of order $5$, and both are normal (corollary in §3).

$P \cap Q$ is a subgroup of both, so its order divides $\gcd(3, 5) = 1$. And $\lvert P \rvert\,\lvert Q \rvert = 15 = \lvert G \rvert$, so $PQ = G$ ([Product Groups §3](ProductGroups.md)). So
$$G \cong P \times Q \cong C_3 \times C_5 \cong C_{15},$$
using that groups of prime order are cyclic ([Lagrange §4](Lagrange.md), Corollary 3) and that $\gcd(3, 5) = 1$ ([Product Groups §2](ProductGroups.md)). $\blacksquare$

The same argument works for $\lvert G \rvert = pq$ with primes $p < q$ whenever $p \nmid q - 1$: $s_q \mid p$ and $p < q$ forces $s_q = 1$, and $s_p \mid q$ with $q \not\equiv 1 \pmod p$ forces $s_p = 1$. When $p \mid q - 1$ the recipe can break:

| $\lvert G \rvert$ | $s_p$ for the smaller prime | $s_q$ | conclusion |
| ----------------- | --------------------------- | ----- | ---------- |
| $15 = 3 \cdot 5$ | $1$ | $1$ | cyclic |
| $35 = 5 \cdot 7$ | $1$ ($7 \equiv 2$ mod $5$) | $1$ | cyclic, $C_{35}$ |
| $6 = 2 \cdot 3$ | $1$ or $3$ | $1$ | $3$ happens: $S_3$ |
| $21 = 3 \cdot 7$ | $1$ or $7$ | $1$ | $7 \equiv 1$ mod $3$, and a non-abelian group of order $21$ exists |

> So $S_3$ is no accident: it lives exactly in the loophole $3 \equiv 1 \pmod 2$ that the theorem leaves open. Even then $s_q = 1$ always, so the bigger Sylow subgroup ($A_3$ in $S_3$) is always normal.
