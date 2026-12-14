---
name: "Stammfunktion"
index: 4
lang: de
permaid: integral-stammfunktion-definition
---

# Stammfunktion

Nach dem Hauptsatz brauchst du zum Integrieren nur eine Funktion $F$, deren Ableitung $f$ ist. Solche Funktionen haben einen eigenen Namen.

:::snippet{#definition}

Eine Funktion $F$ heißt **Stammfunktion** von $f$, wenn für alle $x$ gilt:

$$
F'(x) = f(x)
$$

Die Menge aller Stammfunktionen von $f$ heißt **unbestimmtes Integral** und wird $\int f(x)\,dx$ geschrieben.

:::

Eine Stammfunktion zu suchen heißt, das Ableiten **umzukehren**: Man fragt nicht „Was ist die Ableitung von $F$?", sondern „Welche Funktion hat die Ableitung $f$?".

## Unendlich viele Stammfunktionen

Im Applet siehst du eine Funktion $f$ und zwei Stammfunktionen $F$ und $G$.

:::snippet{#aufgabe}

Untersuche die Stammfunktionen mit dem Applet.

:::

a) Ziehe den Graphen von $f$ mit der Maus. Beschreibe, wie sich $F$ und $G$ verändern.

b) Ziehe den grünen Punkt entlang der y-Achse, um $c$ zu verändern. Erkläre, warum $G(x) = F(x) + c$ für jedes $c$ eine Stammfunktion von $f$ ist.

::geogebra{src="https://www.geogebra.org/calculator/kz5v8mc4" height=600 width=800}

:::protect{password="int-3-4-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) $F$ und $G$ verändern sich gemeinsam. Ihre Graphen haben an jeder Stelle dieselbe Steigung, nämlich den Funktionswert von $f$.

b) Eine Konstante fällt beim Ableiten weg: $G'(x) = F'(x) + 0 = f(x)$. Der Graph von $G$ ist der von $F$, nur nach oben oder unten verschoben.

:::

:::snippet{#satz}

Ist $F$ eine Stammfunktion von $f$, dann sind **alle** Stammfunktionen von $f$ von der Form

$$
G(x) = F(x) + c \qquad (c \in \mathbb{R}).
$$

:::

## Stammfunktion und bestimmtes Integral

Nach dem [Hauptsatz](/oberstufe/analysis/integralrechnung/03-stammfunktionen/03-hauptsatz) ist jede Integralfunktion $I_a$ eine Stammfunktion von $f$. Umgekehrt kannst du mit **jeder** Stammfunktion $F$ ein bestimmtes Integral berechnen, die Konstante $c$ hebt sich dabei auf:

$$
\int_a^b f(x)\,dx = F(b) - F(a)
$$

Damit sparst du dir die langwierige Berechnung von Unter- und Obersummen samt Grenzwert. Auf den nächsten Seiten lernst du, wie du Stammfunktionen findest.
