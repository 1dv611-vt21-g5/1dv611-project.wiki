# Testning
För att komma igång med testning, sammanställs en kravspecifikation där det specificeras vilka områden som behöver testas och godkännas först.
Testarna kommer inledningsvis att göra en utforskande testning, då man söker problem genom att utforska programmet. Därefter utförs manuella tester tillsammans med automatiska tester, skrivna med hjälp av testramverket [Jest](https://jestjs.io/). Tester kommer att ske löpande under projektets gång.
Testerna kommer att dokumenteras med test cases för att senare sammanställa resultaten i tabeller och i en matrix.
Allt från säkerhet, prestanda och belastning kommer att testas. Dokumentationen utökas löpande.

## Buggar
De buggar som upptäcks genom testningen, läggs till som uppgifter att lösa i backlog. Där prioriteras de sen utefter vad som anses vara viktigast att lösa först.

## Postman
En [Postman](https://www.postman.com/)-kollektion finns tillgänglig i [/backend/test](https://github.com/1dv611-vt21-g5/1dv611-project/tree/master/backend/test) för att testa delar av API:et.

## Automatiska enhetstester
Test-data finns tillgänglig i [/backend/test](https://github.com/1dv611-vt21-g5/1dv611-project/tree/master/backend/test).

// TODO: specificera mera

### Guide för att köra automatiska testerna
// TODO

## Manuella test cases
[Test cases](https://docs.google.com/document/d/1Sj7wGXmEPzfLWcVRAHK9yTHsFLTwCTUrTu0QWLPHYBc/edit?usp=sharing)

### Exempel Test Cases

TC 1.1 
Scenario: Starta lokal server

Test steg:
* Öppna applikationen i din IDE.
* Skriv kommandot `cd 1dv611-project/backend` i terminalen.
* Skriv kommandot `npm start` i terminalen.

Förväntat resultat:
* Servern startar på localhost:9999.

## Exempel tabell

| TestCase/Tests    | Unit test  | Manuella test | Resultat  |
| ------------- |:-------------:| -----:|:-----:|
|  1.1/Starta server  |  X  |   | OK |
|  1.2/ Hämta Api  |    | X  | OK |
|   1.3/Skicka data |  X  |   | !OK |



## Exempel matrix

| Krav ID  | Krav testade  | Krav 1 | Krav 2  |
| ------------- |:-------------:| -----:|:-----:|
|  Test Cases  |  3  | 2  | 1  |
|  1.1 | 1  | x |  |
|  1.2 | 1 | x |  |
|  1.3 | 1  |   | x |