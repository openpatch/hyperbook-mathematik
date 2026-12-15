---
name: "Hauptsatz der Differential- und Integralrechnung"
index: 3
lang: de
permaid: integral-hauptsatz
---

# Hauptsatz der Differential- und Integralrechnung

Beim Skizzieren hast du gesehen: Die Integralfunktion $I_a$ steigt, wo $f$ positiv ist, und fällt, wo $f$ negativ ist. Das legt eine kühne Vermutung nahe: Die **Steigung** von $I_a$ ist an jeder Stelle genau der **Funktionswert** von $f$. Wenn das stimmt, hängen Ableiten und Integrieren eng zusammen.

## Die Vermutung prüfen

Im Applet ist $f$ braun und die Integralfunktion $I_1$ blau. Verschiebe $x$ und vergleiche die Steigung der Tangente an $I_1$ mit dem Funktionswert $f(x)$.

:::jsxgraph{height="460" width="720" boundingbox="[-0.8,5.2,8.6,-4.8]" axis=true grid=false}

```js
var num = function (v) { return (Math.round(v * 100) / 100).toString().replace('.', ','); };
var f = function (x) { return 0.15 * (x - 1) * (x - 4) * (x - 7); };
var F = function (x) { return 0.15 * (x * x * x * x / 4 - 4 * x * x * x + 39 * x * x / 2 - 28 * x); };
var I = function (x) { return F(x) - F(1); };
board.create('functiongraph', [f, -0.8, 8.6], { strokeColor: '#9A6B2F', strokeWidth: 3 });
board.create('functiongraph', [I, -0.8, 8.6], { strokeColor: '#397b96', strokeWidth: 3 });
var dI = function (x) { return (I(x + 1e-4) - I(x - 1e-4)) / 2e-4; };
var X = board.create('glider', [2.5, 0, board.defaultAxes.x], { name: 'x', size: 5, color: '#333', label: { offset: [-4, -18] } });
var P = board.create('point', [function () { return X.X(); }, function () { return I(X.X()); }], {
  size: 4, color: '#397b96', withLabel: false, fixed: true
});
var Q = board.create('point', [function () { return X.X(); }, function () { return f(X.X()); }], {
  size: 4, color: '#9A6B2F', withLabel: false, fixed: true
});
board.create('line', [P, [function () { return X.X() + 1; }, function () { return I(X.X()) + dI(X.X()); }]], {
  strokeColor: '#397b96', dash: 2, strokeWidth: 2, fixed: true
});
board.create('segment', [X, Q], { strokeColor: '#9A6B2F', dash: 1, fixed: true });
board.create('text', [0.2, 4.6, function () {
  return 'Steigung der Tangente an I<sub>1</sub>: ' + num(dI(X.X())) + '&nbsp;&nbsp;&nbsp;f(x) = ' + num(f(X.X()));
}], { fontSize: 17, fixed: true });
board.create('text', [6.3, -4.2, '— f'], { fontSize: 15, fixed: true, strokeColor: '#9A6B2F' });
board.create('text', [7.3, -4.2, '— I<sub>1</sub>'], { fontSize: 15, fixed: true, strokeColor: '#397b96' });
```

:::

Die beiden Zahlen stimmen an jeder Stelle überein. Aber warum?

## Warum die Vermutung stimmt

Vergrößert man die obere Grenze von $x$ auf $x + h$, kommt ein schmaler Streifen Fläche dazu. Der Zuwachs der Integralfunktion ist genau diese Streifenfläche:

$$
I_a(x + h) - I_a(x) = \int_x^{x+h} f(t)\,dt
$$

<figure style="text-align:center;margin:1.2em 0;">
<svg viewBox="0 0 520 260" width="520" style="max-width:100%;height:auto;" role="img" aria-label="Graph von f. Zwischen x und x plus h ist ein schmaler Streifen unter dem Graphen markiert, der fast ein Rechteck mit der Höhe f von x ist.">
<path d="M 60 220 L 60.0 146.3 L 66.4 139.6 L 72.8 133.3 L 79.4 127.2 L 86.1 121.5 L 92.9 116.0 L 99.7 110.8 L 106.7 105.9 L 113.8 101.3 L 121.0 97.0 L 128.3 92.9 L 135.7 89.1 L 143.2 85.6 L 150.9 82.4 L 158.6 79.4 L 166.5 76.7 L 174.4 74.2 L 182.5 72.0 L 190.7 70.1 L 199.0 68.4 L 207.5 66.9 L 216.0 65.7 L 224.7 64.8 L 233.5 64.1 L 242.4 63.6 L 251.4 63.3 L 260 63.3 L 260 220 Z" fill="#397b96" fill-opacity="0.15"/>
<path d="M 260 220 L 260.1 63.3 L 262.4 63.3 L 264.7 63.4 L 267.1 63.4 L 269.4 63.5 L 271.7 63.6 L 274.1 63.7 L 276.4 63.8 L 278.8 63.9 L 281.2 64.1 L 283.5 64.2 L 285.9 64.4 L 288.3 64.6 L 290.7 64.8 L 293.1 65.0 L 295.5 65.2 L 298.0 65.4 L 300.4 65.7 L 302.8 65.9 L 305.3 66.2 L 307.7 66.5 L 310.2 66.8 L 312.7 67.1 L 315.2 67.5 L 317.7 67.8 L 320.1 68.2 L 322.7 68.5 L 325.2 68.9 L 327.7 69.3 L 330 69.7 L 330 220 Z" fill="#397b96" fill-opacity="0.4"/>
<rect x="260" y="63.3" width="70" height="156.7" fill="none" stroke="#397b96" stroke-width="2" stroke-dasharray="5 3"/>
<path d="M 40 170 C 140 40, 280 40, 480 110" fill="none" stroke="#9A6B2F" stroke-width="3"/>
<g stroke="currentColor" stroke-width="2"><line x1="30" y1="220" x2="500" y2="220"/></g>
<line x1="250" y1="63.3" x2="250" y2="220" stroke="currentColor" stroke-dasharray="4 4"/>
<g font-size="15" fill="currentColor" text-anchor="middle">
<text x="60" y="242">a</text><text x="260" y="242">x</text><text x="330" y="242">x + h</text>
<text x="160" y="190">I<tspan baseline-shift="sub" font-size="11">a</tspan>(x)</text>
<text x="295" y="160">≈ f(x)·h</text>
<text x="230" y="145">f(x)</text>
<text x="470" y="95" fill="#9A6B2F">f</text>
</g>
</svg>
<figcaption>Der Zuwachs von x bis x + h ist fast ein Rechteck mit Breite h und Höhe f(x).</figcaption>
</figure>

Ist $h$ klein, ändert sich $f$ im Streifen kaum. Der Streifen ist dann fast ein **Rechteck** mit der Breite $h$ und der Höhe $f(x)$:

$$
I_a(x + h) - I_a(x) \approx f(x) \cdot h \qquad\text{also}\qquad \frac{I_a(x + h) - I_a(x)}{h} \approx f(x)
$$

Links steht ein **Differenzenquotient** von $I_a$. Je kleiner $h$ wird, desto besser passt das Rechteck – und desto genauer stimmt die Näherung. Für $h \to 0$ wird aus dem Differenzenquotienten die Ableitung, und aus dem $\approx$ wird ein $=$:

$$
I_a'(x) = f(x)
$$

## Der Hauptsatz

:::snippet{#satz}

**Hauptsatz der Differential- und Integralrechnung**

Es sei $f$ eine stetige Funktion.

1. Jede Integralfunktion $I_a$ von $f$ ist eine Stammfunktion von $f$: $\quad I_a'(x) = f(x)$.

2. Ist $F$ irgendeine Stammfunktion von $f$, dann gilt

$$
\int_a^b f(x)\,dx = F(b) - F(a) = \big[F(x)\big]_a^b.
$$

:::

Der zweite Teil folgt aus dem ersten: $F$ und $I_a$ sind beide Stammfunktionen von $f$. Zwei Stammfunktionen unterscheiden sich nur um eine Konstante, also gilt $F(x) = I_a(x) + c$. Damit ist

$$
F(b) - F(a) = \big(I_a(b) + c\big) - \big(I_a(a) + c\big) = I_a(b) - 0 = \int_a^b f(x)\,dx.
$$

Die Konstante $c$ fällt heraus. Deshalb ist es egal, **welche** Stammfunktion du nimmst.

:::snippet{#beispiel}

Gesucht ist $\int_1^3 x^2\,dx$.

Eine Stammfunktion von $f(x) = x^2$ ist $F(x) = \frac{1}{3}x^3$, denn $F'(x) = x^2$.

$$
\int_1^3 x^2\,dx = \left[\tfrac{1}{3}x^3\right]_1^3 = \tfrac{1}{3} \cdot 27 - \tfrac{1}{3} \cdot 1 = \tfrac{26}{3} \approx 8{,}67
$$

Mit Unter- und Obersummen hätte das eine ganze Seite Rechnung gekostet.

:::

## Aufgaben

:::snippet{#aufgabe}

Bestimme die Ableitung, **ohne** das Integral auszurechnen.

:::

a) $I(x) = \int_0^x (t^3 - 2t)\,dt$

b) $I(x) = \int_5^x \sqrt{1 + t^2}\,dt$

c) $I'(2)$ für $I(x) = \int_{-1}^x (4t - t^2)\,dt$

:::protect{password="int-3-3-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Nach dem Hauptsatz ist die Ableitung einer Integralfunktion die Randfunktion – mit $x$ statt $t$.

a) $I'(x) = x^3 - 2x$

b) $I'(x) = \sqrt{1 + x^2}$. Für diese Randfunktion kennst du keine Stammfunktion – trotzdem kannst du die Ableitung sofort angeben.

c) $I'(x) = 4x - x^2$, also $I'(2) = 8 - 4 = 4$.

:::

:::snippet{#aufgabe}

Berechne mithilfe des Hauptsatzes.

:::

a) $\int_0^2 (x^3 + 1)\,dx$

b) $\int_{-1}^{1} (3x^2 - 2x)\,dx$

c) Erkläre an Teilaufgabe a), warum du statt $F(x) = \frac{1}{4}x^4 + x$ auch $G(x) = \frac{1}{4}x^4 + x + 100$ verwenden darfst.

:::protect{password="int-3-3-2" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) $\left[\frac{1}{4}x^4 + x\right]_0^2 = (4 + 2) - 0 = 6$

b) $\left[x^3 - x^2\right]_{-1}^{1} = (1 - 1) - (-1 - 1) = 2$

c) $G(2) - G(0) = (6 + 100) - (0 + 100) = 6$. Die 100 kommt in beiden Termen vor und hebt sich beim Subtrahieren auf.

:::

:::snippet{#brain}

Der Hauptsatz verbindet zwei Fragen, die auf den ersten Blick nichts miteinander zu tun haben: „Wie steil ist ein Graph?" (Differentialrechnung) und „Wie groß ist eine Fläche?" (Integralrechnung). Erkläre mit eigenen Worten an einem Sachbeispiel, etwa Geschwindigkeit und Weg, warum beide Fragen zusammengehören.

:::


:::protect{password="int-3-3-3" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Ein Beispiel: Ein Auto fährt mit der Geschwindigkeit $v(t)$. Die zurückgelegte Strecke $s(t)$ ist die Fläche unter dem Graphen von $v$ (Integralrechnung). Gleichzeitig ist die Geschwindigkeit die momentane Änderungsrate der Strecke, also die Steigung des Graphen von $s$ (Differentialrechnung). Strecke und Geschwindigkeit hängen also in beide Richtungen zusammen: $s' = v$ und $s(b) - s(a) = \int_a^b v(t)\,dt$. Genau das sagt der Hauptsatz.

:::
