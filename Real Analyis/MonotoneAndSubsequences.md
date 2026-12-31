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

**Another one: nested square roots.** What is $\sqrt{2 + \sqrt{2 + \sqrt{2 + \cdots}}}$? To make sense of it, define
$$a_1 = \sqrt 2, \qquad a_{n+1} = \sqrt{2 + a_n},$$
so $a_2 = \sqrt{2 + \sqrt 2}$, $a_3 = \sqrt{2 + \sqrt{2 + \sqrt 2}}$, and so on. Same recipe as before: bounded, monotone, then take limits.

_Bounded above by $2$._ $a_1 = \sqrt 2 < 2$, and if $a_n < 2$ then $a_{n+1} = \sqrt{2 + a_n} < \sqrt 4 = 2$. Also every $a_n > 0$, being a square root of something positive.

_Increasing._ Since $a_{n+1}^2 = 2 + a_n$,
$$a_{n+1}^2 - a_n^2 = 2 + a_n - a_n^2 = (2 - a_n)(1 + a_n) > 0,$$
because $0 < a_n < 2$. Both terms are positive, so $a_{n+1} > a_n$.

_So it converges_ by MCT, say $a_n \to L$, and $L \ge a_1 > 0$ by the Order Limit Theorem. To avoid needing anything about limits of square roots, I take limits in the squared recursion $a_{n+1}^2 = 2 + a_n$ instead. The ALT gives $L^2 = 2 + L$, i.e. $(L - 2)(L + 1) = 0$, and since $L > 0$, $L = 2$. $\blacksquare$

| $n$          | 1        | 2        | 3        | 4        | 5        |
| ------------ | -------- | -------- | -------- | -------- | -------- |
| $a_n$        | 1.4142   | 1.8478   | 1.9616   | 1.9904   | 1.9976   |
| $2 - a_n$    | 0.5858   | 0.1522   | 0.0384   | 0.0096   | 0.0024   |

The gap to $2$ shrinks by roughly a factor of $4$ each time, and that's no accident: $4 - a_{n+1}^2 = 2 - a_n$ factors as $(2 - a_{n+1})(2 + a_{n+1}) = 2 - a_n$, so $2 - a_{n+1} = \frac{2 - a_n}{2 + a_{n+1}}$, and $2 + a_{n+1}$ is close to $4$.

### 1.2 Application: series with positive terms

If every $a_k \ge 0$, the partial sums $s_n = a_1 + \cdots + a_n$ are increasing (each step adds something non-negative). So by MCT:

> **A series of non-negative terms converges if and only if its partial sums are bounded.**

("Only if" because convergent sequences are bounded.) This is how I'd prove $\sum \frac1{k^2}$ converges, as promised in [Sequences and Series §4](SequencesAndSeries.md). For $k \ge 2$, $\frac1{k^2} < \frac1{k(k-1)} = \frac1{k-1} - \frac1k$, so the sum telescopes:
$$s_n < 1 + \sum_{k=2}^{n} \left(\frac1{k-1} - \frac1k\right) = 1 + \left(1 - \frac1n\right) < 2.$$
The partial sums are bounded by $2$, so the series converges. $\blacksquare$

(The actual value $\frac{\pi^2}{6} \approx 1.645$ is way harder, and MCT doesn't care.)

## 2. Subsequences and Bolzano–Weierstrass

### 2.1 Subsequences

**Definition 2.5.1.** Let $(a_n)$ be a sequence and let $n_1 < n_2 < n_3 < \cdots$ be a strictly increasing sequence of natural numbers. Then
$$(a_{n_1}, a_{n_2}, a_{n_3}, \dots) = (a_{n_k})_{k=1}^\infty$$
is a **subsequence** of $(a_n)$.

So a subsequence is what's left when I cross out some (possibly infinitely many) terms, as long as infinitely many survive, and I'm **not allowed to reorder** them. From $(1, \frac12, \frac13, \frac14, \dots)$:

- $(\frac12, \frac14, \frac16, \dots)$ is a subsequence ($n_k = 2k$);
- $(\frac1{10}, \frac15, \frac12, \dots)$ is not (wrong order);
- $(1, 1, \frac12, \frac12, \dots)$ is not (you can't use a term twice).

**Theorem 2.5.2.** Subsequences of a convergent sequence converge to the same limit as the original sequence.

_Proof._ First a tiny fact: $n_k \ge k$ for every $k$. Induction: $n_1 \ge 1$, and if $n_k \ge k$ then $n_{k+1} > n_k \ge k$, so $n_{k+1} \ge k + 1$.

Now let $a_n \to a$ and $\varepsilon > 0$. Choose $N$ with $|a_n - a| < \varepsilon$ for all $n \ge N$. If $k \ge N$, then $n_k \ge k \ge N$, so $|a_{n_k} - a| < \varepsilon$. $\blacksquare$

Intuitively: if **all** the terms eventually huddle near $a$, then so do any infinitely many of them.

**Divergence criterion.** The contrapositive is super handy: if a sequence has two subsequences converging to **different** limits, it diverges. For $(-1)^n$, the even terms give $(1, 1, 1, \dots) \to 1$ and the odd terms give $(-1, -1, -1, \dots) \to -1$. Done, no $\varepsilon$ needed.

### 2.2 The Bolzano–Weierstrass Theorem

$(-1)^n$ diverges, but it does have convergent subsequences. Is that a coincidence?

**Theorem 2.5.5 (Bolzano–Weierstrass).** Every bounded sequence contains a convergent subsequence.

Think of it as a pigeonhole argument with infinitely many pigeons: infinitely many terms are crammed into a finite interval, so they have to bunch up somewhere.

_Proof (bisection, using NIP)._ Let $|a_n| \le M$ for all $n$, and let $I_1 = [-M, M]$. Cut $I_1$ in half into $[-M, 0]$ and $[0, M]$. At least one half contains $a_n$ for **infinitely many** $n$ (if both halves only had finitely many, there would be only finitely many indices $n$ in total). Call that half $I_2$. Cut $I_2$ in half, and again keep a half that contains $a_n$ for infinitely many $n$; call it $I_3$. Keep going. I get closed intervals
$$I_1 \supseteq I_2 \supseteq I_3 \supseteq \cdots, \qquad \text{length}(I_k) = \frac{2M}{2^{k-1}} = \frac{M}{2^{k-2}}.$$
Now pick the subsequence: let $n_1 = 1$ (so $a_{n_1} \in I_1$). Having chosen $n_{k-1}$, choose $n_k > n_{k-1}$ with $a_{n_k} \in I_k$. This is always possible, because $I_k$ contains $a_n$ for infinitely many $n$, so some of those $n$ are bigger than $n_{k-1}$.

By the Nested Interval Property ([The Real Numbers §4.1](TheRealNumbers.md)) there's an $x$ in every $I_k$. Both $a_{n_k}$ and $x$ live in $I_k$, so they're at most its length apart:
$$|a_{n_k} - x| \le \frac{M}{2^{k-2}}.$$
Given $\varepsilon > 0$, use the Archimedean property to pick $K > 2$ with $K - 2 > \frac{M}{\varepsilon}$. Since $2^{K-2} \ge K - 2$, this gives $\frac{M}{2^{K-2}} \le \frac{M}{K-2} < \varepsilon$. Then for $k \ge K$, $|a_{n_k} - x| \le \frac{M}{2^{k-2}} \le \frac{M}{2^{K-2}} < \varepsilon$. So $a_{n_k} \to x$. $\blacksquare$

I really like this one: it's literally binary search, done infinitely many times, and completeness (via NIP) guarantees there's something at the end of the search.

**Second proof (via MCT).** Here's a slicker route that reuses §1. Call an index $m$ a **peak** if $a_m \ge a_n$ for every $n > m$ (the term at $m$ is at least everything after it).

_Claim: every sequence has a monotone subsequence._ If there are infinitely many peaks $m_1 < m_2 < \cdots$, then $a_{m_1} \ge a_{m_2} \ge \cdots$ by the definition of a peak, which is a decreasing subsequence. If there are only finitely many peaks, let $n_1$ be past the last one (or $n_1 = 1$ if there are none). $n_1$ isn't a peak, so there's $n_2 > n_1$ with $a_{n_2} > a_{n_1}$. $n_2$ isn't a peak either, so there's $n_3 > n_2$ with $a_{n_3} > a_{n_2}$, and so on: an increasing subsequence.

Now if $(a_n)$ is bounded, that monotone subsequence is bounded too, so it converges by MCT. $\blacksquare$

(The picture for peaks: stand on top of term $m$ and look right. If you can see all the way to infinity without anything taller blocking the view, $m$ is a peak.)

### 2.3 Examples and non-examples

| Sequence                                       | Bounded? | A convergent subsequence             |
| ---------------------------------------------- | -------- | ------------------------------------ |
| $(-1)^n$                                       | yes      | $a_{2k} = 1 \to 1$                   |
| $\left(1, \frac12, 1, \frac13, 1, \frac14, \dots\right)$ | yes | $(\frac12, \frac13, \frac14, \dots) \to 0$ |
| $(n)$                                          | no       | none: every subsequence is unbounded |
| $\left((-1)^n n\right)$                        | no       | none                                 |

Bounded is exactly what BW needs: $(n)$ has no convergent subsequence at all, since $n_k \ge k$ makes every subsequence blow up.

**Fun fact.** List the rationals in $[0, 1]$ as a sequence $(r_n)$ (they're countable, [Countability §2](Countability.md)). Then **every** $x \in [0, 1]$ is the limit of some subsequence! Each neighbourhood $V_{1/k}(x)$ contains infinitely many rationals in $[0, 1]$ (density, [The Real Numbers §4.3](TheRealNumbers.md)), so I can keep picking $r_{n_k} \in V_{1/k}(x)$ with $n_k > n_{k-1}$, and then $|r_{n_k} - x| < \frac1k \to 0$. One sequence, uncountably many subsequential limits.

## Summary

- Monotone: always $\le$ the next term, or always $\ge$. **MCT:** monotone + bounded $\Rightarrow$ convergent, and the limit is the sup (or inf).
- MCT lets me prove convergence without knowing the limit; only **then** may I "take limits on both sides" of a recursion.
- A series of non-negative terms converges iff its partial sums are bounded.
- Subsequence: keep infinitely many terms, in order. Subsequences of a convergent sequence converge to the same limit; two different subsequential limits $\Rightarrow$ divergence.
- **Bolzano–Weierstrass:** every bounded sequence has a convergent subsequence. Proofs: bisection + NIP, or "every sequence has a monotone subsequence" + MCT.
- Both MCT and BW fail in $\mathbb{Q}$: they're completeness in disguise.
