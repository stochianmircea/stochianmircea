# ZEUS — Prezentare produs

ZEUS este un sistem fizic de descurajare acustică, cu două canale independente, construit în jurul unui controler ESP32 și a două traductoare piezo. Unitatea demonstrativă prezentată public este un echipament real, conectat și capabil să transmită telemetrie live către interfața demo.

## Componentele principale

- Unitate electronică de control ESP32.
- Două etaje de comandă pentru canalele CH1 și CH2.
- Două traductoare piezo/horn.
- Senzor de temperatură pentru supravegherea etajului de putere.
- Măsurarea tensiunii de alimentare.
- Interfață web locală găzduită de ESP32.

## Control local independent de internet

Interfața web este livrată direct de firmware-ul ESP32. Pentru utilizarea locală, utilizatorul deschide adresa IP locală a unității într-un browser de pe telefon, tabletă sau calculator conectat la aceeași rețea Wi-Fi. Nu este necesară aplicația Android, conectarea la cloud sau o conexiune la internet pentru controlul local.

Interfața locală include panouri de control, grafice, starea senzorilor, reglaje și instrumente de diagnostic. Pentru prima configurare, firmware-ul include un punct de acces de provisionare și captive portal, folosite pentru conectarea dispozitivului la Wi-Fi-ul locației.

**Notă:** controlul local nu depinde de internet, dar funcțiile care au nevoie de ora exactă (de exemplu programările orare) au nevoie de un ceas valid. Într-o instalare fără internet, trebuie asigurată o sursă de timp locală sau verificată funcționarea programării în condițiile respective.

## Utilizare și operare

Sistemul permite selectarea profilurilor documentate, reglarea parametrilor de emisie și programarea intervalelor de funcționare. Funcțiile de monitorizare la distanță sunt opționale și sunt livrate prin infrastructura separată a producătorului.

## Demonstrație live

Demo-ul public este disponibil la [gate.kz.ro/zeus_demo.php](https://gate.kz.ro/zeus_demo.php). În modul live, pagina preia valori raportate de unitatea demonstrativă reală. Când echipamentul nu este online, interfața poate afișa date demonstrative; starea live trebuie identificată vizibil în pagina demo.

## Materiale vizuale

Logo-ul ZEUS din repository este un element vectorial de identitate vizuală. Randările generate AI sunt conceptuale și nu trebuie interpretate ca fotografii ale produsului sau ca documentație de fabricație. Fotografiile reale ale exteriorului și interiorului vor fi adăugate numai după verificarea lor și eliminarea datelor private.

## Limitări

Efectul depinde de specie, mediu, obstacole și condițiile de instalare. ZEUS este descris ca sistem de descurajare; nu garantează eliminarea animalelor și nu înlocuiește metodele legale și sigure de gestionare a dăunătorilor.
