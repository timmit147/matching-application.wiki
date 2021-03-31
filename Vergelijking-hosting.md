# Vergelijking hosting
Wanneer je gebruik maakt van een node.js in je website heb je daarvoor een hosting nodig die dat kan runnen. Ik heb onderzoek gedaan naar 2 hosting website vercel en Heroku. 

## Vercel
Maakt goed gebruik van progressieve in enhancement zodat je alleen de informatie krijgt te zien die voor jouw belangrijk zijn.

## Build log
wat ik heel handig vind aan Vercel is dat je duidelijk kan zien welke fouten terug komen tijdens de deployment met de kleuren oranje en rood.
![image](https://user-images.githubusercontent.com/29665951/113149034-db49d080-9232-11eb-8364-0e43b7097210.png)

## Secret key
De uitleg hoe je variabelen kan meegeven die geheim moeten zijn vind ik heel duidelijk. Wat helaas niet zo makkelijk kan is wanneer je een secret key maakt je deze niet meer kan aanpassen.

Wanneer je gebruik wil maken van een Secret key in je code moet je dit oproepen met ```process.env.URL``` je kan het zelften doen als je de poort wil krijgen of url ```process.env.PORT``` .

![image](https://user-images.githubusercontent.com/29665951/113149236-121fe680-9233-11eb-9d33-80a5dd1dc853.png)



## Heroku
Werkt goed veel documentaties pagina's zijn alleen niet super overzichtelijk.

## Build log
Wat ik minder handig vind bij het builden van de website is dat je niet duidelijk ziet met kleuren wat een fout is of een error.
![image](https://user-images.githubusercontent.com/29665951/113150658-97f06180-9234-11eb-8dda-f9d80b533ef6.png)

## Config Vars
Wanneer je .env wil gebruiken in Heroku gebruik je Config Vars om informatie geheim te houden in je code. Wat ik beter vind aan Heroku is dat je de informatie makelijk kaan aanpassen of verwijderen.
![image](https://user-images.githubusercontent.com/29665951/113150146-0c76d080-9234-11eb-912f-84cca083867c.png)

## Gekozen hosting 
Ik heb gekozen voor Vercel om de app te deployen omdat het oplossen van errors makkelijker te begrijpen is en de website overzichtelijker lijkt.
