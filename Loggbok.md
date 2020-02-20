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