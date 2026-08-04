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

## Betaling

De bestelknop staat op `href="#"` met `data-checkout`. Vervang die door je betaallink:

- **Mollie** — iDEAL is in Nederland veruit de belangrijkste betaalmethode, en Mollie doet dat het
  netst. Maak een payment link en plak hem erin.
- **Stripe** — makkelijker als je ook buiten Nederland wilt verkopen. Payment Links doen iDEAL ook.

Beide leveren een gehoste betaalpagina, dus je hebt geen server nodig.

**Let op bij het afrekenen.** Zet een verplicht vinkje waarin de koper (a) instemt met directe
levering en (b) verklaart afstand te doen van zijn herroepingsrecht. Zonder dat vinkje houdt hij
veertien dagen bedenktijd, ook nadat hij het boek heeft gedownload. Dat is de enige echte valkuil
bij het verkopen van een digitaal product.

Btw op e-boeken is in Nederland 9 %.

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
