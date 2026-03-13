# Mehmet

**Ontwerpproces**
Deze week heb ik mijn vooral gericht op het opzetten van een goede basis voor ons project. Samen met mijn team heb ik gewerkt aan het oplossen van problemen met GitHub, zodat iedereen weer goed kon samen werken en code kon pushen en pullen.

Daarnaast hebben we verschillende onderzoek gedaan naar API's die we kunnen gebruiken voor ons concept. Hierdoor hebben we ook de definitieve doelgroep bepaald. Verder ik gewerkt aan het opzetten van de basisstructuur van de website. Wat ik wil meenemen naar volgende week is graag goed beginnen aan mijn code en hier stappen in maken.

**Reflectie op mijn rol in het team**

Wat ging goed
* Ik hielp actief met het oplossen van GitHub problemen
* Ik dacht mee over het concept en de doelgroep
* Ik werkte aan een goede basis voor het project

Wat kan beter
* Soms loop ik te lang vast zonder hulp te vragen
* Ik wil volgende week meer focus op mijn eigen component

**Feedback vragen**
* Past onze gekozen doelgroep bij ons concept?
Antwoord: Ja, jullie nieuwe doelgroep sluit mooi aan bij jullie wireframes en concept. Het is goed dat jullie de doelgroep hebben aangepast omdat jullie anders geen goede API konden gebruiken voor jullie matchende website.

* Is het slim dat we eerst veel tijd hebben gestoken in GitHub?
Antwoord: Nee, ik zou voortaan niet zoveel tijd besteden aan jullie GitHub maar meer oefenen met de lesstof en aan jullie eindopdracht werken want jullie hebben nu niet zo veel code voor jullie eindproduct waardoor jullie vanaf volgende week veel code gaan moeten schrijven.

# Sanna

**Ontwerpproces**
Naar aanleiding van de vorige feedbacksessie met de docenten hebben we als team besloten ons concept aan te passen. Ons oorspronkelijke idee was een matchingwebsite voor middelbare scholieren die een bijbaan zoeken, maar we konden geen geschikte API vinden voor deze doelgroep. Daarom hebben we de doelgroep veranderd naar volwassenen die een baan zoeken, omdat daar meer bruikbare vacature-API’s voor bestaan.
Daarnaast heb ik mij verdiept in linters en deze geïnstalleerd in ons project. Linters controleren code op fouten en zorgen ervoor dat iedereen volgens dezelfde code-regels werkt. Ook heb ik samen met mijn team ons GitHub-project gefixt, omdat we eerst veel errors kregen door problemen met branches. In het volgende proces wil ik verder werken aan de code van de matchingpagina.

**Reflectie op mijn rol in het team**

Wat ging goed
* Ik heb onderzocht of de API’s die we wilden gebruiken geschikt zijn voor onze filter- en sorteerfunctie.
* Ik heb linters geïnstalleerd en toegepast in het project.
* Ik heb meegeholpen om problemen in ons GitHub-project op te lossen.

Wat kan beter
* Ik wil meer tijd vrijmaken om aan het eindproduct te werken.
* Als ik iets uit de lesstof niet begrijp, moet ik sneller vragen stellen.


**Feedback vragen**
* Is het een logische ontwerpkeuze om de doelgroep te veranderen naar volwassenen?
Antwoord: Van verschillende groepjes heb ik als antwoord ontvangen dat het juist heel goed is dat we op tijd erachter zijn gekomen dat ons huidige doelgroep niet goed genoeg is om mee verder te gaan aangezien we geen passende API konden vinden.

* Zijn onze ontwerpkeuzes voor de filter- en sorteermogelijkheden duidelijk en bruikbaar voor de gebruiker?
Antwoord: Als antwoord hebben wij ontvangen dat wij voor ons zelf moeten nadenken welke filter- en sorteermogelijkheden passen bij onze nieuwe gekozen doelgroep. Dit puntje moeten we als team concreet verduidelijken voor ons zelf.

* Missen er nog belangrijke functies in ons ontwerp?
Antwoord: Van verschillende groepjes heb ik als antwoord gekregen dat onze functies tot nu toe goed zijn en dat er niet bepaalde functies zijn die missen binnen ons concept

# Benjamin

**Ontwerpproces**

Deze week heb ik vooral gewerkt aan de accountpagina's, dus registreren, inloggen en profiel aanmaken. Ik ben begonnen met de HTML en ben daarna overgegaan naar EJS. Daarbij liep ik tegen een fout aan waarbij de URL in de form action niet klopte met de route in de backend. Na wat debuggen had ik dat opgelost.

Daarnaast hebben we als team nagedacht over welke API we gaan gebruiken. We hadden drie opties bekeken: JSearch via RapidAPI, Adzuna en de ESCO API. JSearch gaf niet echt relevante resultaten voor ons concept. De ESCO API is een Europese API met beroepen en vaardigheden, maar die levert geen echte vacatures. Adzuna bleek uiteindelijk de beste optie omdat die meer parttime vacatures heeft en goed te filteren is. We hebben ook besloten de doelgroep aan te passen van middelbare scholieren naar volwassenen, omdat er voor die groep gewoon veel meer bruikbare API's beschikbaar zijn.

Ook hebben we wat tijd gestoken in het fixen van GitHub, want we hadden problemen met branches waarbij pushen en pullen niet goed ging.

Qua backend heb ik al een werkende basis staan. Registreren en inloggen werken, wachtwoorden worden gehashed met bcrypt en sessies worden bijgehouden met express-session. Stap 1 van het profiel aanmaken werkt ook, de ingevulde gegevens worden opgeslagen in MongoDB.

**Reflectie op mijn rol in het team**

**Wat ging goed**

* Ik heb een werkende basis voor de accountpagina's, registreren en inloggen werken
* Wachtwoorden worden veilig opgeslagen met bcrypt
* Ik heb actief meegedacht over de API-keuze en de doelgroepwijziging
* GitHub-problemen heb ik opgelost zodat het team weer goed kon samenwerken

**Wat kan beter**

* Stap 2 van het profiel is nog niet gekoppeld aan de backend, Multer voor cv-uploads moet nog worden geïntegreerd
* Ik wil validatie toevoegen aan stap 1 zodat velden niet leeg opgeslagen kunnen worden
* De foutmeldingen in de views kunnen duidelijker zodat gebruikers beter zien wat er misgaat
* De dashboardpagina moet nog worden uitgebouwd zodat gebruikers hun profielgegevens kunnen zien
* Ik check al of een e-mailadres al bestaat bij registreren, maar er is nog geen goede melding als iemand probeert in te loggen met een account dat niet bestaat versus een verkeerd wachtwoord, dit wil ik duidelijker maken

**Feedback vragen**

* Is de keuze om de doelgroep te veranderen naar volwassenen een logische ontwerpkeuze?
Antwoord: Ja, want jullie doelgroep was te specifiek en te gericht naar een klein groepje namelijk middelbare scholieren die willen beginnen met werken. Het is de juiste keuze dat jullie de doelgroep hebben verbreed. Ook is het goed dat jullie meer API's kunnen vinden en daardoor meer opties hebben voor jullie website.

* Zijn mijn accountpagina's qua opbouw al goed genoeg om straks de rest aan te koppelen?
Antwoord: 
* Klopt de volgorde van de profielstappen vanuit gebruikersperspectief, of zou je iets anders indelen?
Antwoord: Ja de volgorde klopt, ik zou alleen kijken of de flow lekker loopt. 
### Na de feedbacksessie

Tijdens de feedbacksessie hebben wij algemene feedback gekregen op het concept en de werking van onze website. Zo werd aangegeven dat Zo werd aangegeven dat het niet nodig is om binnen de applicatie zelf een gesprek in te plannen met een bedrijf. In plaats daarvan kunnen wij bij een vacature eenvoudig het telefoonnummer of e-mailadres van het bedrijf tonen, zodat de gebruiker buiten de website om verder contact kan opnemen.

Er werd ook geadviseerd om op de vacaturepagina een automatische melding te tonen wanneer een gebruiker reageert op een vacature. Op deze manier krijgt de gebruiker direct feedback dat de sollicitatie succesvol is verstuurd en dat het bedrijf later contact zal opnemen.



