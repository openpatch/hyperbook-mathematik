---
name: "Stammfunktionen mit GeoGebra bestimmen"
index: 6
lang: de
permaid: integral-stammfunktion-geogebra
---

# Stammfunktionen mit GeoGebra bestimmen

In dieser Übung lernst du, wie du Stammfunktionen mit GeoGebra bestimmen kannst und überprüfst diese durch händisches Differenzieren.

## GeoGebra-Befehl

In GeoGebra müssen wir zunächst die Funktion eingeben. Danach können wir mit dem folgenden Befehl die Stammfunktion für ein unbestimmtes Integral berechnen:

```
Integral[f]
```

So sieht das für $f(x) = x^2$ aus:

```
f(x) = x^2

Integral[f]
```

:::geogebra{showToolBar showAlgebraInput algebraInputPosition="bottom" width=800 height=600 enableUndoRedo showMenuBar enableFileFeatures showZoomButtons}

f(x) = x^2
Integral[f]

:::

## Übung

:::snippet{#aufgabe}

Bestimme die Stammfunktionen der Funktionen in der Tabelle mit GeoGebra. Übertrage die Tabelle in dein Heft und fülle sie aus.

:::

a) Bestimme jeweils eine Stammfunktion mit GeoGebra.

b) Mache jeweils durch Ableiten per Hand die Probe, ob $F'(x) = f(x)$ gilt.

|     Funktion f(x)      |           Stammfunktion F(x)            |    Probe    |
| :--------------------: | :-------------------------------------: | :---------: |
|       $f(x) = x$       | $F(x) = \int{x \ dx} = \frac{x^2}{2} + c$ | $F'(x) = x$ |
|       $f(x) = 1$       |                                         |             |
|       $f(x) = 3$       |                                         |             |
|      $f(x) = 3x$       |                                         |             |
|      $f(x) = x+2$      |                                         |             |
|   $f(x) =  \sqrt{x}$   |                                         |             |
| $f(x) = \frac{1}{x^2}$ |                                         |             |
|   $f(x) = \sin{(x)}$   |                                         |             |

:::protect{password="int-3-6-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

| Funktion $f(x)$ | Stammfunktion $F(x)$ |
| :---: | :---: |
| $x$ | $\frac{1}{2}x^2 + c$ |
| $1$ | $x + c$ |
| $3$ | $3x + c$ |
| $3x$ | $\frac{3}{2}x^2 + c$ |
| $x + 2$ | $\frac{1}{2}x^2 + 2x + c$ |
| $\sqrt{x}$ | $\frac{2}{3}x^{\frac{3}{2}} + c = \frac{2}{3}x\sqrt{x} + c$ |
| $\frac{1}{x^2}$ | $-\frac{1}{x} + c$ |
| $\sin(x)$ | $-\cos(x) + c$ |

GeoGebra gibt die Stammfunktion ohne $+\,c$ aus.

:::
