---
name: "Übungen: Von der Änderung zum Bestand"
index: 4
lang: de
permaid: integral-bestand-uebungen
---

# Übungen: Von der Änderung zum Bestand

## Übung 1: Autofahrt

:::snippet{#aufgabe}

Ein Auto fährt mit einer konstanten Geschwindigkeit von $v(t)=100 \, \frac{km}{h}$ auf einer geraden Straße. 

:::

a) Skizziere den Graphen der Geschwindigkeit in Abhängigkeit von der Zeit in einem Koordinatensystem.

:::collapsible{title="Hilfe" id="6650963412"}

Zeichne ein Koordinatensystem. Auf der x-Achse trägst du die Zeit in Stunden und auf der y-Achse die Geschwindigkeit in $\frac{\text{km}}{\text{h}}$ ein.

:::

:::protect{password="int-1-4-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

![](/assets/oberstufe/analysis/integralrechnung/geschwindigkeit-auto.png)

:::

b) Berechne die Strecke, die das Auto in den ersten 2 Stunden zurücklegt.

:::protect{password="int-1-4-2" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

$ s = 100 \cdot 2 = 200 $

Antwort: Das Auto legt in den ersten 2 Stunden 200 km zurück.

:::

c) Stelle die zurückgelegte Strecke im Koordinatensystem dar.

:::protect{password="int-1-4-3" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

![](/assets/oberstufe/analysis/integralrechnung/geschwindigkeit-auto-integral.png)

:::

## Übung 2: Schwimmbad

:::snippet{#aufgabe}

Ein Schwimmbad füllt sich in den ersten 30 Minuten mit 20 Besuchern pro Stunde. Danach steigt der Zufluss an Besuchern in den nächsten 30 Minuten linear auf 40 Besucher pro Stunde an.

:::

a) Skizziere den Graphen des Besucherzuflusses in Abhängigkeit von der Zeit in einem Koordinatensystem.

:::collapsible{title="Hilfe" id="665096"}

Zeichne ein Koordinatensystem. Auf der x-Achse trägst du die Zeit in Stunden und auf der y-Achse den Zufluss in Besuchern pro Stunde ein.

![](/assets/oberstufe/analysis/integralrechnung/besucher-im-schwimmbad-koordinatensystem.png)

:::

:::protect{password="int-1-4-4" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

![](/assets/oberstufe/analysis/integralrechnung/besucher-im-schwimmbad.png)

:::

b) Berechne die Anzahl der Besucher nach 1 Stunde.

:::collapsible{title="Hilfe" id="709339"}

Stelle die Fläche zwischen dem Graphen und der x-Achse als Flächen dar. Benutze Rechtecke und Dreiecke.

:::
:::protect{password="int-1-4-5" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Die Fläche a ist ein Rechteck mit den Seitenlängen 20 und 0,5 und die Fläche b ist eine zusammengesetzte Fläche aus einem Rechteck mit den Seitenlängen 20 und 0,5 und einem Dreieck mit der Grundseite 0,5 und der Höhe 20.

![](/assets/oberstufe/analysis/integralrechnung/besucher-im-schwimmbad-integral.png)

$$$
\begin{align*}
a &= 20 \cdot 0,5 = 10 \\

b &= 20 \cdot 0,5 + \frac{1}{2} \cdot 0,5 \cdot 20 = 15 \\

c &= a + b = 25
\end{align*}
$$$

:::

## Übung 3: Fritzchens Bergwanderung

:::snippet{#aufgabe}

Fritzchen macht an einem sonnigen Ferientag eine Bergwanderung. Ein Freund hat ihm die Tour empfohlen und zur Vorbereitung ein Diagramm gezeichnet. Darin hat der Freund (leicht vereinfacht) die Zuordnung *Zeit (in h) → Steiggeschwindigkeit (in m/h)* für diese Wanderung dargestellt.

Fritzchen beginnt seine Wanderung um **10 Uhr** vormittags.

Verändere im Applet den Wert für k und beobachte, wie sich der Punkt P verändert. Beachte auch die Beschriftung der Achsen.

:::

::geogebra{src="https://www.geogebra.org/classic/byqvghgv" width=600 height=400}

a) Begründe, dass der abgebildete Graph nicht das Höhenprofil der Wanderung darstellt.

:::collapsible{title="Hilfe: Höhenprofil" id="756096"}

Ein Höhenprofil zeigt die Höhe in Abhängigkeit von der zurückgelegten Strecke.

:::

:::protect{password="int-1-4-6" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Die Werte auf der y-Achse beschreiben nicht die bei der Wanderung erreichte Höhe, sondern die sog. "Steiggeschwindigkeit", mit der Fritzchen zu diesem Zeitpunkt läuft.

:::

b) Interpretiere im Sachkontext, dass der Graph für $1<x<3$ konstant verläuft. Gib auch den Höhenunterschied an, den Fritzchen in dieser Zeit zurücklegt.

:::protect{password="int-1-4-7" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Im Intervall $1<x<3$, also in einem Zeitraum von zwei Stunden, beträgt die Anstiegsgeschwindigkeit konstant 300m/h. Also überwindet Fritzchen in diesem Zeitraum insgesamt 600 Höhenmeter.

:::

c) Fritzchen plant, eine Pause einzulegen, wenn er den höchsten Punkt der Wanderung erreicht hat. Bestimme die Uhrzeit, an der Fritzchen diese voraussichtlich einlegen wird. Begründe deine Antwort.

:::protect{password="int-1-4-8" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Bis zum Zeitpunkt x=4 (also bis 14 Uhr) ist Fritzchens Steiggeschwindigkeit größer als Null, er geht also bis dahin immer bergauf. Erst zum Zeitpunkt x=4 ist die Steiggeschwindigkeit erstmals Null. Der Anstieg ist dann beendet. 
In der folgenden Stunde wird Fritzchen weiterhin keinen Anstieg haben, es könnte also auch sein, dass er im Zeitraum zwischen 14 und 15 Uhr weitere Rastplätze mit guter Aussicht findet.

:::

d) Betrachte den Graphen und prüfe die folgenden Aussagen:

1. Fritzchen beginnt seine Wanderung bei 0 Metern über dem Meeresspiegel.
2. Fritzchen steigt in der ersten Stunde seiner Wanderung relativ steil an, kann sich dann aber in den folgenden zwei Stunden entspannen, weil der Weg dann nur waagerecht verläuft.
3. In den ersten vier Stunden seiner Wanderung steigt Fritzchen (ggf. unterschiedlich steil) den Berg hoch.
4. Nach fünf Stunden steigt Fritzchen in ein Tal ab und klettert in der letzten Stunde seiner Wanderung (also im Intervall $7<x<8$) auf der anderen Seite des Tals den Hang wieder hinauf.
5. Fritzchen steigt in der ersten Stunde 300 m hoch.
6. Fritzchen steigt in der ersten Stunde 600 m hoch.
7. Fritzchen steigt in der ersten Stunde 150 m hoch.

:::protect{password="int-1-4-9" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Die Aussagen 3 und 7 sind korrekt.

:::

e) Berechne, wie viel Höhenmeter Fritzchen in den ersten 4 Stunden seiner Wanderung zurücklegt.

:::protect{password="int-1-4-10" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Er ist in den ersten 4 Stunden 900 m hoch gestiegen.

:::

## Übung 4: Hubschrauber

:::snippet{#aufgabe}

Ein Hubschrauber startet zur Zeit $t = 0$ s vom Boden. Das Diagramm beschreibt die Geschwindigkeit des Hubschraubers in senkrechter Richtung. Dabei wird die Zeit $t$ in Sekunden und die Geschwindigkeit $v$ in Meter pro Sekunde angegeben.

![](/assets/oberstufe/analysis/integralrechnung/hubschrauber.png)

:::

a) Beschreibe den Bewegungsablauf ohne Rechnung.
1. In welchen Zeitabschnitten bewegt sich der Hubschrauber aufwärts bzw. abwärts?
2. Zu welchen Zeitpunkten ändert der Hubschrauber die Bewegungsrichtung?
3. Wann war die Steiggeschwindigkeit am größten?
4. Wann war die Sinkgeschwindigkeit am größten?

:::protect{password="int-1-4-11" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

- Graph von f oberhalb der t-Achse: Hubschrauber bewegt sich nach oben für $0 \leq t \leq 11$
- Graph von f unterhalb der t-Achse: Hubschrauber bewegt sich nach unten für $11 \leq t \leq 22$
- Schnittpunkte des Graphen von f mit der t-Achse: dort Änderung der Bewegungsrichtung: t = 11
- Hochpunkt des Graphen von f: größte Steiggeschwindigkeit (t = 10)
- Tiefpunkt des Graphen von f: größte Sinkgeschwindigkeit (t = 20)

:::

b) In welchen Zeitabschnitten des Steigflugs findet eine positive bzw. negative Beschleunigung statt?

:::protect{password="int-1-4-12" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

- positive Steigung des Graphen von f: positive Beschleunigung für $0 \leq t \leq 10$
- negative Steigung des Graphen von f: negative Beschleunigung für $10 \leq t \leq 11$ Lösungsansätze sind z. B. qualitatives differenzieren des Graphen bzw. erkennen der Beschleunigung als Änderungsrate der Geschwindigkeit.

:::

c) Bestimme eine sinnvolle Schätzung für die nach 10 Sekunden erreichte Höhe.

:::protect{password="int-1-4-13" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Die näherungsweise Berechnung, z. B. über Rechteck- oder Trapezsummen, ergibt eine Höhe von ca. 108 m. Ebenfalls möglich wäre eine Argumentation mit der mittleren Geschwindigkeit (etwa 10 m/s). Damit ergibt sich eine Höhe von ca. 100 m.
- Interpretation des Integrals als Wirkung (hier: zurückgelegte Höhe)

:::

d) Nach 22 Sekunden Flugzeit landet der Hubschrauber. Begründe, dass der Landeplatz auf einem Hügel liegt.

:::protect{password="int-1-4-14" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Der Flächeninhalt oberhalb der t-Achse ist größer als unterhalb der t-Achse, d. h. die zurückgelegte Strecke nach oben ist größer als die zurückgelegte Strecke nach unten.
- Interpretation des Integrals als Bilanzierung von Flächeninhalten

:::
