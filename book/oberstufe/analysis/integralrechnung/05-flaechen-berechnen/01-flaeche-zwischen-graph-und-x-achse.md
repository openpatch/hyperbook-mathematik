---
name: "Fläche zwischen Graph und x-Achse"
index: 1
lang: de
permaid: integral-flaeche-x-achse
---

# Fläche zwischen Graph und x-Achse

Das Integral zählt Flächen unterhalb der x-Achse negativ. Für den **Flächeninhalt** muss man deshalb an den Nullstellen aufteilen.

:::snippet{#satz}

Den Flächeninhalt zwischen dem Graphen von $f$ und der x-Achse über dem Intervall $[a; b]$ berechnet man so:

1. Nullstellen von $f$ im Intervall $[a; b]$ bestimmen.
2. Die Integrale zwischen $a$, den Nullstellen und $b$ berechnen.
3. Die **Beträge** dieser Integrale addieren.

:::

:::snippet{#beispiel}

Gesucht ist der Flächeninhalt zwischen dem Graphen von $f(x) = x^2 - 1$ und der x-Achse über $[0; 2]$.

1. Nullstellen: $x^2 - 1 = 0 \Rightarrow x = \pm 1$. Im Intervall liegt nur $x = 1$.
2. Mit $F(x) = \frac{1}{3}x^3 - x$ gilt $\int_0^1 f(x)\,dx = -\frac{2}{3}$ und $\int_1^2 f(x)\,dx = \frac{2}{3} - \left(-\frac{2}{3}\right) = \frac{4}{3}$.
3. $A = \left|-\frac{2}{3}\right| + \frac{4}{3} = 2$

Ohne Aufteilen hätte man $\int_0^2 f(x)\,dx = \frac{2}{3}$ erhalten. Das ist **nicht** der Flächeninhalt.

:::

::youtube[Fläche zwischen Graph und x-Achse]{#tWgejCz2iEE}
