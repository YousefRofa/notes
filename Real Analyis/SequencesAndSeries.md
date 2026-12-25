# Sequences and Series

A sequence is a list of numbers; a series is what you get when you try to add up such a list forever. They sound similar, but a lot of the weirdness in analysis (like getting different answers by adding in a different order) lives only in series. These notes follow chapter 2 of Abbott.

## 1. Sequences

**Definition 2.2.1.** A **sequence** is a function whose domain is $\mathbb{N}$.

That's it! It comes from the familiar picture of a sequence as an ordered list of real numbers: the function $a : \mathbb{N} \to \mathbb{R}$ just records "the $n$-th term is $a(n)$", and we write $a_n$ instead of $a(n)$ and $(a_n)$ for the whole sequence.

Examples: $(1, \tfrac12, \tfrac13, \dots) = (\tfrac1n)_{n=1}^\infty$, $\ (a_n) = (-1)^n$, $\ a_1 = 2,\ a_{n+1} = \tfrac12(a_n + \tfrac{2}{a_n})$ (which converges to $\sqrt 2$).

### 1.1 Convergence

**Definition 2.2.3.** $(a_n)$ **converges** to $a$ if
$$\forall\, \varepsilon > 0,\ \exists\, N \in \mathbb{N} : \quad n \ge N \implies |a_n - a| < \varepsilon.$$

Read it as a game: you challenge me with a tolerance $\varepsilon$, however tiny. I win if I can find a point $N$ after which **every** term stays within $\varepsilon$ of $a$. Convergence means I can always win.

**Example.** $\frac1n \to 0$. Given $\varepsilon > 0$, by the Archimedean property choose $N > \frac1\varepsilon$. Then $n \ge N$ gives $\left|\frac1n - 0\right| = \frac1n \le \frac1N < \varepsilon$. ✓

**Limits are unique.** If $a_n \to a$ and $a_n \to b$, then $a = b$.

The picture: if $a \neq b$, I can draw two neighbourhoods around them that don't overlap. The tail of the sequence would have to live in both at once, which is impossible.

_Proof._ Suppose $a \neq b$ and let $\varepsilon = \frac{|a - b|}{2} > 0$. Choose $N_1$ with $|a_n - a| < \varepsilon$ for $n \ge N_1$, and $N_2$ with $|a_n - b| < \varepsilon$ for $n \ge N_2$. Taking $n = \max\{N_1, N_2\}$, both hold, so by the triangle inequality
$$|a - b| \le |a - a_n| + |a_n - b| < \varepsilon + \varepsilon = |a - b|,$$
and a number can't be strictly less than itself. So $a = b$. $\blacksquare$

This is what earns us the right to write **the** limit, $\lim a_n$, as a single number. For example, $(-1)^n$ has terms equal to $1$ and terms equal to $-1$ arbitrarily far out, and no number $a$ is strictly within distance $1$ of both (they're $2$ apart, so $|1 - a| + |a + 1| \ge 2$). So with $\varepsilon = 1$ no tail stays within $\varepsilon$ of any single $a$: it doesn't converge to $1$, to $-1$, or to anything else.

### 1.2 Bounded sequences

**Definition 2.3.1.** A sequence $(a_n)$ is **bounded** if
$$\exists\, M > 0 : \quad |a_n| \le M \quad \text{for all } n \in \mathbb{N}.$$

Geometrically, all the terms fit inside the interval $[-M, M]$.

**Theorem 2.3.2. Every convergent sequence is bounded.**

_Proof._ Let $a_n \to a$. Using $\varepsilon = 1$, there's $N$ with $|a_n - a| < 1$ for $n \ge N$, so $|a_n| < |a| + 1$ for those $n$. Only finitely many terms come before $N$. Let
$$M = \max\{\, |a_1|, |a_2|, \dots, |a_{N-1}|,\ |a| + 1 \,\}.$$
Then $|a_n| \le M$ for all $n$. $\blacksquare$

The converse is false: $(-1)^n$ is bounded but doesn't converge. (It does have convergent _subsequences_, which is the Bolzano–Weierstrass theorem, see [Monotone Sequences and Subsequences §2.2](MonotoneAndSubsequences.md).)

## 2. The Algebraic Limit Theorem (ALT)

**Theorem 2.3.3.** Let $a_n \to a$ and $b_n \to b$. Then

1. $c\,a_n \to ca$ for all $c \in \mathbb{R}$;
2. $a_n + b_n \to a + b$;
3. $a_n b_n \to ab$;
4. $\dfrac{a_n}{b_n} \to \dfrac{a}{b}$, provided $b \neq 0$ (and $b_n \neq 0$).

So limits play nicely with arithmetic.

**Proof of 3** (the interesting one). Add and subtract a middle term:
$$|a_nb_n - ab| = |a_nb_n - ab_n + ab_n - ab| \le |b_n|\,|a_n - a| + |a|\,|b_n - b|.$$
$(b_n)$ converges so it's bounded, say $|b_n| \le M$. Given $\varepsilon > 0$, choose $N$ so that for $n \ge N$, $|a_n - a| < \frac{\varepsilon}{2M}$ and $|b_n - b| < \frac{\varepsilon}{2(|a|+1)}$. Then $|a_nb_n - ab| < \frac\varepsilon2 + \frac\varepsilon2 = \varepsilon$. $\blacksquare$

**Proof of 4.** By part 3, it's enough to show $\frac{1}{b_n} \to \frac1b$, because then $\frac{a_n}{b_n} = a_n \cdot \frac{1}{b_n} \to a \cdot \frac1b$. Start with
$$\left|\frac{1}{b_n} - \frac1b\right| = \frac{|b - b_n|}{|b_n|\,|b|}.$$
The numerator gets small, which is great. The danger is the denominator: if $|b_n|$ could get close to $0$, the fraction could blow up. So first I trap $|b_n|$ away from $0$.

_Step 1: $|b_n| > \frac{|b|}{2}$ eventually._ Since $b \neq 0$, $\frac{|b|}{2} > 0$ is a legal $\varepsilon$, so there's $N_1$ with $|b_n - b| < \frac{|b|}2$ for $n \ge N_1$. By the reverse triangle inequality, for those $n$,
$$|b_n| \ge |b| - |b - b_n| > |b| - \frac{|b|}{2} = \frac{|b|}{2}.$$

_Step 2: finish._ For $n \ge N_1$ that gives $\frac{1}{|b_n|} < \frac{2}{|b|}$, so
$$\left|\frac{1}{b_n} - \frac1b\right| < \frac{2}{|b|^2}\,|b_n - b|.$$
Given $\varepsilon > 0$, choose $N_2$ with $|b_n - b| < \frac{\varepsilon |b|^2}{2}$ for $n \ge N_2$. Then for $n \ge \max\{N_1, N_2\}$, $\left|\frac{1}{b_n} - \frac1b\right| < \varepsilon$. $\blacksquare$

Step 1 also explains the fine print "$b_n \neq 0$": once $n \ge N_1$, $b_n$ can't be $0$ anyway. So at most finitely many $b_n$ are zero, and throwing those terms away doesn't change any limit. Without $b \neq 0$ the whole thing collapses: $b_n = \frac1n \to 0$ but $\frac{1}{b_n} = n$ diverges.

### 2.1 Don't read the ALT backwards!

The ALT says: **if** $(a_n)$ and $(b_n)$ converge, **then** $(a_nb_n)$ converges to $ab$. It does **not** say that if $(a_nb_n)$ converges then $(a_n)$ and $(b_n)$ converge.

Counterexample: $a_n = 0$ and $b_n = n$ for all $n$. Then $a_nb_n = 0 \to 0$, but $(b_n)$ diverges.

Same for sums: $a_n = n$ and $b_n = -n$ both diverge, but $a_n + b_n = 0$ converges.

## 3. The Order Limit Theorem (OLT)

**Theorem 2.3.4.** Let $a_n \to a$ and $b_n \to b$.

1. If $a_n \ge 0$ for all $n$, then $a \ge 0$.
2. If $a_n \le b_n$ for all $n$, then $a \le b$.
3. If $c \le b_n$ for all $n$, then $c \le b$. Similarly, if $a_n \le c$ for all $n$, then $a \le c$.

So limits preserve **non-strict** inequalities. (And "for all $n$" can be weakened to "for all $n$ past some point", since the start of a sequence never matters for its limit.)

_Proof of 1._ Suppose $a < 0$. Take $\varepsilon = |a|$. For large $n$, $|a_n - a| < |a|$, which forces $a_n < a + |a| = 0$. Contradiction. Part 2 follows by applying part 1 to $b_n - a_n \to b - a$ (ALT), and part 3 is part 2 with a constant sequence. $\blacksquare$

**Strict inequalities are not preserved.** $\frac1n > 0$ for every $n$, but $\lim \frac1n = 0$, which is not $> 0$. Limits can "land on the boundary".

## 4. Series

**Definition.** Given a sequence $(a_k)$, the **series** $\sum_{k=1}^\infty a_k$ is defined through its **partial sums**
$$s_n = a_1 + a_2 + \cdots + a_n.$$
The series converges to $A$ if the sequence $(s_n)$ converges to $A$, and then we write $\sum a_k = A$.

So a series is secretly a sequence too, the sequence of partial sums. "Adding infinitely many numbers" means "take the limit of adding finitely many".

**Examples.**

- Geometric series: $\sum_{k=0}^\infty r^k = \frac1{1-r}$ for $|r| < 1$, and diverges for $|r| \ge 1$.
- Harmonic series: $\sum \frac1k$ **diverges**, even though $\frac1k \to 0$. Group the terms: $1 + \frac12 + (\frac13 + \frac14) + (\frac15 + \cdots + \frac18) + \cdots \ge 1 + \frac12 + \frac12 + \frac12 + \cdots$.
- $\sum \frac{1}{k^2}$ converges (to $\frac{\pi^2}{6}$, but just showing convergence is much easier).

**Proving the geometric series formula.** I keep using $\sum r^k = \frac{1}{1-r}$ as a comparison target, so it deserves a real proof. The trick is that geometric partial sums have a closed form. For $r \neq 1$, write $s_n = 1 + r + \cdots + r^n$. Then $r s_n = r + r^2 + \cdots + r^{n+1}$, and subtracting, almost everything cancels:
$$s_n - r s_n = 1 - r^{n+1} \implies s_n = \frac{1 - r^{n+1}}{1 - r}.$$
So the whole question is what $r^{n+1}$ does.

**Claim.** If $|r| < 1$, then $r^n \to 0$.

_Proof._ If $r = 0$ there's nothing to do, so let $0 < |r| < 1$ and $b_n = |r|^n$. Then $b_n > 0$ and $b_{n+1} = |r|\,b_n \le b_n$, so $(b_n)$ is decreasing and bounded below by $0$. By the Monotone Convergence Theorem ([Monotone Sequences and Subsequences §1](MonotoneAndSubsequences.md)) it converges, say $b_n \to L$. The shifted sequence $(b_{n+1})$ also converges to $L$, so taking limits in $b_{n+1} = |r|\,b_n$ with the ALT gives $L = |r|\,L$, i.e. $(1 - |r|)L = 0$, so $L = 0$. Finally $|r^n - 0| = b_n$, so $r^n \to 0$ too. $\blacksquare$

(This is the "take limits on both sides" trick done legally: I knew the limit existed **before** using it.)

Now the ALT finishes the job: for $|r| < 1$, $s_n = \frac{1 - r^{n+1}}{1 - r} \to \frac{1 - 0}{1 - r} = \frac{1}{1 - r}$. And for $|r| \ge 1$, the terms satisfy $|r^k| = |r|^k \ge 1$, so they don't tend to $0$ and the divergence test (§5) kills the series.

**Example: $r = \frac12$.** Here $s_n = \frac{1 - (1/2)^{n+1}}{1/2} = 2 - \frac{1}{2^n}$, so I can watch the gap to $2$ halve at every step:

| $n$             | 0   | 1             | 2             | 3             | 4              |
| --------------- | --- | ------------- | ------------- | ------------- | -------------- |
| $s_n$           | 1   | 1.5           | 1.75          | 1.875         | 1.9375         |
| $2 - s_n$       | 1   | $\frac12$     | $\frac14$     | $\frac18$     | $\frac1{16}$   |

Each step walks half of the remaining distance to $2$, which is Zeno's paradox resolved by a limit.

### 4.1 Sequences vs series: where the weirdness lives

Adding two **sequences** is done index by index: $(a_n) + (b_n) = (a_n + b_n)$. Each term of one is paired with its corresponding term of the other, so nothing can go wrong. That's why $(n) + (-n) = (0)$ converges even though both pieces diverge, and nobody is surprised.

Adding up the terms **of a series** is different: you're combining infinitely many numbers into one, and the order and grouping you use can matter. That's where paradoxes come from, see §6.

## 5. The divergence test

**Theorem (the $n$-th term / divergence test).** If $\sum a_k$ converges, then $a_k \to 0$.

_Proof._ Let $s_n \to A$. Then $a_n = s_n - s_{n-1} \to A - A = 0$ by the ALT. $\blacksquare$

It's usually used in the contrapositive form:

> If $a_k \not\to 0$, then $\sum a_k$ diverges.

For example $\sum \frac{k}{k+1}$ diverges because the terms tend to $1$, and $\sum (-1)^k$ diverges because the terms don't tend to anything.

**The converse is false**: the harmonic series has $\frac1k \to 0$ but diverges. So $a_k \to 0$ is necessary for convergence but not sufficient. The test can only ever tell you "diverges", never "converges".

## 6. Rearrangements: only a problem for conditional convergence

**Definition.** $\sum a_k$ converges **absolutely** if $\sum |a_k|$ converges, and **conditionally** if $\sum a_k$ converges but $\sum |a_k|$ doesn't. (Absolute convergence really does imply convergence, which is the Absolute Convergence Test: see [Cauchy Sequences §3.3](CauchySequences.md).)

The classic example is the alternating harmonic series, which converges conditionally (by the alternating series test, [Series Tests §1](SeriesTests.md)):
$$1 - \frac12 + \frac13 - \frac14 + \frac15 - \cdots = \ln 2.$$
Now rearrange it: one positive term, then two negative terms:
$$1 - \frac12 - \frac14 + \frac13 - \frac16 - \frac18 + \frac15 - \frac1{10} - \frac1{12} + \cdots$$
Group each positive term with the negative term right after it: $(1 - \frac12) = \frac12$, $(\frac13 - \frac16) = \frac16$, $(\frac15 - \frac1{10}) = \frac1{10}$, … so the series becomes
$$\frac12 - \frac14 + \frac16 - \frac18 + \frac1{10} - \cdots = \frac12\left(1 - \frac12 + \frac13 - \frac14 + \cdots\right) = \frac12 \ln 2.$$
**Same terms, different order, half the answer.**

What's going on: both the positive terms and the negative terms add up to $+\infty$ and $-\infty$ separately. The finite answer comes from a delicate cancellation between them, and reordering changes how the cancellation happens.

**Theorem.** If $\sum a_k$ converges **absolutely**, then every rearrangement converges to the same sum.

**Riemann rearrangement theorem.** If $\sum a_k$ converges **conditionally**, then for any $L \in \mathbb{R}$ (or $\pm\infty$) there is a rearrangement converging to $L$.

So the issues with convergence due to rearranging terms **only happen when the convergence is conditional**. Absolutely convergent series behave like finite sums.

## Summary

- A sequence is a function $\mathbb{N} \to \mathbb{R}$; convergence is the $\varepsilon$–$N$ game.
- Bounded: $|a_n| \le M$ for all $n$. Convergent $\Rightarrow$ bounded, not conversely.
- ALT: limits respect $+, \cdot, \div$. Not backwards: $0 \cdot n \to 0$.
- OLT: limits preserve $\le$, but not $<$.
- A series converges if its partial sums do. Divergence test: convergence forces $a_k \to 0$ (necessary, not sufficient).
- Rearranging can change the sum only for conditionally convergent series.
