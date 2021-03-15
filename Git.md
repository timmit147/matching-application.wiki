# Git

Tijdens de lessen hebben we veel geleerd over GIT en dat je daarmee versies van een bestand kan maken. Je kan met GIT een bestand terug zetten naar een vorige versie en zien welke aanpassingen je hebt gemaakt in een bestand. Wanneer je samen werkt in een team kan je zien wie welke aanpassingen heeft gemaakt en sneller zien hoe errors zijn ontstaan.

## Hoe werkt GIT
Git is eigenlijk een boom met verschillenden vertakkingen waarbij de boom stronk de master heet en de vertakkingen branches heten. Wanneer je in een team werkt wil je niet dat je met verschillenden mensen tegelijk in 1 bestand werkt daarom kan je met een branch taken verdelen en wanneer de taak voltooit is kan je dit samenvoegen met de master.

Hier onder een voorbeeld van branches.
![git-branches-merge](https://user-images.githubusercontent.com/29665951/111138095-d5d85f00-857f-11eb-9503-8b1b672f0ed6.png)

## Samenvoegen branches 
Wanneer je aanpassingen wil toevoegen aan de master kan het zijn dat je in het zelfden bestanden een aanpassing hebt gemaakt als een ander persoon je krijgt dan een merge conflict. De code laat bij een merge conflict zien welke bestanden tegelijk zijn aangepast en laat zien welke aanpassing is vericht om dit op te lossen moet je een keuze maken welke aanpassingen goed of fout zijn en de fouten verwijderen en daarna het bestand opslaan.

Hier onder zie je een voorbeeld van een conflict die je moet aanpassen.
```
<<<<<<<<<<<<
aanpassingen die jij hebt gemaakt.
=============
aanpassingen van iemand anders
>>>>>>>>>>> bsjsf23322f3jf23f892f3
```

Beiden toestaan
```
aanpassingen die jij hebt gemaakt.
aanpassingen van iemand anders
```

Jouw veranderingen toestaan

```
aanpassingen die jij hebt gemaakt.
```

## GIT gebruiken
1. Je begint altijd in een map naar keuze waar je een GIT repository van wil maken.
2. Type ```git init``` om een repository te maken.
3. Nu moet je alle bestanden toevoegen met ```git add```.
3a. Met een gitignore bestand kan je aangeven welke bestanden je niet in git wil hebben bijvoorbeeld wachtwoorden anders wordt dit meteen toegevoegd wanneer je een nieuw bestand aanmaakt.
4. Type ```git commit``` om bestanden in de repository te zetten.
5. Als laatsten doe je ```git push``` om de bestanden online te zetten.

## Bronnen
Noble Desktop. (2020, 3 december). Git Branches: List, Create, Switch to, Merge, Push, & Delete. git-branches. https://www.nobledesktop.com/learn/git/git-branches

Wikipedia contributors. (2021, 15 maart). Git. Wikipedia. https://en.wikipedia.org/wiki/Git

J. (2015, 7 oktober). How to: Create a git Merge Conflict. JonathanMH. https://jonathanmh.com/how-to-create-a-git-merge-conflict/