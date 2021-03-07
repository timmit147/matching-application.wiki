# Closures
Wanneer je een variable gebruikt buiten een functie spreek je over closure. Een zelfden functie kan verschillenden gegevens geven wanneer je de variablen buiten de functie plaatst.

Hier zie je wanneer je de variablen buiten de functie plaatst.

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

Hier zie je wanneer je de variablen binnen de functie plaatst.

```javascript
Funtion Timer(){
var counter = 0;
consol.log(counter);
}

Timer();
// 0

Timer();
// 0
```

## Bronnen

Zargar, M. (2020, 21 juni). Understanding Closures in JavaScript - The Startup. Medium. https://medium.com/swlh/understanding-closures-in-javascript-11da0f5fb1d5

JavaScript Closures | Daniel Shiffman. (z.d.). shiffman. Geraadpleegd op 7 maart 2021, van https://shiffman.net/a2z/closures/