# ZEUS — Specificații documentate

Sursă: „ZEUS — Manual de instalare și utilizare”, Stochian IT Service, ediția iulie 2026, în special paginile 3–6 și 17–18. Valorile de mai jos sunt prezentate ca specificații declarate în manual, nu ca rezultate de laborator verificate independent.

| Parametru | Valoare documentată |
|---|---|
| Unitate de comandă | ESP32, revizia plăcii r3.1 |
| Firmware | Zeus Horn Driver v1.8.1 |
| Canale | 2 independente (CH1 și CH2) |
| Ieșiri | GPIO26 / GPIO25 |
| Etaj de putere | MOSFET AOD4184, câte unul pe canal |
| Domeniu de frecvență | 100 Hz – 30.000 Hz |
| Putere globală | 5% – 100% |
| Volum pe canal | 0% – 100% |
| Offset frecvență/canal | −5000 Hz … +5000 Hz |
| Mod dual-canal | Contrafază, defazaj 90°, benzi separate |
| Jitter | 0–1000 |
| Senzor termic | DS18B20, GPIO32 |
| Monitorizare VCC | Intrare analogică GPIO34 |
| Alimentare | 12 V DC |
| Rețea | Wi-Fi 2,4 GHz |
| Sincronizare | SNTP |
| Actualizare | OTA prin interfața web locală |

## Profile biologice documentate

Manualul enumeră 14 profile: Șoareci, Rozătoare, Șobolani, Cârtiță, Câine, Pisică, Vulpe, Păsări, Șerpi, Gândaci, Păianjeni, Raton, Lilieci și Terapie. Benzile și frecvențele implicite se găsesc în tabelul din capitolul 9.1, pagina 17 din manual.

Unele profile sunt în domeniul audibil. Manualul avertizează explicit asupra expunerii persoanelor și animalelor de companie și precizează că sistemul este o măsură de descurajare, nu un mijloc de eliminare. Consultați instrucțiunile de siguranță înainte de utilizare.

## Limitări ale documentației publice

- Nu sunt incluse aici scheme electrice complete, valori de calibrare sau fișiere firmware.
- Specificațiile hardware trebuie confruntate cu revizia fizică a plăcii.
- Eficacitatea asupra speciilor nu este validată prin acest README.
- Respectați legislația și cerințele locale privind zgomotul și protecția animalelor.
