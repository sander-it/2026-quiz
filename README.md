# Eindejaarsquiz Meubilair 2027

Een quiz-app in game-showstijl (donkere tv-studio, naar De Slimste Mens) voor de vriendengroep op oudejaarsavond. Eén HTML-bestand, geen build. Externe onderdelen: Google Fonts, de Spotify-speler, MQTT.js en een QR-codegenerator (beide via cdn.jsdelivr.net).

## Gebruiken

Open de quiz via GitHub Pages op de laptop die aan de tv hangt: https://sander-it.github.io/2026-quiz/. Spelers scannen de QR-code met hun telefoon en antwoorden daar, zoals bij Kahoot. Spelers zonder telefoon voeg je met de hand toe; zij schrijven hun antwoord op.

Bij het openen van de site zie je altijd eerst de landingspagina. Stond er nog een spel open, dan staat daar een knop "Verder waar je was". "Start de quiz" gaat naar het menu met behoud van spelers en punten, en "Nieuw spel" in het menu begint helemaal opnieuw.

Zet eerst GitHub Pages aan: Settings → Pages → "Deploy from a branch", branch `main`, map `/ (root)`. De telefoons en de muziek werken niet in de Claude-artifactweergave, omdat die sandbox externe verbindingen blokkeert.

## Rondes

1. Algemene kennis 2026 (15 meerkeuzevragen)
2. Google Family Feud (8 vragen uit Google Year in Search 2026 voor Nederland, hardop; plek 1 = 6 punten, plek 2 = 5, en zo door tot plek 6 = 1 punt)
3. Wie heeft dit gezegd? (15 uitspraken, waaronder 3 twijfelachtige)
4. De artiestenketting (10 nummers, laatste letter van de ene artiest = eerste letter van de volgende)
5. Puzzel (8 kaarten met elk 3 verborgen antwoorden en 4 aanwijzingen per antwoord; de quizmaster typt het genoemde antwoord, goed = 4 punten, dus maximaal 12 per kaart; elke kaart heeft een timer van 1 minuut die je zelf start, daarna kan er niet meer getypt worden en onthul je de antwoorden)
6. Echt of AI? (15 koppen, 8 echt en 7 verzonnen)

## Antwoorden via de telefoon

- Op het startscherm staan een QR-code en een spelcode van 5 tekens. Later binnenkomers? Menu → "Telefoons laten meedoen".
- Meerkeuze, quotes en Echt of AI: grote knoppen op de telefoon. Bij "Toon antwoord" krijgt iedereen die via de telefoon antwoordde automatisch 1 punt of 0 punten. Je kunt daarna nog bijstellen met de plus- en minknoppen.
- Puzzel: de aanwijzingen staan op de tv, de telefoon zegt dat je hardop speelt.
- Muziek: spelers typen artiest en titel. Na elk nummer gaat het meteen door naar het volgende, zonder antwoord. Op de laatste vraag druk je op "Toon alle antwoorden": dan zie je alle 10 nummers met wat iedereen invulde en deel je per nummer zelf punten uit.
- Family Feud speel je hardop; de telefoon zegt dat ook.
- Op de tv zie je wie al geantwoord heeft, niet wát. Tot het onthullen kan iemand zijn antwoord nog wijzigen.
- De berichten gaan via een gratis publieke MQTT-broker (EMQX, met HiveMQ als reserve). Er gaat geen vraagtekst of goed antwoord over de lijn, alleen namen, gekozen antwoorden en scores. Die broker is openbaar, dus zet er niets geheims in.

## Spiekbriefje voor de quizmaster

Bij de Family Feud typ je een antwoord in de balk onder de lijst. Staat het erbij (kleine typefouten en een deel van het antwoord tellen ook), dan draait die rij om met een kleine animatie en kies je wie het raadde. Rijen met de hand openen kan nog steeds. Bij de Family Feud zijn de antwoorden op de tv verborgen. Via "Spiekbriefje" (menu, intro van de Feud en bij elke Feud-vraag) verschijnt een QR-code. Scan die zelf: je telefoon toont alle antwoorden van alle rondes, in de volgorde van dit spel. Na "Nieuw spel" verandert de volgorde, scan dan opnieuw.

## Husselen

Elk nieuw spel krijgt een andere volgorde van de vragen en van de antwoordopties A tot en met D. De muziekketting blijft altijd op volgorde, anders klopt de letterketting niet.

## Muziekronde afspelen en testen

De artiestenketting speelt de nummers zelf af via een onzichtbare Spotify-speler. Je hoort alleen de muziek: titel en artiest blijven verborgen tot je na het laatste nummer op "Toon alle antwoorden" drukt.

- Elk nummer begint op een willekeurig punt tussen 0:50 en 1:00. Met "Ander punt" kies je een nieuw startpunt.
- Met "Volgende vraag" start het volgende nummer vanzelf (uit te zetten).
- De quizmaster moet in die browser bij Spotify zijn ingelogd met Premium. Anders speelt Spotify maar 30 seconden vanaf het begin. De app waarschuwt daarvoor.
- Let op de mediabediening van de browser: sommige browsers tonen daar de titel. Open die niet op een gedeeld scherm.

Testen: zet Pages aan, log in op open.spotify.com in dezelfde browser, open de quiz, voeg twee testnamen toe, kies ronde 4 → Start ronde → "Speel fragment". Je moet muziek horen vanaf ongeveer 0:50 tot 1:00, zonder titel in beeld.

Een nummer wijzigen: pas in het `ROUNDS`-blok bij de ronde "muziek" het item aan. `sp` is het Spotify-track-ID (het stuk achter `/track/` in de Spotify-link). `artist` bepaalt de ketting-letter, `feat` is een optionele gastartiest.

## Vragen aanpassen

Alle inhoud staat bovenin `index.html` in het `ROUNDS`-blok. Pas daar de vragen, antwoorden en feitjes aan. Het goede antwoord staat altijd op plek `a` (meestal 0); de app husselt de opties zelf.

## Bediening

- Pijltje rechts en links: volgende en vorige vraag
- Spatiebalk: toon antwoord
- De tussenstand, de voortgang en de spelcode worden bewaard in de browser (localStorage)

## Eindstand

De eindstand is een onthulling in stappen, een beetje zoals bij Kahoot: aftellen met tromgeroffel, dan onthult het scherm plek 3 en plek 2, daarna volgt een spannende pauze ("En de winnaar is…"), de winnaar met kroon en vuurwerk, en als laatste de volledige tabel. Met "Overslaan" ga je meteen naar het eindresultaat. De telefoons zien de uitslag pas als de onthulling klaar is. Heeft de browser "minder beweging" aan, dan staat het eindresultaat meteen op het scherm.
