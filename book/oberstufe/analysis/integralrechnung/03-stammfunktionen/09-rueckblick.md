---
name: Rückblick
index: 9
lang: de
permaid: integral-stammfunktion-rueckblick
---

# Rückblick

Mit einer Stammfunktion wird aus dem mühsamen Grenzwert eine kurze Rechnung: $\int_a^b f(x)\,dx = F(b) - F(a)$. Eine Stammfunktion findest du, indem du das Ableiten umkehrst – und prüfst sie, indem du wieder ableitest.

:::snippet{#satz}

| Regel | Funktion $f(x)$ | Stammfunktion $F(x)$ |
| --- | --- | --- |
| Potenzregel | $x^n$ | $\frac{1}{n+1}x^{n+1}$ |
| Faktorregel | $a \cdot g(x)$ | $a \cdot G(x)$ |
| Summenregel | $g(x) + h(x)$ | $G(x) + H(x)$ |
| Konstante | $c$ | $c \cdot x$ |

Zu jeder Stammfunktion darf man eine Konstante addieren. Beim bestimmten Integral fällt sie weg.

:::

## Das kann ich jetzt

- [ ] Ich kann die **Flächeninhaltsfunktion** einer Funktion deuten. ([3.1](/oberstufe/analysis/integralrechnung/03-stammfunktionen/01-flaecheninhaltsfunktion))
- [ ] Ich kann zu einer gegebenen Randfunktion die **Integralfunktion** skizzieren. ([3.2](/oberstufe/analysis/integralrechnung/03-stammfunktionen/02-integralfunktion))
- [ ] Ich kann den **Hauptsatz** formulieren und anschaulich begründen, warum $I_a'(x) = f(x)$ gilt. ([3.3](/oberstufe/analysis/integralrechnung/03-stammfunktionen/03-hauptsatz))
- [ ] Ich kann erklären, was eine **Stammfunktion** ist und warum es unendlich viele gibt. ([3.4](/oberstufe/analysis/integralrechnung/03-stammfunktionen/04-stammfunktion))
- [ ] Ich kann Stammfunktionen ganzrationaler Funktionen **per Hand** bestimmen. ([3.5](/oberstufe/analysis/integralrechnung/03-stammfunktionen/05-stammfunktionen-per-hand))
- [ ] Ich kann Stammfunktionen mit **GeoGebra** bestimmen und durch Ableiten prüfen. ([3.6](/oberstufe/analysis/integralrechnung/03-stammfunktionen/06-stammfunktionen-mit-geogebra))
- [ ] Ich kann bestimmte Integrale mit $F(b) - F(a)$ **berechnen**. ([3.7](/oberstufe/analysis/integralrechnung/03-stammfunktionen/07-integrale-mit-stammfunktionen))
- [ ] Ich kann die **Eigenschaften des Integrals** und Symmetrien zum Rechnen nutzen. ([3.8](/oberstufe/analysis/integralrechnung/03-stammfunktionen/08-eigenschaften-des-integrals))

## Gemischte Aufgaben

:::snippet{#aufgabe}
**Aufgabe 1: Stammfunktionen bestimmen**

Bestimme jeweils eine Stammfunktion und mache die Probe durch Ableiten.
:::

a) $f(x) = 6x^2 - 4x + 1$

b) $f(x) = \frac{1}{2}x^3$

c) $f(x) = (x + 1)^2$

d) $f(x) = 5$

::::collapsible{title="Tipp zu c)"}

Für ein Produkt oder eine Klammer gibt es keine einfache Regel. Multipliziere zuerst aus.

::::

:::protect{password="int-3-9-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) $F(x) = 2x^3 - 2x^2 + x$, Probe: $F'(x) = 6x^2 - 4x + 1$

b) $F(x) = \frac{1}{8}x^4$, Probe: $F'(x) = \frac{4}{8}x^3 = \frac{1}{2}x^3$

c) $(x + 1)^2 = x^2 + 2x + 1$, also $F(x) = \frac{1}{3}x^3 + x^2 + x$, Probe: $F'(x) = x^2 + 2x + 1$

d) $F(x) = 5x$, Probe: $F'(x) = 5$

Zu jeder Lösung darf eine Konstante $c$ addiert werden.

:::

:::snippet{#aufgabe}
**Aufgabe 2: Integrale berechnen**

Berechne ohne GeoGebra.
:::

a) $\int_0^2 3x^2\,dx$

b) $\int_1^3 (2x - 1)\,dx$

c) $\int_{-1}^{2} (x^3 - x)\,dx$

:::protect{password="int-3-9-2" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) $\left[x^3\right]_0^2 = 8 - 0 = 8$

b) $\left[x^2 - x\right]_1^3 = (9 - 3) - (1 - 1) = 6$

c) $\left[\frac{1}{4}x^4 - \frac{1}{2}x^2\right]_{-1}^{2} = (4 - 2) - \left(\frac{1}{4} - \frac{1}{2}\right) = 2 + \frac{1}{4} = 2{,}25$

:::

:::snippet{#aufgabe}
**Aufgabe 3: Fehler finden**

Lena rechnet:

$$
\int_1^3 x^2\,dx = \left[2x\right]_1^3 = 6 - 2 = 4
$$

Beschreibe ihren Fehler und rechne richtig.
:::

:::protect{password="int-3-9-3" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Lena hat **abgeleitet** statt eine Stammfunktion zu bilden. Gesucht ist eine Funktion, deren Ableitung $x^2$ ist.

$$
\int_1^3 x^2\,dx = \left[\frac{1}{3}x^3\right]_1^3 = 9 - \frac{1}{3} = \frac{26}{3} \approx 8{,}67
$$

Ein schneller Test hätte geholfen: Die Ableitung von $2x$ ist $2$, nicht $x^2$.

:::

## Selbsttest

:::multievent

**1. Welche Funktion ist eine Stammfunktion von f(x) = x⁴?**

{r1{!F(x) = x⁵/5}}
{r1{F(x) = 4x³}}
{r1{F(x) = x⁵}}

**2. Wie viele Stammfunktionen hat eine Funktion f?**

{r2{!unendlich viele}}
{r2{genau eine}}
{r2{genau zwei}}

**3. F(x) = x² + 7 ist eine Stammfunktion von**

{r3{!f(x) = 2x}}
{r3{f(x) = x³/3 + 7x}}
{r3{f(x) = 2x + 7}}

**4. Das Integral von 2x im Intervall von 0 bis 3 ist** {z{9}}.

**5. Das Integral von 4x³ im Intervall von 1 bis 2 ist** {z{15}}.

{H{Richtig.}}

:::
