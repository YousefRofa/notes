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
