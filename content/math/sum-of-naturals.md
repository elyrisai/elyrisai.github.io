+++
title = "sum of the first n natural numbers"
date = 2026-12-13T10:00:00+05:30
tags = ["algebra", "induction"]
summary = "a quick proof that 1 + 2 + ... + n = n(n + 1) / 2."
+++

We want to show:

$$
\sum_{k=1}^{n} k = \frac{n(n+1)}{2}
$$

Pair the first and last terms, the second and second-last, and so on:

$$
(1 + n) + (2 + n - 1) + \cdots
$$

Each pair sums to $n + 1$. There are $n/2$ such pairs, so the total is:

$$
\frac{n(n+1)}{2}
$$

For odd $n$ the middle term $n/2$ is not a pair, so the pairing argument is easiest stated with induction. The formula holds for $n = 1$, and adding $n+1$ to the sum for $n$ gives:

$$
\frac{n(n+1)}{2} + (n+1) = \frac{(n+1)(n+2)}{2}
$$

which completes the induction.
