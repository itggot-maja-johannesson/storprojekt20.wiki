# Loggbok för Maja Johannessons slutprojekt - Blocket
## 30/01 2020

Idag har jag gjort ett ER-diagram i programmet draw.io. Tidigare hade jag endast ritat en snabb skiss på ett papper, men när jag skapade ett ER-diagram i draw.io blev diagrammet mycket tydligare och enklare att följa. Jag hann inte lägga till kardinalitet mellan alla entiteter och relationer. Jag har även börjat med en mappstruktur för projektet.
Första utkast av ett ER-diagram (inte komplett):
![](https://github.com/itggot-maja-johannesson/storprojekt20/blob/master/Dokumentation/ER_diagram.PNG?raw=true)

Gjorde även en kravspec: 
![](https://github.com/itggot-maja-johannesson/storprojekt20/blob/master/Dokumentation/kravspec.JPG?raw=true)

## 06/02 2020 

Idag har jag skapat alla mappar och filer i projektet och döpt dem till relevanta namn. Jag har även skapat en ny databas, med ‘tables’ och ‘fields’. 
![](https://github.com/itggot-maja-johannesson/storprojekt20/blob/master/Dokumentation/Databas_bild.PNG?raw=true)

Jag har skapat några av de routes som ska finnas på webbsidan. (/,/login, /register)
Till sist så har jag skrivit mer på min kravspec, både krav och önskemål

Insåg att jag inte ska har 'profil' i mitt ER-diagram då jag redan har 'användare'

## 20/02 2020 
Idag började jag med att skiva en projektbeskrivning på github då jag märkte att jag hade missat det. Jag skrev en relativt förenklad och kort beskrivning, men planerar att utöka den senare. 

Jag har även kollat på presentationen för loginsystem för att fortsätta på den koden jag redan har skrivit. 
Sedan skapade jag en model.rb fil där jag ska ha min kod gällande databasinteraktion, validering och authentication.   

Jag ändrade mitt ER-diagram då den ej var korrekt. Jag hade tidigare kopplat relation till relation vilket ej fungerar. Utöver det hade jag förvirrat mig själv med något typ av flödesschema och hade skrivit med "logga in" och "skapa konto". Det var även kardinalitet som fattades och en relationstabell. Jag la till detta och ändrade ER-dagramets flöde lite. 
![](https://github.com/itggot-maja-johannesson/storprojekt20/blob/master/Dokumentation/NyERdiagram.JPG?raw=true)

## 27/02 2020
Idag har jag fortsatt på mitt "logg in" och "skapa konto" system. Då har jag försökt att koda så att valideringen fungerar som den ska och att man ska kunna skapa ett konto och logga in. Jag har fortfarande inte fått det att funka då de nya användarnamnen och lösenord inte läggs till i databasen. Detta tror jag beror på att jag länkat fel någonstans eller att jag bara skrivit syntax eller missat någon rad kod som är nödvändig. 

Jag har även gjort så att det nu fungerar att stylea webbapplikationen med css. När jag inspekterade sidan, klickade jag i "disable" eftersom att jag inte hade gjort det tidigare. För mig fungerade det fortfarande inte när jag gjorde så. Jag märkte att jag hade även glömt att länka in css:en i layout.slim filen och gjorde därför det.

Till sist har jag läst lite om syntaxen för slim.  

## 05/03 2020
Idag har jag fått feedback av Jon på min kod i projektet. Jag hade sedan förra veckan inte fått post('/register') routern att fungera som den ska. Feeedbacken jag fick var att ändra några variabelnamn, då vi kom fram till att de inte stämde exakt överens med namnen på tabellerna i databasen. Exempelvis hade jag döpt en variabel till "users" istället för "User", efter jag andrade detta och några andra småfel, fungerade registreringen. 

Jag har även gjort sidorna tydligare med titlar och skapat en nav med länkar till de olika sidorna på webbapplikationen. T.ex. "Your account", "search", "Posts", osv. Dessa länkar leder inte till de rätta sidorna än så länge, men planerar att ändra på det nästa gång. I css:n har jag även ändrat olika "boxar" till olika färger, för att enkelt kunna se när jag gör ändringar. 

Det som gick bra var att stylea i css:n. Det som gick mindre bra var att jag inte verkar få riktigt rätt input i databasen, då det står "null" på username och id. Jag hann inte felsöka hela koden för att se vad problemet låg någonstans. Nästa gång ska jag försöka lösa det och även få log in-routern att fungera. 

## 19/03 2020
Idag har jag ändrat så att när man skapar ett konto så redirectas man till post-sidan på blocket, istället för att komma till "logga in". Jag har även fortsatt med login-routen, men har inte ännu riktigt lyckats med att få funktionen att fungera. 

Jag har även lagt in en sökruta längst upp i nav, men har ännu inte gjort så att den är användbar än. Om man trycker på "Post" knappen i nav så kommer man till sidan med inlägg. 

## 26/03 2020
På lektionen idag har jag fått register-routen att fungera som den ska. Jag gjorde detta genom att ändra på min databas (strukturen) och "inställningarna. Problemet innan var att endast lösenordet registrerades i databasen och användarnamnet och id:t blev "null". Jag löste det genom att välja "NN= not null" i alternativen till de olika fields:en. 

Jag la även en till ruta i formuläret för att bekräfta lösenordet, så att man väljer rätt lösenord när man skapar ett konto. I app.rb kollr jag om första lösenordet stämmer överens med andra lösenordet. I så fall får man skapa ett konto och kommer till sidan på hemsidan med inlägg. 

Jag har gjort så att det fungerar som det ska om lösenorden inte skulle stämma överens eller att användarnamnet redan är taget. Då blir det error och man redirectas tillbaka. 

Tillsist har jag börjat på ett formulär för att skapa inlägg på sidan. Det jag inte har fått att fungera ännu är att man ska kunna välja flera kategorier i formuläret. Alltså så att man inte behöver ha flera "rutor" för flera kategorier, utan att man kan klicka i flera alternativ på en "ruta". 

Nästa gång ska jag fortsätta med CRUD och uppdatera mitt ER-diagram så att strukturen stämmer helt överens med databasen och ändra texten till engelska. 

## 14/04 2020

Idag har jag arbetat mycket med att kunna skapa posts på sidan, och att de ska läggas till i databasen. Än så länge läggs, titel, beskrivning, pris, användar-id och bild in i databasen när man skapar en post. Jag har inte fått det att fungera än att alla kategorier sparas. Posten "publiceras" inte på sidan än, men då den sparas i databasen ska det inte vara så svårt att läsa av databasen och visa posten. 

Jag har även fått ordning på log in routen, och nu fungerar log in funktionen som den ska. Man kan bara skapa en post om man är inloggad och har ett användar-id. 

Nästa gång har jag tänkt att få klart hur man skapar posts (CREATE) och har även tänkt att börja att jobba på att redigera och möjligtvis ta bort posts. 

## 16/04 2020

Jag har försökt få inläggen att visas på sidan men har tyvärr inte lyckats ännu. Har även ändrat på nav:en så att man enklare kan komma till startsidan och så att man även kan komma till en egen sida, just för ens account. 
