---
name: "Produktsummen"
index: 3
lang: de
permaid: integral-bestand-produktsummen
---

# Produktsummen

Bei einem Starkregen läuft das Wasser einer Siedlung in ein Rückhaltebecken. Der Zufluss wird nicht ständig gemessen, sondern alle 10 Minuten. Zwischen zwei Messungen nimmt man an, dass die Zuflussrate gleich bleibt. Ihr Graph sieht dann aus wie eine Treppe.

<figure style="text-align:center;margin:1.2em 0;">
<svg viewBox="0 0 560 300" width="560" style="max-width:100%;height:auto;" role="img" aria-label="Treppenfunktion der Zuflussrate in Kubikmetern pro Minute: 20, 60, 90, 50, 20 und 10 in den sechs Zehn-Minuten-Abschnitten">
<g stroke="currentColor" stroke-width="1" opacity="0.2">
<line x1="60" y1="210" x2="500" y2="210"/><line x1="60" y1="150" x2="500" y2="150"/><line x1="60" y1="90" x2="500" y2="90"/><line x1="60" y1="30" x2="500" y2="30"/>
</g>
<g fill="#397b96" fill-opacity="0.35" stroke="#397b96" stroke-width="2">
<rect x="60" y="240" width="70" height="30"/>
<rect x="130" y="180" width="70" height="90"/>
<rect x="200" y="135" width="70" height="135"/>
<rect x="270" y="195" width="70" height="75"/>
<rect x="340" y="240" width="70" height="30"/>
<rect x="410" y="255" width="70" height="15"/>
</g>
<g font-size="14" fill="currentColor" text-anchor="middle">
<text x="95" y="232">20</text><text x="165" y="172">60</text><text x="235" y="127">90</text><text x="305" y="187">50</text><text x="375" y="232">20</text><text x="445" y="247">10</text>
</g>
<g stroke="currentColor" stroke-width="2"><line x1="60" y1="270" x2="520" y2="270"/><line x1="60" y1="280" x2="60" y2="20"/></g>
<g font-size="13" fill="currentColor" text-anchor="middle">
<text x="60" y="290">0</text><text x="130" y="290">10</text><text x="200" y="290">20</text><text x="270" y="290">30</text><text x="340" y="290">40</text><text x="410" y="290">50</text><text x="480" y="290">60</text>
<text x="535" y="275">t in min</text>
</g>
<g font-size="13" fill="currentColor" text-anchor="end">
<text x="54" y="214">40</text><text x="54" y="154">80</text><text x="54" y="94">120</text><text x="140" y="16">r(t) in m³/min</text>
</g>
</svg>
<figcaption>Gemessene Zuflussrate in das Rückhaltebecken</figcaption>
</figure>

## Bestand aus einer Treppenfunktion

In den ersten 10 Minuten fließen jede Minute 20 m³ zu, zusammen also $20 \cdot 10 = 200$ m³. Das ist genau der Flächeninhalt des ersten Rechtecks. Für die ganze Stunde addierst du die Produkte aus **Rate** und **Dauer** aller Abschnitte:

$$
10 \cdot 20 + 10 \cdot 60 + 10 \cdot 90 + 10 \cdot 50 + 10 \cdot 20 + 10 \cdot 10 = 2500
$$

Während des Starkregens sind also 2500 m³ Wasser zugeflossen.

:::snippet{#definition}

Eine Änderungsrate $f$ ist auf den Teilintervallen der Breiten $\Delta x_1, \Delta x_2, \ldots, \Delta x_n$ jeweils konstant mit den Werten $f(x_1), f(x_2), \ldots, f(x_n)$. Dann heißt

$$
f(x_1) \cdot \Delta x_1 + f(x_2) \cdot \Delta x_2 + \ldots + f(x_n) \cdot \Delta x_n
$$

**Produktsumme**. Sie gibt die Bestandsänderung im ganzen Intervall an. Geometrisch ist sie die Summe der orientierten Rechteckflächen unter der Treppenfunktion.

:::

:::snippet{#aufgabe}

Das Rückhaltebecken ist zu Beginn leer und fasst 2000 m³. Nutze die Abbildung oben.

:::

a) Lege eine Tabelle an, in der du für jeden Zeitpunkt $t = 0, 10, 20, \ldots, 60$ die Wassermenge im Becken einträgst.

b) Läuft das Becken über? Wenn ja: Bestimme, nach wie vielen Minuten.

c) Zeichne den Graphen der Wassermenge in Abhängigkeit von der Zeit. Beschreibe, woran du im Graphen der Wassermenge erkennst, in welchem Abschnitt am meisten Wasser zufließt.

:::protect{password="int-1-3-1" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a)

| $t$ in min | 0 | 10 | 20 | 30 | 40 | 50 | 60 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Wassermenge in m³ | 0 | 200 | 800 | 1700 | 2200 | 2400 | 2500 |

b) Ja. Nach 30 Minuten sind 1700 m³ im Becken, danach fließen 50 m³ pro Minute zu. Es fehlen noch 300 m³, das dauert $300 : 50 = 6$ Minuten. Das Becken läuft nach **36 Minuten** über.

c) Der Graph der Wassermenge besteht aus Strecken. Zwischen 20 und 30 Minuten ist er am **steilsten**: Dort fließt am meisten Wasser zu. Die Steigung jeder Strecke ist gerade die Zuflussrate.

:::

## Von der Treppe zur Kurve

In Wirklichkeit ändert sich die Zuflussrate nicht sprunghaft, sondern stetig. An einem anderen Tag wird sie durch $r(t) = 0{,}1 \cdot t \cdot (60 - t)$ beschrieben. Du kannst die Kurve durch eine Treppenfunktion **ersetzen**: Teile das Intervall in $n$ gleich breite Abschnitte und nimm in jedem Abschnitt den Funktionswert in der **Mitte** als Höhe.

Verändere $n$ mit dem Schieberegler und beobachte die Produktsumme.

:::jsxgraph{height="420" width="720" boundingbox="[-6,110,66,-14]" axis=true grid=false}

```js
var r = function (t) { return 0.1 * t * (60 - t); };
var num = function (v) { return (Math.round(v * 10) / 10).toString().replace('.', ','); };
var n = board.create('slider', [[4, 102], [24, 102], [1, 3, 30]], {
  name: 'n', snapWidth: 1, precision: 0,
  strokeColor: '#397b96', fillColor: '#397b96', highline: { strokeColor: '#397b96' }
});
var steps = board.create('curve', [[0], [0]], {
  strokeColor: '#397b96', strokeWidth: 2, fillColor: '#397b96', fillOpacity: 0.3
});
steps.updateDataArray = function () {
  var k = Math.round(n.Value()), dx = 60 / k, i, h;
  this.dataX = [0]; this.dataY = [0];
  for (i = 0; i < k; i++) {
    h = r((i + 0.5) * dx);
    this.dataX.push(i * dx, (i + 1) * dx);
    this.dataY.push(h, h);
  }
  this.dataX.push(60); this.dataY.push(0);
};
board.create('functiongraph', [r, 0, 60], { strokeColor: '#9A6B2F', strokeWidth: 3 });
var summe = function () {
  var k = Math.round(n.Value()), dx = 60 / k, s = 0, i;
  for (i = 0; i < k; i++) { s += r((i + 0.5) * dx) * dx; }
  return s;
};
board.create('text', [36, 102, function () {
  return 'Produktsumme: ' + num(summe()) + ' m³';
}], { fontSize: 17, fixed: true, anchorY: 'middle', strokeColor: '#397b96' });
board.create('text', [62, -8, 't in min'], { fontSize: 13, fixed: true, anchorX: 'right' });
board.update();
```

:::

:::snippet{#aufgabe}

Untersuche die Produktsumme mit dem Applet.

:::

a) Notiere die Produktsumme für $n = 1$, $n = 3$, $n = 6$ und $n = 30$. Was fällt dir auf?

b) Erkläre, warum die Produktsumme bei großem $n$ kaum noch von der Fläche unter der Kurve abweicht.

c) Beschreibe, wie man die Wassermenge **exakt** bestimmen könnte.

:::protect{password="int-1-3-2" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

a) Für $n = 1$: 5400 m³, für $n = 3$: 3800 m³, für $n = 6$: 3650 m³, für $n = 30$: 3602 m³. Die Werte nähern sich einer Zahl an, nämlich 3600.

b) Je schmaler die Rechtecke, desto weniger ändert sich die Kurve innerhalb eines Rechtecks. Was ein Rechteck über die Kurve hinausragt, gleicht sich mit dem aus, was ihm an anderer Stelle fehlt – und beide Reste werden immer kleiner.

c) Man lässt $n$ immer größer werden und bestimmt den **Grenzwert** der Produktsummen. Genau so wird im nächsten Kapitel das **Integral** definiert. Der exakte Wert ist 3600 m³.

:::

:::snippet{#brain}

Bei der Treppenfunktion oben ist der Graph der Wassermenge aus Strecken zusammengesetzt. Wie sieht er aus, wenn die Zuflussrate wie im Applet durch eine Parabel beschrieben wird? Begründe mit der Steigung.

:::


:::protect{password="int-1-3-3" description="Lösung. Erfrage das Passwort bei deiner Lehrkraft oder sieh auf der Seite Lösungspasswörter nach."}

Die Zuflussrate ist die **Steigung** des Graphen der Wassermenge. Ist die Rate konstant, ist die Steigung konstant: Es entsteht eine Strecke. Ändert sich die Rate stetig wie bei der Parabel, ändert sich auch die Steigung stetig: Der Graph der Wassermenge ist eine **glatte Kurve**. Sie ist am steilsten, wo die Rate am größten ist ($t = 30$), und wird am Anfang und am Ende flach, weil die Rate dort nahe 0 ist.

:::
