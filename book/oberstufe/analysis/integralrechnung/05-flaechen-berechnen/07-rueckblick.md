---
name: Rückblick
index: 7
lang: de
permaid: integral-flaechen-rueckblick
---

# Rückblick

Das Integral zählt Flächen unter der x-Achse negativ. Für einen Flächeninhalt teilst du deshalb an den Nullstellen – oder bei zwei Graphen an den Schnittstellen – auf und addierst die Beträge.

:::snippet{#satz}

**Fläche zwischen Graph und x-Achse im Intervall $[a; b]$**

1. Nullstellen von $f$ im Intervall bestimmen.
2. Integrale zwischen $a$, den Nullstellen und $b$ berechnen.
3. Beträge addieren.

**Fläche zwischen zwei Graphen**

1. Schnittstellen bestimmen: $f(x) = g(x)$.
2. Integrale von $f(x) - g(x)$ zwischen den Schnittstellen berechnen.
3. Beträge addieren.

:::

## Das kann ich jetzt

- [ ] Ich kann die Fläche zwischen einem Graphen und der **x-Achse** berechnen, auch wenn der Graph die Achse schneidet. ([5.1](/oberstufe/analysis/integralrechnung/05-flaechen-berechnen/01-flaeche-zwischen-graph-und-x-achse), [5.2](/oberstufe/analysis/integralrechnung/05-flaechen-berechnen/02-uebungen-graph-und-x-achse))
- [ ] Ich kann solche Flächen in **Sachaufgaben** nutzen. ([5.3](/oberstufe/analysis/integralrechnung/05-flaechen-berechnen/03-sachkontext-graph-und-x-achse))
- [ ] Ich kann die Fläche zwischen **zwei Graphen** berechnen. ([5.4](/oberstufe/analysis/integralrechnung/05-flaechen-berechnen/04-flaeche-zwischen-zwei-graphen), [5.5](/oberstufe/analysis/integralrechnung/05-flaechen-berechnen/05-uebungen-zwei-graphen))
- [ ] Ich kann Flächen zwischen zwei Graphen in **Sachkontexten** modellieren. ([5.6](/oberstufe/analysis/integralrechnung/05-flaechen-berechnen/06-sachkontext-zwei-graphen))

## Gemischte Aufgaben

:::snippet{#aufgabe}
**Aufgabe 1: Integral null, Fläche nicht**

Gegeben ist $f(x) = x^3 - 4x$.
:::

a) Bestimme die Nullstellen von $f$ und skizziere den Graphen.

b) Berechne $\int_{-2}^{2} f(x)\,dx$.

c) Berechne den Flächeninhalt, den der Graph mit der x-Achse einschließt.

d) Erkläre den Unterschied zwischen b) und c) mit der Symmetrie des Graphen.

:::protect{password="int-5-7-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) $x^3 - 4x = x(x^2 - 4) = 0$ ergibt $x_1 = -2$, $x_2 = 0$, $x_3 = 2$.

b) Mit $F(x) = \frac{1}{4}x^4 - 2x^2$: $F(2) - F(-2) = (4 - 8) - (4 - 8) = 0$.

c) $\int_{-2}^{0} f(x)\,dx = F(0) - F(-2) = 0 - (-4) = 4$ und $\int_{0}^{2} f(x)\,dx = F(2) - F(0) = -4$.

$$
A = |4| + |-4| = 8
$$

d) Der Graph ist punktsymmetrisch zum Ursprung. Die Fläche links über der Achse ist genau so groß wie die Fläche rechts unter der Achse. Im Integral heben sie sich auf, im Flächeninhalt werden sie addiert.

:::

:::snippet{#aufgabe}
**Aufgabe 2: Parabel und Gerade**

Berechne den Inhalt der Fläche, die von den Graphen von $f(x) = x^2$ und $g(x) = x + 2$ eingeschlossen wird.
:::

::::collapsible{title="Tipp"}

Die Fläche liegt zwischen den beiden Schnittstellen. Welcher Graph liegt dort oben? Setze zum Beispiel $x = 0$ ein.

::::

:::protect{password="int-5-7-2" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Schnittstellen: $x^2 = x + 2 \iff x^2 - x - 2 = 0 \iff x_1 = -1, \; x_2 = 2$.

Zwischen den Schnittstellen liegt die Gerade oben, zum Beispiel ist $g(0) = 2 > 0 = f(0)$.

$$
A = \int_{-1}^{2} (x + 2 - x^2)\,dx = \left[\frac{1}{2}x^2 + 2x - \frac{1}{3}x^3\right]_{-1}^{2} = \frac{10}{3} - \left(-\frac{7}{6}\right) = \frac{27}{6} = 4{,}5
$$

:::

:::snippet{#aufgabe}
**Aufgabe 3: Fehler finden**

Tom soll den Inhalt der Fläche berechnen, die der Graph von $f(x) = x^2 - 1$ im Intervall $[0; 2]$ mit der x-Achse einschließt. Er rechnet:

$$
A = \int_0^2 (x^2 - 1)\,dx = \left[\frac{1}{3}x^3 - x\right]_0^2 = \frac{8}{3} - 2 = \frac{2}{3}
$$

Beschreibe seinen Fehler und rechne richtig.
:::

:::protect{password="int-5-7-3" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Tom hat nicht geprüft, ob $f$ im Intervall eine Nullstelle hat. Bei $x = 1$ wechselt der Graph von unterhalb nach oberhalb der x-Achse. Mit $F(x) = \frac{1}{3}x^3 - x$:

$$
\int_0^1 f(x)\,dx = -\frac{2}{3} \qquad \int_1^2 f(x)\,dx = \frac{2}{3} - \left(-\frac{2}{3}\right) = \frac{4}{3}
$$

$$
A = \left|-\frac{2}{3}\right| + \frac{4}{3} = 2
$$

:::

## Selbsttest

:::multievent

**1. Was ist der erste Schritt, wenn du die Fläche zwischen einem Graphen und der x-Achse berechnest?**

{r1{!die Nullstellen im Intervall bestimmen}}
{r1{eine Stammfunktion bilden}}
{r1{den Hochpunkt bestimmen}}

**2. Zwischen zwei Schnittstellen liegt der Graph von f über dem Graphen von g. Welches Integral liefert die Fläche?**

{r2{!das Integral von f(x) − g(x)}}
{r2{das Integral von f(x) + g(x)}}
{r2{das Integral von f(x) · g(x)}}

**3. Das Integral von x im Intervall von −1 bis 1 ist 0. Wie groß ist der Flächeninhalt zwischen Graph und x-Achse?** {z{1}}

**4. Wie groß ist die Fläche zwischen den Graphen von f(x) = x und g(x) = x² ?**

{r4{!1/6}}
{r4{1/2}}
{r4{1/3}}

{H{Richtig.}}

:::
