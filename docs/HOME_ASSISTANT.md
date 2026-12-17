# ZEUS — Integrare Home Assistant

Firmware-ul ZEUS furnizat pentru audit este configurat pentru integrare cu Home Assistant prin mecanisme ESPHome. Home Assistant este o opțiune suplimentară de automatizare și monitorizare; interfața web locală găzduită de ESP32 rămâne disponibilă separat.

## Ce arată sursa firmware

Configurația ESPHome v1.8.7 include:

- API-ul nativ ESPHome cu criptare configurată printr-un secret local.
- Senzori ESPHome pentru temperatură, tensiune, semnal Wi-Fi, uptime, frecvențele CH1/CH2, puterea activă, ore de funcționare și cicluri termice.
- Entități de tip switch, number și select pentru comenzile și reglajele declarate în firmware.
- Client MQTT cu autentificare și discovery activat.
- Sursă de timp Home Assistant ca fallback atunci când sincronizarea SNTP nu este disponibilă.

Aceste elemente sunt prezente în sursa analizată. Lista efectivă de entități vizibile într-o instalare Home Assistant depinde de versiunea firmware, integrarea folosită și filtrarea entităților configurată.

## Variante de conectare

### 1. ESPHome Native API

1. Asigurați-vă că Home Assistant și ZEUS sunt în aceeași rețea locală.
2. Adăugați/discover dispozitivul prin integrarea ESPHome din Home Assistant.
3. Introduceți cheia de criptare API configurată pentru acel dispozitiv, dacă integrarea o solicită.
4. Verificați entitățile importate și păstrați doar entitățile necesare utilizatorului.
5. Testați comenzile și senzorii înainte de a crea automatizări.

Cheia API este un secret per dispozitiv. Nu o publicați în GitHub, capturi, exporturi sau exemple.

### 2. MQTT Discovery

Firmware-ul conține și configurație MQTT cu autentificare și discovery activat. Pentru această variantă, brokerul MQTT și integrarea MQTT din Home Assistant trebuie configurate separat. Folosiți un cont MQTT dedicat, cu permisiuni limitate la topicurile ZEUS necesare.

Nu activați simultan două căi de comandă fără să verificați dacă apar entități duplicate sau automatizări care trimit comenzi concurente.

## Sursa de timp din Home Assistant

Firmware-ul declară platforma Home Assistant ca sursă secundară de timp. Logica de programare încearcă mai întâi timpul SNTP, apoi timpul oferit de Home Assistant.

Asta permite folosirea programului orar și într-o rețea în care ESP32 nu poate ajunge la servere NTP publice, dacă Home Assistant este accesibil în LAN și ora sa este validă.

Dacă nu există nici SNTP valid, nici Home Assistant disponibil, programarea orară nu trebuie considerată sigur sincronizată. Verificați starea ceasului în diagnostic.

## Entități ce pot fi utile

În funcție de componenta ESPHome și de setările de expunere, pot fi utile:
- temperatură MOSFET și tensiune VCC;
- frecvența CH1 și CH2;
- putere activă, uptime, ore de funcționare și cicluri termice;
- starea emisiei și a sistemului;
- comanda MASTER, programarea și zilele active;
- profilul biologic și modul dual-canal;
- reglajele de putere, jitter, volum și program orar.

Nu toate entitățile sunt potrivite pentru utilizatorii obișnuiți. Păstrați comenzile de service și resetările într-un dashboard restricționat.

## Punct de securitate identificat în audit

În firmware-ul analizat, Gate Token este definit ca o entitate de tip text, cu mod de afișare password în interfața web locală. Afișarea mascată în browser nu garantează că valoarea este ascunsă față de API-uri, integrări sau stocarea locală.

**Până la remediere, nu expuneți entitatea Gate Token în Home Assistant sau MQTT și nu partajați backup-uri/exporturi HA care ar putea conține valoarea.** În varianta publică a firmware-ului, credențialele cloud trebuie separate de entitățile de control și tratate ca secrete, nu ca reglaje utilizator.

## Limitări

Acest ghid descrie integrarea declarată în sursa furnizată și comportamentul raportat de dezvoltator. Nu reprezintă un test independent al fiecărei versiuni Home Assistant/ESPHome. Capturile cu dashboard Home Assistant și testele de entități vor fi adăugate după verificarea unei instalări reale și redactarea datelor private.
