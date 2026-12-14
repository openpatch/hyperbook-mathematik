---
name: "Von der Änderung zum Bestand"
index: 2
lang: de
permaid: integral-bestand-rekonstruieren
---

# Von der Änderung zum Bestand

Ein Tacho zeigt die Geschwindigkeit, ein Wasserzähler den Durchfluss pro Stunde. Beides sind Änderungsraten. Oft möchte man aber wissen, wie viel sich insgesamt angesammelt hat: die gefahrene Strecke, die verbrauchte Wassermenge. Dabei hilft eine Fläche.

:::snippet{#definition}

Die Fläche zwischen dem Graphen von $f$ und der x-Achse heißt **orientierte Fläche**, wenn man ihr ein Vorzeichen gibt: Teile **oberhalb** der x-Achse zählen **positiv**, Teile **unterhalb** der x-Achse zählen **negativ**.

:::

<svg viewBox="0 0 460 200" width="460" role="img" aria-label="Orientierte Fläche: zwei Rechtecke über der Achse zählen positiv, eines darunter negativ" style="max-width:100%;height:auto;font-family:sans-serif;font-size:14px">
  <rect x="60" y="60" width="180" height="60" fill="#397b96" fill-opacity="0.35" stroke="#397b96"/>
  <rect x="240" y="120" width="120" height="30" fill="#9A6B2F" fill-opacity="0.35" stroke="#9A6B2F"/>
  <rect x="360" y="90" width="60" height="30" fill="#397b96" fill-opacity="0.35" stroke="#397b96"/>
  <line x1="50" y1="120" x2="445" y2="120" stroke="#333"/>
  <polygon points="445,116 453,120 445,124" fill="#333"/>
  <line x1="60" y1="175" x2="60" y2="20" stroke="#333"/>
  <polygon points="56,20 60,12 64,20" fill="#333"/>
  <text x="150" y="95" text-anchor="middle">+6</text>
  <text x="300" y="141" text-anchor="middle">−2</text>
  <text x="390" y="111" text-anchor="middle">+1</text>
  <text x="68" y="20">f(t)</text>
  <text x="440" y="110">t</text>
  <g text-anchor="middle" font-size="12">
    <text x="240" y="166">3</text><text x="360" y="166">5</text><text x="420" y="136">6</text>
  </g>
  <text x="230" y="192" text-anchor="middle">Bestandsänderung von 0 bis 6: 6 − 2 + 1 = 5</text>
</svg>

:::snippet{#satz}

Beschreibt $f$ die **Änderungsrate** einer Größe, zum Beispiel in Abhängigkeit von der Zeit, dann ist die **Änderung des Bestands** in einem Zeitraum gleich der orientierten Fläche zwischen dem Graphen von $f$ und der x-Achse in diesem Zeitraum.

Die **Einheit** des Bestands erhält man, indem man die Einheit der y-Achse mit der Einheit der x-Achse multipliziert.

:::

:::snippet{#beispiel}

Die Funktion $f$ beschreibt die Geschwindigkeit eines Autos in $\frac{\text{km}}{\text{h}}$ in Abhängigkeit von der Zeit $t$ in Stunden. Die zurückgelegte Strecke ist die orientierte Fläche zwischen dem Graphen von $f$ und der t-Achse. Ihre Einheit ist $\frac{\text{km}}{\text{h}} \cdot \text{h} = \text{km}$.

Fährt das Auto 2 Stunden lang mit $90\,\frac{\text{km}}{\text{h}}$, ist die Fläche ein Rechteck: $90 \cdot 2 = 180$. Das Auto legt 180 km zurück.

:::

## Weitere Beispiele

| Änderungsrate | Abhängige Variable | Bestand |
|--------------|---------------------|---------------|
| Geschwindigkeit in $\frac{\text{km}}{\text{h}}$ | Zeit in h | Strecke in km |
| Zu- oder Abfluss in $\frac{\text{m}^3}{\text{h}}$ | Zeit in h | Volumen in $\text{m}^3$ |
| Personen pro Meter in einer Warteschlange | Länge der Schlange in m | Anzahl der Personen |
| Neuinfektionen pro Tag | Zeit in Tagen | Anzahl der Infektionen |
