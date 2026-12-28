# Quotient Groups and the First Isomorphism Theorem

In [Homomorphisms](Homomorphisms.md) we saw that a homomorphism chops its domain into cosets of the kernel and collapses each coset to a single point. Here I want to turn that around: start with a group $G$ and a subgroup $N$, take the cosets of $N$ as the **elements** of a brand new group, and multiply them. This new group is $G/N$, "$G$ mod $N$". It only works when $N$ is normal, and seeing exactly _why_ is the whole first section.

The slogan for the whole note: **in $G/N$, everything in $N$ is declared to be $1$.**

## 1. Multiplying cosets

The obvious guess for how to multiply two cosets is: pick a representative from each, multiply them, and take the coset of the answer,
$$(aN)(bN) := (ab)N.$$
The danger is that the same coset has many names. $aN = a'N$ whenever $a' \in aN$, so the rule only makes sense if the answer doesn't depend on which names we picked. (This is what "well-defined" means.)

### 1.1 It can fail: $H = \{1, y\}$ in $S_3$

Recall $S_3 = \{1, x, x^2, y, xy, x^2y\}$ with $yx = x^2y$ ([Groups §8](Groups.md)). The left cosets of $H = \{1, y\}$ are
$$H = \{1, y\}, \qquad xH = \{x, xy\}, \qquad x^2H = \{x^2, x^2y\}.$$

Let's try to compute "$H \cdot xH$" in two ways:

| Names picked                  | Product        | Coset of the product |
| ----------------------------- | -------------- | -------------------- |
| $1 \in H$, $x \in xH$         | $1 \cdot x = x$ | $xH$                |
| $y \in H$, $x \in xH$         | $yx = x^2y$    | $x^2H$               |

Same two cosets, two different answers. ✗ So there's no sensible way to multiply the cosets of $H$.

Another way to see the mess: multiply the cosets as **sets**, $AB = \{ab : a \in A, b \in B\}$. Using $yxy = x^2$,
$$H \cdot xH = \{1, y\}\{x, xy\} = \{x,\ xy,\ yx,\ yxy\} = \{x,\ xy,\ x^2y,\ x^2\}.$$
Four elements, but every coset of $H$ has two. The product of two cosets isn't even a coset.

### 1.2 Normality is exactly what's needed

**Proposition.** Let $N$ be a normal subgroup of $G$. If $aN = a'N$ and $bN = b'N$, then $abN = a'b'N$. So $(aN)(bN) := abN$ is well-defined.

_Proof._ Write $a' = an_1$ and $b' = bn_2$ with $n_1, n_2 \in N$. Then
$$a'b' = a\,n_1\,b\,n_2 = ab\,(b^{-1}n_1b)\,n_2.$$
Since $N$ is normal, $b^{-1}n_1b \in N$ (conjugate by $g = b^{-1}$). So $(b^{-1}n_1b)\,n_2 \in N$, which says $a'b' \in abN$. Two cosets that share an element are equal ([Homomorphisms §5.4](Homomorphisms.md)), so $a'b'N = abN$. $\blacksquare$

The trick in the middle is the whole point: $n_1$ is stuck between $a$ and $b$, and normality is what lets us slide it past $b$ (at the cost of turning it into a conjugate, which is still in $N$).

In the set picture, normality means $Nb = bN$ ([Homomorphisms §7.2](Homomorphisms.md)), so
$$(aN)(bN) = a(Nb)N = a(bN)N = ab(NN) = abN,$$
using $NN = N$ (it contains $N = 1 \cdot N$, and it's inside $N$ by closure). So for a normal subgroup, the product of two cosets as sets really is a coset, and it's the one the rule predicts.

**Conversely**, if the rule is well-defined then $N$ has to be normal. Take $n \in N$ and $g \in G$. Since $nN = 1N$, well-definedness gives
$$(n g^{-1})N = (nN)(g^{-1}N) = (1N)(g^{-1}N) = g^{-1}N,$$
and $ng^{-1}N = g^{-1}N$ means $(g^{-1})^{-1}\,ng^{-1} = gng^{-1} \in N$. $\blacksquare$

> So "the cosets of $N$ can be multiplied" and "$N$ is normal" are the same statement. That's the real reason normal subgroups get a special name.

## 2. The quotient group $G/N$

**Definition.** Let $N$ be a normal subgroup of $G$. The **quotient group** $G/N$ is the set of left cosets of $N$, with the law
$$(aN)(bN) = abN.$$

**Theorem.** $G/N$ is a group, and if $G$ is finite, $|G/N| = [G:N] = \dfrac{|G|}{|N|}$.

_Proof._ The law is well-defined by §1.2, and every axiom is inherited from $G$ by computing with representatives:

| Axiom         | Check                                                              |
| ------------- | ------------------------------------------------------------------ |
| Associativity | $(aN \cdot bN)\, cN = (ab)c\,N = a(bc)\,N = aN\,(bN \cdot cN)$      |
| Identity      | $N = 1N$, since $1N \cdot aN = aN = aN \cdot 1N$                    |
| Inverses      | $(aN)^{-1} = a^{-1}N$, since $aN \cdot a^{-1}N = 1N = a^{-1}N \cdot aN$ |

The elements of $G/N$ are the cosets, so there are $[G:N]$ of them, which is $|G|/|N|$ by [Lagrange](Lagrange.md). $\blacksquare$

Notice that the identity of $G/N$ is the coset $N$ itself, the one piece of the partition that was already a subgroup ([Lagrange §2.1](Lagrange.md)).

### 2.1 Every normal subgroup is a kernel

There's a map that comes for free, the **canonical map** (or projection)
$$\pi : G \to G/N, \qquad a \mapsto aN.$$
It's a homomorphism, because $\pi(ab) = abN = (aN)(bN) = \pi(a)\pi(b)$; that's literally how we defined the law. It's surjective, since every coset $aN$ is $\pi(a)$. And its kernel is
$$\ker\pi = \{\, a : aN = N \,\} = N,$$
because $aN = N \iff a \in N$.

So **every normal subgroup is the kernel of some homomorphism**. Together with [Homomorphisms §8](Homomorphisms.md) (every kernel is normal), "normal subgroup" and "kernel" are the same idea seen from two sides.

> The intuition for $\pi$: it's a pair of glasses that makes everything in $N$ invisible. Two elements look the same through the glasses exactly when they differ by something in $N$, i.e. when they're in the same coset.

### 2.2 Examples

| $G$            | $N$                    | $G/N$                                                         |
| -------------- | ---------------------- | ------------------------------------------------------------- |
| $\mathbb{Z}$   | $n\mathbb{Z}$          | $\mathbb{Z}/n\mathbb{Z}$, the integers with addition mod $n$  |
| $S_3$          | $A_3 = \{1, x, x^2\}$  | two elements: rotations and reflections                       |
| $\mathbb{R}^2$ | the $y$-axis           | the vertical lines, added by adding their $x$-coordinates     |
| any $G$        | $G$                    | one element, the trivial group                                |
| any $G$        | $\{1\}$                | each coset is $\{a\}$, so $G/\{1\}$ is just $G$ again          |

**$\mathbb{Z}/4\mathbb{Z}$, checking well-definedness by hand.** $\mathbb{Z}$ is abelian, so every subgroup is normal and the quotient always exists. (In additive notation, cosets are written $a + N$.) Let's add the classes of $3$ and $2$:
$$(3 + 4\mathbb{Z}) + (2 + 4\mathbb{Z}) = 5 + 4\mathbb{Z} = 1 + 4\mathbb{Z}.$$
Now use different names for the same two classes, $7 \in 3 + 4\mathbb{Z}$ and $-2 \in 2 + 4\mathbb{Z}$:
$$(7 + 4\mathbb{Z}) + (-2 + 4\mathbb{Z}) = 5 + 4\mathbb{Z}.$$
Same answer. ✓ This is exactly "clock arithmetic": $3$ o'clock plus $2$ hours on a 4-hour clock is $1$ o'clock, no matter how many full laps you add in.

**$S_3/A_3$.** The cosets are $A_3$ (the rotations) and $yA_3 = \{y, xy, x^2y\}$ (the reflections), from [Homomorphisms §5.5](Homomorphisms.md). The table:

| $\cdot$  | $A_3$    | $yA_3$   |
| -------- | -------- | -------- |
| $A_3$    | $A_3$    | $yA_3$   |
| $yA_3$   | $yA_3$   | $A_3$    |

The bottom-right entry is $yA_3 \cdot yA_3 = y^2A_3 = A_3$. So $S_3/A_3 \cong C_2$, and the table is the familiar rule

> rotation $\cdot$ rotation $=$ rotation, rotation $\cdot$ reflection $=$ reflection, reflection $\cdot$ reflection $=$ rotation,

which is the same as even $+$ even $=$ even, even $+$ odd $=$ odd, odd $+$ odd $=$ even. The quotient forgot _which_ rotation or reflection you had and kept only _what kind_.

**Why we can't do $S_3/\{1, y\}$.** $\{1, y\}$ isn't normal, and §1.1 showed exactly how the multiplication breaks. There's no group "$S_3/\{1,y\}$".

**$\mathbb{Q}/\mathbb{Z}$: infinite, yet every element has finite order.** $\mathbb{Q}$ is abelian, so $\mathbb{Z}$ is normal and $\mathbb{Q}/\mathbb{Z}$ exists. Two rationals are the same here when they differ by an integer, so each class has exactly one name in $[0, 1)$, and the group is "fractions, added mod $1$".

**Claim.** If $\gcd(a, b) = 1$ and $b \ge 1$, the class $\tfrac{a}{b} + \mathbb{Z}$ has order exactly $b$.

_Proof._ $b \cdot \tfrac{a}{b} = a \in \mathbb{Z}$, so $b$ copies give the identity $0 + \mathbb{Z}$. Conversely, if $k \cdot \tfrac{a}{b} = \tfrac{ka}{b} \in \mathbb{Z}$, then $b \mid ka$, and since $\gcd(a, b) = 1$ this forces $b \mid k$. So no smaller positive $k$ works. $\blacksquare$

| class | order | why |
| ----- | ----- | --- |
| $\tfrac12 + \mathbb{Z}$ | $2$ | $\tfrac12 + \tfrac12 = 1 \equiv 0$ |
| $\tfrac23 + \mathbb{Z}$ | $3$ | $\tfrac23, \tfrac43 \equiv \tfrac13, \tfrac63 \equiv 0$ |
| $\tfrac{2}{4} + \mathbb{Z}$ | $2$, not $4$ | it's the same class as $\tfrac12$: reduce first! |
| $\tfrac{5}{6} + \mathbb{Z}$ | $6$ | $\gcd(5, 6) = 1$ |

But the group is infinite: $\tfrac12, \tfrac13, \tfrac14, \dots$ are all different classes, because $\tfrac1m - \tfrac1n$ lies strictly between $-1$ and $1$ and isn't $0$, so it's never an integer. So an infinite group can still have every element of finite order. Compare $\mathbb{R}/\mathbb{Z}$ (see §3.1), where $\sqrt2 + \mathbb{Z}$ has infinite order, since $k\sqrt2 \in \mathbb{Z}$ with $k \ge 1$ would make $\sqrt2$ rational. Picture $\mathbb{Q}/\mathbb{Z}$ as the points of the circle a rational fraction of a full turn round; they are exactly the roots of unity $e^{2\pi i a/b}$.

## 3. The First Isomorphism Theorem

Here's the payoff. A homomorphism $\varphi$ collapses each coset of its kernel to one point of the image ([Homomorphisms §5.3](Homomorphisms.md)). The quotient $G/\ker\varphi$ also collapses each coset of the kernel to one point. So they should be the same group, and they are.

**Theorem (First Isomorphism Theorem).** Let $\varphi : G \to G'$ be a homomorphism with kernel $K$. Then
$$\bar\varphi : G/K \to \operatorname{im}\varphi, \qquad aK \mapsto \varphi(a)$$
is a well-defined isomorphism. In short,
$$\boxed{\,G/\ker\varphi \;\cong\; \operatorname{im}\varphi\,}$$

_Proof._ Everything rests on [Homomorphisms §4.1](Homomorphisms.md) together with the coset rule $aK = bK \iff a^{-1}b \in K$:
$$aK = bK \iff a^{-1}b \in K \iff \varphi(a) = \varphi(b).$$

- **Well-defined** is the "$\Rightarrow$" direction: if two names $a, b$ give the same coset, they give the same value $\varphi(a) = \varphi(b)$.
- **Injective** is the "$\Leftarrow$" direction: if $\bar\varphi(aK) = \bar\varphi(bK)$, then $aK = bK$.
- **Homomorphism:** $\bar\varphi(aK \cdot bK) = \bar\varphi(abK) = \varphi(ab) = \varphi(a)\varphi(b) = \bar\varphi(aK)\,\bar\varphi(bK)$.
- **Surjective onto $\operatorname{im}\varphi$:** every element of the image is some $\varphi(a) = \bar\varphi(aK)$. $\blacksquare$

I love how the one equivalence does double duty: read left to right it's well-definedness, read right to left it's injectivity.

**The factorisation picture.** Since $\bar\varphi(\pi(a)) = \bar\varphi(aK) = \varphi(a)$, every homomorphism splits as
$$G \xrightarrow{\ \pi\ } G/K \xrightarrow{\ \bar\varphi\ } \operatorname{im}\varphi \hookrightarrow G'$$
i.e. "collapse the kernel" (surjective), then "rename" (an isomorphism), then "include" (injective). All the information loss happens in the first step, and the kernel is exactly what gets lost.

### 3.1 Examples

In each row, find the kernel and the image, and the theorem hands you an isomorphism for free:

| Homomorphism $\varphi$                                                        | Kernel                               | Image                     | Conclusion                                                        |
| ----------------------------------------------------------------------------- | ------------------------------------ | ------------------------- | ----------------------------------------------------------------- |
| $\det : GL_n(\mathbb{R}) \to \mathbb{R}^\times$                               | $SL_n(\mathbb{R})$                   | $\mathbb{R}^\times$       | $GL_n(\mathbb{R})/SL_n(\mathbb{R}) \cong \mathbb{R}^\times$       |
| $\operatorname{sign} : S_n \to \{\pm 1\}$, $n \ge 2$                          | $A_n$                                | $\{\pm 1\}$               | $S_n/A_n \cong C_2$                                               |
| $\mathbb{Z} \to G$, $k \mapsto a^k$, with $\lvert a \rvert = n$               | $n\mathbb{Z}$                        | $\langle a \rangle$       | $\mathbb{Z}/n\mathbb{Z} \cong \langle a \rangle$                  |
| $\lvert\cdot\rvert : \mathbb{C}^\times \to \mathbb{R}^\times$                 | the unit circle $U$                  | $\mathbb{R}_{>0}$         | $\mathbb{C}^\times/U \cong \mathbb{R}_{>0}$                       |
| $\mathbb{R}^2 \to \mathbb{R}$, $(x, y) \mapsto x$                             | the $y$-axis                         | $\mathbb{R}$              | $\mathbb{R}^2/(y\text{-axis}) \cong \mathbb{R}$                   |
| $(\mathbb{R}, +) \to \mathbb{C}^\times$, $\theta \mapsto e^{2\pi i\theta}$    | $\mathbb{Z}$                         | $U$                       | $\mathbb{R}/\mathbb{Z} \cong U$                                   |

Some comments, because each row is telling a little story:

- **$\det$.** It's onto $\mathbb{R}^\times$ because $\det \operatorname{diag}(a, 1, \dots, 1) = a$. So "invertible matrices, up to volume-preserving ones" is just "the nonzero reals". The quotient remembers only the scaling factor.
- **$\operatorname{sign}$.** It's onto because a transposition has sign $-1$. Comparing orders gives $|S_n|/|A_n| = 2$, so $|A_n| = \dfrac{n!}{2}$: exactly half the permutations are even. For $n = 3$ that's the $S_3/A_3$ table from §2.2.
- **Powers of $a$.** Every cyclic group of order $n$ is isomorphic to $\mathbb{Z}/n\mathbb{Z}$. This is the clean reason we could talk about "the" cyclic group $C_n$ in [Cyclic Groups §1.1](CyclicGroups.md).
- **Absolute value.** A nonzero complex number is "a length times a direction". Quotienting by the unit circle forgets the direction and keeps the length.
- **The plane.** This is the "look at the plane from below" picture of [Homomorphisms §5.1](Homomorphisms.md), now stated as an isomorphism.
- **$\mathbb{R}/\mathbb{Z}$.** Here's my favourite. In $\mathbb{R}/\mathbb{Z}$, two reals are the same if they differ by an integer, so you only keep the fractional part, and $0.99 + 0.02 = 0.01$. That is the real line **wrapped around a circle** of circumference $1$, and the theorem says it's literally the unit circle under multiplication of complex numbers.

## 4. Using the theorem: what can a homomorphism look like?

The theorem says the image of $\varphi$ is a copy of $G/\ker\varphi$. So once you know the normal subgroups of $G$, you know every possible image, before writing down a single map.

### 4.1 The size of the image divides both orders

**Corollary.** If $G$ and $G'$ are finite and $\varphi : G \to G'$ is a homomorphism, then $|\operatorname{im}\varphi|$ divides both $|G|$ and $|G'|$. In particular, if $\gcd(|G|, |G'|) = 1$, then $\varphi$ is trivial.

_Proof._ By the theorem, $|\operatorname{im}\varphi| = |G/\ker\varphi| = |G|/|\ker\varphi|$, which divides $|G|$. Also $\operatorname{im}\varphi$ is a subgroup of $G'$ ([Homomorphisms §3](Homomorphisms.md)), so its order divides $|G'|$ by [Lagrange](Lagrange.md). If the gcd is $1$, the image has order $1$, so everything goes to $1'$. $\blacksquare$

**Example.** Every homomorphism $C_5 \to S_3$ is trivial, since $\gcd(5, 6) = 1$. Sanity check: a nontrivial one would send a generator to an element of order $5$ (its order divides $5$ and isn't $1$), and $S_3$ has no such element. ✓

### 4.2 Every homomorphism out of $S_3$

**Step 1: the normal subgroups of $S_3$.** The kernel must be normal ([Homomorphisms §8](Homomorphisms.md)). Lagrange says subgroups of $S_3$ have order $1, 2, 3$ or $6$, and we listed them all in [Groups §8.7](Groups.md). The ones of order $1$ and $6$ are normal, and so is $A_3$ ([Homomorphisms §7.1](Homomorphisms.md)). None of the three of order $2$ are, because conjugating by $x$ moves each reflection to a different one:

| Subgroup       | Conjugate by $x$                     | Still inside? |
| -------------- | ------------------------------------ | ------------- |
| $\{1, y\}$     | $xyx^{-1} = x^2y$                    | no            |
| $\{1, xy\}$    | $x(xy)x^{-1} = x^2(yx^2) = x^3y = y$ | no            |
| $\{1, x^2y\}$  | $x(x^2y)x^{-1} = yx^2 = xy$          | no            |

(These use $x^{-1} = x^2$ and $yx^2 = xy$ from [Groups §8.4](Groups.md).) Geometrically: rotating the triangle carries each mirror axis to a different axis, so no single reflection "looks the same from every point of view".

So the normal subgroups of $S_3$ are exactly $\{1\}$, $A_3$ and $S_3$.

**Step 2: read off the images.**

| $\ker\varphi$ | $\lvert\operatorname{im}\varphi\rvert = 6/\lvert\ker\varphi\rvert$ | $\operatorname{im}\varphi \cong$ | What $\varphi$ is                                          |
| ------------- | ------------------------------------------------------------------ | -------------------------------- | ---------------------------------------------------------- |
| $S_3$         | $1$                                                                | trivial group                    | the trivial map                                            |
| $A_3$         | $2$                                                                | $S_3/A_3 \cong C_2$              | "rotation or reflection?", i.e. the sign, up to renaming   |
| $\{1\}$       | $6$                                                                | $S_3$                            | injective: a copy of $S_3$ sitting inside $G'$             |

**Consequences, all without computing a single map:**

- **No homomorphism from $S_3$ onto $C_3$.** That would need a kernel of order $2$, and there's no normal one. In fact every homomorphism $S_3 \to C_3$ is trivial: the image has order $1$, $2$ or $6$, and must also divide $3$.
- **$S_3$ has no quotient of order $3$**, even though $3$ divides $6$. (Compare the warning in [Lagrange §3](Lagrange.md): divisors of $|G|$ don't automatically show up.)
- **Any homomorphism $S_3 \to G'$ into an abelian group $G'$ has $A_3$ inside its kernel.** The image is abelian, so it can't be all of $S_3$ (which isn't abelian), so the kernel is $A_3$ or $S_3$. An abelian group can only "see" whether you rotated or reflected, never which rotation.

## Summary

- Coset multiplication $(aN)(bN) = abN$ is well-defined **exactly** when $N$ is normal.
- Then the cosets form the quotient group $G/N$, with identity $N$, inverses $a^{-1}N$, and $\lvert G/N \rvert = \lvert G \rvert / \lvert N \rvert$.
- $\pi : G \to G/N$ is a surjective homomorphism with kernel $N$, so normal subgroups are exactly kernels.
- **First Isomorphism Theorem:** $G/\ker\varphi \cong \operatorname{im}\varphi$ via $aK \mapsto \varphi(a)$.
- Examples: $GL_n/SL_n \cong \mathbb{R}^\times$, $S_n/A_n \cong C_2$, $\mathbb{Z}/n\mathbb{Z} \cong C_n$, $\mathbb{R}/\mathbb{Z} \cong$ the circle.
- $\lvert\operatorname{im}\varphi\rvert$ divides $\lvert G \rvert$ and $\lvert G' \rvert$; knowing the normal subgroups of $G$ tells you every possible image.
