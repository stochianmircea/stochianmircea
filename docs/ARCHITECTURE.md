# Arhitectura ZEUS

Conform manualului de instalare și utilizare, ediția iulie 2026.

## Componente și flux

1. **Unitatea ZEUS (ESP32)** rulează firmware-ul Zeus Horn Driver și gestionează cele două canale, senzorii, protecțiile și conectivitatea Wi-Fi.
2. **Portalul cloud (`gate.kz.ro`)** primește rapoarte periodice de stare (beacon) și retransmite comenzi autorizate către unitate.
3. **Zeus Control (Android)** autentifică utilizatorul cu Gate Device ID și Gate Token și oferă monitorizare și comenzi de la distanță.
4. **Interfața web locală** oferă configurare și service în rețeaua locală, inclusiv diagnostic și OTA.
5. **Zeus Fleet** oferă o vedere geografică centralizată a dispozitivelor și a stării de conectare.
6. **Public Demo** prezintă public starea unei unități demonstrative.

## Principiu de securitate

Gate Token este o parolă asociată dispozitivului. Nu trebuie inclus în repository, capturi publice, loguri sau exemple. Pentru distribuție, folosiți valori fictive în exemple și variabile de mediu/configurări locale pentru secrete.

## Componente software

| Componentă | Stare în acest repository |
|---|---|
| Firmware ESP32 | Documentat; codul sursă nu a fost încă încărcat |
| API/cloud beacon și state | Documentat; codul sursă nu a fost încă încărcat |
| Portal/harta flotei | Prezentat prin capturi; sursa nu a fost încă încărcată |
| Dashboard demo | Prezentat prin captură și URL; sursa nu a fost încă încărcată |
| Android Zeus Control | Documentat; codul sursă nu a fost încă încărcat |
| Manual PDF | Sursă de documentare primită; publicarea PDF-ului va necesita revizie pentru date sensibile |

Această pagină descrie arhitectura din manual, nu susține că implementarea fiecărui serviciu a fost auditată.
