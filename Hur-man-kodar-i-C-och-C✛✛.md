# Pointers/Pekare
## Datatyper för adresser
Sätter man en asterisk efter en datatyp så har man skapat en "adressvariabel".

`* efter datatyp = "-adress".`

Exempel int* test betyder att test är en int-adress.
char* hej betyder att hej är en char-adress.

Pekare är helt vanliga variabler, men de innehåller adresser istället för vanliga värden.

Det går att göra pekare för structs och klasser också. Ange bara structens/klassens namn istället för datatypen, till exempel:

'testklass* p; = pekare p, som kan peka på adresser för klassen testklass.'

## Hämta befintliga variablers adresser

Låt oss då säga att vi har en integer, 

`int x = 10;`

och vill sätta int-adressen "test" till x:s adress.

`test = x;`

kommer inte att fungera. I det här fallet försöker vi att sätta test till integern 10, vilket är fel datatyp. Vi behöver en int-adress, inte en int. För att komma åt x:s adress måste vi istället skriva:

`test = &x;`

& framför ett variabelnamn betyder "adressen för". &x betyder "Adressen för x", &bilen betyder "adressen för bilen".
Observera att &-tecknet (ampersanden) har en helt annan betydelse när den kommer efter en datatyp!

Exempel: "float& z", Se Call-by-reference nedan.

Vi har alltså lärt oss hur man skriver en adress-variabel  - sätt en asterisk * efter datatypen - och vi har lärt oss hur man hittar adressen för en given variabel - sätt ampersand framför variabelnamnet. Det sista vi ska göra nu är att lära oss dereferencing.

## Dereferencing  - använda adresser för att hämta värden
Ibland vill vi använda pekare för att ha grepp om adresserna vi använder, och ibland är vi intresserade av de värden och den data som lagras på adresserna. Om vi fortsätter med exemplen vi har använt hitintills, så lagrar "test" adressen för variabeln x:

`test är 0x1234FEDA`

Om vi istället vill använda den data som är lagrad där så kan vi använda asterisken igen, men denna gång framför variabelnamnet istället för efter datatypen:

`*test är 10`

## Frågor
Vi bestämmer vilken datatyp en pekare ska lagra adressen för. En int-pekare lagrar adressen för en int, en char-pekare lagrar adressen för en char. Vad händer om man skriver över datan som lagras på den addressen med annan, ny data?

### Fall 1 - ny data, samma datatyp
Om två olika pekare pekar på samma adress och är av samma typ, så uppstår inga problem. Det är normalt och fungerar.

`int start = 5;
int* pointer1 = &start;
int* pointer2 = &start;
*pointer1 = 7;
*pointer2 = 11;`

Efter detta är start = 11.

### Fall 2 - ny data, annan datatyp med samma storlek/layout
`int x = 0x11223344;
char* charpointer;
charpointer = &x;
*charpointer = 0x99;`

Här skriver sista raden över en enda byte i integern, eftersom en char är en byte. 

### Fall 3 - ny data, annan datatyp med inkompatibel datatyp

`float f = 3.14f;
int* p = (int*)&f;
*p = 123456;
`
Här "förstörs" variabeln f eftersom int och float är byggda på olika sätt internt. Försöker man nu att läsa f kommer man att få så kallat "undefined behaviour", vilket är bad juju.

Det går att skriva data av "fel typ" till adressen om storleken är densamma. 


# Call-by-reference, call-by-value
Call-by-reference och call-by-value är två olika sätt att arbeta med data (ofta i funktioner), som [gås igenom på grundkursen](https://www.itn.liu.se/~aidvi05/courses/10/Material_14/Lectures_14/lec8.pdf).

Call-by-reference innebär att man arbetar genom direkt åtkomst till den faktiska datan, så allt man gör med den sparas och lagras. Här är fördelen att det kräver väldigt lite arbete eftersom ingenting behöver kopieras, men nackdelen är att man kan ändra på data av misstag när man kanske bara ville använda den för att producera annan data.


Call-by-value innebär att man gör en "lokal", tillfällig kopia av datan. Då lagras inga förändringar på den ursprungliga platsen, om man inte manuellt ser till att skriva över de ursprungliga värdena med de nya. Nackdelen är att all data måste kopieras, vilket kan vara enormt resurskrävande.

Om man vill se till så att den ursprungliga datan inte kan ändras, samtidigt som man vill slippa kopiera allt utan jobba med de ursprungliga värdena, så kan man använda "const" för att kombinera delar av båda metoderna.

`int dubblera (int ursprung)
ursprung = ursprung*2;
return ursprung;`

`int dubblera (int& ursprung)
ursprung = ursprung*2;
return ursprung;`

`int dubblera (const int& ursprung)
return ursprung*2;`

Om vi skickar en variabel int start=10 till funktionen, så kommer vi i alla tre fallen att få ut värdet 20 från funktionen.
Men i fall 2 kommer start också att vara 20, i fall 1 och 3 är det oförändrat (10).

Alltså, i fall 1 är värdet oförändrat därför att funktionen skapat tillfälliga lokala kopior att arbeta med (resurskrävande).
I fall 2 förändras värdet eftersom vi arbetar direkt med den ursprungliga variabeln.
I fall 3 är värdet oförändrat trots att vi arbetar direkt med den ursprungliga variabeln därför att vi "låst" den med uttrycket "const". Det innebär att om vi ska bearbeta värdet på något sätt måste vi först skapa en tillfällig lokal variabel, och kopiera data till den för vidare bearbetning.

Observera att call-by-reference bara är möjligt i C++, inte i C!

# Syntax, keywords
* Const
* Static
* New
* Virtual

# Specifikt för C++
## Skillnader mellan C och C++
C++ har:
* Referenser (int&), C har bara pekare (int*)
* Function overloading - funktioner med olika datatyper för sina parametrar kan ha samma namn (void testfunktion (int start) och void testfunktion (float start) är olika funktioner trots samma namn - C kräver unika namn.
* Klasser (class), C har bara structs
* New/delete, i C behöver man använda malloc/free 
* Strängar (std::string), C har char-arrays
* Templates, vilket C saknar

C++ är också striktare med typer, och har egna minnesregler för automatisk städning.

## Klasser
* Good programming practice: Skriv klassers värden och data som privata variabler, och skapa sedan publika funktioner som kan manipulera dem.
* Det begränsar hur variablerna kan ändras och tillåter mer flexibilitet.
# C#
C# (C-Sharp) är ett helt separat språk från C och C++, och har ingenting särskilt gemensamt med de båda äldre språken.