---
name: Rückblick
index: 5
lang: de
permaid: integral-bestand-rueckblick
---

# Rückblick

Du hast gesehen, dass hinter vielen Fragen dasselbe steckt: Aus einer Änderungsrate soll ein Gesamtbestand werden. Die Antwort ist immer eine Fläche unter dem Graphen der Änderungsrate. Wie man diese Fläche genau berechnet, lernst du in den nächsten Kapiteln.

## Das kann ich jetzt

- [ ] Ich kann das **Flächenproblem** an einem Beispiel beschreiben. ([1.1](/oberstufe/analysis/integralrechnung/01-von-der-aenderung-zum-bestand/01-das-flaechenproblem))
- [ ] Ich kann erklären, warum der **Bestand** die **orientierte Fläche** unter dem Graphen der Änderungsrate ist. ([1.2](/oberstufe/analysis/integralrechnung/01-von-der-aenderung-zum-bestand/02-von-der-aenderung-zum-bestand))
- [ ] Ich kann die **Einheit** des Bestands aus den Einheiten der Achsen bestimmen. ([1.2](/oberstufe/analysis/integralrechnung/01-von-der-aenderung-zum-bestand/02-von-der-aenderung-zum-bestand))
- [ ] Ich kann eine **Produktsumme** aufstellen und damit einen Bestand aus einer Treppenfunktion exakt berechnen. ([1.3](/oberstufe/analysis/integralrechnung/01-von-der-aenderung-zum-bestand/03-produktsummen))
- [ ] Ich kann erklären, wie Produktsummen eine Kurve immer besser annähern. ([1.3](/oberstufe/analysis/integralrechnung/01-von-der-aenderung-zum-bestand/03-produktsummen))
- [ ] Ich kann Bestände mit Rechtecken, Dreiecken und Trapezen **berechnen** oder **abschätzen**. ([1.4](/oberstufe/analysis/integralrechnung/01-von-der-aenderung-zum-bestand/04-uebungen))

## Gemischte Aufgaben

:::snippet{#aufgabe}
**Aufgabe 1: Regentonne**

Eine Regentonne enthält zu Beginn 100 Liter Wasser. Der Graph zeigt die Zuflussrate $r(t)$ in Litern pro Minute während eines Gewitters. Negative Werte bedeuten, dass Wasser abläuft.

<figure style="text-align:center;margin:1.2em 0;">
<svg viewBox="0 0 520 260" width="520" style="max-width:100%;height:auto;" role="img" aria-label="Graph der Zuflussrate: von t gleich 0 bis 4 konstant 10 Liter pro Minute, dann linear fallend auf 0 bei t gleich 8, dann linear fallend auf minus 5 bei t gleich 10">
<g stroke="currentColor" stroke-width="1" opacity="0.25">
<line x1="40" y1="40" x2="480" y2="40"/><line x1="40" y1="100" x2="480" y2="100"/><line x1="40" y1="220" x2="480" y2="220"/>
<line x1="128" y1="30" x2="128" y2="230"/><line x1="216" y1="30" x2="216" y2="230"/><line x1="304" y1="30" x2="304" y2="230"/><line x1="392" y1="30" x2="392" y2="230"/><line x1="480" y1="30" x2="480" y2="230"/>
</g>
<g stroke="currentColor" stroke-width="2"><line x1="40" y1="160" x2="495" y2="160"/><line x1="40" y1="235" x2="40" y2="20"/></g>
<polygon points="40,160 40,40 216,40 392,160" fill="#397b96" fill-opacity="0.25"/>
<polygon points="392,160 480,220 480,160" fill="#9A6B2F" fill-opacity="0.3"/>
<polyline points="40,40 216,40 392,160 480,220" fill="none" stroke="#397b96" stroke-width="3"/>
<g font-size="14" fill="currentColor" text-anchor="middle">
<text x="128" y="178">2</text><text x="216" y="178">4</text><text x="304" y="178">6</text><text x="370" y="178">8</text><text x="480" y="245">10</text>
<text x="505" y="165">t</text><text x="505" y="182" font-size="12">in min</text>
</g>
<g font-size="14" fill="currentColor" text-anchor="end">
<text x="34" y="45">10</text><text x="34" y="105">5</text><text x="34" y="225">−5</text><text x="34" y="18">r(t) in l/min</text>
</g>
</svg>
</figure>
:::

a) Gib die Einheit des Bestands an und begründe.

b) Berechne, wie viel Wasser nach 4 Minuten und nach 8 Minuten in der Tonne ist.

c) Berechne, wie viel Wasser nach 10 Minuten in der Tonne ist.

d) Zu welchem Zeitpunkt ist am meisten Wasser in der Tonne? Begründe ohne Rechnung.

::::collapsible{title="Tipp"}

Zerlege die Fläche in ein Rechteck und zwei Dreiecke. Die Fläche **unter** der t-Achse zählt negativ: Hier läuft Wasser ab.

::::

:::protect{password="int-1-5-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) Liter pro Minute mal Minuten ergibt **Liter**: $\frac{\text{l}}{\text{min}} \cdot \text{min} = \text{l}$.

b) Von 0 bis 4 Minuten: Rechteck mit $4 \cdot 10 = 40$ l. Nach 4 Minuten sind $100 + 40 = 140$ l in der Tonne.
Von 4 bis 8 Minuten: Dreieck mit $\frac{1}{2} \cdot 4 \cdot 10 = 20$ l. Nach 8 Minuten sind $140 + 20 = 160$ l in der Tonne.

c) Von 8 bis 10 Minuten: Dreieck unter der Achse mit $\frac{1}{2} \cdot 2 \cdot 5 = 5$ l, das zählt negativ. Nach 10 Minuten sind $160 - 5 = 155$ l in der Tonne.

d) Bei $t = 8$. Bis dahin ist die Zuflussrate positiv, die Wassermenge nimmt zu. Danach ist sie negativ, die Wassermenge nimmt ab.

:::

:::snippet{#aufgabe}
**Aufgabe 2: Was bedeutet die Fläche?**

Gib jeweils an, welche Größe die Fläche unter dem Graphen beschreibt, und nenne ihre Einheit.
:::

a) Leistung eines Solarmoduls in kW, aufgetragen über der Zeit in h

b) Durchfluss eines Flusses in $\frac{\text{m}^3}{\text{s}}$, aufgetragen über der Zeit in s

c) Neuinfektionen pro Tag, aufgetragen über der Zeit in Tagen

d) Beschleunigung in $\frac{\text{m}}{\text{s}^2}$, aufgetragen über der Zeit in s

:::protect{password="int-1-5-2" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) erzeugte Energie in kWh

b) durchgeflossenes Wasservolumen in $\text{m}^3$

c) Anzahl der Infektionen im Zeitraum

d) Änderung der Geschwindigkeit in $\frac{\text{m}}{\text{s}}$

:::

## Selbsttest

:::multievent

**1. Der Graph zeigt die Geschwindigkeit eines Radfahrers in m/s über der Zeit in s. Was gibt die Fläche unter dem Graphen an?**

{r1{!die zurückgelegte Strecke in m}}
{r1{die Beschleunigung in m/s²}}
{r1{die Durchschnittsgeschwindigkeit in m/s}}

**2. Der Graph einer Zuflussrate verläuft in einem Zeitraum unterhalb der t-Achse. Was passiert mit dem Bestand?**

{r2{!Er nimmt ab.}}
{r2{Er nimmt zu.}}
{r2{Er bleibt gleich.}}

**3. In ein Becken fließen 5 Stunden lang gleichmäßig 3 m³ pro Stunde. Um wie viele m³ nimmt das Volumen zu?**

{z{15}} m³

**4. Die Änderungsrate ist positiv, wird aber immer kleiner. Was gilt für den Bestand?**

{r4{!Er nimmt zu, aber immer langsamer.}}
{r4{Er nimmt ab.}}
{r4{Er nimmt immer schneller zu.}}

{H{Richtig.}}

:::
