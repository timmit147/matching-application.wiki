# Hoisting
Voordat een script gelanden wordt wordt er door het helen bestand gezocht of variablen worden opgeroepen. Wat het script dat doet is alle variablen de inhoud undefined geven. Het zelften gebeurd met funtions wanneer je een funtion maakt wordt dit opgeslagen voordat het script geladen wordt. Wanneer je let of const gebruikt wordt dit niet opgeslagen.

## Voorbeelden
### Hoisting variable
Hoet javacript dit bestand leest is beginnen een variabele name te maken met zonder inhoud daarna console.log de inhoud name dat nu undefined is en daarna verandert die de variablen naar tim. Dus wanneer je de inhoud van de variabele later geeft dan dat je het oproept kan je de informatie niet gebruiken. Een tip om geen errors te krijgen is altijd de variabelen aan een begin van de scope gebruiken zodat je zeker weet dat de code werkt.
```javascript
console.log(name);
var name: "tim";
// undefined 
```

### Hosting function
Functies werken eigenlijk het zelfden als variabelen de functie wordt eerst gemaakt en boven het bestand geplaatst en daarna wordt de functie opgeroepen. 
```javascript
Zeghallo();

Funtion Zeghallo(){
console.log("hallo");
}
// hallo
```
Wat javascript eigelijk in de achtergrond doet is de code opdraaien en dan eerst alle functies aanmaken en daarna de functies activereren het maakt dus niet uit waar je een functie plaats maar als je variabele gebruikt is het belangrijk dat deze boven de functie staan anders kan je de variabele niet gebruiken.
```javascript
Funtion Zeghallo(){
console.log("hallo");
}

Zeghallo();
// hallo
```

### Hoisting niet mogelijk met const let
Wanneer je const of let gebruikt worden deze niet opgeslagen met hoiting.
```javascript
console.log(name);
const name: "tim";
// error
```

```javascript
console.log(name);
let name: "tim";
// error
```

## Phase: Creation
Hier worden de funtions en variablen opgeslagen.

```javascript
Variable: undefined 
Zeghallo: fn();

// hier kunnen geen const en let inkomen omdat dit geen hosting heeft.
```


## Phase: Execution
Hier wordt de inhoud toegevoegd.

```javascript
Variable: 22
Zeghallo: Funtion Zeghallo(){
console.log("hallo");
}
```


## Bronnen
Sachdev, R. (2018, 10 juni). Hoisting in Javascript - Frontend Weekly. Medium. https://medium.com/front-end-weekly/hoisting-in-javascript-e049dc9bf086

codeWithSimran. (2021, 7 januari). Hoisting in JavaScript | Frontend interview series | Ep 3. YouTube. https://www.youtube.com/watch?v=7XbfeMQyW4Q