# 1. Algemene regels
* Code moet leesbaar en consistent zijn.
* Geen directe push naar main of dev.
* Pull Requests zijn verplicht.
* Houd code simpel en duidelijk.

# 2. Variabelen
* Variabelen zijn in het Engels.
* Gebruik camelCase.
* Gebruik const als standaard.
* Gebruik let alleen wanneer her-toewijzing nodig is.
* Gebruik geen var.

## Voorbeeld:
const gebruikersNaam = 'naam'
let aantalPogingen = 0
const isIngelogd = false

# 3. Functies
* Geen anonieme functies toegestaan, behalve als callback bij async functies.
* Elke functie moet een naam hebben.
* Gebruik camelCase.
* Eén verantwoordelijkheid per functie.
* Functies blijven zo klein mogelijk.

## Niet toegestaan:
gebruikers.find(function(u) {
  return u.id === 1
})

## Wel toegestaan:
function vindGebruikerOpId(gebruiker) {
  return gebruiker.id === 1
}
gebruikers.find(vindGebruikerOpId)

# 4. Naamgeving
* Bestandsnamen: lowercase/kebab-case
* Variabelen en functies: camelCase
* Constants: UPPER_SNAKE_CASE

# 5. Comments
* Comments altijd in het Nederlands.
* Gebruik alleen //
* Leg uit waarom, niet wat de code letterlijk doet.

## Voorbeeld:
// We trekken 1 af omdat arrays bij index 0 beginnen

# 6. Formatting
* We gebruiken Prettier voor formatting.
* Geen puntkomma's aan het einde van regels.

# 7. Definition of Done
Een feature is klaar wanneer:
* De code werkt.
* Geen anonieme functies aanwezig zijn, behalve als callback.
* Naamgeving correct is (Engels + camelCase).
* Formatting klopt.
* Pull Request is gereviewd.

# GitHub Strategie

## Branches
* main is altijd stabiel en werkend.
* dev is de integratiebranch.
* Iedereen werkt in een eigen persoonlijke branch.
* Merges naar dev via PR.

## Pull Requests
* PR is verplicht voor merge naar dev en main.
* Kleine PR's hebben voorkeur.

## Code Reviews
* Minimaal 1 reviewer verplicht.
* Reviewer controleert of de code werkt en de coding rules gevolgd zijn.

## Mergen & Conflicts
* We mergen naar dev als een component klaar is.
* Conflicts worden opgelost in de persoonlijke branch.
* Grote conflicten lossen we samen op.