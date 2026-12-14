---
name: "Bestandsfunktion"
index: 1
lang: de
permaid: integral-bestandsfunktion-definition
---

# Bestandsfunktion

:::snippet{#definition}

Eine **Bestandsfunktion** $F$ gibt den Bestand einer Größe zu jedem Zeitpunkt $t$ an. Ihre Ableitung $F' = f$ ist die **Änderungsrate** des Bestands.

:::

Eine Bestandsfunktion ist also eine Stammfunktion der Änderungsrate. Von allen Stammfunktionen $F(t) + c$ passt aber nur eine: die, die zu einem bekannten Bestand passt.

:::snippet{#satz}

Die Bestandsfunktion zu einer Änderungsrate $f$ bestimmt man in zwei Schritten:

1. Alle Stammfunktionen $F(t) + c$ von $f$ bestimmen.
2. Die Konstante $c$ mit einem bekannten Bestand, zum Beispiel dem Anfangsbestand, bestimmen.

:::

:::snippet{#beispiel}

Gegeben sind die Änderungsrate $f(t) = 4t^3 - t$ und der Bestand $F(2) = 10$.

**1. Stammfunktionen bestimmen**

$$
F(t) = t^4 - \frac{1}{2}t^2 + c
$$

**2. Konstante bestimmen**

$$
\begin{align*}
F(2) = 2^4 - \frac{1}{2} \cdot 2^2 + c &= 10 \\
16 - 2 + c &= 10 \\
c &= -4
\end{align*}
$$

Die Bestandsfunktion ist $F(t) = t^4 - \frac{1}{2}t^2 - 4$. So gibt zum Beispiel $F(10)$ den Bestand zum Zeitpunkt $t = 10$ an.

:::

## Weg, Geschwindigkeit, Beschleunigung

Besonders häufig kommen Bestandsfunktionen bei Bewegungen vor:

| Änderungsrate | Bestand |
| --- | --- |
| Beschleunigung $a(t)$ in $\frac{\text{m}}{\text{s}^2}$ | Geschwindigkeit $v(t)$ in $\frac{\text{m}}{\text{s}}$ |
| Geschwindigkeit $v(t)$ in $\frac{\text{m}}{\text{s}}$ | Weg $s(t)$ in m |

Vom Bestand zur Änderungsrate kommst du durch **Ableiten**, von der Änderungsrate zum Bestand durch **Integrieren**.
