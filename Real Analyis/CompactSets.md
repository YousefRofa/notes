# Compact Sets

Closed sets are closed under taking limits ([Topology and Continuity §3.1](TopologyAndContinuity.md)), and Bolzano–Weierstrass says every bounded sequence has a convergent subsequence ([Monotone Sequences and Subsequences §2.2](MonotoneAndSubsequences.md)). Glue those two ideas together and you get **compactness**: sets that sequences can't escape from, neither by running off to infinity nor by sneaking into a hole at the edge. These notes follow section 3.3 of Abbott.

## 1. Definition

**Definition.** A set $K \subseteq \mathbb{R}$ is **compact** if every sequence in $K$ has a subsequence that converges to a limit that is **also in $K$**.

I like to think of it as a trap: whatever sequence you drop into $K$, some part of it is forced to pile up at a point of $K$. There are exactly two ways a sequence could wriggle out, and compactness rules out both:

- **escape to infinity:** $(n)$ lives in $[0, \infty)$, but every subsequence is unbounded, so none converges;
- **escape through the edge:** $(\frac1n)$ lives in $(0, 1]$, but it converges to $0$, so every subsequence does too ([Monotone Sequences and Subsequences §2.1](MonotoneAndSubsequences.md)), and $0 \notin (0, 1]$.

**Example: $[a, b]$ is compact.**

_Proof._ Let $(x_n)$ be any sequence in $[a, b]$. It's bounded, since $|x_n| \le \max\{|a|, |b|\}$, so by Bolzano–Weierstrass it has a convergent subsequence $x_{n_k} \to x$. Every term satisfies $a \le x_{n_k} \le b$, so the Order Limit Theorem ([Sequences and Series §3](SequencesAndSeries.md)) gives $a \le x \le b$. So the limit is in $[a, b]$. $\blacksquare$

Bolzano–Weierstrass stops the escape to infinity, and the closed endpoints (via the OLT) stop the escape through the edge.

| Set                          | Compact? | Reason                                                        |
| ---------------------------- | -------- | ------------------------------------------------------------- |
| $[0, 1]$                     | yes      | BW + OLT, as above                                            |
| $(0, 1]$                     | no       | $\frac1n \to 0 \notin (0, 1]$                                 |
| $[0, \infty)$                | no       | $(n)$ has no convergent subsequence                           |
| $\mathbb{Z}$                 | no       | $(n)$ again                                                   |
| $[0, 1] \cap \mathbb{Q}$     | no       | truncations of $\frac{\sqrt 2}{2}$ converge to an irrational  |
| any finite set               | yes      | some value repeats infinitely often: a constant subsequence   |

The finite-set row is a pigeonhole argument: infinitely many terms, finitely many values, so some value $v$ is hit by $x_n$ for infinitely many $n$, and those terms form a constant subsequence $v, v, v, \dots \to v \in K$.

## 2. Compact = closed and bounded

Checking "every sequence has a good subsequence" directly is a pain. Luckily, in $\mathbb{R}$ there's a much easier test, and the proof is just the $[a, b]$ argument with the OLT swapped for closedness.

**Theorem (Characterization of compactness in $\mathbb{R}$).** A set $K \subseteq \mathbb{R}$ is compact if and only if it is closed and bounded.

_Proof._ ($\Leftarrow$) Let $K$ be closed and bounded, and let $(x_n)$ be a sequence in $K$. It's bounded, so Bolzano–Weierstrass gives a subsequence $x_{n_k} \to x$. That subsequence is a convergent sequence of points of $K$, and $K$ is closed, so its limit is in $K$ ([Topology and Continuity §3.1](TopologyAndContinuity.md)). So $x \in K$.

($\Rightarrow$) Let $K$ be compact.

_Bounded:_ suppose not. Then for each $n$ I can pick $x_n \in K$ with $|x_n| > n$. Any subsequence has $|x_{n_k}| > n_k \ge k$, so it's unbounded and can't converge (convergent sequences are bounded, [Sequences and Series §1.2](SequencesAndSeries.md)). That contradicts compactness.

_Closed:_ let $(x_n)$ be a sequence in $K$ converging to some $x$; I need $x \in K$. By compactness some subsequence converges to a point $y \in K$. But every subsequence of a convergent sequence has the same limit ([Monotone Sequences and Subsequences §2.1](MonotoneAndSubsequences.md)), so $y = x$, and $x \in K$. $\blacksquare$

**Example: the Cantor set is compact.** It's closed (an intersection of closed sets, [Countability §4](Countability.md)) and bounded (it sits inside $[0, 1]$). So any sequence of points of $C$, however wildly it jumps between the gaps, has a subsequence converging to a point that is still in $C$. Not bad for a set of length zero that contains no interval at all!

Closed-and-bounded is the test I'll actually use, but the sequence definition is the one that carries over to fancier spaces, where "closed and bounded" is no longer enough. Abbott also gives a third equivalent version in terms of open covers (the Heine–Borel Theorem), which I'll come back to.

## Summary

- **Compact:** every sequence in $K$ has a subsequence converging to a point of $K$.
- It rules out escaping to infinity (bounded) and escaping through the edge (closed).
- In $\mathbb{R}$: compact $\iff$ closed and bounded. So $[a, b]$, finite sets and the Cantor set are compact; $(0, 1]$, $[0, \infty)$ and $\mathbb{Q} \cap [0, 1]$ are not.
