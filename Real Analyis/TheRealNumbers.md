# The Real Numbers

What actually _is_ $\mathbb{R}$, and why isn't $\mathbb{Q}$ good enough? The short answer: $\mathbb{Q}$ has holes, and $\mathbb{R}$ is what you get when you fill them. The whole of analysis rests on one axiom that says "there are no holes". These notes follow chapter 1 of Abbott's _Understanding Analysis_.

## 1. The hole in $\mathbb{Q}$

**Theorem.** There is no rational number whose square is 2.

_Proof._ Suppose $(p/q)^2 = 2$ with $p, q$ integers having no common factor. Then $p^2 = 2q^2$, so $p^2$ is even, so $p$ is even, say $p = 2r$. Then $4r^2 = 2q^2$, so $q^2 = 2r^2$ and $q$ is even too. That contradicts "no common factor". $\blacksquare$

Now look at
$$A = \{\, r \in \mathbb{Q} : r^2 < 2 \,\}.$$
It's bounded above (by $2$, say), and you can find rational upper bounds closer and closer to $\sqrt 2$: $1.5, 1.42, 1.415, \dots$ But there is no **smallest** rational upper bound, because the number it "should" be, $\sqrt 2$, isn't in $\mathbb{Q}$. $\mathbb{Q}$ has a hole exactly where $\sqrt 2$ should sit.

## 2. Supremum and infimum

**Definition.** A set $A \subseteq \mathbb{R}$ is _bounded above_ if there is a $b \in \mathbb{R}$ with $a \le b$ for every $a \in A$; such a $b$ is an _upper bound_.

**Definition (the classical one).** $s \in \mathbb{R}$ is the **least upper bound** or **supremum** of $A$, written $s = \sup A$, if

1. $s$ is an upper bound for $A$, and
2. if $b$ is any upper bound for $A$, then $s \le b$.

The infimum $\inf A$ (greatest lower bound) is defined the same way with the inequalities flipped. The sup is unique if it exists (two sups would each be $\le$ the other), and it **need not be in $A$**: $\sup (0, 1) = 1 \notin (0,1)$. If it _is_ in $A$, it's called the maximum.

### 2.1 The other definition: Lemma 1.3.8 (the $\varepsilon$ version)

Condition 2 talks about "every upper bound", which is awkward to use. Abbott gives an equivalent version that's much more practical:

**Lemma 1.3.8.** Let $s$ be an upper bound for $A$. Then $s = \sup A$ if and only if
$$\forall\, \varepsilon > 0,\ \exists\, a \in A : \quad s - \varepsilon < a.$$

In words: **anything even slightly less than $s$ is no longer an upper bound.** You can always find an element of $A$ squeezing in above $s - \varepsilon$.

_Proof._ ($\Rightarrow$) If $s = \sup A$ and $\varepsilon > 0$, then $s - \varepsilon < s$, so $s - \varepsilon$ is not an upper bound (otherwise it would contradict condition 2). Not being an upper bound means some $a \in A$ has $a > s - \varepsilon$.

($\Leftarrow$) Suppose the $\varepsilon$ condition holds, and let $b$ be any upper bound. If $b < s$, take $\varepsilon = s - b > 0$: there is $a \in A$ with $a > s - \varepsilon = b$, contradicting that $b$ is an upper bound. So $s \le b$. $\blacksquare$

This $\varepsilon$ form is the one that shows up in almost every proof involving sups.

## 3. The Axiom of Completeness

**Axiom of Completeness (AoC).** Every nonempty set of real numbers that is bounded above has a least upper bound.

That's it. This single sentence is what distinguishes $\mathbb{R}$ from $\mathbb{Q}$. Both are ordered fields (you can add, multiply, divide and compare in the usual way), but only $\mathbb{R}$ satisfies AoC.

**Why it's false in $\mathbb{Q}$.** The set $A = \{ r \in \mathbb{Q} : r^2 < 2 \}$ from §1 is nonempty and bounded above, but has no least upper bound _in $\mathbb{Q}$_. (In $\mathbb{R}$, its sup is $\sqrt 2$.)

**Is there a proof of the Axiom of Completeness?** Not from the other axioms. It's an axiom, so in Abbott's approach we simply assume $\mathbb{R}$ is an ordered field containing $\mathbb{Q}$ that satisfies it. But you can _construct_ $\mathbb{R}$ out of $\mathbb{Q}$, and then AoC becomes a theorem about the construction. The two standard constructions are:

- **Dedekind cuts:** a real number _is_ a "cut" splitting $\mathbb{Q}$ into a left part and a right part. $\sqrt 2$ is the cut $\{r : r < 0 \text{ or } r^2 < 2\}$. The sup of a set of cuts is just their union, so AoC is basically automatic.
- **Cauchy sequences:** a real number is an equivalence class of Cauchy sequences of rationals.

Either way, you get the same $\mathbb{R}$, and completeness becomes something you prove.

## 4. Consequences of completeness

### 4.1 The Nested Interval Property

**Theorem 1.4.1 (NIP).** For each $n \in \mathbb{N}$, let $I_n = [a_n, b_n]$ be a closed interval, and suppose they are nested:
$$I_1 \supseteq I_2 \supseteq I_3 \supseteq \cdots.$$
Then $\displaystyle\bigcap_{n=1}^\infty I_n \neq \emptyset$.

_Proof using AoC._ Let $A = \{\, a_n : n \in \mathbb{N} \,\}$ be the set of left endpoints. Because the intervals are nested, every $b_k$ is an upper bound for $A$: if $n \le k$ then $I_k \subseteq I_n$ gives $a_n \le a_k \le b_k$, and if $n > k$ then $I_n \subseteq I_k$ gives $a_n \le b_n \le b_k$. Either way $a_n \le b_k$. So $A$ is nonempty and bounded above, and by AoC
$$x = \sup A$$
exists. Now $x$ is an upper bound for $A$, so $a_n \le x$ for every $n$. And each $b_n$ is an upper bound, while $x$ is the _least_ one, so $x \le b_n$. Hence $a_n \le x \le b_n$, i.e. $x \in I_n$ for every $n$. $\blacksquare$

**Why the intervals have to be closed.** Take open intervals $I_n = (0, \tfrac1n)$. They're nested, but
$$\bigcap_{n=1}^\infty \left(0, \tfrac1n\right) = \emptyset,$$
because any $x > 0$ fails to be in $(0, \tfrac1n)$ once $\tfrac1n < x$ (Archimedean property, below), and $0$ is in none of them. The point the intervals "close in on" is $0$, and it was never in any of them.

**And bounded too.** $[n, \infty)$ are closed and nested, but the intersection is empty: everything escapes to infinity.

> NIP fails in $\mathbb{Q}$ for the same reason AoC does: take rational intervals closing in on $\sqrt 2$. Their intersection in $\mathbb{Q}$ is empty.

### 4.2 The Archimedean property

**Theorem 1.4.2 (Archimedean Property).**

1. Given any $x \in \mathbb{R}$, there is an $n \in \mathbb{N}$ with $n > x$.
2. Given any $y > 0$, there is an $n \in \mathbb{N}$ with $\frac1n < y$.

In words: $\mathbb{N}$ is not bounded above, and there are no "infinitely small" positive real numbers.

_Proof of 1._ Suppose not: then $\mathbb{N}$ is bounded above, so by AoC $\alpha = \sup \mathbb{N}$ exists. Since $\alpha - 1 < \alpha$, $\alpha - 1$ is not an upper bound, so there's $n \in \mathbb{N}$ with $n > \alpha - 1$. But then $n + 1 > \alpha$ and $n + 1 \in \mathbb{N}$, contradicting that $\alpha$ is an upper bound for $\mathbb{N}$.

_Proof of 2._ Apply part 1 to $x = \frac1y$. $\blacksquare$

It feels obvious, but notice we needed AoC. There are ordered fields (with "infinitesimals") where it fails.

### 4.3 Density of $\mathbb{Q}$ in $\mathbb{R}$

**Theorem 1.4.3.** For any $a < b$ in $\mathbb{R}$, there is a rational $r$ with $a < r < b$.

_Proof._ The idea: zoom in until the gap $b - a$ is wider than one step of size $\frac1n$, then one of the steps $\frac{m}{n}$ has to land inside.

By the Archimedean property, pick $n \in \mathbb{N}$ with
$$\frac1n < b - a. \tag{1}$$
Now let $m$ be the smallest integer greater than $na$, so that
$$m - 1 \le na < m. \tag{2}$$
From the right side of (2), $a < \frac{m}{n}$. From the left side of (2) and then (1),
$$m \le na + 1 < na + n(b - a) = nb,$$
so $\frac{m}{n} < b$. Therefore $a < \frac{m}{n} < b$. $\blacksquare$

(Abbott does the case $a \ge 0$ and leaves the rest; with "smallest integer greater than $na$" the argument works for any sign.)

### 4.4 Irrationals are dense too

**Corollary 1.4.4.** Given any $a < b$, there is an irrational $t$ with $a < t < b$.

_Proof._ Apply density of $\mathbb{Q}$ to $a - \sqrt2 < b - \sqrt 2$: there is a rational $r$ with
$$a - \sqrt 2 < r < b - \sqrt 2.$$
Then $t = r + \sqrt 2$ satisfies $a < t < b$. And $t$ is irrational: if it were rational, then $\sqrt 2 = t - r$ would be rational. $\blacksquare$

So rationals and irrationals are both everywhere, packed between any two reals. Yet, as we'll see in [Countability](Countability.md), there are vastly more irrationals than rationals.

## Summary

- $\mathbb{Q}$ has holes: $\{ r \in \mathbb{Q} : r^2 < 2\}$ has no rational sup.
- $\sup A$: least upper bound. Practical test (Lemma 1.3.8): $s$ is an upper bound and for every $\varepsilon > 0$ some $a \in A$ beats $s - \varepsilon$.
- AoC: nonempty + bounded above $\Rightarrow$ has a sup. Assumed as an axiom, or proved from a construction of $\mathbb{R}$.
- AoC $\Rightarrow$ NIP (needs **closed**, bounded intervals), Archimedean property, density of $\mathbb{Q}$ and of the irrationals.
