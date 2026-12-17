# ZEUS — Specificații documentate

Sursă principală: „ZEUS — Manual de instalare și utilizare”, Stochian IT Service, ediția iulie 2026. Configurația firmware v1.8.7 a fost furnizată separat și se află în audit. Valorile de mai jos sunt specificații declarate în materialele furnizate, nu rezultate de laborator validate independent.

| Parametru | Valoare documentată |
|---|---|
| Unitate de comandă | ESP32, placă revizia r3.1 |
| Firmware din manual | Zeus Horn Driver v1.8.1 |
| Firmware cel mai nou furnizat pentru audit | v1.8.7 |
| Canale | 2 independente (CH1 și CH2) |
| Ieșiri de control | GPIO26 / GPIO25 |
| Etaj de putere descris | MOSFET AOD4184, unul pe canal |
| Domeniu de frecvență documentat | 100 Hz – 30.000 Hz |
| Putere globală | 5% – 100% |
| Volum pe canal | 0% – 100% |
| Offset frecvență/canal | −5000 Hz … +5000 Hz |
| Mod dual-canal | Contrafază, defazaj 90°, benzi separate |
| Jitter | 0–1000 |
| Senzor termic | DS18B20, GPIO32 |
| Monitorizare VCC | Intrare analogică GPIO34 |
| Alimentare | 12 V DC |
| Rețea | Wi-Fi 2,4 GHz |
| Sincronizare timp | SNTP |
| Actualizare | OTA prin interfața web locală |

## Profile și limitări

Manualul enumeră profile pentru Șoareci, Rozătoare, Șobolani, Cârtiță, Câine, Pisică, Vulpe, Păsări, Șerpi, Gândaci, Păianjeni, Raton, Lilieci și Terapie.

Unele profile sunt în domeniul audibil. Manualul avertizează asupra expunerii persoanelor și animalelor de companie și precizează că sistemul este o măsură de descurajare, nu un mijloc de eliminare.

## Note de verificare

- Valorile trebuie confruntate cu revizia fizică a plăcii și cu versiunea firmware instalată.
- Nu publicăm scheme electrice complete, layout PCB sau detalii de fabricație în această etapă.
- Eficacitatea asupra speciilor nu este validată prin acest document.
- Respectați legislația și cerințele locale privind zgomotul și protecția animalelor.
