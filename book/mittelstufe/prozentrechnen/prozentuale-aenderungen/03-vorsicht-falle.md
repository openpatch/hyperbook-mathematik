---
name: Vorsicht, Falle!
index: 3
lang: de
permaid: mittelstufe-prozentrechnen-vorsicht-falle
---

# Vorsicht, Falle!

![Zwei Preisschilder mit Pfeil nach oben und Pfeil nach unten](/assets/mittelstufe/prozentrechnen/preisschilder.jpg "Preise steigen und sinken. Bild: generiert mit dem Bildmodell gpt-image von OpenAI, gesteuert über Codex (gpt-6.3-astra), für dieses Buch")

:::alert{info}

**Darum geht's:** Du rechnest mit mehreren Änderungen nacheinander, unterscheidest Prozent und Prozentpunkte und prüfst Prozentangaben in Werbung und Nachrichten.

:::

## Erst rauf, dann runter

Ein Flachbildschirm kostet $259$ €. Der Händler erhöht den Preis um $20\,\%$. Weil sich der Bildschirm dann schlecht verkauft, senkt er den neuen Preis wieder um $20\,\%$. Der Mitarbeiter freut sich: „Dann kann ich ja das alte Preisschild wieder aufstellen.“

:::multievent

Nach der Erhöhung kostet der Bildschirm $259 \text{ €} \cdot 1{,}2 =$ {z{310,8}} €.

Nach der Senkung kostet er $310{,}80 \text{ €} \cdot 0{,}8 =$ {z{248,64}} €.

Hat der Mitarbeiter recht? {A{ja|!nein}}

{b{Die Senkung um 20 % bezieht sich auf den höheren Preis. 20 % davon sind mehr als die 20 % Erhöhung vom alten Preis. Deshalb landet man unter dem alten Preis.}}

:::

Mit den Wachstumsfaktoren siehst du das in einem Schritt: $1{,}2 \cdot 0{,}8 = 0{,}96$. Der Preis ist insgesamt auf $96\,\%$ gesunken, also um $4\,\%$.

:::snippet{#merken}

Bei mehreren Änderungen nacheinander **multiplizierst** du die Wachstumsfaktoren. Die Prozentsätze darfst du **nicht** einfach addieren, denn jede Änderung bezieht sich auf einen anderen Grundwert.

$$259 \text{ €} \xrightarrow{\cdot 1{,}2} 310{,}80 \text{ €} \xrightarrow{\cdot 0{,}8} 248{,}64 \text{ €} \qquad 1{,}2 \cdot 0{,}8 = 0{,}96$$

:::

:::snippet{#aufgabe}

**1** Berechne den Gesamtfaktor und die gesamte Änderung.

:::

:::multievent

| Änderungen | Gesamtfaktor | gesamt |
| --- | :---: | --- |
| um $5\,\%$ mehr, dann um $5\,\%$ mehr | $1{,}05 \cdot 1{,}05 =$ {z{1,1025}} | um {z{10,25}} % mehr |
| um $10\,\%$ weniger, dann um $10\,\%$ mehr | $0{,}9 \cdot 1{,}1 =$ {z{0,99}} | um {z{1}} % weniger |
| um $2{,}4\,\%$ mehr, dann um $1{,}8\,\%$ mehr | $1{,}024 \cdot 1{,}018 \approx 1{,}0424$ | um etwa {z{4,2}} % mehr |
| um $50\,\%$ mehr, dann um $50\,\%$ weniger | {z{0,75}} | um {z{25}} % weniger |

{h{Bei 5 % und 5 % kommt etwas mehr als 10 % heraus, weil die zweite Erhöhung auch auf die erste Erhöhung gerechnet wird.}}

:::

:::snippet{#aufgabe}

**2** Ein Fernseher kostet im Großhandel $450$ € plus $19\,\%$ Mehrwertsteuer. Bei Barzahlung gibt es $5\,\%$ Rabatt auf den Gesamtpreis. Lasse sagt: „Das kann man einfacher rechnen: $450$ € um $14\,\%$ erhöhen.“

:::

:::multievent

Mit Mehrwertsteuer und Rabatt: $450 \text{ €} \cdot 1{,}19 \cdot 0{,}95 =$ {z{508,73}} € (gerundet)

Nach Lasses Weg: $450 \text{ €} \cdot 1{,}14 =$ {z{513}} €

Lasse hat {A{recht|!nicht recht}}. Der richtige Gesamtfaktor ist $1{,}19 \cdot 0{,}95 =$ {z{1,1305}}.

:::

## Prozent oder Prozentpunkte?

Im Waldzustandsbericht 2018 steht: Bei den Fichten ist der Anteil mit deutlichen Schäden **von $25\,\%$ auf $30\,\%$** gestiegen.

- Eine Zeitung schreibt: „Der Anteil ist um $5$ **Prozentpunkte** gestiegen.“
- Eine andere schreibt: „Der Anteil ist um $20$ **Prozent** gestiegen.“

Beide haben recht. Die erste Zeitung bildet die **Differenz** der Prozentsätze: $30\,\% - 25\,\% = 5$ Prozentpunkte. Die zweite berechnet die **prozentuale Änderung**: Die Zunahme von $5$ Prozentpunkten ist $\dfrac{5}{25} = 20\,\%$ vom alten Anteil.

<figure style="text-align:center;margin:1.2em 0;">
<svg viewBox="0 0 560 140" width="560" style="max-width:100%;height:auto;" role="img" aria-label="Zwei Balken: 2017 waren 25 Prozent der Fichten geschädigt, 2018 waren es 30 Prozent. Der Unterschied sind 5 Prozentpunkte, das sind 20 Prozent von 25 Prozent.">
<g font-size="15" fill="currentColor">
<text x="10" y="42">2017</text><text x="10" y="92">2018</text>
<rect x="60" y="22" width="125" height="30" fill="#397b96" fill-opacity="0.6"/>
<rect x="60" y="72" width="125" height="30" fill="#397b96" fill-opacity="0.6"/>
<rect x="185" y="72" width="25" height="30" fill="#bb0a21" fill-opacity="0.7"/>
<rect x="60" y="22" width="480" height="30" fill="none" stroke="currentColor" stroke-width="1"/>
<rect x="60" y="72" width="480" height="30" fill="none" stroke="currentColor" stroke-width="1"/>
<text x="122" y="43" text-anchor="middle" fill="#fff" font-weight="bold">25 %</text>
<text x="122" y="93" text-anchor="middle" fill="#fff" font-weight="bold">25 %</text>
<text x="230" y="93" fill="#bb0a21">+ 5 Prozentpunkte</text>
<text x="60" y="130">5 Prozentpunkte sind ein Fünftel von 25 %, also eine Zunahme um 20 %.</text>
</g>
</svg>
</figure>

:::snippet{#merken}

Die **Differenz** zweier Prozentsätze gibt man in **Prozentpunkten** an: Von $25\,\%$ auf $30\,\%$ sind es $5$ Prozentpunkte.

Die **prozentuale Änderung** bezieht diese Differenz auf den alten Prozentsatz: $\dfrac{5}{25} = 20\,\%$.

:::

:::snippet{#aufgabe}

**3** Beschreibe die Änderungen bei den Buchen in Prozentpunkten und in Prozent. Runde auf ganze Prozent.

:::

:::multievent

| Anteil | 2017 | 2018 | Prozentpunkte | Prozent |
| --- | :---: | :---: | :---: | :---: |
| deutliche Schäden | $31\,\%$ | $39\,\%$ | {A{!+|−}} {z{8}} | {A{!+|−}} {z{26}} % |
| Warnstufe | $44\,\%$ | $42\,\%$ | {A{+|!−}} {z{2}} | {A{+|!−}} {z{5}} % |
| ohne Schäden | $25\,\%$ | $19\,\%$ | {A{+|!−}} {z{6}} | {A{+|!−}} {z{24}} % |

{h{Prozent: Teile die Differenz durch den Wert von 2017. 8 : 31 = 0,258…}}

:::

:::snippet{#aufgabe}

**4** Prüfe die Meldung: „Die Partei konnte ihren Stimmenanteil um mehr als $10\,\%$ auf $5{,}2\,\%$ erhöhen.“ Vorher hatte sie $4{,}7\,\%$.

:::

:::multievent

Der Anteil ist um {z{0,5}} Prozentpunkte gestiegen. Das sind etwa {z{10,6}} % mehr als vorher.

Die Meldung ist {A{!richtig|falsch}}.

{b{0,5 : 4,7 = 0,106… Die Meldung stimmt. Missverständlich ist sie trotzdem: Viele Leser denken, die Partei habe 10 Prozentpunkte gewonnen.}}

:::

## Werbung prüfen

:::snippet{#aufgabe}

**5** Auf einer Packung Crème fraîche light steht: „$15\,\%$ weniger Fett als übliche Crème fraîche. Unsere neue Packung hat nur noch $15\,\%$ Fett!“

:::

:::multievent

Die Light-Variante hat $85\,\%$ des Fettgehalts der üblichen Crème fraîche. $15\,\%$ Fett sind also $85\,\%$ vom üblichen Fettgehalt.

Übliche Crème fraîche hat etwa {z{17,6}} % Fett. (Runde auf eine Stelle nach dem Komma.)

Der Unterschied beträgt nur etwa {z{2,6}} Prozentpunkte.

{h{Das ist eine Grundwertaufgabe: 15 % : 0,85.}}

:::
