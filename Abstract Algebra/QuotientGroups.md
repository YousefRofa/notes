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
