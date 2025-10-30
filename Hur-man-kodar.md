WIP

# Generella tips
* Programmering innehåller i regel tre olika utmaningar - matematik, logik och syntax(programmeringsspråket). Sträva efter att angripa dem en i taget.
* Ta fram ett koncept med papper och penna först, innan du sätter dig ner och börjar deklarera variabler. Tänk igenom hur det egentligen ska fungera.
* Dela upp komplexa problem i delproblem först. Ta fram en lösning på den simplaste tänkbara versionen av problemet, och bygg ut efterhand.
* Spara, och spara ofta. Är du orolig för att du kommer att vilja gå tillbaka till en äldre version så spara i kopior (eller använd Git).
* Använd AI för att få uppslag, utkast, hjälp att tolka kod eller för prototyping. Men se också till så att du förstår vad den AI-producerade koden gör, be boten förklara koden. I samma sekund du klistrar in kod du själv inte förstår är du körd. I många fall är också koden ineffektiv eller icke-fungerande.
* Använd också StackOverflow, Reddit, GitHub och andra källor. Se hur andra människor har tänkt och gjort, och varför.


# Du kodar alltid i grupp - skriv förståelig och läsbar kod
Du programmerar alltid i grupp, även när du kodar själv. Förr eller senare kommer du att gå tillbaka till kod du har skrivit tidigare, och behöver då förstå den igen. Därför är det alltid värt att skriva kod som är lätt att förstå även för någon som inte suttit med den non-stop de senaste 6 timmarna. Det är ofta lätt att tänka att "jag slänger ihop något nu och så snyggar jag till det senare" - det kommer aldrig att hända. Ingen har någonsin vaknat upp en lördag och tänkt att "idag vill jag spendera ett par timmar med att byta ut variabelnamn på gammal kod". Skriv så rätt som möjligt direkt, annars skapar du bara mer arbete åt dig själv i framtiden.

1. Kommentera koden, och förklara *varför* koden gör någonting. Vad programmet gör framgår av koden, varför framgår av kommentaren.
2. Var konsekvent med indentering, formatering och namngivning - välj en stil, och håll dig till den.
3. Ha långa och tydliga namn på variabler och funktioner. "noOfBInS" säger ingenting, men "numberOfBooksInShelf" är tydligt. Vi har autofill nu, finns ingen mening med att korta ner namn i onödan. Ett "i" för en for-loop kan väl vara okej.
4. Det finns inget egensyfte i att ha så få rader kod som möjligt. Kod som komprimeras för sakens skull på bekostnad av läsbarhet är dålig.
5. Undvik komplexa funktioner - hellre flera små funktioner än en gigantisk.
6. Undvik långa if-statements och switch-statements. Undvik också att nesta dem i många nivåer. Vissa har riktlinjen att man har max tre nivåer, senast då är det dags att skicka datan till en annan funktion istället.


# Good Programming Practices (TM)
* Undvik "Magic numbers" - sätt in variabler istället. Enklare att förstå, och framför allt att ändra.
* Kontrollera indata
* Defensiv programmering
* Moduler och modularitet
* Minska beroenden mellan moduler
* Återanvänd kod genom bibliotek och funktioner.
* Infoga test både för drift och för felsökning
* Låt andra se koden för feedback
* "Make it work, make it right, make it fast"
* Duplicera inte kod om du inte absolut måste
* Ta inte in framtida funktioner och logik innan de behövs
* Håll det enkelt och simpelt
* Overloadade funktioner bör göra samma sak, rent konceptuellt
* Använd Call-by-value när det du kopierar är litet och när du vill vara säker på att din funktion inte ändrar något "permanent".
* Använd Call-by-reference när funktionen faktiskt ska ändra i datan du skickar med. Om du använder Call-by-reference så förväntas det att datan ändras. Använd Call-by-reference när du skickar med en ström till en funktion.
* Använd Call-by-const-reference när det är för mycket data för att kopiera, men du vill vara säker på att den inte ändras utan bara används.
* Sträva efter att ha få argument till en funktion. Använd olika datatyper, structs och klasser.
* Testa strömmar efter att du försökt få dem att ansluta till filer.

# QA-tester
* När du läser data från en fil, så bör ditt program fungera även om filen är tom.
* När du hämtar in en int - vad händer om den är negativ? Eller text? Eller tom?
* Vad händer om ett större värde matas in än vad programmet hade tänkt hantera?



# Felsökning och debugging
WIP
* Compilation errors
* Link errors
* Run time errors
* Logic errors