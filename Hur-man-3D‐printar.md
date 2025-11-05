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
## Olika sorters filament

## Hantering, märkning och förvaring