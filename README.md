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

## Vragen aanpassen

Alle inhoud staat bovenin `index.html` in het `ROUNDS`-blok. Pas daar de vragen, antwoorden en feitjes aan.

## Bediening

- Pijltje rechts en links: volgende en vorige vraag
- Spatiebalk: toon antwoord
- De tussenstand en de voortgang worden bewaard in de browser (localStorage)
