---
name: "Das bestimmte Integral"
index: 4
lang: de
permaid: integral-bestimmtes-integral
---

# Das bestimmte Integral

::geogebra{src="https://www.geogebra.org/calculator/hkw4pb6e"}

In den bisherigen Übungen hast du gesehen, dass für die Fläche A unter der Funktion $f(x)$ immer gilt:

$$$
{\color{red}Untersumme \ U} \leq Fläche \ A \leq {\color{lightblue}Obersumme \ O}
$$$

Bei wachsender Anzahl n der Rechtecke nähern sich Unter- und Obersumme immer mehr einander an. Daher definieren wir die Fläche A unter der Funktion $f(x)$ im Intervall $[a, b]$ als Grenzwert von Unter- und Obersumme: 

$$$
A = \lim_{n \to \infty} U = \lim_{n \to \infty} O
$$$

Diese Fläche heißt **bestimmtes Integral** von $f(x)$ im Intervall $[a, b]$, das wir so schreiben: 

$$$
\int_{a}^{b} f(x) \, dx := \lim_{n \to \infty} U = \lim_{n \to \infty} O
$$$

Unter- und Obersummen sind besondere **Produktsummen**, wie du sie schon beim [Rückhaltebecken](/oberstufe/analysis/integralrechnung/01-von-der-aenderung-zum-bestand/03-produktsummen) kennengelernt hast: Breite mal Höhe, aufsummiert. Das Integral ist also der Grenzwert von Produktsummen – egal, ob man die Höhe links, rechts oder in der Mitte abliest.

## Zur Schreibweise

Das Integralzeichen $\int$ stellt ein stilisiertes "S" dar und steht für "Summe". Das "dx" steht für die unendlich kleine Breite eines Rechtecks beim Grenzübergang. Diese Schreibweise des bestimmten Integrals soll verdeutlichen, dass es sich um den Grenzwert einer Summe handelt.
