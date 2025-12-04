# Software/Firmware, mikroprocessorer
* Är kortet kopplat till datorn?
* Är det rätt sorts USB-sladd? WIP: Ta fram guide för hur man kontrollerar
* Har du installerat och valt rätt board?
* Har du valt rätt port att kommunicera med?
* Har du använt rätt processor? (gäller främst Nano)?
* Har programmet skrivits till kortet?
* Har du provat att reboota kortet?
* Har du rätt version av core installerat?
* Har du inkluderat rätt bibliotek?
* Har du rätt logik i din kod?
* För Serial Monitor: Har du rätt baud rate på kort och monitor?
* Har du problem som är orsakade av att kortet är kopplat till datorn när det körs? (Seriell kommunikation, strömförsörjning osv)
* ESP 32: Är kortet inställt för att ta emot ett nytt program? 
    * När du laddar över programmet och Arduino IDE visar "Connecting...", håll ner BOOT, tryck kort på EN, vänta ungefär en sekund, släpp upp -BOOT.

# Hardware
* Har du rätt matningsspänning, referensspänning och in-spänning? Är de åtskiljda och kopplade till rätt platser?
* Har du gemensam jord?
* Är alla komponenter (inklusive kablar) rätt, och hela?
* Lita inte på att du håller rätt komponent i handen bara för att du tog upp den från en uppmärkt låda!
* Lita inte på att komponenten du håller i handen är hel och fungerande bara för att den låg i lådan!
* Har du kontrollerat komponenten genom att titta efter märkningar, kontrollmäta eller genom att testa?
* Sitter de på rätt plats?
* Är alla aktiva komponenter strömsatta?
* Glappar någon kabel eller komponent?
* Är kopplingsbrädet trasigt?
* Har du möjlighet att korta ner kablar och ben?
* Ingångar och styrsignaler som fyller en särskild nivå när de är låga/jordade MÅSTE VARA JORDADE. De kan inte lämnas okopplade!

# Specifik laborationsutrustning
* Kopplingsdosor TP4027 med 8 strömbrytare - HIGH/1/ON är NEDÅT, inte uppåt.
* Utgångarna på dosans nedre rad motsvarar brytarna. Utgångarna på dosans övre rad motsvarar, räknat från vänster - vänster återfjädrande brytare uppe, vänster återfjädrande brytare nere, mystisk mittenutgång, höger återfjädrande brytare uppe, höger återfjädrande brytare nere