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
- GitHub Wiki
- Google Sheets
- Git
- Ngrok

## UI och stil

Komponent-bibliotek frontend för React: [Chakra UI](https://chakra-ui.com/)

Stilen ska efterliknas referensen [Lime](http://phantom-themes.com/lime/theme/templates/admin1/) i så stor utsträckning som möjligt.

# Kommunikation

All kommunikation inom arbetsgruppen kommer ske via [Slack](https://slack.com/intl/en-se/downloads/windows) kanal: 1dv611-grupp-5.  
Kommunikation via kund och Ysocial sker via mejl korrespondens samt via en inbjudbar Slack kanal. 

# För utvecklare

### Clona git-repot

1. Skapa ett konto via GitHub för att få tillgång till Ysocial´s organisation.

2. Klona ner repot med hjälp utav SSH-nyckel [Lägg till SSH](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

3. Via IDE terminalen skriv: `git clone git@github.com:1dv611-vt21-g5/1dv611-project.git`

4. Gå in i rätt katalog, skriv i terminalen cd 1dv611-project

5. Skapa en egen branch via din IDE,  skriv i terminalen “`git checkout -b dev-DittNamn`”

6. Skriver git branch i din terminal för att se så du är rätt.

Exempel utskrift: 
`*dev-DittNamn`
`master`


### Kör appen lokalt

7. För att starta appen lokalt för utvecklingssyfte, starta appen enligt följande:

`cd 1dv611-project/backend`

`npm start`

och

`cd 1dv611-project/frontend`

`npm run dev`

8. Öppna webbläsaren, navigera till http://localhost:3000. Logga in med YGGIO_ACCOUNT_USERNAME och YGGIO_ACCOUNT_PASSWORD som finns i backend/src/config/common.js (kommer att flyttas till en .env fil).

### Välj arbetsuppgifter 

9. Välj nuvarande iteration och välj en uppgift "To Do" i listan i [projects](https://github.com/1dv611-vt21-g5/1dv611-project/projects).

10. Markera uppgiften som påbörjad (In Progress) i nuvarande iteration och arbeta med uppgiften.

11. När du är klar, markera uppgiften som avslutad i [projects](https://github.com/1dv611-vt21-g5/1dv611-project/projects), i nuvarande iteration.

### Uppdatera repo

12. Använd `git add .` `git commit -m 'passande text'` och `push -u origin dev-DittNamn` föra att spara ändringar till din branch under arbetes gång.

13. För att undvika konflikter måste en pull request skapas manuellt på Github och jämföras med master branch. Godkänn eller ändra.


# Produktion
Applikationens serversida kommer att produktionssättas på Heroku och klientsidan på Netlify.


# Versionshantering
Vi kommer att jobba med GitHub både när det kommer till kod och planering för det är bra när det kommer till versionshantering. Alla kan jobba med samma dokument, det finns en historik och man kan se vem som gjort vad.
