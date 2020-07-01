# Project VOCAB

Tijdens dit project hadden Tabish en ik elke maandag een gesprek met Vasilis over hoe het in het project ging, hoe de samenwerking tussen Tabish en ik was en hoe persoonlijk met ons ging. Het ging heel erg goed met ons en met ons project, dus deze gesprekken waren heel kort.<br><br>
Daarnaast hielden wij ook een standup elke dag om elf uur om te praten over onze progressie en wat er per dag voor ons op de planning stond. We bespraken ook of er bepaalde dingen niet lukte en als dat zo was, gingen we er samen voor zitten om het probleem op te lossen.  

### Week 1
#
De eerste project week bestond uit twee dagen, want ons kennismakingsgesprek hadden we op woensdag. Deze twee dagen bestonden uit kennismaken met de product owner, kijken hoe het project in elkaar zat en duidelijk maken wat we dit project zouden gaan maken. 

### Woensdag: Kennismaken

Deze week hebben we kennisgemaakt met de opdrachtgever. Tijdens het gesprek heeft de Yuri _(Vocab opdrachtgever)_ ons uitgelegd wat het project inhoud, hoe het Vocab team gestructureerd is en de manier van werken die van ons de aankomende weken verwacht wordt. Na deze uitleg vertelde Yuri ons uit welke delen het product bestaat en hoe het zou moeten werken. Het product moet bestaan uit een google assistant app waarin woorden geoefend worden en een CMS waarin woordenlijsten gemaakt worden en student progressie te zien is.<br><br>
Wij kregen hierna de opdracht om na te denken over welke delen van het product wij konden maken tijdens het project, hierdoor moest het zijn duidelijk wat er aan het einde van het project af moest zijn.

Na het gesprek met Yuri, hebben Tabish en ik gekeken naar wat Yuri wilde hebben en wat wij sowieso konden maken tijdens het project. Daarna hebben we opgeschreven wat wij gaan maken. 

### Donderdag: product scope uitzoeken

Vandaag hadden we weer een kort gesprek met Yuri, in dit gesprek vertelde wij wat we de aankomende weken gaan maken. Na het gepitched te hebben, was Yuri tevreden, dus konden we beginnen aan het product. We hadden verder ook met Yuri besloten dat, omdat we geen hele meer week hadden om aan het project te zitten, we voor volgende week maandag iets kleins maken en het zouden laten zien. 

Tabish en ik hebben samen gekeken naar uit welke onderdelen het product moet bestaan en dit hebben we weer onderverdeeld in hapklare opdrachten. We zijn daarna meteen begonnen met code schrijven, om de oplevering van maandag te halen. Tabish begon met de CMS en ik begon met de voice app. 

### Week 2
# 

We hadden onze eerste sprint oplevering, het was heel kort want we hadden maar twee dagen om iets te maken. In deze twee dagen moesten we leren werken met de Google technologieën: [Dialoflow](https://cloud.google.com/dialogflow), [actions on google](https://developers.google.com/assistant), [firebase](https://firebase.google.com/?gclid=Cj0KCQjw6PD3BRDPARIsAN8pHuG5V4mO8CV2WHsMUzZYMKHA--7OP69cRdTZTJYpfCLdf9NWFSqk2lYaAjUAEALw_wcB) en [google interactive canvas](https://developers.google.com/assistant/interactivecanvas). Kort uitgelegd is Dialogflow het programma dat we gebruiken in onze voice app om de gesproken woorden van de gebruiker te verstaan en er iets mee te doen en Actions-on-google is wat we gebruiken om onze app op de Google assistant te krijgen. Firebase bestaat uit meerdere producten waarvan we er vier gebruiken, hosting, cloud-function _(eigen code op een Google server draaien)_, database en storage voor het opslaan van plaatjes.<br><br>
Tijdens de oplevering lieten we iets heel simpels zien. Een site waarmee je woordjes een voor een in een database kon stoppen en een google voice app waarin je het eerste woord in de database te horen en te zien kon krijgen. 
Yuri was hier erg positief over, hij vond het leuk dat hij al na twee dagen iets te zien kreeg. Na dat we hadden laten zien wat we hadden we meteen gesproken over wat er aankomende vrijdag opgevelerd zou worden. 

Vrijdag hadden we onze twee oplevering, voor deze oplevering hadden we ons prototype verder uitgewerkt. We zijn begonnen met het toepassen van het cms design dat we hebben gekregen van het vocab design team. Meerdere woorden kunnen nu een voor een toegevoegd worden aan het database. En de voice app liet woordjes zien en een gebruiker kon deze oefenen door deze woorden uit te spreken. Als het woord goed was, kreeg je het volgende woord te zien. 

### Week 3
#

Het doel van deze week was ervoor zorgen dat er plaatjes in de database opgeslagen konden worden, deze plaatjes dan in de app te zien krijgen, meerdere woordenlijsten kunnen maken en hele lijsten kunnen oploaden. Verder moest ook het developen van de dialogflow app verbeterd worden. 

De dialogflow code, draait in de cloud hierdoor is het niet duidelijk wat er mis gaat als de app crasht. Hiervoor moest een oplossing gevonden worden. 
[Ngrok](https://ngrok.com/) is een programma dat code van een localhost doorstuurt naar een ngrok cloudservice en ook weer terugstuurd als er wat misgaat. 
Dit is wat ik gebruikt heb om erachter te komen wat er mis ging tijdens het draaien van de dialogflow code. Dit maakte het uitwerken van problemen veel makkelijker, omdat ik kon zien wat waar en waarom de code crasht. 

Na het vinden en toepassen van Ngrok, heb ik gekeken hoe ik de plaatjes van de database kon halen en het kon laten zien in de google voice app. 

Vrijdag hadden we de oplevering. Tijdens deze oplevering lieten we meerdere dingen zien: verschillende woorden lijsten maken, woorden lijsten uploaden, plaatjes toevoegen aan woorden. In de app lieten zien dat de plaatjes een voor een te zien waren. 

### Week 4
# 
In week vier hebben we gekeken naar het refactoren van woordenlijst database code en van de google assistant logica. De dialogflow code stond eerst allemaal in een intent. Dit betekent dat het ophalen van data uit de database en wat gezegd moest worden, allemaal in een intent functie gebeurde. Dit had ik deze week opgesplitst. Daarvoor had ik twee .js files gemaakt, een voor de logica/verzamelen van data _(intents-logic)_ en een tweede file voor het terugsturen van de verzamelde data naar de gebruiker _(dialogflow-app)_. Dit zorgde ervoor dat mijn code beter leesbaar werd.
```javascript

/*
* intents-logic.js
* het ophalen van de data die nodig is om antwoord te geven op de gebruiker wordt in deze file gedaan.
*/ 
exports.woorden = (conv, {gesprokenWoord}) => {
    const aantalWoorden = woordenlijst.length - 1;
    let laatsteWoord = woordenlijst[woordenlijst.length - 1].woord.toLowerCase();
    let value = '';

    return fetchImages(woordenlijst[index].id)
            .then(result => {
                return {woord: woordenlijst[index].woord, plaatje: result, event: 'OEFENEN'};
            });
...

/*
* dialogflow-app.js
* deze file stuurt de verzamelde data terug naar de gebruiker.
*/ 
app.intent('Woordjes', (conv, {gesprokenWoord}) => {
    return intent.woorden(conv,{gesprokenWoord}).then(result => {
        conv.ask(result.woord);
        conv.ask(new HtmlResponse({
            data: {
                event: result.event,
                woord: result.woord,
                plaatje: result.plaatje
            }
        }));
    });
});
```

Ik had voorheen veel gewerkt aan de voice app, maar deze week had ik de overstap gemaakt naar het CMS. In het cms kon je nu alleen nog woorden lijsten maken een woorden met plaatjes toevoegen, maar het was ook de bedoeling dat er klassen gemaakt konden worden en dat je per klas de progressie van een student kon zien. Hier ben ik deze week aan begonnen. <br><br>
Deze week was het voormij vooral de bedoeling om de schermen te hebben die nodig zijn voor klassenlijst gedeelte van het CMS. De schermen die er dus moesten komen waren: klassen een lijst met de verschillende klassen, leerlingen lijst en leerling een pagina met de stand van zaken van een leerling. De schermen wilde ik alvast hebben maar de logica hoefde er nog niet te zijn. 

### Week 5
#
Tabish en ik hadden afgesproken dat we de laatste week geen functionaliteiten meer zouden toevoegen, de laatste week zouden we alleen gebruiken om alles wat we hadden af te maken. Ik was vorige week begonnen met het toevoegen van de klassen schermen, alleen werkte nog niet alles dus deze week heb ik het afgemaakt. Dat houdt in, processen als meerdere klassen kunnen maken, studenten kunnen toevoegen, progressie van studenten linken aan aantal geoefende woorden en woorden lijsten kunnen toewijzen aan een student. Tijdens het refactoren van de dialogflow code kwam ik er ook achter dat als het laatste woord geweest was de app crashte, dus ik moest er ook achterkomen waarom dat was.