# Project VOCAB

Tijdens dit project hadden Tabish en ik elke maandag een gesprek met Vasilis over hoe het in het project ging, hoe de samenwerking tussen Tabish en ik was en hoe persoonlijk met ons ging. Het ging heel erg goed met ons en met ons project, dus deze gesprekken waren heel kort.<br><br>
Daarnaast hielden wij ook een standup elke dag om elf uur om te praten over onze progressie en wat er per dag voor ons op de planning stond. We bespraken ook of er bepaalde dingen niet lukte en als dat zo was, gingen we er samen voor zitten om het probleem op te lossen.  

### Week 1 - Kennismaken/product scope uitzoeken 
#
De eerste project week bestond uit twee dagen, want ons kennismakingsgesprek hadden we op woensdag. Deze twee dagen bestonden uit kennismaken met de product owner, kijken hoe het project in elkaar zat en duidelijk maken wat we dit project zouden gaan maken. 

### Woensdag

Deze week hebben we kennisgemaakt met de opdrachtgever. Tijdens het gesprek heeft de Yuri **(Vocab opdrachtgever)** ons uitgelegd wat het project inhoud, hoe het Vocab team gestructureerd is en de manier van werken die van ons de aankomende weken verwacht wordt. Na deze uitleg vertelde Yuri ons uit welke delen het product bestaat en hoe het zou moeten werken. Het product moet bestaan uit een google assistant app en een CMS waarin woordenlijsten gemaakt worden en student progressie te zien is.<br>
Wij kregen hierna de opdracht om na te denken over welke delen van de opdracht wij konden maken tijdens het project, hierdoor moet het zijn duidelijk wat er aan het einde van het project gemaakt zou moeten zijn.

Na het gesprek met Yuri, hebben Tabish en ik gekeken naar wat Yuri wilde hebben en wat wij sowieso konden maken tijdens het project. Daarna hebben we opgeschreven wat wij gaan maken.

### Donderdag

Vandaag hadden we weer een kort gesprek met Yuri, in dit gesprek vertelde wij wat we de aankomende weken gaan maken. Na het gepitched te hebben, was Yuri tevreden, dus konden we beginnen aan het product. We hadden verder ook met Yuri besloten dat, omdat we geen hele week hadden, we voor volgende week maandag iets kleins zouden maken en het zouden laten zien. 

Tabish en ik hebben samen gekeken naar uit welke onderdelen het product moet bestaan en dit hebben we weer onderverdeeld in hapklare opdrachten. We zijn daarna meteen begonnen met code schrijven, om de oplevering van maandag te halen. Tabish begon met de CMS en ik begon met de voice app. 

### Week 2
# 

We hadden onze eerste sprint oplevering, het was heel kort want we hadden maar twee dagen om iets te maken. In deze twee dagen moesten we leren werken met de google technologieen: Dialoflow, actions on google, firebase en google interactive canvas. Tijdens het opleveren lieten iets heel simpels zien. Een site waarmee je woordjes een voor een in een database kon stoppen en een google voice app waarin je het eerste woord in de database te horen en te zien kon krijgen. 
Yuri was hier erg positief over, hij vond het leuk dat hij al na twee dagen iets te zien kreeg. Na dat we hadden laten zien wat we hadden we meteen gesproken over wat er aankomende vrijdag opgevelerd zou worden. 

Na de oplevering op maandag hadden Tabish een korte standup waarin we vertelde wat we de rest van de week wilde gaan doen en of we ergens al tegen aan liepen. Daarna hielden we elke ochtend om elf uur een standup waarin de stand van zaken besproken werd. 

Vrijdag hadden we onze twee oplevering, voor deze oplevering hadden we ons prototype verder uitgewerkt. We hebben zijn begonnen met het toepassen van het cms design dat we hebben gekregen van het vocab design team. Meerdere woorden kunnen nu een voor een toegevoegd worden aan het database. En de voice app kon nu meerdere woorden een voor een laten zien en uitspreken. 

### Week 3:
#

Het doel van deze week was ervoor zorgen dat er plaatjes in de database opgeslagen konden worden, deze plaatjes dan in de app te zien krijgen, meerdere woordenlijsten kunnen maken en hele lijsten kunnen oploaden. Verder moest ook het developen van de dialogflow app verbeterd worden. 

Dialogflow is een natural languange processor. Het vertaald gesproken woorden naar tekst en andersom. In dialogflow schrijf je wat jouw app moet doen als een bepaald commando wordt uitgesproken. Het probleem is alleen dat de logica die gelinkt is aan een dialogflow app, in de cloud draait. Hierdoor is het niet duidelijk wat er mis gaat als de app crasht. Hiervoor moest een oplossing gevonden worden. 
Na goed te zoeken heb ik een oplossing gevonden. Ngrok is een programma dat code van een localhost doorstuurt naar een ngrok cloudservice en ook weer terugstuurd als er wat misgaat. 
Dit is wat ik gebruikt heb om erachter te komen wat er mis ging tijdens het draaien van de dialogflow code. Dit maakte het uitwerken van problemen veel makkelijker, omdat ik kon zien wat waar en waarom de code crasht. 

Na het vinden en toepassen van Ngrok, heb ik gekeken hoe ik de plaatjes van de database kon halen en het kon laten zien in de google voice app. 

Vrijdag hadden we de oplevering. Tijdens deze oplevering lieten we meerdere dingen zien: verschillende woorden lijsten maken, woorden lijsten uploaden, plaatjes toevoegen aan woorden. In de app lieten zien dat de plaatjes een voor een te zien waren. 

### Week 4
# 
in week hebben we gekeken naar het refactoren van woordenlijst database code en van de google assistant logica. De dialogflow code stond eerst allemaal in een intent. Dit betekent dat het ophalen van data uit de database en wat gezegd moest worden, allemaal in een intent functie gebeurde. Dit had ik deze week opgesplitst. Daarvoor had ik twee .js files gemaakt, een voor de logica/verzamelen van data en een tweede file voor het terugsturen van de verzamelde data naar de gebruiker.

Ik had voorheen veel gewerkt aan de voice app, maar deze week had ik de overstap gemaakt naar het CMS. In het cms kon je nu alleen nog woorden lijsten maken een woorden met plaatjes toevoegen, maar het was ook de bedoeling dat er klassen gemaakt konden worden en dat je per klas de progressie van een student kon zien. Hier ben ik deze week aan begonnen. <br>
Deze week was het voormij vooral de bedoeling om de schermen te hebben die nodig zijn voor klassenlijst gedeelte van het CMS. De schermen die er dus moesten komen waren: klassen een lijst met de verschillende klassen, leerlingen lijst en leerling een pagina met de stand van zaken van een leerling. De schermen wilde ik alvast hebben maar de logica hoefde er nog niet te zijn. 

### Week 5:
#
Tabish en ik hadden afgesproken dat we de laatste week geen functionaliteiten meer zouden toevoegen, de laatste week zouden we alleen gebruiken om alles wat we hadden af te maken. Ik was vorige week begonnen met het toevoegen van de klassen schermen, alleen werkte nog niet alles dus deze week heb ik het afgemaakt. Tijdens het refactoren van de dialogflow code kwam ik er ook achter dat als het laatste woord geweest was de app crashte, dus ik moest er ook achterkomen waarom dat was.