# Template engines

In mijn app gebruik ik Pug om templates te maken van pagina's. Om Pug te gebruiken moet je deze require met de onderstaande code en kan je de view engine aanpassen dat het Pug gebruikt.

```node
var pug = require('pug');
app.set('view engine', 'pug')
```

## Render template
Om een template te laden moet je res.render gebruiken en dan de naam van de template. Wanneer je Pug gebruikt moet je alle templates plaatsen in een vieuws mapje met en de bestanden moeten eindigen op .pug .

```node
res.render('changeinfo', {
   name: person.name,
   age: person.age
})
```

Dynamic content

Wanneer je een template rendert kan je variablen sturen naar de template bijvoorbeeld een array van films of data van de database.

```node
name: person.name,
```

Om de variablen te gebruiken in je template gebruik je de onderstaande code.

```node
#{name}
```


## Include

Wat heel handig is aan het gebruiken van een template is dat je include kan gebruiken. Include zorgt er voor dat je met een regel code de hele header kan laden in plaats van dit elke keer helemaal te gaan uitschijven.

```node
include templates/head.pug
```
```node
include templates/food.pug
```
## Html bouwen met pug

Inplaats van met html alle divs te maken kan je met Pug een aantal li items laden en daar dan dynamiche content inplaatsen.

**Voor**
```node
<li>item</li>
<li>item</li>
<li>item</li>
<li>item</li>
<li>item</li>
<li>item</li>
```

**Na**
```node
for (var x = 0; x < 6; x++)
  li item
```

## Fouten
Wanneer je gebruik maakt van Pug kan je een error krijgen dat je niet tabs een dubbel spatie mag gebruiken in je code dus wanneer je een template maakt moet je alle dubbelen spaties er uit halen en vervangen door tabs.

Je kan ctrl f doen op windows en klikken op find all om alle spaties te vinden en te verwijderen.

![image](https://user-images.githubusercontent.com/29665951/110467766-afc24300-80d7-11eb-9d7e-d08b973368a3.png)

Ook wat voor een probleem kan zorgen is dat je de tekst niet goed heb ingesprongen omdat Pug heel erg gevoelig is in waar de tag begint en waar eindigt.

**Fout**
```node
<section>
<h1>Profiel</h1>
<p>Personaliseer je profiel.</p>
</section>
```

**Goed**
```node
<section>
      <h1>Profiel</h1>
      <p>Personaliseer je profiel.</p>
</section>
```

## Andere templates engines
Ik heb 3 template engines naast elkaar gezet en ik vond Pug het fijnste lezen en de documentatie was duidelijker om te begrijpen.

### Pug
Korten tekst en makkelijk te begrijpen.

```js
<p>#{name}#{age}<p>
```

### EJS
Lange tekst en het maken van een fout door bijvoorbeeld een = te vergeten is groot.

```js
<p><%= name %><%= age %></p>
```
### handlebarsjs
Door te veel brackets zou ik hier sneller fouten maken.

```js
<p>{{name}}{{age}}</p>
```


