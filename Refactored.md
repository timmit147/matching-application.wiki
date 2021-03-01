# Refactored
Soms maak ik de code niet goed overzichtelijk of gebruik ik onduidelijke namen maar met de onderstaande aanpassingen gaat mijn code er beter uit zien.

## Variable names
Ik gebruik nu Nederlands en Engels door elkaar maar ik kan beter alles in het Engels schijven en meer specifiek zeggen wat de variabelen doet inplaats van name first name of fullname.

### Slecht

```javascript
var naam = "jon";
var leeftijd = "22";
```

### Goed


```javascript
var firstname = "jon";
var age = "22";
```

## Verwijder oude code
Ik laat vaak veel code achter die ik niet meer gebruik en het beste is om dit gewoon weg te gooien. Ook heb ik vaak test console.log die ik soms laat zitten maar deze kan ik het beste verwijderen of een error melding aan toevoegen.

### Slecht
```javascript
// // Check of connected to cluster0
// async function run() {
//     try {
//         await client.connect();
//         console.log("Connected correctly to server");
//     } catch (err) {
//         console.log(err.stack);
//     } finally {
//         await client.close();
//     }
// }
// run().catch(console.dir);
```

### Goed

```javascript

```

## Tabs gebruiken
Soms gebruik ik geen tabs in mijn code waardoor de code niet duidelijk laat zien waar de bracket eindigen. Ik gebruik nu beautifier die dit nu automatich doet waardoor de code er overzichtelijker uit ziet.

### Slecht
```javascript
// profiel pagina
app.get('/', (req, res) => {

res.render('profiel', {
name: name,
age: age
})

});
```

### Goed
```javascript
// profiel pagina
app.get('/', (req, res) => {

    res.render('profiel', {
        name: name,
        age: age
    })

});
```


## Variablen op verschillenden locaties
Wanneer ik een nieuwe functie maak plaats ik meestal de variabelen die ik vaker gebruik dicht bij de functie maar het is beter dat ik dat bovenaan de pagina plaats.

### Slecht
```javascript
const port = 3000
const path = require('path');

const pug = require('pug');

app.set('view engine', 'pug')


var bodyParser = require('body-parser')
app.use(bodyParser.json());
app.use(express.urlencoded());

var name = "jon";
var age = "22";

// profiel pagina
app.get('/', (req, res) => {

    res.render('profiel', {
        name: name,
        age: age
    })

});
```

### Goed
```javascript
app.use(bodyParser.json());
app.use(express.urlencoded());

app.set('view engine', 'pug')

const port = 3000
const path = require('path');
const pug = require('pug');
var bodyParser = require('body-parser')
var name = "jon";
var age = "22";

// profiel pagina
app.get('/', (req, res) => {

    res.render('profiel', {
        name: name,
        age: age
    })

});
```

## Onduidelijke instructies
Ik schijf vaan uitleg die ik alleen begrijp maar ik moet beter uitleggen wat de code doet en welke actie er voor zorgt dat de functie van start gaat. Ook moet ik hier geen Nederlands gaan schijven maar alleen Engels.

### Slecht
```javascript
// Localhost

// Pug

// profiel pagina

// verander info pagina
```

### Goed
```javascript
// Connect localhost 

// Add Pug to script to use in code

// Create profile page when typing in url /profile

// Change profile page after post action /changeinfo
```
