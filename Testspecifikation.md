### Testning

Det första testarna kommer att göra är en krav specifikation om vilka områden som måste testas och godkännas först. 
Testarna kommer att utföra en utforskande testning till en början, då söker man problem genom att utforska programmet.
Sedan kommer manuella tester utföras tillsammans med automatiska tester gjorda i Jest alternativt mocka . 
Dessa tester kommer vi att skriva upp i Test Cases för att senare dokumentera resultaten i en tabell och en matrix.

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
