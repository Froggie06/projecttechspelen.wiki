# Feedback

## Feedbacksessie 1
- Kijken naar andere kleuren en hoe wij buiten de markt kunnen springen.
- Kijken naar een andere optie dat niet gelijk starten met de log in pagina is.
- Kijken naar hoe wij om kunnen gaan met een leeftijds grens.

## Feedbacksessie 2 
### Hulpvragen
- We hebben nu een werkende fetch van de API alleen dit wordt nu gepost op een mobile-games pagina (is ook zo gecodeerd) hoe kunnen we dit dan uiteindelijk te zien laten krijgen in 'add your games' zoekfunctie?

er zou een keuze gemaakt moeten worden om het de doen vanuit de view of de server. alleen er is bij ons geen andere keuze om te maken dan het via de server te doen. Vanwege de de secret client id die in de .ENV staat, daarom hebben wij besloten om zo verder te gaan.

- Hij slaat de oude profielfoto's nog op in een mapje 'uploads' kunnen deze als ze zijn aangepast automatisch verwijderd worden?

Inplaats van een POST een PATCH doen. Nu doet die iets opslaan wat er nog niet is, maar het is er al dus moet je het wijzigen -> daarom PATCH

## Feedbacksessie 3

### Hulpvragen
- defaultAvatar in static/images map. pakt deze niet in de view.

In de server.ejs en in de database stond de oude naam van de file.

### Feedback Berry
- Op het moment dat iemand de game toevoegd aan hun favorieten wordt deze éénmalig als ID opgeslagen in de games collection. Als een andere gebruiker dezelfde game wilt toevoegen moet deze NIET opnieuw in de games collection worden toegevoegd, maar moet dezelfde gameID in de arry komen van deze gebruiker.

- Na het vertellen van onze matching criteria vertelde Berry dat het belangrijk is om eerst op de games te matchen en dat zichtbaar te krijgen in een carousel/array. En dan gaan kijken of we kunnen matchen op de andere criteria

## Feedbacksessie 4

### Hulpvragen
- matched personen worden nu niet opgeslagen in een aparte collection, is dit nodig?

Op het moment dat je met iemand samen een spel wilt spelen, moet dit worden opgeslagen in de database

## Gebruikerstest
### Stappen
1. Account aanmaken
2. Profiel bewerken
3. Filter en sorteer en match
4. Maak een connectie

### Test resultaten (feedback)
- Wachtwoord eisen eerder later zien (onder het invoer veld)
- Wachtwoord weergave optie toevoegen in het veld
- Iconen verrijken met tekst en een witte achtergrond voor extra leesbaarheid
- Minder uitgebreide tekst op de matching pagina (verwarrend)
- Bevestig wachtwoord veld

Optionele toevoegingen
- Filters automatisch ingevuld hebben aan de hand van jou ingestelde profiel voorkeuren

