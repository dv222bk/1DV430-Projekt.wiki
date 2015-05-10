** Iterationsplan v20
*** Analys av föregående iteration
Den här veckan har fokus mest legat på att koppa ikapp med föregående iterationer. Jag har letat reda på en del information om hur ASP.NET kan identifiera en användare och implementerat det i applikationen. Således kan man nu skapa en användare och logga in i applikationen. Man kan även skapa en karaktär (fungerar dock inte felfritt än). Har stött på lite problem som försenat arbetet men jag är hoppfull om att det går ganska lätt att fixa. Felen har att göra med triggers i databasen och även att behålla och läsa selected-index i en dropdown-meny på webbplatsen under asynkrona anrop.

Relativt lite tid las på arbete denna veckan jämfört med föregående veckor. En del har hamnat i vägen för arbetet den här veckan, bland annat parallellkursen. Det börjar bli rätt kärvt med tid och om jag inte lägger på ett kål nu så blir jag tvungen att stryka vissa funktioner på webbplatsen, något jag absolut inte vill.

*** Tidsrapport
[[tidsrapport-iteration-5][Tidsrapport för iteration 5]]

*** Mål
Syftet med den här iterationen är att bli klar med webbplats grunden. Med grunden tänker jag mig karaktärs skapande och stridande. På grund av att jag ligger så långt efter så måste jag, efter att jag blivit klar med resten, även göra en kritisk granskning av mitt resterande arbete för att se om jag verkligen hinner med allt eller om någonting måste strykas. Det är inte mycket kvar nu och om jag ska hinna skapa en CSS för applikationen kan det behöva bli fokus för resterande iterationer. 

|Krav                            |Uppgift                                |Status     |Skattad tid|Verklig tid|
|--------------------------------|---------------------------------------|-----------|-----------|-----------|
|1 - Systemtest & Testrapport    |Systemtest och testrapport skrivs      |Ej påbörjad|5          |           |
|1 - Finslipning dokumentation   |Dokumentationen finslipas              |Ej påbörjad|1          |           |
|2 - Skapa karaktär-funktion     |Man skall kunna skapa en karaktär      |Påbörjad   |2          |           |
|2 - Ta bort karaktär-funktion   |Man skall kunna radera en karaktär     |Påbörjad   |2          |           |
|3 - Enhetstesta stridssystemet  |Enhetstesta stridssystemet och fixa fel|Ej påbörjad|5          |           |
|3 - Implementera stridssystemet |Implementationen av stridssys.         |Ej påbörjad|6          |           |
|6 - Auto uppdatera karaktär     |Karaktärers LP/SP ska uppdateras auto. |Ej påbörjad|2          |           |
|6 - Kritisk granskning av tid   |Planera om arbetet efter rest. tid     |Ej påbörjad|2          |           |
|                                |                                       |Summa      |           |           |
|                                |                |Tid sedan föregående iteration    |           |73.0       |
|                                |                        |Tid totalt i projektet    |           |           |