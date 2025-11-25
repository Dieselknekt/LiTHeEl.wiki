# Installera Op-Amp UA741

Om du får ett felmeddelande i stil med:

`Insufficient number of node pairs.
egnd 99 0 poly(2),(3,0),(4,0) 0 .5 .5`

när du kör programet kan det vara fel sprunget ur din dators localization settings, som kan skilja sig mot vad LT Spice förväntar sig.

Gå då in i filen uA741.sub och ändra egnd-raden från:

`egnd 99 0 poly(2),(3,0),(4,0) 0 .5 .5`

till:

`egnd 99 0 poly(2) (3 0) (4 0) 0 .5 .5`

så bör det fungera som det ska.
