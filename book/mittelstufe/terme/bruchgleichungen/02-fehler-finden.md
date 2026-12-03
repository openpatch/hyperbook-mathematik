---
name: Fehler finden
index: 2
lang: de
permaid: mittelstufe-terme-bruchgleichungen-fehler
---

# Fehler finden

:::alert{info}

**Darum geht's:** Du lernst die häufigsten Fehler beim Lösen von Bruchgleichungen kennen. Du findest sie in fremden Rechnungen, erklärst sie und rechnest richtig.

:::

## Die fünf häufigsten Fehler

:::snippet{#merken}

1. **Nicht jeden Summanden multipliziert.** Bei $\frac{4}{x} + 3 = \frac{10}{x}$ muss auch die $3$ mit $x$ multipliziert werden.
2. **Minusklammer vergessen.** $-2 \cdot (x + 1)$ ist $-2x - 2$, nicht $-2x + 2$.
3. **Ausgeschlossene Zahl als Lösung.** Wird ein Nenner für die berechnete Zahl $0$, ist sie keine Lösung.
4. **Klammer vergessen.** $4 \cdot (x + 3)$ ist $4x + 12$, nicht $4x + 3$.
5. **Aus einer Summe gekürzt.** In $\frac{x + 8}{3x}$ darf man $x$ nicht kürzen, denn im Zähler steht eine Summe.

:::

**Tipp:** Mach immer die Probe in der **Ausgangsgleichung**. Geht sie nicht auf, steckt irgendwo ein Fehler.

## Fehler-Detektiv

:::snippet{#aufgabe}

Fünf Rechnungen enthalten genau einen Fehler, eine ist richtig. Finde die Zeile mit dem Fehler, wähle aus, was falsch gemacht wurde, und gib die richtige Lösung an.

:::

### Lea

$$
\begin{aligned}
&(1) & \frac{4}{x} + 3 &= \frac{10}{x} \quad \vert \cdot x\\
&(2) & 4 + 3 &= 10\\
&(3) & 7 &= 10
\end{aligned}
$$

„Das stimmt nie, also gibt es keine Lösung.“

:::multievent

Der Fehler passiert beim Übergang zu Zeile {A{!(2)|(3)}}.

Was ist falsch? {A{Lea hat falsch addiert.|!Lea hat die 3 nicht mit x multipliziert.|Lea hat vergessen, die 0 auszuschließen.}}

Richtig: {m{4+\placeholder{3x}=10}}, also $x = $ {z{2}}.

:::

### Tim

$$
\begin{aligned}
&(1) & \frac{3x + 2}{x + 1} - 2 &= \frac{1}{x + 1} \quad \vert \cdot (x + 1)\\
&(2) & 3x + 2 - 2x + 2 &= 1\\
&(3) & x + 4 &= 1\\
&(4) & x &= -3
\end{aligned}
$$

:::multievent

Der Fehler passiert beim Übergang zu Zeile {A{!(2)|(3)|(4)}}.

Was ist falsch? {A{Tim hat 3x − 2x falsch berechnet.|!Tim hat die Minusklammer falsch aufgelöst: −2 · (x + 1) = −2x − 2.|Tim hätte mit (x + 1)² multiplizieren müssen.}}

Richtig: {m{3x+2-2x\placeholder{-2}=1}}, also $x = $ {z{1}}.

{h{Probe mit deiner Lösung: (3 · 1 + 2) : 2 − 2 = 0,5 und 1 : 2 = 0,5.}}

:::

### Ali

$$
\begin{aligned}
&(1) & \frac{2x - 1}{x - 3} &= \frac{5}{x - 3} \quad \vert \cdot (x - 3)\\
&(2) & 2x - 1 &= 5\\
&(3) & x &= 3
\end{aligned}
$$

„Also ist $L = \{3\}$.“

:::multievent

Was ist falsch? {A{Ali hat falsch nach x aufgelöst.|!Für x = 3 wird der Nenner 0. Die 3 scheidet aus.|Ali hätte über Kreuz multiplizieren müssen.}}

Richtig ist: {A{Die Lösung ist 3.|!Die Gleichung hat keine Lösung.|Jede Zahl außer 3 ist Lösung.}}

:::

### Mara

$$
\begin{aligned}
&(1) & \frac{4}{x - 1} &= \frac{2}{x + 3} \quad \vert \cdot (x - 1)(x + 3)\\
&(2) & 4 \cdot x + 3 &= 2 \cdot x - 1\\
&(3) & 2x &= -4\\
&(4) & x &= -2
\end{aligned}
$$

:::multievent

Der Fehler passiert beim Übergang zu Zeile {A{!(2)|(3)|(4)}}.

Was ist falsch? {A{!Mara hat die Klammern um x + 3 und x − 1 vergessen.|Mara hat falsch subtrahiert.|Mara hätte nur mit x − 1 multiplizieren dürfen.}}

Richtig: $4(x + 3) = 2(x - 1)$, also {m{\placeholder{4x+12}=\placeholder{2x-2}}} und $x = $ {z{-7}}.

:::

### Noah

$$
\begin{aligned}
&(1) & \frac{x + 8}{3x} &= 1 \quad \vert \;x \text{ kürzen}\\
&(2) & \frac{8}{3} &= 1
\end{aligned}
$$

„Das stimmt nie, also gibt es keine Lösung.“

:::multievent

Was ist falsch? {A{Noah hätte durch 3 kürzen müssen.|!Noah hat aus einer Summe gekürzt. Das ist nicht erlaubt.|Die Gleichung hat wirklich keine Lösung.}}

Richtig: Mal $3x$ ergibt {m{\placeholder{x+8}=\placeholder{3x}}}, also $x = $ {z{4}}.

:::

### Kim

$$
\begin{aligned}
&(1) & \frac{6}{x + 2} &= 3 \quad \vert \cdot (x + 2)\\
&(2) & 6 &= 3x + 6\\
&(3) & 0 &= 3x\\
&(4) & x &= 0
\end{aligned}
$$

„Also ist $L = \{0\}$.“

:::multievent

Ist Kims Rechnung richtig? {A{!Ja, alles stimmt.|Nein, 0 darf nie Lösung einer Bruchgleichung sein.|Nein, in Zeile (2) ist ein Fehler.}}

{b{Kims Rechnung ist richtig. Ausgeschlossen ist hier nur −2, denn nur dann wird der Nenner x + 2 null. Die 0 ist erlaubt. Probe: 6 : 2 = 3.}}

:::

## Fehler selbst einbauen

:::snippet{#aufgabe}

Löse $\frac{9}{x} - 2 = \frac{3}{x}$ zuerst richtig. Schreib die Rechnung dann ein zweites Mal ab und baue absichtlich **einen** der fünf typischen Fehler ein. Tausche mit deinem Nachbarn: Wer findet den Fehler zuerst?

:::

:::multievent

Die richtige Lösung ist $x = $ {z{3}}.

:::
