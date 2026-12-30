# Product Groups

In [Cyclic Groups §4.4](CyclicGroups.md) I sneaked in the notation $V_4 \cong C_2 \times C_2$ ("two independent light switches") without ever saying what $\times$ means for groups. Time to fix that. The idea is simple: take two groups and run them **side by side**, without letting them talk to each other.

## 1. The product of two groups

**Definition:** Let $G$ and $G'$ be groups. The _product group_ $G \times G'$ is the set of pairs $(a, a')$ with $a \in G$ and $a' \in G'$, with the law
$$(a, a') \cdot (b, b') = (ab,\ a'b').$$

Each coordinate gets multiplied in its own group, and nothing crosses over. (In additive notation: $(a, a') + (b, b') = (a + b,\ a' + b')$.)

It really is a group:

- **Associativity** holds in each coordinate separately, so it holds for pairs.
- **Identity:** $(1, 1')$.
- **Inverses:** $(a, a')^{-1} = (a^{-1}, a'^{-1})$, since $(a, a')(a^{-1}, a'^{-1}) = (aa^{-1}, a'a'^{-1}) = (1, 1')$.

As a set it's just pairs, so $|G \times G'| = |G| \cdot |G'|$.

The two factors sit inside as $G \times \{1'\}$ and $\{1\} \times G'$, and they **commute with each other**:
$$(a, 1')(1, b') = (a, b') = (1, b')(a, 1').$$
That's the precise meaning of "running side by side". Also, the projection $p(a, a') = a$ is a surjective homomorphism with kernel $\{1\} \times G'$, so the [First Isomorphism Theorem](QuotientGroups.md) gives $(G \times G') / (\{1\} \times G') \cong G$: kill the second coordinate and you get the first group back.

### 1.1 Example: $C_2 \times C_2$ is the Klein group

Write $C_2 = \{0, 1\}$ under addition mod 2, with $0$ = "switch off" and $1$ = "flip it". Then $C_2 \times C_2$ has four elements:

| Element   | Meaning                 | Order |
| --------- | ----------------------- | ----- |
| $(0, 0)$  | do nothing              | $1$   |
| $(1, 0)$  | flip the first switch   | $2$   |
| $(0, 1)$  | flip the second switch  | $2$   |
| $(1, 1)$  | flip both               | $2$   |

**Claim.** $C_2 \times C_2 \cong V_4$.

_Proof._ For any element, $(i, j) + (i, j) = (2i, 2j) = (0, 0)$, so every non-identity element has order $2$. In [Cyclic Groups §4.3](CyclicGroups.md) we showed that a group of order $4$ in which every non-identity element has order $2$ has a forced multiplication table, namely that of $V_4$. Explicitly, $a = (1, 0)$, $b = (0, 1)$, $c = (1, 1)$, and indeed $a + b = c$. $\blacksquare$

> So a product of two cyclic groups does **not** have to be cyclic: $C_2 \times C_2$ has order $4$ but no element of order $4$, so it isn't $C_4$. When exactly *is* $C_m \times C_n$ cyclic? That's the next section.

## 2. When is $C_m \times C_n$ cyclic?

**Lemma.** If $a \in G$ and $a' \in G'$ have finite orders, then $|(a, a')| = \operatorname{lcm}(|a|, |a'|)$.

_Proof._ Powers are taken coordinatewise, $(a, a')^k = (a^k, a'^k)$. This is $(1, 1')$ exactly when $a^k = 1$ **and** $a'^k = 1'$, i.e. when $|a|$ divides $k$ and $|a'|$ divides $k$, i.e. when $\operatorname{lcm}(|a|, |a'|)$ divides $k$. The smallest such $k \ge 1$ is the lcm itself. $\blacksquare$

Intuition: two clocks ticking side by side are both back at $12$ only at a common multiple of their periods.

**Proposition.** $C_m \times C_n$ is cyclic (and so $\cong C_{mn}$) if and only if $\gcd(m, n) = 1$.

_Proof._ Let $x$ generate $C_m$ and $y$ generate $C_n$. Every element is $(x^i, y^j)$, and $|x^i|$ divides $m$, $|y^j|$ divides $n$ (both are orders of elements, see [Cyclic Groups §2](CyclicGroups.md)). So by the lemma, the order of every element divides $\operatorname{lcm}(m, n)$.

- If $\gcd(m, n) = 1$, then $(x, y)$ has order $\operatorname{lcm}(m, n) = mn = |C_m \times C_n|$, so $(x, y)$ generates the whole group.
- If $d = \gcd(m, n) > 1$, then every element has order dividing $\operatorname{lcm}(m, n) = \dfrac{mn}{d} < mn$, so nothing has order $mn$, and the group isn't cyclic.

Finally, a cyclic group of order $mn$ is $\cong C_{mn}$ ([Quotient Groups §3.1](QuotientGroups.md)). $\blacksquare$

**Example: $C_2 \times C_3 \cong C_6$.** In additive notation $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/3\mathbb{Z}$, walk along the multiples of $(1, 1)$:

| $k$ | $k \cdot (1, 1)$ | $k$ | $k \cdot (1, 1)$ |
| --- | ---------------- | --- | ---------------- |
| $1$ | $(1, 1)$         | $4$ | $(0, 1)$         |
| $2$ | $(0, 2)$         | $5$ | $(1, 2)$         |
| $3$ | $(1, 0)$         | $6$ | $(0, 0)$         |

All six elements show up before we return to $(0, 0)$, so $(1, 1)$ has order $6$. The isomorphism is $k \mapsto (k \bmod 2,\ k \bmod 3)$: knowing $k$ mod $6$ is the same as knowing it mod $2$ and mod $3$. That's the Chinese Remainder Theorem in disguise!

> Non-examples: $C_2 \times C_2 \not\cong C_4$ (§1.1), and $C_2 \times C_4 \not\cong C_8$, since every element has order dividing $\operatorname{lcm}(2, 4) = 4$.

### 2.1 Example: three abelian groups of order $8$

The lemma turns "are these isomorphic?" into bookkeeping. Isomorphisms preserve orders of elements ([Isomorphisms §4](Isomorphisms.md)), so let's count how many elements of each order live in three abelian groups of order $8$:

| order | $C_8$ | $C_2 \times C_4$ | $C_2 \times C_2 \times C_2$ |
| ----- | ----- | ---------------- | --------------------------- |
| $1$ | $1$ | $1$ | $1$ |
| $2$ | $1$ | $3$ | $7$ |
| $4$ | $2$ | $4$ | $0$ |
| $8$ | $4$ | $0$ | $0$ |

How the middle column goes, in additive notation $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}$: $(i, j)$ has order $\operatorname{lcm}(\lvert i \rvert, \lvert j \rvert)$, and $\lvert j \rvert = 4$ exactly when $j$ is $1$ or $3$. So the order is $4$ for the $2 \cdot 2 = 4$ pairs with $j$ odd, and $2$ for $(1, 0)$, $(0, 2)$, $(1, 2)$. For $C_8 = \langle x \rangle$ use [Cyclic Groups §2](CyclicGroups.md): $x^k$ has order $8/\gcd(8, k)$, so the orders are $8$ for $k = 1, 3, 5, 7$, $4$ for $k = 2, 6$, and $2$ for $k = 4$. And in $C_2 \times C_2 \times C_2$ every element added to itself is $0$.

The columns are all different, so the three groups are pairwise **non-isomorphic**, even though each is a product of cyclic groups with orders multiplying to $8$. For contrast, the non-abelian $D_4$ from [Group Actions §5.1](GroupActions.md) has five elements of order $2$ ($\rho^2$ and the four reflections) and two of order $4$, a fourth pattern again.

## 3. Spotting a product from the inside

So far I built $G \times G'$ from the outside. But often a group is _already_ a product in disguise, and we want to catch it in the act. §2 says $C_6 \cong C_2 \times C_3$, so where are the $C_2$ and the $C_3$ hiding inside $C_6$?

**Proposition.** Let $H$ and $K$ be **normal** subgroups of $G$ with $H \cap K = \{1\}$ and $HK = G$, where $HK = \{hk : h \in H,\ k \in K\}$. Then
$$f : H \times K \to G, \qquad (h, k) \mapsto hk$$
is an isomorphism.

_Proof._ **Step 1: $H$ and $K$ commute with each other.** Take $h \in H$, $k \in K$ and look at $c = hkh^{-1}k^{-1}$. Group it two ways:

- $c = (hkh^{-1})\,k^{-1}$, and $hkh^{-1} \in K$ because $K$ is normal, so $c \in K$;
- $c = h\,(kh^{-1}k^{-1})$, and $kh^{-1}k^{-1} \in H$ because $H$ is normal, so $c \in H$.

So $c \in H \cap K = \{1\}$, which says $hk = kh$.

**Step 2: homomorphism.** Using Step 1 to swap $h'$ past $k$:
$$f(h, k)\, f(h', k') = h\,k\,h'\,k' = h\,h'\,k\,k' = f(hh', kk') = f\big((h, k)(h', k')\big).$$

**Step 3: injective.** If $f(h, k) = hk = 1$, then $h = k^{-1}$ lies in both $H$ and $K$, so $h = k = 1$. The kernel is trivial ([Homomorphisms §4.1](Homomorphisms.md)).

**Step 4: surjective.** That's exactly the hypothesis $HK = G$. $\blacksquare$

The intuition: two normal subgroups that only overlap in $1$ are _forced_ to commute, so they really do run "side by side" like the two coordinates in §1.

**Example: $C_6 = \langle x \rangle$.** Take $H = \langle x^3 \rangle = \{1, x^3\}$ and $K = \langle x^2 \rangle = \{1, x^2, x^4\}$. Both are normal since $C_6$ is abelian, and $H \cap K$ is a subgroup of both, so its order divides $\gcd(2, 3) = 1$ ([Lagrange](Lagrange.md)). Now just multiply out every pair:

| $(h, k)$ | $hk$ | $(h, k)$ | $hk$ |
| -------- | ---- | -------- | ---- |
| $(1, 1)$ | $1$ | $(x^3, 1)$ | $x^3$ |
| $(1, x^2)$ | $x^2$ | $(x^3, x^2)$ | $x^5$ |
| $(1, x^4)$ | $x^4$ | $(x^3, x^4)$ | $x^7 = x$ |

All six elements appear, so $HK = C_6$ and $C_6 \cong C_2 \times C_3$, found from the inside. (In general Step 3 shows $\lvert HK \rvert = \lvert H \rvert\,\lvert K \rvert$ for finite groups, so you can check $\lvert H \rvert\,\lvert K \rvert = \lvert G \rvert$ instead of writing a table.)

> **Normality really matters.** In $S_3$, $A_3 = \{1, x, x^2\}$ and $\{1, y\}$ meet only in $1$ and $A_3\{1, y\} = S_3$. But $\{1, y\}$ isn't normal, and indeed $S_3 \not\cong C_3 \times C_2$: the product is abelian, $S_3$ isn't.

### 3.1 Example: $\mathbb{R}^\times \cong C_2 \times \mathbb{R}_{>0}$

Here's an infinite one that clears up a mystery from [Isomorphisms §5](Isomorphisms.md). In $\mathbb{R}^\times = (\mathbb{R} \setminus \{0\}, \cdot)$ take $H = \{1, -1\}$ (the signs) and $K = \mathbb{R}_{>0}$ (the sizes).

**Claim.** $\mathbb{R}^\times \cong \{\pm 1\} \times \mathbb{R}_{>0}$, via $(\varepsilon, r) \mapsto \varepsilon r$.

_Proof._ $\mathbb{R}^\times$ is abelian, so $H$ and $K$ are normal. $H \cap K = \{1\}$, since $-1$ isn't positive. And $HK = \mathbb{R}^\times$, since every nonzero real is $x = (\text{sign of } x) \cdot \lvert x \rvert$. Now apply the proposition. $\blacksquare$

| $x$ | $(\varepsilon, r)$ |
| --- | ------------------ |
| $-3$ | $(-1, 3)$ |
| $-\tfrac12$ | $(-1, \tfrac12)$ |
| $(-3)(-\tfrac12) = \tfrac32$ | $((-1)(-1),\ 3 \cdot \tfrac12) = (1, \tfrac32)$ |

So multiplying real numbers is literally "multiply the signs, multiply the sizes", two independent jobs side by side. Since $\{\pm 1\} \cong C_2$ and $\mathbb{R}_{>0} \cong (\mathbb{R}, +)$ via $\log$ ([Isomorphisms §1.1](Isomorphisms.md)),
$$\mathbb{R}^\times \;\cong\; C_2 \times (\mathbb{R}, +).$$

> That's exactly why $\mathbb{R}^\times \not\cong (\mathbb{R}, +)$: the extra $C_2$ factor is where the element of order $2$, namely $-1 \leftrightarrow (-1, 1)$, lives. Throw that factor away and the two groups agree.
