---
name: 💡 Einführung
lang: de
index: 0
---

# Winkel zwischen Vektoren

## Vom Skalarprodukt zum Winkel

Du weißt bereits, wie man das Skalarprodukt zweier Vektoren berechnet. Nun lernst du, wie du mithilfe des Skalarprodukts den Winkel zwischen zwei Vektoren bestimmen kannst.

:::jsxgraph{height="500" width="600" boundingbox="[-8,8,8,-8]" axis=false grid=false}

```js
// 3D Visualisierung für Winkel zwischen Vektoren
var view = board.create('view3d',
    [[-6, -3], [8, 8],
    [[-5, 5], [-5, 5], [-5, 5]]],
    {});

// Koordinatenachsen
var xAxis = view.create('line3d', [[0,0,0], [4,0,0]], {strokeColor: 'red', strokeWidth: 2});
var yAxis = view.create('line3d', [[0,0,0], [0,4,0]], {strokeColor: 'green', strokeWidth: 2});
var zAxis = view.create('line3d', [[0,0,0], [0,0,4]], {strokeColor: 'blue', strokeWidth: 2});

// Ursprung
var origin = view.create('point3d', [0,0,0], {name: 'O', size: 4, strokeColor: 'black'});

// Vektoren a und b
var vectorA = view.create('line3d', [[0,0,0], [3,0,0]], {strokeColor: 'red', strokeWidth: 4, lastArrow: true});
var vectorB = view.create('line3d', [[0,0,0], [0,4,0]], {strokeColor: 'green', strokeWidth: 4, lastArrow: true});

// Endpunkte der Vektoren
var pointA = view.create('point3d', [3,0,0], {name: 'A(3,0,0)', size: 6, strokeColor: 'red'});
var pointB = view.create('point3d', [0,4,0], {name: 'B(0,4,0)', size: 6, strokeColor: 'green'});

// Winkel-Bogen (vereinfacht als Linie zwischen den Endpunkten)
var angleLine = view.create('line3d', [[3,0,0], [0,4,0]], {strokeColor: 'purple', strokeWidth: 2, dash: 2});

// Beschriftungen
view.create('text3d', [[1.5,0,0.5], 'a⃗'], {fontSize: 16, strokeColor: 'red'});
view.create('text3d', [[0,2,0.5], 'b⃗'], {fontSize: 16, strokeColor: 'green'});
view.create('text3d', [[1.5,2,0], 'α = 90°'], {fontSize: 14, strokeColor: 'purple'});
```

:::

## Forschungsauftrag

Betrachte die beiden Vektoren $$ \vec{a} = \begin{pmatrix}3\\0\\0\end{pmatrix} $$ und $$ \vec{b} = \begin{pmatrix}0\\4\\0\end{pmatrix} $$.

1. Zeichne die Vektoren in ein Koordinatensystem. Welchen Winkel schließen sie ein?

:::protect{password="ageo-07-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Die Vektoren stehen senkrecht aufeinander. Der eingeschlossene Winkel beträgt 90°.

:::

2. Berechne das Skalarprodukt $$ \vec{a} \cdot \vec{b} $$.

:::protect{password="ageo-07-2" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

$$ \vec{a} \cdot \vec{b} = 3 \cdot 0 + 0 \cdot 4 + 0 \cdot 0 = 0 $$

:::

3. Was fällt dir bei orthogonalen (senkrechten) Vektoren und ihrem Skalarprodukt auf?

:::protect{password="ageo-07-3" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Wenn zwei Vektoren orthogonal sind, ist ihr Skalarprodukt null.

:::

## Geometrische Bedeutung des Skalarprodukts

:::snippet{#definition}

Das **Skalarprodukt** zweier Vektoren $\vec{a}$ und $\vec{b}$ kann auch geometrisch interpretiert werden:

$$ \vec{a} \cdot \vec{b} = |\vec{a}| \cdot |\vec{b}| \cdot \cos(\alpha) $$

wobei $\alpha$ der Winkel zwischen den beiden Vektoren ist.

:::

## Herleitung der Winkelformel

Aus der geometrischen Interpretation des Skalarprodukts folgt:

:::snippet{#satz}

Der **Winkel** $\alpha$ zwischen zwei Vektoren $\vec{a}$ und $\vec{b}$ wird berechnet durch:

$$ \cos(\alpha) = \frac{\vec{a} \cdot \vec{b}}{|\vec{a}| \cdot |\vec{b}|} $$

und somit:

$$ \alpha = \arccos\left(\frac{\vec{a} \cdot \vec{b}}{|\vec{a}| \cdot |\vec{b}|}\right) $$

:::

### Beispiel

:::snippet{#beispiel}

Bestimme den Winkel zwischen $$ \vec{u} = \begin{pmatrix}1\\1\\0\end{pmatrix} $$ und $$ \vec{v} = \begin{pmatrix}1\\0\\1\end{pmatrix} $$.

1. Skalarprodukt: $$ \vec{u} \cdot \vec{v} = 1 \cdot 1 + 1 \cdot 0 + 0 \cdot 1 = 1 $$

2. Beträge: $$ |\vec{u}| = \sqrt{1^2 + 1^2 + 0^2} = \sqrt{2} $$
   $$ |\vec{v}| = \sqrt{1^2 + 0^2 + 1^2} = \sqrt{2} $$

3. Cosinus: $$ \cos(\alpha) = \frac{1}{\sqrt{2} \cdot \sqrt{2}} = \frac{1}{2} $$

4. Winkel: $$ \alpha = \arccos\left(\frac{1}{2}\right) = 60° $$

:::

## Spezialfälle

:::snippet{#merken}

**Spezielle Winkel**:
- $\alpha = 0°$: Vektoren zeigen in dieselbe Richtung (parallel)
- $\alpha = 90°$: Vektoren sind orthogonal (senkrecht)
- $\alpha = 180°$: Vektoren zeigen in entgegengesetzte Richtungen (antiparallel)

:::

### Forschungsauftrag: Spezialfälle untersuchen

Überprüfe die folgenden Aussagen:

1. Wenn $\vec{a} \cdot \vec{b} = |\vec{a}| \cdot |\vec{b}|$, dann ist $\alpha = 0°$.

:::protect{password="ageo-07-4" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

$$ \cos(\alpha) = \frac{\vec{a} \cdot \vec{b}}{|\vec{a}| \cdot |\vec{b}|} = \frac{|\vec{a}| \cdot |\vec{b}|}{|\vec{a}| \cdot |\vec{b}|} = 1 $$

$$ \alpha = \arccos(1) = 0° $$

Die Aussage ist richtig.

:::

2. Wenn $\vec{a} \cdot \vec{b} = 0$, dann ist $\alpha = 90°$.

:::protect{password="ageo-07-5" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

$$ \cos(\alpha) = \frac{\vec{a} \cdot \vec{b}}{|\vec{a}| \cdot |\vec{b}|} = \frac{0}{|\vec{a}| \cdot |\vec{b}|} = 0 $$

$$ \alpha = \arccos(0) = 90° $$

Die Aussage ist richtig.

:::

3. Wenn $\vec{a} \cdot \vec{b} = -|\vec{a}| \cdot |\vec{b}|$, dann ist $\alpha = 180°$.

:::protect{password="ageo-07-6" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

$$ \cos(\alpha) = \frac{\vec{a} \cdot \vec{b}}{|\vec{a}| \cdot |\vec{b}|} = \frac{-|\vec{a}| \cdot |\vec{b}|}{|\vec{a}| \cdot |\vec{b}|} = -1 $$

$$ \alpha = \arccos(-1) = 180° $$

Die Aussage ist richtig.

:::