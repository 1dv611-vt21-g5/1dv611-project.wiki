# Tekniker
Som implementationsspråk kommer JavaScript att användas. Serversidan kommer att utgöras av en NodeJS-plattform med Express som ramverk. Klientsidan kommer att implementeras med React som ramverk.
För datalagring kommer MongoDB att användas

Övriga tekniker och verktyg som kommer användas:
- Yggio API
- Twitter API
- VS Code
- HTML5
- CSS3
- OAuth
- GitHub Projects

## UI och stil

Komponent-bibliotek front end för React: [Chakra UI](https://chakra-ui.com/)

Stilen ska efterliknas referensen [Lime](http://phantom-themes.com/lime/theme/templates/admin1/) i så stor utsträckning som möjligt.


# Utveckling

## Starta appen
För att starta appen lokalt för utvecklingssyfte, starta appen enligt följande:

`cd 1dv611-project/backend`

`npm start`

och

`cd 1dv611-project/frontend `

`npm run dev`

Öppna webbläsaren, navigera till http://localhost:3000. Logga in med YGGIO_ACCOUNT_USERNAME och YGGIO_ACCOUNT_PASSWORD som finns i [backend/src/config/common.js](https://github.com/1dv611-vt21-g5/1dv611-project/blob/master/backend/src/config/common.js) (kommer att flyttas till en .env fil).



# Produktion
Applikationens serversida kommer att produktionssättas på Heroku och klientsidan på Netlify.


# Versionshantering
Vi kommer att jobba med GitHub både när det kommer till kod och planering för det är bra när det kommer till versionshantering. Alla kan jobba med samma dokument, det finns en historik och man kan se vem som gjort vad.
