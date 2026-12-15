---
name: Zinseszinsen
index: 3
lang: de
permaid: mittelstufe-prozentrechnen-zinseszinsen
---

# Zinseszinsen

![Treppe aus immer höheren Münzstapeln mit einem kleinen Baum](/assets/mittelstufe/prozentrechnen/zinseszins.jpg "Mit Zinseszinsen wächst das Kapital jedes Jahr ein bisschen schneller. Bild: generiert mit dem Bildmodell gpt-image von OpenAI, gesteuert über Codex (gpt-6.3-astra), für dieses Buch")

:::alert{info}

**Darum geht's:** Du berechnest, wie ein Kapital über mehrere Jahre wächst, wenn die Zinsen auf dem Konto bleiben. Du nutzt dazu den Wachstumsfaktor und findest mit systematischem Probieren heraus, wann sich ein Kapital verdoppelt.

:::

## Die Situation

Lena hat $8\,000$ € geerbt. Sie legt das Geld zu Jahresbeginn für $5$ Jahre fest an und bekommt $2\,\%$ Zinsen im Jahr. Die Zinsen hebt sie nicht ab. Sie bleiben auf dem Konto und werden im nächsten Jahr **mitverzinst**.

| Jahr | Kapital am Jahresanfang | Zinsen ($2\,\%$) | Kapital am Jahresende |
| :---: | :---: | :---: | :---: |
| 1 | $8\,000{,}00$ € | $160{,}00$ € | $8\,160{,}00$ € |
| 2 | $8\,160{,}00$ € | $163{,}20$ € | $8\,323{,}20$ € |
| 3 | $8\,323{,}20$ € | $166{,}46$ € | $8\,489{,}66$ € |

Die Zinsen werden jedes Jahr etwas mehr, denn es gibt auch Zinsen auf die Zinsen. Man nennt sie **Zinseszinsen**.

## Mit dem Wachstumsfaktor

Jedes Jahr kommen $2\,\%$ dazu. Das Kapital wächst also jedes Jahr auf $102\,\%$, der Wachstumsfaktor ist $q = 1{,}02$. Statt Zinsen auszurechnen und zu addieren, multiplizierst du jedes Jahr mit $1{,}02$:

$$8\,000 \text{ €} \xrightarrow{\cdot 1{,}02} 8\,160 \text{ €} \xrightarrow{\cdot 1{,}02} 8\,323{,}20 \text{ €} \xrightarrow{\cdot 1{,}02} 8\,489{,}66 \text{ €} \xrightarrow{\cdot 1{,}02} \ldots$$

Nach $5$ Jahren hast du fünfmal mit $1{,}02$ multipliziert:

$$8\,000 \text{ €} \cdot 1{,}02 \cdot 1{,}02 \cdot 1{,}02 \cdot 1{,}02 \cdot 1{,}02 = 8\,000 \text{ €} \cdot 1{,}02^5 \approx 8\,832{,}65 \text{ €}$$

:::snippet{#merken}

Werden die Zinsen nicht abgehoben, werden sie im nächsten Jahr mitverzinst. Die Zinsen von den Zinsen heißen **Zinseszinsen**.

Bei einem Zinssatz von $p\,\%$ wächst das Kapital jedes Jahr mit dem Wachstumsfaktor $q = 1 + \dfrac{p}{100}$.

$$\text{Kapital nach } n \text{ Jahren} = K \cdot q^n$$

:::

:::multievent

Ergänze Lenas Tabelle für die Jahre 4 und 5. Runde auf Cent.

| Jahr | 4 | 5 |
| --- | :---: | :---: |
| Kapital am Jahresende | {z{8659,46}} € | {z{8832,65}} € |

In $5$ Jahren hat Lena insgesamt {z{832,65}} € Zinsen bekommen.

:::

## Ausprobieren

Stelle den Zinssatz ein. Das Diagramm zeigt, wie $1\,000$ € über $40$ Jahre wachsen. Die rote Linie markiert das doppelte Kapital.

:::jsxgraph{height="420" width="720" boundingbox="[-5,4300,43,-450]" axis=false grid=false}

```js
var num = function (v, d) {
  var f = Math.pow(10, d === undefined ? 2 : d);
  return String(Math.round(v * f) / f).replace('.', ',');
};
var S = board.create('slider', [[2, 4000], [14, 4000], [0.5, 3, 8]], {
  name: '', withLabel: false, snapWidth: 0.5,
  strokeColor: '#397b96', fillColor: '#397b96', highline: { strokeColor: '#397b96' }
});
var p = function () { return Math.round(S.Value() * 2) / 2; };
var q = function () { return 1 + p() / 100; };
var dbl = function () { var n = 0; while (Math.pow(q(), n) < 2) { n++; } return n; };
board.create('text', [15, 4000, function () {
  return 'Zinssatz ' + num(p(), 1) + ' %,  q = ' + num(q(), 3) + ',  verdoppelt nach ' + dbl() + ' Jahren';
}], { fontSize: 16, anchorY: 'middle', fixed: true, strokeColor: '#397b96' });
board.create('arrow', [[0, 0], [41.5, 0]], { strokeColor: '#666', fixed: true });
board.create('arrow', [[0, 0], [0, 3700]], { strokeColor: '#666', fixed: true });
for (var j = 0; j <= 40; j += 5) {
  board.create('text', [j, -180, String(j)], { anchorX: 'middle', fontSize: 12, fixed: true });
}
for (var k = 1000; k <= 3000; k += 1000) {
  board.create('segment', [[-0.4, k], [0.4, k]], { strokeColor: '#666', fixed: true });
  board.create('text', [-0.8, k, String(k) + ' €'], { anchorX: 'right', anchorY: 'middle', fontSize: 12, fixed: true });
}
board.create('text', [41, -380, 'Jahre'], { anchorX: 'right', fontSize: 13, fixed: true });
board.create('segment', [[0, 2000], [41, 2000]], { strokeColor: '#bb0a21', dash: 2, strokeWidth: 2, fixed: true });
for (var n = 1; n <= 40; n++) {
  (function (n) {
    var top = function () { return Math.min(1000 * Math.pow(q(), n), 3650); };
    var V = function (c) { return board.create('point', c, { visible: false, fixed: true }); };
    board.create('polygon', [V([n - 0.35, 0]), V([n + 0.35, 0]), V([n + 0.35, top]), V([n - 0.35, top])], {
      fillColor: '#397b96', fillOpacity: 0.6, fixed: true, hasInnerPoints: false,
      vertices: { visible: false }, borders: { strokeWidth: 0 }
    });
  })(n);
}
board.create('segment', [[function () { return dbl(); }, 0], [function () { return dbl(); }, 2000]], {
  strokeColor: '#9A6B2F', strokeWidth: 3, fixed: true
});
board.create('text', [1, 3300, function () {
  return 'nach 10 Jahren: ' + num(1000 * Math.pow(q(), 10)) + ' €    nach 20 Jahren: ' + num(1000 * Math.pow(q(), 20)) + ' €';
}], { fontSize: 15, fixed: true });
```

:::

:::multievent

Bei $3\,\%$ hat sich das Kapital nach {z{24}} Jahren verdoppelt, bei $6\,\%$ nach {z{12}} Jahren.

Doppelter Zinssatz, {A{doppelte|!etwa halbe|gleiche}} Zeit bis zur Verdopplung.

:::

## Systematisch probieren

Wann hat sich ein Kapital bei $1{,}5\,\%$ verdoppelt? Gesucht ist die Anzahl der Jahre $n$ mit $1{,}015^n \approx 2$. Eine Formel dafür lernst du erst später. Du kannst aber **systematisch probieren**: Setze für $n$ Zahlen ein und tastest dich heran.

| $n$ | $10$ | $40$ | $50$ | $45$ | $47$ | $46$ |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| $1{,}015^n$ | $1{,}16$ | $1{,}81$ | $2{,}11$ | $1{,}95$ | $2{,}01$ | $1{,}98$ |

Nach $46$ Jahren fehlt noch etwas, nach $47$ Jahren ist das Kapital verdoppelt.

:::snippet{#aufgabe}

**1** Probiere mit dem Taschenrechner. Nach wie vielen Jahren hat sich das Kapital mindestens verdoppelt?

:::

:::multievent

| Zinssatz | $1\,\%$ | $2\,\%$ | $4\,\%$ | $5\,\%$ |
| --- | :---: | :---: | :---: | :---: |
| Jahre | {z{70}} | {z{36}} | {z{18}} | {z{15}} |

Hängt die Zeit bis zur Verdopplung vom Anfangskapital ab? {A{ja|!nein}}

{b{Ob 200 € oder 57 000 €: Verdoppeln heißt immer, dass q^n mindestens 2 ist. Das Anfangskapital spielt keine Rolle. Faustregel: 70 geteilt durch den Zinssatz ergibt ungefähr die Jahre bis zur Verdopplung.}}

:::

## Mit einer Tabellenkalkulation

In einer Tabellenkalkulation musst du die Rechnung nur einmal eingeben und dann nach unten ziehen.

<figure style="text-align:center;margin:1.2em 0;">
<svg viewBox="0 0 560 200" width="560" style="max-width:100%;height:auto;" role="img" aria-label="Tabellenkalkulation: In Zelle E1 steht der Wachstumsfaktor 1,015. Spalte A enthält die Jahre 0, 1, 2, 3. In B2 steht das Startkapital 500. In B3 steht die Formel gleich B2 mal Dollar E Dollar 1, die nach unten gezogen wird.">
<g font-size="14" fill="currentColor">
<rect x="10" y="10" width="40" height="30" fill="currentColor" fill-opacity="0.1" stroke="currentColor"/>
<rect x="50" y="10" width="110" height="30" fill="currentColor" fill-opacity="0.1" stroke="currentColor"/><text x="105" y="30" text-anchor="middle">A</text>
<rect x="160" y="10" width="200" height="30" fill="currentColor" fill-opacity="0.1" stroke="currentColor"/><text x="260" y="30" text-anchor="middle">B</text>
<rect x="360" y="10" width="90" height="30" fill="currentColor" fill-opacity="0.1" stroke="currentColor"/><text x="405" y="30" text-anchor="middle">D</text>
<rect x="450" y="10" width="100" height="30" fill="currentColor" fill-opacity="0.1" stroke="currentColor"/><text x="500" y="30" text-anchor="middle">E</text>
<rect x="10" y="40" width="40" height="30" fill="currentColor" fill-opacity="0.1" stroke="currentColor"/><text x="30" y="60" text-anchor="middle">1</text>
<rect x="50" y="40" width="110" height="30" fill="none" stroke="currentColor"/><text x="60" y="60">Jahr</text>
<rect x="160" y="40" width="200" height="30" fill="none" stroke="currentColor"/><text x="170" y="60">Kapital in €</text>
<rect x="360" y="40" width="90" height="30" fill="none" stroke="currentColor"/><text x="370" y="60">Faktor:</text>
<rect x="450" y="40" width="100" height="30" fill="#9A6B2F" fill-opacity="0.25" stroke="currentColor"/><text x="460" y="60">1,015</text>
<rect x="10" y="70" width="40" height="30" fill="currentColor" fill-opacity="0.1" stroke="currentColor"/><text x="30" y="90" text-anchor="middle">2</text>
<rect x="50" y="70" width="110" height="30" fill="none" stroke="currentColor"/><text x="60" y="90">0</text>
<rect x="160" y="70" width="200" height="30" fill="none" stroke="currentColor"/><text x="170" y="90">500</text>
<rect x="10" y="100" width="40" height="30" fill="currentColor" fill-opacity="0.1" stroke="currentColor"/><text x="30" y="120" text-anchor="middle">3</text>
<rect x="50" y="100" width="110" height="30" fill="none" stroke="currentColor"/><text x="60" y="120">=A2+1</text>
<rect x="160" y="100" width="200" height="30" fill="#397b96" fill-opacity="0.2" stroke="#397b96" stroke-width="2"/><text x="170" y="120">=B2*$E$1</text>
<rect x="10" y="130" width="40" height="30" fill="currentColor" fill-opacity="0.1" stroke="currentColor"/><text x="30" y="150" text-anchor="middle">4</text>
<rect x="50" y="130" width="110" height="30" fill="none" stroke="currentColor"/><text x="60" y="150">=A3+1</text>
<rect x="160" y="130" width="200" height="30" fill="none" stroke="currentColor"/><text x="170" y="150">=B3*$E$1</text>
<text x="160" y="190" fill="#bb0a21">Nach unten ziehen: B2 wird zu B3, aber $E$1 bleibt.</text>
</g>
</svg>
</figure>

:::snippet{#merken}

Beim Herunterziehen passt die Tabellenkalkulation die Zellbezüge an: Aus `B2` wird `B3`, dann `B4` und so weiter. Das ist ein **relativer Bezug**.

Mit Dollarzeichen bleibt ein Bezug fest: `$E$1` zeigt immer auf den Wachstumsfaktor. Das ist ein **absoluter Bezug**. So kannst du den Zinssatz an einer Stelle ändern, und die ganze Tabelle rechnet neu.

:::

:::snippet{#aufgabe}

**2** Lege die Tabelle in einer Tabellenkalkulation an: Anfangskapital $500$ €, Zinssatz $1{,}2\,\%$.

:::

:::multievent

Der Wachstumsfaktor in `E1` ist {z{1,012}}.

Nach $6$ Jahren: {z{537,1}} € $\quad$ Nach $10$ Jahren: {z{563,35}} € (Runde auf Cent.)

Das Kapital hat sich nach {z{59}} Jahren verdoppelt.

{h{Ziehe die Formel so weit nach unten, bis das Kapital 1 000 € erreicht.}}

:::

:::snippet{#aufgabe}

**3** Sarah legt $600$ € für $4$ Jahre zu $0{,}7\,\%$ an. Die Zinsen bleiben auf dem Konto.

:::

:::multievent

Nach $4$ Jahren hat Sarah {z{616,98}} €. Sie hat insgesamt {z{16,98}} € Zinsen bekommen.

Hätte sie sich die Zinsen jedes Jahr auszahlen lassen, hätte sie jedes Jahr {z{4,2}} € bekommen, insgesamt also {z{16,8}} €.

{b{Der Unterschied von 18 Cent sind die Zinseszinsen. Bei kleinen Zinssätzen und kurzer Zeit ist er klein, über viele Jahre wird er groß.}}

:::
