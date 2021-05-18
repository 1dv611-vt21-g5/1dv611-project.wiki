# Tekniker
Som implementationsspråk kommer JavaScript att användas. Serversidan kommer att utgöras av en NodeJS-plattform med Express som ramverk. Klientsidan kommer att implementeras med React som ramverk.
För datalagring kommer MongoDB att användas.

Övriga tekniker och verktyg som kommer användas finns länkade nedan. Klicka på ett verktyg eller teknik för att få reda på mer om hur det används:

## Klientsidan 
- [HTML5](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/HTML5) - Senaste standarden
- [CSS3](https://www.w3schools.com/css/) - Senaste versionen
- [JavaScript](https://developer.mozilla.org/sv-SE/docs/Web/JavaScript) - Som utvecklingsspråk
- [React](https://reactjs.org/) - Ramverk på klientsidan
- [Next.js](https://nextjs.org/) - Ramverk för react (klientsidan)
- [Netlify](https://www.netlify.com/) - Produktionssättning för klientsidan
- [Chakra UI](https://chakra-ui.com/) - Komponent-bibliotek frontend för React

## Serversidan
- [Node.js](https://nodejs.org/en/) - Server (javascriptmotor)
- [JavaScript](https://developer.mozilla.org/sv-SE/docs/Web/JavaScript) - Som utvecklingsspråk
- [Express](https://expressjs.com/) - Ramverk på serversidan
- [Heroku](https://www.heroku.com/) - Produktionssättning för serversidan

## Utvecklingsverktyg 
- [VS Code IDE](https://code.visualstudio.com/) - Som utvecklingsmiljö
- [Git](https://git-scm.com/) - För versionshantering
- [Ngrok](https://ngrok.com/) - I utvecklingssyfte, eftersom vi kör applikationen lokalt

## Testning
- [ESLint](https://eslint.org/docs/developer-guide/code-conventions) - Kodstandard
- [Postman](https://www.postman.com/) - Under utvecklingen och testning, för att simulera uppdateringar och annat
- [Jest](https://jestjs.io/) - Testramverk

## Dokumentation 
- [GitHub Projects](https://github.com/features/project-management/) - För iterationsplanering
- [GitHub Wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis) - För dokumentation av projektet
- [Google Sheets](https://www.google.com/sheets/about/) - För tidsrapportering och tidsplan

## Övrigt
- [Yggio API](https://docs.ygg.io/sdk/#yggio-service-example) - För att få tag på data från Yggio-plattformen
- [Zapier](https://zapier.com/) - Som mellanhand i integrationen mellan Yggio och Twitter (eller andra plattformar)
- [MongoDB](https://www.mongodb.com/2) - Datalagring
- [OAuth](https://en.wikipedia.org/wiki/OAuth) - För inloggning

## Stil 
Stilen ska efterliknas referensen [Lime](http://phantom-themes.com/lime/theme/templates/admin1/) i så stor utsträckning som möjligt.

# Kommunikation

All kommunikation inom arbetsgruppen kommer ske via [Slack](https://slack.com/intl/en-se/downloads/windows), kanal: 1dv611-grupp-5.  
Kommunikation via kund och Ysocial sker via mejlkorrespondens samt via en inbjudbar Slackkanal. 

# För utvecklare

### Klona git-repot

1. Skapa ett konto via [GitHub](https://github.com/) för att få tillgång till Ysocials organisation.

2. Klona ner repot med hjälp av SSH-nyckel [Lägg till SSH](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

3. I IDE-terminalen skriv kommandot `git clone git@github.com:1dv611-vt21-g5/1dv611-project.git`.

4. Gå in i rätt katalog, skriv kommandot `cd 1dv611-project` i terminalen.

5. Skapa en egen branch via din IDE, skriv i terminalen `git checkout -b dev-DittNamn`.

6. Skriv kommandot `git branch` i terminalen för att kontrollera att du är i rätt branch.

Exempelutskrift: 

`*dev-DittNamn`

`master`


### Kör appen lokalt

7. För att starta appen lokalt, för utvecklingssyfte, starta appen enligt följande kommandon:

`cd 1dv611-project/backend`

`npm install`

`npm start`

och

`cd 1dv611-project/frontend`

`npm install`

`npm run dev`

8. Öppna webbläsaren, navigera till http://localhost:3000. Logga in med YGGIO_ACCOUNT_USERNAME och YGGIO_ACCOUNT_PASSWORD som finns i backend/src/config/common.js (kommer att flyttas till en .env fil).

### Välj arbetsuppgifter 

9. Välj nuvarande iteration och välj en uppgift "To Do" i listan i [Projects](https://github.com/1dv611-vt21-g5/1dv611-project/projects).

10. Markera uppgiften som påbörjad (In Progress) i nuvarande iteration och arbeta med uppgiften.

11. När du är klar, markera uppgiften som avslutad i [Projects](https://github.com/1dv611-vt21-g5/1dv611-project/projects), i nuvarande iteration.

### Uppdatera repo

12. Använd `git add .` `git commit -m 'passande text'` och `push -u origin dev-DittNamn` föra att spara ändringar till din branch under arbetes gång.

13. För att undvika konflikter måste en pull request skapas manuellt på Github och jämföras med master branch. Godkänn eller ändra.

# Backend projektstruktur
[Förklaringsmodell](https://github.com/1dv611-vt21-g5/1dv611-project/wiki/Projektstruktur) över hur applikationen är uppbyggd på serversidan.

[Flowdiagram](https://github.com/1dv611-vt21-g5/1dv611-project/wiki/Flow-diagram) över hur applikationens viktigaste Use Case-flöden ser ut.

# Dataflöde
Nedan beskriver hur appen fungerar generellt, en uppdaterad version av våra tidigare flödesdiagram, förklaringar nedanför:
![](https://i.imgur.com/A2tQTCz.png)

### 1. Configuration Flow
Beskriver hur man inledningsvis loggar in i vår plattform och aktiverar + konfigurerar IoT-sensorer man vill skicka vidare till Zapier.
### 2. Device Updates Flow
Beskriver vad som sker när man konfigurerat en IoT-device och Yggio-plattformen skickar en webhook med datauppdatering.
### 3. Data Flow Hierarchy
Beskriver hierarkin i dataflödet - Det finns bara en specifik Device (IoT-sensor), men varje användare kan konfigurera denna på olika sätt beroende på vad dem vill använda den till i Zapier, vissa kanske bara vill skicka temperaturen, andra vill skicka temperatur + luftfuktighet, osv. Dessa kallar vi för Nodes. Varje användare kan i sin tur skapa hur många Zaps dem vill, även om dessa använder samma Node - man kanske både vill Twittra och skriva på Slack.



# Produktion
Applikationens serversida kommer att produktionssättas på Heroku och klientsidan på Netlify.


# Versionshantering
GitHub används både för kod, dokumentation och planering för att kunna versionshantera allt vi gör. Alla i teamet kan jobba med samma dokument, det finns  historik så att man kan se vem som gjort vad och eventuellt backa tillbaks om det är nödvändigt.
Google Docs används också i viss utsträckning och på samma sätt som GitHub med versionshantering.
