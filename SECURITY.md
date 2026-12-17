# Politica de securitate și publicare ZEUS

Acest repository este public. Tratați fiecare commit, inclusiv istoricul Git, ca informație accesibilă oricui.

## Nu publicați

- parole Wi-Fi, chei API, Gate Token sau alte date de autentificare;
- chei private, certificate private, chei OTA/API și fișiere de semnare;
- identificatori reali de dispozitive sau clienți, dacă permit corelarea cu o persoană ori locație;
- coordonate GPS, adrese, SSID-uri, IP-uri private/publice sau MAC-uri ale clienților;
- endpoint-uri private, URL-uri interne, cod cloud, API sau integrare NetManager;
- baze de date, exporturi, backup-uri, loguri sau capturi cu date de producție.

## Reguli de lucru

1. Revizuiți fiecare fișier înainte de commit și căutați parole, tokenuri, chei, adrese și identificatori.
2. Folosiți fișiere locale de secrete care sunt excluse din Git; nu puneți valorile reale în YAML sau în exemple.
3. Nu publicați APK-uri, firmware binar sau fișiere de semnare fără o verificare separată.
4. Nu includeți date reale ale clienților în capturi și documentație.
5. Verificați și istoricul Git; ștergerea unui secret din versiunea curentă nu îl elimină din commiturile vechi.
6. Dacă un secret ajunge accidental public, revocați-l/rotiți-l imediat.
7. Raportați vulnerabilitățile în privat proprietarului proiectului.

## Configurații ESPHome

Fișierul `secrets.yaml`, parolele AP de provisionare, credențialele API/OTA/web și brokerul MQTT nu trebuie comise. Folosiți parole unice per dispozitiv; nu folosiți o parolă comună pentru toate unitățile.
