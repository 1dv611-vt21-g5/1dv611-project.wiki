
## Förtydligande:

**Referenser** = vilket baskrav hjälper detta krav till att uppfylla, vem har skrivit, vem är källan

**Intressenter** består av:
* **Utvecklarteamet** = Studenter som ska utveckla applikationen
* **Kunden** = Sensative AB som beställt applikationen
* **Användare** = Slutanvändare av applikationen
* **Handledare** = Handledare och examinator av projekt

**Kurskrav** = Obligatoriska krav för att uppnå målen i kursen 1dv611

# Begränsningar
Den främsta begränsningen i projektet är tiden eftersom vi har relativt fria händer när det kommer till teknik men Sensative har önskemål om att integrera Zapier och har vissa begränsningar i sitt API. 

# Projektkrav
Finns det några krav på projektmodell, struktur eller dokumentation?

| ID | Namn | Beskrivning | Typ | Beroenden | Referenser | Testfall | Status |
| ----| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| p1 | Javascript, node, express, react | Som utvecklare ska man arbeta med javascript, node och ramverket express backend. Javascipt och React ska användas på client-sidan.  | Projektkrav |  - | Vilket baskrav? Av: Utvecklarteamet | - | Påbörjad |
| p2 | Databas | MongoDB atlas ska användas som databas | Projektkrav | - | Av: Utvecklarteamet | - | Ej påbörjad |
| p3 | Driftsättning | Applikationen ska driftsättas på Heroku (server) och Netlify (client) | Projektkrav | - | Av: Utvecklarteamet | - | Ej påbörjad |
| p4 | Vision | En komplett vision som uppfyller kraven för en bra vision ska finnas tillgänglig för alla intressenter. | Projektkrav | - | Av: Kurskrav | - | Ej påbörjad |
| p5 | Risklista | En risklista över risker med strategier för att minska riskerna ska finnas. | Projektkrav | - | Av: Kurskrav | - | Påbörjad |
| p6 | Testplan | Det ska finnas en testplan som specificerar alla tester och resultat. | Projektkrav | - | Av: Kurskrav | - | Ej påbörjad |
| p7 | Testspecifikation | Det ska finnas en testplan som motiverar val a testningstekniker, specificerar alla tester och resultat. | Projektkrav, kvalitetskrav | - | Av: Kurskrav | - | Ej påbörjad |
| p8 | Projektplan | Det ska finnas en projektplan som uppfyller kursens krav för testplan. | Projektkrav | - | Av: Kurskrav | - | Påbörjad |
| p9 | Zapier | Yggios användare ska kunna dela sin data med Zapier | Projektkrav | - | Av: Kund | - | Ej Påbörjad |
| p10 | Kravspecifikation | En kravspecifikation ska finnas tillgänglig med krav, id och beskrivningar | Projektkrav | - | Av: Kurskrav | - | Påbörjad |
| p11 | Dokumentation | Dokumentationen ska finnas tillgänglig för alla intressenter under hela projektets gång | Projektkrav | - | Av: Kurskrav | - | Påbörjad |

...


# Kvalitetskrav
vilka krav på t.ex. prestanda, användarvänlighet och säkerhet finns det?

| ID | Namn | Beskrivning | Typ | Beroenden | Referenser | Testfall | Status |
| ----| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| k1 | Säkerhet, SSL | Appen ska vara säker och ha SSL certifikat. Helmet ska användas i express. Ska gå igenom säkerhetsrelaterade tester | Kvalitetskrav |  -  | Av: Utvecklarteamet, kund | - | Ej påbörjad |
| k2 | Tillgänglighet |Som gäst ska appen ska vara lätt att navigera och tillgänglig i så stor utsträckning som möjligt. Ska klara testerna | Kvalitetskrav |  -  | Av: Utvecklarteamet, kund, användare | - | Ej påbörjad |
| k3 | Hastighet | Som gäst ska appen upplevas snabb. Bevisas genom testning, se testspecifikation. Max laddningstid: 1,5 sekunder | Kvalitetskrav |  -  | Av: Utvecklarteamet, kund, användare | - | Ej påbörjad |
| k4 | Responsive, mobile friendly | Appen ska fungera både i mobil och desktop. Se testspecifikation för testning. | Kvalitetskrav |  -  | Av: Utvecklarteamet, användare | - | Ej påbörjad |
| k5 | Testning | Appens alla funktionella krav ska testas och tester ska köras felfritt. | Kvalitetskrav |  -  | Av: Utvecklarteamet, kund | - | Ej påbörjad |
...


# Funktionella krav
vilka funktioner skall systemet ha? Ofta i form av användningsfall.

| ID | Namn | Beskrivning | Typ | Beroenden | Referenser | Testfall | Status |
| ----| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| f1 | Lista sensorer | Användaren ska kunna lista vilka sensorer de kan använda i appen. | Funktionellt krav | - | Av: Kund, utvecklarteam | | Ej påbörjad |
| f2 | Skapa en "delnings-inställning" | Användaren ska kunna välja vilken data som ska delas med Zappier och hur ofta. | Funktionellt krav | - | Av: Kund, utvecklarteam | - | Ej påbörjad |
| f3 | Logga in Oauth |  Användaren ska logga in på Yggio och genom Oauth. | Funktionellt krav  | - | Av: Kund, utvecklarteam | - | Ej påbörjad |
| f31 | Logga in med API-key |  Användaren ska logga in på Zapier och genom att ange API-key. | Funktionellt krav  | - | Av: Kund, utvecklarteam | - | Ej påbörjad |
| f4 | Lista delnings-inställningar | Användaren ska kunna lista sina "delnings-inställningar" | Funktionellt krav  | f1, f2, f3 | Av: Kund, utvecklarteam | - | Ej påbörjad |
| f5 | Avsluta en "delnings-inställning" | Användaren ska kunna ta bort en "delnings-inställning". | Funktionellt krav | f4 | Av: Kund, utvecklarteam | - | Ej påbörjad  |
| f6 | Logga ut | Användaren ska kunna logga ut (yggio token revoke?) | Funktionellt krav  | f3 |  Av: Kund, utvecklarteam | - | Ej påbörjad |
| f7 | Information | Användaren ska kunna läsa om projektet och applikationen på applikationens web | Funktionellt krav |  | Av: Utvecklarteam | | Ej påbörjad |
| f8 | Ändra en en "delnings-inställning"| Ska användaren kunna ändra en "delnings-inställning"? Eller bara ta bort och lägga till? | Funktionellt krav  | f4 | Av: Utvecklarteam  | - | Ej påbörjad |
| f9 | Koppla Zapier med YSocial| Användaren ska kunna välja YSocial som "trigger" på Zapiers plattform för att ställa in zaps. | Funktionellt krav  | f2, f3, f31 | Av: Utvecklarteam  | - | Ej påbörjad |

...