---
name: "Integrale mit GeoGebra berechnen"
index: 6
lang: de
permaid: integral-geogebra
---

# Integrale mit GeoGebra berechnen

In dieser Übung berechnest du Flächen mit GeoGebra. Dazu bietet GeoGebra die Funktion `Integral(f(x), a, b)` an, die das bestimmte Integral der Funktion $f(x)$ im Intervall $[a, b]$ berechnet.

## Musterbeispiel

:::snippet{#beispiel}

Gesucht ist die gekennzeichnete Fläche unter dem Graphen der Funktion $f(x) = x^2 - 4x + 5$.

![Fläche unter dem Graphen von f über dem Intervall von 0 bis 4](/assets/oberstufe/analysis/integralrechnung/Flaeche0.png)

- Aus der Abbildung liest man das Intervall $[0; 4]$ ab.
- In GeoGebra gibt man ein: `f(x) = x^2 - 4x + 5` und `A = Integral(f, 0, 4)`.
- Ergebnis: Die gekennzeichnete Fläche ist etwa $9{,}33$ Flächeneinheiten groß.

:::

:::geogebra{width=800}
f(x)=x^2-4x+5
A = Integral(f,0,4)
:::

## Aufgaben

:::snippet{#aufgabe}

Berechne für die folgenden Funktionen die **farbig** gekennzeichnete Fläche mit GeoGebra. Überlege genau, welche bestimmten Integrale dir helfen. Eventuell musst du Flächen voneinander subtrahieren oder addieren. Schreibe alle Ergebnisse zusammen mit einer Skizze in dein Heft.

:::

### a) $f(x) = \sqrt{x}$

![Fläche A](/assets/oberstufe/analysis/integralrechnung/FlaecheA.png)

::geogebra{showToolBar showAlgebraInput algebraInputPosition="bottom" enableUndoRedo showMenuBar enableFileFeatures showZoomButtons width="800" id="5394cb2acf584f5b5b62deebce514218763a7781ac60485369fbcc26794ea789"}

### b) $f(x) = 0{,}5x^2$

![Fläche B](/assets/oberstufe/analysis/integralrechnung/FlaecheB.png)

::geogebra{showToolBar showAlgebraInput algebraInputPosition="bottom" enableUndoRedo showMenuBar enableFileFeatures showZoomButtons width="800" id="5394cb2acf584f5b5b62deebce514218763a7781ac60485369fbcc26794ea789-2"}

### c) $f(x) = 3-x^2$

![Fläche C](/assets/oberstufe/analysis/integralrechnung/FlaecheC.png)

::geogebra{showToolBar showAlgebraInput algebraInputPosition="bottom" enableUndoRedo showMenuBar enableFileFeatures showZoomButtons width="800" id="5394cb2acf584f5b5b62deebce514218763a7781ac60485369fbcc26794ea789-3"}

### d) $f(x) = (x-5)^2-4$

![Fläche D](/assets/oberstufe/analysis/integralrechnung/FlaecheD.png)

::geogebra{showToolBar showAlgebraInput algebraInputPosition="bottom" enableUndoRedo showMenuBar enableFileFeatures showZoomButtons width="800" id="5394cb2acf584f5b5b62deebce514218763a7781ac60485369fbcc26794ea789-4"}

### e) $f(x) = (x-5)^2-4$

![Fläche E](/assets/oberstufe/analysis/integralrechnung/FlaecheE.png)

::geogebra{showToolBar showAlgebraInput algebraInputPosition="bottom" enableUndoRedo showMenuBar enableFileFeatures showZoomButtons width="800" id="5394cb2acf584f5b5b62deebce514218763a7781ac60485369fbcc26794ea789-5"}

:::protect{password="int-2-6-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) `Integral(f, 0, 4)` ergibt $\frac{16}{3} \approx 5{,}33$.

b) Rechteck minus Fläche unter dem Graphen: $64 - $ `Integral(f, -4, 4)` $= 64 - 21{,}33 \approx 42{,}67$.

c) `Integral(f, -1, 1)` ergibt $\frac{16}{3} \approx 5{,}33$.

d) `Integral(f, 0, 3) + Integral(f, 7, 10)` ergibt $27 + 27 = 54$.

e) Rechteck minus die beiden Flächen aus d): $10 \cdot 21 - 54 = 156$.

:::
