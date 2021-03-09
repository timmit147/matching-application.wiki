# Database

De database die ik gebruik voor dit project is MongoDB omdat dit makkelijk te gebruiken want het gebruikt json en het is gratis te gebruiken. 

Bij MongoDB kan je MongoDBCompass installeren op je computer om snel data te kunnen bekijken en aanpassen in je database.

## Connecten met database
Wanneer je wil conecten met de database kan dat makkelijk met een url naar de database. Belangrijk om te weten is wanneer je een wachtwoord gebruikt met cijfers en hoofdletters dit moet schijven in unicode.

**Fout**
```html
*hallo*
```
**Goed**
```html
%2Ahallo%2A
```
Met deze url kan je inloggen in je database.

```js
mongodb+srv://username:password@clustername.ubod1.mongodb.net/test
```

## Mongodb gebruiken in code

Om data te kunnen ophalen van de database moet je Mongodb toevoegen in je dependencies.

```npm
npm install mongodb
```

Require de dependencie in de code met de geheimen url die je plaatst in een .env bestand.

```js
var { MongoClient } = require("mongodb");
var client = new MongoClient(process.env.URL);
```

Voorbeeld van het ophalen van data uit de database .

```js
await client.connect();
console.log("Connected correctly to server");
db = client.db("test");
col = db.collection("people");
person = await col.findOne();
console.log(person .name);
//jack
```