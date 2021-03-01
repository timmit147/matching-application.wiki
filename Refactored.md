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

