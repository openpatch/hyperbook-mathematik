---
name: Rückblick
index: 4
lang: de
permaid: integral-bestandsfunktion-rueckblick
---

# Rückblick

Eine Bestandsfunktion entsteht in zwei Schritten: Stammfunktion der Änderungsrate bilden, dann die Konstante aus einem bekannten Bestand bestimmen. Umgekehrt ist die Änderungsrate die Ableitung der Bestandsfunktion. So hängen Weg, Geschwindigkeit und Beschleunigung zusammen:

:::snippet{#satz}

$$
\text{Beschleunigung } a(t) \;\xrightarrow{\;\int\;}\; \text{Geschwindigkeit } v(t) \;\xrightarrow{\;\int\;}\; \text{Weg } s(t)
$$

In die andere Richtung leitet man ab: $s'(t) = v(t)$ und $v'(t) = a(t)$.

:::

## Das kann ich jetzt

- [ ] Ich kann erklären, was eine **Bestandsfunktion** ist und wie sie mit der Änderungsrate zusammenhängt. ([4.1](/oberstufe/analysis/integralrechnung/04-bestandsfunktionen/01-bestandsfunktion))
- [ ] Ich kann die **Integrationskonstante** aus einem bekannten Bestand bestimmen. ([4.1](/oberstufe/analysis/integralrechnung/04-bestandsfunktionen/01-bestandsfunktion))
- [ ] Ich kann Bestandsfunktionen in **Sachkontexten** aufstellen. ([4.2](/oberstufe/analysis/integralrechnung/04-bestandsfunktionen/02-bestandsfunktionen-aufstellen))
- [ ] Ich kann mit Bestandsfunktionen **Sachfragen** beantworten, etwa nach Zeitpunkten, Höchstwerten oder Gesamtmengen. ([4.3](/oberstufe/analysis/integralrechnung/04-bestandsfunktionen/03-bestandsfunktionen-nutzen))

## Gemischte Aufgaben

:::snippet{#aufgabe}
**Aufgabe 1: Regenrückhaltebecken**

In ein Regenrückhaltebecken fließt Wasser mit der Zuflussrate $f(t) = -0{,}5t^2 + 4t$ ($t$ in Stunden, $f(t)$ in $\frac{\text{m}^3}{\text{h}}$, $0 \le t \le 8$). Zu Beginn sind 10 m³ Wasser im Becken.
:::

a) Stelle die Bestandsfunktion $F$ auf, die die Wassermenge im Becken angibt.

b) Berechne die Wassermenge nach 6 Stunden.

c) Bestimme, wann am meisten Wasser pro Stunde zufließt, und gib diese Zuflussrate an.

d) Berechne, wie viel Wasser in den 8 Stunden insgesamt zufließt.

::::collapsible{title="Tipp zu c)"}

Gefragt ist nach dem Maximum der **Zuflussrate** $f$, nicht nach dem Maximum des Bestands. Leite $f$ ab.

::::

:::protect{password="int-4-4-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) Stammfunktion: $F(t) = -\frac{1}{6}t^3 + 2t^2 + c$. Aus $F(0) = 10$ folgt $c = 10$:

$$
F(t) = -\frac{1}{6}t^3 + 2t^2 + 10
$$

b) $F(6) = -36 + 72 + 10 = 46$. Nach 6 Stunden sind 46 m³ Wasser im Becken.

c) $f'(t) = -t + 4 = 0$ ergibt $t = 4$. Da $f''(t) = -1 < 0$, liegt ein Maximum vor: $f(4) = -8 + 16 = 8$. Nach 4 Stunden fließt am meisten Wasser zu, nämlich 8 m³ pro Stunde.

d) $F(8) - F(0) = \left(-\frac{512}{6} + 128 + 10\right) - 10 \approx 42{,}67$. Insgesamt fließen etwa 42,67 m³ zu.

:::

:::snippet{#aufgabe}
**Aufgabe 2: Senkrechter Wurf**

Ein Ball wird aus 2 m Höhe senkrecht nach oben geworfen. Seine Geschwindigkeit ist $v(t) = 15 - 10t$ ($t$ in s, $v$ in $\frac{\text{m}}{\text{s}}$). Positive Werte bedeuten, dass der Ball steigt.
:::

a) Stelle die Funktion $h$ auf, die die Höhe des Balls angibt.

b) Berechne, wann der Ball am höchsten ist und wie hoch er dann fliegt.

c) Berechne, wann der Ball auf dem Boden aufkommt.

:::protect{password="int-4-4-2" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) $h(t) = 15t - 5t^2 + c$. Aus $h(0) = 2$ folgt $c = 2$: $h(t) = -5t^2 + 15t + 2$.

b) Am höchsten Punkt ist die Geschwindigkeit null: $15 - 10t = 0$, also $t = 1{,}5$. $h(1{,}5) = -11{,}25 + 22{,}5 + 2 = 13{,}25$. Nach 1,5 s ist der Ball 13,25 m hoch.

c) $-5t^2 + 15t + 2 = 0 \iff t^2 - 3t - 0{,}4 = 0$. Mit der pq-Formel: $t = 1{,}5 \pm \sqrt{2{,}25 + 0{,}4}$, also $t_1 \approx -0{,}13$ und $t_2 \approx 3{,}13$. Nur $t_2$ ist sinnvoll: Der Ball kommt nach etwa 3,13 s auf.

:::

## Selbsttest

:::multievent

**1. Die Änderungsrate ist f(t) = 6t, der Anfangsbestand ist F(0) = 4. Wie lautet die Bestandsfunktion?**

{r1{!F(t) = 3t² + 4}}
{r1{F(t) = 3t²}}
{r1{F(t) = 6t² + 4}}

**2. F(t) = t³ + c und F(1) = 5. Dann ist c =** {z{4}}.

**3. Was ist die Ableitung einer Bestandsfunktion?**

{r3{!die Änderungsrate}}
{r3{der Anfangsbestand}}
{r3{die Integrationskonstante}}

**4. Man integriert eine Beschleunigung in m/s² über der Zeit. Was erhält man?**

{r4{!eine Geschwindigkeit in m/s}}
{r4{einen Weg in m}}
{r4{eine Kraft in N}}

{H{Richtig.}}

:::
