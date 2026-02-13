# 1. Algemene regels
We werken met Trello voor takenverdeling.
Code moet leesbaar en consistent zijn.
Geen directe push naar main.
Pull Requests zijn verplicht.
Houd code simpel en duidelijk.

# 2. Variabelen
Variabelen zijn in het Nederlands.
Gebruik camelCase.
Gebruik const als standaard.
Gebruik let alleen wanneer her-toewijzing nodig is.
Geen var.

## !!! Voorbeeld:
const gebruikersNaam = 'Benji'
let aantalPogingen = 0
const isIngelogd = false

# 3. Functies
Geen anonieme functies toegestaan.
Elke functie moet een naam hebben.
Gebruik camelCase.
Eén verantwoordelijkheid per functie.
Functies blijven zo klein mogelijk.



## !!! Niet toegestaan:
gebruikers.find(function(u) {
  return u.id === 1
})

## !!! Wel toegestaan:
function vindGebruikerOpId(gebruiker) {
  return gebruiker.id === 1
}

gebruikers.find(vindGebruikerOpId)



# 4. Naamgeving
Bestandsnamen: lowercase
Variabelen en functies: camelCase
Constants: UPPER_SNAKE_CASE

# 5. Comments
Comments altijd in het Nederlands.
Gebruik alleen //
Leg uit waarom, niet wat de code letterlijk doet.

## Voorbeeld:
// We trekken 1 af omdat arrays bij index 0 beginnen


# 6. Formatting
We gebruiken de Prettier extensie om de code netjes te maken.
Max 100–120 tekens per regel.
Geen puntkomma's (;) aan het einde van regels.
Consistente spacing.

# 7. Definition of Done
Een feature is klaar wanneer:
De code werkt.
Geen anonieme functies aanwezig zijn.
Naamgeving correct is (Nederlands + camelCase).
Formatting klopt.
Pull Request is gereviewd.