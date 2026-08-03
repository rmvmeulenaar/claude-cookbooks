# Het Modulaire Kookboek — ontwerpsjablonen

Omslag en binnenwerk voor een Nederlands kookboek, gebouwd op het Rogier Meulenaar Design System.

> **De inhoud in deze bestanden is voorbeeldtekst.** Het manuscript zelf staat hier niet in; deze
> repository is openbaar. Wat hier staat is de vormgeving: de structuur, de tokens, de typografie en
> de opmaakregels. Vul de echte teksten in op de plekken die nu `Modulenaam`, `Bereiding A` en
> `Het waarneembare symptoom` zeggen.

## Bestanden

| Bestand | Wat het is |
|---|---|
| `Omslag.dc.html` | De omslag, 620 × 930. |
| `Het Modulaire Kookboek.dc.html` | Binnenwerk: hoofdstukopener, modulekaart, verhoudingskaart, foutentabel. |
| `voorbeeld.html` | Beide naast elkaar. Zelfstandig te openen in een browser. |

## Tokens

Niets is hier zelf verzonnen; alles komt uit het design system.

| Token | Waarde | Waarvoor |
|---|---|---|
| `--ink` | `#2e2417` | grond van de omslag, alle tekst |
| `--ox` | `#9e4b39` | sanguine op papier |
| `--ox-soft` | `#c98a6f` | sanguine op donker |
| `--gold` | `#c79a52` | accent op donker, uitsluitend |
| `--paper` | `#fbfaf8` | grond van het binnenwerk |
| `--font-serif` | Newsreader | alles wat je leest |
| `--font-sans` | Libre Franklin | alles wat de bladzijde ordent |

## Drie regels

**Sanguine is een functie, geen versiering.** Rood staat uitsluitend op waarden die je instelt of
afleest. Nooit op een kop. Wie de kleur ziet, weet dat daar een instelling zit.

**De kanaalgoot.** De vijf waarnemingskanalen staan in een vaste kolom van zestig pixels, zodat je
het kanaal vindt zonder te lezen. Dat is wat je nodig hebt met vette vingers.

**Geen kaders, geen zebra.** Een boek met tientallen tabellen verdraagt geen streepjescode; alleen
haarlijnen en ruimte. De modulekaart is het enige element met een rand, en die rand betekent iets:
dit knip je uit.

## De omslag

Geen bord met eten. Het boek stelt dat een gerecht een set instellingen is, dus is de omslag een
instrument. Onder de titel loopt een maatverdeling met één sanguine markering erop: een band met een
gekozen punt erin. De vijf kanalen eronder lezen als de legenda, met het laatste in goud omdat dat
het enige kanaal is dat een apparaat vraagt.

## Gebruik

`voorbeeld.html` opent zelfstandig, met systeemletters in plaats van de merkletters en een
plaatshouder voor het merkteken.

De twee `.dc.html`-bestanden horen in het designproject, naast `templates/book-cover/`. Ze
verwachten `support.js`, `ds-base.js` en de `SynthesisMark`-component via
`x-import component-from-global-scope="DesignSystem_d65858.SynthesisMark"`.
