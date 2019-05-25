# Utvecklingsdagbok Slutprojekt
## 2019-05-25
### Vad har du gjort idag?
Lade till funktionen deleteorder som tar bort en existerande order från databasen.
Jag skrev färdigt dokumentationen för funktionerna i model.rb och controller.rb.
Jag fixade så man kan komma åt dokumentationen i den genererade sidan med yardoc och skrev klart min projektplan.
### Vilka problem hade du?
Jag fick errormeddelanden när jag körde yardoc kommandot som skapar en sida med ens dokumentation men jag fick sedan på att dessa errormeddelanden inte spelade någon roll.
### Vad ska du göra nästa gång?
Jag är klar så, ingenting.

## 2019-05-24
### Vad har du gjort idag?
Jag fortsatte att dokumentera funktioner på sidan. Jag gjorde också en sida där användaren kan se sina orders och så lade jag till en funktion så man kan ta bort enskilda produkter ur sin aktuella order.
### Vilka problem hade du?
Jag hade problem med min profil sida och att sidan skulle fungera även om användaren inte har några orders. Jag hade också problemet att alla användarens orders uppdaterades när endast en skulle ändras.
### Vad ska du göra nästa gång?
Nästa gång ska jag lägga till en funktion som tar bort en betald order och sen göra klart dokumentationen.

## 2019-05-23
### Vad har du gjort idag?
Jag gjorde en checkoutsida som gör klart ens beställning. Jag securade mina routes med hjälp av before do så man inte kan komma åt vissa sidor om man inte är inloggad.

Lade till ett ER-diagram som stämmer överens med databasstrukturen.  Lade till felhantering då man inte skrev något när man loggade in eller när man försökte köpa 0 eller negativt antal produkter. Använde mig dessutom av helpers för att  göra så att man fick rätt felmeddelanden vid t.ex. felaktig inloggning. Rättade också till min funktion som la till nya produkter.
### Vilka problem hade du?
Min funktion som lade till orderitems fungerade inte när jag hade korrekt när jag hade två orders där den ena var betalad och den andra obetald.

Det var också krångligt att göra att rätt errormeddelande visades och att få det att visas på samma route som innan med if satser. Ett annat problem jag inte än ficat är att så fort man får error en gång så kommer errormeddelande visas på alla routes där det kan ske error. 
### Vad ska du göra nästa gång?
Jag ska rätta till felet med errormeddelanden och sedan kommentera alla min routes och funktioner.

## 2019-05-16 (hemma)
### Vad har du gjort idag?
Jag gjorde klart min cart sida så att den visar alla produkter användaren har i sin aktuella order och priset för de produkterna. Jag la också in så man kan se det totala priset för alla produkter i ordern. Jag ändrade också min funktion som lägger till en produkt i order.
### Vilka problem hade du?
Det var svårt att veta hur jag skulle göra för att den inte skulle göra en ny order även om jag redan hade en ofärdig order. Dessutom hade jag lite problem med olika variabelvärden med nycklar i sig.
### Vad ska du göra nästa gång?
Göra klart checkoutsidan där man slutför sin order.

## 2019-05-16 (lektion)
### Vad har du gjort idag?
Jag fixade klart min funktion som lägger till en ny order och min funktion som lägger till en produkt i order inuti min model.rb. Jag började också arbeta på min cartsida som visar vilka produkter man har i ordern.
### Vilka problem hade du?
Jag hade först problem med min model som ska innehålla mina funktioner och jag fick ett error jag inte kunde rätta till så jag kommenterade ut den tillfälligt. Efter detta hade jag problemet att värdena jag satte in i min databas hade fel värden så jag fick felsöka vilka värden det var som skapade felen och rätta till dem.
### Vad ska du göra nästa gång?
Nästa gång ska jag fortsätta arbeta med min cartsida och sedan fortsätta med annat arbete på sidan.

## 2019-05-09
### Vad har du gjort idag?
Jag började lägga in dokumentation i min controller.rb.
### Vilka problem hade du?
Det var svårt att veta vad som skulle dokumenteras. Dessutom var jag inte klar med min sida.
### Vad ska du göra nästa gång?
Nästa gång ska jag fortsätta arbeta på min sida och på min dokumentation.

## 2019-05-02
### Vad har du gjort idag?
Jag gjorde klart min store/affärssida så att den visar bilder, pris och namn på produkterna.
Jag började sen arbeta på orders funktion och märkte att jag skulle behöva en ny tabell som jag kallar cart som lagrar ens producter i en sorts 'kundvagn' tills man shoppat  klart och checkar ut. Jag blev inte helt klar med orders funktionen än.
### Vilka problem hade du?
Det var svårt att lista ut att jag behövde ha en till tabell då jag behövde lagra alla produkter i en och samma order med samma order id. Dessutom var funktionen som ska lägga till orders från min cart ganska klurig att tänka ut.
### Vad ska du göra nästa gång?
Nästa gånga ska jag göra klart min cart och orders-funktion. Efter detta ska jag göra så att man kan ha olika behörigheter som att vara privatperson eller företag så att t.ex. priset blir annorlunda.

## 2019-04-11
### Vad har du gjort idag?
Idag har jag gjort klar min register och min login funktion. 
### Vilka problem hade du?
Jag hade problem att hitta några syntaxfel vilket gjorde att mycket tid slösades på min register och min login funktion.
### Vad ska du göra nästa gång?
Nästa gång ska jag arbeta vidare på min affärssida och försöka komma så långt som möjligt med det.

## 2019-04-04
### Vad har du gjort idag?
Jag har arbetat med min login och min register funktion inuti model.rb och försökt få dem att fungera.
### Vilka problem hade du?
Jag hade problem med min login och min register funktion inuti model.rb eftersom jag fick syntax error och att jag inte visste vad jag ville plocka ut för information från min login funktion.
### Vad ska du göra nästa gång?
Nästa gång tänker jag göra klart min login och register funktion och börja arbeta med store-sidan och dessutom börja arbeta på min order funktion.

## 2019-03-28
### Vad har du gjort idag?
Jag har gjort ett ER-diagram för min sida och jag har gjort databasen på min sida.
### Vilka problem hade du?
Det var jobbigt att göra ett ER-diagram för att jag inte hade så bra koll på det.
### Vad ska du göra nästa gång?
Lägga in ruby kod och börja göra funktionerna som ska finnas på sidan.

## 2019-03-21
### Vad har du gjort idag?
Idag har jag tänkt upp vad jag vill göra som slutprojekt och skrivit en projektplan för projektet.
### Vilka problem hade du?
Jag hade svårt att komma på ett bra projekt för att uppfylla alla krav.
### Vad ska du göra nästa gång?
Nästa gång ska jag göra ER-diagram och kanske börja med att göra databasen.

Mall
## 2019-0x-xx
### Vad har du gjort idag?

### Vilka problem hade du?

### Vad ska du göra nästa gång?
