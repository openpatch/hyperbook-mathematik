---
name: "Unter- und Obersumme mit GeoGebra"
index: 3
lang: de
permaid: integral-unter-obersumme-geogebra
---

# Unter- und Obersumme mit GeoGebra

Mit dieser Anleitung kannst du die Ober- und Untersumme einer Funktion in einem bestimmten Intervall in GeoGebra berechnen.

::geogebra{showToolBar showAlgebraInput algebraInputPosition="bottom" enableUndoRedo showMenuBar enableFileFeatures showZoomButtons width="800"}

1. Gib in die Eingabezeile eine Funktion ein, z.B. $f(x)=x^2$.
2. Gib die Intervallgrenzen a, b und die Anzahl der Rechtecke n ein.

```
a = -1
b = 3
n = 5
```

3. Lass GeoGebra die Untersumme und Obersumme berechnen.

```
U = Untersumme(f, a, b, n)
O = Obersumme(f, a, b, n)
```

4. Du kannst die Intervallgrenzen, sowie die Anzahl der Rechtecke mithilfe der Schieberegler verändern.

5. Um eine neue Funktion zu untersuchen, veränderst du einfach die momentane Funktion. Zum Beispiel in $f(x)=sin(x)$.

:::snippet{#aufgabe}

Untersuche mit GeoGebra die Funktion $f(x) = x^2$ auf dem Intervall $[-1; 3]$.

:::

a) Berechne Unter- und Obersumme für $n = 5$, $n = 10$ und $n = 100$ und notiere die Werte in einer Tabelle.

b) Der Flächeninhalt unter dem Graphen beträgt genau $\frac{28}{3} \approx 9{,}33$. Beschreibe, wie sich Unter- und Obersumme diesem Wert nähern.

:::protect{password="int-2-3-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a)

| $n$ | Untersumme | Obersumme |
| --- | --- | --- |
| 5 | 5,76 | 13,73 |
| 10 | 7,44 | 11,42 |
| 100 | 9,13 | 9,53 |

b) Die Untersumme wird mit wachsendem $n$ größer, die Obersumme kleiner. Beide nähern sich von unten bzw. oben dem Wert $\frac{28}{3} \approx 9{,}33$.

:::
