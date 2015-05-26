**Datum:** 2015-05-26

**Testversion:** v1.0

**Systemtest:** C# Unit Test

**Testmiljö:** Slutprodukt, strid

**Testfall:**

![Testfall](http://puu.sh/i1bEi/abd91259cb.png)

**Förbättringspunkter:**

Förutom att kodkvaliteten skulle kunna höjas några snäpp här och där, till exempel genom att dela upp metoder till mindre delar, så finns det inga förbättringspunkter. Koden fungerar som den ska rent funktionellt.

**Analys:**

På grund av systemets uppbyggnad, där mycket information finns i databasen och där databasens data dessutom kan komma att ändras när som helst, så går det inte att på ett säkert sätt skriva test för många av metoderna i klassen. Slumptal används dessutom i de flesta metoder i klassen, vilket ytterligare försvårar arbetet eftersom det kan vara svårt att förutse exakt förväntat utdata.

Som exempel så tar metoden "GetCombatantsTotalStats" en ref lista med Combatant objekt. Den går sedan igenom listan och för varje Combatant objekt så läses dennes nuvarande utrustning av från databasen och dess värden läggs till Combatant objektet. Resultatet av den här metoden beror helt på vad för utrustning som hämtas från databasen och om utrustningen ens finns. Att testa denna metod är därför svårt och rent utsagt onödigt då testet måste skrivas om efter databasen som i den här applikationen lika gärna hade kunnat vara en levande organism.

Testerna fokuserar därför bara på att testa statisk data som inte har med databasen att göra. Den testar även slumptal genom att köra en loop 10000 gånger samt kolla ifall resultatet varje gång hamnar inom ett speciellt spann. På så vis tycker jag testningen, även fast den kanske inte är fullständig, ändå täcker de fundamentala delarna av klassen.