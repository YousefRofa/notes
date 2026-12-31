# Countable Sets, Uncountable $\mathbb{R}$, and the Cantor Set

Some infinities are bigger than others. This sounds like nonsense until you define "same size" properly, and then it becomes one of the coolest facts in maths. The punchline at the end: the Cantor set is so thin that it has total length zero, yet it has just as many points as all of $\mathbb{R}$.

## 1. Same size = there's a bijection

**Definition.** Two sets $A$ and $B$ have the **same cardinality**, written $A \sim B$, if there is a bijection $f : A \to B$.

For finite sets this is just counting. For infinite sets it's the only sensible definition, and it gives some surprises.

**Example: $\mathbb{N} \sim \mathbb{E}$ (the even numbers).** $f(n) = 2n$ is a bijection. So a set can be the same size as a proper subset of itself. (This is actually a fine definition of "infinite".)

## 2. Countable sets

**Definition.** A set $A$ is **countable** if $\mathbb{N} \sim A$. An infinite set that is not countable is **uncountable**.

Being countable means you can **list** the elements as $a_1, a_2, a_3, \dots$ with every element appearing exactly once (that's what a bijection from $\mathbb{N}$ is). Some books say "countable" to include finite sets; to be safe, "at most countable" means finite or countable.

**$\mathbb{Z}$ is countable.** List it as $0, 1, -1, 2, -2, 3, -3, \dots$ Formally,
$$f(n) = \begin{cases} \dfrac{n-1}{2} & n \text{ odd}, \\[4pt] -\dfrac{n}{2} & n \text{ even}. \end{cases}$$

**$\mathbb{Q}$ is countable.** This one is surprising since $\mathbb{Q}$ is dense. Abbott's trick: for each $n \ge 2$ let
$$A_n = \left\{\, \pm\frac{p}{q} : p, q \in \mathbb{N} \text{ in lowest terms, } p + q = n \,\right\}, \qquad A_1 = \{0\}.$$
Each $A_n$ is finite, every rational is in exactly one $A_n$, so list $A_1$, then $A_2$, then $A_3$, and so on:
$$A_1 = \{0\},\quad A_2 = \{\tfrac11, -\tfrac11\},\quad A_3 = \{\tfrac12, -\tfrac12, \tfrac21, -\tfrac21\},\quad A_4 = \{\tfrac13, -\tfrac13, \tfrac31, -\tfrac31\}, \dots$$

**Useful facts** (Abbott Theorem 1.5.7 and exercises):

- A subset of a countable set is finite or countable.
- A finite or countable union of countable sets is countable.

## 3. $\mathbb{R}$ is uncountable

**Theorem 1.5.6.** $\mathbb{R}$ is uncountable.

Abbott's proof uses the Nested Interval Property from [The Real Numbers §4.1](TheRealNumbers.md).

_Proof._ Suppose for contradiction that $f : \mathbb{N} \to \mathbb{R}$ is a bijection, and write $x_n = f(n)$. So every real number appears in the list
$$x_1, x_2, x_3, \dots$$

Build nested closed intervals that dodge the list one element at a time:

- Pick a closed interval $I_1$ with $x_1 \notin I_1$.
- Inside $I_1$, pick a closed interval $I_2 \subseteq I_1$ with $x_2 \notin I_2$. (Possible: split $I_1$ into thirds; $x_2$ can't be in both outer thirds.)
- In general, pick a closed $I_{n+1} \subseteq I_n$ with $x_{n+1} \notin I_{n+1}$.

By NIP, there is some $x \in \bigcap_{n} I_n$. This $x$ is a real number, so it's on the list: $x = x_{n_0}$ for some $n_0$. But $x_{n_0} \notin I_{n_0}$ by construction, while $x \in I_{n_0}$. Contradiction. $\blacksquare$

The list can never be complete: whatever list you give me, I can build a real number that isn't on it.

> Cantor's original proof is the **diagonal argument**: list the decimals of numbers in $(0,1)$, then build a number whose $n$-th digit differs from the $n$-th digit of the $n$-th number. It also shows that no list is complete, just in base 10 instead of with intervals.

### 3.1 What follows

- **$\mathbb{R} \setminus \mathbb{Q}$ is uncountable.** If the irrationals were countable, then $\mathbb{R} = \mathbb{Q} \cup (\mathbb{R}\setminus\mathbb{Q})$ would be a union of two countable sets, hence countable. So "most" real numbers are irrational, even though both are dense.
- **$(0, 1) \sim \mathbb{R}$.** For example $f(x) = \dfrac{x - \frac12}{x(1-x)}$ is a bijection $(0,1) \to \mathbb{R}$. So any open interval, however short, has as many points as the whole line. (Abbott uses $\tan$ on $(-\pi/2, \pi/2)$; same idea.)
- **Cantor's theorem:** for any set $A$, there's no surjection from $A$ onto its power set $P(A)$. So there's an endless tower of bigger and bigger infinities.

## 4. The Cantor set

### 4.1 Construction

Start with $C_0 = [0, 1]$. Remove the open middle third $(\tfrac13, \tfrac23)$ to get
$$C_1 = \left[0, \tfrac13\right] \cup \left[\tfrac23, 1\right].$$
Remove the middle third of each piece:
$$C_2 = \left[0, \tfrac19\right] \cup \left[\tfrac29, \tfrac13\right] \cup \left[\tfrac23, \tfrac79\right] \cup \left[\tfrac89, 1\right].$$
Keep going: $C_n$ is $2^n$ closed intervals, each of length $3^{-n}$. The **Cantor set** is what survives forever:
$$C = \bigcap_{n=0}^\infty C_n.$$

### 4.2 It has length zero

The total length removed is
$$\frac13 + 2\cdot\frac19 + 4\cdot\frac1{27} + \cdots = \sum_{n=1}^\infty \frac{2^{n-1}}{3^n} = \frac13 \sum_{k=0}^\infty \left(\frac23\right)^k = \frac13 \cdot \frac{1}{1 - \frac23} = 1.$$
We removed total length 1 from an interval of length 1! Equivalently, $C \subseteq C_n$ and $C_n$ has length $(2/3)^n \to 0$, so $C$ can't have any positive length.

### 4.3 But it's not empty

Endpoints never get removed: $0, 1, \tfrac13, \tfrac23, \tfrac19, \tfrac29, \dots$ are all in $C$. That's a countable set of points. And there's more: $\tfrac14 \in C$, even though it's not an endpoint of any interval. (In base 3, $\tfrac14 = 0.020202\ldots_3$.)

### 4.4 It's uncountable, with the same cardinality as $\mathbb{R}$

The key is to write numbers in **base 3** (ternary). A number in $[0,1]$ is
$$x = 0.d_1 d_2 d_3 \ldots_3 = \sum_{k=1}^\infty \frac{d_k}{3^k}, \qquad d_k \in \{0, 1, 2\}.$$

Removing the middle third $(\tfrac13, \tfrac23)$ removes exactly the numbers whose first digit **must** be 1. The next step removes those whose second digit must be 1, and so on. So:

> $x \in C$ if and only if $x$ has a ternary expansion using only the digits $0$ and $2$.

(Careful with numbers that have two expansions: $\tfrac13 = 0.1000\ldots_3 = 0.0222\ldots_3$, and the second one has no 1s, so $\tfrac13 \in C$.)

Now define a map from $C$ onto $[0, 1]$: take the 0/2 ternary expansion, replace every $2$ by a $1$, and read the result **in binary**:
$$x = 0.d_1 d_2 d_3 \ldots_3 \quad\longmapsto\quad g(x) = 0.\tfrac{d_1}{2}\tfrac{d_2}{2}\tfrac{d_3}{2}\ldots_2.$$
For example $\tfrac14 = 0.0202\ldots_3 \mapsto 0.0101\ldots_2 = \tfrac13$.

Every $y \in [0,1]$ has a binary expansion, and replacing its 1s by 2s gives a point of $C$ that maps to $y$. So **$g$ is onto $[0,1]$**. A set that maps onto an uncountable set must be uncountable, so $C$ is uncountable. In fact $C \sim [0,1] \sim \mathbb{R}$ (by Schröder–Bernstein, since also $C \subseteq \mathbb{R}$).

So the Cantor set is

- **as big as $\mathbb{R}$** in cardinality,
- **of length zero**,
- closed (an intersection of closed sets), with no intervals in it at all.

This shows that "size" in the sense of counting and "size" in the sense of length are completely different things.

### 4.5 It contains no interval

That last bullet deserves a proof, since uncountably many points could in principle clump together into a little interval somewhere. They don't.

**Claim.** If $a < b$, then $C$ does not contain the interval $(a, b)$.

_Proof._ Suppose $(a, b) \subseteq C$. Choose $n$ with $3^{-n} < b - a$ (Archimedean property, using $3^n \ge n$). Then $(a, b) \subseteq C \subseteq C_n$, and $C_n$ is $2^n$ disjoint closed pieces of length $3^{-n}$ (§4.1). The midpoint $m = \frac{a + b}{2}$ lies in one of them, say $J = [c, d]$ with $d - c = 3^{-n}$.

Since $(a, b)$ is longer than $J$, it sticks out on at least one side: if $c \le a$ and $b \le d$, I'd get $b - a \le d - c = 3^{-n}$. Say $b > d$ (the case $a < c$ is the mirror image). The pieces of $C_n$ are finitely many disjoint closed intervals, so right after $d$ there's a stretch $(d, e)$ with no point of $C_n$ in it: a removed gap, or the outside of $[0, 1]$ if $d = 1$. Pick $x$ with $d < x < \min\{b, e\}$. Then $a < m \le d < x < b$, so $x \in (a, b)$, but $x \notin C_n$. Contradiction. $\blacksquare$

**Example.** Could $C$ contain $(0.24, 0.27)$, a tiny interval around $\frac14 \in C$? Its length $0.03$ beats $3^{-4} = \frac{1}{81} \approx 0.0123$, so look at $C_4$. Reading off the ternary digits $\frac14 = 0.0202\ldots_3$, the piece of $C_4$ containing $\frac14$ starts at $0.0202_3 = \frac{20}{81}$:

| Stretch                                  | Decimal               | In $C_4$? |
| ---------------------------------------- | --------------------- | --------- |
| $\left[\frac{20}{81}, \frac{21}{81}\right]$ | $[0.2469, 0.2593]$ | yes, contains $\frac14$ |
| $\left(\frac{21}{81}, \frac{24}{81}\right)$ | $(0.2593, 0.2963)$ | no, a removed gap |

So $0.26$ already falls into a gap, even though it's only $0.01$ away from a point of $C$. Every point of $C$ is like that: arbitrarily close to points that were thrown out. The Cantor set is pure dust.

## Summary

- Same cardinality = bijection. Countable = can be listed as $a_1, a_2, \dots$
- $\mathbb{N}, \mathbb{Z}, \mathbb{Q}$ are countable; $\mathbb{R}$ is not (NIP proof or diagonal argument).
- So the irrationals are uncountable, and every open interval is the same size as $\mathbb{R}$.
- The Cantor set has length 0 but cardinality of $\mathbb{R}$: its points are exactly the ternary expansions with digits 0 and 2. It contains no interval at all, however short.
