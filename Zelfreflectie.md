# Benjamin

## Mijn rol binnen het team

Tijdens dit project was ik verantwoordelijk voor de account- en authenticatiepagina's en het systeem waarmee bedrijven vacatures kunnen toevoegen. Binnen het team vervulde ik vaak een technische leidersrol. Als er vragen waren over de backend, routing of de koppeling met MongoDB, werd er vaak bij mij aangeklopt. Dat vond ik prettig, maar het bracht ook verantwoordelijkheid met zich mee.

## Mijn aanpak tijdens het project

Het lastigste aan mijn component vond ik het werken met de API in combinatie met de formulieren. Ik had vaak het idee dat alles goed stond, maar dan bleek er toch weer iets niet te kloppen. Vooral de sectoren die ik uit de API haalde, sloten niet goed aan op wat er in het formulier stond.

Ook de API zelf vond ik soms lastig om te begrijpen. De documentatie was niet altijd duidelijk, waardoor ik eerst moest uitzoeken hoe de data precies in elkaar zat voordat ik het kon gebruiken. Dit kostte uiteindelijk meer tijd dan ik had verwacht. Aan de andere kant heb ik hier wel veel van geleerd, vooral over het werken met externe data en hoe belangrijk het is dat frontend en backend goed op elkaar aansluiten.

Daarnaast heb ik meegedacht over de keuze voor de API. We hebben verschillende opties bekeken, zoals JSearch, de ESCO API en Adzuna. Uiteindelijk hebben we gekozen voor Adzuna, omdat die het beste aansloot op ons project, vooral door het aanbod aan parttime vacatures en de filtermogelijkheden.

Inmiddels hebben we als team besloten om vacatures niet meer via een API op te halen, maar vanuit onze eigen database. De API gebruiken we nu alleen nog voor de filters, zoals skills, locatie en vakgebied. Dat past uiteindelijk beter bij wat we willen bouwen.

## Feedback en leerpunten

Uit de feedbacksessies kwamen een paar punten naar voren waar we echt iets mee konden.

Zo kregen we het advies om geen interne gespreksplanning te bouwen, maar het gewoon simpel te houden door de contactgegevens van het bedrijf te tonen. Dat maakt mijn component niet alleen overzichtelijker, maar ook realistischer.

Daarnaast werd gezegd dat er bij het reageren op een vacature een duidelijke bevestiging moet komen, zodat de gebruiker weet dat de sollicitatie is verstuurd. Ook kwam naar voren dat formulier gegevens nu verdwijnen als er een fout zit in het formulier. Dit ga ik aanpassen, zodat ingevulde velden gewoon blijven staan en gebruikers niet alles opnieuw hoeven in te vullen.

Wat ik zelf vooral heb meegenomen, is dat ik soms te veel bezig was met mijn eigen onderdelen. Ik wilde vooral dat alles werkte, maar vergat af en toe om mijn keuzes te delen met het team. Voor de volgende keer wil ik daar bewuster mee omgaan. Als ik iets technisch aanpas, wil ik eerst even nadenken: heeft dit invloed op anderen? Zo ja, dan gewoon even kort overleggen of een berichtje sturen. Dat kost weinig tijd, maar kan wel veel gedoe achteraf voorkomen.

## Samenwerking en werkwijze

Omdat ik best wat technische kennis had, merkte ik dat teamgenoten vaak naar mij toe kwamen als iets niet werkte. Dat vond ik helemaal prima, maar ik merkte ook dat ik soms dingen aanpaste zonder dit eerst even te overleggen.

Bijvoorbeeld in de routestructuur: daar heb ik dingen veranderd die ook invloed hadden op pagina’s van anderen, zonder dat zij dat wisten. Daardoor kwamen ze er later pas achter dat iets ineens niet meer werkte, wat natuurlijk niet ideaal is.

Dit heeft mij wel laten inzien dat technische kennis ook een bepaalde verantwoordelijkheid met zich meebrengt. Juist omdat ik meer overzicht had over de backend, had ik mijn keuzes beter moeten delen met het team in plaats van stil door te werken.

## Hulpvragen en ontwikkelpunten

Wat ik vooral heb geleerd, is dat alleen technisch sterk zijn niet genoeg is als je een meer leidende rol hebt binnen een team. Ik wil beter worden in het delen van mijn keuzes, zodat iedereen weet wat er verandert en waarom.

Daarnaast wil ik mezelf verder ontwikkelen in het werken met API’s. Vooral in hoe je sneller begrijpt hoe de data is opgebouwd en hoe je voorkomt dat je lang blijft hangen op dingen die niet goed op elkaar aansluiten, zoals verschillen tussen wat de API teruggeeft en wat je formulier verwacht.

# Sanna

## Mijn rol binnen het team

Tijdens dit project was ik verantwoordelijk voor de matching- en filterfunctionaliteit. Ik zorgde ervoor dat gebruikers en vacatures goed aan elkaar gekoppeld konden worden op basis van hun voorkeuren, en dat de filters logisch en bruikbaar werkten. Daarnaast heb ik de linters in ons project opgezet en meegedacht over welke API het beste zou passen voor onze filter- en sorteerfunctie.

## Mijn aanpak tijdens het project

Het lastigste aan mijn component vond ik het werkend krijgen van het matchingsysteem. De logica achter de matches klopte eigenlijk wel: zowel de gebruiker als het bedrijf moesten elkaar accepteren voordat er een match zichtbaar werd, en in de database zag ik ook dat dit goed werd opgeslagen. Alleen op de pagina zelf verscheen er niks.

Dat maakte het juist frustrerend, omdat de data er wel was, maar niet goed werd weergegeven voor de gebruiker. Ik heb hier best veel tijd in gestoken door routes te controleren, de EJS-templates na te lopen en te kijken welke data er precies naar de view werd gestuurd. Uiteindelijk vond ik waar het misging, maar dat kostte wel wat moeite. Waar ik ook tegen aan liep is dat ik eerst de vacatures uit een API haalde maar achteraf tijdens een feedback moment ben ik erachter gekomen dat dit niet de juiste aanpak is omdat een bedrijf zelf vacatures moet kunnen plaatsen voor een daadwerkelijke match. Daarom heb ik ervoor gekozen om de api te verwijderen uit de matching pagina. De vacatures die het bedrijf aanmaakt worden tegenwoordig opgeslagen in MongoDB. Ook heb ik de vormgeving van de vacature kaarten gewijzigd. Dit werd namelijk eerst getoond in een carrousel maar achteraf heb ik geconcludeerd dat het beter is om de vacatures in een lijst te tonen. Dit past beter in combinatie met de filtergebruik.

Wat ik hier vooral van heb geleerd, is dat dit soort problemen anders zijn dan een gewone error. Als je geen foutmelding krijgt maar de pagina blijft leeg, moet je veel systematischer zoeken waar het probleem zit.

## Feedback en leerpunten 

Wat ik vooral heb meegenomen uit de feedbacksessies, is dat mijn onderdeel  de filtering  nog concreter moest worden gemaakt voor de nieuwe doelgroep. We hadden de filters nog niet echt afgestemd op volwassenen die een baan zoeken, en dat werd ook terecht benoemd. Ik voelde zelf al dat de filters nog te algemeen waren, maar had daar nog niet echt iets mee gedaan. Door de feedback ben ik daar bewuster over gaan nadenken: welke filters zijn nou echt relevant voor deze doelgroep?

Daarnaast vond ik het wel fijn om te horen dat de matchingflow simpeler mag. We hoeven geen interne gespreksplanning te bouwen, maar kunnen gewoon de contactgegevens van het bedrijf tonen. Dat sluit beter aan bij wat ik al aan het maken was en maakt het geheel ook realistischer.

De keuze om vacatures voortaan uit de database te halen in plaats van via een API had wel meteen impact op mijn werk. Mijn matchinglogica was namelijk gebaseerd op API-data, dus dat moet ik aanpassen. De API gebruik ik nu alleen nog voor de filters, wat eigenlijk ook logischer voelt dan hoe we het eerst hadden bedacht.

## Hulpvragen en ontwikkelpunten

Wat ik vooral wil verbeteren, is hoe ik debug wanneer er geen foutmelding is, maar iets gewoon niet werkt. Ik merk dat ik dan soms te lang zoek zonder echt structuur. Ik wil leren hoe ik dit systematischer aanpak, zodat ik sneller kan achterhalen waar het probleem zit, of dat nou in de route, controller of view is.

Daarnaast wil ik mijn matchinglogica verder uitwerken. Op dit moment worden matches wel goed opgeslagen in de database, maar ze moeten ook duidelijk zichtbaar worden voor beide partijen op de pagina. Dat is iets waar ik nog verder aan wil werken.

# Mehmet

## Mijn rol binnen het team

Tijdens dit project was ik verantwoordelijk voor de homepage en het favorieten systeem. Ik heb zowel aan de front-end gewerkt als aan de koppeling met de backend, zodat gebruikers vacatures konden opslaan en verwijderen en dit ook echt werd opgeslagen in de database (MongoDB).

In de beginfase heb ik ook geholpen met het oplossen van GitHub-problemen, zodat we weer goed samen konden werken en dingen konden pushen en pullen zonder fouten. Daarnaast heb ik meegedacht over het concept van de website, de keuze voor de API en uiteindelijk ook over het aanpassen van de doelgroep.

## Mijn aanpak tijdens het project

Tijdens het project merkte ik dat ik vaak zelfstandig aan de slag ging, vooral als ik tegen technische problemen aanliep. Ik probeerde bugs en errors eerst zelf op te lossen voordat ik anderen erbij betrok. Daardoor kreeg ik dingen meestal wel werkend en boekte ik snel resultaat.

Tegelijkertijd merkte ik dat dit ook een nadeel had. Ik nam mijn team niet altijd goed mee in wat ik deed, waardoor het soms onduidelijk was wat ik precies had aangepast of waarom ik bepaalde keuzes had gemaakt.

Uit de feedbacksessie kwam ook naar voren dat we als team in het begin best veel tijd kwijt waren aan het fixen van GitHub. Achteraf gezien hadden we die tijd beter kunnen gebruiken voor de lesstof en het verder bouwen van ons product.

Wat ik hieruit heb geleerd, is dat technische dingen zoals GitHub belangrijk zijn, maar dat je daar niet te lang in moet blijven hangen. Het is belangrijk om de balans te houden en te blijven focussen op het eindproduct.

## Feedback en leerpunten

Uit de feedbacksessies kwam naar voren dat ik goed ben in het oplossen van technische problemen en dat ik doorzet als iets niet meteen werkt. Dat herken ik ook wel bij mezelf. Tegelijkertijd kreeg ik terug dat ik meer moet communiceren met mijn team en beter moet uitleggen waarom ik bepaalde keuzes maak.

Naast persoonlijke feedback hebben we als team ook inhoudelijke feedback gekregen op ons concept. Zo werd de doelgroepwijziging van middelbare scholieren naar volwassenen als een goede en logische stap gezien, omdat er voor die doelgroep meer bruikbare vacature-API’s beschikbaar zijn.

Ook kregen we het advies om geen interne gespreksplanning te bouwen, maar het juist simpel te houden door de contactgegevens van het bedrijf te tonen. Daarnaast werd aangegeven dat het belangrijk is om bij het reageren op een vacature een duidelijke bevestiging te tonen, zodat de gebruiker weet dat de sollicitatie is verzonden.

Door deze feedback hebben we ons concept kunnen versimpelen en realistischer gemaakt. We merkten dat het beter is om niet te veel functies tegelijk te willen bouwen, maar te focussen op wat echt werkt en waarde toevoegt voor de gebruiker.

## Samenwerking en werkwijze

Tijdens het project merkten we dat we linters wel hadden geïnstalleerd, maar eigenlijk bijna niet gebruikten. Daardoor zat er soms verschil in hoe we code schreven en kostte het later extra tijd om dingen netjes samen te voegen.

Ook zijn we meerdere keren tegen merge conflicts aangelopen. Dit kwam vooral doordat we tegelijk in dezelfde bestanden werkten zonder dit goed met elkaar af te stemmen. Op het moment zelf hebben we dit wel goed opgelost door contact te zoeken en samen te kijken wat de juiste oplossing was, maar achteraf gezien hadden we dit beter kunnen voorkomen.

Na de laatste feedbacksessie hebben we als team ook een aantal grotere keuzes gemaakt. Zo gaan we een duidelijke huisstijl ontwikkelen voor Collego, met vaste kleuren, typografie en een consistente stijl. Bedrijven krijgen een eigen account, zodat zij zelf vacatures kunnen toevoegen en beheren.

Tot slot hebben we gekeken naar de formulieren op de website. Hierbij zorgen we ervoor dat ingevulde gegevens blijven staan als er een foutmelding is, zodat gebruikers niet alles opnieuw hoeven in te vullen. Door deze keuzes hebben we meer richting gekregen in het project en is het product ook realistischer geworden.

## Wat ik de volgende keer anders doe

* Vaker communiceren over waar ik aan werk, zodat teamgenoten mijn voortgang begrijpen.
* Vaker pullen voordat ik begin met werken, om merge conflicts te voorkomen.
* Linters actief gebruiken als onderdeel van mijn dagelijkse workflow.
* Eerder hulp vragen in plaats van lang vastlopen op een probleem.

## Hulpvragen en ontwikkelpunten

Tijdens dit project heb ik gemerkt dat ik mij nog verder wil ontwikkelen in het samenwerken binnen een team. Ik wil mijn stappen en keuzes duidelijker maken voor de rest van het team.

Daarnaast wil ik eraan werken om eerder hulp te vragen in plaats van alles eerst zelf te proberen op te lossen. Soms kost dat namelijk onnodig veel tijd en zorgt het ervoor dat anderen minder betrokken zijn.

Ook wil ik beter leren onderbouwen waarom ik iets op een bepaalde manier bouw. Nu focus ik me vooral op dat iets werkt, maar ik wil de volgende keer ook duidelijk kunnen uitleggen waarom mijn oplossing de beste keuze is.
