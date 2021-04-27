# Testning

Det första testarna kommer att göra är en kravspecifikation om vilka områden som måste testas och godkännas först. 
Testarna kommer att utföra en utforskande testning till en början, då söker man problem genom att utforska programmet.
Sedan kommer manuella tester utföras tillsammans med automatiska tester skrivna med hjälp av testverktyget Jest alternativt mocka. 
Det kommer att ske tester löpande genom projektets gång och då kommer även fler verktyg att användas. 
Dessa tester kommer vi att skriva upp i Test Cases för att senare dokumentera resultaten i en tabell och en matrix.
Vi kommer testa allt ifrån säkerhet, prestanda till belastning med mer. Dokumentation om detta kommer uppdateras med tiden.

## Postman
En postman kollektion finns tillgänglig i [/backend/test](https://github.com/1dv611-vt21-g5/1dv611-project/tree/master/backend/test) för att testa delar APIt.

## Unit tests
Test-data finns tillgänglig i [/backend/test](https://github.com/1dv611-vt21-g5/1dv611-project/tree/master/backend/test).
TODO: specificera mera

### Guide för att köra automatiska testerna
TODO

### Exempel Test Cases

TC 1.1 
Scenario: Starta lokal server

Test steg:
* Öppna programmet i din IDE
* Kör kommandot i din terminal "npm start"

Förväntat resultat:
* Du är uppkopplad till localhost:3000
*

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