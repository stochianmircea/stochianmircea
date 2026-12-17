# Arhitectura publică ZEUS

Această pagină descrie numai componentele care pot fi prezentate public. Implementarea cloud, serverele, API-ul și integrarea NetManager sunt proprietare și sunt excluse intenționat.

## Componente

1. **Unitatea ZEUS (ESP32)** rulează firmware-ul Zeus Horn Driver și gestionează canalele de emisie, senzorii, protecțiile și conectivitatea Wi-Fi.
2. **Interfața web locală** permite configurarea și service-ul în rețeaua locală, inclusiv monitorizare, diagnostic și actualizare firmware.
3. **Traductoarele piezo** sunt conectate pe două canale separate.
4. **Zeus Control (Android)** oferă interfața mobilă pentru utilizator. Implementarea actuală este legată de serviciile cloud private și nu este inclusă în această publicare.
5. **Serviciile opționale de monitorizare la distanță** sunt operate separat de producător. Protocoalele, API-ul, stocarea, mecanismele de autentificare și administrarea flotei nu sunt publicate.
6. **Demo public** — prezintă funcționarea unei unități demonstrative fizice și poate afișa telemetria raportată de aceasta.

## Separarea proiectului public de infrastructura privată

Repository-ul public poate conține documentația hardware la nivel aprobat, exemple firmware independente și materiale generale de utilizare. Nu va conține:
- codul platformei NetManager sau al serviciilor de backend;
- API-uri, contracte de payload, endpoint-uri ori credențiale de producție;
- baze de date, inventare de dispozitive, coordonate sau telemetrie a clienților;
- cod de administrare a flotei și mecanisme interne de comandă la distanță.

## Starea componentelor

| Componentă | Stare publicare |
|---|---|
| Documentație de produs | Publicată în formă selectată |
| Logo vectorial ZEUS | Publicat |
| Demo fizic | Funcțional și disponibil public |
| Firmware ESP32 | În audit; nu este încă public |
| Aplicație Android | Exclusă temporar; necesită separare de backend-ul privat |
| Cloud/API/NetManager | Proprietar; exclus din repository |
| Scheme PCB și detalii de fabricație | Necesită decizie separată de publicare |

Această pagină descrie arhitectura la nivel de produs, nu certifică securitatea sau eficacitatea tuturor implementărilor.
