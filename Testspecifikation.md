# Testplan
För att komma igång med testning, sammanställs en kravspecifikation där det specificeras vilka områden som behöver testas och godkännas först.
Testarna kommer inledningsvis att genomför utforskande testning, då man söker problem genom att utforska programmet. Därefter utförs manuella tester tillsammans med automatiska tester, skrivna med hjälp av testramverket [Jest](https://jestjs.io/). Testningen kommer att ske löpande under projektets gång.
Testerna kommer att dokumenteras och sammanställas i tabeller och i en generell matrix med alla resultat.
Allt från säkerhet, prestanda och belastning kommer att testas. Dokumentationen utökas löpande.

# Vad testas
# Vad testas EJ
# Hur testas applikationen
### Utforskande testning (exploratory)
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





