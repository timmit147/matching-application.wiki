# Front-end Week 1: Progressive Enhancement Findings
Progressive Enhancement betekent dat het voor iedereen mogelijkheid te geven om de content te lezen. Wanneer een gebruiker een betere computer of browser heeft kan je altijd voor deze personen extra features toevoegen maar de basis moet altijd werken.

## Voorbeeld verschillenden apparaten

![progressive-enhacementcover-image_1](https://user-images.githubusercontent.com/29665951/107522061-918a2580-6bb3-11eb-9a2d-b8e834effa7d.jpg)
Bron: Foster Interactive. (z.d.)

Hier zie je dat in de eerste situatie de persoon een slechte mobiel heeft maar hij kan de website nog steeds gebruiken. Hoe beter het apparaat wordt hoe beter de website wordt. Wanneer een developer niet na denkt over de slechtere apparaten krijgen oude apparaten een kapotte website te zien. Om progressive enhancement goed toe te passen begin je altijd met een basis HTML/CSS website dat iedereen kan gebruiken.

## Locatie

Wanneer je een locatie gebruikt in een app die je maakt kan het zijn dat sommige apparaten geen GPS hebben dan moet je altijd een fallback hebben dat ze bijvoorbeeld zelf de locatie kunnen typen hierdoor kunnen mensen zonder GPS toch de app gebruiken.

Wanneer je progressive enhancement wil testen kan je het besten een oude mobiel gebruiken om een app of website te testen zodat je precies weet dat het voor iedereen werkt.

## Bronnen

Wikipedia contributors. (2021, 8 februari). Progressive enhancement. Wikipedia. https://en.wikipedia.org/wiki/Progressive_enhancement#:%7E:text=Progressive%20enhancement%20is%20a%20strategy,Internet%20connection%20of%20the%20user.

Foster Interactive. (z.d.). Progressive Enhancement - A Technique For Building Future Friendly Websites. Geraadpleegd op 10 februari 2021, van https://fosterinteractive.com/blog/progressive-enhancement-a-technique-for-building-future-friendly-websites

# Chapter 4,13,14
## Chapter 4: Data Structures: Objects and Arrays
In dit hoofdstuk leren we over de basis data types om zelf een programma te kunnen maken.

### Data sets
Met een array kan je meerderen nummers of teksten opslaan en een specifieke value terug halen met [0], [1].

> let arraynaam = [2, 3, 5, 7, 11];

> console.log(arraynaam [0]);

// 2

### Properties
Vraag informatie over een array door een . en de vraag te stellen.

> console.log(arraynaam.length);

//geeft terug hoe lang de array is.

### Methods
Je kan informatie veranderen met methodes door achter een variabelen een . te schijven met de aanpassing.

> let naam = "tim";
> console.log(naam.toUpperCase());

// TIM

Anderen voorbeelden van het aanpassen van informatie kan zijn push, pop, unshift, shift.
### Objects
In een object kan je meerderen informatie bewaren.

> let objectnaam = {

>   squirrel: false,

>   events: ["work", "touched tree", "pizza", "running"]

> };

console.log(objectnaam.events[0]());

// work


### Mutability
Dit gaat over dat wanneer je een object maakt deze nooit het zelfden kan zijn als een ander object tenzij je het zelfden object plaatst in het object omdat een object een mutatie ondergaat wanneer je het gebruikt.

> let object1 = {value: 10};

> let object2 = {value: 10};

// object1 is niet het zelfden als object2


### The lycanthrope’s log
Dit is een formule dat er voor zorgt dat je met data kan zien hoeveel procent er een overeenkomst is tussen verschillenden gegevens.

Het antwoord dat je krijgt is tussen de -1 dat betekent 100% niet overeenkomt, 1 dat het 100% overeenkomt.

wanneer je het nummer 0.76 krijgt betekent het dat het 76% overeenkomt. 


### Computing correlation
Dit is hoe je de formule toepast.

![image](https://user-images.githubusercontent.com/29665951/107506660-af995b00-6b9e-11eb-9f58-76cb2e02ebfb.png)


### Array loops
Met een loop kan een een code opnieuw en opnieuw uitvoeren tot dat de uitkomt klaar is.

for (let i = 0; i < array.length; i++) {

// wanneer de array 10 elementen heeft gaat die de code 10x uitvoeren


### The final analysis
Wanneer je alle data laat loopen met de lycanthrope’s log krijg je een uitkomst hoeveel procent iets overeenkomt met de waarden die je hebt gegeven.

// → carrot:   0.0140970969
// → exercise: 0.0685994341
// → weekend:  0.1371988681



## Chapter 13: JavaScript And The Browser
### Networks and the Internet
Het internet is kabels dat grote hoeveelheid bits stuurt in minder dan 1 seconden naar anderen computers over de hele wereld(wereldwijd netwerk). Je kan op het internet verschillenden dingen doen zoals e-mails sturen, Bellen met je mobiel en Surfen op het web.

### The Web 
Wanneer je informatie stuurt via het internet kan je dat doen via poort 80 alle informatie met deze poort het web. 

Wanneer je iets zoekt op het internet kan je gebruik maken van een URL zoals dit: http://eloquentjavascript.net/13_browser.html

Protocol **http://**eloquentjavascript.net/13_browser.html

server http://**eloquentjavascript.net**/13_browser.html

path http://eloquentjavascript.net/**13_browser.html**

Machines die gekopeld zijn aan het internet gebruiken een IP address voorbeeld: 149.210.142.219 or 2001:4860:4860::8888. Een URL verwijst naar een IP address zodat het voor de gebruiker makkelijk om informatie te zoeken in mensen taal.

### the sandbox
The sandbox is een term dat beschijft dat bijvoorbeeld een browser kan zeggen welke programma's wel en welke niet veilig zijn. Sandbox betekent net zoals kleine kinderen dat je alleen hier in mag spelen en niet daar buiten. Doordat er limieten zijn in wat je kan doen in een browser is het voor de gebruiker veilig te gebruiken en kunnen dieven geen virussen maken die informatie kunnen stelen.

### Compatibility and the browser wars
Vroeger toen het web nog nieuw was wilden verschillenden browsers de besten zijn waardoor er vaak veel nieuw features toegevoegd werden waar vaak veel bugs in zaten waardoor het voor developers lastig werd om websites te maken. Nu is het zo dat er verschillenden browsers zijn met minder bugs waardoor het maken van een website makkelijker is te doen.

## Chapter 14: The Document Object Model
### Document structure
DOM is de afkorting van Document structure. DOM in een html website is alle elementen waar een interactie mee kan hebben.


### Trees
Eem tree is een structuur van data. Bij de DOM begint dit altijd bij  document.documentElement dit is de stam van de boom en hoe groter het project hoe meer takken een boom krijgt.

### Moving through the tree
Je kan door de tree navigeren met de verschilenden propertys: parentNode, childNodes, firstChild, lastChild, previousSibling, nextSibling.

Wanneer je bijvoorbeeld naar eerste h2 wil gaan in de body kan je gebruik maken van firstChild zonder het specifieke element te noemen.

### Changing the document
Wanneer je weet hoe je kan navigeren door de tree kan je deze ook aanpassen met DOM Manupulatie  bijvoorbeeld get.firstChild.

### Attributes
Je kan met de DOM ook een specefieke HTML tag aanspreken door:

> let paras = document.body.getElementsByTagName("p");

Dit voorbeeld zoekt in de tree naar body en zoekt naar een tag met een p.

### Styling
Met de CSS (Cascading Style Sheets) kan je de styling van een bestand veranderen deze inline styling overruled dit.

**Inline**

> <p> style="color: green">Green link

**CSS**

![image](https://user-images.githubusercontent.com/29665951/107517189-b5e30380-6bad-11eb-8e3e-ef705e6fcd6f.png)


### Cascading styles
Je kan met CSS makelijk door de tree navigeren.

> Body main section h1{ }

Meestal heb je een apart css bestand waar je alle styling doet die je linkt naar een pagina.

### Query selectors
Je kan met DOM ook de Cascading styles beinvloeden door gebruik te maken van een Query selector.

document.querySelectorAll(".animal").length;

// Dit geeft de hoeveelheid elementen terug met de class animal.

