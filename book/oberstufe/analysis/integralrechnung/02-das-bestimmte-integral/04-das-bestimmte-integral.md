---
name: "Das bestimmte Integral"
index: 4
lang: de
permaid: integral-bestimmtes-integral
---

# Das bestimmte Integral

::geogebra{src="https://www.geogebra.org/calculator/hkw4pb6e"}

In den bisherigen Übungen hast du gesehen, dass für die Fläche $A$ unter dem Graphen von $f$ immer gilt:

$$
{\color{red}\text{Untersumme } U} \leq \text{Fläche } A \leq {\color{blue}\text{Obersumme } O}
$$

Bei wachsender Anzahl $n$ der Rechtecke nähern sich Unter- und Obersumme immer mehr einander an.

:::snippet{#definition}

Nähern sich Untersumme $U_n$ und Obersumme $O_n$ für $n \to \infty$ demselben Grenzwert, so heißt dieser Grenzwert **bestimmtes Integral** von $f$ über dem Intervall $[a; b]$:

$$
\int_{a}^{b} f(x) \, dx = \lim_{n \to \infty} U_n = \lim_{n \to \infty} O_n
$$

Liegt der Graph von $f$ oberhalb der x-Achse, ist das Integral der Flächeninhalt unter dem Graphen.

:::

Unter- und Obersummen sind besondere **Produktsummen**, wie du sie schon beim [Rückhaltebecken](/oberstufe/analysis/integralrechnung/01-von-der-aenderung-zum-bestand/03-produktsummen) kennengelernt hast: Breite mal Höhe, aufsummiert. Das Integral ist also der Grenzwert von Produktsummen – egal, ob man die Höhe links, rechts oder in der Mitte abliest.

## Zur Schreibweise

Das Integralzeichen $\int$ stellt ein stilisiertes „S“ dar und steht für „Summe“. Das „dx“ steht für die unendlich kleine Breite eines Rechtecks beim Grenzübergang. Diese Schreibweise des bestimmten Integrals soll verdeutlichen, dass es sich um den Grenzwert einer Summe handelt.
