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
