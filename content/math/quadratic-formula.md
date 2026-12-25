+++
title = "where the quadratic formula comes from"
date = 2026-12-17T10:00:00+05:30
tags = ["algebra", "proof"]
summary = "completing the square turns ax² + bx + c = 0 into the quadratic formula."
+++

Start with a general quadratic equation:

$$
ax^2 + bx + c = 0, \qquad a \ne 0
$$

Divide through by $a$:

$$
x^2 + \frac{b}{a}x + \frac{c}{a} = 0
$$

## complete the square

Add and subtract $\left(\frac{b}{2a}\right)^2$:

$$
\left(x + \frac{b}{2a}\right)^2 - \frac{b^2}{4a^2} + \frac{c}{a} = 0
$$

Move the constants to the right:

$$
\left(x + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}
$$

## solve for x

Taking square roots gives:

$$
x + \frac{b}{2a} = \pm \frac{\sqrt{b^2 - 4ac}}{2a}
$$

So:

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

The discriminant $\Delta = b^2 - 4ac$ tells us how many real roots exist: two if $\Delta > 0$, one if $\Delta = 0$, and none if $\Delta < 0$.
