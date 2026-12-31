# Cauchy Sequences

MCT and Bolzano–Weierstrass ([Monotone Sequences and Subsequences](MonotoneAndSubsequences.md)) let me prove convergence without knowing the limit, but each comes with a catch: MCT only works for monotone sequences, and BW only hands me a _subsequence_. What I really want is a test that works for **any** sequence and only looks at the terms themselves, never at a mystery limit. That's what Cauchy sequences are for. These notes follow section 2.6 of Abbott.

## 1. Cauchy sequences

**Definition 2.6.1.** A sequence $(a_n)$ is a **Cauchy sequence** if
$$\forall\, \varepsilon > 0,\ \exists\, N \in \mathbb{N} : \quad m, n \ge N \implies |a_n - a_m| < \varepsilon.$$

Same game as convergence ([Sequences and Series §1.1](SequencesAndSeries.md)), but with a different target: instead of the terms getting close to some number $a$, they get close to **each other**. Past the point $N$, any two terms I pick, however far apart their indices, are within $\varepsilon$.

|                          | Convergent to $a$                                  | Cauchy                                                   |
| ------------------------ | -------------------------------------------------- | -------------------------------------------------------- |
| Terms are close to…      | a fixed number $a$                                 | each other                                               |
| Condition past $N$       | $\lvert a_n - a \rvert < \varepsilon$              | $\lvert a_n - a_m \rvert < \varepsilon$                  |
| Need to know the limit?  | yes                                                | no                                                       |

**Example.** $a_n = \frac1n$ is Cauchy. Given $\varepsilon > 0$, choose $N > \frac1\varepsilon$ (Archimedean property). If $m, n \ge N$, then $\frac1n$ and $\frac1m$ both lie in $\left(0, \frac1N\right]$, and two numbers in that interval are less than $\frac1N$ apart, so
$$\left|\frac1n - \frac1m\right| < \frac1N < \varepsilon. \ ✓$$

### 1.1 Consecutive terms getting close is not enough

A tempting wrong definition: "$|a_{n+1} - a_n| \to 0$". The Cauchy condition is much stronger, because $m$ and $n$ are allowed to be **arbitrarily far apart**.

**Counterexample.** The harmonic partial sums $s_n = 1 + \frac12 + \cdots + \frac1n$ have $s_{n+1} - s_n = \frac{1}{n+1} \to 0$. But jumping from $n$ to $2n$:
$$s_{2n} - s_n = \underbrace{\frac{1}{n+1} + \frac{1}{n+2} + \cdots + \frac{1}{2n}}_{n \text{ terms, each} \ \ge \ \frac{1}{2n}} \ge n \cdot \frac{1}{2n} = \frac12.$$
So with $\varepsilon = \frac12$, no $N$ works: whatever $N$ you pick, $n = N$ and $m = 2N$ are two indices past $N$ whose terms are at least $\frac12$ apart. Not Cauchy (and, as we know, $s_n \to \infty$).

Another one: $a_n = \sqrt n$. Consecutive gaps $\sqrt{n+1} - \sqrt n = \frac{1}{\sqrt{n+1} + \sqrt n} \to 0$, yet the sequence is unbounded, so it can't be Cauchy (by Lemma 2.6.3 below). Tiny steps, but infinitely many of them, add up to going anywhere.

### 1.2 Convergent sequences are Cauchy

**Theorem 2.6.2.** Every convergent sequence is a Cauchy sequence.

The idea: if everybody is within $\frac\varepsilon2$ of $a$, then any two people are within $\varepsilon$ of each other.

_Proof._ Let $a_n \to a$ and $\varepsilon > 0$. Choose $N$ with $|a_n - a| < \frac\varepsilon2$ for all $n \ge N$. Then for $m, n \ge N$, by the triangle inequality,
$$|a_n - a_m| = |(a_n - a) + (a - a_m)| \le |a_n - a| + |a - a_m| < \frac\varepsilon2 + \frac\varepsilon2 = \varepsilon. \qquad \blacksquare$$

### 1.3 Cauchy sequences are bounded

**Lemma 2.6.3.** Cauchy sequences are bounded.

This is the same trick as "convergent $\Rightarrow$ bounded" ([Sequences and Series §1.2](SequencesAndSeries.md)), except the anchor is a term of the sequence instead of the limit.

_Proof._ Let $(a_n)$ be Cauchy. With $\varepsilon = 1$, there's $N$ such that $|a_n - a_m| < 1$ for all $m, n \ge N$. In particular, taking $m = N$, every $n \ge N$ has $|a_n - a_N| < 1$, so $|a_n| < |a_N| + 1$. Only finitely many terms come before $N$, so
$$M = \max\{\, |a_1|, |a_2|, \dots, |a_{N-1}|,\ |a_N| + 1 \,\}$$
satisfies $|a_n| \le M$ for every $n$. $\blacksquare$

## 2. The Cauchy Criterion

So convergent $\Rightarrow$ Cauchy. The big deal is that in $\mathbb{R}$ the arrow goes **both ways**.

**Theorem 2.6.4 (Cauchy Criterion).** A sequence converges if and only if it is a Cauchy sequence.

The picture for the hard direction: a Cauchy sequence is a crowd that eventually huddles tighter and tighter. Bolzano–Weierstrass finds a spot $x$ where _some_ of the crowd (a subsequence) gathers. But the crowd is huddled together, so if part of it is near $x$, all of it is.

_Proof._ ($\Rightarrow$) is Theorem 2.6.2.

($\Leftarrow$) Let $(a_n)$ be Cauchy. By Lemma 2.6.3 it's bounded, so by Bolzano–Weierstrass ([Monotone Sequences and Subsequences §2.2](MonotoneAndSubsequences.md)) it has a convergent subsequence $a_{n_k} \to x$. I claim the whole sequence converges to $x$.

Let $\varepsilon > 0$. Because $(a_n)$ is Cauchy, there's $N$ with
$$|a_n - a_m| < \frac\varepsilon2 \quad \text{for all } m, n \ge N.$$
Because $a_{n_k} \to x$, I can pick an index $K$ that is at least $N$ and far enough out that $|a_{n_K} - x| < \frac\varepsilon2$. Recall $n_K \ge K$ (shown in [Monotone Sequences and Subsequences §2.1](MonotoneAndSubsequences.md)), so $n_K \ge N$ as well. Now for any $n \ge N$, using the term $a_{n_K}$ as a stepping stone,
$$|a_n - x| \le |a_n - a_{n_K}| + |a_{n_K} - x| < \frac\varepsilon2 + \frac\varepsilon2 = \varepsilon.$$
So $a_n \to x$. $\blacksquare$

Now I finally have a convergence test that needs **no candidate limit and no monotonicity**. That's what makes it the workhorse for series (§3).

### 2.1 It fails in $\mathbb{Q}$

Take the decimal truncations of $\sqrt 2$ again: $a_1 = 1$, $a_2 = 1.4$, $a_3 = 1.41$, $a_4 = 1.414$, …, where $a_n$ has $n - 1$ decimal places. If $m, n \ge N$, then $a_m$ and $a_n$ agree in their first $N - 1$ decimal places, so
$$|a_n - a_m| < 10^{-(N-1)},$$
which beats any $\varepsilon$ once $N$ is large. So $(a_n)$ is a Cauchy sequence of rationals, but it has no limit in $\mathbb{Q}$: the place it's heading for is the hole at $\sqrt 2$ ([The Real Numbers §1](TheRealNumbers.md)).

A nice way to say it: a Cauchy sequence is a sequence that **deserves** to converge. A space is _complete_ when every sequence that deserves to converge actually does. $\mathbb{Q}$ isn't; $\mathbb{R}$ is. This is also why one construction of $\mathbb{R}$ literally defines real numbers as (classes of) Cauchy sequences of rationals ([The Real Numbers §3](TheRealNumbers.md)): you add exactly the limits that were missing.

### 2.2 The completeness family tree

The Cauchy Criterion joins a family of results that all say "$\mathbb{R}$ has no holes". Here's how my notes derived each one:

| Result                  | What it says                                   | I proved it from | Where |
| ----------------------- | ---------------------------------------------- | ---------------- | ----- |
| Axiom of Completeness   | bounded above $\Rightarrow$ has a sup          | (axiom)          | [The Real Numbers §3](TheRealNumbers.md) |
| Nested Interval Property| nested closed intervals share a point          | AoC              | [The Real Numbers §4.1](TheRealNumbers.md) |
| Monotone Convergence    | monotone + bounded $\Rightarrow$ converges     | AoC              | [Monotone §1](MonotoneAndSubsequences.md) |
| Bolzano–Weierstrass     | bounded $\Rightarrow$ convergent subsequence   | NIP (or MCT)     | [Monotone §2.2](MonotoneAndSubsequences.md) |
| Cauchy Criterion        | Cauchy $\iff$ convergent                       | BW               | §2 above |

All five fail in $\mathbb{Q}$, and the $\sqrt 2$ hole is the counterexample every time. In fact they're all equivalent ways of stating completeness, with one small caveat: to get back from NIP or the Cauchy Criterion to AoC, you also need to assume the Archimedean property (which AoC gives for free, [The Real Numbers §4.2](TheRealNumbers.md)).

### 2.3 When shrinking steps _are_ enough

§1.1 showed that $|a_{n+1} - a_n| \to 0$ is not enough to be Cauchy. But if the steps shrink **geometrically**, it is, and that gives a convergence test for recursive sequences that aren't monotone.

**Claim (contractive sequences).** Suppose there's a constant $0 < c < 1$ with
$$|a_{n+2} - a_{n+1}| \le c\,|a_{n+1} - a_n| \qquad \text{for all } n.$$
Then $(a_n)$ is Cauchy, and so it converges.

_Proof._ Let $d = |a_2 - a_1|$. Applying the hypothesis over and over (induction) gives $|a_{k+1} - a_k| \le c^{k-1} d$. Now for $m > n$, break the jump from $a_n$ to $a_m$ into single steps:
$$|a_m - a_n| \le \sum_{k=n}^{m-1} |a_{k+1} - a_k| \le d\left(c^{n-1} + c^{n} + \cdots + c^{m-2}\right) \le \frac{d\,c^{n-1}}{1 - c},$$
since a partial sum of a geometric series with positive terms is at most the full sum $c^{n-1} \cdot \frac{1}{1-c}$ ([Sequences and Series §4](SequencesAndSeries.md)). Also $c^{n-1} \to 0$ (same place), so given $\varepsilon > 0$ there's $N$ with $\frac{d\,c^{N-1}}{1 - c} < \varepsilon$. Then $m > n \ge N$ gives $|a_m - a_n| \le \frac{d\,c^{n-1}}{1-c} \le \frac{d\,c^{N-1}}{1-c} < \varepsilon$. By the Cauchy Criterion, $(a_n)$ converges. $\blacksquare$

The harmonic partial sums don't qualify: their steps $\frac{1}{n+1}$ shrink by the ratio $\frac{n+1}{n+2}$, which creeps up to $1$, so no single $c < 1$ works.

**Example: $a_1 = 1$, $a_{n+1} = \dfrac{1}{1 + a_n}$.** The terms are $1, \frac12, \frac23, \frac35, \frac58, \frac{8}{13}, \dots$ (ratios of consecutive Fibonacci numbers!), and they zig-zag, so MCT can't be applied to the whole sequence.

_Trapped in $[\frac12, 1]$:_ $a_1 = 1$, and if $a_n \in [\frac12, 1]$ then $1 + a_n \in [\frac32, 2]$, so $a_{n+1} \in [\frac12, \frac23]$.

_Contractive:_ subtracting two consecutive steps of the recursion,
$$a_{n+2} - a_{n+1} = \frac{1}{1 + a_{n+1}} - \frac{1}{1 + a_n} = \frac{a_n - a_{n+1}}{(1 + a_n)(1 + a_{n+1})},$$
and the denominator is at least $\left(\frac32\right)^2 = \frac94$. So the claim applies with $c = \frac49$, and $a_n \to L$ for some $L$, with $L \in [\frac12, 1]$ by the Order Limit Theorem. Now taking limits in the recursion is legal: $L = \frac{1}{1 + L}$, so $L^2 + L - 1 = 0$, and the positive root is $L = \frac{\sqrt 5 - 1}{2} \approx 0.618$. $\blacksquare$

| $n$                              | 1     | 2      | 3       | 4       | 5        |
| -------------------------------- | ----- | ------ | ------- | ------- | -------- |
| $a_n$                            | 1     | 0.5    | 0.667   | 0.6     | 0.625    |
| $\lvert a_{n+1} - a_n \rvert$    | 0.5   | 0.167  | 0.067   | 0.025   | 0.0096   |

Each gap is between a third and $0.4$ times the one before, comfortably under the guaranteed $\frac49 \approx 0.44$.

## 3. Payoff: convergence tests for series

A series converges when its partial sums $s_n = a_1 + \cdots + a_n$ converge ([Sequences and Series §4](SequencesAndSeries.md)). For series I almost never know the sum in advance, so the Cauchy Criterion is exactly the right tool. This is the start of Abbott's section 2.7.

### 3.1 Cauchy Criterion for series

For $n > m$, the difference of two partial sums is a **block** of consecutive terms:
$$s_n - s_m = a_{m+1} + a_{m+2} + \cdots + a_n.$$
So applying §2 to $(s_n)$:

**Cauchy Criterion for Series.** $\sum_{k=1}^\infty a_k$ converges if and only if
$$\forall\, \varepsilon > 0,\ \exists\, N \in \mathbb{N} : \quad n > m \ge N \implies |a_{m+1} + a_{m+2} + \cdots + a_n| < \varepsilon.$$

In words: **a series converges iff its tails can be made as small as I like, block by block.** No sum needs to be guessed.

Quick sanity check: with $n = m + 1$ the block is a single term, so convergence forces $|a_{m+1}| < \varepsilon$ for all $m \ge N$, i.e. $a_k \to 0$. That's the divergence test ([Sequences and Series §5](SequencesAndSeries.md)) falling out for free. And the harmonic series fails the criterion for the reason in §1.1: the block from $N+1$ to $2N$ always adds up to at least $\frac12$.

### 3.2 The Comparison Test

**Comparison Test.** Suppose $0 \le a_k \le b_k$ for all $k$.

1. If $\sum b_k$ converges, then $\sum a_k$ converges.
2. If $\sum a_k$ diverges, then $\sum b_k$ diverges.

Think of $\sum b_k$ as a ceiling: if the bigger series stays finite, the smaller one has no room to blow up.

_Proof._ For $n > m$, every term is non-negative and $a_k \le b_k$, so
$$|a_{m+1} + \cdots + a_n| = a_{m+1} + \cdots + a_n \le b_{m+1} + \cdots + b_n = |b_{m+1} + \cdots + b_n|.$$
If $\sum b_k$ converges, then given $\varepsilon > 0$ the Cauchy Criterion gives $N$ making the right side $< \varepsilon$ whenever $n > m \ge N$; then the left side is $< \varepsilon$ too, so $\sum a_k$ satisfies the Cauchy Criterion and converges. Part 2 is the contrapositive of part 1. $\blacksquare$

(Alternative proof: the partial sums of $\sum a_k$ are increasing and bounded by $\sum b_k$, so MCT does it, [Monotone Sequences and Subsequences §1.2](MonotoneAndSubsequences.md).)

**Examples.**

| Series                                   | Compare with                | Because                                                  | Verdict   |
| ---------------------------------------- | --------------------------- | -------------------------------------------------------- | --------- |
| $\sum \frac{1}{k^2 + k}$                 | $\sum \frac{1}{k^2}$        | $\frac{1}{k^2 + k} \le \frac{1}{k^2}$                    | converges |
| $\sum \frac{\sin^2 k}{k^2}$              | $\sum \frac{1}{k^2}$        | $0 \le \sin^2 k \le 1$                                   | converges |
| $\sum \frac{1}{\sqrt k}$                 | $\sum \frac1k$              | $\frac1k \le \frac{1}{\sqrt k}$                          | diverges  |
| $\sum \frac{1}{2^k + k}$                 | $\sum \frac{1}{2^k}$        | $\frac{1}{2^k + k} \le \frac{1}{2^k}$                    | converges |

The one thing to watch: the inequality has to point the **useful** way. Knowing $\frac{1}{k^2} \le \frac1k$ tells me nothing, since being smaller than a divergent series is no information at all.

### 3.3 The Absolute Convergence Test

**Absolute Convergence Test.** If $\sum |a_k|$ converges, then $\sum a_k$ converges.

This is the fact quietly used in [Sequences and Series §6](SequencesAndSeries.md), where "absolutely convergent" is treated as a special kind of convergent.

_Proof._ By the triangle inequality, for $n > m$,
$$|a_{m+1} + \cdots + a_n| \le |a_{m+1}| + \cdots + |a_n|.$$
Since $\sum |a_k|$ converges, the Cauchy Criterion makes the right side $< \varepsilon$ for $n > m \ge N$, hence the left side too. So $\sum a_k$ satisfies the Cauchy Criterion. $\blacksquare$

Intuition: taking absolute values only makes cancellation impossible, which can only make things **worse**. If the series converges even with all the signs turned to $+$, putting some minus signs back in can't break it.

**Example.** $\sum \frac{\sin k}{k^2}$ has terms of both signs in a messy pattern, so no alternating trick applies. But $\left|\frac{\sin k}{k^2}\right| \le \frac{1}{k^2}$, so $\sum \left|\frac{\sin k}{k^2}\right|$ converges by comparison, and then $\sum \frac{\sin k}{k^2}$ converges by this test.

**The converse is false**, and that's the whole reason "conditional convergence" is a thing:

| Series                                   | $\sum a_k$ converges? | $\sum \lvert a_k \rvert$ converges? |
| ---------------------------------------- | --------------------- | ----------------------------------- |
| $\sum \frac{(-1)^{k+1}}{k^2}$            | yes                   | yes (absolutely convergent)         |
| $\sum \frac{(-1)^{k+1}}{k}$              | yes ($= \ln 2$)       | no (conditionally convergent)       |
| $\sum \frac1k$                           | no                    | no                                  |
| (impossible)                             | no                    | yes                                 |

The last row is exactly what the test rules out.

## Summary

- **Cauchy:** for every $\varepsilon > 0$, all terms past some $N$ are within $\varepsilon$ of each other. No limit is mentioned.
- $|a_{n+1} - a_n| \to 0$ is **not** enough: harmonic partial sums and $\sqrt n$ both have shrinking steps but aren't Cauchy.
- Convergent $\Rightarrow$ Cauchy (split $\varepsilon$ in half), and Cauchy $\Rightarrow$ bounded.
- **Cauchy Criterion:** in $\mathbb{R}$, Cauchy $\iff$ convergent. Proof: bounded $\Rightarrow$ BW subsequence $\Rightarrow$ the huddled crowd follows it.
- In $\mathbb{Q}$ there are Cauchy sequences with no limit (truncations of $\sqrt 2$). AoC, NIP, MCT, BW and the Cauchy Criterion are all faces of completeness.
- **Series:** $\sum a_k$ converges iff blocks $a_{m+1} + \cdots + a_n$ get uniformly small. This gives the divergence test, the **Comparison Test** ($0 \le a_k \le b_k$) and the **Absolute Convergence Test** ($\sum \lvert a_k \rvert$ converges $\Rightarrow$ $\sum a_k$ converges, not conversely).
