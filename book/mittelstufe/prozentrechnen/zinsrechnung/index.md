---
name: Zinsrechnung
lang: de
index: 6
permaid: mittelstufe-prozentrechnen-zinsrechnung
---

# Zinsrechnung

![Ein Sparschwein neben wachsenden Münzstapeln mit einer kleinen Pflanze](/assets/mittelstufe/prozentrechnen/sparschwein.jpg "Geld, das auf dem Konto liegt, bringt Zinsen. Bild: generiert mit dem Bildmodell gpt-image von OpenAI, gesteuert über Codex (gpt-6.3-astra), für dieses Buch")

Wer Geld auf ein Sparkonto bringt, bekommt dafür von der Bank **Zinsen**. Wer sich Geld leiht, muss Zinsen bezahlen. Zinsrechnung ist Prozentrechnung mit eigenen Namen: Das Geld auf dem Konto heißt **Kapital**, der Prozentsatz heißt **Zinssatz**, und der Prozentwert sind die **Zinsen**.

In diesem Abschnitt berechnest du Zinsen für ein Jahr, für einige Monate oder Tage und für mehrere Jahre. Dabei lernst du, wie Zinsen selbst wieder Zinsen bringen.

<figure style="text-align:center;margin:1.2em 0;">
<svg viewBox="0 0 560 150" width="560" style="max-width:100%;height:auto;" role="img" aria-label="Lernpfad mit vier Stationen: Zinsen, Monate und Tage, Zinseszinsen, Üben">
<path d="M 70 60 L 490 60" stroke="currentColor" stroke-width="3" stroke-dasharray="8 6" opacity="0.5"/>
<g font-size="20" font-weight="bold" text-anchor="middle">
<circle cx="70" cy="60" r="26" fill="#397b96"/><text x="70" y="67" fill="#fff">1</text>
<circle cx="210" cy="60" r="26" fill="#397b96"/><text x="210" y="67" fill="#fff">2</text>
<circle cx="350" cy="60" r="26" fill="#397b96"/><text x="350" y="67" fill="#fff">3</text>
<circle cx="490" cy="60" r="26" fill="#9A6B2F"/><text x="490" y="67" fill="#fff">4</text>
</g>
<g font-size="15" text-anchor="middle" fill="currentColor">
<text x="70" y="112">Zinsen</text>
<text x="210" y="112">Monate</text><text x="210" y="130">und Tage</text>
<text x="350" y="112">Zinses-</text><text x="350" y="130">zinsen</text>
<text x="490" y="112">Üben</text>
</g>
</svg>
</figure>

1. [Zinsen](/mittelstufe/prozentrechnen/zinsrechnung/01-zinsen) – Kapital, Zinssatz und Jahreszinsen, die drei Grundaufgaben
2. [Zinsen für Monate und Tage](/mittelstufe/prozentrechnen/zinsrechnung/02-monate-und-tage) – Zinsen für einen Teil des Jahres, Tagesgeld und Überziehen
3. [Zinseszinsen](/mittelstufe/prozentrechnen/zinsrechnung/03-zinseszinsen) – Geld über mehrere Jahre anlegen, mit Tabellenkalkulation probieren
4. [Üben](/mittelstufe/prozentrechnen/zinsrechnung/04-ueben) – gemischtes Training mit Hinweisen

:::snippet{#merken}

**Das Wichtigste auf einen Blick**

| Prozentrechnung | Grundwert $G$ | Prozentsatz $p\,\%$ | Prozentwert $W$ |
| --- | :---: | :---: | :---: |
| Zinsrechnung | Kapital $K$ | Zinssatz $p\,\%$ | Jahreszinsen $Z$ |

$$Z = K \cdot p\,\% \qquad\qquad Z_{\text{Monate}} = K \cdot p\,\% \cdot \dfrac{m}{12} \qquad\qquad Z_{\text{Tage}} = K \cdot p\,\% \cdot \dfrac{t}{360}$$

**Zinseszinsen:** Bleiben die Zinsen auf dem Konto, werden sie im nächsten Jahr mitverzinst. Das Kapital wächst jedes Jahr mit dem Wachstumsfaktor $q = 1 + \dfrac{p}{100}$. Nach $n$ Jahren ist es $K \cdot q^n$.

:::
