# Front-end Week 1: Progressive Enhancement Findings
Data sets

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
Het internet is kabels dat grote hoeveelheid bits stuurt in minder dan 1 seconden.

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
