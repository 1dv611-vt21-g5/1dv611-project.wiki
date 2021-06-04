1. Vi kan inte hitta en implementation av unsubscribe i varken [exempelappen](https://gitlab.com/sensative/yggio-service-example/-/blob/master/backend/src/api/routes/subscriptions/controller.js) eller i [Yggio-connect](https://gitlab.com/sensative/yggio-packages/yggio-connect/-/blob/master/src/routes.js) modulen 
2. Beskrivningen av "[publisher](https://docs.ygg.io/publisher/)" är lite vag. Svårt att veta vad Object i request body kommer se ut. Det vore bra med ett mer konkret exempel eller beskrivning.
3. Subscription och channels borde kanske heta samma? Ibland kan det vara förvirrande med olika namn.
4. Refresh-token problemen uppstår när samma användare är inloggad på flera enheter.
5. Svårt att testa en app som är byggd på Yggio exempel-app med unit-tests i och med så många dependencies (beroenden). 
6. Säkerhetsproblem när exempel-appen sparar en app-token i en json-fil. Problematiskt vid driftsättning.
7. Driftsättningen görs fördelaktigt på samma på domän för att undvika session/cookies problem, även om det går att lösa 