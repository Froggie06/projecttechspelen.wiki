## Ideegeneralisatie:
We hebben naar 3 ideeën gekeken:
- True crime case matcher -> geen goede API toepasbaar voor dit idee
- Find your dealer -> Ethisch niet helemaal oké
- Mobile games matcher -> goede API beschikbaar en haalbaar

## Gebruikersbelangen:
### Gebruiksgemak
- Eenvoudig een account kunnen aanmaken
- Makkelijk kunnen matchen met een eenvoudig interface
- Snelle en simpele navigatie tussen profiel en matches
- Discord kunnen linken (voor contact)
- Weergave van game-statistieken 
- Werkt goed op mobiel

### Gebruikersmatching
- Regio
- Taal
- Soort game -> speeltijd, skill/level
- Casual of competitive
- Leeftijd
- Activiteit (hoe actief iemand is)

### Privacy en veiligheid
- Encrypted gegevens
- Mogelijkheid om gegevens te kunnen verbergen
- Rapporteren en blokkeren van andere gebruikers
- Beveiligde login en data opslag

### Interactie
- Discord kunnen koppelen, zodat gebruikers kunnen chatten met elkaar
- Mogelijkheid voor een match
- Uitnodingen sturen om met elkaar te kunnen spelen
- Profielen bekijken van andere spelers

## Technische analyse:
### Login 
- Via Discord
- Via gamecenter
- Zelf een log in bouwen

### Filteren en sorteren
- Front-end
- Back-end

### API
- Via de view laden
- Via de server

- Wij hebben er voor gekozen om de API te fetchen via de server. Dit heeft er mee te maken dat er secret code nodig is voor deze API en deze te laten werken. Daardor hebben wij niet echt een andere keus dan dit in de server te doen. Anders staat onze client_ID online op GitHub en dat willen we voorkomen.

### Matching


### Profiel
- Gebruikers zelf updaten levels
- Gamecenter kunnen matchen

### Opslaan van favoriete game

### Security
- gebruikers moeten zich iedere keer als ze de website openen, inloggen. Dat heeft ermee te maken dat wij ze automatisch na een uur dat ze niet actief zijn op de website terug naar het log in scherm brengen, in verband met security.

## Doelgroep:
Onze doelgroep zijn gamers die opzoek zijn naar andere gamers om mobiele multiplayer games mee te kunnen spelen. Ze willen nieuwe mensen ontmoeten met dezelfde interesse in games, samen gamen en teams vormen. Deze doelgroep hecht waarde aan sociale interactie, competitie en plezier. Ze gebruiken mobiele platforms om laagdrempelig contact te leggen met andere gamers om samen te gaan gamen.

## Job stories
1. Wanneer ik voor het eerst de website bezoek, wil ik snel een account kunnen aanmaken, zodat ik direct kan beginnen met het vinden van andere spelers.
2. Wanneer ik mijn profiel wil bekijken of aanpassen, wil ik een duidelijk en overzichtelijk profiel, zodat ik makkelijk mijn data kan inzien en aanpassen.
3. Wanneer ik op zoek ben naar andere gamers, wil ik makkelijk door matches kunnen navigeren, zodat ik snel iemand kan vinden om mee te gamen.
4. Wanneer ik de website gebruik, wil ik dat de interface goed werkt, zodat ik ook makkelijk mijn matches kan bekijken.
5. Wanneer de API tijdelijk niet beschikbaar is, wil ik dat de website dit duidelijk aangeeft, zodat ik begrijp waarom bepaalde informatie ontbreekt.
6. Wanneer ik mijn favoriete games heb ingevuld, wil ik spelers vinden die dezelfde games spelen, zodat we samen kunnen spelen.
7. Wanneer ik op bepaalde tijden speel, wil ik gematcht worden met gamers die rond dezelfde tijd online zijn, zodat we makkelijker samen kunnen gamen.
8. Wanneer ik voorkeuren instel voor taal, wil ik dat de matches hier rekening mee houden, zodat communicatie makkelijker is.
9. Wanneer ik mijn account aanmaak, wil ik dat mijn persoonlijke gegevens veilig worden opgeslagen, zodat mijn privacy beschermd blijft.
10. Wanneer ik mijn profiel instel, wil ik kunnen bepalen welke informatie zichtbaar is voor andere gebruikers, zodat ik controle heb over mijn privacy.
11. Wanneer ik ongewenst gedrag ervaar van een andere gebruiker, wil ik die gebruiker kunnen blokkeren of rapporteren, zodat ik veilig gebruik kan maken van de website.
12. Wanneer ik een gebruiker interessant vind, wil ik hun profiel kunnen bekijken, zodat ik meer informatie over hun favoriete games kan zien.
13. Wanneer ik een match heb gevonden, wil ik een uitnodiging kunnen sturen om samen te kunnen gamen, zodat we direct kunnen beginnen met gamen.
14. Wanneer ik nieuwe matches krijg, wil ik hiervan een melding ontvangen in de website, zodat ik zie wanneer ik een match heb.
15. Wanneer ik al met iemand gematcht heb, wil ik een overzicht van mijn matches kunnen bekijken, zodat ik makkelijk terug kan vinden met wie ik kan gamen.
16. Wanneer ik tijdelijk geen matches wil ontvangen, wil ik mijn profiel op pauze kunnen zetten, zodat andere gebruikers mij tijdelijk niet kunnen vinden.
17. Wanneer ik mijn favoriete games toevoeg, wil ik suggesties krijgen van populaire games, zodat ik makkelijker mijn interesses kan invullen.
18. Wanneer ik de website gebruik, wil ik dat pagina’s snel laden, zodat ik zonder vertraging door matches kan bladeren.
19. Wanneer ik de website voor het eerst gebruik, wil ik een korte uitleg krijgen, zodat ik begrijp hoe ik matches kan vinden.
20. Wanneer ik door profielen van andere spelers blader, wil ik duidelijk kunnen zien welke games we gemeen hebben, zodat ik snel kan beoordelen of we goed bij elkaar passen.
21. Wanneer ik een fout maak bij het invullen van mijn gegevens, wil ik een duidelijke foutmelding krijgen, zodat ik weet wat ik moet aanpassen.
22. Wanneer ik mijn favoriete games toevoeg, wil ik kunnen zoeken op naam van een game, zodat ik snel de juiste game kan vinden.
23. Wanneer ik een account heb aangemaakt, wil ik eenvoudig kunnen inloggen en uitloggen, zodat ik mijn account veilig kan beheren.
24. Wanneer ik de website langere tijd gebruik, wil ik dat mijn sessie veilig blijft maar automatisch uitlogt na een periode van inactiviteit, zodat mijn account beschermd blijft.

## Requirementlist 
### Accountbeheer
- De website moet gebruikers de mogelijkheid bieden om een account aan te maken bij hun eerste bezoek op de website.
- De website moet gebruikers de mogelijkheid bieden om veilig in te loggen en uit te loggen.
- De website moet gebruikers automatisch uitloggen na een bepaalde periode van inactiviteit om de veiligheid van accounts te waarborgen.

### Profielbeheer
- Gebruikers moeten hun profielgegevens kunnen bekijken en aanpassen via een profielpagina.
- Gebruikers moeten kunnen instellen welke profielinformatie zichtbaar is voor andere gebruikers.
- Gebruikers moeten hun profiel tijdelijk kunnen pauzeren/op inactief kunnen zetten zodat zij niet zichtbaar zijn voor nieuwe matches.

### Gamevoorkeuren
- Gebruikers moeten hun favoriete games kunnen toevoegen aan hun profiel.
- Gebruikers moeten kunnen zoeken naar games op basis van de naam van een game.
- De website moet suggesties geven van populaire games wanneer gebruikers hun favoriete games toevoegen.

### Matchmaking
- De website moet spelers matchen op basis van gedeelde favoriete games.
- De website moet spelers kunnen matchen op basis van vergelijkbare tijdzones.
- De website moet spelers matchen op basis van dezelfde taalvoorkeur.
- Gebruikers moeten een overzicht kunnen bekijken van alle bestaande matches.
- Gebruikers moeten profielen van andere spelers kunnen bekijken om meer informatie over hun favoriete games te zien.
- Bij het bekijken van een profiel moet duidelijk worden weergegeven welke games beide spelers gemeen hebben.

### Interactie tussen gebruikers
- Gebruikers moeten een uitnodiging kunnen sturen naar een match om samen te gamen.
- De website moet gebruikers informeren wanneer zij een nieuwe match hebben ontvangen.

### Veiligheid en moderatie
- Gebruikers moeten andere gebruikers kunnen blokkeren.
- Gebruikers moeten ongewenst gedrag van andere gebruikers kunnen rapporteren.
- De website moet persoonlijke gegevens van gebruikers veilig opslaan.

### Gebruiksvriendelijkheid
- De website moet een interface hebben die goed werkt op mobiele apparaten.
- Nieuwe gebruikers moeten een korte uitleg krijgen over hoe het matchmaking systeem werkt.
- Gebruikers moeten eenvoudig door verschillende matches kunnen navigeren.

### Performance
- De website moet pagina’s snel laden zodat gebruikers zonder vertraging door matches kunnen bladeren.

### Foutafhandeling
- Wanneer een externe API niet beschikbaar is, moet de website een duidelijke melding tonen aan de gebruiker.
- De website moet duidelijke foutmeldingen tonen wanneer gebruikers onjuiste gegevens invoeren.
- De website moet duidelijk laten zien wanneer een pagina niet beschikbaar is.


## Stijlblad
![alt](https://github.com/Froggie06/projecttechspelen/blob/standaardproject/WikiAfbeeldingen/GameLink.png)
Dit was ons originele stijlblad, hier kregen wij de feedback over dat dit te stereotyperend was. Daarom zijn wij verder gaan kijken naar een kleurenpalet die minder stereotyperend is, maar wel bij de doelgroep past.

![alt](https://github.com/Froggie06/projecttechspelen/blob/standaardproject/WikiAfbeeldingen/GameLink%20stijlblad%202.png)
Dit is onze uiteindelijke keuze geworden. Dit past nogsteeds bij de doelgroep, maar is niet neon. We zijn een beetje ingegaan op het vintage japan gamestijl.

![alt](https://github.com/Froggie06/projecttechspelen/blob/standaardproject/WikiAfbeeldingen/GameLink%20stijlblad%203.png)
We hadden deze ook gemaakt als stijlblad. Uiteindelijk hebben we deze niet gekozen. De kleuren waren we erg blij mee, alleen past het niet bij de doelgroep.

## Wireframes
![alt](https://github.com/Froggie06/projecttechspelen/blob/standaardproject/WikiAfbeeldingen/wireframes%20schetsen.jpg)
![alt](https://github.com/Froggie06/projecttechspelen/blob/standaardproject/WikiAfbeeldingen/wireframes1.jpg)
![alt](https://github.com/Froggie06/projecttechspelen/blob/standaardproject/WikiAfbeeldingen/wireframes2.jpg)