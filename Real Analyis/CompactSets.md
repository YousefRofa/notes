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

**Example: $K = \{1, \frac12, \frac13, \frac14, \dots\} \cup \{0\}$ is compact.** This one is a nice test case because it's the set from the "escape through the edge" bullet in §1, with the hole plugged.

_Proof._ $K \subseteq [0, 1]$, so it's bounded. For closed, I'll show the complement is open and use [Topology and Continuity §3.2](TopologyAndContinuity.md). The gaps between consecutive points of $K$ are open intervals, and
$$K^c = (-\infty, 0) \cup (1, \infty) \cup \bigcup_{n=1}^\infty \left(\tfrac{1}{n+1}, \tfrac1n\right).$$
To check this, take $x \in (0, 1)$ with $x \notin K$. By the Archimedean property ([The Real Numbers §4.2](TheRealNumbers.md)) there's a smallest $n$ with $\frac{1}{n+1} < x$, and then $x \le \frac1n$ (by minimality if $n \ge 2$, and because $x < 1$ if $n = 1$); since $x \ne \frac1n$, in fact $x \in \left(\frac{1}{n+1}, \frac1n\right)$. Conversely none of these intervals contains a point of $K$. So $K^c$ is a union of open intervals, hence open, so $K$ is closed. Closed and bounded, so compact. $\blacksquare$

It's fun to also see the sequence definition directly. Take any sequence $(x_n)$ in $K$. Either some value of $K$ is hit infinitely often (then that's a constant subsequence), or the sequence visits infinitely many different points $\frac1m$. In the second case I can pick a subsequence $\frac{1}{m_1}, \frac{1}{m_2}, \dots$ with $m_1 < m_2 < \cdots$, so $\frac{1}{m_k} \le \frac1k \to 0$, and $0 \in K$. Every sequence ends up either parked at a point or sliding down to $0$, and both are caught.

| Set                                      | Closed? | Bounded? | Compact? |
| ---------------------------------------- | ------- | -------- | -------- |
| $\{\frac1n : n \in \mathbb{N}\}$         | no      | yes      | no       |
| $\{\frac1n : n \in \mathbb{N}\} \cup \{0\}$ | yes  | yes      | yes      |
| $\{n : n \in \mathbb{N}\} \cup \{0\}$    | yes     | no       | no       |

One extra point is the whole difference between the first two rows: $0$ is the only limit point of $\{\frac1n\}$, and compactness just asks for it to be included.

Closed-and-bounded is the test I'll actually use, but the sequence definition is the one that carries over to fancier spaces, where "closed and bounded" is no longer enough. Abbott also gives a third equivalent version in terms of open covers (the Heine–Borel Theorem), which is §3.

## 3. Open covers

The sequence definition is about **points** piling up. There's a third way to say "compact" that's about **sets** instead, and it's the version that topologists actually take as the definition.

**Definition.** An **open cover** of $A \subseteq \mathbb{R}$ is a collection $\{O_\lambda : \lambda \in \Lambda\}$ of open sets with $A \subseteq \bigcup_{\lambda} O_\lambda$. A **finite subcover** is a finite subcollection $O_{\lambda_1}, \dots, O_{\lambda_n}$ that still covers $A$.

I picture each $O_\lambda$ as an umbrella, and $A$ as a crowd standing in the rain. An open cover keeps everyone dry; a finite subcover does it with finitely many umbrellas.

**Example: $(0, 1)$ has an open cover with no finite subcover.** Let $O_n = \left(\frac1n, 1\right)$ for $n \ge 2$.

_Proof._ _It's a cover:_ if $x \in (0, 1)$, the Archimedean property ([The Real Numbers §4.2](TheRealNumbers.md)) gives $n$ with $\frac1n < x$, and $n \ge 2$ because $x < 1$. So $x \in O_n$.

_No finite subcover:_ the sets are nested, $O_2 \subseteq O_3 \subseteq \cdots$, so the union of finitely many of them, $O_{n_1}, \dots, O_{n_k}$, is just the biggest one, $O_N = \left(\frac1N, 1\right)$ with $N = \max\{n_1, \dots, n_k\}$. That misses $\frac{1}{2N} \in (0, 1)$. $\blacksquare$

Every umbrella stops short of $0$, so the people near the missing endpoint keep needing new ones. It's the "escape through the edge" from §1 again, and escaping to infinity shows up too:

| Set           | Open cover                                      | Why no finite subcover                           |
| ------------- | ----------------------------------------------- | ------------------------------------------------ |
| $(0, 1)$      | $\left(\frac1n, 1\right)$, $n \ge 2$            | finitely many only reach down to $\frac1N$       |
| $[0, \infty)$ | $(-1, n)$, $n \in \mathbb{N}$                   | finitely many only reach up to $N$               |
| $\mathbb{Z}$  | $\left(n - \frac12, n + \frac12\right)$, $n \in \mathbb{Z}$ | each umbrella covers just one integer |

None of these three sets is compact, and that's no coincidence: the Heine–Borel Theorem says that in $\mathbb{R}$, a set is compact exactly when **every** open cover has a finite subcover.

## Summary

- **Compact:** every sequence in $K$ has a subsequence converging to a point of $K$.
- It rules out escaping to infinity (bounded) and escaping through the edge (closed).
- In $\mathbb{R}$: compact $\iff$ closed and bounded. So $[a, b]$, finite sets and the Cantor set are compact; $(0, 1]$, $[0, \infty)$ and $\mathbb{Q} \cap [0, 1]$ are not.
