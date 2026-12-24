# Isomorphisms

In [Homomorphisms](Homomorphisms.md) we built a translator between groups. An isomorphism is a **perfect** translator: nothing gets lost and nothing gets made up. Two isomorphic groups are "the same group wearing different clothes". The elements might be numbers in one and permutations or matrices in the other, but the multiplication tables match once you rename things.

## 1. The definition

**Definition:** An _isomorphism_ $\varphi : G \to G'$ is a bijective homomorphism. If one exists, $G$ and $G'$ are _isomorphic_, written $G \cong G'$.

So two conditions:

1. $\varphi(ab) = \varphi(a)\varphi(b)$ for all $a, b$ (it respects the law);
2. $\varphi$ is a bijection (it pairs up the elements perfectly).

### 1.1 Examples

- $\exp : (\mathbb{R}, +) \to (\mathbb{R}_{>0}, \cdot)$, $x \mapsto e^x$. It's a homomorphism because $e^{x+y} = e^x e^y$, and it's a bijection with inverse $\log$. So adding real numbers is "the same" as multiplying positive real numbers. That's literally why slide rules and log tables worked!
- $\mathbb{Z} \to 2\mathbb{Z}$, $n \mapsto 2n$, under addition. A group can be isomorphic to a proper subgroup of itself (only possible for infinite groups).
- $C_3 = \{1, x, x^2\}$ and $A_3 = \{e, (1\,2\,3), (1\,3\,2)\} \subset S_3$, via $x^k \mapsto (1\,2\,3)^k$.
- $S_3 \to$ (symmetries of the triangle), from [Groups §8.6](Groups.md).
- $\mathbb{Z}/n\mathbb{Z} \to \{e^{2\pi i k/n}\}$, $k \mapsto e^{2\pi i k/n}$, turning addition mod $n$ into multiplication of roots of unity.

## 2. The inverse is an isomorphism too

When you know that $\varphi$ is an isomorphism, you know that **there exists the inverse function** $\varphi^{-1} : G' \to G$ (it's a bijection). The nice part is that $\varphi^{-1}$ is automatically a homomorphism, so you don't have to check it.

**Proposition.** If $\varphi : G \to G'$ is an isomorphism, so is $\varphi^{-1}$.

_Proof._ $\varphi^{-1}$ is a bijection. Take $a', b' \in G'$ and let $a = \varphi^{-1}(a')$, $b = \varphi^{-1}(b')$. Then
$$\varphi(ab) = \varphi(a)\varphi(b) = a'b',$$
so applying $\varphi^{-1}$ gives $\varphi^{-1}(a'b') = ab = \varphi^{-1}(a')\,\varphi^{-1}(b')$. $\blacksquare$

## 3. Isomorphism is an equivalence relation!

On the collection of all groups, "$\cong$" is

- **reflexive:** $G \cong G$ via $\mathrm{id}_G$;
- **symmetric:** if $G \cong G'$ via $\varphi$, then $G' \cong G$ via $\varphi^{-1}$ (§2);
- **transitive:** if $\varphi : G \to G'$ and $\psi : G' \to G''$ are isomorphisms, then $\psi \circ \varphi$ is a bijection and $\psi(\varphi(ab)) = \psi(\varphi(a)\varphi(b)) = \psi(\varphi(a))\,\psi(\varphi(b))$.

So groups split into **isomorphism classes** (see [equivalence relations](Lagrange.md)). When people say "there are two groups of order 4" they really mean two isomorphism classes, $C_4$ and $V_4$ (see [Cyclic Groups §4](CyclicGroups.md)).

## 4. What isomorphisms preserve

Because an isomorphism is a renaming that respects the law, **any property defined only in terms of the group law** is the same on both sides. The useful ones:

| Property               | Why it's preserved                                           |
| ---------------------- | ------------------------------------------------------------ |
| order $\lvert G \rvert$ | bijection                                                   |
| order of each element  | $\varphi(a)^n = \varphi(a^n)$, and $\varphi(a^n) = 1' \iff a^n = 1$ (injective) |
| abelian                | $\varphi(a)\varphi(b) = \varphi(ab) = \varphi(ba) = \varphi(b)\varphi(a)$, and every element of $G'$ is some $\varphi(a)$ |
| cyclic                 | $\varphi$ carries a generator to a generator: $\varphi(\langle x \rangle) = \langle \varphi(x) \rangle$ |
| number of elements of each order | follows from the second row                        |
| every element is a square, $a = b^2$ | $\varphi(a) = \varphi(b)^2$, and every element of $G'$ is some $\varphi(a)$ |

So $|\varphi(a)| = |a|$ for every $a$. **Isomorphisms preserve orders.**

These are **invariants**. To show two groups are _not_ isomorphic, find an invariant they disagree on. (To show they _are_ isomorphic you have to actually build the map.)

## 5. Non-examples (the fun way to use invariants)

**$V_4 \not\cong C_4$.** $C_4$ has an element of order 4, and $V_4$ has none. Same order, both abelian, still different.

**$\mathbb{R}^\times \not\cong (\mathbb{R}, +)$.** In $\mathbb{R}^\times = (\mathbb{R}\setminus\{0\}, \cdot)$, the element $-1$ has order 2, since $(-1)^2 = 1$. In $(\mathbb{R}, +)$, every element except $0$ has infinite order ($x + x + \cdots + x = nx \neq 0$ for $x \neq 0$), and $0$, the identity, has order 1. So $(\mathbb{R}, +)$ has no element of order 2.

> Compare with §1.1: $(\mathbb{R}_{>0}, \cdot) \cong (\mathbb{R}, +)$. Throwing away the negative numbers kills $-1$, and with it the obstruction.

**$(\mathbb{Z}, +) \not\cong (\mathbb{Q}, +)$.** An isomorphism would carry a generator of one to a generator of the other. $\mathbb{Z}$ is cyclic, generated by $1$. But $\mathbb{Q}$ is not cyclic: if $\mathbb{Q} = \langle p/q \rangle$ with $p/q \neq 0$, then every rational would be an integer multiple $k \cdot p/q$, but $\frac{p}{2q}$ isn't one (it would need $k = \tfrac12$).

Here's a second proof using a different invariant, which I like because it explains _why_ they differ. In additive notation "every element is a square" (last row of the table in §4) reads **every element can be halved**: for every $a$ there is a $b$ with $b + b = a$.

_Proof._ $\mathbb{Q}$ has this property: take $b = a/2$. $\mathbb{Z}$ doesn't: $b + b = 1$ has no integer solution. Since the property is preserved by isomorphisms, $\mathbb{Z} \not\cong \mathbb{Q}$. Spelled out: if $\varphi : \mathbb{Q} \to \mathbb{Z}$ were an isomorphism, pick $a$ with $\varphi(a) = 1$ and $b$ with $b + b = a$; then $1 = \varphi(b + b) = 2\varphi(b)$, which is impossible in $\mathbb{Z}$. $\blacksquare$

> Intuition: $\mathbb{Q}$ is "infinitely fine", you can always zoom in and split a step in half. $\mathbb{Z}$ has a smallest step, $1$, and you can't split it. Halving doesn't separate $\mathbb{Q}$ from $(\mathbb{R}, +)$ though, since both can be halved; for those two you need size: $\mathbb{Q}$ is countable and $\mathbb{R}$ isn't ([Countability](../Real%20Analyis/Countability.md)).

**$S_3 \not\cong C_6$.** $S_3$ isn't abelian; $C_6$ is.

## 6. Automorphisms

An isomorphism from $G$ to **itself** is an _automorphism_. The identity map is one. A more interesting one: conjugation by a fixed $g$,
$$\varphi_g(a) = gag^{-1},$$
is a homomorphism ($gabg^{-1} = gag^{-1}\,gbg^{-1}$) with inverse $\varphi_{g^{-1}}$. These are the _inner automorphisms_. In an abelian group they're all trivial, since $gag^{-1} = a$. (Conjugation shows up again in [Homomorphisms §6](Homomorphisms.md).)

### 6.1 Automorphisms of a cyclic group

So an abelian group has no interesting inner automorphisms. Does it have any interesting automorphisms at all? For cyclic groups we can list every one of them.

**Proposition.** Let $C_n = \langle x \rangle$. The automorphisms of $C_n$ are exactly the maps
$$\sigma_k(x^i) = x^{ki}, \qquad \text{with } 1 \le k \le n,\ \gcd(k, n) = 1.$$
So $C_n$ has exactly $\phi(n)$ automorphisms, where $\phi$ is Euler's totient (no relation to the homomorphism $\varphi$!).

_Proof._ **Only these.** An automorphism $\sigma$ is pinned down by $\sigma(x)$, since $\sigma(x^i) = \sigma(x)^i$. And $\sigma(x)$ must have order $n$ (§4: isomorphisms preserve orders), so $\sigma(x) = x^k$ with $\gcd(k, n) = 1$ by the corollary in [Cyclic Groups §2](CyclicGroups.md).

**All of these work.** Fix $k$ with $\gcd(k, n) = 1$.

- _Well-defined:_ if $x^i = x^j$ then $n \mid i - j$, so $n \mid ki - kj$ and $x^{ki} = x^{kj}$.
- _Homomorphism:_ $\sigma_k(x^i x^j) = x^{k(i+j)} = x^{ki} x^{kj}$.
- _Bijective:_ the image contains $x^k$, which generates $C_n$, so $\sigma_k$ is onto. A surjection from a finite set to itself is a bijection. $\blacksquare$

**Example: $C_5$.** Here $k \in \{1, 2, 3, 4\}$, so four automorphisms. Watch where each sends the four non-identity elements:

| $\sigma_k$ | $x$     | $x^2$   | $x^3$   | $x^4$   |
| ---------- | ------- | ------- | ------- | ------- |
| $\sigma_1$ | $x$     | $x^2$   | $x^3$   | $x^4$   |
| $\sigma_2$ | $x^2$   | $x^4$   | $x$     | $x^3$   |
| $\sigma_3$ | $x^3$   | $x$     | $x^4$   | $x^2$   |
| $\sigma_4$ | $x^4$   | $x^3$   | $x^2$   | $x$     |

Composing them multiplies the exponents: $\sigma_k \circ \sigma_l = \sigma_{kl}$ (with $kl$ read mod $5$). So $\sigma_2$ has order $4$, because its powers are $\sigma_2, \sigma_4, \sigma_8 = \sigma_3, \sigma_{16} = \sigma_1$. That means the automorphisms of $C_5$ form a copy of $C_4$. And $\sigma_4$ is just inversion, $x^i \mapsto x^{-i}$, which is an automorphism of **every** abelian group.

## Summary

- Isomorphism = bijective homomorphism; its inverse is automatically a homomorphism.
- $\cong$ is an equivalence relation on groups.
- Isomorphisms preserve order of the group, orders of elements, abelian-ness and cyclicity.
- The automorphisms of $C_n$ are $x \mapsto x^k$ with $\gcd(k, n) = 1$, so there are $\phi(n)$ of them.
- To prove non-isomorphic: find a disagreeing invariant ($V_4$ vs $C_4$, $\mathbb{R}^\times$ vs $\mathbb{R}^+$, $\mathbb{Z}$ vs $\mathbb{Q}$).
