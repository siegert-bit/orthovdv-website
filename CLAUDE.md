# Website orthovdv.be

Lees dit eerst. Dit zijn de afspraken voor iedereen (ook elke Claude-sessie) die aan deze website werkt.

## Over de eigenaar
- Siegert Van de Voorde, orthopedisch schoentechnoloog, zaak **Ortho VdV BV**.
- Geen programmeur. Leg alles eenvoudig uit, in het Nederlands, zonder vakjargon.
- Deze opslagplaats is **openbaar**. Zet er nooit wachtwoorden, sleutels of gegevens van patiënten in.

## Zo werk je
1. **Haal eerst de laatste versie op** (`git pull`) voordat je iets wijzigt. Er wordt zowel op de pc als via de gsm (cloud) gewerkt.
2. **Alles wat op `main` komt, staat ongeveer twee minuten later online** op orthovdv.be. De website en de server halen wijzigingen automatisch op.
3. Stuur daarom **niets naar `main` zonder dat Siegert het uitdrukkelijk vraagt**. Werk op een aparte tak, vertel wat er veranderd is en wacht op zijn ja.
4. Controleer voor het versturen dat de site nog bouwt (`yarn build` in `frontend`).
5. Zeg eerlijk wat je niet hebt kunnen testen.

## Opbouw
- `frontend/` – de website (React, Tailwind, craco). Eén pagina: `src/pages/Home.jsx`. Privacyverklaring: `src/pages/Privacy.jsx`.
- `frontend/src/data/klachten.js` – de teksten over klachten (blok "Voor wie?" op de startpagina en de pagina's `/klachten/...`, opgebouwd door `src/pages/Klacht.jsx`). Een klacht toevoegen = daar een blok bijzetten. Medische uitleg altijd door Siegert laten nalezen; geen diagnoses of beloftes.
- `frontend/src/data/mock.js` – naam, adres, e-mail, telefoon, btw-nummer, RIZIV-nummer en de teksten van diensten en werkwijze. **Pas contactgegevens hier aan**, niet op tien plaatsen.
- `frontend/scripts/prerender.js` – draait automatisch na `yarn build` en bouwt elke pagina vooraf als gewone HTML (goed voor Google), plus `sitemap.xml` en `robots.txt`. Komt er een pagina bij met een eigen adres, zet ze dan ook in de lijst `pages` in dat script.
- `frontend/public/images/` – foto's en logo's.
- `backend/` – kleine Python-server (FastAPI) op Render. Doet één ding: het contactformulier per e-mail doorsturen (via Resend). Er is **geen database**; dat is bewust.
- Instellingen en sleutels staan in `.env`-bestanden die niet in deze opslagplaats zitten, en bij Render onder Environment.

Lokaal bekijken: in `frontend` eerst `yarn install`, dan `yarn start` (opent op localhost:3000).

## Inhoudelijke afspraken (niet ongevraagd wijzigen)
- **Geen winkel of praktijk.** Siegert komt altijd aan huis. Nooit "praktijk" of "praktijkadres" schrijven; het adres is de maatschappelijke zetel.
- **Orthopedische schoenen:** aan huis in heel België.
- **Steunzolen:** aan huis, enkel in de regio Lier, Nijlen, Berlaar, Putte, Heist-op-den-Berg en Herenthout.
- **Tarieven:** bij schoenen het remgeld per categorie; bij steunzolen enkel de terugbetaling van de mutualiteit. **De eigen prijs van steunzolen niet vermelden.**
- **Geen wachttijden of levertermijnen** op de website.
- **Voetanalyse** blijft een aparte tegel bij Diensten: Siegert overweegt er iets voor aan te rekenen (verrekenbaar bij aankoop). Geen bedrag of regeling vermelden tot hij dat beslist heeft.
- **Voorschrijvers:** de lijst specialisten komt uit artikel 29/1 van de RIZIV-nomenclatuur (versie 01/07/2025). Enkel aanpassen op basis van de officiële tekst.
- Bedragen en nummers nooit uit het hoofd invullen: navragen of opzoeken in een officiële bron.
- "Al jarenlang" bij Over mij klopt (ervaring van vóór de eigen zaak).
- Emergent (het platform waarmee de site ooit gestart is) is verwijderd. Niets ervan terugzetten.

## Privacy en veiligheid
- Het formulier kan gezondheidsgegevens bevatten. Niets daarvan bewaren, loggen of in testbestanden zetten.
- Geen volgscripts, analysetools of cookies toevoegen zonder dat Siegert het vraagt; de privacyverklaring zegt dat er geen zijn.
- `.env`-bestanden nooit meesturen. Sleutels nooit tonen of in een gesprek plakken.
- Geen adres maken waarop ingestuurde aanvragen op te vragen zijn.

## Nog te doen
- Echte foto's terugzetten zodra Siegert ze heeft. Er stonden drie vakken met een logo als opvulling; die zijn weggehaald. Hun plaatsen (alles in het blok "Hoe het werkt" op de startpagina, `Home.jsx`):
  - **Eén grote foto "service aan huis"**: links naast de drie stappen (op gsm erboven), liggend formaat, ongeveer 400 px hoog. Het oude bestand `service-at-home.jpg` is ook maar een logo en wordt niet meer gebruikt.
  - **Twee foto's naast elkaar onder de drie stappen**: elk ongeveer 256 px hoog, op gsm onder elkaar. Bedoeld voor bv. de maatname, een passchoen of een afgewerkte schoen.
- Bevestigingsmail naar de bezoeker werkt nog niet (vermoedelijk het domein bij Resend verifiëren). De melding na het versturen belooft daarom geen bevestigingsmail meer; zet dat pas terug als de mail echt aankomt.
- Schoenadvies (plan van Siegert): op elke klachtenpagina specifiek schoenadvies bij die klacht, plus één algemene pagina "Schoenadvies". **De webshop comfortschoenendelelie.be (Siegerts andere zaak) wordt enkel op die algemene pagina vermeld**, open als zijn eigen webshop, zonder producten, prijzen of volglinks. Geen medische beloftes over comfortschoenen. Eerst navragen bij de beroepsvereniging of dit mag binnen de reclameregels.
