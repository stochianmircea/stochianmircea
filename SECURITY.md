# Politica de securitate și publicare

Înainte de orice commit, eliminați sau înlocuiți:

- Gate Token, API keys, parole Wi-Fi, parole și conturi administrative;
- chei private, certificate private, chei de semnare și secrete de autentificare;
- identificatori reali de dispozitive dacă pot lega datele de un client sau de o locație;
- coordonate GPS, adrese, SSID-uri, IP-uri publice/private și MAC-uri ale clienților;
- URL-uri interne, endpoint-uri de administrare și dump-uri de baze de date;
- loguri care pot conține payload-uri de autentificare.

## Reguli

1. Nu încărcați firmware, APK sau artefacte binare până nu sunt revizuite pentru secrete și drepturi de distribuție.
2. Nu includeți date reale de client în capturi sau fișiere demonstrative.
3. Folosiți doar tokenuri fictive în exemple, de exemplu `GATE_TOKEN=REPLACE_WITH_DEVICE_TOKEN`.
4. Nu comiteți fișiere de configurare locale, exporturi de baze de date sau backup-uri.
5. Verificați istoricul Git pentru secrete înainte de publicare; ștergerea unui secret din versiunea curentă nu îl elimină din istoricul commiturilor.
6. Raportați vulnerabilitățile în privat proprietarului proiectului, nu prin issue public cu detalii exploatabile.

Dacă un secret a fost publicat accidental, revocați/rotiți-l imediat; nu presupuneți că ștergerea fișierului îl securizează.
