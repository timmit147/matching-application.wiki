# Deployment

Ik gebruik Vercel om mijn website live te zetten wat handig is dat je een Github account kan koppelen waardoor je het snel live kan zetten.

![image](https://user-images.githubusercontent.com/29665951/110476118-ed2bce00-80e1-11eb-94a1-fed1e5e435c1.png)

## .env

Het is niet mogelijk om je .env bestand live te zetten omdat mensen dan je database kunnen aanpassen. Vercel gebruikt voor geheimen informatie Environment Variables waar je een variablen kan opslaan zonder dat mensen het kunnen bekijken.

![image](https://user-images.githubusercontent.com/29665951/110476433-43007600-80e2-11eb-837a-437cf0ce43cb.png)

Je kan deze oproepen met de volgenden code.

```js
var client = new MongoClient(process.env.URL);
```

Wanneer je een error krijgt kan je met redeploy opnieuw de server runnen met de aanpassingen die je hebt gedaan.

![image](https://user-images.githubusercontent.com/29665951/110476924-d8036f00-80e2-11eb-9c29-2c922586bc00.png)
