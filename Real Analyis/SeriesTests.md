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

**Counterexample: $a_n \to 0$ alone is not enough.** It's tempting to think "alternating, with terms going to $0$" should do it. But let the odd terms shrink like $\frac1k$ and the even terms like $\frac1{k^2}$:
$$a_{2k-1} = \frac1k, \qquad a_{2k} = \frac{1}{k^2}, \qquad \text{so} \qquad \sum (-1)^{n+1} a_n = 1 - 1 + \frac12 - \frac14 + \frac13 - \frac19 + \frac14 - \frac1{16} + \cdots$$
Every $a_n > 0$ and $a_n \to 0$ (both the odd and even terms do), but $(a_n)$ is not decreasing: $a_4 = \frac14 < \frac13 = a_5$.

**Claim.** This series diverges.

_Proof._ Pair each forward step with the step back after it:
$$s_{2n} = \sum_{k=1}^n \left(\frac1k - \frac{1}{k^2}\right) = \left(1 + \frac12 + \cdots + \frac1n\right) - \left(1 + \frac14 + \cdots + \frac{1}{n^2}\right).$$
The second bracket is a partial sum of the convergent $\sum \frac{1}{k^2}$ (§2), so it's bounded by some $M$. The first is a harmonic partial sum, which is unbounded ([Sequences and Series §4](SequencesAndSeries.md)). So $s_{2n} \ge \left(1 + \cdots + \frac1n\right) - M$ is unbounded, and a convergent sequence is bounded ([Sequences and Series §1.2](SequencesAndSeries.md)), so $(s_n)$ diverges. $\blacksquare$

| $n$          | 1   | 2      | 3        | 4        | 5        |
| ------------ | --- | ------ | -------- | -------- | -------- |
| $s_{2n}$     | 0   | 0.25   | 0.472    | 0.660    | 0.820    |

The steps back are just too short: they shrink like $\frac1{k^2}$ while the steps forward only shrink like $\frac1k$, so nothing cancels the harmonic growth. The slow drift upward never stops.

## 2. The Cauchy Condensation Test

To show the harmonic series diverges, I grouped its terms into blocks of length $1, 2, 4, 8, \dots$ ([Sequences and Series §4](SequencesAndSeries.md)). That trick turns into a general test for series with decreasing terms.

**Cauchy Condensation Test.** Let $(b_n)$ be decreasing with $b_n \ge 0$. Then $\sum_{n=1}^\infty b_n$ converges if and only if
$$\sum_{k=0}^\infty 2^k b_{2^k} = b_1 + 2b_2 + 4b_4 + 8b_8 + \cdots$$
converges.

The idea: since the terms decrease, every term in the block $b_{2^k}, \dots, b_{2^{k+1}-1}$ is squeezed between $b_{2^{k+1}}$ and $b_{2^k}$, so the whole block (which has $2^k$ terms) is roughly $2^k b_{2^k}$. Only the dyadic samples matter.

_Proof._ Write $s_n = b_1 + \cdots + b_n$ and $t_k = b_1 + 2b_2 + \cdots + 2^k b_{2^k}$. Both series have non-negative terms, so each converges iff its partial sums are bounded ([Monotone Sequences and Subsequences §1.2](MonotoneAndSubsequences.md)).

($\Leftarrow$) Suppose $t_k \le M$ for all $k$. Given $n$, pick $k$ with $n \le 2^{k+1} - 1$. Group $s_{2^{k+1}-1}$ into blocks starting at powers of $2$; the block starting at $b_{2^j}$ has $2^j$ terms, each $\le b_{2^j}$:
$$s_n \le s_{2^{k+1}-1} = b_1 + (b_2 + b_3) + (b_4 + \cdots + b_7) + \cdots + (b_{2^k} + \cdots + b_{2^{k+1}-1}) \le b_1 + 2b_2 + 4b_4 + \cdots + 2^k b_{2^k} = t_k \le M.$$

($\Rightarrow$) Suppose $s_n \le M$ for all $n$. Now group into blocks **ending** at powers of $2$; the block ending at $b_{2^j}$ has $2^{j-1}$ terms, each $\ge b_{2^j}$:
$$s_{2^k} = b_1 + b_2 + (b_3 + b_4) + (b_5 + \cdots + b_8) + \cdots + (b_{2^{k-1}+1} + \cdots + b_{2^k}) \ge b_1 + b_2 + 2b_4 + 4b_8 + \cdots + 2^{k-1} b_{2^k}.$$
The right side is $\frac12 b_1 + \frac12 t_k \ge \frac12 t_k$, so $t_k \le 2 s_{2^k} \le 2M$. $\blacksquare$

**Example: $p$-series.** For $p > 0$, $b_n = \frac{1}{n^p}$ is decreasing and positive, and the condensed series is
$$\sum_{k=0}^\infty 2^k \cdot \frac{1}{(2^k)^p} = \sum_{k=0}^\infty \left(2^{1-p}\right)^k,$$
a geometric series with ratio $2^{1-p}$. It converges iff $2^{1-p} < 1$, i.e. iff $p > 1$. (For $p \le 0$ the terms don't even tend to $0$.) So

| Series                         | $p$          | Condensed ratio $2^{1-p}$ | Verdict   |
| ------------------------------ | ------------ | ------------------------- | --------- |
| $\sum \frac{1}{\sqrt n}$       | $\frac12$    | $\sqrt 2$                 | diverges  |
| $\sum \frac1n$                 | $1$          | $1$                       | diverges  |
| $\sum \frac{1}{n^2}$           | $2$          | $\frac12$                 | converges |

> $\displaystyle\sum_{n=1}^\infty \frac{1}{n^p}$ converges if and only if $p > 1$.

For $p = 1$ the condensed series is $1 + 1 + 1 + \cdots$, which is exactly the harmonic grouping argument again. And this gives a whole family of comparison targets for the Comparison Test ([Cauchy Sequences §3.2](CauchySequences.md)) in one go.

### 2.1 Squeezing in between $p = 1$ and $p > 1$

The $p$-series table has a gap: $\sum \frac1n$ diverges, but $\sum \frac{1}{n^{1+\varepsilon}}$ converges for **every** $\varepsilon > 0$, however tiny. Is there anything in between? Condensation is the perfect tool to find out, because it turns $n$ into $2^k$, and so it turns $\ln n$ into $\ln 2^k = k \ln 2$. Each time I condense, one logarithm gets "peeled off".

**Example: $\sum \frac{1}{n \ln n}$ diverges.** The term isn't defined at $n = 1$ (since $\ln 1 = 0$), so set $b_1 = b_2$ and $b_n = \frac{1}{n \ln n}$ for $n \ge 2$. Changing one term only shifts every partial sum by a constant, so it doesn't affect convergence. For $n \ge 2$, both $n$ and $\ln n$ are positive and increasing, so $n \ln n$ is increasing and $(b_n)$ is decreasing and positive. The condensed terms are
$$2^k b_{2^k} = 2^k \cdot \frac{1}{2^k \cdot k \ln 2} = \frac{1}{\ln 2} \cdot \frac1k \qquad (k \ge 1),$$
so the condensed series is $b_1 + \frac{1}{\ln 2}\left(1 + \frac12 + \frac13 + \cdots\right)$. Its partial sums are $\frac{1}{\ln 2}$ times the harmonic partial sums (plus $b_1$), which are unbounded. So it diverges, and by condensation so does $\sum \frac{1}{n \ln n}$. $\blacksquare$

**Example: $\sum \frac{1}{n (\ln n)^2}$ converges.** Same set-up ($b_1 = b_2$, decreasing for the same reason), and now
$$2^k b_{2^k} = 2^k \cdot \frac{1}{2^k \cdot k^2 (\ln 2)^2} = \frac{1}{(\ln 2)^2} \cdot \frac{1}{k^2},$$
which is a constant times the convergent $p$-series with $p = 2$. So the condensed series converges, and hence so does the original. $\blacksquare$

| Series                              | Condensed series (up to a constant) | Verdict   |
| ----------------------------------- | ----------------------------------- | --------- |
| $\sum \frac1n$                      | $\sum 1$                            | diverges  |
| $\sum \frac{1}{n \ln n}$            | $\sum \frac1k$                      | diverges  |
| $\sum \frac{1}{n (\ln n)^2}$        | $\sum \frac{1}{k^2}$                | converges |
| $\sum \frac{1}{n^{2}}$              | $\sum \left(\frac12\right)^k$       | converges |

The fun part: $\frac{1}{n(\ln n)^2}$ is eventually **bigger** than $\frac{1}{n^{1+\varepsilon}}$ for every fixed $\varepsilon > 0$, because $(\ln n)^2$ grows slower than any power $n^{\varepsilon}$. So the Comparison Test against $p$-series could never have proved this one converges, but condensation does it in one line. It also means there's no clean dividing line between "convergent" and "divergent" decay rates: there's no smallest exponent that works, and I can always slip another logarithm into the gap.

## 3. The Ratio Test

Condensation is great for terms like $\frac{1}{n^p}$, but useless for terms built out of powers and factorials, like $\frac{n}{2^n}$. For those, the natural move is to compare each term with the **previous** one. If every term is eventually less than a fixed fraction of the one before, the series is basically geometric, and geometric series converge ([Sequences and Series §4](SequencesAndSeries.md)).

**Ratio Test.** Let $a_n \neq 0$ for all $n$, and suppose $\left|\frac{a_{n+1}}{a_n}\right| \to r$.

1. If $r < 1$, then $\sum a_n$ converges absolutely.
2. If $r > 1$, then $\sum a_n$ diverges.

_Proof._ (1) The ratios approach $r$, but they don't have to be below $r$, so I leave myself some room: pick $r'$ with $r < r' < 1$ (say $r' = \frac{1 + r}{2}$). Using $\varepsilon = r' - r > 0$, there's $N$ with $\left|\frac{a_{n+1}}{a_n}\right| < r'$, i.e. $|a_{n+1}| < r' |a_n|$, for all $n \ge N$. Chaining these together, by induction
$$|a_{N+j}| \le r'^{\,j}\, |a_N| \qquad \text{for all } j \ge 0.$$
The right side is $|a_N|$ times a geometric series with ratio $r' < 1$, which converges. So by the Comparison Test ([Cauchy Sequences §3.2](CauchySequences.md)), $\sum_{j \ge 0} |a_{N+j}|$ converges. Putting back the finitely many terms $|a_1|, \dots, |a_{N-1}|$ only shifts every partial sum by a constant, so $\sum |a_n|$ converges, and hence $\sum a_n$ converges by the Absolute Convergence Test ([Cauchy Sequences §3.3](CauchySequences.md)).

(2) Now take $\varepsilon = r - 1 > 0$: there's $N$ with $\left|\frac{a_{n+1}}{a_n}\right| > 1$ for $n \ge N$. So $|a_N| < |a_{N+1}| < |a_{N+2}| < \cdots$, and the terms can never get below $|a_N| > 0$. They don't tend to $0$, so the divergence test ([Sequences and Series §5](SequencesAndSeries.md)) says the series diverges. $\blacksquare$

**Example: $\sum \frac{n}{2^n}$ converges.** The ratio is
$$\frac{a_{n+1}}{a_n} = \frac{n+1}{2^{n+1}} \cdot \frac{2^n}{n} = \frac{n+1}{2n} \to \frac12 < 1.$$

| $n$                          | 1     | 2      | 3      | 4      | 10        |
| ---------------------------- | ----- | ------ | ------ | ------ | --------- |
| $a_n = \frac{n}{2^n}$        | 0.5   | 0.5    | 0.375  | 0.25   | 0.0098    |
| $\frac{a_{n+1}}{a_n}$        | 1     | 0.75   | 0.667  | 0.625  | 0.55      |

This is exactly why the proof needs the slack $r'$: the ratios are all **above** $\frac12$, and the very first one is $1$. But from $n = 2$ on they're all $\le 0.75$, so (taking $r' = 0.75$) the tail is beaten by a geometric series with ratio $0.75$, and the first few terms don't matter.

**When $r = 1$, the test says nothing.** For $\sum \frac1n$ the ratio is $\frac{n}{n+1} \to 1$, and for $\sum \frac{1}{n^2}$ it's $\frac{n^2}{(n+1)^2} \to 1$. Same $r$, but the first diverges and the second converges. Every $p$-series lands on $r = 1$, so for those I still need condensation (§2).

## Summary

- **Alternating Series Test:** if $(a_n)$ decreases to $0$, then $\sum (-1)^{n+1} a_n$ converges. The even and odd partial sums squeeze the limit from both sides. "Decreasing" can't be dropped: $1 - 1 + \frac12 - \frac14 + \frac13 - \frac19 + \cdots$ diverges.
- **Cauchy Condensation Test:** for decreasing $b_n \ge 0$, $\sum b_n$ converges iff $\sum 2^k b_{2^k}$ does. This gives the $p$-series: $\sum \frac{1}{n^p}$ converges iff $p > 1$.
- Condensing peels off one logarithm: $\sum \frac{1}{n \ln n}$ diverges but $\sum \frac{1}{n (\ln n)^2}$ converges, so there's no sharp boundary between convergent and divergent decay rates.
- **Ratio Test:** if $\left|\frac{a_{n+1}}{a_n}\right| \to r$, then $r < 1$ gives absolute convergence and $r > 1$ gives divergence. At $r = 1$ it says nothing (every $p$-series lands there).

Which test to reach for first:

| The terms look like                          | Try                      | Example                            |
| -------------------------------------------- | ------------------------ | ---------------------------------- |
| don't tend to $0$                            | divergence test          | $\sum \frac{n}{n + 1}$             |
| signs alternate, sizes shrink to $0$         | Alternating Series Test  | $\sum \frac{(-1)^{n+1}}{n}$        |
| positive, decreasing, powers and logs of $n$ | condensation             | $\sum \frac{1}{n \ln n}$           |
| built from $c^n$ and $n!$                    | Ratio Test               | $\sum \frac{n}{2^n}$               |
| smaller than something known                 | Comparison Test          | $\sum \frac{1}{n^2 + 1}$           |

The divergence test and the Comparison Test live in [Sequences and Series §5](SequencesAndSeries.md) and [Cauchy Sequences §3.2](CauchySequences.md).
