Det som skall testas i applikationen är stridssystemet. Nedan följer en beskrivning av hur stridssystemet skall fungera. Testerna görs med C# Unit testing.

**Inför strid -** Ett obegränsat antal kombattanter skall kunna strida mot varandra i ett obegränsat antal lag. Kombattanter i samma lag kan inte attackera varandra.

**Strid: Runda -** En strid består av flera rundor. Under varje runda så får var och en av kombattanterna slåss mot varandra. Turordningen bestäms genom att varje kombattant tilldelas ett nummer mellan 0 till och med kombattantens snabbhet. Högre nummer ger högre turordning. Kombattanten får en extra attack per runda för varje gång dess snabbhet kan delas med 30, dock alltid minst en gång. Det betyder att när kombattanten har 60 eller mer i snabbhet så kan den slåss två gånger per runda.

**Strid: Attack -** När turordning har bestämts så anfaller den första kombattanten (anfallaren) en slumpvis vald annan kombattant (försvararen) från ett annat lag än dess eget. Först bestäms slumpvis ifall attacken är hård eller lätt. En hård attack undviks av försvararen och en lätt attack blockeras. Anfallaren använder alltid sin snabbhet + träffsäkerhet vid attack och försvararen använder alltid snabbhet + undvika när den undviker och träffsäkerhet + undvika när den blockerar. Både anfallaren och och försvararen tilldelas nummer mellan hälften av det minsta av sina två värden och summan av de båda värdena. Om den högre summan är mer än 1.5 gånger så stor som den lägre summan räknas den högre summan enbart som om den vore 1.5 gånger så stor.

Om siffran anfallaren får är högre än försvararen träffar attacken. Om siffran anfallaren får är lägre undviker/blockerar försvararen attacken. Om siffran anfallaren får är hälften så stor som försvararens siffra eller mindre så missar attacken.

Därefter, om attacken träffar försvararen, så tilldelas försvararen skada. Skadan beräknas på samma sätt som för att se om attacken träffas, fast med vapenskada och styrka där den minsta delas med 2. Skadan minskas med samma uträkning fast med försvarens rustningsvärde och styrka, där den minsta istället delas med 4. Om skada tilldelas kan skadan inte vara mindre än 1.

**Strid: Motattack -** Om attacken undviks/blockeras får anfallaren en ny chans att attackera, en så kallad "motattack". Anfallaren får då ett nytt nummer med hjälp av träffsäkerhet + undvika. Försvararen använder då sin snabbhet + undvika för att undvika den här attacken. En siffra för både anfallaren och försvararen tilldelas precis som vid en vanlig attack. Om den första attacken missar sitt mål så får istället försvararen en chans att göra en motattack mot anfallaren. Både försvararen och anfallaren använder då in träffsäkerhet + undvika. En motattack gör hälften av skadan en vanlig attack skulle gjort. En motattack kan enbart missa eller träffa. Om motattacken missar så nämns den inte i stridsloggen.

**Strid: Efter attack-** Efter att anfallarens attack är slutförd så förlorar alla som var inblandade i striden 1 uthållighetspoäng. Därefter så görs en koll ifall någon i attacken ger upp striden. 

En kombattant ger upp striden ifall:

1. Kombattanten får slut på uthållighetspoäng

2. Kombattanten har mindre än angivet procentuell del av maxlivspoäng kvar

3. Kombattanten dör (får slut på livspoäng)

Därefter är attacken slut och nästa kombattant i listan gör sin attack på samma sätt. Rundan tar slut efter att alla kombattanter i listan har attackerat minst en gång eller gett upp striden. Därefter börjar nästa runda. Striden avslutas när det bara finns kombattanter kvar i ett lag.

**Efter strid -** När striden är slut så får alla kombattanter i det vinnande laget dela på vinstpotten. Vinstpotten består av guldmynt och delas lika mellan alla överlevande kombattanter i lager. Guldmängden räknas ut genom formeln:

X = Förlorarens level

Z = Slumptal mellan 1-10

3+(X*Z)

Alla karaktärer som överlevde striden i det vinnande laget får dessutom erfarenhetspoäng, oavsett om karaktären gav upp striden och när detta hände. Erfarenheten beräknas genom formeln:

X = Förlorarens level

Y = Vinnarens level

((20+X*X*X)/2)*(X/Y)

För att undvika att systemet utnyttjas kommer en gräns på att man enbart kan erfarenhet för att få en level per strid sättas in.

**Övrigt -** Under hela striden skall en stridslogg skrivas. Stridsloggen skall på ett beskrivande sett beskriva vad som sker i striden. Information om vem som skadades i en attack och hur mycket sparas separat.

Ett inlägg i stridsloggen som beskriver en attack med motattack skulle till exempel kunna vara: "Kalle svingar sitt svärd i en vid båge mot Svens riktning men Sven lyckas undvika attacken. Kalle var dock beredd på det och försöker attackera Sven igen, och lyckas! Sven skadas hårt". 

För att räkna ut en karaktärs level används formeln:

X = Nuvarande level

(X*25)+(X*25)*1.1

Exempel: Om du är level 1 så behöver du 52.5 (52)xp för att uppnå level 2. Från level 2 behöver du 105xp totalt för att uppnå level 3. XP sparas mellan nivåerna.

Om en motattack misslyckas skrivs den inte med i stridsloggen alls. 