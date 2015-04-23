## Bakgrund och problembeskrivning
Projektet avser skapa ett slags community på webben där användare kan skapa och utveckla karaktärer som de sedan kan slåss med. Det skall finnas icke-användar karaktärer som det går att slåss med. Kommunikationen mellan användarna sköts genom en global chat. Dom bästa karaktärerna skrivs ut på en leaderboard under diverse rubriker så som "Högst level", "Starkast" och liknande. Strider är textbaserade (ingen grafik) och sköts automatiskt. Den som vinner beror dels på tur och dels på karaktärerns egenskaper. Webbplatsen skall även tillgodose en slags marknadsplats där karaktärerna kan köpa utrustning som de kan använda i strid, "pengar" (guld) till dessa skall fås genom att vinna strider.

Spelet/Communityt vänder sig till användare som gillar fantasy, rollspel och spel i allmänhet, gissningsvis män/kvinnor i åldrarna 13-25. Det utesluter dock inte personer i andra åldrar.

I framtiden, utanför projektets ramar, kan det tänka sig att fler funktioner för webbplatsen läggs till. Projektet avser endast skapa ett fungerande grund-community. Det är därför viktigt att webbplatsen byggs på ett sådant sätt att detta är möjligt.

Spelets namn skall vara "Bellator Tabernae" som betyder 'slagsmåls taverna' på latin. 

## Marknad
### Liknande applikationer
**Arenan.com** - Skapades år 2001 och hade på sin höjd över 20000 aktiva medlemmar. Då sådana här typer av communities var nya vid den här tiden spred sig ryktet om Arenan från mun till mun. Arenan är fortfarande en aktiv tjänst idag men med mycket mindre medlemmar (i skrivandets stund är 250 personer inloggade). Vad är då anledningen till att Arenan har tappat så många medlemmar, förutom tidsaspekten?

Arenan var från början en helt gratis tjänst. Nu för tiden så är spelet i stort sätt ospelbart om inte användaren köper ett medlemskap. Det är alltså en F2P modell som skär bort en stor del funktionalliteten av spelet om användaren inte betalat. Kanske är det rätt självklart, men när arenan bytte till den här modellen så försvann en stor del av användargruppen. En annan anledning till minskad användning är att stora communities, som Facebook, lockar fler folk och har flera olika spel.

Arenans starka sida ligger just i spelidén och i implementationen. Många funktioner är väldigt bra och fungerar perfekt. Det negativa är ju som sagt att många är låsta bakom en betalvägg. Funktioner så som klaner

Vad ska jag då tänka på när jag skapar ett ganska liknande spel som Arenan (fast mindre, inom projektet), för att undvika problemet med en liten användarbas? För det första så ska spelet (från början) vara helt gratis. Bara detta kommer locka en del användare att spela spelet. Om jag i fortsättningen kommer ta betalt för spelet så kommer spelet använda sig av en bättre F2P modell än Arenan, till exempel genom att bara ta betalt för extra funktionallitet som inte är nödvändigt för att spela spelet. Jag ska även, med tiden, lägga till fler möjligheter att använda webbplatsen som en riktig community (profilsidor för användare, forum och fler sätt för användare att intregera med varandra). I detta projektet avser jag dock bara skapa en grund och i grunden finns bara en chat planerad. Det är dock viktigt att det finns möjlighet att bygga vidare i dessa riktningar senare.

**Setrak.se** - Ännu ett spel där användaren skapar en karaktär och ger sig ut på äventyr. Till skillnad från Arenan så använder sig Setrak av en karta där karaktären rör sig runt, gör uppdrag och besöker andra städer. Även stridssytemet skiljer sig lite men själva speliden är i stort sätt den samma. Setrak lider av, precis som Arenan, av minskat användarantal på senare år. Till skillnad från Arenan så är det inte för att man måste betala för att använda Setrak. Om jag fick gissa, så beror det låga antalet spelare på att Setrak ibland inte är spelbart under längre perioder (på grund av ett en "spel-säsong" tagit slut) och att informationen på webbplatsen är bristfällig. Setrak verkar inte heller ha så stort rykte som Arenan har, vilket så klart även det resulterar i mindre spelare.

Setraks starka sidor ligger i speldjupet. Det finns otroligt många hemligheter som du kanske inte direkt känner till och som är roliga att hitta och använda sig av.

I mitt projekt har jag inte tänkt använda mig av en karta som karaktären går runt på. Den lilla tid jag spelade Setrak så upplevde jag att spelet från tid till tid kunde upplevas som förvirrande för en nybörjare. Jag vill undvika det så långt som möjligt och istället skapa ett så enkelt men engagerande och roligt spel som möjligt som fler kan spela. Om man ska göra jämförelser till spel som också tänker på liknande sett så skulle man kunna jämföra "Magic the Gathering" och "Hearthstone", två kortspel. Hearthstone anses av många vara en enklare version av Magic the Gathering men fick snabbt en väldigt stor spelarbas. Genom att fokusera på funktioner och idéer som är lättare för någon att bara sätta sig ner och använda, utan att ta bort speldjupet och känslan av att man blir bättre, så kan man skapa ett spel som vänder sig till fler.

### Baskrav
* Webbplatsen skall ha en framsida med information om webbplatsen.
* Webbplatsen skall visa en leaderboard med de bästa karaktärerna i olika kategorier.
* Webbplatsen skall vara responsivt designad och därmed även fungera för mobilanvändare.
* En användare skall kunna logga in på sidan med en unik användare.

**Följande gäller enbart när användaren är inloggad:**
* En användare skall kunna skapa en karaktär.
* En användare kan bara ha en karaktär åt gången.
* En användare skall kunna ta bort sin karaktär.
* En användare skall kunna utmana förprogrammerade monster till strid och vinna guld.
* En användare skall kunna köpa, sälja och använda utrsutning (vapen, rustning och etc).
* En användare skall kunna kommunicera med andra användare genom en chat.
* Om en karaktär tar tillräckligt mycket skada skall denna dö och raderas.
* En användare skall kunna se en lista med dennes föredetta karaktärer.
* Ett system som motverkar "den som klickar mest vinner" problemet skall finnas (Limitera hur mycket användaren kan spela på en gång).

**Övriga krav:**
* Stridssystemet skall skrivas i C# och enhetstestas.

### Extra krav
I mån av tid så kan följande funktionalitet implementeras. Dessa krav är inte nödvändiga utan kommer enbart att genomföras om det visar sig att det finns tid över till dom.
* En användare skall kunna utmana en annan användares karaktär.
* En användare skall kunna skicka privata meddelanden till andra användare.

## Tekniker
Projektet kommer använda sig av HTML5, ASP.NET Webforms och C# för organisation och logik för webbsidorna. MS SQL kommer att användas som databas. Javascript och CSS kommer att användas för webbplatsens grafiska delar och presentation. I övrigt kommer enhetstest för C# att tillämpas där det är relevant (i stridssystemet till exempel) samt att AJAX i någon form antagligen kommer tillämpas för kommunikationen mellan användare. Det är inte helt omöjligt att JQuery eller liknande ramverk kommer användas för javascript.