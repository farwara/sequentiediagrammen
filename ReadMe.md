# Inleiding
Je hebt in de vorige opdrachten de `GenreEntity`, `PublisherEntity`, `AlbumEntity`, `ArtistEntity` en `StockEntity` toegevoegd aan je domeinmodel. Je hebt voor deze entiteiten ook de complete architectuur gebouwd, inclusief DTO's en mappers. Belangrijker nog is dat je relaties hebt gelegd tussen de entiteiten en dat je functionaliteit hebt ingebouwd om met die relaties te kunnen werken.

Heb je de opdracht van vorige week niet gemaakt of niet af gekregen, dan kun je de [voorbeeld uitwerkingen](https://github.com/hogeschoolnovi/backend-springboot-vinylshop-relaties-uitwerkingen) clonen.

# Opdrachtbeschrijving

Je gaat in deze opdracht niet aan het programmeren, maar je gaat drie sequentiediagrammen maken voor de Vinylshop casus, zoals je dat tot nu toe hebt uitgewerkt. 

De sequentiediagram is een belangrijke tool om te laten zien hoe de data door jouw applicatie stroomt.
Daarnaast is het ook een goede tool om te laten zien dat jij begrijpt hoe de data door jouw applicatie stroomt.

Je gaat een sequentiediagram maken van de volgende functionaliteiten:
1. Alle Genres ophalen.
2. Een nieuwe Stock van een specifiek Album maken.
3. Alle Artists van een specifiek Album ophalen.

# Randvoorwaarden

- Je hebt drie sequentie diagrammen
- Elk diagram laat de flow van één functionaliteit zien
- Je gebruikte de juiste lijnen voor communicatie (message ne return)
- Je gebruikt de methodenamen die overeenkomen met de applicatie
- Je laat in elke stap zien waar de data heen gaat, door de parameters en returns goed in te vullen
- Je upload je uitwerking in PNG (of markdown wanneer je in "mermaid" werkt).

# Stappenplan

- Begin met een Actor
- Bepaal wat de belangrijke componenten zijn.
- Volg de flow van je data in je code. Begin bij de Controller. Welke komt daar binnen en hoe? Waar gaat die data vervolgens naar toe? Wat gebeurt er elke stap met de data?
- Teken stap voor stap wat er gebeurt met je data.
- Laat uiteindelijk ook zien hoe de communicatie weer teruggaat naar de actor