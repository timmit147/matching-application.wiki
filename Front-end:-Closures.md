# Closures 

## Global en local variable
Wanneer je een variable maakt is een bestand dan is dit een global variabele wanneer je een variabele maakt in een functie is het een local variabele. Soms wil je een in een functie alleen een global variabele gebruiken om bijvoorbeeld een gebruikersnaam te tonen omdat dit in meerden functies gebruikt wordt.

```javascript
var gebruikersnaam = "tim";
function myFunction() {
  console.log(gebruikersnaam );
}
```

Wanneer je een variabele wil gebruiken dat alleen local werkt plaats je de variabele in de functie.

```javascript
function myFunction() {
  var gebruikersnaam = "tim";
  console.log(gebruikersnaam );
}
```

Het nadeel van het maken van een local variabele is dat je deze niet kan updaten. Een voorbeeld kan zijn dat je een teller functie wil maken dat alleen werkt wanneer je de functie gebruikt dit kan niet omdat je elke keer wanneer je de functie maakt de variabele wordt gereset. Zie hier een voorbeeld van een teller zonder closure.

```javascript
Funtion teller(){
var nummer= 0;
nummer++
consol.log(nummer);
}

teller();
// 1
teller();
// 1
```

Je ziet dat het nummer van de teller niet hoger wordt wanneer je de functie opnieuw gebruikt omdat de variabele opnieuw wordt opgeroepen.


## Closure
Closure is eigelijk een functie in een functie waarbij de functie een variablen is zodat de informatie in de variabele wordt opgeslagen. De locale variabele wordt nu opgeslagen in de functie zodat de teller nu wel kan optellen.

```javascript
var toevoegen= (function () {
  var teller= 0;
  return function () {teller += 1; return teller }
})();

toevoegen();
toevoegen();
toevoegen();

// the counter is now 3
```

## Bronnen

Zargar, M. (2020, 21 juni). Understanding Closures in JavaScript - The Startup. Medium. https://medium.com/swlh/understanding-closures-in-javascript-11da0f5fb1d5

JavaScript Closures | Daniel Shiffman. (z.d.). shiffman. Geraadpleegd op 7 maart 2021, van https://shiffman.net/a2z/closures/

JavaScript Closures | JavaScript Function Closures. Geraadpleegd op 7 maart 2021, van www.w3schools.com/js/js_function_closures.asp