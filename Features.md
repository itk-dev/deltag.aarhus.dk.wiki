# Feature ‐ Dialog


## Features

* Nye indholdstyper:
  * Dialog
  * Dialogforslag

* Nye paragraffer:
  * "Aktuelt i projektet" på Indholdstypen: projekt
  * "Accordion" på Indholdstyperne: projekt, dialog, oversigtsside, statisk side, begivenhed

* Ny rolle:
  * Dialogredaktør


## Beskrivelse

* Dialog
  * Dialogredaktører kan konfigurere hvordan dialogforslag skal opføre sig.
    * Hvorvidt oprettelse af dialogforslag er muligt for anonyme brugere eller forbeholdt redaktører.
    * Hvorvidt brugere kan oprette billede på dialogforslag.
    * Hvorvidt brugere kan vælge lokation på dialogforslag.
    * Hvilke kategorier der skal være tilgængelige på dialogforslag.
  * Dialogredaktører kan oprette paragraffer til visning af dialog.
  * Ved valg a flere billeder i feltet "Top billeder" startes en karousel.
  * En dialog kan ligesom andet indhold kategoriseres på Afdeling, Type og Område. Disse kategorier kan anvendes til adgangsbegrænsning og kategorisering i nyhedsbreve og på sitet generelt.  
  * Listen af forslag på en dialog kan filtreres på kategori og sorteres på likes/antal kommentarer/seneste forslag.
  * Dialogredaktører kan tilgå og redigere Dialoger fra backend "Manage / Indhold / Indhold".

* Dialogforslag
  * Anonyme brugere kan oprette dialogforslag til en dialog hvis en redaktør har aktiveret "Åben for offentligheden" på dialog.
  * Dialogredaktører kan tilgå og redigere Dialogerforslag og svar fra backend "Manage / Indhold / Dialogforslag".
  * Anonyme brugere kan like et forslag eller et svar. Dette like gemmes som en cookie i brugerens browser.
  * Anonyme brugere kan kommentere på forslag.
  * Dialogredaktører kan eksportere alle eller nogle, dialogforslag og kommentarer til .csv og .xlsx.
  * Dialogrekatører kan afpublisere eller slette dialogforslag og kommentarer.
* Projekter
  * Dialogredaktører kan promovere specifikke dialoger i paragraffen : "Aktuelt i projektet".

## Andet

[Designoplæg i Figma](https://www.figma.com/proto/r00OwaJdSLc6P9Eh1LorK3/-deltag.aarhus.dk--Website-design?page-id=3214%3A22194&node-id=3215-4719&p=f&viewport=668%2C283%2C0.17&t=AP4CBqMPmxURON4Z-1&scaling=min-zoom&content-scaling=fixed)

# Feature ‐ Afgørelse

## Features

* Nye indholdstype:
  * Afgørelse

* Ny rolle:
  * Afgørelsesredaktør

## Beskrivelse

* Afgørelser
  * Afgørelsesredaktører kan oprette redigere og slette afgørelser.
  * Afgørelser kan kategoriseres på Afdeling, Type og Område. Disse kategorier kan anvendes til adgangsbegrænsning og kategorisering i nyhedsbreve og på sitet generelt.
  * Der kan knyttes filer til en afgørelse.
  * Afgørelser kan sættes til enten "Vedtaget" eller "Afvist".
  * Afgørelser har et dato felt til at angive hvornår afgørelsen blev truffet.
  * Afgørelsesredaktører kan referere til andet relateret indhold på sitet, eksempelvis: borgermøder, projekter og høringer.
     * Hvis der refereres til en høring vil det på høringen fremgår at der er truffet en afgørelse og hvornår.


## Andet

[Designoplæg i Figma](https://www.figma.com/proto/r00OwaJdSLc6P9Eh1LorK3/-deltag.aarhus.dk--Website-design?node-id=3851-22051&p=f&t=tjOk1a7GagHwmbNT-0&scaling=min-zoom&content-scaling=fixed&page-id=3851%3A21153)

# Feature ‐ Aktivitet

## Features

* Nye indholdstype:
  * Forløb
* Ny kategori:
  * Aktivitetstype

## Beskrivelse
  * Forløb og begivenhed samles under hovedmenupunktet aktiviteter.
  * Ved oprettelse af en ny aktivitet kan man vælge om det skal være en begivenhed med mulighed tilmeldinger, tilknytning af billetsystem og tilknytning af adresse eller et forløb som repræsenterer en periode eksempelvis i et projekt et sted i byen hvor der skal afvikles en række aktiviteter.
  * Der kan knyttes til og fra dato/tidspunkt på et forløb, og der kan angives location og adresse.
  * Både forløb og begivenheder kan kategoriseres i kategorien aktivitetstype, eksempler kan være Borgermøde, Guidet tour, Debat. Aktivitetsredaktører kan oprette nye aktivitetstyper på taksonomi siden. (Link fra aktivteten, under valg af aktivitetstype)
  * Begivenheder og forløb fremgår begge i nyhedsbrevet
  * Kun begivenheder understøtter tilknytning til pretix - Billetsystem

### Ændringer
  * Visning af begivenheder er lagt om til at følge den nye designlinje, så hele aktivitetsmodulet (Begivenheder og forløb) bevarer en visuel sammenhæng.
  * For at oprette en ny begivenhed/borgermøde skal man nu vælge "Opret aktivitet" og derefter vælge Begivenhed.
  * Nye begivenheder anvender ikke længere felterne "Beskrivelse", "Kontakt" og "Email". Istedet skal redaktøren tilføje en "Indholdsblok" af typen "Tekst" for simpelt tekstområde eller "Tekst + Aside" for tekstområde og Contact information. Herved bevares redaktionel konsistens på tværs af systemet. Gamle begivenheder forbliver uændret.
  * Aktivitetsredakører kan oprette nye "Aside elementer" fra Indholdsliste -> Brugerdefineret blokbibliotek -> Tilføj indholdsblok

## Andet

[Designoplæg i Figma](https://www.figma.com/proto/r00OwaJdSLc6P9Eh1LorK3/-deltag.aarhus.dk--Website-design?node-id=4375-22267&t=klqMvfzpqyEThfHf-0&scaling=min-zoom&content-scaling=fixed&page-id=3995%3A3505)
