# 1. Algemene regels
* We werken met Trello voor taakverdeling.
* Code moet leesbaar en consistent zijn.
* Geen directe push naar main.
* Pull Requests zijn verplicht.
* Houd code simpel en duidelijk.

# 2. Variabelen
* Variabelen zijn in het Nederlands.
* Gebruik camelCase.
* Gebruik const als standaard.
* Gebruik let alleen wanneer her-toewijzing nodig is.
* Gebruik geen var.

## Voorbeeld:
const gebruikersNaam = 'Benji'
let aantalPogingen = 0
const isIngelogd = false

# 3. Functies
* Geen anonieme functies toegestaan.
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
* Bestandsnamen: lowercase
* Variabelen en functies: camelCase
* Constants: UPPER_SNAKE_CASE

# 5. Comments
* Comments altijd in het Nederlands.
* Gebruik alleen //
* Leg uit waarom, niet wat de code letterlijk doet.

## Voorbeeld:
// We trekken 1 af omdat arrays bij index 0 beginnen


# 6. Formatting
* 2 spaties inspringen.
* Maximaal 100–120 tekens per regel.
* Geen puntkomma’s (;) aan het einde van regels.
* Consistente spacing.
* We gebruiken Prettier voor formatting.

# 7. Definition of Done
* Een feature is klaar wanneer:
* De code werkt.
* Geen anonieme functies aanwezig zijn.
* Naamgeving correct is (Nederlands + camelCase).
* Formatting klopt.
* Pull Request is gereviewd.



# GitHub Strategie
## Branches
* main is altijd stabiel en werkend.
* Iedereen werkt in een eigen branch per feature of fix.
## Branch naamgeving
* feature/<naam>
* fix/<naam>
* refactor/<naam>
### Voorbeelden:
* feature/login
* fix/register-validatie

# Issues & Taken
* Elke taak start als een GitHub Issue.
* Issue bevat korte beschrijving + acceptatiecriteria.
* Issue wordt gekoppeld aan een teamlid.
* Issue wordt gesloten via de Pull Request (bijv. Closes #12).

# Pull Requests
* PR is verplicht voor merge naar main.
* PR bevat:
** Wat is er gedaan
** Hoe te testen
** Screenshot bij UI wijzigingen
** Kleine PR’s hebben voorkeur.

# Code Reviews
* Minimaal 1 reviewer verplicht.
* Reviewer controleert:
** Werkt de feature?
** Zijn de coding rules gevolgd?
** Is de code logisch gestructureerd?

# Mergen & Conflicts
* We mergen na elke afgeronde feature.
* Voor het openen van een PR:
** Eerst main ophalen.
** Branch up-to-date maken.
* Conflicts worden opgelost in de feature branch.
* Grote conflicten lossen we samen op.