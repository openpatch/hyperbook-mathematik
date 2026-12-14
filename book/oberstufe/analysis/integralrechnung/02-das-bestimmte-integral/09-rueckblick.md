---
name: Rückblick
index: 9
lang: de
permaid: integral-integral-rueckblick
---

# Rückblick

Unter- und Obersummen schließen die gesuchte Fläche von unten und von oben ein. Je schmaler die Rechtecke, desto enger. Der gemeinsame Grenzwert ist das bestimmte Integral. Es misst die **orientierte** Fläche: Was unter der x-Achse liegt, zählt negativ.

## Das kann ich jetzt

- [ ] Ich kann **Unter- und Obersummen** an einem Graphen beschreiben. ([2.1](/oberstufe/analysis/integralrechnung/02-das-bestimmte-integral/01-unter-und-obersumme))
- [ ] Ich kann Unter- und Obersummen für wenige Rechtecke **per Hand berechnen**. ([2.2](/oberstufe/analysis/integralrechnung/02-das-bestimmte-integral/02-unter-und-obersumme-per-hand))
- [ ] Ich kann Unter- und Obersummen mit **GeoGebra** berechnen. ([2.3](/oberstufe/analysis/integralrechnung/02-das-bestimmte-integral/03-unter-und-obersumme-mit-geogebra))
- [ ] Ich kann das **bestimmte Integral** als Grenzwert erklären und die Schreibweise $\int_a^b f(x)\,dx$ deuten. ([2.4](/oberstufe/analysis/integralrechnung/02-das-bestimmte-integral/04-das-bestimmte-integral))
- [ ] Ich kann Integrale mit der **Mittensumme** und der **Trapezsumme** annähern, auch aus Messwerten. ([2.5](/oberstufe/analysis/integralrechnung/02-das-bestimmte-integral/05-numerische-integration))
- [ ] Ich kann bestimmte Integrale mit **GeoGebra** berechnen und Flächen daraus zusammensetzen. ([2.6](/oberstufe/analysis/integralrechnung/02-das-bestimmte-integral/06-flaechenberechnung-mit-geogebra))
- [ ] Ich kann erklären, warum ein Integral **negativ** oder **null** sein kann. ([2.7](/oberstufe/analysis/integralrechnung/02-das-bestimmte-integral/07-negative-flaechen))

## Gemischte Aufgaben

:::snippet{#aufgabe}
**Aufgabe 1: Rechtecke unter der Parabel**

Gegeben ist $f(x) = x^2$ im Intervall $[0; 2]$.
:::

a) Skizziere den Graphen mit den Rechtecken der Untersumme und der Obersumme für $n = 4$ Rechtecke gleicher Breite.

b) Berechne $U_4$ und $O_4$ und gib das arithmetische Mittel als Näherungswert für die Fläche an.

c) Zeige, dass bei $n$ Rechtecken gilt: $O_n - U_n = \frac{8}{n}$. Wie viele Rechtecke braucht man mindestens, damit sich Ober- und Untersumme um weniger als 0,1 unterscheiden?

::::collapsible{title="Tipp zu c)"}

Lege die Rechtecke von $U_n$ und $O_n$ übereinander. Weil $f$ steigt, ist jedes Rechteck der Obersumme genau so hoch wie das **nächste** Rechteck der Untersumme. Was bleibt übrig, wenn du $U_n$ von $O_n$ abziehst?

::::

:::protect{password="int-2-9-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

b) Die Breite eines Rechtecks ist $\frac{2}{4} = 0{,}5$. Weil $f$ auf $[0; 2]$ steigt, bestimmt bei der Untersumme der **linke** Rand die Höhe, bei der Obersumme der **rechte**.

$$
U_4 = 0{,}5 \cdot (0 + 0{,}25 + 1 + 2{,}25) = 1{,}75
$$

$$
O_4 = 0{,}5 \cdot (0{,}25 + 1 + 2{,}25 + 4) = 3{,}75
$$

Mittelwert: $\frac{1{,}75 + 3{,}75}{2} = 2{,}75$. Der exakte Wert ist $\frac{8}{3} \approx 2{,}67$.

c) Bis auf das erste Rechteck der Untersumme (Höhe $f(0) = 0$) und das letzte Rechteck der Obersumme (Höhe $f(2) = 4$) kommen alle Rechtecke in beiden Summen vor. Es bleibt

$$
O_n - U_n = \frac{2}{n} \cdot (f(2) - f(0)) = \frac{2}{n} \cdot 4 = \frac{8}{n}.
$$

$\frac{8}{n} < 0{,}1$ gilt für $n > 80$. Man braucht also mindestens **81** Rechtecke.

:::

:::snippet{#aufgabe}
**Aufgabe 2: Integral oder Fläche?**

Gegeben ist $f(x) = x$ im Intervall $[-2; 3]$.
:::

a) Berechne $\int_{-2}^{3} x\,dx$ mithilfe von Dreiecksflächen.

b) Berechne den Flächeninhalt, den der Graph im Intervall mit der x-Achse einschließt.

c) Erkläre, warum die Ergebnisse von a) und b) verschieden sind.

d) Gib eine obere Grenze $b > 0$ an, für die $\int_{-2}^{b} x\,dx = 0$ gilt.

:::protect{password="int-2-9-2" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) Von $-2$ bis $0$ liegt ein Dreieck **unter** der Achse mit Fläche $\frac{1}{2} \cdot 2 \cdot 2 = 2$. Von $0$ bis $3$ liegt ein Dreieck **über** der Achse mit Fläche $\frac{1}{2} \cdot 3 \cdot 3 = 4{,}5$.

$$
\int_{-2}^{3} x\,dx = -2 + 4{,}5 = 2{,}5
$$

b) $A = 2 + 4{,}5 = 6{,}5$

c) Das Integral misst die **orientierte** Fläche: Flächen unter der x-Achse zählen negativ. Der Flächeninhalt ist dagegen immer positiv.

d) $b = 2$. Dann sind beide Dreiecke gleich groß und heben sich auf.

:::

## Selbsttest

:::multievent

**1. Die Funktion f ist im Intervall streng monoton steigend. Welcher Rand eines Teilintervalls bestimmt die Höhe eines Rechtecks der Untersumme?**

{r1{!der linke Rand}}
{r1{der rechte Rand}}
{r1{die Mitte}}

**2. Was passiert mit der Differenz von Ober- und Untersumme, wenn man die Anzahl der Rechtecke verdoppelt?**

{r2{!Sie wird kleiner.}}
{r2{Sie wird größer.}}
{r2{Sie bleibt gleich.}}

**3. Berechne mit einer Rechteckfläche: Das Integral der konstanten Funktion f(x) = 3 von 0 bis 4 ist** {z{12}}.

**4. Der Graph von f(x) = x³ ist punktsymmetrisch zum Ursprung. Das Integral von −1 bis 1 ist** {z{0}}.

**5. Wann ist ein bestimmtes Integral negativ?**

{r5{!wenn im Intervall mehr Fläche unter als über der x-Achse liegt}}
{r5{wenn die Funktion fällt}}
{r5{wenn die untere Grenze negativ ist}}

{H{Richtig.}}

:::
