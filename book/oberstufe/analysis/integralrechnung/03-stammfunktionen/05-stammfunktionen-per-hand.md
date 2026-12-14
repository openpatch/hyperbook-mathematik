---
name: "Stammfunktionen per Hand bestimmen"
index: 5
lang: de
permaid: integral-stammfunktion-hand
---

# Stammfunktionen per Hand bestimmen

Das Integrieren ist die Umkehrung des Ableitens: Man sucht eine Stammfunktion $F$, deren Ableitung $F'(x) = f(x)$ ist. Für die Menge aller Stammfunktionen schreibt man auch $\int f(x) \, dx$.

## Potenzfunktionen

:::snippet{#satz}

**Potenzregel:** Für $n \neq -1$ ist

$$
F(x) = \frac{1}{n+1} x^{n+1}
$$

eine Stammfunktion von $f(x) = x^n$. Alle Stammfunktionen erhält man, indem man eine Konstante $c$ addiert.

:::

:::snippet{#beispiel}

$f(x) = x^3 \quad \Rightarrow \quad F(x) = \frac{1}{4}x^4 + c$

Probe: $F'(x) = \frac{1}{4} \cdot 4x^3 = x^3$

:::

### Übung 1

:::snippet{#aufgabe}

Bestimme alle Stammfunktionen in deinem Heft. Mache jeweils die Probe $F'(x) = f(x)$.

:::

a) $f(x) = x^2$

b) $f(x) = x^4$

c) $f(x) = x$

d) $f(x) = 1$

:::protect{password="int-3-5-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) $F(x) = \frac{1}{3}x^3 + c$

b) $F(x) = \frac{1}{5}x^5 + c$

c) $F(x) = \frac{1}{2}x^2 + c$

d) $F(x) = x + c$, denn $1 = x^0$.

:::

## Faktor- und Summenregel

:::snippet{#satz}

**Faktorregel:** Ist $F$ eine Stammfunktion von $f$, so ist $k \cdot F$ eine Stammfunktion von $k \cdot f$.

**Summenregel:** Ist $F$ eine Stammfunktion von $f$ und $G$ eine Stammfunktion von $g$, so ist $F + G$ eine Stammfunktion von $f + g$.

:::

:::snippet{#beispiel}

Faktorregel: $f(x) = 3x^2 \quad \Rightarrow \quad F(x) = 3 \cdot \frac{1}{3}x^3 + c = x^3 + c$

Summenregel: $f(x) = x^2 + 2x \quad \Rightarrow \quad F(x) = \frac{1}{3}x^3 + x^2 + c$

:::

### Übung 2

:::snippet{#aufgabe}

Bestimme jeweils eine Stammfunktion in deinem Heft. Mache die Probe $F'(x) = f(x)$.

:::

a) $f(x) = 4x^3$

b) $f(x) = 6x^2 - 2x + 1$

c) $f(x) = \frac{1}{2}x - 3$

d) $f(x) = x^3 + 5x^2$

:::protect{password="int-3-5-2" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) $F(x) = x^4$

b) $F(x) = 2x^3 - x^2 + x$

c) $F(x) = \frac{1}{4}x^2 - 3x$

d) $F(x) = \frac{1}{4}x^4 + \frac{5}{3}x^3$

Zu jeder Lösung kann man noch eine beliebige Konstante $c$ addieren.

:::
