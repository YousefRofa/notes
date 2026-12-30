# Group Actions

Up to now groups have mostly just multiplied among themselves. But the reason groups exist at all is that they **do things to stuff**: $S_3$ shuffles the corners of a triangle ([Groups §8.6](Groups.md)), $GL_n$ moves vectors around. A group action is the formal version of "the group does things to a set". Artin calls this an _operation_ of $G$ on $S$.

## 1. The definition

**Definition:** An _action_ of a group $G$ on a set $S$ is a map
$$G \times S \to S, \qquad (g, s) \mapsto g * s,$$
such that for all $g, g' \in G$ and $s \in S$:

1. **identity:** $1 * s = s$;
2. **associativity:** $(gg') * s = g * (g' * s)$.

In words: doing nothing does nothing, and "do $g'$, then do $g$" is the same as doing the single element $gg'$. (Right to left again, just like composing permutations in [Groups §7.2](Groups.md).)

Standard examples, one line each:

- $S_n$ acts on $\{1, \dots, n\}$ by $p * i = p(i)$.
- $GL_n(\mathbb{R})$ acts on $\mathbb{R}^n$ by $A * v = Av$.
- $G$ acts on itself by left multiplication, $g * s = gs$, or by conjugation, $g * s = gsg^{-1}$ ([Homomorphisms §6](Homomorphisms.md)).

### 1.1 Example: the rotations of a square

Label the corners of a square $1, 2, 3, 4$ going anticlockwise, and let $\rho$ be the rotation by $90°$ anticlockwise. The rotation group is $C_4 = \{1, \rho, \rho^2, \rho^3\}$, and it acts on the set of corners:

| $g$ | $g * 1$ | $g * 2$ | $g * 3$ | $g * 4$ | as a permutation |
| --- | ------- | ------- | ------- | ------- | ---------------- |
| $1$ | $1$ | $2$ | $3$ | $4$ | $e$ |
| $\rho$ | $2$ | $3$ | $4$ | $1$ | $(1\,2\,3\,4)$ |
| $\rho^2$ | $3$ | $4$ | $1$ | $2$ | $(1\,3)(2\,4)$ |
| $\rho^3$ | $4$ | $1$ | $2$ | $3$ | $(1\,4\,3\,2)$ |

The axioms are just geometry: rotating by $0°$ moves nothing, and rotating by $90°$ then $180°$ is rotating by $270°$. The last column is the copy of $C_4$ inside $S_4$ from [Cyclic Groups §4.4](CyclicGroups.md). That's no coincidence:

**Proposition.** For each $g \in G$, the map $m_g : S \to S$, $s \mapsto g * s$, is a permutation of $S$, and $g \mapsto m_g$ is a homomorphism from $G$ to the group of permutations of $S$.

_Proof._ The associativity axiom says exactly $m_{gg'} = m_g \circ m_{g'}$, which is the homomorphism property. Then $m_g \circ m_{g^{-1}} = m_{1} = \mathrm{id}$ and likewise $m_{g^{-1}} \circ m_g = \mathrm{id}$ (that's the identity axiom), so $m_g$ has an inverse and is a bijection ([Groups §7.1](Groups.md)). $\blacksquare$

> So an action is really just a way of turning every group element into a shuffle of $S$, compatibly with multiplication. The table above is that homomorphism $C_4 \to S_4$ written out.

### 1.2 When the action can't tell elements apart

The homomorphism $g \mapsto m_g$ doesn't have to be injective. Its kernel is
$$K = \{\, g \in G : g * s = s \text{ for every } s \in S \,\},$$
the elements that do nothing at all to $S$. The action is called **faithful** when $K = \{1\}$, i.e. different group elements always shuffle $S$ differently. $K$ is a kernel, so it's a normal subgroup ([Homomorphisms §8](Homomorphisms.md)).

**Example.** Let $C_4$ act on the two **diagonals** of the square, $d_{13}$ (joining corners $1, 3$) and $d_{24}$ (joining $2, 4$). Read off from the table in §1.1 where each rotation sends the corners:

| $g$ | $g * d_{13}$ | $g * d_{24}$ | as a permutation of the diagonals |
| --- | ------------ | ------------ | --------------------------------- |
| $1$ | $d_{13}$ | $d_{24}$ | identity |
| $\rho$ | $d_{24}$ | $d_{13}$ | swap |
| $\rho^2$ | $d_{13}$ | $d_{24}$ | identity |
| $\rho^3$ | $d_{24}$ | $d_{13}$ | swap |

($\rho^2$ sends corner $1 \mapsto 3$ and $3 \mapsto 1$, so it turns $d_{13}$ end to end but it's still the same line.) So $K = \{1, \rho^2\}$ and this action is **not** faithful. By the [First Isomorphism Theorem](QuotientGroups.md), the image is $C_4/\{1, \rho^2\}$, a group of order $2$: the diagonals can only see whether you turned an odd or an even number of quarter turns.

The action on the corners, by contrast, is faithful: only the identity row of the table in §1.1 fixes all four corners. So the same group can act faithfully on one set and blurrily on another.

## 2. Orbits and stabilizers

Fix a point $s \in S$ and ask two questions: **where can $s$ go?** and **who leaves $s$ alone?**

**Definition:** The _orbit_ of $s$ is $O_s = \{\, g * s : g \in G \,\}$, and the _stabilizer_ of $s$ is $G_s = \{\, g \in G : g * s = s \,\}$.

The orbit lives in $S$, the stabilizer lives in $G$. Two different kinds of object, and they'll turn out to be tightly linked in §3.

**Proposition.** (a) The orbits partition $S$. (b) Each stabilizer $G_s$ is a subgroup of $G$.

_Proof._ (a) Say $s \sim s'$ if $s' = g * s$ for some $g$. The orbits are the classes of $\sim$, so by [Lagrange §1.2](Lagrange.md) it's enough to check that $\sim$ is an equivalence relation. Each axiom uses one group fact, just like cosets did in [Lagrange §2](Lagrange.md):

- **reflexive:** $s = 1 * s$;
- **symmetric:** if $s' = g * s$, then $g^{-1} * s' = (g^{-1}g) * s = s$;
- **transitive:** if $s' = g * s$ and $s'' = h * s'$, then $s'' = (hg) * s$.

(b) $1 * s = s$, so $1 \in G_s$. If $g, h \in G_s$, then $(gh) * s = g * (h * s) = g * s = s$, and $g^{-1} * s = g^{-1} * (g * s) = 1 * s = s$. $\blacksquare$

An action with only one orbit is called **transitive**: you can get from any point to any other.

### 2.1 Example: the square again

Let $C_4 = \{1, \rho, \rho^2, \rho^3\}$ act on three different sets attached to the square from §1.1: the $4$ corners, the $2$ diagonals $d_{13}$ and $d_{24}$, and the single centre point $c$.

| Point | Orbit | Stabilizer |
| ----- | ----- | ---------- |
| corner $1$ | all $4$ corners | $\{1\}$ |
| diagonal $d_{13}$ | $\{d_{13}, d_{24}\}$ | $\{1, \rho^2\}$ |
| centre $c$ | $\{c\}$ | all of $C_4$ |

For the diagonals: $\rho$ turns $d_{13}$ into $d_{24}$, while $\rho^2$ swaps corners $1 \leftrightarrow 3$, so it flips $d_{13}$ end to end but leaves it as the same line. The more a point gets moved around, the fewer elements fix it. And look at the sizes: $4 \cdot 1 = 2 \cdot 2 = 1 \cdot 4 = 4 = \lvert C_4 \rvert$ every time. That's not a coincidence either, it's the next section.

### 2.2 Stabilizers along an orbit are conjugate

The table above shows one stabilizer per orbit, as if it didn't matter which point we picked. It doesn't, up to conjugation:

**Proposition.** If $t = g * s$, then $G_t = g\,G_s\,g^{-1}$.

_Proof._ If $h \in G_s$, then
$$(ghg^{-1}) * t = (ghg^{-1}g) * s = g * (h * s) = g * s = t,$$
so $ghg^{-1} \in G_t$, which shows $gG_sg^{-1} \subseteq G_t$. Since $s = g^{-1} * t$, the same argument with $g^{-1}$ in place of $g$ gives $g^{-1}G_tg \subseteq G_s$, i.e. $G_t \subseteq gG_sg^{-1}$. $\blacksquare$

Intuition: to fix $t$, walk back to $s$, do something that fixes $s$, then walk forward again. In particular every point of an orbit has a stabilizer of the same size, which Orbit–Stabilizer (§3) needs to be true anyway.

**Example: $S_3$ on the corners of a triangle.** With $x = (1\,2\,3)$ and $y = (1\,2)$ from [Groups §8.2](Groups.md), each corner is fixed by exactly one reflection:

| Corner | Stabilizer | Relation |
| ------ | ---------- | -------- |
| $3$ | $\{1, y\}$ | start here |
| $1 = x * 3$ | $\{1, x^2y\}$ | $= x\{1, y\}x^{-1}$, since $xyx^{-1} = x^2y$ |
| $2 = x * 1$ | $\{1, xy\}$ | $= x\{1, x^2y\}x^{-1}$, since $x(x^2y)x^{-1} = yx^2 = xy$ |

(The conjugations are the ones computed in [Quotient Groups §4.2](QuotientGroups.md).) So the three subgroups of order $2$ are conjugate because they are the stabilizers of three corners in one orbit. And when $G$ is abelian, conjugation does nothing, so all points of an orbit have the **same** stabilizer: that's why both diagonals in §2.1 are fixed by exactly $\{1, \rho^2\}$.

## 3. The Orbit–Stabilizer Theorem

**Theorem (Orbit–Stabilizer).** Let $G$ act on $S$ and let $s \in S$. Then
$$gG_s \longmapsto g * s$$
is a well-defined bijection from the left cosets of $G_s$ to the orbit $O_s$. So $\lvert O_s \rvert = [G : G_s]$, and if $G$ is finite,
$$\boxed{\,\lvert G \rvert = \lvert O_s \rvert \cdot \lvert G_s \rvert\,}$$

_Proof._ For $g, g' \in G$,
$$g * s = g' * s \iff (g^{-1}g') * s = s \iff g^{-1}g' \in G_s \iff gG_s = g'G_s.$$
(For the first step apply $g^{-1}$ to both sides, or $g$ to go back; the last step is the coset rule from [Homomorphisms §5.4](Homomorphisms.md).) Read right to left, this says the map is **well-defined**; read left to right, it's **injective**. It's **surjective** because every point of $O_s$ is $g * s$ for some $g$. Finally $\lvert G \rvert = [G : G_s]\,\lvert G_s \rvert$ is [Lagrange](Lagrange.md). $\blacksquare$

Same double-duty trick as in the [First Isomorphism Theorem](QuotientGroups.md)! The idea: the elements sending $s$ to a given spot $t$ form exactly one coset of $G_s$, so $G$ splits into $\lvert O_s \rvert$ blocks, each of size $\lvert G_s \rvert$. In particular, **the size of every orbit divides $\lvert G \rvert$**.

### 3.1 Example: how many rotations does a cube have?

Let $G$ be the group of rotations of a cube. Listing them all is annoying, but counting them is easy. Let $G$ act on the $6$ faces. Any face can be rotated to any other, so the orbit of the top face is all $6$ faces. A rotation that keeps the top face on top has to spin about the vertical axis, by $0°$, $90°$, $180°$ or $270°$, so the stabilizer has $4$ elements. So
$$\lvert G \rvert = 6 \cdot 4 = 24.$$

The fun part is that you get the same answer whatever you let $G$ act on:

| Action on | Orbit size | Stabilizer of one of them | Product |
| --------- | ---------- | ------------------------- | ------- |
| faces | $6$ | spins about the axis through the face: $4$ | $24$ |
| corners | $8$ | spins about the long diagonal through the corner, by $0°, 120°, 240°$: $3$ | $24$ |
| edges | $12$ | identity and the $180°$ flip about the axis through the edge's midpoint: $2$ | $24$ |

Three completely different counts, one group, always $24$. ✓

## 4. The class equation

Now point the machinery at the most interesting set a group can act on: **itself, by conjugation**, $g * x = gxg^{-1}$. (It's an action: $1x1^{-1} = x$, and $(gh)x(gh)^{-1} = g(hxh^{-1})g^{-1}$.) The two pieces of §2 get new names:

- the orbit of $x$ is its **conjugacy class** $C(x) = \{\, gxg^{-1} : g \in G \,\}$, all the ways $x$ looks from different points of view ([Homomorphisms §6](Homomorphisms.md));
- the stabilizer of $x$ is its **centralizer** $Z(x) = \{\, g : gxg^{-1} = x \,\} = \{\, g : gx = xg \,\}$, everything that commutes with $x$.

An element has a one-point class exactly when everything commutes with it. Those elements form the **centre** $Z = \{\, z : zg = gz \text{ for all } g \,\}$.

**Theorem (Class equation).** If $G$ is finite and $C_1, \dots, C_k$ are its conjugacy classes, then
$$\lvert G \rvert = \lvert C_1 \rvert + \lvert C_2 \rvert + \dots + \lvert C_k \rvert,$$
and every $\lvert C_i \rvert$ divides $\lvert G \rvert$. Exactly $\lvert Z \rvert$ of the terms are equal to $1$.

_Proof._ The classes are the orbits of an action, so they partition $G$ (§2), and adding up the sizes of the pieces gives $\lvert G \rvert$. By Orbit–Stabilizer (§3), $\lvert C(x) \rvert = [G : Z(x)]$, which divides $\lvert G \rvert$. Finally $\lvert C(x) \rvert = 1$ means $gxg^{-1} = x$ for all $g$, i.e. $x \in Z$, and each such $x$ is its own one-element class. $\blacksquare$

### 4.1 Example: $S_3$

By [Homomorphisms §6.1](Homomorphisms.md), conjugating just relabels a cycle, so the classes are the cycle shapes:

| Class | Elements | Size | Centralizer of one of them |
| ----- | -------- | ---- | -------------------------- |
| identity | $1$ | $1$ | all of $S_3$, order $6$ |
| rotations | $x, x^2$ | $2$ | $A_3 = \{1, x, x^2\}$, order $3$ |
| reflections | $y, xy, x^2y$ | $3$ | $\{1, y\}$, order $2$ |

So the class equation of $S_3$ is
$$6 = 1 + 2 + 3.$$
Every term divides $6$ ✓, each row has size $\times$ centralizer $= 6$ ✓, and only one term is $1$, so the centre of $S_3$ is just $\{1\}$: nothing except the identity commutes with everything. (Check the reflection row: $y$ commutes with $1$ and $y$, but $xy = (1\,3) \neq (2\,3) = yx$ from [Groups §8.2](Groups.md), and similarly for $x^2$, $xy$, $x^2y$.)

> The class equation is a strong constraint. For a group of order $6$ the terms have to be divisors of $6$, there has to be a $1$ for the identity, and they have to add up to $6$. Next section: what this forces when $\lvert G \rvert$ is a prime power.

## 5. Groups of prime power order have a centre

A **$p$-group** is a group of order $p^e$ with $p$ prime and $e \ge 1$. These turn out to be very far from $S_3$-style "nothing commutes":

**Theorem.** If $\lvert G \rvert = p^e$ with $e \ge 1$, then $p$ divides $\lvert Z \rvert$. In particular the centre is not just $\{1\}$.

_Proof._ Every term of the class equation divides $p^e$, so it is a power of $p$: either $1$, or a multiple of $p$. The terms equal to $1$ are exactly the elements of $Z$ (§4), so
$$p^e = \lvert Z \rvert + (\text{a sum of multiples of } p).$$
Then $\lvert Z \rvert = p^e - (\text{multiple of } p)$ is a multiple of $p$. Since $1 \in Z$, $\lvert Z \rvert \ge 1$, so in fact $\lvert Z \rvert \ge p$. $\blacksquare$

The intuition: the big classes all come in chunks of $p$, so they can never add up to "everything except the identity". Something else must be left over as a class of size $1$.

### 5.1 Example: the symmetries of a square

Let $D_4$ be all $8$ symmetries of the square from §1.1: the four rotations $1, \rho, \rho^2, \rho^3$ plus four reflections. As permutations of the corners, the reflections are $(2\,4)$ and $(1\,3)$ (in the diagonals) and $(1\,2)(3\,4)$ and $(1\,4)(2\,3)$ (in the lines through midpoints of opposite edges). Here $\lvert D_4 \rvert = 8 = 2^3$, so the theorem promises a centre of order $2$, $4$ or $8$.

Conjugate using the relabelling rule of [Homomorphisms §6.1](Homomorphisms.md), with $g$ ranging over $D_4$:

| Class | Why | Size |
| ----- | --- | ---- |
| $\{1\}$ | identity | $1$ |
| $\{\rho^2\}$ | $\rho^2 = (1\,3)(2\,4)$ swaps the ends of each diagonal, and every symmetry maps diagonals to diagonals | $1$ |
| $\{\rho, \rho^3\}$ | $(2\,4)\,\rho\,(2\,4)^{-1} = (1\,4\,3\,2) = \rho^3$: a rotation seen in a mirror turns the other way | $2$ |
| diagonal reflections | $\rho\,(2\,4)\,\rho^{-1} = (3\,1)$ | $2$ |
| edge reflections | $\rho\,(1\,2)(3\,4)\,\rho^{-1} = (2\,3)(4\,1)$ | $2$ |

(A diagonal reflection can't be conjugate to an edge reflection: one is a single swap, the other is two swaps.) So
$$8 = 1 + 1 + 2 + 2 + 2,$$
and the centre is $Z = \{1, \rho^2\}$, of order $2$ ✓. Geometrically: the half-turn is the one non-trivial symmetry that looks the same from every point of view. Compare $S_3$, where $6 = 1 + 2 + 3$ has a lone $1$. That's allowed there because $6$ isn't a prime power.

## 6. Groups of order $p^2$ are abelian

§5 says a $p$-group has a non-trivial centre. With one more lemma, that's enough to classify groups of order $p^2$ completely. ($Z$ is always normal, since $gzg^{-1} = z$ for $z \in Z$, so $G/Z$ makes sense.)

**Lemma.** If $G/Z$ is cyclic, then $G$ is abelian.

_Proof._ Say $G/Z = \langle aZ \rangle$. Every $g$ lies in some coset $a^iZ$, so $g = a^iz$ with $z \in Z$. Take $g = a^iz$ and $h = a^jw$ with $z, w \in Z$. Central elements slide past anything, so
$$gh = a^i z\, a^j w = a^{i+j} zw, \qquad hg = a^j w\, a^i z = a^{i+j} wz = a^{i+j} zw. \qquad \blacksquare$$

So $G/Z$ is never cyclic unless it's trivial: the centre can't be "almost everything".

**Theorem.** If $\lvert G \rvert = p^2$, then $G$ is abelian, and $G \cong C_{p^2}$ or $G \cong C_p \times C_p$.

_Proof._ By §5, $\lvert Z \rvert$ is $p$ or $p^2$. If it were $p$, then $G/Z$ would have order $p$, so it would be cyclic ([Lagrange §4](Lagrange.md), Corollary 3), so $G$ would be abelian by the lemma. But then $Z = G$ has order $p^2$, a contradiction. So $Z = G$ and $G$ is abelian.

If some element has order $p^2$, it generates $G$ and $G \cong C_{p^2}$. Otherwise every $a \neq 1$ has order $p$ (orders divide $p^2$). Pick $a \neq 1$, let $H = \langle a \rangle$, pick $b \notin H$ and let $K = \langle b \rangle$. Then $H \cap K$ is a subgroup of $K$, so it has order $1$ or $p$; it can't be all of $K$, since $b \notin H$. So $H \cap K = \{1\}$, both are normal ($G$ is abelian), and $\lvert H \rvert\,\lvert K \rvert = p^2 = \lvert G \rvert$, so $G \cong H \times K \cong C_p \times C_p$ by [Product Groups §3](ProductGroups.md). $\blacksquare$

### 6.1 Examples

- **$p = 2$:** a group of order $4$ is $C_4$ or $C_2 \times C_2 \cong V_4$. That's the classification from [Cyclic Groups §4.3](CyclicGroups.md), now with no multiplication-table case-bashing.
- **$p = 3$:** a group of order $9$ is $C_9$ or $C_3 \times C_3$, and they're different since every element of $C_3 \times C_3$ has order dividing $3$ ([Product Groups §2](ProductGroups.md)).
- **$p^3$ is too big:** $D_4$ has order $2^3$ and isn't abelian. The lemma still says something there: $D_4/Z$ has order $8/2 = 4$ (§5.1) and can't be cyclic, so $D_4/Z \cong V_4$.

## 7. Counting orbits

Orbit–Stabilizer counts the points in **one** orbit. Often the real question is "how many orbits are there?", e.g. how many genuinely different ways to colour something are there, if rotated copies count as the same? For $g \in G$ let
$$\operatorname{Fix}(g) = \{\, s \in S : g * s = s \,\}$$
be the set of points that $g$ leaves alone.

**Theorem (counting orbits, usually called Burnside's lemma).** If a finite group $G$ acts on a finite set $S$, then
$$\text{number of orbits} = \frac{1}{\lvert G \rvert} \sum_{g \in G} \lvert \operatorname{Fix}(g) \rvert.$$

_Proof._ Count the pairs $(g, s)$ with $g * s = s$ in two ways. Grouping by $g$ gives $\sum_g \lvert \operatorname{Fix}(g) \rvert$; grouping by $s$ gives $\sum_s \lvert G_s \rvert$. By Orbit–Stabilizer (§3), $\lvert G_s \rvert = \lvert G \rvert / \lvert O_s \rvert$, so
$$\sum_{g} \lvert \operatorname{Fix}(g) \rvert = \lvert G \rvert \sum_{s \in S} \frac{1}{\lvert O_s \rvert}.$$
Now split the last sum orbit by orbit: an orbit $O$ has $\lvert O \rvert$ points, each contributing $1/\lvert O \rvert$, so each orbit contributes exactly $1$. So the sum is the number of orbits. $\blacksquare$

In words: the number of orbits is the **average** number of fixed points.

### 7.1 Example: colouring the corners of a square

Colour each corner of the square from §1.1 black or white, so there are $2^4 = 16$ colourings, and let $C_4$ rotate them. A rotation fixes a colouring exactly when the colour is constant along each cycle of its permutation (§1.1), so it fixes $2^{\text{number of cycles}}$ colourings:

| $g$ | cycles on the corners | $\lvert \operatorname{Fix}(g) \rvert$ |
| --- | --------------------- | ------------------------------------- |
| $1$ | $(1)(2)(3)(4)$ | $2^4 = 16$ |
| $\rho$ | $(1\,2\,3\,4)$ | $2^1 = 2$ |
| $\rho^2$ | $(1\,3)(2\,4)$ | $2^2 = 4$ |
| $\rho^3$ | $(1\,4\,3\,2)$ | $2^1 = 2$ |

So there are $\dfrac{16 + 2 + 4 + 2}{4} = 6$ colourings up to rotation. Check by hand: all white, one black corner, two adjacent black, two opposite black, three black, all black. Six ✓, and nobody had to list sixteen pictures and sort them into piles.
