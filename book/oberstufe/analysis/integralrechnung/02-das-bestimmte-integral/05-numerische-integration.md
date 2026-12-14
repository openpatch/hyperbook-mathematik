---
name: "Numerische Integration"
index: 5
lang: de
permaid: integral-numerisch
---

# Numerische Integration

Nicht immer kennt man einen Funktionsterm. Oft hat man nur **Messwerte**: die Geschwindigkeit alle zwei Sekunden, die Leistung einer Solaranlage jede Stunde. Dann kann man das Integral nicht exakt berechnen, aber sehr gut **annähern**. Zwei Verfahren sind besonders einfach.

## Mittensumme und Trapezsumme

<figure style="text-align:center;margin:1.2em 0;">
<svg viewBox="0 0 600 230" width="600" style="max-width:100%;height:auto;" role="img" aria-label="Links ein Rechteck, dessen Höhe der Funktionswert in der Mitte des Teilintervalls ist. Rechts ein Trapez, dessen schräge Seite die Funktionswerte an beiden Rändern verbindet.">
<g font-size="14" fill="currentColor" text-anchor="middle">
<text x="150" y="20" font-weight="bold">Mittensumme</text>
<text x="450" y="20" font-weight="bold">Trapezsumme</text>
</g>
<rect x="80" y="75" width="140" height="115" fill="#397b96" fill-opacity="0.3" stroke="#397b96" stroke-width="2"/>
<path d="M 60 150 Q 150 40 240 70" fill="none" stroke="#9A6B2F" stroke-width="3"/>
<line x1="150" y1="190" x2="150" y2="75" stroke="currentColor" stroke-dasharray="4 4"/>
<circle cx="150" cy="75" r="4" fill="#397b96"/>
<polygon points="380,190 380,127 520,65 520,190" fill="#397b96" fill-opacity="0.3" stroke="#397b96" stroke-width="2"/>
<path d="M 360 150 Q 450 40 540 70" fill="none" stroke="#9A6B2F" stroke-width="3"/>
<circle cx="380" cy="127" r="4" fill="#397b96"/><circle cx="520" cy="65" r="4" fill="#397b96"/>
<g stroke="currentColor" stroke-width="2"><line x1="40" y1="190" x2="260" y2="190"/><line x1="340" y1="190" x2="560" y2="190"/></g>
<g font-size="14" fill="currentColor" text-anchor="middle">
<text x="80" y="210">a</text><text x="150" y="210">m</text><text x="220" y="210">b</text>
<text x="380" y="210">a</text><text x="520" y="210">b</text>
<text x="150" y="140">f(m)·(b − a)</text>
<text x="450" y="160">½(f(a) + f(b))·(b − a)</text>
</g>
</svg>
<figcaption>Ein Streifen der Mittensumme (links) und der Trapezsumme (rechts)</figcaption>
</figure>

:::snippet{#definition}

Das Intervall $[a; b]$ wird in $n$ gleich breite Streifen der Breite $\Delta x = \frac{b - a}{n}$ geteilt. Die Teilpunkte heißen $x_0 = a, x_1, \ldots, x_n = b$.

**Mittensumme:** Jeder Streifen ist ein Rechteck. Seine Höhe ist der Funktionswert in der Mitte $m_i$ des Streifens.

$$
M_n = \Delta x \cdot \big(f(m_1) + f(m_2) + \ldots + f(m_n)\big)
$$

**Trapezsumme:** Jeder Streifen ist ein Trapez. Die schräge Seite verbindet die Funktionswerte an den Rändern.

$$
T_n = \Delta x \cdot \left(\tfrac{1}{2}f(x_0) + f(x_1) + \ldots + f(x_{n-1}) + \tfrac{1}{2}f(x_n)\right)
$$

:::

:::snippet{#beispiel}

Gesucht ist ein Näherungswert für $\int_0^2 x^2\,dx$ mit $n = 2$ Streifen, also $\Delta x = 1$.

- Mittensumme: Die Mitten sind $0{,}5$ und $1{,}5$. $M_2 = 1 \cdot (0{,}25 + 2{,}25) = 2{,}5$
- Trapezsumme: Die Teilpunkte sind $0$, $1$ und $2$. $T_2 = 1 \cdot \left(\tfrac{1}{2} \cdot 0 + 1 + \tfrac{1}{2} \cdot 4\right) = 3$

Der exakte Wert ist $\frac{8}{3} \approx 2{,}67$. Die Mittensumme liegt um etwa 0,17 darunter, die Trapezsumme um etwa 0,33 darüber.

:::

## Ausprobieren

Das Applet nähert $\int_0^1 \frac{4}{1 + x^2}\,dx$ an. Dieses Integral hat einen besonderen Wert: Es ist genau $\pi$. Verändere die Anzahl $n$ der Streifen und schalte zwischen den Verfahren um.

:::jsxgraph{height="460" width="720" boundingbox="[-0.12,4.9,1.15,-0.45]" axis=true grid=false}

```js
var f = function (x) { return 4 / (1 + x * x); };
var num = function (v) { return v.toFixed(5).replace('.', ','); };
var n = board.create('slider', [[0.05, 4.6], [0.45, 4.6], [1, 2, 20]], {
  name: 'n', snapWidth: 1, precision: 0,
  strokeColor: '#397b96', fillColor: '#397b96', highline: { strokeColor: '#397b96' }
});
var trapez = board.create('checkbox', [0.62, 4.6, ' Trapeze statt Rechtecke'], { fixed: true });
var strips = board.create('curve', [[0], [0]], {
  strokeColor: '#397b96', strokeWidth: 1.5, fillColor: '#397b96', fillOpacity: 0.3
});
strips.updateDataArray = function () {
  var k = Math.round(n.Value()), dx = 1 / k, i, x0, x1, h;
  this.dataX = []; this.dataY = [];
  for (i = 0; i < k; i++) {
    x0 = i * dx; x1 = x0 + dx;
    if (trapez.Value()) {
      this.dataX.push(x0, x0, x1, x1, x0);
      this.dataY.push(0, f(x0), f(x1), 0, 0);
    } else {
      h = f(x0 + dx / 2);
      this.dataX.push(x0, x0, x1, x1, x0);
      this.dataY.push(0, h, h, 0, 0);
    }
    this.dataX.push(NaN); this.dataY.push(NaN);
  }
};
board.create('functiongraph', [f, -0.05, 1.1], { strokeColor: '#9A6B2F', strokeWidth: 3 });
var wert = function () {
  var k = Math.round(n.Value()), dx = 1 / k, s = 0, i;
  for (i = 0; i < k; i++) {
    s += trapez.Value() ? (f(i * dx) + f((i + 1) * dx)) / 2 : f((i + 0.5) * dx);
  }
  return s * dx;
};
board.create('text', [0.55, 4.15, function () {
  return (trapez.Value() ? 'T' : 'M') + '<sub>' + Math.round(n.Value()) + '</sub> = ' + num(wert());
}], { fontSize: 17, fixed: true, strokeColor: '#397b96' });
board.create('text', [0.55, 3.85, function () {
  return 'Abweichung von π: ' + num(wert() - Math.PI);
}], { fontSize: 15, fixed: true });
```

:::

:::snippet{#aufgabe}

Untersuche die beiden Verfahren mit dem Applet.

:::

a) Bestimme für jedes Verfahren, wie viele Streifen man mindestens braucht, damit die Abweichung von $\pi$ kleiner als 0,001 ist.

b) Verdopple $n$ mehrmals (2, 4, 8, 16) und beobachte die Abweichung. Um welchen Faktor wird sie jeweils ungefähr kleiner?

c) Vergleiche die Vorzeichen der Abweichungen. Erkläre mit der Form des Graphen, warum die Trapezsumme hier zu klein ist.

:::protect{password="int-2-5-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) Die Mittensumme braucht mindestens **10** Streifen ($M_{10} \approx 3{,}14243$, Abweichung $0{,}00083$). Die Trapezsumme braucht mindestens **13** Streifen ($T_{13} \approx 3{,}14061$, Abweichung $-0{,}00099$).

b) Bei jeder Verdopplung wird die Abweichung ungefähr **viermal** kleiner. Beide Verfahren sind also schon mit wenigen Streifen sehr genau.

c) Die Mittensumme ist zu groß, die Trapezsumme zu klein, und die Abweichung der Trapezsumme ist etwa doppelt so groß. Der Graph ist im Intervall überwiegend **rechtsgekrümmt** (nach unten gewölbt). Die schrägen Trapezseiten verlaufen dann **unterhalb** des Graphen – es fehlt immer ein kleines Stück Fläche.

:::

## Messwerte auswerten

:::snippet{#aufgabe}

Bei einem Sprint wird alle zwei Sekunden die Geschwindigkeit einer Läuferin gemessen.

| $t$ in s | 0 | 2 | 4 | 6 | 8 | 10 |
| --- | --- | --- | --- | --- | --- | --- |
| $v$ in $\frac{\text{m}}{\text{s}}$ | 0 | 4 | 6 | 7 | 7,5 | 7,5 |

:::

a) Begründe, warum du hier keine Stammfunktion verwenden kannst.

b) Bestimme mit der Trapezsumme einen Näherungswert für die Strecke, die die Läuferin in den 10 Sekunden zurücklegt.

c) Kann man hier auch die Mittensumme verwenden? Begründe.

:::protect{password="int-2-5-2" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) Es gibt keinen Funktionsterm, nur einzelne Messwerte.

b) Mit $\Delta t = 2$:

$$
T_5 = 2 \cdot \left(\tfrac{1}{2} \cdot 0 + 4 + 6 + 7 + 7{,}5 + \tfrac{1}{2} \cdot 7{,}5\right) = 2 \cdot 28{,}25 = 56{,}5
$$

Die Läuferin legt etwa 56,5 m zurück.

c) Mit Streifen der Breite 2 nicht, denn in den Mitten (bei 1 s, 3 s, …) wurde nicht gemessen. Mit Streifen der Breite 4 wären 2 s und 6 s die Mitten der Abschnitte von 0 bis 8 s – dann fehlt aber der Abschnitt von 8 bis 10 s.

:::

## Integrale mit GeoGebra annähern

GeoGebra kennt für beide Verfahren eigene Befehle. Bei `Rechtecksumme` gibt die letzte Zahl an, wo im Streifen die Höhe abgelesen wird: `0.5` bedeutet in der Mitte. Damit kannst du jede Näherung schnell überprüfen.

```
f(x) = 4 / (1 + x^2)
Trapezsumme(f, 0, 1, 10)
Rechtecksumme(f, 0, 1, 10, 0.5)
Integral(f, 0, 1)
```

::geogebra{showToolBar showAlgebraInput algebraInputPosition="bottom" enableUndoRedo showZoomButtons width="800" id="integral-numerisch-ggb"}
