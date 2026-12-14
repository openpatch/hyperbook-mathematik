---
name: "Integrale mit Stammfunktionen berechnen"
index: 7
lang: de
permaid: integral-stammfunktion-integrale
---

# Integrale mit Stammfunktionen berechnen

Auf dieser Seite berechnest du noch einmal Flächen aus der Übung [Integrale mit GeoGebra berechnen](/oberstufe/analysis/integralrechnung/02-das-bestimmte-integral/06-flaechenberechnung-mit-geogebra). Diesmal verwendest du dazu Stammfunktionen und die Formel

$$
\int_a^b f(x) \, dx = F(b) - F(a).
$$

## Musterbeispiel

:::snippet{#beispiel}

Gesucht ist die farbig markierte Fläche unter dem Graphen von $f(x)=-x^2+5$ über dem Intervall $[-2; 2]$.

![Fläche unter dem Graphen von f über dem Intervall von −2 bis 2](/assets/oberstufe/analysis/integralrechnung/stammfun_bsp00.gif)

Eine Stammfunktion ist $F(x) = -\frac{1}{3}x^3 + 5x$. Damit gilt:

$$
\begin{align*}
\int_{-2}^{2} f(x) \, dx &= F(2) - F(-2) \\
&= \left(-\frac{8}{3} + 10\right) - \left(\frac{8}{3} - 10\right) \\
&= -\frac{16}{3} + 20 = \frac{44}{3} \approx 14{,}67
\end{align*}
$$

:::

## Übung

:::snippet{#aufgabe}

Berechne die farbig gekennzeichneten Flächen mithilfe von Stammfunktionen. Bestimme zuerst eine Stammfunktion und prüfe sie durch Ableiten. Überlege dann, welche Integrale du brauchst. Eventuell musst du Flächen addieren oder voneinander subtrahieren. Schreibe alle Ergebnisse mit einer Skizze in dein Heft.

:::

a) $f(x) = 3 - x^2$

![Fläche unter dem Graphen von f über dem Intervall von −1 bis 1](/assets/oberstufe/analysis/integralrechnung/FlaecheC.png)

b) $f(x) = 0{,}5x^2$

![Fläche zwischen der Geraden y = 8 und dem Graphen von f über dem Intervall von −4 bis 4](/assets/oberstufe/analysis/integralrechnung/FlaecheB.png)

c) $f(x) = (x-5)^2 - 4$

![Flächen unter dem Graphen von f über den Intervallen von 0 bis 3 und von 7 bis 10](/assets/oberstufe/analysis/integralrechnung/FlaecheD.png)

d) $f(x) = (x-5)^2 - 4$

![Fläche zwischen der Geraden y = 21, dem Graphen von f und der x-Achse über dem Intervall von 0 bis 10](/assets/oberstufe/analysis/integralrechnung/FlaecheE.png)

:::collapsible{title="Tipp zu b) und d)" id="int-3-7-tipp"}

Berechne zuerst die Fläche des Rechtecks und ziehe davon die Fläche unter dem Graphen ab.

:::

:::protect{password="int-3-7-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) $F(x) = 3x - \frac{1}{3}x^3$, $\quad \int_{-1}^{1} (3 - x^2) \, dx = \frac{8}{3} - \left(-\frac{8}{3}\right) = \frac{16}{3} \approx 5{,}33$

b) Rechteck $8 \cdot 8 = 64$, $\quad \int_{-4}^{4} 0{,}5x^2 \, dx = \left[\frac{1}{6}x^3\right]_{-4}^{4} = \frac{64}{3}$, $\quad A = 64 - \frac{64}{3} = \frac{128}{3} \approx 42{,}67$

c) $F(x) = \frac{1}{3}(x-5)^3 - 4x$, $\quad \int_0^3 f(x) \, dx = 27$ und $\int_7^{10} f(x) \, dx = 27$, $\quad A = 54$

d) Rechteck $10 \cdot 21 = 210$, davon die beiden Flächen aus c) abziehen: $A = 210 - 54 = 156$

:::
