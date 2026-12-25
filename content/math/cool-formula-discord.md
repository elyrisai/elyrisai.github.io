+++
title = "got a cool formula from discord"
date = 2026-10-13T10:00:00+05:30
tags = ["algebra", "polynomials"]
summary = "some nerd on discord dropped this identity for x^n + 1/x^n."
+++

![identity for x^n + 1/x^n in terms of k = x + 1/x](/xnmath.png)

some nerd on discord dropped this and i thought it was cool. so i bookmark'ed it.

-

"this is an explicit formula, found from orthogonal polynomials, or a set of equations known as Chebyshev polynomials of the first kind, it links to trig and eulers formula"

-
basically set $k = x + 1/x$. then you can write $x^n + 1/x^n$ using only $k$:

$$
x^n + \frac{1}{x^n}
= \sum_{m=0}^{\lfloor n/2 \rfloor}
(-1)^m \frac{n}{n-m} \binom{n-m}{m} k^{\,n-2m}
$$

the red part is just the binomial coefficient expanded:

$$
\binom{n-m}{m} = \frac{(n-m)!}{m!\,(n-2m)!}
$$

so like for $n=2$:

$$
x^2 + \frac{1}{x^2} = k^2 - 2
$$

and $n=3$:

$$
x^3 + \frac{1}{x^3} = k^3 - 3k
$$

pretty neat.
