---
name: "Eigenschaften des Integrals"
index: 8
lang: de
permaid: integral-eigenschaften
---

# Eigenschaften des Integrals

Mit dem Hauptsatz lassen sich einige Rechenregeln für Integrale sofort begründen. Sie sparen Rechenarbeit und helfen, wenn man nur einzelne Integralwerte kennt, aber keinen Funktionsterm.

## Intervalle zusammensetzen

Verschiebe die Grenzen $a$, $b$ und $c$. Achte darauf, was passiert, wenn $b$ **nicht** zwischen $a$ und $c$ liegt.

:::jsxgraph{height="440" width="720" boundingbox="[-0.8,5.2,8.6,-4.8]" axis=true grid=false}

```js
var num = function (v) { return (Math.round(v * 100) / 100).toFixed(2).replace('.', ','); };
var f = function (x) { return 0.15 * (x - 1) * (x - 4) * (x - 7); };
var F = function (x) { return 0.15 * (x * x * x * x / 4 - 4 * x * x * x + 39 * x * x / 2 - 28 * x); };
var ax = board.defaultAxes.x;
var g = function (x, n, col) {
  return board.create('glider', [x, 0, ax], { name: n, size: 5, color: col, label: { offset: [-4, -18] } });
};
var A = g(0.5, 'a', '#333'), B = g(3, 'b', '#333'), C = g(6, 'c', '#333');
var fill = function (P, Q, col) {
  var c = board.create('curve', [[0], [0]], { strokeWidth: 0, fillColor: col, fillOpacity: 0.3 });
  c.updateDataArray = function () {
    var lo = Math.min(P.X(), Q.X()), hi = Math.max(P.X(), Q.X()), k, t;
    this.dataX = [lo]; this.dataY = [0];
    for (k = 0; k <= 80; k++) { t = lo + (hi - lo) * k / 80; this.dataX.push(t); this.dataY.push(f(t)); }
    this.dataX.push(hi); this.dataY.push(0);
  };
};
fill(A, B, '#397b96');
fill(B, C, '#9A6B2F');
board.create('functiongraph', [f, -0.8, 8.6], { strokeColor: '#333', strokeWidth: 3 });
var J = function (P, Q) { return F(Q.X()) - F(P.X()); };
board.create('text', [0.2, 4.7, function () {
  return '<span style="color:#397b96">∫<sub>a</sub><sup>b</sup> f = ' + num(J(A, B)) + '</span>  +  ' +
    '<span style="color:#9A6B2F">∫<sub>b</sub><sup>c</sup> f = ' + num(J(B, C)) + '</span>  =  ' +
    num(J(A, B) + J(B, C));
}], { fontSize: 17, fixed: true });
board.create('text', [0.2, 4.1, function () {
  return '∫<sub>a</sub><sup>c</sup> f = ' + num(J(A, C));
}], { fontSize: 17, fixed: true });
```

:::

:::snippet{#aufgabe}

Untersuche die Regeln mit dem Applet.

:::

a) Lege $b$ zwischen $a$ und $c$. Vergleiche $\int_a^b f + \int_b^c f$ mit $\int_a^c f$.

b) Ziehe $b$ rechts neben $c$. Welches Vorzeichen hat jetzt $\int_b^c f$, obwohl die braune Fläche über der x-Achse liegen kann? Stimmt die Summe trotzdem?

c) Lege $a$ und $b$ aufeinander. Welchen Wert hat $\int_a^b f$?

:::protect{password="int-3-8-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) Beide Werte stimmen immer überein.

b) Läuft man von $b$ nach $c$ **rückwärts** (weil $c < b$), dreht sich das Vorzeichen um: $\int_b^c f = -\int_c^b f$. Die Summe stimmt trotzdem: Der Teil zwischen $c$ und $b$ wird erst addiert und dann wieder abgezogen.

c) $\int_a^a f = 0$.

:::

## Die Regeln

:::snippet{#satz}

Für stetige Funktionen $f$ und $g$, Zahlen $a$, $b$, $c$ und eine Konstante $k$ gilt:

| Regel | Formel |
| --- | --- |
| gleiche Grenzen | $\int_a^a f(x)\,dx = 0$ |
| Grenzen vertauschen | $\int_b^a f(x)\,dx = -\int_a^b f(x)\,dx$ |
| Intervalladditivität | $\int_a^b f(x)\,dx + \int_b^c f(x)\,dx = \int_a^c f(x)\,dx$ |
| Faktorregel | $\int_a^b k \cdot f(x)\,dx = k \cdot \int_a^b f(x)\,dx$ |
| Summenregel | $\int_a^b \big(f(x) + g(x)\big)\,dx = \int_a^b f(x)\,dx + \int_a^b g(x)\,dx$ |

:::

Alle Regeln folgen aus $\int_a^b f(x)\,dx = F(b) - F(a)$. Zum Beispiel die Intervalladditivität:

$$
\big(F(b) - F(a)\big) + \big(F(c) - F(b)\big) = F(c) - F(a)
$$

## Symmetrie nutzen

<figure style="text-align:center;margin:1.2em 0;">
<svg viewBox="0 0 600 220" width="600" style="max-width:100%;height:auto;" role="img" aria-label="Links eine achsensymmetrische Parabel, die beiden Flächen links und rechts der y-Achse sind gleich groß. Rechts ein punktsymmetrischer Graph, die Fläche links liegt unter, die Fläche rechts über der x-Achse.">
<g font-size="14" fill="currentColor" text-anchor="middle">
<text x="150" y="20" font-weight="bold">achsensymmetrisch</text>
<text x="450" y="20" font-weight="bold">punktsymmetrisch</text>
</g>
<path d="M 60 170 L 60 50 Q 150 230 240 50 L 240 170 Z" fill="#397b96" fill-opacity="0.25"/>
<path d="M 60 50 Q 150 230 240 50" fill="none" stroke="#9A6B2F" stroke-width="3"/>
<path d="M 360 110 L 360 190 C 400 190, 420 110, 450 110 C 480 110, 500 30, 540 30 L 540 110 Z" fill="#397b96" fill-opacity="0.25"/>
<path d="M 360 190 C 400 190, 420 110, 450 110 C 480 110, 500 30, 540 30" fill="none" stroke="#9A6B2F" stroke-width="3"/>
<g stroke="currentColor" stroke-width="2">
<line x1="40" y1="170" x2="260" y2="170"/><line x1="150" y1="40" x2="150" y2="190"/>
<line x1="340" y1="110" x2="560" y2="110"/><line x1="450" y1="30" x2="450" y2="200"/>
</g>
<g font-size="14" fill="currentColor" text-anchor="middle">
<text x="60" y="190">−a</text><text x="240" y="190">a</text>
<text x="360" y="128">−a</text><text x="540" y="128">a</text>
<text x="105" y="150">A</text><text x="195" y="150">A</text>
<text x="400" y="160">−A</text><text x="505" y="90">A</text>
</g>
</svg>
</figure>

:::snippet{#satz}

- Ist der Graph von $f$ **achsensymmetrisch** zur y-Achse, gilt $\int_{-a}^{a} f(x)\,dx = 2 \cdot \int_0^a f(x)\,dx$.
- Ist der Graph von $f$ **punktsymmetrisch** zum Ursprung, gilt $\int_{-a}^{a} f(x)\,dx = 0$.

:::

## Aufgaben

:::snippet{#aufgabe}

Von zwei Funktionen $f$ und $g$ ist bekannt:

$$
\int_0^2 f(x)\,dx = 3, \qquad \int_2^5 f(x)\,dx = -1, \qquad \int_0^5 g(x)\,dx = 4
$$

:::

Berechne, ohne einen Funktionsterm zu kennen.

a) $\int_0^5 f(x)\,dx$

b) $\int_5^2 f(x)\,dx$

c) $\int_0^5 \big(2f(x) + 3g(x)\big)\,dx$

d) $\int_3^3 f(x)\,dx$

:::protect{password="int-3-8-2" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) Intervalladditivität: $3 + (-1) = 2$

b) Grenzen vertauschen: $-(-1) = 1$

c) Faktor- und Summenregel: $2 \cdot 2 + 3 \cdot 4 = 16$

d) gleiche Grenzen: $0$

:::

:::snippet{#aufgabe}

Bestimme mit Symmetrieüberlegungen. Rechne so wenig wie möglich.

:::

a) $\int_{-3}^{3} (x^3 - 5x)\,dx$

b) $\int_{-2}^{2} x^2\,dx$

c) $\int_{-1}^{1} (x^5 + 2)\,dx$

:::protect{password="int-3-8-3" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) $x^3 - 5x$ hat nur ungerade Exponenten, der Graph ist punktsymmetrisch zum Ursprung: Das Integral ist $0$.

b) Achsensymmetrisch: $2 \cdot \int_0^2 x^2\,dx = 2 \cdot \frac{8}{3} = \frac{16}{3}$

c) Summenregel: $\int_{-1}^{1} x^5\,dx + \int_{-1}^{1} 2\,dx = 0 + 4 = 4$

:::

:::snippet{#brain}

Paul behauptet: „Wenn $\int_a^b f(x)\,dx = 0$ ist, dann ist $f(x) = 0$ für alle $x$ zwischen $a$ und $b$." Widerlege die Behauptung mit einem Gegenbeispiel und einer Skizze.

:::


:::protect{password="int-3-8-4" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Gegenbeispiel: $f(x) = x$ auf $[-1; 1]$. Es gilt $\int_{-1}^{1} x\,dx = -\frac{1}{2} + \frac{1}{2} = 0$, aber $f(x) \neq 0$ zum Beispiel für $x = 1$. Die Fläche unter der x-Achse und die Fläche über der x-Achse sind gleich groß und heben sich im Integral auf.

:::
