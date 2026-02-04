# Hur man CAD-ar
För att kunna 3D-printa något så måste du ha en 3D-modell av det du vill skriva ut.

Finns det ingen färdig fil tillgänglig på nätet som du kan ladda ner så måste du designa den själv.

Exakt hur det går till skiljer sig lite mellan olika program, men här är ett förslag på arbetsgång:
1. Tänk ut vad det är för pryl du behöver, och vad den är tänkt att göra
2. Kolla om det finns maxmått du behöver ta höjd för - antingen där prylen ska vara, eller i 3D-skrivaren du ska använda.
3. Gör en skiss (eller ännu hellre en fysisk ritning) på hur prylen ska se ut. Om prylen ska monteras i något, tillse att du har monteringshål och liknande för det
4. Skänk också gärna en tanke på hur det ska gå till med att montera prylen. Det är värdelöst att ha ett skruvhål om det inte går att komma åt det med en skruvmejsel, till exempel.
5. Öppna ditt CAD-program, och börja med en bas i 2D. Har du en bild att utgå ifrån kan man ibland importera den givet att den är i rätt format (SVG brukar vara lämpligt).
6. När din 2D-skiss ser tillräckligt rätt ut kan du ge basen en höjd för att börja jobba i 3D, och lägga till fler detaljer.
7. När hela objektet ser tillräckligt rätt ut, spara det i rätt format. Slicers vill ofta ha 3D-objekt i .stl, .obj eller .3mf.

Olika gratis(ish) program och hemsidor som du kan använda är:

* Autodesk Fusion (du har tillgång via LiU)
* Autodesk Inventor
* SketchUp
* Blender
* TinkerCAD
* FreeCAD
* Onshape

# Hur man slicear
När du har din 3d-objektfil så laddar du in den i en slicer. Slicern skapar instruktioner för skrivaren.

Leverantörer av 3D-skrivare har ofta en egen slicer som passar bra till just deras egna skrivare, men det går att använda vilken som helst.

I labbet har vi BambuLabs P1S-skrivare, och BambuLabs slicer heter Bambu Studio.

Andra exempel på slicers är:
* Ultimaker Cura
* PrusaSlicer
* Orca Slicer

I slicern kan du ställa in temperaturen på basplattan och munstycket, var ditt objekt kommer att stå på plattan (och vilken riktning den kommer vara vänd åt), om du vill skriva ut flera objekt samtidigt (eller dubletter), vilken plast du hade tänkt använda och en hel del annat.

Mycket finns förinställt för de vanligaste typerna av plaster, men om du vill modifiera det av någon anledning (eller om du ska använda någon särskild plast) så går det att ställa in.

Det som kan vara särskilt intressant att se på är supports och infill.

Supports är stöttande strukturer som håller upp de delar av objektet som egentligen hänger fritt i luften.

Säg att du vill skriva ut bokstaven H, ståendes. Den mittre delen av H:et står ju inte på någonting, och skrivaren kan inte skriva ut mitt i luften.
Om du aktiverar supports så kommer skrivaren att skriva ut dessa stöttande strukturer så att den kan skriva ut mittendelen på H:et.
Dessa strukturer är väldigt spröda och lätta att bryta bort senare. Man kan behöva slipa lite där de satt för att få ytan jämn.
Man kan ställa in vilken sorts supports man vill ha, hur pass mycket och en hel del annat, men som med det mesta här så brukar preset duga bra.
Vissa slicers varnar också om de märker att du har laddat in ett objekt som har överhängande eller utskjutande delar som saknar supports.

Infill beskriver hur objektet fylls mellan ytterväggarna. Om du gör en låda med 1cm tjocka väggar så kommer 3D-skrivaren sannolikt inte att skriva ut väggarna som solida block. Istället kommer den att fylla den med något smart geometriskt mönster som behåller styrkan och styvheten i väggen, men samtidigt sparar på filament och tid. Det går att ställa in det här också, men värt att tänka på är att det inte finns någon given korrelation mellan "mer infill" och "starkare pryl".


Bottenplatta?

# Hur man printar

# Efterarbete

# Filament och filamenthantering
Det finns en mängd olika sorters filament att välja på, och vilken sorts filament du behöver beror på hur du ska använda din 3D-printade pryl, och vad din skrivare klarar av att skriva ut. Vilken skrivare du har (och vilket munstycke som är monterat) styr vilka filament som du kan skriva ut, och deras olika egenskaper styr vilket filament du faktiskt behöver. Här följer en förteckning över filamentens olika egenskaper:

* Typ (PLA, PETG, ABS, ABA...)
* Färg/Transparens
* Tjocklek (1,85mm är vanligast nu, men 2,85mm förekommer också)
* Tillverkare
* Kvalitet (vissa filament är uttryckligen gjorda för att bara användas när man printar supports, t.ex.)
* Kostnad

## Olika filamenttyper
Här är de filament som kan användas i verkstadens 3D-skrivare ([BambuLab P1S](https://bambulab.com/en-eu/filament/printers/p1s)):

* PLA - Hårt, styvt, sprött. Enkelt att skriva ut, men inte särskilt värmetåligt. Bryts ner av UV, blir sprött över tiden om det ligger i sol och kan mjukna snabbt en solig dag.
* PETG - Segt, kemikalieresistent. Enkelt att skriva ut, men blir ibland "stringy". Fuktkänslig vid förvaring. Tål regn, och ganska UV-beständig. 
* TPU - Flexibelt, slitstarkt, gummiliknande. Långsam utskrift och känslig för matning. Mycket fuktkänslig under förvaring. Håller bra för regn, men UV bryter ner elasticiteten.
* ABS - Slagtåligt, värmetåligt. Kräver varm bädd och helst varm kammare, finns risk för warping vid utskrift. Lite fuktkänslig vid förvaring. Bryts ner snabbt av UV, gulnar och tappar styrka. 
* ABA - Liknar ABS, men håller bra för både regn och UV. Lämpligt för utomhustillämpningar.
* PC - Mycket starkt och väldigt värmetåligt. Svårt att skriva ut, kräver hög temperatur i kammaren. Fuktkänslig vid förvaring, kan behöva torkas i ugn innan utskrift. Klarar regn ganska bra, men blir sprött och gult av UV.
* PC FR - Flamskyddat PC. Väldigt svårt att skriva ut, och väldigt fuktkänsligt vid förvaring. 
* PVA - Vattenlösligt stödmaterial, extremt fuktkänsligt.

# 3D-printa för mat och drycker
Det finns filament som är certifierade för att användas för mat och dryck, men alla är inte det. Man behöver också beakta att man behöver behandla ytan efteråt, för att få släta ytor som går att rengöra. "Vanliga" 3D-utskrifter skapar en massa räfflor och små håligheter där bakterier annars samlas. Munstycket som sitter monterat i skrivaren måste också vara gjort av godkända metaller. Till sist måste man också fundera på vilken temperatur som behövs - vissa filament klarar av varm mat och dryck, men andra bara kall.

## Hantering, märkning och förvaring