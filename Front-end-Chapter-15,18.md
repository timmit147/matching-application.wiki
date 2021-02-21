# Chapter 15: Handling events

## Event handlers
In plaats van elke seconden te checken geeft de handler een teken wanneer iets gebeurd

## Events and DOM nodes
Met de DOM kan je maar 1 event handler gebruiken maar met de addEventListener kan je zoveel je wil.

## Event objects
Door te kijken naar het object kan je zien hoe een actie start bijvoorbeeld met type "click" of "mousedown".

## Propagation
Wanneer je een klikbaar element hebt in een ander klikbaar element kan je met "stopPropagation" er voor kiezen welke je klikbaar wil maken. Standaart gaat een button handler eerst.

## Default actions
Een browser heeft Standaard handlers zoals pijl naar beneden scrollt de pagina naar benden je kan dit overschrijven met "preventDefault" als je daar een goede reden voor hebt.

## Key events
Wanneer je typt heb je een "keydownn" "keyup" event. Oppassen wanneer je een key down lang indrukt herhaalt die 100x dit event en a is anders A met capslock. Het kan zijn dat oude toetsentborden of digitalen toetsenborden geen key event hebben en daarom dit niet kunnen gebruiken.

## Pointer events
Je kan met de muis iets aanwijzen en met touchscreen de events verschillen hier in.

## Mouse clicks
hierbij heb je "mousedown" en "mouseup" werk het zelften als key events. "clientX" "clientY" bepaald de locatie op het scherm in pixels.

## Mouse motion
"mousemove" event kan samen met "clientX" "clientY" bijvoorbeeld een teken programma maken.

## Touch events
Touch is anders dan muis en toetsenbord met ook andere events zoals "touchstart" "touchmove" "touchend".  Met je mobiel kan je meerderen keren klikken en daarom heeft het een "touches" property waarbij je meerderen waardens kan verzamelen voor alle vingers met elk een eigen "clientX", "clientY", "pageX", en "pageY".

## Scroll events
Met "scroll" kan je zien waar een gebruiker kijkt.

## Focus events
Wordt toegevoegd wanneer die op de pagina is.

## Load event
Hiermee kan je instellen wanneer is wordt geladen.

## Events and the event loop
Wanneer je een event gaat laden kan dit lang duren en moeten andere events wachten door verschillenden events in ander bestanden te laden kan je verschillenden dingen tegelijk opvragen.

## Timers
Je kan hiermee een functie stil zetten of laten wachten voor een bepaalden tijd in millisecondes.

## Debouncing
Wanneer je niet wil dat een event te vaak gebeurd kan je met setTimeout Debounding.

# Chapter 18: HTTP en Forms

## The protocol
Wanneer je de browser iets vraagt via http kan dat met "GET", "POST", en  "DELETE" dit zijn de method van opvragen. na de methode komt het path waarbij je een specifieke locatie opvraagt op een server.

Je kan error codes krijgen wanneer het begint met 2 is alles goed 4 is er een fout met de vraag 5 is er een fout op de server waar je niks aan kan doen.

Wanneer je een pagina opvraagt kan je precies zien wanneer het laatsten is aangepast en hoe groot het bestand is.

## Browsers en HTTP
Met een form kan je eigen data naar een server sturen. Wanneer je in de URL speciale tekens wil schijven zoals een ? gebruik je deze code %3F omdat de URL geen speciale tekens kan lezen. 

## Fetch
Met fetch kan je via een url data sturen en ontvangen en daarna tonen op een pagina.

## HTTP sandboxing
Dit is een beveiliging in de browser zodat je niet zomaar code kunnen aanpassen zonder toepassing.

## Appreciating HTTP
Je kan code laten draaien op de server inplaats in de browser waardoor bijvoorbeeld een website sneller werkt.

## Security and HTTPS
Wanneer je privé informatie stuurt via het internet kan je niet normalen http gebruiken maar moet je https gebruiken dit zorgt er voor dat de server eerst checkt of dit een veilige verbinding is voordat informatie gestuurd wordt.

## Form fields
Met de <form> tag kan je informatie sturen via het internet wanneer je dit niet doet stuurt die de informatie alleen naar het browser. Informatie dat je kan versuren zijn text, password (dit kan de gebruiker niet zien), checkbox, radio en file.

## Focus
Wat een form anders maakt dan andere elementen is dat je kan focussen op het element waardoor je met de tab toets van het enen input veld kan gaan naar de anderen. Standaard heeft een browser een autofocus maar dit kan je aanpassen met javascript. Het is mogelijk om een focus toevoegen aan html elementen die dat niet hebben.

## Disabled fields
Je kan een veld niet actief maken dan wordt die grijs maar wat ik heb geleerd in anderen lessen is dat progressive disclosure hier beter werkt.

## The form as a whole
Voordat een form verstuurd wordt kan je met javascript controleren of allen velden zijn ingevuld of dat de goede informatie is beschreven. Wanneer alles klopt kan je met de submit button het formulier versturen of met enter.

## Text fields
Je kan hiermee tekst manipuleren bijvoorbeeld door het vervangen van informatie.

## Storing data client-side
Het opslaan van variabelen blijft niet voor altijd wanneer je een pagina opnieuw laad zijn alle variabelen gereset. Met localStorage kan je variabelen opslaan in je browser totdat het is overschreven.