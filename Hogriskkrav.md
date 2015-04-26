## Inloggning och säkerhet
Webbplatsen kommer innehålla en inloggnings funktion där varje användare kan skapa en egen karaktär. Det är därför viktigt att ingen, förutom personen som "äger" inloggningen, kan logga in där. Det är också viktigt att inte lösenord läcker ut och att de sparas på rätt sätt. Ännu en viktig detalj som måste lösas är hur en användare skall vara fortsatt inloggad.

### Spara lösenord
Jag har gjort en del efterforskning i det här området. Självklart måste lösenorden krypteras men det är också viktigt att välja en bra krypteringsalgoritm så att det inte går att dekryptera lösenordet även om den krypterade lösenord strängen hittas.

Efter att ha tittat på följande länkar så har jag bestämt mig för att använda mig av BCrypt, vilket är en lösenords algoritm baserat på Blowfish algoritmen. 

[http://bcrypt.codeplex.com/](http://bcrypt.codeplex.com/)
[http://derekslager.com/blog/posts/2007/10/bcrypt-dotnet-strong-password-hashing-for-dotnet-and-mono.ashx](http://derekslager.com/blog/posts/2007/10/bcrypt-dotnet-strong-password-hashing-for-dotnet-and-mono.ashx)
[http://blog.tcs.de/using-the-bcrypt-hash-algorithm-in-ms-sql-server/](http://blog.tcs.de/using-the-bcrypt-hash-algorithm-in-ms-sql-server/)

Det som är så bra med just den här algoritmen är att den försvårar bruteforce attacker. Ju snabbare och ju mer kraft datorer får desto mer kraft kan man låta algoritmen ta, vilket gör att algoritmen även är ganska future-safe,. BCrypt är även väldigt enkelt att använda och därför tror jag inte just krypteringsdelen kommer bli ett problem.

### Fortsatt inloggning
När en användare väl har lyckats logga in så måste ju webbplatsen se till att användaren är fortsatt inloggad, och att ingen kan lura webbplatsen att tro dom är användaren.

Det finns alltså flera problem här:
* Användaren måste vara fortsatt inloggad tills dess att användaren loggar ut
* Ingen får kunna kapa användarens inloggning genom att låtsas vara användaren.

*TO DO* Hitta en lösning för det här.