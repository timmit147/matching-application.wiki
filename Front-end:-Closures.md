# Closures 

Een closure is een funtie in een funtie dat opnieuw opgeroepen kan worden en zijn eigen regels heeft.

Een voorbeeld van een closure kan zijn een huis waarbij je een kamer hebt waar je eigen regels hebt maar wanneer je door het huis gaat lopen andere regels gelden. Closure zorgt er eigelijk voor dat  waarbij je niet uit de kamer mag komen je bent opgesloten. Met closure zorg je er voor dat je wel uit de kamer kan en dingen kan pakken zoals een koekje en deze dan in je eigen kamer opeten. Je kan dan ook meerderen kamers maken waarbij andere regels gelden.

```javascript
function huis() {
  let koekje= 'Ik pak een koekje buiten mijn kamer';

  function kamer() {
    console.log(koekje);
  }

  return kamer;
}

const huis1 = huis();
const huis2 = huis();
huis1();
huis2();
```


# Closures
Je hebt locale variabele en globale variabele met closure kan je globale variabele veranderen in een locale variabele de variabele is dan private. Een private variabele kan alleen gebruikt worden binnen de functie waar het is gemaakt omdat het verborgen is voor de rest van de code.

Closure zit altijd standaard in javascript functies maar wanneer je een andere code taal gebruikt zonder closure zou je bijvoorbeeld altijd informatie moeten oproepen met bijvoorbeeld een query.

Wanneer je bijvoorbeeld 2 timers wil maken waarbij ze alebij hun eigen tijd hebben dat niet gelinkt is aan 1 globale variable kan je gebruik maken van closure.

closure is eigelijk een soort van een eigen omgeving dat afgezondert is van de buitenwereld

Hier zie je wanneer je de variabele buiten de functie plaatst. Anderen functies kunnen gebruik maken van de globale variabele.

```javascript
var counter = 0;

Funtion Timer(){
consol.log(counter);
}

Timer();
// 0

counter = 1;
Timer();
// 1
```

Hier zie je wanneer je de variabele binnen de functie plaatst. Alleen deze funtie kan gebruik maken van de variabele counter.

```javascript
Funtion Timer(){
var counter = 0;
consol.log(counter);
}

Timer();
// 0
```

## Private variabele


## Bronnen

Zargar, M. (2020, 21 juni). Understanding Closures in JavaScript - The Startup. Medium. https://medium.com/swlh/understanding-closures-in-javascript-11da0f5fb1d5

JavaScript Closures | Daniel Shiffman. (z.d.). shiffman. Geraadpleegd op 7 maart 2021, van https://shiffman.net/a2z/closures/