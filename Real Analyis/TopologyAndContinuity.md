# Open Sets, Closed Sets, and Continuity

This is where analysis starts to look like geometry. "Open" and "closed" describe how a set behaves at its edges, and continuity describes functions that don't tear the line apart. These notes follow chapters 3 and 4 of Abbott.

## 1. Neighbourhoods

**Definition.** For $a \in \mathbb{R}$ and $\varepsilon > 0$, the **$\varepsilon$-neighbourhood** of $a$ is
$$V_\varepsilon(a) = \{\, x \in \mathbb{R} : |x - a| < \varepsilon \,\} = (a - \varepsilon,\ a + \varepsilon).$$

It's the set of points "within $\varepsilon$ of $a$". Notice convergence can be rephrased with it: $a_n \to a$ iff every $V_\varepsilon(a)$ contains all but finitely many terms.

## 2. Open sets

**Definition 3.2.1.** $O \subseteq \mathbb{R}$ is **open** if for every $a \in O$ there is some $\varepsilon > 0$ with $V_\varepsilon(a) \subseteq O$.

Every point of an open set has some breathing room: you can wiggle a little in any direction and stay inside.

- $(c, d)$ is open: for $a \in (c,d)$ take $\varepsilon = \min\{a - c,\ d - a\}$.
- $\mathbb{R}$ is open, and so is $\emptyset$ (there's no point to check, so it's vacuously true).
- $[0, 1)$ is **not** open: $0$ has no room on the left.

## 3. Limit points and closed sets

**Definition 3.2.4.** $x$ is a **limit point** of $A$ if every $V_\varepsilon(x)$ intersects $A$ at some point **other than $x$**.

Equivalently (Theorem 3.2.5): $x$ is a limit point of $A$ iff $x = \lim a_n$ for some sequence $(a_n)$ in $A$ with $a_n \neq x$ for all $n$.

So limit points are the points you can "sneak up on" from inside $A$. A limit point does not have to be in $A$: $0$ is a limit point of $(0, 1)$. A point of $A$ that is _not_ a limit point is an **isolated point**: e.g. every point of $\mathbb{Z}$ is isolated.

**Definition 3.2.7.** $F \subseteq \mathbb{R}$ is **closed** if it contains all its limit points.

### 3.1 Why "closed"?

Putting the two definitions together:

> **$F$ is closed iff every convergent sequence of points of $F$ has its limit in $F$** (Theorem 3.2.8).

That's where the name comes from: a closed set is **closed under the operation of taking limits**, the same way a vector space is closed under addition and scalar multiplication (doing those operations never takes you outside the space), or a group is closed under its law. You can't escape a closed set by taking limits.

- $[c, d]$ is closed: if $x_n \in [c, d]$ and $x_n \to x$, the Order Limit Theorem ([Sequences and Series §3](SequencesAndSeries.md)) gives $c \le x \le d$.
- $(0, 1)$ is not closed: $\frac1n \in (0,1)$ but $\frac1n \to 0 \notin (0,1)$.
- $\mathbb{Q}$ is not closed: rationals can converge to $\sqrt 2$. In fact every real number is a limit point of $\mathbb{Q}$ (density, see [The Real Numbers §4.3](TheRealNumbers.md)).
- The Cantor set is closed (an intersection of closed sets, see [Countability §4](Countability.md)).

### 3.2 Open and closed are not opposites

In English, "open" and "closed" are antonyms. **In maths they are not.** A set not being open does not imply it is closed.

| Set          | Open? | Closed? |
| ------------ | ----- | ------- |
| $(0, 1)$     | yes   | no      |
| $[0, 1]$     | no    | yes     |
| $[0, 1)$     | no    | no      |
| $\mathbb{Q}$ | no    | no      |
| $\mathbb{R}$ | yes   | yes     |
| $\emptyset$  | yes   | yes     |

$\mathbb{R}$ and $\emptyset$ are the only subsets of $\mathbb{R}$ that are both ("clopen"). Like a door that can be ajar, a set can be neither.

The actual relationship is through **complements**:

**Theorem 3.2.13.** A set is open if and only if its complement is closed.

The idea: "every point of $O$ has breathing room inside $O$" is the same thing as "no point of $O$ can be snuck up on from $O^c$", and the second one says exactly that $O^c$ has no limit points sitting outside it.

_Proof._ ($\Rightarrow$) Let $O$ be open, and let $x$ be a limit point of $O^c$. I want $x \in O^c$. Suppose not, so $x \in O$. Since $O$ is open there's $V_\varepsilon(x) \subseteq O$, which means $V_\varepsilon(x)$ contains **no** points of $O^c$ at all. That contradicts $x$ being a limit point of $O^c$. So $x \in O^c$, and $O^c$ contains all its limit points: it's closed.

($\Leftarrow$) Let $O^c$ be closed, and let $x \in O$. Then $x \notin O^c$, and since $O^c$ contains all its limit points, $x$ is **not** a limit point of $O^c$. So some $V_\varepsilon(x)$ contains no point of $O^c$ other than possibly $x$ itself, and $x$ isn't in $O^c$ anyway. Hence $V_\varepsilon(x) \cap O^c = \emptyset$, i.e. $V_\varepsilon(x) \subseteq O$. So $O$ is open. $\blacksquare$

Applying the theorem to $F = O^c$ gives the mirror version for free: **$F$ is closed iff $F^c$ is open** (because $(F^c)^c = F$). That's often the quickest way to check closedness:

- $[0, 1]$ is closed, since $[0,1]^c = (-\infty, 0) \cup (1, \infty)$ is a union of open intervals, hence open.
- $\mathbb{Z}$ is closed, since $\mathbb{Z}^c = \bigcup_{n \in \mathbb{Z}} (n, n+1)$ is open.
- $[0, 1)$ is not closed, since its complement $(-\infty, 0) \cup [1, \infty)$ is not open (no room around $1$).

### 3.3 Unions and intersections

- Any union of open sets is open; a **finite** intersection of open sets is open.
- Any intersection of closed sets is closed; a **finite** union of closed sets is closed.

_Proof of the open half._ **Unions:** let $x \in \bigcup_\lambda O_\lambda$. Then $x \in O_{\lambda_0}$ for some $\lambda_0$, and since $O_{\lambda_0}$ is open there's $V_\varepsilon(x) \subseteq O_{\lambda_0} \subseteq \bigcup_\lambda O_\lambda$. The breathing room $x$ had inside one set still works inside the bigger union.

**Finite intersections:** let $x \in O_1 \cap \cdots \cap O_n$. Each $O_i$ is open, so there's $\varepsilon_i > 0$ with $V_{\varepsilon_i}(x) \subseteq O_i$. Let $\varepsilon = \min\{\varepsilon_1, \dots, \varepsilon_n\}$, which is $> 0$ because it's the minimum of **finitely many** positive numbers. Then $V_\varepsilon(x) \subseteq V_{\varepsilon_i}(x) \subseteq O_i$ for every $i$, so $V_\varepsilon(x) \subseteq O_1 \cap \cdots \cap O_n$. $\blacksquare$

The closed half follows from the open half by taking complements (De Morgan): $\left(\bigcap_\lambda F_\lambda\right)^c = \bigcup_\lambda F_\lambda^c$ is a union of open sets, so it's open, so $\bigcap_\lambda F_\lambda$ is closed. Same trick for finite unions.

"Finite" matters: $\bigcap_n (-\tfrac1n, \tfrac1n) = \{0\}$ is not open, and $\bigcup_n [\tfrac1n, 1] = (0, 1]$ is not closed.

You can see exactly where the proof breaks in the first example. At $x = 0$, the biggest radius that fits inside $(-\tfrac1n, \tfrac1n)$ is $\varepsilon_n = \tfrac1n$, and with infinitely many sets I'd need a single $\varepsilon \le \tfrac1n$ for **every** $n$. The only candidate would be $\inf_n \tfrac1n = 0$, which isn't a legal radius. The breathing room shrinks to nothing.

## 4. Functional limits

**Definition 4.2.1.** Let $f : A \to \mathbb{R}$ and let $c$ be a **limit point of $A$**. Then $\lim_{x \to c} f(x) = L$ means
$$\forall\, \varepsilon > 0,\ \exists\, \delta > 0 : \quad 0 < |x - c| < \delta \text{ and } x \in A \implies |f(x) - L| < \varepsilon.$$

Two things to notice:

1. **$c$ doesn't have to be in the domain $A$.** It only has to be a limit point, so that there are points of $A$ near $c$ to look at.
2. **The value $f(c)$ is never used**, even if it exists. The condition $0 < |x - c|$ throws out $x = c$. A limit is about what $f$ does _near_ $c$, not _at_ $c$.

**Example.** $f(x) = \frac{\sin x}{x}$ on $A = \mathbb{R}\setminus\{0\}$. $0 \notin A$, but $0$ is a limit point of $A$, and $\lim_{x\to0} \frac{\sin x}{x} = 1$.

**Worked example: $\lim_{x \to 2} \frac{x^2 - 4}{x - 2} = 4$.** The $\sin$ example needs geometry to prove, so here's one where I can play the full $\varepsilon$–$\delta$ game. The function $f(x) = \frac{x^2 - 4}{x - 2}$ lives on $A = \mathbb{R} \setminus \{2\}$: plugging in $x = 2$ gives $\frac00$. But $2$ is a limit point of $A$, so asking for the limit is legal.

_Proof._ For $x \in A$, $x \neq 2$, so I'm allowed to cancel: $f(x) = \frac{(x - 2)(x + 2)}{x - 2} = x + 2$. Hence
$$|f(x) - 4| = |x + 2 - 4| = |x - 2|.$$
Given $\varepsilon > 0$, take $\delta = \varepsilon$. If $x \in A$ and $0 < |x - 2| < \delta$, then $|f(x) - 4| = |x - 2| < \varepsilon$. $\blacksquare$

Notice the cancellation is only valid **because** the definition never looks at $x = 2$. The graph of $f$ is the line $y = x + 2$ with a single point punched out at $(2, 4)$, and the limit just reads off where the hole is.

To see that $f(c)$ really is ignored, plug the hole with the "wrong" value:
$$g(x) = \begin{cases} x + 2 & x \neq 2, \\ 100 & x = 2. \end{cases}$$
The proof above never used the value at $2$, so word for word it still gives $\lim_{x \to 2} g(x) = 4$, even though $g(2) = 100$. (And $g$ is **not** continuous at $2$, since the limit and the value disagree; more on that in §5.1.)

## 5. Continuity

**Definition 4.3.1.** A function $f : A \to \mathbb{R}$ is **continuous at $c \in A$** if
$$\forall\, \varepsilon > 0,\ \exists\, \delta > 0 : \quad |x - c| < \delta \text{ and } x \in A \implies |f(x) - f(c)| < \varepsilon.$$
$f$ is continuous on $A$ if it's continuous at every point of $A$.

**Example: $f(x) = x^2$ is continuous at every $c \in \mathbb{R}$.** The game: you hand me $\varepsilon$, I have to find a $\delta$. Scratch work first. Factor
$$|x^2 - c^2| = |x - c|\,|x + c|.$$
The factor $|x - c|$ is the one I control with $\delta$. The other factor $|x + c|$ isn't small, but I only need it to be **bounded**: if I promise $\delta \le 1$, then $|x - c| < 1$ gives $|x| < |c| + 1$, so $|x + c| \le |x| + |c| < 2|c| + 1$.

_Proof._ Given $\varepsilon > 0$, let
$$\delta = \min\left\{1,\ \frac{\varepsilon}{2|c| + 1}\right\}.$$
If $|x - c| < \delta$, then $|x - c| < 1$, so $|x + c| < 2|c| + 1$ by the scratch work, and also $|x - c| < \frac{\varepsilon}{2|c| + 1}$. Multiplying,
$$|x^2 - c^2| = |x - c|\,|x + c| < \frac{\varepsilon}{2|c| + 1} \cdot (2|c| + 1) = \varepsilon. \qquad \blacksquare$$

Notice that $\delta$ depends on $c$ as well as on $\varepsilon$: the parabola gets steeper as $|c|$ grows, so further out I need a smaller window to keep $x^2$ within $\varepsilon$ of $c^2$. For instance with $\varepsilon = 1$ my recipe gives $\delta = \frac13$ at $c = 1$ but only $\delta = \frac1{201}$ at $c = 100$. Whether one $\delta$ could work for every $c$ at once is a genuinely different question (for $x^2$ on all of $\mathbb{R}$, it can't; see [Uniform Continuity §1](UniformContinuity.md)).

### 5.1 Limit vs continuity: the domain issue

One of the important differences between the two definitions:

|                       | Functional limit at $c$          | Continuity at $c$          |
| --------------------- | -------------------------------- | -------------------------- |
| Where is $c$?         | a limit point of $A$; **may be outside $A$** | **must be in $A$** |
| Compared against      | some number $L$                  | the actual value $f(c)$    |
| Is $x = c$ allowed?   | no ($0 < \lvert x - c \rvert$)   | yes (harmless, gives $0 < \varepsilon$) |

So $\frac{\sin x}{x}$ has a limit at $0$ but it makes no sense to ask if it's continuous at $0$: $0$ isn't in the domain. If you **define** $f(0) = 1$, the extended function becomes continuous at $0$.

When $c \in A$ is also a limit point of $A$, the two ideas meet:
$$f \text{ continuous at } c \iff \lim_{x \to c} f(x) = f(c).$$
"The limit exists, and it's what you expected."

**Fun edge case.** If $c$ is an **isolated** point of $A$, then _every_ function is continuous at $c$: choose $\delta$ so small that $c$ is the only point of $A$ in $V_\delta(c)$. So every function $\mathbb{Z} \to \mathbb{R}$ is continuous!

### 5.2 Sequential criterion

**Theorem 4.3.2.** $f$ is continuous at $c \in A$ iff for every sequence $(x_n)$ in $A$ with $x_n \to c$, we have $f(x_n) \to f(c)$.

This is the most useful way to show something is **not** continuous: find one sequence $x_n \to c$ where $f(x_n) \not\to f(c)$.

**Example.** Dirichlet's function $g(x) = 1$ if $x \in \mathbb{Q}$, $0$ if $x \notin \mathbb{Q}$, is continuous **nowhere**. At a rational $c$, take irrationals $x_n \to c$ (they're dense): $g(x_n) = 0 \not\to 1 = g(c)$. At an irrational $c$, take rationals $x_n \to c$.

**Counterexample to intuition: continuous at exactly one point.** It's tempting to think of continuity as a property of a whole stretch of the graph ("you can draw it without lifting your pen"). But the definition is **pointwise**, and here's a function that is continuous at $0$ and nowhere else:
$$h(x) = x\,g(x) = \begin{cases} x & x \in \mathbb{Q}, \\ 0 & x \notin \mathbb{Q}. \end{cases}$$
The graph is two "dotted" lines, $y = x$ over the rationals and $y = 0$ over the irrationals, and they cross only at the origin.

_Continuous at $0$._ Here $h(0) = 0$, and in both cases $|h(x)| \le |x|$. So given $\varepsilon > 0$, take $\delta = \varepsilon$: if $|x - 0| < \delta$ then $|h(x) - h(0)| \le |x| < \varepsilon$. The two dotted lines are squeezed together near $0$, so $h$ has nowhere to jump.

_Not continuous at $c \neq 0$._ By density pick rationals $x_n \to c$ and irrationals $y_n \to c$. Then $h(x_n) = x_n \to c$ while $h(y_n) = 0 \to 0$. Since $c \neq 0$, these two limits are different, so they can't **both** equal $h(c)$, and whichever sequence misses breaks the sequential criterion. $\blacksquare$

So "continuous at $c$" really is about the single point $c$: it says nothing at all about any neighbouring point.

Continuity also plays nicely with arithmetic, just like the ALT: sums, products, quotients (where defined) and compositions of continuous functions are continuous.

## Summary

- Open: every point has a neighbourhood inside. Closed: contains all its limit points, i.e. closed under taking limits.
- Open and closed are not antonyms: $[0,1)$ is neither, $\mathbb{R}$ is both. Open $\iff$ complement closed.
- Functional limit at $c$: $c$ is a limit point, possibly outside the domain, and $f(c)$ is ignored.
- Continuity at $c$: $c$ must be in the domain, and the limit must equal $f(c)$.
- Sequential criterion: continuous iff $x_n \to c \Rightarrow f(x_n) \to f(c)$.
