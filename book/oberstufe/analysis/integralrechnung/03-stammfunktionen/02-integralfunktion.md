---
name: "Integralfunktionen skizzieren"
index: 2
lang: de
permaid: integral-integralfunktion
---

# Integralfunktionen skizzieren

Auf der letzten Seite hast du die Fläche unter $f(x) = x^2$ von einer festen Grenze $a$ bis zu einer **beweglichen** Grenze $x$ betrachtet. Dabei ist eine neue Funktion entstanden. Solche Funktionen heißen Integralfunktionen.

:::snippet{#definition}

Es sei $f$ eine Funktion und $a$ eine feste Zahl. Die Funktion

$$
I_a(x) = \int_a^x f(t)\,dt
$$

heißt **Integralfunktion** von $f$ zur unteren Grenze $a$. Die Funktion $f$ heißt dann auch **Randfunktion**.

Die Integrationsvariable heißt hier $t$, weil $x$ schon für die obere Grenze vergeben ist.

:::

Der Wert $I_a(x)$ ist die orientierte Fläche zwischen dem Graphen von $f$ und der x-Achse von $a$ bis $x$. Liegt $x$ links von $a$, zählt die Fläche mit umgekehrtem Vorzeichen.

## Ausprobieren

Ziehe die vier Punkte, um die Randfunktion $f$ zu verändern. Verschiebe die untere Grenze $a$ und die obere Grenze $x$ auf der x-Achse. Der blaue Graph ist die Integralfunktion $I_a$.

:::jsxgraph{height="480" width="720" boundingbox="[-0.8,5.2,8.6,-4.8]" axis=true grid=false}

```js
var num = function (v) { return (Math.round(v * 100) / 100).toString().replace('.', ','); };
var simpson = function (g, a, b) {
  var n = 200, h = (b - a) / n, s = g(a) + g(b), i;
  for (i = 1; i < n; i++) { s += (i % 2 ? 4 : 2) * g(a + i * h); }
  return s * h / 3;
};
var opt = { size: 4, color: '#9A6B2F', withLabel: false };
var p = [
  board.create('point', [1, 0], opt), board.create('point', [3, 1.2], opt),
  board.create('point', [5, -1.2], opt), board.create('point', [7, 0], opt)
];
var f = JXG.Math.Numerics.lagrangePolynomial(p);
var xAxis = board.defaultAxes.x;
var A = board.create('glider', [0.5, 0, xAxis], { name: 'a', size: 5, color: '#333', label: { offset: [-4, -18] } });
var X = board.create('glider', [5.5, 0, xAxis], { name: 'x', size: 5, color: '#397b96', label: { offset: [-4, -18] } });
var area = board.create('curve', [[0], [0]], { strokeWidth: 0, fillColor: '#397b96', fillOpacity: 0.25 });
area.updateDataArray = function () {
  var a = A.X(), b = X.X(), lo = Math.min(a, b), hi = Math.max(a, b), k, t;
  this.dataX = [lo]; this.dataY = [0];
  for (k = 0; k <= 80; k++) { t = lo + (hi - lo) * k / 80; this.dataX.push(t); this.dataY.push(f(t)); }
  this.dataX.push(hi); this.dataY.push(0);
};
board.create('functiongraph', [f, -0.8, 8.6], { strokeColor: '#9A6B2F', strokeWidth: 3 });
var I = function (x) { return simpson(f, A.X(), x); };
board.create('functiongraph', [I, -0.8, 8.6], { strokeColor: '#397b96', strokeWidth: 3 });
board.create('point', [function () { return X.X(); }, function () { return I(X.X()); }], {
  size: 4, color: '#397b96', fixed: true, withLabel: false
});
board.create('segment', [X, [function () { return X.X(); }, function () { return I(X.X()); }]], {
  strokeColor: '#397b96', dash: 2, fixed: true
});
board.create('text', [0.2, 4.6, function () {
  return 'I<sub>a</sub>(x) = ' + num(I(X.X())) + '&nbsp;&nbsp;&nbsp;f(x) = ' + num(f(X.X()));
}], { fontSize: 17, fixed: true });
board.create('text', [6.3, 4.6, '— f'], { fontSize: 15, fixed: true, strokeColor: '#9A6B2F' });
board.create('text', [7.3, 4.6, '— I<sub>a</sub>'], { fontSize: 15, fixed: true, strokeColor: '#397b96' });
```

:::

:::snippet{#aufgabe}

Untersuche den Zusammenhang zwischen $f$ und $I_a$ mit dem Applet.

:::

a) Welchen Wert hat $I_a$ an der Stelle $a$? Begründe.

b) Wo **steigt** der Graph von $I_a$, wo **fällt** er? Vergleiche mit dem Vorzeichen von $f$.

c) Was passiert mit $I_a$ an einer Nullstelle von $f$, an der $f$ das Vorzeichen wechselt?

d) Verschiebe nur $a$. Wie verändert sich der Graph von $I_a$?

:::protect{password="int-3-2-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) $I_a(a) = 0$, denn von $a$ bis $a$ gibt es keine Fläche.

b) Wo $f$ positiv ist, kommt beim Vergrößern von $x$ Fläche **dazu**: $I_a$ steigt. Wo $f$ negativ ist, wird Fläche **abgezogen**: $I_a$ fällt.

c) Wechselt $f$ von $+$ nach $-$, hört $I_a$ auf zu steigen und beginnt zu fallen: $I_a$ hat dort einen **Hochpunkt**. Wechselt $f$ von $-$ nach $+$, hat $I_a$ einen **Tiefpunkt**.

d) Der Graph wird nur **nach oben oder unten verschoben**. Seine Form bleibt gleich, denn er steigt und fällt an denselben Stellen. Die Nullstelle bei $x = a$ wandert mit.

:::

## Regeln zum Skizzieren

:::snippet{#satz}

Für eine Integralfunktion $I_a$ der Randfunktion $f$ gilt:

| Randfunktion $f$ | Integralfunktion $I_a$ |
| --- | --- |
| $f(x) > 0$ | $I_a$ steigt |
| $f(x) < 0$ | $I_a$ fällt |
| Nullstelle mit Vorzeichenwechsel von $+$ nach $-$ | Hochpunkt |
| Nullstelle mit Vorzeichenwechsel von $-$ nach $+$ | Tiefpunkt |
| Hochpunkt oder Tiefpunkt | Wendepunkt |
| an der Stelle $a$ | Nullstelle: $I_a(a) = 0$ |

:::

Diese Tabelle kennst du schon – von der Ableitung, nur in umgekehrter Richtung: Dort war $f$ die Funktion und $f'$ ihre Steigung. Hier ist $f$ die **Steigung** von $I_a$. Warum das so ist, klärt die nächste Seite.

:::snippet{#beispiel}

Gegeben ist der Graph der Randfunktion $f$. Skizziere die Integralfunktion $I_0$.

<figure style="text-align:center;margin:1.2em 0;">
<svg viewBox="0 0 540 310" width="540" style="max-width:100%;height:auto;" role="img" aria-label="Graph von f: Strecke von (0|2) nach (2|0), weiter nach (4|−2), waagerecht bis (5|−2), dann Strecke bis (6|0)"><g stroke="currentColor" stroke-width="1" opacity="0.2"><line x1="130" y1="50.0" x2="130" y2="290.0"/><line x1="200" y1="50.0" x2="200" y2="290.0"/><line x1="270" y1="50.0" x2="270" y2="290.0"/><line x1="340" y1="50.0" x2="340" y2="290.0"/><line x1="410" y1="50.0" x2="410" y2="290.0"/><line x1="480" y1="50.0" x2="480" y2="290.0"/><line x1="60" y1="270" x2="515.0" y2="270"/><line x1="60" y1="230" x2="515.0" y2="230"/><line x1="60" y1="190" x2="515.0" y2="190"/><line x1="60" y1="110" x2="515.0" y2="110"/><line x1="60" y1="70" x2="515.0" y2="70"/></g><g stroke="currentColor" stroke-width="2"><line x1="50" y1="150" x2="522" y2="150"/><line x1="60" y1="294" x2="60" y2="42"/></g><g font-size="13" fill="currentColor" text-anchor="middle"><text x="130" y="166">1</text><text x="200" y="166">2</text><text x="270" y="166">3</text><text x="340" y="166">4</text><text x="410" y="166">5</text><text x="480" y="166">6</text></g><g font-size="13" fill="currentColor" text-anchor="end"><text x="54" y="274">−3</text><text x="54" y="234">−2</text><text x="54" y="194">−1</text><text x="54" y="114">1</text><text x="54" y="74">2</text><text x="522.0" y="140">x</text><text x="100" y="42.0">f(x)</text></g><polyline points="60,70 200,150 340,230 410,230 480,150" fill="none" stroke="#9A6B2F" stroke-width="3"/></svg>
<figcaption>Graph der Randfunktion f</figcaption>
</figure>

1. **Startpunkt:** $I_0(0) = 0$.
2. **Steigen und Fallen:** Auf $[0; 2]$ ist $f > 0$, also steigt $I_0$. Ab $x = 2$ ist $f < 0$, also fällt $I_0$.
3. **Extrempunkte:** Bei $x = 2$ wechselt $f$ von $+$ nach $-$: Hochpunkt.
4. **Werte aus Flächen:** $I_0(2)$ ist die Dreiecksfläche $\frac{1}{2} \cdot 2 \cdot 2 = 2$. Von 2 bis 4 kommt ein gleich großes Dreieck unter der Achse dazu: $I_0(4) = 0$. Das Rechteck von 4 bis 5 zieht 2 ab: $I_0(5) = -2$. Das letzte Dreieck zieht 1 ab: $I_0(6) = -3$.
5. **Krümmung:** Wo $f$ fällt, ist $I_0$ rechtsgekrümmt; wo $f$ konstant ist, ist $I_0$ eine Gerade; wo $f$ steigt, ist $I_0$ linksgekrümmt.

<figure style="text-align:center;margin:1.2em 0;">
<svg viewBox="0 0 540 310" width="540" style="max-width:100%;height:auto;" role="img" aria-label="Graph der Integralfunktion: steigt von (0|0) bis zum Hochpunkt (2|2), fällt durch (4|0) und (5|−2) bis (6|−3)"><g stroke="currentColor" stroke-width="1" opacity="0.2"><line x1="130" y1="50.0" x2="130" y2="290.0"/><line x1="200" y1="50.0" x2="200" y2="290.0"/><line x1="270" y1="50.0" x2="270" y2="290.0"/><line x1="340" y1="50.0" x2="340" y2="290.0"/><line x1="410" y1="50.0" x2="410" y2="290.0"/><line x1="480" y1="50.0" x2="480" y2="290.0"/><line x1="60" y1="270" x2="515.0" y2="270"/><line x1="60" y1="230" x2="515.0" y2="230"/><line x1="60" y1="190" x2="515.0" y2="190"/><line x1="60" y1="110" x2="515.0" y2="110"/><line x1="60" y1="70" x2="515.0" y2="70"/></g><g stroke="currentColor" stroke-width="2"><line x1="50" y1="150" x2="522" y2="150"/><line x1="60" y1="294" x2="60" y2="42"/></g><g font-size="13" fill="currentColor" text-anchor="middle"><text x="130" y="166">1</text><text x="200" y="166">2</text><text x="270" y="166">3</text><text x="340" y="166">4</text><text x="410" y="166">5</text><text x="480" y="166">6</text></g><g font-size="13" fill="currentColor" text-anchor="end"><text x="54" y="274">−3</text><text x="54" y="234">−2</text><text x="54" y="194">−1</text><text x="54" y="114">1</text><text x="54" y="74">2</text><text x="522.0" y="140">x</text><text x="100" y="42.0">I₀(x)</text></g><polyline points="60,70 60,70 200,150 340,230 410,230 480,150" fill="none" stroke="#9A6B2F" stroke-width="2" opacity="0.4"/><polyline points="60.0,150.0 63.5,146.1 67.0,142.2 70.5,138.4 74.0,134.8 77.5,131.2 81.0,127.8 84.5,124.5 88.0,121.2 91.5,118.0 95.0,115.0 98.5,112.0 102.0,109.2 105.5,106.4 109.0,103.8 112.5,101.2 116.0,98.8 119.5,96.4 123.0,94.2 126.5,92.0 130.0,90.0 133.5,88.0 137.0,86.2 140.5,84.4 144.0,82.8 147.5,81.2 151.0,79.8 154.5,78.5 158.0,77.2 161.5,76.0 165.0,75.0 168.5,74.0 172.0,73.2 175.5,72.5 179.0,71.8 182.5,71.2 186.0,70.8 189.5,70.5 193.0,70.2 196.5,70.0 200.0,70.0 203.5,70.0 207.0,70.2 210.5,70.5 214.0,70.8 217.5,71.2 221.0,71.8 224.5,72.5 228.0,73.2 231.5,74.0 235.0,75.0 238.5,76.1 242.0,77.2 245.5,78.5 249.0,79.8 252.5,81.2 256.0,82.8 259.5,84.5 263.0,86.2 266.5,88.1 270.0,90.0 273.5,92.1 277.0,94.2 280.5,96.5 284.0,98.8 287.5,101.2 291.0,103.8 294.5,106.5 298.0,109.2 301.5,112.1 305.0,115.0 308.5,118.1 312.0,121.2 315.5,124.5 319.0,127.8 322.5,131.2 326.0,134.8 329.5,138.5 333.0,142.2 336.5,146.1 340.0,150.0 343.5,154.0 347.0,158.0 350.5,162.0 354.0,166.0 357.5,170.0 361.0,174.0 364.5,178.0 368.0,182.0 371.5,186.0 375.0,190.0 378.5,194.0 382.0,198.0 385.5,202.0 389.0,206.0 392.5,210.0 396.0,214.0 399.5,218.0 403.0,222.0 406.5,226.0 410.0,230.0 413.5,233.9 417.0,237.6 420.5,241.1 424.0,244.4 427.5,247.5 431.0,250.4 434.5,253.1 438.0,255.6 441.5,257.9 445.0,260.0 448.5,261.9 452.0,263.6 455.5,265.1 459.0,266.4 462.5,267.5 466.0,268.4 469.5,269.1 473.0,269.6 476.5,269.9 480.0,270.0" fill="none" stroke="#397b96" stroke-width="3"/><circle cx="60" cy="150.0" r="4" fill="#397b96"/><circle cx="200" cy="70.0" r="4" fill="#397b96"/><circle cx="340" cy="150.0" r="4" fill="#397b96"/><circle cx="410" cy="230" r="4" fill="#397b96"/><circle cx="480" cy="270" r="4" fill="#397b96"/></svg>
<figcaption>Graph der Integralfunktion I₀ (blau), dahinter f</figcaption>
</figure>

:::

:::snippet{#aufgabe}

Skizziere zum Graphen der Randfunktion $f$ aus dem Beispiel die Integralfunktion $I_2$.

:::

a) Bestimme $I_2(0)$, $I_2(2)$, $I_2(4)$, $I_2(5)$ und $I_2(6)$.

b) Vergleiche den Graphen von $I_2$ mit dem von $I_0$. Begründe den Zusammenhang.

:::protect{password="int-3-2-2" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) $I_2(2) = 0$. Von 2 nach links bis 0 liegt das Dreieck mit Fläche 2 über der Achse. Weil man rückwärts integriert, zählt es negativ: $I_2(0) = -2$. Weiter: $I_2(4) = -2$, $I_2(5) = -4$, $I_2(6) = -5$.

b) Der Graph von $I_2$ ist der Graph von $I_0$, um 2 nach unten verschoben: $I_2(x) = I_0(x) - 2$. Denn $I_0(x) = \int_0^2 f(t)\,dt + \int_2^x f(t)\,dt = 2 + I_2(x)$.

:::

:::snippet{#aufgabe}

Prüfe dich.

:::

:::multievent

Die Randfunktion $f$ hat bei $x = 3$ eine Nullstelle, an der sie von $-$ nach $+$ wechselt. Dann hat $I_a$ bei $x = 3$ einen {A{Hochpunkt|!Tiefpunkt|Wendepunkt}}.

Die Randfunktion $f$ hat bei $x = 1$ einen Hochpunkt. Dann hat $I_a$ bei $x = 1$ einen {A{Hochpunkt|Tiefpunkt|!Wendepunkt}}.

Auf dem Intervall $[2; 5]$ ist $f$ negativ. Dann ist $I_a$ dort {A{steigend|!fallend|konstant}}.

$I_4(4) =$ {z{0}}

:::
