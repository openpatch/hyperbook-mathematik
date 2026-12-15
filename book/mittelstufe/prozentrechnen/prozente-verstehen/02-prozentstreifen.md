---
name: Der Prozentstreifen
index: 2
lang: de
permaid: mittelstufe-prozentrechnen-prozentstreifen
---

# Der Prozentstreifen

![Ein Smartphone mit einem Balken, der den belegten Speicher zeigt](/assets/mittelstufe/prozentrechnen/smartphone.jpg "Wie viel Speicher ist noch frei? Bild: generiert mit dem Bildmodell gpt-image von OpenAI, gesteuert über Codex (gpt-6.3-astra), für dieses Buch")

:::alert{info}

**Darum geht's:** Du stellst Anteile am Prozentstreifen dar, schätzt Prozentsätze und rechnest mit bequemen Prozentsätzen im Kopf. Dabei lernst du die Begriffe Grundwert, Prozentwert und Prozentsatz kennen.

:::

## Die Situation

Arnes Smartphone hat $64$ GB Speicher. Davon sind $48$ GB mit Apps und Fotos belegt. Welcher Anteil des Speichers ist belegt, welcher ist noch frei?

Ein **Prozentstreifen** zeigt das übersichtlich. Der ganze Streifen steht für den ganzen Speicher, also für $64$ GB und für $100\,\%$. Oben stehen die Größen, unten die Prozente.

<figure style="text-align:center;margin:1em 0;">
<svg viewBox="0 0 600 130" width="600" style="max-width:100%;height:auto;" role="img" aria-label="Prozentstreifen: 64 GB entsprechen 100 Prozent, 48 GB entsprechen 75 Prozent"><rect x="70" y="44" width="460" height="34" fill="none" stroke="currentColor" stroke-width="1.5"/><rect x="70" y="44" width="345" height="34" fill="#397b96" fill-opacity="0.55"/><line x1="185" y1="44" x2="185" y2="78" stroke="currentColor" stroke-width="0.8" opacity="0.6"/><line x1="300" y1="44" x2="300" y2="78" stroke="currentColor" stroke-width="0.8" opacity="0.6"/><line x1="415" y1="44" x2="415" y2="78" stroke="currentColor" stroke-width="0.8" opacity="0.6"/><line x1="70" y1="36" x2="70" y2="86" stroke="currentColor" stroke-width="1.5"/><text x="70" y="30" font-size="15" text-anchor="middle" fill="currentColor">0</text><text x="70" y="104" font-size="15" text-anchor="middle" fill="currentColor">0 %</text><line x1="415" y1="36" x2="415" y2="86" stroke="currentColor" stroke-width="1.5"/><text x="415" y="30" font-size="15" text-anchor="middle" fill="currentColor">48 GB</text><text x="415" y="104" font-size="15" text-anchor="middle" fill="currentColor">75 %</text><line x1="530" y1="36" x2="530" y2="86" stroke="currentColor" stroke-width="1.5"/><text x="530" y="30" font-size="15" text-anchor="middle" fill="currentColor">64 GB</text><text x="530" y="104" font-size="15" text-anchor="middle" fill="currentColor">100 %</text></svg>
</figure>

$48$ GB von $64$ GB sind $\dfrac{48}{64} = \dfrac{3}{4}$, also $75\,\%$. Frei sind noch $16$ GB, das sind $25\,\%$.

:::snippet{#merken}

Bei jeder Prozentangabe gibt es drei Größen:

| | Bedeutung | im Beispiel |
| --- | --- | --- |
| **Grundwert** $G$ | das Ganze, es entspricht $100\,\%$ | $64$ GB |
| **Prozentwert** $W$ | der Teil vom Ganzen | $48$ GB |
| **Prozentsatz** $p\,\%$ | der Anteil in Prozent | $75\,\%$ |

Man sagt: $75\,\%$ von $64$ GB sind $48$ GB.

:::

## Ausprobieren

Stelle mit dem Regler oben den Grundwert ein. Ziehe dann den braunen Punkt auf dem Streifen. Beobachte, wie Prozentsatz und Prozentwert zusammenhängen.

:::jsxgraph{height="300" width="720" boundingbox="[-1.2,6,11.8,-0.6]" axis=false grid=false}

```js
var num = function (v) {
  return String(Math.round(v * 100) / 100).replace('.', ',');
};
var G = board.create('slider', [[0.2, 5.2], [4.2, 5.2], [20, 200, 400]], {
  name: '', withLabel: false, snapWidth: 20,
  strokeColor: '#397b96', fillColor: '#397b96', highline: { strokeColor: '#397b96' }
});
board.create('text', [4.6, 5.2, function () { return 'Grundwert G = ' + num(G.Value()) + ' €'; }], {
  fontSize: 17, anchorY: 'middle', fixed: true, strokeColor: '#397b96'
});
var track = board.create('segment', [[0, 2.4], [10, 2.4]], { visible: false, fixed: true });
var P = board.create('glider', [3, 2.4, track], { name: '', size: 7, color: '#9A6B2F' });
var pv = function () { return Math.round(P.X() * 10); };
var px = function () { return pv() / 10; };
board.create('polygon', [[0, 2], [10, 2], [10, 2.8], [0, 2.8]], {
  fillColor: '#ffffff', fillOpacity: 0, fixed: true, vertices: { visible: false },
  borders: { strokeColor: '#444', strokeWidth: 1.5 }
});
board.create('polygon', [[0, 2], [px, 2], [px, 2.8], [0, 2.8]].map(function (c) {
  return board.create('point', c, { visible: false, fixed: true });
}), {
  fillColor: '#397b96', fillOpacity: 0.55, fixed: true, hasInnerPoints: false,
  vertices: { visible: false }, borders: { strokeWidth: 0 }
});
for (var i = 1; i < 10; i++) {
  board.create('segment', [[i, 2], [i, 2.8]], { strokeColor: '#999', strokeWidth: 1, fixed: true });
}
board.create('text', [0, 1.5, '0 %'], { anchorX: 'middle', fontSize: 14, fixed: true });
board.create('text', [10, 1.5, '100 %'], { anchorX: 'middle', fontSize: 14, fixed: true });
board.create('text', [0, 3.3, '0 €'], { anchorX: 'middle', fontSize: 14, fixed: true });
board.create('text', [10, 3.3, function () { return num(G.Value()) + ' €'; }], { anchorX: 'middle', fontSize: 14, fixed: true });
board.create('text', [px, 1.1, function () { return pv() + ' %'; }], {
  anchorX: 'middle', fontSize: 15, fixed: true, strokeColor: '#9A6B2F'
});
board.create('text', [px, 3.7, function () { return num(G.Value() * pv() / 100) + ' €'; }], {
  anchorX: 'middle', fontSize: 15, fixed: true, strokeColor: '#9A6B2F'
});
board.create('text', [0, 0.1, function () {
  return pv() + ' % von ' + num(G.Value()) + ' € sind ' + num(G.Value() * pv() / 100) + ' €.';
}], { fontSize: 18, fixed: true, strokeColor: '#bb0a21' });
```

:::

:::multievent

Stelle $G = 200$ € ein. Dann sind $10\,\%$ genau {z{20}} €, $25\,\%$ sind {z{50}} € und $60\,\%$ sind {z{120}} €.

Stelle $G = 80$ € ein. $10\,\%$ sind {z{8}} €. Wie viel Prozent sind $20$ €? {z{25}} %

:::

## Bequeme Prozentsätze

Einige Prozentsätze kommen so oft vor, dass du sie als Bruch auswendig kennen solltest. Mit ihnen rechnest du schnell im Kopf.

| Prozentsatz | $1\,\%$ | $10\,\%$ | $20\,\%$ | $25\,\%$ | $33\dfrac{1}{3}\,\%$ | $50\,\%$ | $75\,\%$ |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Bruch | $\dfrac{1}{100}$ | $\dfrac{1}{10}$ | $\dfrac{1}{5}$ | $\dfrac{1}{4}$ | $\dfrac{1}{3}$ | $\dfrac{1}{2}$ | $\dfrac{3}{4}$ |

**Beispiel:** $25\,\%$ von $36$ € ist ein Viertel von $36$ €, also $9$ €.

:::snippet{#aufgabe}

**1** Berechne im Kopf mit bequemen Prozentsätzen.

:::

:::multievent

| | $50\,\%$ | $25\,\%$ | $10\,\%$ | $20\,\%$ | $1\,\%$ |
| --- | :---: | :---: | :---: | :---: | :---: |
| von $80$ kg | {z{40}} kg | {z{20}} kg | {z{8}} kg | {z{16}} kg | {z{0,8}} kg |
| von $300$ € | {z{150}} € | {z{75}} € | {z{30}} € | {z{60}} € | {z{3}} € |

{h{20 % ist ein Fünftel. Oder: 20 % sind doppelt so viel wie 10 %.}}

:::

## Anteile schätzen

:::snippet{#aufgabe}

**2** Schätze, wie viel Prozent des Streifens gefärbt sind.

:::

<figure style="text-align:center;margin:1em 0;">
<svg viewBox="0 0 600 130" width="600" style="max-width:100%;height:auto;" role="img" aria-label="Streifen, etwa 40 Prozent gefärbt"><text x="4" y="20" font-size="16" font-weight="bold" fill="currentColor">a)</text><rect x="70" y="44" width="460" height="34" fill="none" stroke="currentColor" stroke-width="1.5"/><rect x="70" y="44" width="184" height="34" fill="#397b96" fill-opacity="0.55"/><line x1="70" y1="36" x2="70" y2="86" stroke="currentColor" stroke-width="1.5"/><text x="70" y="30" font-size="15" text-anchor="middle" fill="currentColor">0</text><text x="70" y="104" font-size="15" text-anchor="middle" fill="currentColor">0 %</text><line x1="254" y1="36" x2="254" y2="86" stroke="currentColor" stroke-width="1.5"/><text x="254" y="104" font-size="15" text-anchor="middle" fill="#bb0a21" font-weight="bold">?</text><line x1="530" y1="36" x2="530" y2="86" stroke="currentColor" stroke-width="1.5"/><text x="530" y="104" font-size="15" text-anchor="middle" fill="currentColor">100 %</text></svg>
</figure>

<figure style="text-align:center;margin:1em 0;">
<svg viewBox="0 0 600 130" width="600" style="max-width:100%;height:auto;" role="img" aria-label="Streifen, etwa 75 Prozent gefärbt"><text x="4" y="20" font-size="16" font-weight="bold" fill="currentColor">b)</text><rect x="70" y="44" width="460" height="34" fill="none" stroke="currentColor" stroke-width="1.5"/><rect x="70" y="44" width="345" height="34" fill="#397b96" fill-opacity="0.55"/><line x1="70" y1="36" x2="70" y2="86" stroke="currentColor" stroke-width="1.5"/><text x="70" y="30" font-size="15" text-anchor="middle" fill="currentColor">0</text><text x="70" y="104" font-size="15" text-anchor="middle" fill="currentColor">0 %</text><line x1="415" y1="36" x2="415" y2="86" stroke="currentColor" stroke-width="1.5"/><text x="415" y="104" font-size="15" text-anchor="middle" fill="#bb0a21" font-weight="bold">?</text><line x1="530" y1="36" x2="530" y2="86" stroke="currentColor" stroke-width="1.5"/><text x="530" y="104" font-size="15" text-anchor="middle" fill="currentColor">100 %</text></svg>
</figure>

<figure style="text-align:center;margin:1em 0;">
<svg viewBox="0 0 600 130" width="600" style="max-width:100%;height:auto;" role="img" aria-label="Streifen, etwa 12,5 Prozent gefärbt"><text x="4" y="20" font-size="16" font-weight="bold" fill="currentColor">c)</text><rect x="70" y="44" width="460" height="34" fill="none" stroke="currentColor" stroke-width="1.5"/><rect x="70" y="44" width="57.5" height="34" fill="#397b96" fill-opacity="0.55"/><line x1="70" y1="36" x2="70" y2="86" stroke="currentColor" stroke-width="1.5"/><text x="70" y="30" font-size="15" text-anchor="middle" fill="currentColor">0</text><text x="70" y="104" font-size="15" text-anchor="middle" fill="currentColor">0 %</text><line x1="127.5" y1="36" x2="127.5" y2="86" stroke="currentColor" stroke-width="1.5"/><text x="127.5" y="104" font-size="15" text-anchor="middle" fill="#bb0a21" font-weight="bold">?</text><line x1="530" y1="36" x2="530" y2="86" stroke="currentColor" stroke-width="1.5"/><text x="530" y="104" font-size="15" text-anchor="middle" fill="currentColor">100 %</text></svg>
</figure>

:::multievent

| Streifen | a) | b) | c) |
| --- | :---: | :---: | :---: |
| etwa | {A{25 %|!40 %|60 %}} | {A{50 %|66 %|!75 %}} | {A{5 %|!12,5 %|25 %}} |

{h{Halbiere den Streifen in Gedanken. Liegt die Grenze links oder rechts von der Mitte? Halbiere dann noch einmal.}}

:::

:::snippet{#aufgabe}

**3** Gib einen Näherungswert für den Prozentsatz an. Runde dazu so, dass ein bequemer Anteil entsteht.

:::

:::multievent

| Anteil | $40$ m von $81$ m | $24$ kg von $50$ kg | $58$ € von $600$ € | $12$ m² von $47$ m² |
| --- | :---: | :---: | :---: | :---: |
| etwa | {A{!50 %|40 %|25 %}} | {A{24 %|!50 %|20 %}} | {A{58 %|!10 %|1 %}} | {A{12 %|!25 %|50 %}} |

{h{40 von 81 ist fast 40 von 80, also die Hälfte. 12 von 47 ist fast 12 von 48, also ein Viertel.}}

:::

## Grundwert, Prozentwert, Prozentsatz

:::snippet{#aufgabe}

**4** Was ist in dem Satz der Grundwert, was der Prozentwert, was der Prozentsatz?

:::

:::multievent

**a)** Von $250$ g Käse sind $75$ g Fett. Das sind $30\,\%$.

$250$ g: {A{!Grundwert|Prozentwert|Prozentsatz}} $\quad$ $75$ g: {A{Grundwert|!Prozentwert|Prozentsatz}} $\quad$ $30\,\%$: {A{Grundwert|Prozentwert|!Prozentsatz}}

**b)** $27\,\%$ der Fläche von NRW sind Wald. NRW ist $34\,100$ km² groß.

$27\,\%$: {A{Grundwert|Prozentwert|!Prozentsatz}} $\quad$ $34\,100$ km²: {A{!Grundwert|Prozentwert|Prozentsatz}}

**c)** Ein E-Bike kostet im Angebot $1\,320$ €. Das sind nur $60\,\%$ des alten Preises.

$1\,320$ €: {A{Grundwert|!Prozentwert|Prozentsatz}} $\quad$ der alte Preis: {A{!Grundwert|Prozentwert|Prozentsatz}}

{h{Frage dich: Was ist das Ganze? Das ist der Grundwert. Er steht oft hinter dem Wort „von“.}}

:::
