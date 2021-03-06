# Hoisting
Voordat een script gelanden wordt wordt er door het helen bestand gezocht of variablen worden opgeroepen. Wat het script dat doet is alle variablen de inhoud undefined geven. Het zelften gebeurd met funtions wanneer je een funtion maakt wordt dit opgeslagen voordat het script geladen wordt. Wanneer je let of const gebruikt wordt dit niet opgeslagen.

## Voorbeelden
### Hoisting variable
```javascript
console.log(name);
var name: "tim";
// undefined 
```

### Hosting function
```javascript
Zeghallo();

Funtion Zeghallo(){
console.log("hallo");
}
// hallo
```

### Hosting niet mogelijk met const let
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