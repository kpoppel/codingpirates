2 spil baseret på microbits og en vindmølle.

Generatoren på en lille vindmølle tilsluttes GND og Analog 0 på en microbit 
Til denne microbit benyttes koden fra radio-sender.txt. Dette javascript kan pastes ind i makecode.
Denne vil sende det analog input i størrelsen 0-9 via radioen kanal 85.

Spil 1:
Spil 1 er et lige ulige spil. De 2 knapper på en microbit benytte til at vælge om tallet er lige eller ulige.
Spillet modtager tallene 0-9 fra vindmølle microbit'en via radio. 
Spile kode: "lige ulige.txt" Dette javascript kan pastes ind i makecode.

Spil 2:
Spil 2 er et webbaseret javascript spil. Som spil 1 modtages data fra vindmøllen, men det bruger også tilt funktionen på et microbit.
spil 2 benytter microbitspil2.txt på en microbit, som efterfølgende skal være forbundet med USB til en PC, hvor MitSpil2.html skal være startet i en browser (chrome eller edge)
Baren i bunden af spil 2 ændre størrelse afhængig af vindmøllens hastighed. Baren flytter sig højre/venstre ved tilt af microbitten. 
Det er vigtigt at microbitten har en ny nok software for et WEBUSB virker. Sørg også for at ikke er andre ting på maskinen der har fat i WEBUSB fx makecode. 

God fornøjelse.