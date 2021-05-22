# Testplan
För att komma igång med testning, sammanställs en kravspecifikation där det specificeras vilka områden som behöver testas och godkännas först.
Testarna kommer inledningsvis att genomför utforskande testning, då man söker problem genom att utforska programmet. Därefter utförs manuella tester tillsammans med automatiska tester, skrivna med hjälp av testramverket [Jest](https://jestjs.io/). Testningen kommer att ske löpande under projektets gång.
Testerna kommer att dokumenteras och sammanställas i tabeller och i en generell matrix med alla resultat.
Allt från säkerhet, prestanda och belastning kommer att testas. Dokumentationen utökas löpande.

Målet är att alla krav från [kravspecifikationen](https://docs.google.com/spreadsheets/d/19xX8tXiYOTDOwSeemugj4Iogj-kpo5KJi4Ee8MK8spQ/edit#gid=1713189078) ska testas. De med högst prioritet eftersträvas att testas först.

# Vad testas
De viktigaste kraven med hög prioritet testas först, om det är möjligt. De funktionella kraven är de test som kommer att undersökas och testas i störst utsträckning men kvalitetskraven testas likaså. 

# Vad testas EJ
Projektkraven är inte krav på applikationen i sig så dessa testas ej. Vissa av projektkraven har inflytande på applikationen men dessa krav testas genom att de funktionella kraven testas, så dessa krav täcks också in på så sätt.
Ingen Beta-testning eller acceptance-testning kommer att utföras på grund av tidsbegränsning men feedback från andra elever, handledare samt kund kommer att fås.

# Hur testas applikationen
Olika metoder har valts för att testa de olika kraven och delarna i appen. Här listas de olika metoderna, vilka krav som testas och varför de testas med denna metod. 

### Utforskande testning (exploratory)
Denna metod användas fortlöpande under utvecklandet. Varje gång ändringar sker testas dessa nya funktionaliteter och fel kan hittas genom att bara köra appen och använda den. Det finns ingen log för dessa tester utan problemen åtgärdas genast eller, om det inte är en bug utan en implementation som saknas, så blir det en issue i backlogen.

### Belastningstest
### Prestandatest
### Tillgänglighets testning
### Enhetstester
- Backend
Tester finns tillgängliga i [/backend/test](https://github.com/1dv611-vt21-g5/1dv611-project/tree/master/backend/test).
- Frontend:
Tester finns tillgängliga i [/frontend/test](https://github.com/1dv611-vt21-g5/1dv611-project/tree/master/frontend/tests).

Guide för att köra testerna finns [längre ner](https://github.com/1dv611-vt21-g5/1dv611-project/wiki/Testspecifikation#k%C3%B6ra-tester-guide) i detta dokument.

### Manuella tester
[De manuella testerna](https://docs.google.com/document/d/1Sj7wGXmEPzfLWcVRAHK9yTHsFLTwCTUrTu0QWLPHYBc/edit?usp=sharing)

### API-tester
En del av applikationen kan testas genom att göra anrop till backend API:t. Främst kan Yggios channels updateringar simuleras och responses testas. Krav  [#f10](https://docs.google.com/spreadsheets/d/19xX8tXiYOTDOwSeemugj4Iogj-kpo5KJi4Ee8MK8spQ/edit#gid=1713189078&range=16:16) testas huvudsakligen genom detta test.
En [Postman](https://www.postman.com/)-kollektion finns tillgänglig i [/backend/test](https://github.com/1dv611-vt21-g5/1dv611-project/tree/master/backend/test) för att testa delar av API:et.

### Säkerhetstester

# Åtgärder / Strategier
### Buggar
De buggar som upptäcks genom testningen, läggs till som uppgifter (issues) att arbeta vidare med i backlogen. Där prioriteras de sen utefter vad som anses vara viktigast att lösa först.

# Köra tester, guide

### Enhetstester backend

* öppna terminal 

* Gå till katalogen backend 

* starta backend med npm start

* Gå till en annan terminal

* kör npm run test  

### Enhetstester frontend
// TODO: specificera mera

# Testrapport





