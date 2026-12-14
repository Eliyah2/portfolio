# Ontwerp & Test — W2 en W4

**Eliyah Impelmans** · MBO-4 Software Developer · Gilde Opleidingen Roermond

**Online:** [portfolio](https://site-f3f4ec5c6d31434db5b1e04d3973ad4d.freebuff.page/) ·
[examendossier](https://site-f3f4ec5c6d31434db5b1e04d3973ad4d.freebuff.page/examendossier) ·
**Nieuwste document (v7.0 · 8 december 2026):** [PDF](Examenportfolio-W2-W4-Eliyah-Impelmans.pdf)

Examenportfolio voor **B1-K1-W2 (technisch ontwerp)** en **B1-K1-W4 (testen)**.
Project: **Las Tapas**, een digitaal tafelbestelsysteem. Mijn deel is de gastroute:
rekening, betalen en status.

[Portfolio als PDF](Examenportfolio-W2-W4-Eliyah-Impelmans.pdf) ·
[Code op GitHub](https://github.com/Eliyah2/Las-tapas) ·
[Live demo](https://las-tapas-mu.vercel.app)

Direct in de demo: [rekening](https://las-tapas-mu.vercel.app/rekening?tafel=1) ·
[gaststatus](https://las-tapas-mu.vercel.app/status?tafel=1) ·
[keuken](https://las-tapas-mu.vercel.app/keuken). De demo draait op de laatste
master, niet op de gemeten versie.

| Gegeven | Waarde |
| --- | --- |
| Student | Eliyah Impelmans |
| Opleiding | MBO-4 Software Developer · Gilde Opleidingen te Roermond |
| Examens | B1-K1-W2 Maakt een technisch ontwerp · B1-K1-W4 Test software |
| Project | Las Tapas · team Gilde DevOps Solutions |
| Mijn deel | de gastroute: rekening, betalen en gaststatus |
| Beoordelingsformulier | BF_SD_SD24_B1-K1_2 · W2 9 punten · W4 10 punten |
| Versie | 7.0 · definitief · 8 december 2026 |

> **De kern in één zin.** Ik heb de gastroute ontworpen en getest: negen eisen, vijf
> schema's en tien onderbouwde keuzes; daarna 28 cases die op een productiebuild
> 40/40 en 13/13 opleverden, met één gevonden en opgeloste fout.

## In één minuut

| 9 eisen | 5 schema's | 28 testcases | 53 controles |
| --- | --- | --- | --- |
| Elk met een ontwerp en een testcase | Wireframes, activiteit, toestand, use case, ERD | 17 functioneel en 11 technisch | 40/40 suite en 13/13 eindtest, exitcode 0 |

De suite en de eindtest draaiden op **4 november 2026** op een productiebuild
(`next build` + `next start`, poort 3200, Node v22.19.0). De gemiddelde
API-reactietijd was **16,7 ms** over 75 aanroepen; de eis is minder dan 500 ms.

## Wat is Las Tapas?

De gast scant een QR-code op tafel, bekijkt de menukaart en bestelt zonder
bediening. De keuken ziet de bestelling live en zet de status op *nieuw →
bereiden → klaar*. De gast volgt die status en rekent per tafel af.

Het team bouwde de menukaart, de QR-code, de voorraad en het keukenscherm. Ik
bouwde de gastroute: de rekening, de betaalpagina en de gaststatuspagina. Daarna
schreef ik de testsuite, de testrapporten en de bugfix.

## Mijn bijdrage

| Onderdeel | Van wie | Bewijs |
| --- | --- | --- |
| Betaalmodule: `app/api/betalen`, `app/betalen/[id]`, `lib/payments.ts` | van mij | commit [`d537418`](https://github.com/Eliyah2/Las-tapas/commit/d537418) |
| Rekeningpagina per tafel (`app/rekening`) | van mij | commit [`d537418`](https://github.com/Eliyah2/Las-tapas/commit/d537418) |
| Gaststatuspagina (`app/status`) | van mij | commit [`28910e7`](https://github.com/Eliyah2/Las-tapas/commit/28910e7) |
| Vijf schema's en tien ontwerpbeslissingen | van mij | PDF §2–3 |
| Eisen E1–E9 | met het team opgesteld, door mij vertaald | PDF §1 |
| Testplan met 28 cases en de testdata | van mij | PDF §5–6 |
| `docs/checks/portfolio-test.js` met 40 controles | van mij | commit [`bc7913d`](https://github.com/Eliyah2/Las-tapas/commit/bc7913d), later uitgebreid |
| `docs/checks/eindtest-check.js` met 13 controles | van mij | commits [`0c0f0d1`](https://github.com/Eliyah2/Las-tapas/commit/0c0f0d1) en [`f88b596`](https://github.com/Eliyah2/Las-tapas/commit/f88b596) |
| Testrapporten en BUG-01 met fix | van mij | commits [`6f7575f`](https://github.com/Eliyah2/Las-tapas/commit/6f7575f) en [`2a9aca7`](https://github.com/Eliyah2/Las-tapas/commit/2a9aca7) |

Niet van mij: de menukaart, de QR-code, de voorraadmodule en de basisapp
(teamwerk). Het keukenscherm is teamwerk en door mij aangepast in commit
[`6b4b1ce`](https://github.com/Eliyah2/Las-tapas/commit/6b4b1ce). De
schermafbeeldingen in `docs/screenshots` zijn van het team.

### Mijn code, direct te openen

| Bestand | Wat het doet |
| --- | --- |
| [`app/rekening/page.tsx`](https://github.com/Eliyah2/Las-tapas/blob/master/app/rekening/page.tsx) | rekening per tafel; het bedrag komt van de server |
| [`app/betalen/[id]/page.tsx`](https://github.com/Eliyah2/Las-tapas/blob/master/app/betalen/%5Bid%5D/page.tsx) | betaalformulier en bevestiging |
| [`app/status/page.tsx`](https://github.com/Eliyah2/Las-tapas/blob/master/app/status/page.tsx) | live gaststatus via de SSE-stroom |
| [`lib/payments.ts`](https://github.com/Eliyah2/Las-tapas/blob/master/lib/payments.ts) | betaalsessies, kaartvalidatie en het totaal op de server |
| [`app/api/betalen/route.ts`](https://github.com/Eliyah2/Las-tapas/blob/master/app/api/betalen/route.ts) | betaalsessie starten of hervatten |
| [`app/api/betalen/[id]/route.ts`](https://github.com/Eliyah2/Las-tapas/blob/master/app/api/betalen/%5Bid%5D/route.ts) | sessie ophalen en de betaling verwerken |
| [`docs/checks/portfolio-test.js`](https://github.com/Eliyah2/Las-tapas/blob/master/docs/checks/portfolio-test.js) | de suite met 40 controles |
| [`docs/checks/eindtest-check.js`](https://github.com/Eliyah2/Las-tapas/blob/master/docs/checks/eindtest-check.js) | de eindtest met 13 controles |
| [`supabase/schema.sql`](https://github.com/Eliyah2/Las-tapas/blob/master/supabase/schema.sql) | relationeel schema, klaar voor de koppeling (V6) |

## W2 · Technisch ontwerp

### De negen eisen

Elke eis heeft een ontwerp, een schema en een testcase. Alleen E7 is handmatig
gecontroleerd; dat staat er zonder omhaal bij.

| Eis | Wat de eis vraagt | Ontwerpkeuze | Schema | Testcase |
| --- | --- | --- | --- | --- |
| E1 | Online afrekenen na het bestellen | Betaalpagina en betaalsessie per tafel | Wireframes · activiteit | TC-1.1 t/m 1.6 · TC-3.1 t/m 3.4 |
| E2 | Eén rekening per tafel met één totaal | Rekeningpagina; server telt orderregels op | ERD · wireframes | TC-1.3 · TC-3.3 |
| E3 | Live keukenstatus voor de gast | SSE-stream; statusenum nieuw/bereiden/klaar | Toestand · use case | TC-2.1 t/m 2.4 |
| E4 | Bedrag altijd door de server berekend | Totaal in `lib/payments.ts`; meegestuurde prijs negeren | Activiteit · ERD | TC-1.4 · TC-4.8 |
| E5 | Alleen de laatste vier kaartcijfers bewaren | Validatie, daarna weggooien; `last_four` in de sessie | ERD · wireframes | TC-1.6 · TC-1.7 |
| E6 | Dubbele betaling en foute invoer afvangen | Statusenum; 409/400/404; één open sessie per tafel | Activiteit · toestand | TC-4.1 t/m 4.7 · TC-4.9 |
| E7 | Werkt op iPad-formaat en mobiel | Eén kolom, grote knoppen, vaste volgorde | Wireframes | handmatig · desktop en mobiel |
| E8 | Het proces is aantoonbaar en herhaalbaar getest | Twee suites, vaste data, reset, uniek tafelnummer | Testplan | beide suites |
| E9 | API-reactietijd gemiddeld onder 500 ms | Lichte route handlers; performancemeting | Testplan | TC-4.11 · 16,7 ms |

### De vijf schema's

| Figuur | Schema | Welke vraag het beantwoordt |
| --- | --- | --- |
| 2 | Wireframes | Hoe ziet de gastroute eruit op een tablet? |
| 3 | Activiteitendiagram | Welke stappen en foutpaden doorloopt een betaling? |
| 4 | Use case-diagram | Wie doet wat, en waar ligt mijn grens? |
| 5 | Toestandsdiagram | Welke statussen zijn toegestaan, en welke overgangen niet? |
| 6 | ERD | Welke gegevens houd ik bij, en welke juist niet? |

![Wireframes van rekening, betaalpagina en gaststatus](assets/fig-2-wireframes.png)

*Figuur 2 — Wireframes van rekening, betaalpagina en gaststatus. Eén kolom, één
groot bedrag en één grote knop per scherm. Het bedrag is tekst, geen invoerveld.*

![Activiteitendiagram van het betalen](assets/fig-3-activiteitendiagram.png)

*Figuur 3 — Activiteitendiagram van het betalen. De controle op een bestaande
betaling staat vóór het opnieuw berekenen: zo krijg je 409 in plaats van een
tweede afschrijving.*

![Use case-diagram van gast en chef](assets/fig-4-usecase.jpeg)

*Figuur 4 — Use case-diagram van gast en chef. De gemarkeerde use cases zijn mijn
drie user stories; het keukenscherm en de voorraad vallen buiten mijn grens.*

![Toestandsdiagram van bestelling en betaalsessie](assets/fig-5-toestandsdiagram.png)

*Figuur 5 — Toestandsdiagram van bestelling en betaalsessie. Geen vrije
statuswaarden en geen overgang terug; een ongeldige status geeft 400.*

![ERD met menu, bestellingen, betalingen en voorraad](assets/fig-6-erd.png)

*Figuur 6 — ERD met zeven tabellen. Van mij: `orders`, `order_items` en
`payment_sessions`. `order_items` bewaart naam en prijs als snapshot; betalingen
bewaren alleen `last_four`.*

### De tien ontwerpbeslissingen

Een keuze is pas onderbouwd als je het alternatief en de prijs noemt.

| # | Keuze | Alternatief | Argument | Prijs |
| --- | --- | --- | --- | --- |
| D1 | Next.js App Router met route handlers | Losse Express- of NestJS-backend | API en pagina's in één deployment; het team werkte al in Next.js | De backend zit vast aan het framework |
| D2 | TypeScript voor de hele app | JavaScript zonder types | Bedragen, statussen en API-antwoorden zijn foutgevoelig; types vangen dat vóór de build | Extra compileerstap; geen garantie dat de logica klopt |
| D3 | Relationeel model in PostgreSQL (Supabase) | JSON-bestanden of alles in het geheugen | Orders, orderregels en betalingen hebben vaste relaties en constraints | De demo draait nog in het geheugen; koppeling open (V6) |
| D4 | Het bedrag wordt server-side berekend | Het bedrag in de browser berekenen | De browser is niet te vertrouwen; de server telt de opgeslagen orderregels op | Extra berekening per betaling; E9 meet 16,7 ms |
| D5 | Alleen de laatste vier kaartcijfers bewaren | Het volledige kaartnummer opslaan | Dataminimalisatie: meer dan •••• 4242 is niet nodig | Minder informatie bij een geschil |
| D6 | Eén open betaalsessie per tafel | Meerdere open sessies per tafel | Een tweede betaling op een betaalde sessie geeft 409 | De waarborg zit in de functie, niet in een database-index |
| D7 | Server-Sent Events voor de gaststatus | Polling: elke paar seconden verversen | De keuken had al een SSE-stroom; de gast krijgt een update zonder verversen | Een open verbinding en reconnect-gedrag; niet voor grote aantallen gebruikers |
| D8 | iPad-first: één kolom en grote knoppen | Desktop-first met een dichte layout | De gast staat aan tafel met een tablet of telefoon | Op desktop oogt de pagina minder compact |
| D9 | Een UUID in de betaalroute `/betalen/[id]` | Alleen het tafelnummer in de URL | De sessie is minder voorspelbaar; de routeparameter is meteen de sleutel | De rekening blijft via het tafelnummer bereikbaar; dat is A01, met V3 als oplossing |
| D10 | Vijf schema's in plaats van het minimum van drie | Alleen ERD, wireframe en activiteit | Elk schema beantwoordt een andere vraag | Meer onderhoud en meer kans op verouderde schema's |

### Privacy en security

| Onderwerp | Wat het ontwerp doet | Wat het niet doet |
| --- | --- | --- |
| Dataminimalisatie | Alleen tafelnummer, bestelling, bedrag en `last_four`; geen naam, e-mail of account | Geen formele bewaartermijn en geen DPIA |
| Doelbinding | Kaartgegevens worden alleen gevalideerd en daarna weggegooid | Geen echte betaalprovider; de validatie is gesimuleerd |
| Toegang | Geen account nodig; de rekening is per tafel bereikbaar | Het tafelnummer is raadbaar: dat is het A01-restrisico |
| Bewaring | Alleen de laatste vier cijfers (`laatsteVier` in `lib/payments.ts`) | Geen formele bewaartermijn |

| OWASP Top 10 | Maatregel | Status |
| --- | --- | --- |
| A01 Broken access control | Bewuste demo-scope; de rekening is met een tafelnummer bereikbaar | restrisico · V3: onraadbaar tafeltoken |
| A02 Cryptographic failures | Geen volledige kaartgegevens opslaan of teruggeven | TC-1.6 · TC-1.7 |
| A03 Injection | Invoer wordt gevalideerd; geen eigen SQL | TC-4.3 t/m 4.6 · TC-4.10 |
| A04 Insecure design | Bedrag en betaalstatus zijn server-side; dubbele betaling geeft 409 | TC-4.1 · TC-4.8 |
| A05 Security misconfiguration | `.env*` staat in `.gitignore`; geen sleutels in de repository | gecontroleerd; geen formele scan |
| A08 Software and data integrity | Status open → betaald, alleen na geslaagde validatie | TC-4.1 · TC-1.6 |

Ik claim **geen** AVG-compliance en **geen** volledige OWASP-dekking:
bewaartermijn, DPIA en securityscan ontbreken. Het A01-restrisico is echt.

## W4 · Testen

### Testaanpak

| | |
| --- | --- |
| Testobject | productiebuild: `next build` + `next start` op `http://127.0.0.1:3200` · Node v22.19.0 |
| Codeversie | `git log -1`: `2a9aca7`, plus 23 gewijzigde bestanden uit de project-ZIP van 04-11-2026 |
| Stopcriterium | alle 28 cases uitgevoerd, elk met een werkelijk resultaat; beide suites eindigen met een exitcode |
| Buiten scope | echte bank, 3-D Secure, gelijktijdige gebruikers, netwerkfouten, toegankelijkheidsaudit, securityscan |

Vijf testvormen, risicogestuurd gekozen:

| Vorm | Waarom deze vorm | Wat hij niet aantoont |
| --- | --- | --- |
| Integratietest via HTTP | De logica zit in de route handlers; ik roep dezelfde route aan als de browser | opmaak, bediening en leesbaarheid |
| End-to-end | De drie user stories vormen samen één gastproces | drukte, meerdere gasten en netwerkfouten |
| Handmatige browsertest | Een script ziet niet of een knop op een iPad te raken is | herhaalbaarheid: de handeling is niet als opname vastgelegd |
| Zwarte-doostest | Ik test gedrag van buitenaf, niet interne functies | welke interne tak faalt |
| Statische controle | Typefouten en een build die niet compileert kosten de gebruiker de hele pagina | gedrag: een build die slaagt kan nog fout rekenen |

### De 28 testcases

17 functioneel · 11 technisch · uitgevoerd op 24-09-2026 en herhaald op 08-10 en
04-11-2026. Dezelfde tabel staat als [CSV](bewijs/testcases-28.csv) in deze repo.

| Testnr | User story | Actie met testdata | Verwacht resultaat | Werkelijk resultaat | Geslaagd |
| --- | --- | --- | --- | --- | --- |
| TC-1.1 | US1 | Bestel 2× Patatas Bravas (€ 6,50) en 1× Paella Mixta (€ 18,50) op de testtafel | Bestelling geaccepteerd, voorraad afgeboekt | Geaccepteerd; voorraadmutaties geboekt | geslaagd |
| TC-1.2 | US1 | Bestel daarna 1× Gambas al Ajillo (€ 9,00) | Tweede bestelling geaccepteerd | Geaccepteerd | geslaagd |
| TC-1.3 | US1 | Open de rekening van de tafel | Totaal € 40,50 (2 × € 6,50 + € 18,50 + € 9,00) | € 40,50, berekend door de server | geslaagd |
| TC-1.4 | US1 | Open de betaalpagina | Bedrag komt van de server en is niet aan te passen | Bedrag van de server | geslaagd |
| TC-1.5 | US1 | Betaal met testkaart 4000 0000 0000 0002 | Geweigerd met een leesbare melding | Geweigerd: “De kaart is geweigerd door de bank.” | geslaagd |
| TC-1.6 | US1 | Betaal met 4242 4242 4242 4242, vervaldatum 12/29, CVC 123 | Betaling geslaagd, status wordt betaald | Geslaagd, status betaald | geslaagd |
| TC-1.7 | US1 | Bekijk de bevestigingspagina | Bedrag, betaaltijdstip en •••• 4242 zichtbaar | Alle drie zichtbaar | geslaagd |
| TC-2.1 | US2 | Zet de status van een bestelling op bereiden | Status wordt “in bereiding” | Status bijgewerkt | geslaagd |
| TC-2.2 | US2 | Zet de status op klaar | Bestelling verschijnt als gereed voor uitserveren | Gereed voor uitserveren | geslaagd |
| TC-2.3 | US2 | Open /status?tafel=… als gast | Bestelling en voortgang zichtbaar, HTTP 200 | HTTP 200, bestelling en voortgang zichtbaar | geslaagd |
| TC-2.4 | US2 | Volg de pagina zonder handmatig te verversen | Live update komt binnen via de SSE-stream | event: orders ontvangen | geslaagd |
| TC-2.5 | US2 | Stuur de status “opgegeten” | HTTP 400; ongeldige status geweigerd | HTTP 400, geweigerd | geslaagd |
| TC-3.1 | US3 | Plaats meerdere bestellingen op testtafel 2 (1× Churrasco € 22,00 + 3× Tortilla € 5,00) | Alle bestellingen geaccepteerd | Alle bestellingen geaccepteerd | geslaagd |
| TC-3.2 | US3 | Zet alle bestellingen van die tafel op klaar | Alle bestellingen bereiken de eindstatus | Alle op gereed | geslaagd |
| TC-3.3 | US3 | Open de rekening van testtafel 2 | Eén totaal over alle bestellingen: € 37,00 | € 37,00, berekend door de server | geslaagd |
| TC-3.4 | US3 | Betaal het volledige bedrag in één keer | Betaling geslaagd | Geslaagd | geslaagd |
| TC-3.5 | US3 | Controleer /menu, /keuken, /status en /rekening | Alle pagina’s bereikbaar, HTTP 200 | Alle vier HTTP 200 | geslaagd |
| TC-4.1 | US1 | Betaal dezelfde sessie een tweede keer | HTTP 409, geen tweede betaling | HTTP 409: “Deze tafel is al afgerekend.” | geslaagd |
| TC-4.2 | US1 | Gebruik kaartnummer 123 | Ongeldig kaartnummer geweigerd | Geweigerd | geslaagd |
| TC-4.3 | US1 | Stuur een verkeerd JSON-lichaam naar de API | HTTP 400, geen crash | HTTP 400, server bleef overeind | geslaagd |
| TC-4.4 | US1 | Vraag een rekening op zonder tafelnummer | HTTP 400 | HTTP 400 | geslaagd |
| TC-4.5 | US1 | Vraag een rekening op voor een onbekende tafel | HTTP 404 | HTTP 404 | geslaagd |
| TC-4.6 | US1 | Open een onbekende betaalsessie | HTTP 404 | HTTP 404 | geslaagd |
| TC-4.7 | US1 | Stuur onvolledige kaartgegevens | Betaling geweigerd | Geweigerd | geslaagd |
| TC-4.8 | US1 | Stuur zelf een prijs van € 0,01 mee | Server negeert die prijs en rekent € 6,50 | Server rekende € 6,50 | geslaagd |
| TC-4.9 | US2 | Stuur “opgegeten” als status via de API | HTTP 400 | HTTP 400; toegestaan: nieuw, bereiden, klaar | geslaagd |
| TC-4.10 | US1 | Gebruik een tafelnummer met scriptinhoud | Geen uitvoering; HTTP 404 | HTTP 404, niets uitgevoerd | geslaagd |
| TC-4.11 | US3 | Vijf opeenvolgende API-aanroepen meten | Gemiddelde reactietijd onder 500 ms | 5 ms over 5 requests; 16,7 ms over 75 op 04-11-2026 | geslaagd |

### Resultaten

| Meting | Uitslag |
| --- | --- |
| `portfolio-test.js` | **40/40** · 15 functioneel + 25 technisch · exitcode 0 |
| `eindtest-check.js` | **13/13** · exitcode 0 |
| Uitgevoerde controles | **53** in totaal; 12 van de 13 eindtestcontroles herhalen gedrag van de suite |
| Performance | **16,7 ms** gemiddeld over 75 aanroepen · traagste 117,5 ms · eis < 500 ms |

| User story | Functioneel | Technisch | Totaal | Uitkomst |
| --- | --- | --- | --- | --- |
| US1 · Betaalmodule | 8/8 | 8/8 | 16/16 | geslaagd |
| US2 · Statuskoppeling | 3/3 | 5/5 | 8/8 | geslaagd |
| US3 · Volledig proces | 4/4 | 12/12 | 16/16 | geslaagd |

| Endpoint | Aanroepen | HTTP | Gemiddeld | Mediaan | Traagste |
| --- | --- | --- | --- | --- | --- |
| `GET /api/menu` | 25 | 200 | 16,2 ms | 9,7 ms | 117,5 ms |
| `GET /api/voorraad/beschikbaar` | 25 | 200 | 14,8 ms | 11,5 ms | 34,1 ms |
| `GET /api/betalen/0000…` | 25 | 404 | 19,1 ms | 13,7 ms | 37,3 ms |
| **alle 75 aanroepen** | **75** | — | **16,7 ms** | **11,6 ms** | **117,5 ms** |

Ruwe uitvoer: [testrun-2026-11-04.txt](bewijs/testrun-2026-11-04.txt) en
[performance-2026-11-04.txt](bewijs/performance-2026-11-04.txt).

**Waarom 34/34 en 40/40 allebei kloppen.** Het rapport van 24-09-2026 (15:51,
commit `bc7913d`) beschrijft de suite zoals die toen was: 15 + 19 = 34. De ruwe
uitvoer van dezelfde middag (16:14) telt 15 + 25 = 40, omdat de suite met zes
technische controles is uitgebreid. Twee versies van dezelfde suite, geen
tegenstrijdig resultaat. De meting van 4 november gebruikt de versie met 40
controles.

### BUG-01 — de fout die ik zelf vond

| | |
| --- | --- |
| ID | BUG-01 · betaalpagina leest het sessie-id uit de query |
| Impact | De betaling kon niet worden afgerond: de pagina zocht de sessie op de verkeerde plek |
| Oorzaak | `useSearchParams()` in plaats van `useParams()`; de route is `/betalen/[id]`, het id zit in het pad |
| Oplossing | `useParams()` gebruikt en de routeparameter doorgegeven; commit [`2a9aca7`](https://github.com/Eliyah2/Las-tapas/commit/2a9aca7) |
| Hertest | Betaalflow opnieuw doorlopen; suite en eindtest daarna 40/40 en 13/13 |
| Registratie | SCRUM-38 is op 30-10-2026 aangemaakt: een registratie achteraf, geen bewijs van de vondstdatum |

De suite vond deze fout niet, omdat hij de API aanroept en niet door de pagina
klikt. Daarom zit de handmatige ronde in de aanpak. De structurele oplossing is
een regressietest op `/betalen/[id]` (V2).

## Wat ik niet claim

- De betaling is een demo met testkaarten; een echte bank en 3-D Secure zijn niet getest.
- De performancemeting is 75 opeenvolgende aanroepen, geen belastingtest met gelijktijdige gebruikers.
- De suite draait tegen een lokale productiebuild, niet tegen de live demo-site.
- Er is geen browserautomatisering en geen CI; de suites draaien handmatig.
- Een eerdere hertestpoging op een dev-server gaf 26/40 en 5/13 doordat de dev-server zelf vastliep; die mislukte run is niet bewaard.
- E7 is alleen handmatig gecontroleerd; van de betaalpagina is geen iPad-opname bewaard.

Open verbeterpunten: V2 regressietest voor `/betalen/[id]` · V3 onraadbaar
tafeltoken (A01) · V4 echte betaalprovider in testmodus · V5 belastingstest en CI
· V6 Supabase-koppeling afronden.

## Zo controleer je het

```bash
git clone https://github.com/Eliyah2/Las-tapas
cd Las-tapas
npm install
npm run build && npx next start -p 3200
```

In een tweede terminal:

```bash
node docs/checks/portfolio-test.js    # 40 controles, exitcode 0
node docs/checks/eindtest-check.js    # 13 controles, exitcode 0
```

Let op: `origin/master` loopt sinds 27-10-2026 voor met het Supabase-werk van
een teamgenoot. De gemeten versie is `2a9aca7` plus 23 gewijzigde bestanden uit
de project-ZIP van 04-11-2026. Op een latere master kunnen de uitkomsten
afwijken; dat staat ook in de PDF.

## Rubriek

De criteriumteksten staan letterlijk op pagina 2 van de PDF. Hier staat waar het
bewijs per criterium zit.

| Criterium | Bewijs | Waar |
| --- | --- | --- |
| W2 · T1 Ontwerp | E1–E9 in één tabel: elke eis heeft een ontwerp, een schema en een testcase | § W2 · De negen eisen · PDF p. 3 |
| W2 · T1 Schematechnieken | vijf schema's, elk met bron en datum | § W2 · De vijf schema's · PDF p. 4–6 |
| W2 · T2 Onderbouwing | tien keuzes met alternatief, argument en prijs; AVG en OWASP met restrisico | § W2 · De tien ontwerpbeslissingen · PDF p. 7–8 |
| W4 · T1 Aanpak | vijf testvormen, risicogestuurd; per vorm staat wat hij niet aantoont | § W4 · Testaanpak · PDF p. 9 |
| W4 · T1 Testscenario | 28 cases met data, verwacht en werkelijk resultaat | § W4 · De 28 testcases · PDF p. 10 |
| W4 · T2 Testen | 40/40 en 13/13, beide exitcode 0, op een productiebuild | § W4 · Resultaten · PDF p. 11 |
| W4 · T3 Testrapport | uitslag per user story, conclusie, BUG-01 met fix en hertest, grenzen | § BUG-01 · PDF p. 12 |

Er staat geen zelfbeoordeling en geen eindcijfer in dit dossier. De kaart wijst
per criterium het bewijs aan; het oordeel is aan de examinator.

## Bestanden in deze repo

```text
.
├── README.md
├── Examenportfolio-W2-W4-Eliyah-Impelmans.pdf   definitieve portfolio, 14 pagina's
├── assets/                                       vijf figuren uit de PDF
└── bewijs/
    ├── testrun-2026-11-04.txt                    volledige terminaluitvoer, 53 controles
    ├── performance-2026-11-04.txt                performancemeting, 75 aanroepen
    └── testcases-28.csv                          de 28 testcases als tabel
```

De PDF is de definitieve versie. Deze README is de leesbare samenvatting met
dezelfde feiten en dezelfde grenzen.

---

Eliyah Impelmans · MBO-4 Software Developer · 8 december 2026
Deze pagina is voor het laatst bijgewerkt op 11 december 2026.
