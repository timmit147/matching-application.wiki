# Scope
De scope is het gebied waar de variablen invloed op heeft. 

## Const scope

Hier onder zie je een voorbeeld waarbij de if functie een local const gebruikt en dat de console.log buiten deze functie geen informatie kan halen uit de functie.

```javascript
if (true) {
  const message = 'Hello';
  console.log(message); // 'Hello'
}
console.log(message); // throws ReferenceError
```

## Var scope

Wanneer je gebruik maakt van een var kan je de code wel buiten de if statement gebruiken.

```javascript
if (true) {
  var message = 'Hello';
  console.log(message); // 'Hello'
}
console.log(message); // 'Hello'
```

## Function scope

Wanneer je een functie gebruikt kan je niet de variabelen gebruiken omdat alles buiten de functie zit niet meer binnen de scope.

```javascript
function test() {
  var message = 'Hello';
  console.log(message);  // 'Hello'
}

console.log(message); // throws ReferenceError
```

## Lexical scope

Een functie binnen de eigen scope kan altijd een variabelen gebruiken buiten deze scope. Wanneer je bijvoorbeeld in het begin van het bestand variabelen plaatst kan je de gebruiken in alle functies omdat de variabelen buiten de scope van de functies worden opgeroepen.

```javascript
var message = 'Hello';

function test() {
  console.log(message);  // 'Hello'
}

console.log(message); // 'Hello'
```

## Global scope

Wanneer je een script gaat laden in een bestand met variabelen heb je te maken met een global variabelen omdat deze gebruikt wordt in verschillenden scripts.

```javascript
<script src="myScript.js"></script>
```

## Bronnen
What is the difference between scope and context in javascript. (2014, 22 oktober). [Video]. YouTube. https://www.youtube.com/watch?v=hDT3IbvH-9I

Pavlutin, D. (2020, 24 april). A Simple Explanation of Scope in JavaScript. Dmitri Pavlutin Blog. https://dmitripavlutin.com/javascript-scope/