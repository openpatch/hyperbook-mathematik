---
name: Bruchgleichungen lösen
index: 1
lang: de
permaid: mittelstufe-terme-bruchgleichungen-loesen
---

# Bruchgleichungen lösen

:::alert{info}

**Darum geht's:** Du findest heraus, welche Zahlen bei einer Bruchgleichung ausscheiden, und machst die Gleichung mit dem Hauptnenner bruchfrei. Du vollziehst eine Musterlösung nach und ergänzt fehlende Schritte.

:::

## Welche Zahlen scheiden aus?

Durch $0$ darf man nicht teilen. Deshalb können Zahlen, für die ein Nenner $0$ wird, **keine Lösung** sein. Schreib sie immer zuerst auf.

:::snippet{#beispiel}

Bei $\frac{3}{x - 5} = \frac{1}{x + 2}$ wird der erste Nenner für $x = 5$ null, der zweite für $x = -2$. Also scheiden $5$ und $-2$ aus.

:::

:::snippet{#aufgabe}

**1** Welche Zahlen scheiden aus? Trage sie der Größe nach ein. Scheidet nur eine Zahl aus, trage sie in beide Felder ein.

:::

:::multievent

| Gleichung | kleinere Zahl | größere Zahl |
| --- | :---: | :---: |
| $\frac{5}{x - 3} = 2$ | {z{3}} | {z{3}} |
| $\frac{4}{x + 6} = 1$ | {z{-6}} | {z{-6}} |
| $\frac{1}{2x} + 3 = \frac{5}{x}$ | {z{0}} | {z{0}} |
| $\frac{7}{x - 2} = \frac{3}{x + 5}$ | {z{-5}} | {z{2}} |
| $\frac{x}{x + 1} = \frac{2}{x}$ | {z{-1}} | {z{0}} |

{h{Setze jeden Nenner gleich null: Aus x − 2 = 0 folgt x = 2.}}

:::

## Den Hauptnenner finden

Mit dem **Hauptnenner** multiplizierst du so, dass **alle** Nenner wegfallen. Er muss jeden Nenner als Faktor enthalten.

:::snippet{#aufgabe}

**2** Wähle den Hauptnenner.

:::

:::multievent

| Gleichung | Hauptnenner |
| --- | --- |
| $\frac{3}{x} + \frac{1}{2x} = 5$ | {A{x|!2x|2x²}} |
| $\frac{1}{x - 1} = \frac{4}{x + 2}$ | {A{(x − 1) + (x + 2)|!(x − 1) · (x + 2)|x − 1}} |
| $\frac{5}{3x} - \frac{1}{6} = \frac{2}{x}$ | {A{18x|!6x|3x}} |
| $\frac{2}{x + 4} - 1 = \frac{x}{x + 4}$ | {A{!x + 4|(x + 4)²|(x + 4) · x}} |

{b{Bei 5/(3x) − 1/6 = 2/x geht auch 18x, aber 6x ist kleiner: 3x, 6 und x sind alle in 6x enthalten. Mit dem kleinsten Hauptnenner werden die Zahlen kleiner.}}

:::

## Eine Musterlösung nachvollziehen

So hat Mia die Gleichung $\frac{7}{2x} - 1 = \frac{3}{x}$ gelöst. Ausgeschlossen ist $0$.

$$
\begin{aligned}
\frac{7}{2x} - 1 &= \frac{3}{x} & &\text{Schritt A}\\
7 - 2x &= 6 & &\text{Schritt B}\\
-2x &= -1 & &\text{Schritt C}\\
x &= 0{,}5
\end{aligned}
$$

Probe: $\frac{7}{2 \cdot 0{,}5} - 1 = 7 - 1 = 6$ und $\frac{3}{0{,}5} = 6$ ✓ $\qquad L = \{0{,}5\}$

:::snippet{#aufgabe}

**3** Was hat Mia in jedem Schritt gemacht?

:::

:::multievent

| Schritt | Was passiert? |
| --- | --- |
| A | {A{über Kreuz multipliziert|!beide Seiten mit dem Hauptnenner 2x multipliziert|die Nenner einfach weggelassen}} |
| Woher kommt in Zeile 2 das $-2x$? | {A{aus dem Nenner 2x|!−1 · 2x = −2x|Mia hat sich verrechnet, richtig wäre −1}} |
| B | {A{+ 7|!− 7|: 7}} |
| C | {A{· (−2)|+ 2|!: (−2)}} |

{b{Die 1 ist auch ein Summand. Beim Multiplizieren mit 2x wird sie zu 2x. Wer sie vergisst, rechnet mit einer anderen Gleichung weiter.}}

:::

:::snippet{#aufgabe}

**4** Zwillingsaufgabe: Löse $\frac{11}{2x} - 2 = \frac{3}{x}$ genauso wie Mia.

:::

:::multievent

Mal $2x$: {m{11-\placeholder{4x}=\placeholder{6}}}

Also $x = $ {z{1,25}}

Probe: Links ergibt sich $\frac{11}{2{,}5} - 2 = $ {z{2,4}}, rechts $\frac{3}{1{,}25} = $ {z{2,4}}.

:::

## Teilschritte ergänzen

:::snippet{#aufgabe}

**5** Ergänze die fehlenden Zahlen und Terme.

:::

:::multievent

**a)** $\frac{3}{x - 2} = \frac{5}{x + 2}$. Ausgeschlossen sind $2$ und $-2$. Multipliziere mit $(x - 2)(x + 2)$:

{m{3\cdot(\placeholder{x+2})=5\cdot(\placeholder{x-2})}}

{m{3x+\placeholder{6}=5x-\placeholder{10}}}

{m{\placeholder{16}=2x}}, also $x = $ {z{8}}

**b)** $\frac{x + 5}{x - 2} - 3 = \frac{1}{x - 2}$. Ausgeschlossen ist $2$. Multipliziere mit $(x - 2)$:

{m{x+5-3\cdot(\placeholder{x-2})=1}}

{m{x+5-3x\placeholder{+6}=1}}

{m{\placeholder{-2x+11}=1}}, also $x = $ {z{5}}

{h{Bei b) steht ein Minus vor der Klammer: −3 · (−2) = +6.}}

:::

## Besondere Lösungsmengen

Manchmal ist die einzige Zahl, die man ausrechnet, gerade eine ausgeschlossene Zahl. Dann hat die Gleichung **keine Lösung**: $L = \{\,\}$.

:::snippet{#aufgabe}

**6** Rechne und entscheide.

:::

:::multievent

| Gleichung | Lösungsmenge |
| --- | --- |
| $\frac{x + 2}{x - 1} = \frac{3}{x - 1}$ | {A{genau eine Lösung|!keine Lösung|alle Zahlen außer 1}} |
| $\frac{4}{x + 1} = 2$ | {A{!genau eine Lösung|keine Lösung|alle Zahlen außer −1}} |
| $\frac{2(x - 3)}{x - 3} = 2$ | {A{genau eine Lösung|keine Lösung|!alle Zahlen außer 3}} |
| $\frac{x}{x - 4} = \frac{4}{x - 4}$ | {A{genau eine Lösung|!keine Lösung|alle Zahlen außer 4}} |

{b{Erste Zeile: x + 2 = 3 ergibt x = 1, aber 1 scheidet aus. Zweite Zeile: 4 = 2x + 2 ergibt x = 1. Dritte Zeile: Für jede Zahl außer 3 kann man kürzen, es bleibt 2 = 2. Vierte Zeile: x = 4 scheidet aus.}}

:::
