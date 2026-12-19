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

## Summary

- **Cauchy:** for every $\varepsilon > 0$, all terms past some $N$ are within $\varepsilon$ of each other. No limit is mentioned.
- $|a_{n+1} - a_n| \to 0$ is **not** enough: harmonic partial sums and $\sqrt n$ both have shrinking steps but aren't Cauchy.
- Convergent $\Rightarrow$ Cauchy (split $\varepsilon$ in half), and Cauchy $\Rightarrow$ bounded.
- **Cauchy Criterion:** in $\mathbb{R}$, Cauchy $\iff$ convergent. Proof: bounded $\Rightarrow$ BW subsequence $\Rightarrow$ the huddled crowd follows it.
- In $\mathbb{Q}$ there are Cauchy sequences with no limit (truncations of $\sqrt 2$). AoC, NIP, MCT, BW and the Cauchy Criterion are all faces of completeness.
