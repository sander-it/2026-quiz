# Oud & Nieuw Quiz 2026

Een vrolijke quiz-app voor de vriendengroep op oudejaarsavond. Eén HTML-bestand, geen build en geen dependencies (alleen Google Fonts via CDN).

## Gebruiken

Open `index.html` in een browser, voeg de spelers toe en laat de quizmaster het scherm bedienen. Iedereen anders schrijft de antwoorden op papier of roept ze.

## Rondes

1. Algemene kennis 2026 (15 meerkeuzevragen)
2. Google Family Feud (6 vragen)
3. Wie heeft dit gezegd? (15 uitspraken)
4. De artiestenketting (10 nummers, laatste letter van de ene artiest = eerste letter van de volgende)
5. Inschattingsronde (15 getallen, 2 punten voor de dichtstbijzijnde, 1 voor de tweede)
6. Echt of AI? (15 koppen, 8 echt en 7 verzonnen)

## Muziekronde afspelen

De artiestenketting speelt de nummers zelf af via een onzichtbare Spotify-speler. Je hoort alleen de muziek: titel en artiest blijven verborgen tot je op "Toon antwoord" drukt.

- Elk nummer begint op een willekeurig punt tussen 0:50 en 1:00 (ongeveer het refrein). Met "Ander punt" kies je een nieuw startpunt.
- De nummers komen in kettingvolgorde. Met "Volgende vraag" start het volgende nummer vanzelf (uit te zetten met de knop "Volgend nummer automatisch").
- Dit werkt alleen als de quiz als gewone website draait, bijvoorbeeld via GitHub Pages: https://sander-it.github.io/2026-quiz/. In een sandbox zoals een Claude-artifact blokkeert de browser de Spotify-speler. Dan toont de app een melding met een noodoptie.
- De quizmaster moet in die browser bij Spotify zijn ingelogd (Premium). Anders speelt Spotify maar 30 seconden vanaf het begin af en kan het startpunt niet kloppen. De app waarschuwt daarvoor.
- Zet het geluid van het tabblad aan en let op de mediabediening van de browser: sommige browsers tonen daar de titel van het nummer. Open die niet op een gedeeld scherm.

Een nummer wijzigen: pas in het `ROUNDS`-blok bij de ronde "muziek" het item aan. `sp` is het Spotify-track-ID (het stuk achter `/track/` in de Spotify-link). `artist` bepaalt de ketting-letter, `feat` is een optionele gastartiest.

## Vragen aanpassen

Alle inhoud staat bovenin `index.html` in het `ROUNDS`-blok. Pas daar de vragen, antwoorden en feitjes aan.

## Bediening

- Pijltje rechts en links: volgende en vorige vraag
- Spatiebalk: toon antwoord
- De tussenstand en de voortgang worden bewaard in de browser (localStorage)
