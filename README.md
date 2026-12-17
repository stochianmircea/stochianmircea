# ZEUS — Dual-Channel Ultrasonic Deterrence System

[Română](#română) · [English](#english)

## Română

**ZEUS** este un sistem modular de descurajare acustică, proiectat în jurul unei unități ESP32 cu două canale independente. Proiectul include firmware-ul Zeus Horn Driver, aplicația Android Zeus Control, un portal cloud pentru monitorizare și comandă, harta centralizată a flotei și un panou demonstrativ public.

> Documentația publicată descrie configurația indicată în manualul clientului, ediția iulie 2026. Nu reprezintă o certificare de eficacitate biologică sau o certificare de conformitate.

### Componente

- **Zeus Horn Driver** — unitate ESP32, firmware documentat v1.8.1.
- **Zeus Control** — aplicație Android, versiunea documentată 2.0.
- **Portal cloud** — `gate.kz.ro`, beacon-uri de stare și relay de comenzi.
- **Zeus Fleet** — hartă centralizată cu starea unităților.
- **Public Demo** — interfață publică de prezentare a unei unități demo.

### Funcții documentate

- Două canale de emisie independente (CH1/CH2).
- Profiluri de țintă și baleiere de frecvență cu jitter configurabil.
- Moduri dual-canal: contrafază, defazaj 90° și benzi separate.
- Program orar, Quiet Hours și Auto Scan Profil.
- Monitorizare temperatură și tensiune, diagnostic și OTA.
- Monitorizare la distanță prin beacon și aplicația Android.

### Hardware documentat

- ESP32, placă revizia r3.1.
- Ieșiri de putere GPIO26 / GPIO25.
- Etaje MOSFET AOD4184 (unul per canal).
- DS18B20 pe GPIO32; monitorizare VCC pe GPIO34.
- Alimentare 12 V DC; Wi-Fi 2,4 GHz.

Consultați [specificațiile](docs/SPECIFICATIONS.md), [arhitectura](docs/ARCHITECTURE.md) și [siguranța/publicarea](SECURITY.md).

### Componente care urmează să fie adăugate

Acest repository începe ca pagină publică de proiect și documentație. Codul sursă real pentru firmware, portal/API, aplicația Android și instrumentele de build va fi adăugat după revizuirea surselor și eliminarea secretelor, datelor de acces și a configurațiilor private. Nu sunt incluse încă binare de firmware sau APK.

### Demo și portal

- Portal: https://gate.kz.ro/
- Demo public: https://gate.kz.ro/zeus_demo.php

Accesul la funcțiile private și la dispozitive necesită credențiale individuale. Nu publicați Gate Token, chei API sau identificatori de instalare.

### Manual

Manualul complet pentru client/instalator este în curs de pregătire pentru publicare într-o versiune publică, cu eventuale date sensibile eliminate.

## English

**ZEUS** is a modular dual-channel acoustic deterrence system built around an ESP32 controller. The documented system includes the Zeus Horn Driver firmware, Zeus Control Android application, a cloud portal, fleet map and a public demonstration dashboard.

The current public repository contains project documentation only. Firmware, backend/API, Android source and build assets will be added after source review and secret removal.

See [Specifications](docs/SPECIFICATIONS.md), [Architecture](docs/ARCHITECTURE.md) and [Security](SECURITY.md).

- Portal: https://gate.kz.ro/
- Public demo: https://gate.kz.ro/zeus_demo.php

**Important:** Do not publish device tokens, credentials, private API endpoints, signing keys or customer location data.
