# ZEUS — Control local fără aplicație și fără internet

ZEUS include o interfață web găzduită direct de ESP32. Utilizatorul nu este obligat să instaleze APK-ul Zeus Control și nu are nevoie de serviciul cloud pentru comenzile locale.

## Scenariul 1 — Unitatea este conectată la Wi-Fi-ul locației

1. Conectați telefonul, tableta sau calculatorul la aceeași rețea Wi-Fi ca unitatea ZEUS.
2. Identificați adresa IP locală a unității din lista de clienți DHCP a routerului sau din informațiile locale disponibile.
3. Deschideți în browser adresa locală a dispozitivului (interfața web folosește portul HTTP configurat în firmware).
4. Autentificați-vă folosind contul și parola configurate de instalator.
5. Folosiți panourile și graficele locale pentru control, reglaje și diagnostic.

Nu este necesară conectarea la internet pentru accesul local, atât timp cât telefonul/calculatorul și ESP32 pot comunica în rețeaua locală.

## Scenariul 2 — Prima configurare / Wi-Fi indisponibil

Firmware-ul furnizat pentru audit include un mod de provisionare: dacă unitatea nu se poate conecta la rețeaua Wi-Fi configurată, poate porni propriul punct de acces și captive portal-ul pentru alegerea rețelei locației și introducerea parolei.

După configurarea Wi-Fi, conectați telefonul și unitatea în aceeași rețea și accesați interfața locală prin browser.

**Important pentru versiunea publică:** parola AP din configurația de dezvoltare este comună și nu trebuie reutilizată în firmware-ul public sau în echipamente comerciale. Înainte de publicare trebuie înlocuită cu un mecanism de provisionare cu parolă unică per dispozitiv sau cu o metodă echivalentă sigură.

## Ce funcționează local

Conform configurației firmware, interfața locală expune comenzile și stările definite în firmware: controlul emisiei, reglaje, grafice, senzori, diagnostic și operațiuni locale de service.

## Integrare Home Assistant

ZEUS poate fi integrat și în Home Assistant prin API-ul nativ ESPHome sau prin MQTT Discovery, în funcție de configurația instalată. Integrarea Home Assistant poate furniza și o sursă alternativă de timp pentru programare când SNTP nu este disponibil. Vezi [Ghidul Home Assistant](HOME_ASSISTANT.md). Nu expuneți Gate Token ca entitate HA/MQTT; această entitate este în curs de audit de securitate.

## Ce poate necesita servicii externe

- Monitorizarea din afara rețelei locale și funcțiile aplicației Android conectate la cloud.
- Raportarea centralizată a stării și vizualizarea în harta flotei.
- Actualizările sau notificările distribuite de infrastructura producătorului.
- Sincronizarea orei prin servere NTP publice, dacă nu este configurată o sursă locală.

Programarea orară poate necesita o sursă de timp validă. Pentru instalații complet offline, verificați sincronizarea și comportamentul ceasului înainte de a vă baza pe program.

## Recomandări de securitate

- Nu expuneți interfața web locală direct în internet prin port forwarding.
- Folosiți o parolă de administrator unică și puternică pentru fiecare echipament.
- Țineți unitatea într-o rețea Wi-Fi de încredere; limitați accesul la dispozitivele autorizate.
- Schimbați parola de provisionare comună din configurațiile de dezvoltare înainte de distribuție.
- Folosiți OTA numai cu fișiere firmware provenite dintr-o sursă verificată.
- Nu publicați secretele din `secrets.yaml`, cheile API/OTA sau credențialele Wi-Fi.
