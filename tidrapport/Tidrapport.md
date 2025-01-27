Denna fil är skriven med [MarkDown](https://www.markdownguide.org/basic-syntax/)

Uppdatera tidrapporten **senast** kl 16 varje måndag, enligt Leveranser och deadlines i Lisam.
Glöm inte att även uppdatera tidplanen.

# Tidrapport Grupp 13
Svara på följande frågor i tidrapporten varje vecka:
1. Vilka framsteg har gjorts sedan förra tidrapporten?
2. Finns det några problem?
3. Vad ska göras kommande vecka?


## Tidrapport t o m  Vecka 44 (Grupp 13) (rapporteras måndag v45)

1. Vilka framsteg har gjorts sedan förra tidrapporten?
Vi fick komponterna idag, och vi har börjat lite med kameramodul.

2. Finns det några problem?
Inga särskilta problem hittlis.

3. Vad ska göras kommande vecka?
Alla ska börja med sina moduler.

## Tidrapport för v45 (Grupp 13) (rapporteras måndag v46)

1. Vilka framsteg har gjorts sedan förra tidrapporten?
Styrmodul:Bilen kabn rulla
Kommunikationsmodule: Vi kopplat rpi så att vi ka använda det från extern dator, vi kan skicka ovh ta in data. Nu vi testar ta in data från AVR
Kameramodul: Vi kan ta bilder och bildbehandla de, vi kan bildbehandla fram en sträcka och idintifera destinationer. 

2. Finns det några problem?
Styrmodul: Bilen lyssnar inte på kommandon av någon anledning
Kommunikationsmodulen Inga problem.
Kameramodul: Just nu inga särskilta problem. 

3. Vad ska göras kommande vecka?
Styrmodul: Klara med styrning och påbörja jobba på algoritmer
Kommunikationsmodulen: Avklara Sensormodulkommunikation 
Kameramodul: Testa riktiga bilder, kunna hantera kurvor. 

## Tidrapport för v46 (Grupp 46) (rapporteras måndag v47)
**----------------------------------------** 
**1. Vilka framsteg har gjorts sedan förra tidrapporten?**

Kommunikationsmodul: Vi har gjort så att det finns en fungerande send och receive mellan RPi och AVR. Vi använder stringar istället för de definierade packet, för det är mycket snabbare.

Styrmodul: Vi har fått bilen att kunna styras, gasa och bromsa manuellt. Vi har även börjat programmera auto-styrningen men denna har inte gått att testa ännu. 


Kameramodul: Vi har gjort två threadar så att vi kan filma och editera frames samtidigt. Kameran känner igen destinationer och full linjer.

Sensormodul:Inte påbörjat än
**----------------------------------------** 

**----------------------------------------** 
**2. Finns det några problem?**

Kommunikationsmodul: Vi kan inte gå över 9600 BAUD, vi kommer fråga handledare om detta.

Styrmodul: Just nu inga problem.

Kameramodul: Inget problem än.

Sensormodul: -
**----------------------------------------** 

**----------------------------------------** 
**3. Vad ska göras kommande vecka?**

Kommunikationsmodul: Vi ska ha kopplat klart ihop kommunikationen mellan Kommunikationsmodulen styrmodulen och kameramodulen och ska även börja med att fixa multitrådning mellan kommunikation- och kamera-modulen.Vi påbörja med att fixa kart logiken.

Styrmodul: Vi ska testa styr modulen med kommunikationsmodulen och kameramodulen.

Kameramodul: Vi vill testa den med styrmodulen och kommunikationsmodulen.

Sensormodul: Vi ska ha börjat med sensorn till nästa vecka, ultraljudssensorer ska konfigerras och testas. 

**----------------------------------------** 

## Tidrapport för v47 (Grupp 13) (rapporteras måndag v48)


**1. Vilka framsteg har gjorts sedan förra tidrapporten?**

Kommunikationsmodul: Det går att kommunicera perfekt med alla moduler. 

Styrmodul: Hela styrmodulen verkar var fungerande, det går o ta in data.

Kameramodul:  -

Sensormodul: Vi har gjort klart halleffektssensor, och ultraljudssensorer. 


**2. Finns det några problem?**

Kommunikationsmodul: Inga särskilta problem, vi behöver bara testa. 

Styrmodul: Inga särskilta problem, vi behöver bara testa. 

Kameramodul: -

Sensormodul: Inga särskilta problem, vi behöver bara testa. 


**3. Vad ska göras kommande vecka?**

Kommunikationsmodul: Karta och kortastväg algoritm.

Styrmodul: Ta in och hantera data. 

Kameramodul: Testa.

Sensormodul: Vi ska testa funktionalitet.  



**Utökad rapport**

**1. Vilken funktionalitet har roboten idag?**

Den kan i princip, köra fram och vänster och höger, den kan läsa av vägen och idintifera hinder och destinationer. Den kan bromsa.

**2. Vilken funktionalitet återstår? Beskriv eventuella tekniska problem.**

Hitta kortaste vägen.

**3. Hur mycket tid har ni kvar av budgeterade timmar?**

230 timmar återstår.

**4. Hur många timmar har respektive projektmedlem kvar att leverera (för att nå målet på 160 timmar)?
      Hur ska dessa timmar fördelas för respektive projektmedlem över kvarvarande veckor?
      Redovisa i en tabell i hur många timmar detta blir per person och vecka.
      Redovisa också vilka aktiviteter som respektive person ska arbeta med.**

| Albaraa | Mohannad |
| ------- | -------- |
| 111.79  |  107.24  |  AVSLUTADE TIMMAR 
| 156,79  |  152,24  |  FÖRVANTADE TIMMAR: => Avslutade timmar + skriva dokument (27.5) + testning av hela systemet (7,5) + göra banan (10)
.
| Felix   |  Edvin |
| ------- | ------ |
| 54.79   | 54.79  | AVSLUTADE TIMMAR
| 149,79  | 149,79 |  FÖRVANTADE TIMMAR:  => Avslutade timmar + skriva dokument (27.5) + testning av hela systemet (7,5) + Göra GUI (60) 

| Khaled  |  Sana  |
| ------- | ------ |
| 83.59   |  74.59 | AVSLUTADE TIMMAR
| 158,59  | 149,59 | FÖRVANTADE TIMMAR: Avslutade timmar + skriva dokument (27.5) + testning av hela systemet (7,5) + Kortaseväg algoritim (40) 

Vi ska ge GUI till Felix och Edvin, samt kortastväg och karta till Khaled och Sana, så att båda ska komma nära målet 160 timmar. Det blir inte exakt 160 timmar för varje en, det blir lite mindre, men tanken är att det ska vara 160 +- 40 timmar per person. Det mesta är klar tycker vi, Det är testning som återstår. 

**5. Är arbetsbelastningen jämn i gruppen?
      Om inte, ange orsak och vilken åtgärd ni vidtar för att jämna ut belastningen.
      Beskriv eventuella samarbetsproblem.**

Ja, vi har nu gjort en ny delning av arbetsbelastningen och arbetsuppgifter så att det ska bli jämnt. Vi gav GUI till Felic och edvin så att 


## Tidrapport för v48 (Grupp 13) (rapporteras måndag v49)

**1. Vilka framsteg har gjorts sedan förra tidrapporten?**

Kommunikationsmodul: Påbörjat jobba med banan och vi har en bra start tanke, kommunikation med alla moduler fungerar 100% den här gången.

Styrmodul: Förhoppningsvis klara med automat och manual körning. 

Kameramodul:  -

Sensormodul: Vi har förbättrat koden för ultraljudssensor.  

GUI: Vi har påbörjat med GUI. 

**2. Finns det några problem?**

Kommunikationsmodul:Förhoppningsvis ingengting just nu.

Styrmodul: Inga särskilta problem, vi behöver bara testa. 

Kameramodul: -

Sensormodul: Inget

GUI: Vi ska börja med att ta in bilderna och värdena från andra moduler

**3. Vad ska göras kommande vecka?**

Kommunikationsmodul: Fixa kommunikation med GUI, och ha en fungerande karta. 

Styrmodul: testning

Kameramodul: testning.

Sensormodul: testning.

GUI: 90 % ska vara klart.


## Tidrapport för v49 (Grupp xx) (rapporteras måndag v50)

1. Vilka framsteg har gjorts sedan förra tidrapporten?
Bilen kan hundra procent identifiera hastigheten, bilen kan köra själv, kameran funkar 90%. Guin är klar. vi har en fungerande karta som kan identifiera kortaste väg. vi har gjort koden finare, och fått kommunikationen med GUIn att fungera.

2. Finns det några problem?

Lite problem med att identifiera full linjen i slutet av varje kurva. 
vi har haft mycket problem med kabler i bilen. Vi slöste mycket tid på felsöka koden TROTS att problemet var egentligen från hårdvaran. 


3. Vad ska göras kommande vecka?
Förhoppningsvis om ingen KABEL ÄR TRASIG så ska vi redovisa och presentera.


## Tidrapport för v50 (Grupp xx) (rapporteras måndag v51)

1. Vilka framsteg har gjorts sedan förra tidrapporten? Vi har fungerande kablar. Bytt färg från svart till gul av full linje och destination. 

2. Finns det några problem? Halleffektssensor ger inte noggrann mätning på distance. 

3. Vad ska göras kommande vecka? Ingen nästa vecka.

