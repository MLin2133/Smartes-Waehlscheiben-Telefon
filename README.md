# ☎️ Smartes Wählscheiben-Telefon Pro (ESP8266)

Verwandle ein klassisches Wählscheibentelefon (z. B. FeTAp 611 / 791 oder W48) unsichtbar in ein modernes Smart-Home- & VoIP-Telefon! Ein im Gehäuse verbauter **ESP8266 (Wemos D1 Mini)** wertet die Impulse der Wählscheibe (**IWV**) aus, wandelt sie per **DIY-DTMF-Generator (2-Pin-RC-Mischer)** in echte Mehrfrequenzwahl-Töne (**MFV**) für die FRITZ!Box um, steuert die **originalen mechanischen Messingglocken** an, löst **Smart-Home-Webhooks** aus und bietet ein passwortgeschütztes **Web-Dashboard** samt **ntfy-Push-Mitteilungen**.

---

## ✨ Features

* **IWV-zu-MFV (DTMF) Konverter im DIY-Stil:** Erkennt die gewählten Ziffern (`0–9`) der mechanischen Wählscheibe entprellt per Interrupt und erzeugt über **zwei PWM-Pins + passives RC-Filter** saubere DTMF-Doppeltöne, die über einen `600 Ω : 600 Ω` Leitungsübertrager direkt an einer FRITZ!Box oder Telefonanlage funktionieren – ganz ohne Spezial-IC (`HT9200A`/`MT8880`).
* **Smart-Home-Kurzwahlen (Telefonbuch):** Verwalte im Web-Dashboard bis zu 8 frei konfigurierbare Kurzwahlen (z. B. `1` = *Wohnzimmer-Licht*, `2` = *Rollladen*, `9` = *„Essen ist fertig!“*-Push). Beim Wählen einer Kurzwahl sendet der ESP8266 einen HTTP-Webhook (für **Home Assistant**, **ioBroker**, **Shelly** etc.) und/oder eine Push-Benachrichtigung.
* **Echte mechanische Glocke (Wecker, Timer & Türklingel-API):** Über eine kompakte H-Brücke (`L298N` / `DRV8833`) lässt der ESP8266 die originalen Messingglocken im Telefon läuten – wahlweise als **Wecker/Timer** im Dashboard, per **Smart-Home-API** (`/api/ring` – ideal für smarte Türklingeln!) oder per **Klingel-Test-Button**.
* **PIN-Kindersicherung (Telefon-Sperre):** Sperre das Telefon per Klick im Web-Dashboard oder per Kurzwahl. Im gesperrten Zustand wird jeder Wählversuch blockiert, mit einer Push-Warnung gemeldet und erst nach Eingabe deiner **4-stelligen PIN** an der Wählscheibe wieder freigegeben.
* **Live-Status, Anrufliste & CSV-Export:** Das Web-Dashboard (`http://telefon.local`) zeigt live an, ob der Hörer abgehoben oder aufgelegt ist, welche Nummer gerade gewählt wird und protokolliert die letzten 10 Wählvorgänge samt **CSV-/Excel-Export** (`telefon_historie.csv`).
* **Zero-Hardcode Setup & JSON-Backup:** Alle Zugangsdaten, Admin-/OTA-Passwort, Entsperr-PIN, Kurzwahlen und `ntfy`-Push-Daten werden bequem über einen Einrichtungs-Assistenten im Browser konfiguriert und lassen sich komplett als JSON-Backup (`telefon_pro_backup.json`) sichern und wiederherstellen.
* **Kabellose Firmware-Updates (OTA & Browser):** Direkter `.bin`-Firmware-Upload im entsperrten Web-Dashboard, klassisches **ArduinoOTA** über die Arduino IDE sowie eine direkt im Browser abrufbare Bedienungsanleitung (`/anleitung`).

---

## ❓ FAQ: Umbau der alten Telefon-Hardware (FeTAp 611 / 791 / W48)

### Wie weit muss ich die alte Technik aus dem Telefon ausbauen?
**Fast gar nicht – die originale Sprechkreis-Platine bleibt komplett erhalten!** Du trennst lediglich drei Baugruppen von der alten Platine ab, damit sie potenzialfrei an den Wemos D1 Mini angeschlossen werden können:
1. **Wählscheibe (`nsi` Impuls & `nsa` Arbeitskontakt):** Von der alten Telefonplatine abklemmen (bzw. interne Drahtbrücken entfernen) und direkt potenzialfrei an **`D5` / `D6` gegen `G` (GND)** anschließen.
2. **Gabelumschalter (1 Kontaktpaar):** Einen Schließer-/Öffnerkontakt des Gabelumschalters vom alten Stromkreis trennen und potenzialfrei an **`D7` gegen `G` (GND)** anschließen.
3. **Mechanischer Wecker (Glockenspule):** Beide Drähte der Glockenspule von der alten Platine (und vom alten `1 µF` Weckerkondensator) abklemmen und direkt an **`OUT1` / `OUT2` der H-Brücke (`L298N` / `DRV8833`, `12V`)** anschließen.

### Wo werden Mikrofon und Hörkapsel (Lautsprecher) angeschlossen?
**Mikrofon und Hörkapsel bleiben genau dort angeschlossen, wo sie im Originaltelefon schon sind!**
* Die **originale Sprechkreis-Platine** im Telefon (inkl. Gabelübertrager) übernimmt weiterhin komplett die Sprachübertragung zwischen Hörer und der `a/b`-Leitung der FRITZ!Box (`FON 1` / `FON 2`).
* Die Adern **`a` und `b` vom TAE-Stecker** werden über den Schließerkontakt des **Leitungs-Relais (`D4`)** an die **Klemmen `La` und `Lb` der alten Telefonplatine** geführt. Sobald das Relais beim Abheben anzieht, fließt der Schleifenstrom der FRITZ!Box durch den Hörer und Mikrofon sowie Hörkapsel funktionieren sofort.
* Die **Sekundärseite des `600 Ω : 600 Ω` Übertragers** wird über einen **ungepolten Folienkondensator (`1 µF / 100 V`)** parallel auf `La` und `Lb` geklemmt, um die DTMF-Wähltöne galvanisch getrennt in die Leitung einzuspeisen.

---

## 🛠️ Benötigte Hardware & Schaltplan

### Hardware (passt komplett ins Telefongehäuse)
* **Wemos D1 Mini (ESP8266, 4 MB Flash)**
* **Leitungsübertrager `600 Ω : 600 Ω`** (z. B. `EI-14` Audiotransformator zur galvanischen Trennung von der Telefonleitung)
* **5V-Relais-Modul (1-Kanal, optoentkoppelt)** (zum Belegen/Trennen der `a/b`-Amtsleitung)
* **H-Brücken-Motortreiber (`DRV8833` oder `L298N`)** (zum Ansteuern der mechanischen Telefon-Glocke mit 20–25 Hz Wechselimpulsen)
* **DIY-DTMF-Mischer (Bauteile für ca. 0,50 €):**
  * `2× Widerstand 10 kΩ`
  * `1× Keramikkondensator 100 nF`
  * `2× Folien-/Elko-Kondensator 1 µF` (Audio-Auskopplung & Leitungsschutz)
* **1× AC-Optokoppler** (LTV-814 oder PC817 mit antiparalleler 1N4148-Diode) + 1× 10 kΩ / 1 W Widerstand + 1× 1 µF / 100 V Folienkondensator (für eingehende Anruferkennung)
* **12V DC Netzteil + 12V-auf-5V Step-Down-Wandler** (inkl. **`470 µF / 16V`** Elektrolytkondensator am 5V-Ausgang als Puffer für Glocke & Relais)
* *(Optional)* **DFPlayer Mini + MicroSD-Karte** für echte Sprachansagen, Wählton oder Internet-Zeitansage in der Hörermuschel

### Pin-Belegung (Wemos D1 Mini)

| Bauteil | Pin am Bauteil | Wemos D1 Mini Pin | Hinweis / Besonderheit |
| :--- | :--- | :--- | :--- |
| **Wählscheibe (IWV)** | `nsi` (Impulskontakt) | `D5` (GPIO 14) | `INPUT_PULLUP`, anderer Pol an `G` (GND) |
| **Wählscheibe (IWV)** | `nsa` (Arbeitskontakt) | `D6` (GPIO 12) | `INPUT_PULLUP`, Hardware-Freigabe während Wahlvorgang (schließt nach `G`) |
| **Gabelumschalter** | Hörer-Kontakt | `D7` (GPIO 13) | `INPUT_PULLUP`, abgehoben = Verbindung zu `G` |
| **DIY-DTMF Mischer** | Low-Freq (`697–941 Hz`) | `D1` (GPIO 5) | Über `10 kΩ` an Mischpunkt (`100 nF` gegen `G`) |
| **DIY-DTMF Mischer** | High-Freq (`1209–1477 Hz`) | `D2` (GPIO 4) | Über `10 kΩ` an Mischpunkt → `1 µF` → `600Ω` Übertrager |
| **Leitungs-Relais** | `IN` (Hook-Relais) | `D4` (GPIO 2) | Schaltet Übertrager an `a/b`-Leitung (FRITZ!Box) |
| **Glocken-Treiber** | `IN1` / `IN2` | `D0` (GPIO 16) / `D3` (GPIO 0) | Steuert H-Brücke (`DRV8833`/`L298N`) für Glockenspule |
| **Anruferkennung (Opto)** | Kollektor / Emitter | `RX` (GPIO 3) / `G` | `INPUT_PULLUP`, `25 Hz` Rufsignal über `1 µF/100V` + `10 kΩ` |
| **DFPlayer Mini *(opt.)*** | `RX` / `TX` | `TX` (GPIO 1) / `RX` (GPIO 3) | Bei USB-Upload kurz abziehen; `1 kΩ` in `RX`-Leitung |

![Anschlussplan Smartes Wählscheiben-Telefon Pro](Anschlussplan.svg)

![Umbauplan alte Telefon-Hardware](Umbau_Alte_Hardware.svg)

![Umbauplan alte Telefon-Hardware](Stromversorgung.svg)

### Aufbau des DIY-DTMF-Mischers (Methode A)
```text
Wemos D1 (Low-Frequenz)  o---[ 10 kΩ ]---+
                                         |
Wemos D2 (High-Frequenz) o---[ 10 kΩ ]---+---o---||---o  600Ω Übertrager (Primär)
                                         |      1 µF
                                        === 100 nF
                                         |
                                        GND
```

FRITZ!Box (a) o---[ 1 µF / 100V ]---[ 10 kΩ / 1W ]---+---o LTV-814 Pin 1 (AC)
                                                     |
                                                (1N4148 antiparallel bei PC817)
                                                     |
FRITZ!Box (b) o--------------------------------------+---o LTV-814 Pin 2 (AC)

Wemos RX (GPIO 3) o--------------------------------------o LTV-814 Pin 4 (Kollektor)
Wemos G (GND)     o--------------------------------------o LTV-814 Pin 3 (Emitter)
```

### Arduino-Bibliotheken
* `WiFiManager` (by tzapu)
* `ArduinoJson` (Version 7.x)

---

## 🚀 Installation & Ersteinrichtung

1. Öffne **`Smartes_Telefon_Pro.ino`** in der Arduino IDE (stelle sicher, dass **`anleitung.h`** im selben Ordner liegt) und lade den Sketch per USB auf den Wemos D1 Mini.
2. Verbinde dich nach dem Start mit dem offenen WLAN **`Telefon-Setup`** und hinterlege im Portal (`http://192.168.4.1`) dein 2,4-GHz-Heimnetz.
3. Öffne anschließend **`http://telefon.local`** im Browser und durchlaufe den **Ersteinrichtungs-Assistenten**:
   * **Admin- & OTA-Passwort** festlegen (mindestens 4 Zeichen)
   * **4-stellige Entsperr-PIN** (`0001–9999`) für die Wählscheiben-Kindersicherung wählen
   * **Betriebsmodus** festlegen (*Kombi: Kurzwahlen + DTMF*, *Nur DTMF für FRITZ!Box* oder *Nur Smart-Home*)
   * Optional: **`ntfy`-Kanal & -Server** für Push-Benachrichtigungen hinterlegen

---

## 🎛️ Bedienung am Telefon & im Browser

### Am Wählscheiben-Telefon
* **Normaler Anruf (DTMF-Modus):** Hörer abheben → das Leitungs-Relais schaltet den Übertrager auf die `a/b`-Leitung der FRITZ!Box (du hörst das gewohnte Freizeichen). Wähle die gewünschte Rufnummer (`1–9`, `10 Impulse = 0`). Nach jeder gewählten Ziffer erzeugt der ESP8266 automatisch den passenden **DTMF-Doppelton** über den 2-Pin-RC-Mischer.
* **Smart-Home-Kurzwahl auslösen:** Hebe den Hörer ab und wähle eine hinterlegte Kurzwahl (z. B. `1` bis `8`). Erkennt der ESP8266 nach einer kurzen Wahlpause (`1,8 Sekunden`) eine gespeicherte Kurzwahl, führt er sofort die hinterlegte **Webhook-URL** aus (z. B. Home Assistant, ioBroker, Shelly) und sendet auf Wunsch eine `ntfy`-Push-Nachricht.
* **Telefon entsperren (bei aktiver Kindersicherung):** Ist das Telefon gesperrt, bleibt die Amtsleitung getrennt. Wähle nach dem Abheben einfach deine **4-stellige PIN** an der Wählscheibe – das Telefon wird sofort wieder freigegeben.
* **Klingeln lassen (Wecker, Timer & Türklingel):** Bei einem abgelaufenen Timer, einer erreichten Weckzeit oder einem eingehenden HTTP-Aufruf (`http://telefon.local/api/ring?sec=4`) läutet die originale mechanische Glocke im klassischen Doppel-Rhythmus (außerhalb der Nachtruhe).

### Im Web-Dashboard (`http://telefon.local`)
* **Live-Status & Klingel-Steuerung:** Zeigt Datum & Uhrzeit, den aktuellen Hörer-Status (*Aufgelegt* / *Abgehoben*), die zuletzt gewählte Nummer, den Status der Kindersicherung sowie einen Direkt-Button **„Klingel testen (3s)“**.
* **Wecker & Kurzzeit-Timer:** Stelle einen Countdown in Minuten (z. B. `15 Min.` für den Tee/Ofen) oder eine feste Uhrzeit als Retro-Wecker – das Telefon klingelt pünktlich.
* **Anrufliste & CSV-Export:** Übersicht der letzten 10 gewählten Nummern und Kurzwahlen inklusive Zeitstempel und Excel-kompatiblem CSV-Download (`telefon_historie.csv`).
* **Einstellungen (Passwortgeschützt):**
  * **Telefonbuch / Kurzwahlen:** Bis zu 8 Kurzwahlen mit Name, Wählnummer, Webhook-URL (`http://...`) und Push-Option verwalten.
  * **Betriebsmodus & DTMF-Timing:** Umschalten zwischen *Kombi-Modus*, *Nur DTMF* und *Nur Smart-Home* sowie Anpassung der DTMF-Tonlänge (Standard: `90 ms`) und Wahlpause (Standard: `1800 ms`).
  * **Sicherheit, Relais, Glocke & Push:** Kindersicherung (`Sperre AN/AUS`), Relais-Logik (`Relais: Active-LOW / Active-HIGH`), 4-stellige Entsperr-PIN ändern, Klingel-Ton aktivieren/deaktivieren, `ntfy`-Kanal & -Server, Nachtruhe-Zeiten (Standard: `22–7 Uhr`) und NTP-Zeitserver anpassen.

  * **Wartung, Anleitung & OTA:** JSON-Backup speichern (`telefon_pro_backup.json`) & wiederherstellen, Admin-/OTA-Passwort ändern, WLAN zurücksetzen, Werkseinstellungen, ESP-Neustart, direktes `.bin`-Firmware-Update im Browser sowie vollständige Bedienungsanleitung (`/anleitung`).

---

## 🔄 Kabellose Firmware-Updates (OTA & Browser)

Künftige Updates lassen sich auf drei Wegen ohne Öffnen des Telefons einspielen:
1. **Direkt im Web-Dashboard:** In der Arduino IDE über **Sketch → Kompilierte Binärdatei exportieren** eine `.bin`-Datei erzeugen, im entsperrten Einstellungsbereich unten auf den blauen Button **„Firmware-Update“** klicken und die `.ino.bin`-Datei auswählen.
2. **Über die Arduino IDE (ArduinoOTA):** Unter **Werkzeuge → Port → Netzwerk-Ports** (`telefon @ lokale IP`) auswählen und direkt flashen (Passwort = dein Admin-/OTA-Passwort).
3. **Über das WiFiManager-Portal (`http://192.168.4.1`):** Falls der Hotspot `Telefon-Setup` aktiv ist, lässt sich dort unter **„Update“** ebenfalls eine `.bin`-Datei hochladen.

---

## 🔒 Datenschutz & Sicherheit

* Alle Zugangsdaten (WLAN, Admin-Passwort, PIN-Code, Webhooks, `ntfy`-Kanal) sowie deine Kurzwahlen und Anrufliste werden ausschließlich lokal im **EEPROM** deines ESP8266 gespeichert.
* Über den Button **„Einstellungen sichern“** kannst du deine gesamte Konfiguration jederzeit als `telefon_pro_backup.json` sichern und bei Bedarf wiederherstellen.

---

## ⚠️ Sicherheitshinweis & Haftungsausschluss

* **Galvanische Trennung zur Telefonleitung:** Schließe den ESP8266 **niemals direkt** an die `a/b`-Leitung einer FRITZ!Box oder Telefonanlage an! Verwende zwingend den **`600 Ω : 600 Ω` Leitungsübertrager**, das **Relais** und die **Koppelkondensatoren**, da auf analogen Telefonleitungen bis zu `48V DC` Speisespannung und `60V AC` Rufspannung anliegen.
* **Elektrische Sicherheit:** Achte beim Anschluss des `12V DC`-Netzteils, des Step-Down-Wandlers und der H-Brücke auf korrekte Polung und saubere Isolierung aller Leitungen im Metall-/Kunststoffgehäuse.
* **Nachbau auf eigene Gefahr:** Alle Schaltpläne, Quellcodes und Anleitungen dienen ausschließlich zu Bastel- und Informationszwecken. Installation und Betrieb erfolgen vollständig auf eigenes Risiko.
