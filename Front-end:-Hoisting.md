# Hoisting
Voordat een script gelanden wordt wordt er door het helen bestand gezocht of variablen en functies worden opgeroepen. Wat het script doet is alle variablen en functies in het geheugen bovenaan plaatsen maar blijven in de code op de zelfden plaats. let en const worden niet opgeslagen in het geheugen en zijn daarom ook geen hoisting.

## Voorbeelden

### Hosting function
Wanneer je niet weet wat hosting is zou je denken dat wanneer je een functie gaat oproepen voordat die gemaakt is niet zou moeten werken maar doordat de functie is opgeslagen in het geheugen is het mogelijk of de functie te gebruiken voordat die is gemaakt. Hier onder zie je een voorbeeld dat eerst de functie wordt opgeroepen en daarna de functie gemaakt en de code nog steeds werkt.

```javascript
Zeghallo();

Funtion Zeghallo(){
console.log("hallo");
}
// hallo
```

### Hoisting variable
Pas wanneer de variabele informatie geeft dan pas kan de variabele gebruiken in je code anders geeft die terug dat de variabele geen informatie heeft(undefined).
```javascript
console.log(num); //undefined
var num;
console.log(num); //undefined
num = 6; 
console.log(num); //6
```


## Phase: Creation
In de creation fase worden de funtions en variablen opgeslagen in het geheugen wanneer deze hosting hebben. Omdat let en const niet worden opgeslagen in het geheugen kan je deze niet overal gebruiken in de code. Alleen de declarations worden opgeslagen van de variabelen niet de inhoud van de variabelen.

```javascript
Variable: undefined 
Zeghallo: fn();
```


## Phase: Execution
In deze fase wordt de code gelezen van boven tot onder en krijgen de variabelen waardes die dan worden uitgevoerd in bij voorbeeld een functie.

```javascript
Variable: 22
Zeghallo: Funtion Zeghallo(){
console.log("hallo");
}
```

## Bronnen
Sachdev, R. (2018, 10 juni). Hoisting in Javascript - Frontend Weekly. Medium. https://medium.com/front-end-weekly/hoisting-in-javascript-e049dc9bf086

codeWithSimran. (2021, 7 januari). Hoisting in JavaScript | Frontend interview series | Ep 3. YouTube. https://www.youtube.com/watch?v=7XbfeMQyW4Q

Hoisting - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (n.d.). MDN Web Docs. Retrieved February 28, 2021, from https://developer.mozilla.org/en-US/docs/Glossary/Hoisting
