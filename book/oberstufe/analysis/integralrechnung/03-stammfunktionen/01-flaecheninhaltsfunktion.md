---
name: "Flächeninhaltsfunktion"
index: 1
lang: de
permaid: integral-stammfunktion-flaecheninhaltsfunktion
---

# Flächeninhaltsfunktion

Die Berechnung des bestimmten Integrals als Grenzwert von Unter- und Obersumme ist aufwändig und langwierig. Wir wollen daher nach einer Möglichkeit suchen, wie man das bestimmte Integral einer Funktion einfacher berechnen kann.

Im Applet siehst du das bestimmte Integral von $f(x) = x^2$ über einem Intervall $[a; b]$. An der Intervallgrenze $b$ ist zusätzlich der Wert des Integrals von der x-Achse aus nach oben abgetragen.

::geogebra{src="https://www.geogebra.org/calculator/cywvaqvu" height=600 width=800 showAlgebraInput showToolbar}

:::snippet{#aufgabe}

Ziehe die rechte Intervallgrenze $b$ entlang der x-Achse. Für jeden Wert von $b$ wird der Wert des Integrals eingezeichnet. So entsteht der Graph der **Flächeninhaltsfunktion** $F$ zur unteren Grenze $a$.

:::

a) Beschreibe den Verlauf der Spur.

b) Finde eine Gleichung der Flächeninhaltsfunktion $F$. Gib dazu links im Algebra-Fenster deine Vermutung ein und drücke die Eingabetaste. Stimmt sie mit der Spur überein?

:::protect{password="int-3-1-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) Die Spur beginnt bei $b = a$ mit dem Wert 0 und steigt immer weiter an, weil $f(x) = x^2$ nie negativ ist.

b) $F(x)=\frac{x^3}{3} + 9$

:::

## Flächeninhaltsfunktion und bestimmtes Integral

Mit einer Flächeninhaltsfunktion $F$ zur Funktion $f$ lässt sich das bestimmte Integral sehr einfach berechnen.

:::snippet{#satz}

Ist $F$ eine Flächeninhaltsfunktion von $f$, so gilt

$$
\int_a^b f(x) \, dx = F(b) - F(a).
$$

:::

::geogebra{src="https://www.geogebra.org/calculator/ujqhfezw" height=600 width=800}

:::snippet{#aufgabe}

Im Applet kannst du $a$ und $b$ verschieben.

:::

a) Erkläre die Formel aus dem Satz in eigenen Worten. Fertige dazu eine Skizze in deinem Heft an.

b) Berechne mit der Flächeninhaltsfunktion $F(x) = \frac{x^3}{3}+ 9$ die Fläche unter dem Graphen von $f(x) = x^2$ über dem Intervall $[-2; 1]$. Vergleiche dein Ergebnis mit dem Applet.

:::protect{password="int-3-1-2" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) $F(b)$ ist die Fläche vom Startpunkt bis $b$, $F(a)$ die Fläche vom Startpunkt bis $a$. Zieht man die kleinere Fläche von der größeren ab, bleibt genau die Fläche zwischen $a$ und $b$ übrig.

b) $F(1) - F(-2) = \left(\frac{1}{3} + 9\right) - \left(-\frac{8}{3} + 9\right) = \frac{1}{3} + \frac{8}{3} = 3$

:::

## Ergebnis

Mit einer Flächeninhaltsfunktion lässt sich das bestimmte Integral ganz einfach berechnen. Die Frage ist nun: Wie findet man so eine Funktion? Darum geht es auf den nächsten Seiten.
