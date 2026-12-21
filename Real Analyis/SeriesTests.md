# More Series Tests

The Cauchy Criterion already gave me the Comparison Test and the Absolute Convergence Test ([Cauchy Sequences §3](CauchySequences.md)). Both of those only ever look at non-negative terms (or at absolute values), so they're blind to series that converge **because** of cancellation. This note collects more tests, starting with the one that handles cancellation. These notes follow sections 2.4 and 2.7 of Abbott.

## 1. The Alternating Series Test

**Alternating Series Test.** Let $(a_n)$ be a decreasing sequence with $a_n \to 0$. Then
$$\sum_{n=1}^\infty (-1)^{n+1} a_n = a_1 - a_2 + a_3 - a_4 + \cdots$$
converges.

The picture: walk forward $a_1$, step back $a_2$, forward $a_3$, back $a_4$, … Each step is no longer than the one before, so I keep overshooting and undershooting by less and less, zig-zagging in on a single point.

_Proof._ Let $s_n$ be the partial sums. I'll handle the even and odd partial sums separately.

_Even sums increase._ Grouping in pairs, $s_{2n} = (a_1 - a_2) + (a_3 - a_4) + \cdots + (a_{2n-1} - a_{2n})$, and every bracket is $\ge 0$ because $(a_n)$ is decreasing. So $s_{2n+2} = s_{2n} + (a_{2n+1} - a_{2n+2}) \ge s_{2n}$.

_Even sums are bounded._ Grouping the other way,
$$s_{2n} = a_1 - (a_2 - a_3) - (a_4 - a_5) - \cdots - (a_{2n-2} - a_{2n-1}) - a_{2n} \le a_1,$$
since every bracket and $a_{2n}$ are $\ge 0$. And $s_{2n} \ge s_2 = a_1 - a_2 \ge 0$.

So by the Monotone Convergence Theorem ([Monotone Sequences and Subsequences §1](MonotoneAndSubsequences.md)), $s_{2n} \to S$ for some $S$. The odd sums follow along: $s_{2n+1} = s_{2n} + a_{2n+1} \to S + 0 = S$ by the ALT.

_Gluing._ Given $\varepsilon > 0$, choose $N_1$ with $|s_{2n} - S| < \varepsilon$ for $n \ge N_1$ and $N_2$ with $|s_{2n+1} - S| < \varepsilon$ for $n \ge N_2$. Every index $m \ge \max\{2N_1, 2N_2 + 1\}$ is either even or odd, and is covered by one of these. So $s_m \to S$. $\blacksquare$

**Example: the alternating harmonic series.** $a_n = \frac1n$ is decreasing with limit $0$, so $1 - \frac12 + \frac13 - \frac14 + \cdots$ converges. You can watch the zig-zag (the sum turns out to be $\ln 2 \approx 0.693$):

| $n$          | 1     | 2     | 3       | 4       | 5       | 6       |
| ------------ | ----- | ----- | ------- | ------- | ------- | ------- |
| $s_n$        | 1     | 0.5   | 0.833   | 0.583   | 0.783   | 0.617   |

The even sums climb ($0.5,\ 0.583,\ 0.617, \dots$), the odd sums fall ($1,\ 0.833,\ 0.783, \dots$), and $\ln 2$ is trapped in between. This is the series that converges only conditionally, the one that can be rearranged to give a different sum ([Sequences and Series §6](SequencesAndSeries.md)): the Absolute Convergence Test can't see it, since $\sum \frac1n$ diverges, but this test can.

Both hypotheses are doing work. Without $a_n \to 0$ the divergence test kills the series (e.g. $1 - 1 + 1 - 1 + \cdots$), and the "decreasing" part is what makes the brackets in the proof non-negative.
