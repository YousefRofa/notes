# Equivalence Relations and Lagrange's Theorem

Lagrange's theorem says the order of a subgroup divides the order of the group. It's one of those results that sounds like magic the first time and obvious the second time. The trick is that cosets chop the group into equal-sized pieces, and to say that properly we first need equivalence relations.

## 1. Equivalence relations

**Definition:** A _relation_ $\sim$ on a set $S$ is an **equivalence relation** if for all $a, b, c \in S$:

1. **reflexive:** $a \sim a$;
2. **symmetric:** $a \sim b \Rightarrow b \sim a$;
3. **transitive:** $a \sim b$ and $b \sim c \Rightarrow a \sim c$.

It's the abstract version of "is the same as, for the purpose I care about".

**Examples.**

- Equality $=$ on any set. (The most boring one.)
- "Has the same birthday as" on people.
- Congruence mod $n$ on $\mathbb{Z}$: $a \equiv b \pmod n$ iff $n \mid (b - a)$.
- Isomorphism $\cong$ on groups (see [Isomorphisms §3](Isomorphisms.md)).

**Non-examples.** $\le$ on $\mathbb{R}$ is not symmetric. "Is a friend of" is usually not transitive (sadly).

### 1.1 Equivalence classes

**Definition:** The _equivalence class_ of $a$ is
$$[a] = \{\, b \in S : b \sim a \,\},$$
everything that is "the same as" $a$.

For congruence mod 3 on $\mathbb{Z}$ there are three classes:
$$[0] = \{\dots, -3, 0, 3, 6, \dots\}, \quad [1] = \{\dots, -2, 1, 4, 7, \dots\}, \quad [2] = \{\dots, -1, 2, 5, 8, \dots\}.$$

### 1.2 Equivalence relations are the same thing as partitions

A **partition** of $S$ is a way of cutting $S$ into nonempty pieces that don't overlap and that together cover all of $S$.

**Proposition.** The equivalence classes of an equivalence relation partition $S$. Conversely, every partition comes from the equivalence relation "is in the same piece as".

_Proof of the first part._ Every $a$ is in its own class, $a \in [a]$, by reflexivity, so the classes cover $S$ and none is empty. Now suppose two classes overlap, say $c \in [a] \cap [b]$. Then $c \sim a$ and $c \sim b$, so by symmetry and transitivity $a \sim b$. Then any $x \in [a]$ has $x \sim a \sim b$, so $x \in [b]$, and similarly the other way. So $[a] = [b]$. Two classes are either **equal or disjoint**. $\blacksquare$

> So whenever you see an equivalence relation, picture the set being sliced into drawers, where each element sits in exactly one drawer.

## 2. Cosets as an equivalence relation

Let $H$ be a subgroup of $G$. Define, for $a, b \in G$,
$$a \sim b \iff a^{-1}b \in H \iff b = ah \text{ for some } h \in H.$$

This is an equivalence relation, and each of the three conditions uses one subgroup axiom:

- **reflexive:** $a^{-1}a = 1 \in H$ (identity);
- **symmetric:** if $a^{-1}b \in H$ then $(a^{-1}b)^{-1} = b^{-1}a \in H$ (inverses);
- **transitive:** if $a^{-1}b \in H$ and $b^{-1}c \in H$ then $a^{-1}b\,b^{-1}c = a^{-1}c \in H$ (closure).

The class of $a$ is the **left coset**
$$aH = \{\, ah : h \in H \,\}.$$

So by §1.2, **the left cosets of $H$ partition $G$**. (There's a longer discussion with pictures in [Homomorphisms §5](Homomorphisms.md).)

### 2.1 Only one coset is a subgroup

Only one of the cosets contains the identity, namely $1H = H$ itself. Every other coset is disjoint from $H$, so it doesn't contain $1$, so it **can't be a subgroup**. It's just a subset, a shifted copy of $H$.

Remember: not all pieces of a partition need to be groups! In $\mathbb{Z}$ with $H = 3\mathbb{Z}$, the coset $3\mathbb{Z}$ is a subgroup, but $1 + 3\mathbb{Z}$ isn't even closed: $1 + 1 = 2 \notin 1 + 3\mathbb{Z}$.

### 2.2 All cosets have the same size

**Lemma.** For any $a \in G$, the map $H \to aH$, $h \mapsto ah$, is a bijection. So $|aH| = |H|$.

_Proof._ It's surjective by the definition of $aH$. It's injective because $ah = ah'$ cancels to $h = h'$. $\blacksquare$

## 3. Lagrange's theorem

Put the two facts together: $G$ is cut into disjoint cosets, and each coset has exactly $|H|$ elements. Counting elements:

**Definition:** The _index_ $[G : H]$ is the number of left cosets of $H$ in $G$.

**Theorem (Lagrange).** If $G$ is finite and $H$ is a subgroup, then
$$|G| = [G : H]\cdot|H|.$$
In particular, **$|H|$ divides $|G|$.**

_Proof._ $G$ is the disjoint union of $[G:H]$ cosets, each of size $|H|$. $\blacksquare$

That's it! It's really just "if you cut a cake into equal slices, the slice size divides the cake size".

**What it states exactly, and what it doesn't.** Lagrange says subgroup orders must divide $|G|$. It does **not** say that for every divisor $d$ of $|G|$ there's a subgroup of order $d$. The smallest counterexample: $A_4$ has order 12 but no subgroup of order 6.

### 3.1 Example: $S_3$ and $H = \{1, y\}$

$|S_3| = 6$ and $|H| = 2$, so there should be $6/2 = 3$ cosets. Using the table in [Groups §8.5](Groups.md):
$$1H = \{1, y\}, \qquad xH = \{x, xy\}, \qquad x^2H = \{x^2, x^2y\}.$$
Three disjoint pairs covering all six elements. ✓

And the subgroup orders we found in [Groups §8.7](Groups.md) are $1, 2, 3, 6$, all divisors of 6. ✓

### 3.2 Why $A_4$ has no subgroup of order 6

I claimed above that the converse of Lagrange fails for $A_4$. Here's the proof, it's short and kind of cute.

$A_4$ is the group of even permutations of $\{1, 2, 3, 4\}$, and $|A_4| = 4!/2 = 12$. Its elements:

| Type                  | Elements                                                     | How many |
| --------------------- | ------------------------------------------------------------ | -------- |
| identity              | $e$                                                          | $1$      |
| double transpositions | $(1\,2)(3\,4),\ (1\,3)(2\,4),\ (1\,4)(2\,3)$                 | $3$      |
| 3-cycles              | $(1\,2\,3), (1\,3\,2), (1\,2\,4), (1\,4\,2), (1\,3\,4), (1\,4\,3), (2\,3\,4), (2\,4\,3)$ | $8$      |

(For the 3-cycles: choose which of the 4 numbers is fixed, then one of 2 directions for the other three, $4 \cdot 2 = 8$.)

**Lemma.** If $H$ is a subgroup of $G$ with $[G:H] = 2$, then $g^2 \in H$ for every $g \in G$.

_Proof._ If $g \in H$, then $g^2 \in H$ by closure. If $g \notin H$, there are only two cosets, $H$ and $gH$, and $g^2$ is in one of them. If $g^2 \in gH$, then $g^2 = gh$ for some $h \in H$, and cancelling $g$ gives $g = h \in H$, a contradiction. So $g^2 \in H$. $\blacksquare$

**Proposition.** $A_4$ has no subgroup of order $6$.

_Proof._ Suppose $H \le A_4$ with $|H| = 6$. Then $[A_4 : H] = 12/6 = 2$, so the lemma applies. Let $\sigma$ be any 3-cycle. Then $\sigma^3 = e$, so
$$\sigma = \sigma^4 = (\sigma^2)^2 \in H.$$
So all $8$ three-cycles are in $H$, together with $e$. That's at least $9$ elements in a group of order $6$. Contradiction! $\blacksquare$

> The intuition: an index-2 subgroup has to swallow every square, and in $A_4$ every 3-cycle is a square (of its own square). There are just too many 3-cycles to fit in half the group.

So $6 \mid 12$ but there's no subgroup of order $6$: Lagrange only goes one way.

## 4. Corollaries (where Lagrange really earns its keep)

**Corollary 1. The order of an element divides the order of the group.** Since $|x| = |\langle x \rangle|$ ([Cyclic Groups §1.1](CyclicGroups.md)) and $\langle x \rangle$ is a subgroup.

**Corollary 2. $x^{|G|} = 1$ for every $x \in G$.** Write $|G| = |x|\cdot m$; then $x^{|G|} = (x^{|x|})^m = 1$.

**Corollary 3. A group of prime order $p$ is cyclic**, generated by any non-identity element. If $x \neq 1$, then $|x|$ divides $p$ and isn't 1, so $|x| = p$ and $\langle x \rangle = G$.

So there's exactly one group of each prime order: $C_2, C_3, C_5, C_7, \dots$ This is a much faster proof than the case-bashing for order 3 in [Cyclic Groups §4.2](CyclicGroups.md).

**Corollary 4 (Fermat's little theorem).** If $p$ is prime and $p \nmid a$, then $a^{p-1} \equiv 1 \pmod p$. Apply Corollary 2 to the group $(\mathbb{Z}/p\mathbb{Z})^\times$ of nonzero residues mod $p$ under multiplication, which has order $p - 1$.

**Example: $p = 7$.** Here $(\mathbb{Z}/7\mathbb{Z})^\times = \{1, 2, 3, 4, 5, 6\}$ has order $6$, so Lagrange predicts every element has order $1$, $2$, $3$ or $6$. Let's just check by listing powers until we hit $1$:

| $a$ | $a, a^2, a^3, \dots \pmod 7$ | order of $a$ |
| --- | ---------------------------- | ------------ |
| $1$ | $1$ | $1$ |
| $2$ | $2, 4, 1$ | $3$ |
| $3$ | $3, 2, 6, 4, 5, 1$ | $6$ |
| $4$ | $4, 2, 1$ | $3$ |
| $5$ | $5, 4, 6, 2, 3, 1$ | $6$ |
| $6$ | $6, 1$ | $2$ |

Every order divides $6$ ✓, so $a^6 \equiv 1$ for all six, exactly as Fermat says. (Bonus: $3$ has order $6$, so this group is cyclic, $\cong C_6$.)

This is how you actually use Fermat: to find $3^{100} \bmod 7$, write $100 = 6 \cdot 16 + 4$, so
$$3^{100} = (3^6)^{16} \cdot 3^4 \equiv 1^{16} \cdot 3^4 \equiv 4 \pmod 7,$$
reading $3^4 \equiv 4$ off the table. No need to ever compute a 48-digit number!

**Corollary 5. Groups of order 4 have elements of order 1, 2 or 4 only.** This is what we used to classify them ([Cyclic Groups §4.3](CyclicGroups.md)).

## Summary

- Equivalence relation = reflexive + symmetric + transitive; its classes partition the set.
- $a \sim b \iff a^{-1}b \in H$ is an equivalence relation whose classes are the left cosets $aH$.
- Only $H$ itself is a subgroup; the other cosets don't contain $1$.
- All cosets have size $|H|$, so $|G| = [G:H]\,|H|$ (Lagrange).
- Consequences: $|x|$ divides $|G|$, groups of prime order are cyclic, Fermat's little theorem.
