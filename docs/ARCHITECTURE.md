# Arhitectura publică ZEUS

Această pagină descrie numai componentele care pot fi prezentate public. Implementarea cloud, serverele, API-ul și integrarea NetManager sunt proprietare și sunt excluse intenționat.

## Componente

1. **Unitatea ZEUS (ESP32)** rulează firmware-ul Zeus Horn Driver și gestionează canalele de emisie, senzorii, protecțiile și conectivitatea Wi-Fi.
2. **Interfața web locală ESP32** este servită de controler pe rețeaua locală. Se accesează prin browser și nu necesită APK sau conexiune la internet pentru controlul local.
3. **Provisioning Wi-Fi** — dacă rețeaua configurată nu este disponibilă, firmware-ul poate porni un punct de acces și captive portal pentru configurarea rețelei.
4. **Home Assistant** se poate conecta prin API-ul nativ ESPHome sau MQTT, pentru senzori, comenzi și automatizări locale. Firmware-ul declară și o sursă de timp Home Assistant de rezervă.
5. **Traductoarele piezo** sunt conectate pe două canale separate.
6. **Zeus Control (Android)** oferă o cale suplimentară de acces pentru utilizator. Aplicația nu este obligatorie pentru operarea locală de bază.
7. **Serviciile opționale de monitorizare la distanță** sunt operate separat de producător. Protocoalele, API-ul, stocarea, mecanismele de autentificare și administrarea flotei nu sunt publicate.
8. **Demo public** — prezintă funcționarea unei unități demonstrative fizice și poate afișa telemetria raportată de aceasta.

## Utilizare locală

Telefonul, tableta sau calculatorul se conectează la aceeași rețea locală ca unitatea ZEUS și deschide adresa IP locală a ESP32 în browser. În scenariul de provisionare, utilizatorul se conectează la punctul de acces al unității și folosește captive portal-ul pentru configurarea Wi-Fi.

Controlul local și cloud-ul sunt căi separate. Pierderea accesului la internet nu trebuie să împiedice accesul local atunci când rețeaua Wi-Fi locală și alimentarea unității sunt funcționale. Unele funcții dependente de ceas pot necesita o sursă de timp locală când internetul nu este disponibil.

## Separarea proiectului public de infrastructura privată

Repository-ul public poate conține documentația hardware la nivel aprobat, exemple firmware independente și materiale generale de utilizare. Nu va conține:
- codul platformei NetManager sau al serviciilor de backend;
- API-uri, contracte de payload, endpoint-uri ori credențiale de producție;
- baze de date, inventare de dispozitive, coordonate sau telemetrie a clienților;
- cod de administrare a flotei și mecanisme interne de comandă la distanță.

## Starea componentelor

| Componentă | Stare publicare |
|---|---|
| Documentație de produs și control local | Publicată în formă selectată |
| Logo vectorial ZEUS | Publicat |
| Demo fizic | Funcțional și disponibil public |
| Firmware ESP32 | În audit; nu este încă public |
| Integrare Home Assistant | Declarată în firmware; documentată, urmează capturi de validare |
| Aplicație Android | Opțională; exclusă temporar până la separarea de backend-ul privat |
| Cloud/API/NetManager | Proprietar; exclus din repository |
| Scheme PCB și detalii de fabricație | Necesită decizie separată de publicare |

Această pagină descrie arhitectura la nivel de produs, nu certifică securitatea sau eficacitatea tuturor implementărilor.
