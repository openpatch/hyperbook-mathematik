---
name: "Das Flächenproblem"
index: 1
lang: de
permaid: integral-bestand-flaechenproblem
---

# Das Flächenproblem

Das Flächenproblem ist ein zentrales Problem in der Mathematik und ein wichtiger Anwendungsfall der Integralrechnung. Es geht darum, die Fläche unter einem :t[Funktionsgraphen]{#funktionsgraph} zu berechnen.

## Der Flächeninhalt eines Grundstücks

Das Bauamt einer Großstadt hat beschlossen, die im Stadtplan grün eingezeichnete Fläche südlich des Flusses neu zu gestalten. Doch für die Planungsarbeiten muss zuerst einmal die Größe des Grundstücks ermittelt werden.

::geogebra{src="https://www.geogebra.org/calculator/p6w4n4yw" width=600 height=400}

:::snippet{#aufgabe}

Wie groß ist der Flächeninhalt des Grundstücks ungefähr? Die drei Punkte $P_1$, $P_2$ und $P_3$ im Applet legen eine Polynomfunktion 2. Grades fest.

:::

a) Schätze den Flächeninhalt mithilfe des Rasters näherungsweise ab.

b) Setze die drei Punkte $P_1$, $P_2$ und $P_3$ so auf das Flussufer, dass der Graph der quadratischen Funktion damit zur Deckung kommt. Lies ab, wie groß der Flächeninhalt ungefähr ist.


:::protect{password="int-1-1-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) Das Grundstück ist etwa 90 Einheiten breit. Am linken Rand reicht es bis etwa 31, am rechten bis etwa 37 nach oben. Es sind ungefähr 31 Kästchen mit je $10 \cdot 10 = 100$ Flächeneinheiten, also etwa **3100 Flächeneinheiten**.

b) Legt man die Parabel auf das Flussufer, zeigt das Applet ebenfalls einen Wert von etwa 3000 bis 3200 Flächeneinheiten. Kleine Abweichungen sind normal, weil das Ufer keine exakte Parabel ist.

:::

:::snippet{#brain}

Kann es im Allgemeinen überhaupt gelingen, den Graphen einer Polynomfunktion 2. Grades mit einem beliebig verlaufenden Flussufer zur Deckung zu bringen?

:::


:::protect{password="int-1-1-2" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Nein. Eine Parabel ist durch drei Punkte festgelegt und hat höchstens einen Scheitelpunkt. Ein Flussufer kann aber beliebig viele Biegungen haben. Man kann das Ufer dann nur **näherungsweise** beschreiben, zum Beispiel mit Funktionen höheren Grades oder stückweise mit mehreren Funktionen.

:::

## Wasserverbrauch während einer Fußballübertragung

Am Abend der Fernsehübertragung eines Fußballspiels der Champions League wurde der Wasserverbrauch in einer Stadt gemessen. Die Grafik zeigt den Verlauf des Wasserverbrauchs in Kubikmetern pro Stunde.

![Wasserverbrauch in m³ pro Stunde zwischen 18:30 und 23:30 Uhr](/assets/oberstufe/analysis/integralrechnung/wasserverbrauch.gif)

:::snippet{#aufgabe}

Werte die Grafik zum Wasserverbrauch aus.

:::

a) Bestimme das Ende der ersten Halbzeit.

b) Bestimme, wann das Spiel zu Ende gewesen ist.

c) Schätze, wie groß der Gesamtverbrauch während der Pause gewesen ist.

d) Schätze, wie groß der Gesamtverbrauch während der gesamten Fernsehübertragung gewesen ist.

e) Erläutere deinen bei c) und d) gewählten Weg zur Berechnung des Gesamtwasserverbrauchs.

:::protect{password="int-1-1-3" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Alle Werte sind aus der Grafik abgelesen und daher nur ungefähr.

a) Gegen 20:15 Uhr sinkt der Verbrauch stark: Das Spiel beginnt. Gegen **21:00 Uhr** steigt er sprunghaft an: Die erste Halbzeit ist zu Ende, viele nutzen die Pause.

b) Die zweite Halbzeit dauert von etwa 21:20 Uhr bis etwa **22:05 Uhr**. Dann steigt der Verbrauch wieder sprunghaft an.

c) In der Pause (etwa 20 Minuten) liegt der Verbrauch bei rund 110 m³ pro Stunde: $\frac{1}{3}\,\text{h} \cdot 110\,\frac{\text{m}^3}{\text{h}} \approx 37\,\text{m}^3$. Genauer ausgezählt sind es etwa **35 m³**.

d) Von 20:00 bis 23:30 Uhr ergibt die Fläche unter dem Graphen etwa **200 m³**. Je nachdem, welchen Zeitraum man für die Übertragung wählt, sind auch etwas andere Werte richtig.

e) Der Wasserverbrauch in einem Zeitraum entspricht der Fläche unter dem Graphen. Man zerlegt die Fläche in Rechtecke, Dreiecke oder Trapeze, deren Flächeninhalt man berechnen kann, und addiert sie. Eine Breite in Stunden mal eine Höhe in m³ pro Stunde ergibt m³.

:::
