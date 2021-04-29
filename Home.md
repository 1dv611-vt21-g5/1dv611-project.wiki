# Projekt Ysocial

![Ysocial Logo](https://github.com/1dv611-vt21-g5/1dv611-project/blob/master/frontend/public/img/logo.png)


### Kund
![Sensative Logo](https://j6h3v6f2.rocketcdn.me/wp-content/uploads/2019/12/Sensative_logo.BRG_.svg)
[Sensative AB](https://sensative.com/)

**Kontaktperson:** 

Fredrik Westman, fredrik.westman@sensative.com

### Uppdragstagare

Filippa Jakobsson, fj222nq@student.lnu.se

Johannes Segerlund, js224em@student.lnu.se

Adam Karlsten, ak222ye@student.lnu.se

Lisa Veltman, lv222fz@student.lnu.se

## Bakgrund
Detta projekt är en del av kursen 1dv611: Mjukvaruutvecklingsprojekt i grupp, vid Linnéuniversitetet VT21. Vår kund, [Sensative AB](https://sensative.com/) arbetar med IoT-teknologi och har även en plattform vid namn [Yggio](https://sensative.com/yggio/yggio-overview/), som agerar som ett integrationslager mellan olika typer av tjänster och de uppkopplade sensorerna. Vårt uppdrag handlar om att utveckla en ny funktion till Yggio, där användare ska kunna välja data från olika sensorer och sedan dela denna data via sociala medier, förslagsvis Twitter.
För att skapa integrationen mellan Yggio och sociala medier, ansågs det från företagets sida att plattformen [Zapier](https://zapier.com/) gärna kunde användas. Zapier möjliggör nämligen att på ett enkelt sätt kunna skapa ytterligare integrationer till andra sociala medier och på så vis blir det enkelt att utöka funktionaliteten i det arbete vi utför.

## Vision
Våran vision med arbetet är att hjälpa företaget Sensative att kunna koppla ihop sin plattform med andra plattformar, till exempel sociala medier.
Detta kommer att ske via Zappier som kommer att verka som en mellanhand till att integrera med olika andra plattformar, i zappier kan man som kund välja vad för slags data som ska delas. 

Företaget Sensative har en plattform Yggio som är till för internet of things prylar. Den data som man kan se via deras plattform skulle de vilja integrera med sociala medier och andra plattformar via deras API. Detta skulle göra det möjligt för deras kunder att publicera data som deras IoT tagit fram, på externa applikationer. Som exempel skulle vattentemperaturer i en bassäng eller inomhus temperaturer kunna delas via Twitter. 

De intressenter för arbetet är främst företag som vill visa relevant data för dess kunder men också för privatpersoner, som exempelvis via kommunens Twitter kan se vad för temperatur ett badhus har. Konkurrensen är måttlig i detta arbete, då det inte finns någon populär plattform som tillåter alla sina användare fritt visa data och hämta data från deras plattform. Ofta är kunder låsta med en viss IoT som passar en viss plattform, men på Sensative tillåts man använda sina egna teknologier och prylar för att pusha sin data till Yggio plattformen. Det är denna data som vi ska integrera med sociala medier så att användare kan dela sin data för att få bättre kommunikation med kunder och användare.

Baskrav:

1. YSocial ska kunna autentisera en Yggio-användare och ta del av dess sensordata via Yggio’s API.
2. På YSocials plattform ska en användare kunna välja vilka sensorer man vill integrera med Zapier vilket innebär att YSocial får en uppdatering av Yggio om sensor-datan uppdateras.
3. På Zapier ska användarna kunna välja vilken data som ska delas, när den ska delas och hur. Exempelvis dela badtemperatur en viss tid varje dag till Twitter.
4. När uppdaterad sensor-data kommer till YSocial från Yggio så delas den, via Zapier, till alla användarens valda plattformar eller applikationer (punkt 3).

## Länkar

[Projektplan](https://github.com/1dv611-vt21-g5/1dv611-project/wiki/Projektplan)

[Time Log](https://github.com/1dv611-vt21-g5/1dv611-project/wiki/Tidsrapport)

[Tidsplan](https://docs.google.com/spreadsheets/d/1AQXtHW4mvW6z73T20wnRPK9zvk6GGy0q9LLhydP6Jk0/edit?usp=sharing)

[Risklista](https://github.com/1dv611-vt21-g5/1dv611-project/wiki/Risklista)

[Teknisk Dokumentation](https://github.com/1dv611-vt21-g5/1dv611-project/wiki/Teknisk-Dokumentation)

[Testspecifikation](https://github.com/1dv611-vt21-g5/1dv611-project/wiki/Testspecifikation)

[Projektstruktur](https://github.com/1dv611-vt21-g5/1dv611-project/wiki/Projektstruktur)
