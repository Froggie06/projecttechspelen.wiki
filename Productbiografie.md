## Ideegeneralisatie:
We hebben naar 3 ideeën gekeken:
- True crime case matcher -> geen goede API toepasbaar voor dit idee
- Find your dealer -> Ethisch niet helemaal oké
- Mobile games matcher -> goede API beschikbaar en haalbaar

Onderbouwing: We hebben voor de mobile games matcher gekozen, omdat hier een goede API beschikbaar voor is en ons concept ook haalbaar is.

## Gebruikersbelangen:
### Gebruiksgemak
- Eenvoudig een account kunnen aanmaken
- Makkelijk kunnen matchen met een eenvoudig interface
- Snelle en simpele navigatie tussen profiel en matches
- Discord kunnen linken (voor contact)
- Weergave van game-statistieken 
- Werkt goed op mobiel

Onderbouwing: Deze functies zorgen ervoor dat de website gemakkelijk te gebruiken is voor alle gebruikers. Door de focus te leggen op eenvoudig gebruik en snelheid kunnen gebruikers zonder moeite matches vinden. We kiezen express voor een mobiele vormgeving, omdat onze match website gaat over matches vinden met mobiele games. Zo kunnen onze gebruikers makkelijk tussen hun apps switchen, tussen hun games kijken en mensen vinden om mee te gamen.

### Gebruikersmatching
- Regio
- Soort game
- Casual of competitive

Onderbouwing: We matchen gebruikers op basis van regio, soort game en casual of competitieve qua speelstijl. Deze onderdelen zorgen ervoor dat spelers met vergelijkbare game interesses worden gematched. We hebben hiervoor gekozen, omdat ze de grootste impact hebben op de gebruikerservaring en tegelijkertijd haalbaar zijn binnen het project.

### Privacy en veiligheid
- Encrypted gegevens
- Mogelijkheid om regio niet mee te kunnen nemen in de matching
- Rapporteren en blokkeren van andere gebruikers
- Beveiligde login en data opslag

Onderbouwing: Met deze functies zorgen we ervoor dat onze gebruikers met vertrouwen onze website kunnen gebruiken. Door de security die de website hanteert beschermen wij de gegevens van de gebruikers en hebben zij zelf ook controle over hun informatie.

### Interactie
- Mogelijkheid voor een match
- Uitnodingen sturen om met elkaar te kunnen spelen
- Profielen bekijken van andere spelers

Onderbouwing: Deze functies zorgen ervoor dat de gebruikers interactief met elkaar in contact kunnen komen. Ze hebben zelf de keuze met wie ze willen spelen.

## Technische analyse:
### Login 
- Via Discord
- Via gamecenter
- Zelf een log in bouwen

Onderbouwing: We hebben er voor gekozen om zelf een login functie te bouwen. Dit heeft met name te maken met het feit dat gamecenter het door privacy-wetgeving simpelweg niet toe laat om daarmee in te kunnen loggen en met Discord is het te veel in te weinig tijd om dit volledig en goed te kunnen aanpakken.

### Filteren en sorteren
- Front-end
- Back-end

Onderbouwing: We doen het filteren en sorteren in de back-end, omdat de data uit een database wordt opgehaald. Door de functie direct bij de database uit te voeren, hoeven we alleen de relevante resultaten naar de view te sturen.

### API
- Via de view laden
- Via de server

Onderbouwing: Wij hebben er voor gekozen om de API te fetchen via de server. Dit heeft er mee te maken dat er secret code nodig is voor deze API om deze te laten werken. Daardoor hebben wij niet een keus dan dit in de server te doen. Anders staat onze client_ID online op GitHub en dat willen we voorkomen.

### Security
- Loguit sessie
- Salt op 10

Onderbouwing: Gebruikers moeten zich iedere keer als ze de website openen, inloggen. Dat heeft ermee te maken dat wij ze automatisch na een uur dat ze niet actief zijn op de website terug naar het log in scherm brengen, in verband met security. We hebben ervoor gekozen om de standaard salt te laten op 10, dit omdat 1 van onze vereisten is dat de website snel werkt en met een hogere salt wordt deze trager bij het maken/aanpassen van het wachtwoord.

### Matching
- Op basis van percentage
- Op basis van swipen

Onderbouwing: Wij hebben er voor gekozen om de matching te laten basesren op percentage. Het swipen vonden wij te veel op tinder lijken en we willen dat de gebruikers met iedereen kunnen matchen en ze ook opnieuw tegen kunnen komen. Daarom doen we het op basis van percentage, zodat het hoogste percentage bovenaan komt te staan.

## Doelgroep:
Onze doelgroep zijn gamers die opzoek zijn naar andere gamers om mobiele multiplayer games mee te kunnen spelen. Ze willen nieuwe mensen ontmoeten met dezelfde interesse in games, samen gamen en teams vormen. Deze doelgroep hecht waarde aan sociale interactie, competitie en plezier. Ze gebruiken mobiele platforms om laagdrempelig contact te leggen met andere gamers om samen te gaan gamen.

## Job stories
1. Wanneer ik voor het eerst de website bezoek, wil ik snel een account kunnen aanmaken, zodat ik direct kan beginnen met het vinden van andere spelers.
2. Wanneer ik mijn profiel wil bekijken of aanpassen, wil ik een duidelijk en overzichtelijk profiel, zodat ik makkelijk mijn data kan inzien en aanpassen.
3. Wanneer ik op zoek ben naar andere gamers, wil ik makkelijk door matches kunnen navigeren, zodat ik snel iemand kan vinden om mee te gamen.
4. Wanneer ik de website gebruik, wil ik dat de interface goed werkt, zodat ik ook makkelijk mijn matches kan bekijken.
5. Wanneer de API tijdelijk niet beschikbaar is, wil ik dat de website dit duidelijk aangeeft, zodat ik begrijp waarom bepaalde informatie ontbreekt.
6. Wanneer ik mijn favoriete games heb ingevuld, wil ik spelers vinden die dezelfde games spelen, zodat we samen kunnen spelen.
7. Wanneer ik mijn account aanmaak, wil ik dat mijn persoonlijke gegevens veilig worden opgeslagen, zodat mijn privacy beschermd blijft.
8. Wanneer ik mijn profiel instel, wil ik kunnen bepalen welke informatie zichtbaar is voor andere gebruikers, zodat ik controle heb over mijn privacy.
9. Wanneer ik ongewenst gedrag ervaar van een andere gebruiker, wil ik die gebruiker kunnen blokkeren of rapporteren, zodat ik veilig gebruik kan maken van de website.
10. Wanneer ik een gebruiker interessant vind, wil ik hun profiel kunnen bekijken, zodat ik meer informatie over hun favoriete games kan zien.
11. Wanneer ik een match heb gevonden, wil ik een uitnodiging kunnen sturen om samen te kunnen gamen, zodat we direct kunnen beginnen met gamen.
12. Wanneer ik nieuwe vriendverzoeken krijg, wil ik hiervan een melding ontvangen in de website, zodat ik zie wanneer ik een vriendverzoek heb.
13. Wanneer ik al met iemand gematcht heb, wil ik een overzicht van mijn matches kunnen bekijken, zodat ik makkelijk terug kan vinden met wie ik kan gamen.
14. Wanneer ik de website gebruik, wil ik dat pagina’s snel laden, zodat ik zonder vertraging door matches kan bladeren.
15. Wanneer ik door profielen van andere spelers blader, wil ik duidelijk kunnen zien welke games we gemeen hebben, zodat ik snel kan beoordelen of we goed bij elkaar passen.
16. Wanneer ik een fout maak bij het invullen van mijn gegevens, wil ik een duidelijke foutmelding krijgen, zodat ik weet wat ik moet aanpassen.
17. Wanneer ik mijn favoriete games toevoeg, wil ik kunnen zoeken op naam van een game, zodat ik snel de juiste game kan vinden.
18. Wanneer ik een account heb aangemaakt, wil ik eenvoudig kunnen inloggen en uitloggen, zodat ik mijn account veilig kan beheren.
19. Wanneer ik de website langere tijd gebruik, wil ik dat mijn sessie veilig blijft maar automatisch uitlogt na een periode van inactiviteit, zodat mijn account beschermd blijft.

## Requirementlist 
### Accountbeheer
- De website moet gebruikers de mogelijkheid bieden om een account aan te maken bij hun eerste bezoek op de website.
- De website moet gebruikers de mogelijkheid bieden om veilig in te loggen en uit te loggen.
- De website moet gebruikers automatisch uitloggen na een bepaalde periode van inactiviteit om de veiligheid van accounts te waarborgen.

### Profielbeheer
- Gebruikers moeten hun profielgegevens kunnen bekijken en aanpassen via een profielpagina.

### Gamevoorkeuren
- Gebruikers moeten hun favoriete games kunnen toevoegen aan hun profiel.
- Gebruikers moeten kunnen zoeken naar games op basis van de naam van een game.

### Matchmaking
- De website moet spelers matchen op basis van gedeelde favoriete games.
- Gebruikers moeten een overzicht kunnen bekijken van alle bestaande matches.
- Gebruikers moeten profielen van andere spelers kunnen bekijken om meer informatie over hun favoriete games te zien.
- Bij het bekijken van een profiel moet duidelijk worden weergegeven welke games beide spelers gemeen hebben.

### Interactie tussen gebruikers
- Gebruikers moeten een uitnodiging kunnen sturen naar een match om samen te gamen.
- De website moet gebruikers informeren wanneer zij een nieuwe match hebben ontvangen.

### Veiligheid en moderatie
- De website moet persoonlijke gegevens van gebruikers veilig opslaan.

### Gebruiksvriendelijkheid
- De website moet een interface hebben die goed werkt op mobiele apparaten.
- Gebruikers moeten eenvoudig door verschillende matches kunnen navigeren.

### Performance
- De website moet pagina’s snel laden zodat gebruikers zonder vertraging door matches kunnen bladeren.

### Foutafhandeling
- Wanneer een externe API niet beschikbaar is, moet de website een duidelijke melding tonen aan de gebruiker.
- De website moet duidelijke foutmeldingen tonen wanneer gebruikers onjuiste gegevens invoeren.
- De website moet duidelijk laten zien wanneer een pagina niet beschikbaar is.

## Wireframes
![alt](https://github.com/Froggie06/projecttechspelen/blob/standaardproject/WikiAfbeeldingen/wireframes%20schetsen.jpg)
![alt](https://github.com/Froggie06/projecttechspelen/blob/standaardproject/WikiAfbeeldingen/wireframes1.jpg)
![alt](https://github.com/Froggie06/projecttechspelen/blob/standaardproject/WikiAfbeeldingen/wireframes2.jpg)

[Figma Document wireframes](https://www.figma.com/design/jEOLjrYewosLqvYo2t4AjM/MI-FI-Tech?node-id=0-1&t=biZM6GOycOE7wmu2-1)

## Styling

### Schermformaat
- We hebben gekozen om de website te maken op mobiel. Dit heeft natuurlijk te maken dat onze gebruikers ook alleen maar gematched worden op mobiele games, daarom is het logisch dat we de website ook voor mobiel maken.

### Fonts
- We hebben tussen meerdere fonts gekeken zoals: Quantico, Monda, Blinker, Cascadia Mono en Noto Sans. We hebben voor de laatste 2 gekozen. Dit om het leesbaar te houden maar toch dat randje van het gamen er in te laten. De Cascadia Mono heeft op een hele subtiele manier toch best dat technische/game achtige look. Daarom vonden wij dit een goede keus voor de headings en de Noto Sans paste hier erg mooi bij als leesbare rustige body tekst.

### Stijlblad
![alt](https://github.com/Froggie06/projecttechspelen/blob/standaardproject/WikiAfbeeldingen/GameLink.png)
- Dit was ons originele stijlblad, hier kregen wij de feedback over dat dit te stereotyperend was. Daarom zijn wij verder gaan kijken naar een kleurenpalet die minder stereotyperend is, maar wel bij de doelgroep past.

![alt](https://github.com/Froggie06/projecttechspelen/blob/standaardproject/WikiAfbeeldingen/GameLink%20stijlblad%202.png)
- Dit is onze uiteindelijke keuze geworden. Dit past nogsteeds bij de doelgroep, maar is niet neon. We zijn een beetje ingegaan op het vintage japan gamestijl.

![alt](https://github.com/Froggie06/projecttechspelen/blob/standaardproject/WikiAfbeeldingen/GameLink%20stijlblad%203.png)
- Dit is ons stijlblad voor de light-mode die we in de website hebben. Zo houden we meer rekening met toegankelijkheid.

## Moeilijkheden
### Minify JS en CSS (Renske)
- Ik heb geprobeerd de output te minifyen, dit is gelukt. Alleen onze styling word op verschillende manier overschreden, dus de minify zorgt ervoor dat de styling niet meer klopt. Daarom heb ik er voor gekozen om het te laten zoals het nu is.
- het online zetten van de website op render lukt niet, dit heeft te maken met een Go mod die geinstaleerd moet worden, maar dat lukt niet

## Wat zouden wij nog willen toevoegen als we meer tijd hadden
- Minify werkend krijgen en de styling volledig hierop werken
- Chatfuntie inplaats van via Discord
- 
