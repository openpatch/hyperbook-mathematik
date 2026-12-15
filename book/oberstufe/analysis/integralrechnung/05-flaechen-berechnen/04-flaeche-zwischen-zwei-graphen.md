---
name: "Fläche zwischen zwei Graphen"
index: 4
lang: de
permaid: integral-flaeche-zwei-graphen
---

# Fläche zwischen zwei Graphen

:::snippet{#satz}

Den Flächeninhalt zwischen den Graphen von $f$ und $g$ über dem Intervall $[a; b]$ berechnet man über die Differenzfunktion $d(x) = f(x) - g(x)$:

1. Schnittstellen im Intervall bestimmen: $f(x) = g(x)$.
2. Die Integrale von $f(x) - g(x)$ zwischen $a$, den Schnittstellen und $b$ berechnen.
3. Die **Beträge** dieser Integrale addieren.

:::

Im Applet ist die Fläche zwischen dem Graphen von $f$ und der Geraden $g$ markiert.

:::geogebra{perspective="G" coordsystem="-5,5,-5,5" enableRightClick=false}

f(x) = 0.125*x^3
P_1 = (0,0)
g_1 = DynamicCoordinates(P_1, x(P_1), y(P_1))
ShowLabel(g_1, false)
P_2 = (2,2)
g_2 = DynamicCoordinates(P_2, x(P_2), y(P_2))
ShowLabel(g_2, false)
g(x) = Line(g_1, g_2)
p = {Intersect(f(x), g(x))}
a = x(Element(p,1))
b = x(Element(p,2))
c = x(Element(p,3))
A_1 = IntegralBetween(g, f, a, b)
A_2 = IntegralBetween(g, f, b, c)

:::

:::snippet{#aufgabe}

Verschiebe die Punkte $P_1$ und $P_2$. Dadurch verändert sich die Gerade $g$.

:::

a) Beschreibe, wie sich die markierte Fläche verändert.

b) Finde eine Lage der Geraden, bei der die beiden Teilflächen gleich groß sind.

:::protect{password="int-5-4-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) Je nach Lage der Geraden ändern sich die Schnittstellen und damit die Grenzen der Teilflächen. Liegt die Gerade steiler, werden die eingeschlossenen Flächen größer. Schneidet die Gerade den Graphen nur noch einmal, gibt es keine eingeschlossene Fläche mehr.

b) Zum Beispiel jede Gerade durch den Ursprung, die den Graphen dreimal schneidet, etwa $g(x) = x$ (mit $P_1 = (0|0)$ und $P_2 = (2|2)$). Der Graph von $f(x) = 0{,}125x^3$ ist punktsymmetrisch zum Ursprung, ebenso die Gerade. Deshalb sind beide Teilflächen gleich groß.

:::
