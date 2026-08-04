# modulairkookboek.nl

Statische verkoopsite voor Het Modulaire Kookboek. Geen framework, geen build: een map met HTML.
Cloudflare Pages serveert hem zoals hij is.

## Domein aanzetten

Je staat nu bij "Review your DNS records" met nul gevonden records. **Voeg hier niets toe.** Pages
schrijft de records zelf zodra je het domein aan het project koppelt; wat je nu handmatig aanmaakt
wordt straks overschreven.

1. Klik **Continue to activation**. Cloudflare geeft je twee nameservers.
2. Zet die nameservers bij je registrar, op de plek van de huidige. Niet de A-records aanpassen,
   de nameservers.
3. Wachten. Meestal binnen een uur, soms tot 24 uur.
4. Pas daarna het domein koppelen (stap 3 hieronder).

Nul gevonden records betekent dat er niets aan het domein hing, dus je raakt niets kwijt. Wil je
later `info@modulairkookboek.nl`, voeg dan achteraf de MX-records toe.

## Publiceren

**Via de dashboard**, het snelst voor de eerste keer: Workers & Pages → Create → Pages → Upload
assets → sleep de inhoud van deze map erin.

**Via de opdrachtregel**, handiger als je vaker publiceert:

```bash
npx wrangler pages deploy site --project-name=modulairkookboek
```

**Domein koppelen:** in het project onder Custom domains zowel `modulairkookboek.nl` als
`www.modulairkookboek.nl` toevoegen. Cloudflare zet de DNS-records er zelf bij. `_redirects` stuurt
www door naar het kale domein.

## Bestellen

Het boek wordt uitgegeven via Brave New Books: print-on-demand, gratis publiceren, ISBN voor
€ 12,75 eenmalig, distributie naar bol.com en de boekhandel.

De bestelknop staat op `href="#"` met `data-checkout`. Vervang die door de link naar **je eigen
Brave New Books-boekhandel**, niet naar bol.com. Die eigen winkel krijg je gratis bij publicatie en
levert per verkocht boek een hogere marge op dan de retailkanalen. Bol.com laat je aan staan voor de
vindbaarheid, maar je stuurt er niemand actief heen.

Omdat Brave New Books de bestelling, betaling en verzending afhandelt, hoef je zelf geen webshop te
draaien: geen betaalintegratie, geen btw-administratie op verkopen, en geen herroepingsrechtvinkje.
Dat scheelt de hele juridische laag die bij een eigen checkout wél nodig was.

## De kleurenval bij print-on-demand

Brave New Books rekent kleurendruk **per pagina waarop kleur staat**. Het binnenwerk in
`design/modulaire-kookboek/` gebruikt sanguine door het hele boek heen; dat is gratis in een pdf,
maar maakt bij print van elke pagina een kleurenpagina. Bij vijfhonderd-plus pagina's is dat
onbetaalbaar.

Voor de drukversie hoort sanguine er dus uit, en draagt gewicht plus kapitaaltjes hetzelfde
onderscheid. Alleen de Signaalatlas blijft in kleur: twaalf beelden op een handvol pagina's.

## Wat er nog ingevuld moet

| Waar | Wat |
|---|---|
| `index.html` | prijs (`€ 00,00`), betaallink, contact-e-mailadres |
| `index.html` voet | bedrijfsnaam, KvK-nummer, btw-nummer |
| `voorwaarden.html` | alle blokken tussen vierkante haken |
| `privacy.html` | idem, plus de betaaldienst en e-mailleverancier die je kiest |

De twee juridische pagina's zijn raamwerken, geen juridisch advies. Laat ze nakijken voordat je
opengaat.

## Structuur

```
index.html        de verkooppagina
styles.css        alle opmaak, tokens uit het design system
img/              twaalf ijkbeelden uit de Signaalatlas, 880 px, samen 1 MB
favicon.svg       de setpointband uit de omslag, als icoon
_headers          beveiligingsheaders en cachebeleid
_redirects        www → kaal domein
```

## Het idee achter de pagina

De hero is geen foto van eten maar een **knop**. Je sleept de regelaar en dezelfde karbonade gaat
van nat naar droog naar bruin naar verbrand, met bij elke stand het signaal eronder. In één
beweging snapt een bezoeker wat het boek te bieden heeft: niet een gerecht, maar de instelling
eronder.

De rest van de pagina is bewijsvoering in dezelfde volgorde als het boek: eerst de modulekaart die
je uitknipt, dan de ijkbeelden waarmee je je eigen pan vergelijkt, dan pas wie het geschreven heeft.
