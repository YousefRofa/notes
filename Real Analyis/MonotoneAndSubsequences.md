# Monotone Sequences, Subsequences and Bolzano–Weierstrass

So far, to show a sequence converges I had to **already know the limit** and then play the $\varepsilon$–$N$ game against it ([Sequences and Series §1.1](SequencesAndSeries.md)). That's a bit of a cheat: what if I have no idea what the limit is? This note is about theorems that say "it converges" without telling you to what. They're all powered by the Axiom of Completeness ([The Real Numbers §3](TheRealNumbers.md)). These notes follow sections 2.4 and 2.5 of Abbott.

## 1. The Monotone Convergence Theorem

**Definition.** A sequence $(a_n)$ is **increasing** if $a_n \le a_{n+1}$ for all $n$, and **decreasing** if $a_n \ge a_{n+1}$ for all $n$. It's **monotone** if it's one or the other.

(Abbott's "increasing" allows ties, so a constant sequence is both increasing and decreasing. Fine by me.)

**Theorem 2.4.2 (Monotone Convergence Theorem).** If a sequence is monotone and bounded, then it converges.

The picture: an increasing sequence can only move right. If there's a wall it can't pass (an upper bound), it has to pile up somewhere. And the place it piles up is the _first_ wall, the supremum.

_Proof._ Say $(a_n)$ is increasing and bounded. The set $\{a_n : n \in \mathbb{N}\}$ is nonempty and bounded above, so by AoC it has a supremum $s$. I claim $a_n \to s$.

Let $\varepsilon > 0$. Since $s$ is the **least** upper bound, $s - \varepsilon$ is not an upper bound (this is Lemma 1.3.8, [The Real Numbers §2.1](TheRealNumbers.md)), so there's some $N$ with $a_N > s - \varepsilon$. Now the sequence is increasing, so for every $n \ge N$,
$$s - \varepsilon < a_N \le a_n \le s.$$
Hence $|a_n - s| < \varepsilon$ for all $n \ge N$. The decreasing case is the same with $\inf$ (or apply this to $(-a_n)$). $\blacksquare$

Notice how little the proof uses: the sup gives the limit, and monotonicity means "once you're close, you stay close".

| Monotone? | Bounded? | Example                     | Converges?               |
| --------- | -------- | --------------------------- | ------------------------ |
| yes       | yes      | $1 - \frac1n$               | yes (MCT), to $1$        |
| yes       | no       | $n$                         | no                       |
| no        | yes      | $(-1)^n$                    | no                       |
| no        | yes      | $\frac{(-1)^n}{n}$          | yes, to $0$              |

So MCT is a **sufficient** condition, not a necessary one: $\frac{(-1)^n}{n}$ wiggles around forever and still converges. (Bounded is necessary though, [Sequences and Series §1.2](SequencesAndSeries.md).)

**MCT fails in $\mathbb{Q}$.** The decimal truncations of $\sqrt 2$,
$$1,\ 1.4,\ 1.41,\ 1.414,\ 1.4142,\ \dots$$
form an increasing sequence of rationals, bounded above by $2$. In $\mathbb{R}$ it converges to $\sqrt 2$. In $\mathbb{Q}$ it converges to nothing, because the spot it's heading for is a hole. So MCT is really just completeness in disguise.

### 1.1 Example: Babylonian $\sqrt 2$

Back in [Sequences and Series §1](SequencesAndSeries.md) I claimed that
$$a_1 = 2, \qquad a_{n+1} = \frac12\left(a_n + \frac{2}{a_n}\right)$$
converges to $\sqrt 2$. Now I can actually prove it, without knowing the limit in advance.

**Bounded below by $\sqrt 2$.** Every $a_n > 0$ (by induction: positive in, positive out). For $n \ge 1$, the AM–GM inequality $\frac{x + y}{2} \ge \sqrt{xy}$ (which is just $(\sqrt x - \sqrt y)^2 \ge 0$ rearranged) gives
$$a_{n+1} = \frac{a_n + \frac{2}{a_n}}{2} \ge \sqrt{a_n \cdot \frac{2}{a_n}} = \sqrt 2.$$
And $a_1 = 2 \ge \sqrt 2$ too. So $a_n \ge \sqrt 2$, i.e. $a_n^2 \ge 2$, for all $n$.

**Decreasing.**
$$a_{n+1} - a_n = \frac12\left(\frac{2}{a_n} - a_n\right) = \frac{2 - a_n^2}{2a_n} \le 0,$$
since $a_n^2 \ge 2$ and $a_n > 0$.

**So it converges** by MCT, say $a_n \to L$. By the Order Limit Theorem $L \ge \sqrt 2 > 0$, so I'm allowed to divide by $L$. The shifted sequence $(a_{n+1})$ has the same limit $L$, so taking limits on both sides of the recursion with the ALT:
$$L = \frac12\left(L + \frac2L\right) \implies 2L^2 = L^2 + 2 \implies L^2 = 2.$$
Since $L > 0$, $L = \sqrt 2$. $\blacksquare$

Watch the order of the logic: I had to know the limit **exists** before I could "take limits on both sides". Doing that trick on a divergent sequence gives nonsense. For example $b_1 = 1$, $b_{n+1} = 2b_n$ "satisfies" $L = 2L$, so "$L = 0$", but obviously $b_n = 2^{n-1} \to \infty$.

### 1.2 Application: series with positive terms

If every $a_k \ge 0$, the partial sums $s_n = a_1 + \cdots + a_n$ are increasing (each step adds something non-negative). So by MCT:

> **A series of non-negative terms converges if and only if its partial sums are bounded.**

("Only if" because convergent sequences are bounded.) This is how I'd prove $\sum \frac1{k^2}$ converges, as promised in [Sequences and Series §4](SequencesAndSeries.md). For $k \ge 2$, $\frac1{k^2} < \frac1{k(k-1)} = \frac1{k-1} - \frac1k$, so the sum telescopes:
$$s_n < 1 + \sum_{k=2}^{n} \left(\frac1{k-1} - \frac1k\right) = 1 + \left(1 - \frac1n\right) < 2.$$
The partial sums are bounded by $2$, so the series converges. $\blacksquare$

(The actual value $\frac{\pi^2}{6} \approx 1.645$ is way harder, and MCT doesn't care.)
