# ZEUS — Sistem de descurajare ultrasonică, dual-canal

![ZEUS Horn](docs/assets/zeus-horn-logo.svg)

**ZEUS** este un produs hardware/software dezvoltat de Stochian IT Service, construit în jurul unei unități ESP32 cu două canale independente și două traductoare piezo.

> **Stadiul publicării:** repository-ul conține documentație și materiale publice selectate. Firmware-ul este în audit și nu este încă publicat. Codul cloud, API-ul și integrarea NetManager rămân proprietare și sunt excluse intenționat.

## Control local, direct din ESP32

Un avantaj important al ZEUS este că interfața web de control este găzduită chiar de ESP32. Utilizatorul se poate conecta de pe telefon, tabletă sau calculator folosind un browser obișnuit, fără să instaleze aplicația Android și fără să aibă acces la internet, atât timp cât dispozitivul și terminalul utilizatorului sunt conectate la aceeași rețea locală.

Interfața locală oferă control, grafice și monitorizare, reglaje și diagnostic. Dacă rețeaua Wi-Fi configurată nu este disponibilă, firmware-ul include un mod de provisionare prin punct de acces și captive portal, pentru configurarea rețelei la instalare. Vezi [Ghidul de control local](docs/LOCAL_CONTROL.md).

## Demo funcțional

**[Deschide demo-ul ZEUS](https://gate.kz.ro/zeus_demo.php)**

Demo-ul prezintă o unitate ZEUS fizică, aflată în funcționare, nu doar o simulare de interfață. Valorile live sunt raportate de echipamentul demonstrativ atunci când acesta este conectat; interfața poate trece la date demonstrative dacă unitatea nu este disponibilă.

Pentru protecția proprietarului și a infrastructurii, nu publicăm capturi cu date de contact, coordonate exacte, IP-uri, Gate ID sau tokenuri. Serviciile de monitorizare la distanță rămân operate separat de producător.

## Componentele produsului

- **Zeus Horn Driver** — unitate de control ESP32.
- **Două canale de emisie** — comandă independentă pentru două traductoare piezo.
- **Interfață web locală** — servită direct de ESP32, accesibilă din browser.
- **Zeus Control** — aplicație Android opțională pentru monitorizare și comenzi prin serviciile producătorului.
- **Monitorizare la distanță** — funcție opțională, furnizată prin infrastructura privată a producătorului.

## Funcții documentate

- Două canale independente (CH1/CH2).
- Moduri dual-canal și reglaj de frecvență.
- Profile și variație configurabilă a frecvenței.
- Program orar și Quiet Hours.
- Monitorizare temperatură și tensiune.
- Grafice, diagnostic local și actualizare firmware OTA.

## Documentație

- [Prezentare produs](docs/PRODUCT_OVERVIEW.md)
- [Control local fără internet](docs/LOCAL_CONTROL.md)
- [Integrare Home Assistant](docs/HOME_ASSISTANT.md)
- [Demo-ul real](docs/DEMO.md)
- [Specificații documentate](docs/SPECIFICATIONS.md)
- [Arhitectură publică](docs/ARCHITECTURE.md)
- [Instalare și siguranță](docs/SAFETY.md)
- [Politica de securitate/publicare](SECURITY.md)
- [Starea publicării și licențierii](PUBLICATION_STATUS.md)

## Ce nu este inclus în acest repository

Pentru a proteja infrastructura și clienții, nu publicăm:
- API-ul cloud, codul serverului și integrarea NetManager;
- codul hărții flotei și identificatorii dispozitivelor;
- endpoint-uri private, URL-uri interne, IP-uri, tokenuri sau configurații de producție;
- aplicația Android în forma actuală, până la separarea de serviciile cloud private;
- fișiere firmware binare, chei de semnare sau scheme complete de fabricație.

## Versiuni și surse

Manualul primit descrie firmware-ul v1.8.1 și aplicația Android 2.0. Sursele ESPHome furnizate pentru audit includ și configurația v1.8.7. Documentația tehnică va fi aliniată la versiunea care trece verificările de securitate și testele pe hardware.

## Licență

Licența software este în curs de stabilire după auditul surselor, al dependențelor și al drepturilor asupra componentelor. **Până la publicarea unui fișier LICENSE, nu presupuneți că repository-ul acordă dreptul de reutilizare, modificare sau comercializare.**

## Autor și contribuții

Proiect și produs: **Stochian IT Service**. Pregătirea documentației a beneficiat de asistență AI prin ChatGPT; această mențiune nu implică proprietate comună, certificare sau susținere comercială din partea OpenAI.

Pentru reguli de publicare și raportarea problemelor, consultați [SECURITY.md](SECURITY.md).
