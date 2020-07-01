# Webapp from scratch

**App structuur en code kwaliteit**<br>
Ik heb ervoor gezorgd dat mijn code zoveel mogelijk is opgedeeld in modules die overeenkomen met wat code doet. Dit omdat we anders files kregen met heel veel code, die niets met elkaar te maken hebben. We hebben nu de code onderverdeeld in stukken die met elkaar te maken hebben. 

**Data ophalen manipuleren en tonen**<br>
Om woorden en plaatjes uit de database en de online storage te halen moeten we async code gebruiken. Om data terug te sturen naar de database moest ik van een .json file terug sturen als promise, omdat anders de app crashte. Om namen uit een database te versimpelen, moest ik over data mappen. Voor templating gebruiken we EJS.

**States en routes afhandelen**<br>
Voor het CMS moeten we routes gebruiken om verschillende paginas waaruit de app bestaat te renderen. Hiervoor gebruiker wij express. We hadden express al gebruikt in de voorgaande projecte, dus hebben we het ook gebruikt in het vocab project.

# CSS to the rescue 

**You can show that CSS can be used for more than just styling web pages.**<br>
Voor het renderen van de progressie over de voortgang van studenten, gebruik ik css niet alleen voor styling maar ook voor het aangeven hoeveel procent een woorden lijst af is. Dat is een div met een bepaalde lengte en ik gebruik het percentage dat de width van de div gevuld is om aan te geven hoeveel procent van de lijst compleet is. 

**Is interactivity enhanced within in given CSS scope?**<br>
Als een gebruiker op een bepaald deel van de site is, bijvoorbeeld klas, dan wordt dat aangeven door de tab waar de gebruiker op is rood te highlighten. Dit is een extra verduidelijking aan de gebruiker dat hij/zij op een bepaalde tab bezig is. 

# Web design 

**Er is een user scenario geschreven dat aansluit bij de identiteit van de test persoon.**<br>
In dit project hebben we samen gewerkt met een CMD design team. Zij hadden voor de meesterproef al user scenarios geschreven. Dit hebben ze later ook weer in een paper gestopt die wij hebben gekregen om de core functionaliteiten te bepalen.

**De student kan testresultaten toepassen om een ontwerp te verbeteren.** <br>
Dit hebben we zeker gedaan. Tijdens het ontwikkelen van het CMS systeem werd ons vaak verteld dat de leraren, waarvoor het CMS is, bepaalde dingen heel graag in de app zouden willen hebben. Een voorbeeld hiervan is, in een keer een hele woorden lijst kunnen uploaden. Hier hebben we naar geluisterd en in het cms gestopt.

# Realtime web

**De user kan door interactie met de app het datamodel van de server in real time beïnvloeden door direct data aan te passen.**<br>
In de voice app, wordt voor het opslaan van de woorden waar de gebruiker moeite mee heeft een array van objecten gebruikt. In deze array wordt opgeslagen welke woorden de gebruiker moeite mee had en hoevaak het fout werd uitgesproken. Als er niks fout gaat tijdens het oefenen blijft de array leeg, anders wordt er data in opgeslagen. Dus de gebruiker kan door fouten te maken mijn datamodel aanpassen. 

# Progressive web app

**Je snapt het verschil tussen client side en server side renderen en kan server side rendering toepassen voor het tonen van data uit een API**<br>
Ons product bestaat vooral uit server-side code, maar ook een klein deel client-side. Het CMS wordt met express server-side gerendered, dus als iemand zijn js uit zou zetten, blijft alles nog goed werken. De voice app stem logica draait op de server, maar het scherm met woordjes dat de gebruiker ziet wordt gerendered in het Google assistant scherm (browser).

# Browser tech

**Feature detection: Wat laat je zien als een browser of gebruiker 'enhancement' niet kan tonen of zien? Hoe doe je Feature Detection en wat doe je als een techniek niet werkt?**<br>
Een google voice app werkt een stuk anders dan een website, maar er zijn feature detection opties. Wat wij hebben gebruikt in onze voice app, is checken of een bepaalde gebruiker een apparaat gebruikt waarop de app kan draaien. Als iemand een app gebruikt dat geen touch-screen scherm heeft, zal er tegen de gebruiker gezegd worden dat het apparaat de app niet ondersteund en dan zal de niet starten. 



