Datum: 2015-05-29
## Abstrakt
Denna rapport är en slutredovisning av mjukvaruutvecklingsprojektet "Bellator Tabernae". Med hjälp av bland annat ASP.NET Webforms, C# och MSSQL har jag utvecklat en grund till ett textbaserat webbläsarspel, för både desktop och mobilanvändare, under nio veckors tid. I rapporten beskriver jag mina positiva samt negativa erfarenheter av projektet.

## Bakgrund
### Syfte
Syftet med projketet var att under nio veckor utveckla en mjukvaruapplikation. Jag valde att utveckla ett textbaserat webbläsarspel.

### Arbetssätt
Projektet har arbetats med iterativt under SCRUM modellen, med en ny iteration varje vecka.

### Teknik
Följande teknik har använts i projektet:
* HTML/CSS ([Responsive Nav](http://responsive-nav.com/) för menyn)
* ASP.NET Webforms
* C#
* Javascript ([jQuery](https://jquery.com/))
* MSSQL

### Resultat
Spelet går ut på att skapa en karaktär och med hjälp av utrustning strida mot fiender. Målet för karaktären är, i grunden, att hamna i toppen av topplistan, som rankar karaktärer efter hur bra de är på olika saker. Detta gör användaren genom att välja vilka fiender karaktären skall slåss mot samt sätter ut "poäng" på karaktärens "färdigheter". Striden i sig sköts av applikationen och resultatet av striden ges ut i textform till användaren.

Applikationen är responsivt designad, vilket gör att både desktop och mobilanvändare kan använda sidan. Mobilanvändaren är inte begränsad jämfört med desktopanvändaren var gäller innehåll och funktion utan får samma upplevelse som desktopanvändaren.

Applikationens namn, "Bellator Tabernae" är latin och betyder ungefär "strids tavernor". Namnet, tillsammans med applikationens estetiska element, har en ambition av att föra tankarna till en fantasy värld lik medeltiden.

## Positiva erfarenheter
Överlag har mitt projekt gått bra. När man gör en större produktion av något slag så känns det så klart alltid bra så fort någonting, speciellt större moment, fungerar som det ska. Det kanske mest användbara med att få någonting gjort är dessutom att man blir motiverad att göra mer. I mitt projekt märkte jag att när jag väl gjorde färdigt någonting så blev även någonting annat också färdigt väldigt fort därefter. Tyvärr så skapade det här luckor där jag istället fick väldigt lite gjort. Om man ser det från den positiva sidan dock, så vet jag nu detta och kommer i fortsättningen lägga upp mina projekt på så vis att jag alltid får en liten del gjord, för att motivera mig själv att fortsätta.

Jag tycker min slutprodukt blev väldigt bra. Det mesta jobbet ligger ju på koden bakom, vilket även är den del jag är mest stolt över. Trots att alla planerade delar inte finns med i slutprodukten så är det enkelt att lägga till dessa i efterhand då i stort sätt all kod har stöd för påbyggnad. Som exempel på detta så kan man i applikationen just nu så kan en karaktär bara slåss ensam mot ett annat ensam fiende. Stridssystemet är dock byggt för att kunna stödja ett, i stort sätt, oändligt antal lag och karaktärer som kan strida mot varandra.

## Negativa erfarenheter
Även fast jag själv tyckte att slutprodukten blev bra, så finns det stora rum för förbättringar. Mina negativa erfarenheter från det här projektet överskrider tyvärr de positiva men av varje misstag så lär man sig någonting nytt! Vissa är självklara, som att det inte är bra att åka till Kina under projektets första två veckor utan möjlighet att faktiskt jobba med projektet. Andra är kanske mindre självklara.

Den första riktigt stora tabben jag gjorde i mitt projekt, som egentligen inte visade sig till slutet, har att göra med hur jag planerade mitt arbete. I början av mitt projekt planerade jag att jag i början skulle skapa applikationens databas. På så vis tänkte jag nämligen att jag i min applikation direkt kan se resultat när jag försöker hämta data från databasen. Det här visade sig inte alls vara en lika bra idé som jag hoppats. När jag skapade databasen visste jag nämligen inte 100% hur och vad applikationen behövde för att fungera. När jag senare skapade själva applikationen visade sig att delar av databasens procedurer och form behövde ändras då jag felaktigt förutspått hur den skulle fungera.

Det jag hade gjort var helt enkelt att först skapa vad som skulle användas och sedan skapa det som använder det. Nu i efterhand känns det mer självklart att göra tvärtom, att först skapa det som använder något och sedan skapa det som används. På så vis så förebyggs många fel. Dels så slipper det man använder sig av bli större än man tänkt, dels så fungerar allting precis som det ska direkt istället för att det behöver ändras allt eftersom. Det här kommer jag ta med mig till framtida projekt.

En annan negativ erfarenhet jag haft i projektet är också den relaterad till min planering. I början av projektet så var jag borta i två veckor men jag fortsatte planera som om jag faktiskt kunde jobba i kapp dessa två veckor. Detta visade sig inte vara möjligt, vilket gjorde att jag ständigt kände (och såg i min planering) att jag låg långt efter mina mål. Till slut var jag i två veckors tid tvungen att inte lägga till någonting i planeringen för att hinna med allt. Det hjälpte inte heller att jag från början varit alldeles för ambitiös och planerat in för mycket. Min slutprodukt kan därför verka ganska tunn då jag fick stryka en del funktioner. Mot slutet av projektet blev min planeringsförmåga mycket bättre dock och det är någonting jag ska ha med mig till framtida projekt.

Detta gjorde också att eftersom jag ville bli färdigt med så mycket som möjligt så lämnade jag skriven kod när den fungerade och gick egentligen aldrig tillbaka till den om det absolut inte behövdes. Det har gjort att kodkvaliteten inte riktigt är i den standard jag egentligen vill ligga på, på alla ställen. Det här är också någonting jag kommer att planera in tid till på nästkommande projekt, några timmar för att säkerställa kodkvaliteten.

Ännu en negativ erfarenhet är en del av tekniken jag använt mig av. ASP.NET Webforms, tycker jag, är otroligt omständligt att jobba med och det känns hela tiden som att jag måste brottas med koden för att komma någonstans. ASP.NET Webforms ger visserligen en hel del gratis, speciellt inom säkerhetsområdet men det gör även att jag känner mig mer begränsad. Ju mer som kommer gratis, desto mindre känner jag att jag har kontroll över situationen. Om oturen är framme och det visar sig att en inbyggd funktion eller kontroll helt plötsligt blivit ett säkerhetshot, så kan stora delar av applikationen behöva skrivas om från grunden. Om jag hade fått göra om projektet så hade jag nog hellre valt att jobba med någonting annat, troligen PHP.

## Sammanfattning
På det stora hela, trots att listan med negativa erfarenheter är mycket större än listan med positiva, så är jag nöjd med mitt projektarbete. Jag känner att jag fick gjort det som skulle göras och jag fick gjort det på ett bra sätt. Visserligen så hade jag problem med min planering, vilket även gjorde att jag kände mig extremt stressad under större delen av projektet, och visserligen så hade jag även problem med själva tekniken jag använt mig av men jag är ändå nöjd över resultatet. Jag lyckades leverera produkten som jag i början av mitt projekt bestämt mig för att jag skulle leverera, nämligen ett textbaserat webbläsarspel. 

Som sagt så var detta projektet enbart en grund för ett textbaserat webbläsarspel. Det betyder att man i framtiden kan bygga på koden som jag nu skrivit för att bygga fler funktioner och utöka applikationen. Bland annat skulle man kunna:

* Skapa kommunikationsmöjligheter mellan användare. Till exempel genom meddelandesystem där användare kan skicka privata meddelanden till varandra, ett forum eller chat.
* Utöka stridssystemet, där användare kan slåss mot varandra och mot flera samtidigt. Man skulle också kunna tänka sig att karaktärer innan strid kan välja en viss teknik de vill använda i striden så som "aggresiv" eller liknande. Det hade helt klart gett mer djup till stridssystemet.
* Klansystem, där karaktärer kan gå med i klaner som tillsammans kan slåss mot andra klaner.
* Hantverk, där karaktärer kan ta på sig ett hantverk och till exempel skapa egna vapen och rustningar.
* Utöka handelssystemet, så att användare kan sälja föremål till varandra.
* Mer typer av utrustning. Just nu kan karaktärer ha ett vapen, en rustning och en sköld. I framtiden skulle man kunna utöka det här systemet med flera olika typer.
* Utöka användarmöjligheter. Just nu kan man skapa en användare och sedan en karaktär. Man kan inte ändra lösenord och email-adressen man använder när man skapar en användare används aldrig av applikationen. I framtiden skulle man kunna tänka sig att användare kanske vill ändra lösenord, ta bort sin användare, lägga till vänner i vänlista, ha flera olika karaktärer samtidigt, kunna rapportera andra användare som bryter mot reglerna och så vidare.
* Skriva en ordentlig "så här spelar du spelet" guide.
* Dynamisk spelar-representation. Just nu så får varje karaktär en "standardbild", som är samma för varje karaktär. Den här bilden skulle kunna ändras efter vad karaktären just nu har på sig, användarens egna val och så vidare.

