# Ysocial
Grupp 5 - 1dv611 VT21

![Ysocial Logo](https://github.com/1dv611-vt21-g5/1dv611-project/blob/master/frontend/public/img/logo.png)


### Kund
![Sensative Logo](https://j6h3v6f2.rocketcdn.me/wp-content/uploads/2019/12/Sensative_logo.BRG_.svg)
Sensative AB

https://sensative.com/

Kontaktperson: Fredrik Westman, fredrik.westman@sensative.com

### Uppdragstagare

Filippa Jakobsson, fj222nq@student.lnu.se

Johannes Segerlund, js224em@student.lnu.se

Adam Karlsten, ak222ye@student.lnu.se

Lisa Veltman, lv222fz@student.lnu.se

## Bakgrund

Projektet genomförs som en del av kursen 1dv611 (Mjukvaruutvecklingsprojekt i grupp) vid Linnéuniversitetet. 
Företag får anmäla sig för att ge uppdrag till studenter som ska utveckla nya applikationer eller delar av applikationer. 

Sensative AB var intresserade av att utveckla en ny funktion till deras befintliga platform Yggio. Yggio är en plattform för IoT dit olika sensorer av olika slag kan kopplas, oavsett protocol och man kan få en överblick av sina IoT, deras status samt administrera dem. Plattformen har också ett API som man jobba mot. 
Den nya funktionen som Sensative AB önskade var att användarna av deras plattform på något sätt skulle kunna aktivera att data delades från någon sensor via sociala medier eller liknande, när något specifikt hände eller vid en viss tid.
Den kanal som var mest önskvärd var Zapier men de var öppna för förslag. I Zapier kan en användare dela datan till flera olika plattformar.
Vi är 4 studenter som har 10 veckor på oss (halvtid) att utveckla denna tjänst.


## Vision
Våran vision med arbetet är att hjälpa företaget Sensative att kunna koppla ihop sin plattform med andra plattformar, till exempel sociala medier.
Detta kommer att ske via Zappier som kommer att verka som en mellanhand till att integrera med olika andra plattformar, i zappier kan man som kund välja vad för slags data som ska delas. 

Företaget Sensative har en plattform Yggio som är till för internet of things prylar. Den data som man kan se via deras plattform skulle de vilja integrera med sociala medier och andra plattformar via deras API. Detta skulle göra det möjligt för deras kunder att publicera data som deras IoT tagit fram, på externa applikationer. Som exempel skulle vattentemperaturer i en bassäng eller inomhus temperaturer kunna delas via Twitter. 

De intressenter för arbetet är främst företag som vill visa relevant data för dess kunder men också för privatpersoner, som exempelvis via kommunens Twitter kan se vad för temperatur ett badhus har. Konkurrensen är måttlig i detta arbete, då det inte finns någon populär plattform som tillåter alla sina användare fritt visa data och hämta data från deras plattform. Ofta är kunder låsta med en viss IoT som passar en viss plattform, men på Sensative tillåts man använda sina egna teknologier och prylar för att pusha sin data till Yggio plattformen. Det är denna data som vi ska integrera med sociala medier så att användare kan dela sin data för att få bättre kommunikation med kunder och användare.

Baskrav:
1. Integrera Yggio´s plattforms API med Zappier´s API.
2. Med lätthet dela data från Yggio via Zappier i form av Zappar till andra plattformar, så som Twitter.
3. Med enkelhet kunna välja hur data från det olika sensorer ska presenteras, tex badtemperaturer som en graf.
4. Att via uppdaterad data från sensorerna automatiskt rendera den presenterade data som visas.
----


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
