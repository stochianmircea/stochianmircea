# ZEUS — Sistem de descurajare ultrasonică, dual-canal

![ZEUS Horn](docs/assets/zeus-horn-logo.png)

**ZEUS** este un proiect hardware/software dezvoltat de Stochian IT Service, construit în jurul unei unități ESP32 cu două canale independente și două traductoare piezo.

> **Stadiul publicării:** repository-ul conține momentan documentație și materiale de prezentare selectate. Codul firmware este în audit și nu este încă publicat. Integrarea cloud/NetManager și implementarea API rămân proprietare și nu fac parte din acest repository.

![Randare conceptuală ZEUS](docs/assets/zeus-product-concept.jpg)

*Randare AI conceptuală pentru prezentare; nu reprezintă fotografia echipamentului livrat și nici dispunerea reală a componentelor interne.*

## Componentele produsului

- **Zeus Horn Driver** — unitate de control ESP32.
- **Două canale de emisie** — comandă independentă pentru două traductoare piezo.
- **Interfață web locală** — configurare, operare, monitorizare și diagnostic în rețeaua locală.
- **Zeus Control** — aplicație Android pentru monitorizarea și comenzile utilizatorului.
- **Monitorizare la distanță** — funcție opțională oferită prin infrastructura privată a producătorului; implementarea serverului nu este publicată aici.

## Funcții documentate

- Două canale independente (CH1/CH2).
- Moduri dual-canal și reglaj de frecvență.
- Profile și variație configurabilă a frecvenței.
- Program orar și Quiet Hours.
- Monitorizare temperatură și tensiune.
- Diagnostic local și actualizare firmware OTA.

## Documentație

- [Prezentare produs](docs/PRODUCT_OVERVIEW.md)
- [Specificații documentate](docs/SPECIFICATIONS.md)
- [Arhitectură publică](docs/ARCHITECTURE.md)
- [Instalare și siguranță](docs/SAFETY.md)
- [Politica de securitate/publicare](SECURITY.md)
- [Starea publicării și licențierea](PUBLICATION_STATUS.md)

## Ce nu este inclus în acest repository

Pentru a proteja infrastructura și clienții, nu publicăm:
- API-ul cloud, codul serverului și integrarea NetManager;
- codul hărții flotei și identificatorii dispozitivelor;
- endpoint-uri private, URL-uri interne, IP-uri, tokenuri sau configurații de producție;
- aplicația Android în forma actuală, până la separarea de serviciile cloud private;
- fișiere firmware binare sau chei de semnare.

## Versiuni și surse

Manualul primit descrie firmware-ul v1.8.1 și aplicația Android 2.0. Sursele ESPHome furnizate pentru audit includ și configurația v1.8.7. Documentația va fi aliniată la versiunea care trece verificările tehnice și de securitate.

## Licență

Licența software este în curs de stabilire după auditul surselor, al dependențelor și al drepturilor asupra componentelor. **Până la publicarea unui fișier LICENSE, nu presupuneți că repository-ul acordă dreptul de reutilizare, modificare sau comercializare.**

## Autor și contribuții

Proiect și produs: **Stochian IT Service**. Pregătirea documentației a beneficiat de asistență AI prin ChatGPT; această mențiune nu implică proprietate comună, certificare sau susținere comercială din partea OpenAI.

Pentru reguli de publicare și raportarea problemelor, consultați [SECURITY.md](SECURITY.md).
