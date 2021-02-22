# Context
Context heeft te maken in welke situatie je informatie opvraagt. Een voorbeeld van context kan zijn dat je de naam van mensen moet onthouden en elke andere context heb je anderen namen maar het doel blijft het zelfden.

## This

Wanneer je this gebruikt in een object heeft dat te maken met de context waar het zich bevind. This is een verwijzing om te zoeken in het object met de variabelen name.

```javascript
var objA ={
  name = 'tim';
  sayname : function(){
    alert(this name);
  }
}

objA.sayname(); // Tim 
```

## Change context

Je kan de context veranderen met waardoor je gebruik kan maken van anderen variablen die niet in een bepaald object zitten. Het voorbeeld hier onder verandert de context van objA naar objB waarbij het this nu gebruik maakt van de name variabelen van objB.

```javascript
var objA ={
  name = 'tim';
  sayname : function(){
    alert(this name);
  }
}

var objB{
  name = 'jack';
}

objA.sayname.apply(objB); // Jack
```

## Bronen
What is the difference between scope and context in javascript. (2014, 22 oktober). [Video]. YouTube. https://www.youtube.com/watch?v=hDT3IbvH-9I