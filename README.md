# Anwesenheitserkennung mit UniFi + Hue + Astro

Dieses Projekt erkennt, wenn bestimmte Smartphones ins Heimnetzwerk einloggen, und schaltet automatisch eine Philips Hue Lampe auf 30 % Helligkeit ein – jedoch nur nach Sonnenuntergang (gesteuert über das Astro Binding).

---

## Inhaltsverzeichnis

1. [Voraussetzungen](#1-voraussetzungen)
2. [Bindings installieren](#2-bindings-installieren)
3. [UniFi Controller einrichten](#3-unifi-controller-einrichten)
   - 3.1 [Benutzer für OpenHAB anlegen](#31-benutzer-für-openhab-anlegen)
   - 3.2 [MAC-Adressen der Smartphones ermitteln](#32-mac-adressen-der-smartphones-ermitteln)
   - 3.3 [Hinweis: Zufällige MAC-Adressen (Private Address)](#33-hinweis-zufällige-mac-adressen-private-address)
4. [Philips Hue API-Key erstellen](#4-philips-hue-api-key-erstellen)
5. [Secrets – Passwörter ohne Klartext](#5-secrets--passwörter-ohne-klartext)
6. [Konfigurationsdateien einspielen](#6-konfigurationsdateien-einspielen)
7. [Platzhalter anpassen](#7-platzhalter-anpassen)
8. [Funktionsprüfung](#8-funktionsprüfung)
9. [Astro Binding – Hintergrund](#9-astro-binding--hintergrund)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. Voraussetzungen

| Komponente       | Anforderung                                                                                                                |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------- |
| OpenHAB          | Version 5.x, laufend und erreichbar                                                                                        |
| UniFi Controller | UniFi Network Application (UNA) ≥ 7.x **oder** klassischer UniFi Controller. Muss über HTTPS auf Port 443 erreichbar sein. |
| Philips Hue      | Hue Bridge (v2 empfohlen), im gleichen Netzwerk wie OpenHAB                                                                |
| Smartphones      | WLAN-Funktion aktiv, mit dem UniFi-Netzwerk verbunden                                                                      |

---

## 2. Bindings installieren

Alle drei Bindings werden über die OpenHAB-Oberfläche installiert:

1. OpenHAB-Weboberfläche öffnen → **Settings → Add-on Store → Bindings**
2. Folgende Bindings suchen und installieren:
   - **UniFi Binding** (Suche: `unifi`)
   - **Astro Binding** (Suche: `astro`)
   - **Hue Binding** (Suche: `hue`)
3. Nach der Installation OpenHAB **nicht** neu starten – die Bindings aktivieren sich automatisch.

---

## 3. UniFi Controller einrichten

### 3.1 Benutzer für OpenHAB anlegen

Das UniFi Binding benötigt einen Benutzer mit **Lesezugriff** auf die API. Es empfiehlt sich ein eigener Account, damit das Haupt-Admin-Passwort nicht in der OpenHAB-Konfiguration steht.

### UCG-Max: Warum ein lokaler Admin zwingend nötig ist

Der UCG-Max verbindet sich beim Ersteinrichten mit dem Ubiquiti-Cloud-Account (UniFi SSO). Der dabei angelegte Standard-Admin ist ein **Cloud-verknüpfter Account** – dieser funktioniert **nicht** mit dem OpenHAB-Binding, weil das Binding sich direkt gegen die lokale API authentifiziert, nicht über die Ubiquiti-Cloud.

Es muss ein separater **lokaler** Admin angelegt werden.

**Schritte in der UniFi Network Application (UCG-Max):**

1. UCG-Max-Weboberfläche öffnen: `https://<ucg-max-ip>`
2. Mit dem Ubiquiti-Account einloggen (normaler Admin-Login)
3. **Settings → Admins & Users → Admins → Add Admin**
4. Neuen Administrator konfigurieren:
   - **Username:** `openhab-reader` (Beispiel)
   - **Password:** Sicheres Passwort wählen
   - **Role:** `View Only` (Nur-Lese-Zugriff reicht aus)
   - **Account Type:** ⚠️ **"Local Access Only"** auswählen – nicht "Invite via Email" oder einen bestehenden Cloud-Account verwenden
   - **Site Access:** Die gewünschte Site auswählen (meist `default`)
5. Speichern

Den so erstellten Benutzernamen und das Passwort in `unifi.things` bzw. der Umgebungsvariablen eintragen.

> **Tipp:** Den neuen lokalen Account einmalig direkt im Browser testen:
> `https://<ucg-max-ip>` → mit dem neuen Account einloggen. Wenn das klappt, funktioniert es auch im Binding.

### 3.2 MAC-Adressen der Smartphones ermitteln

Die MAC-Adresse wird benötigt, um das Gerät im UniFi Binding zu identifizieren (`cid`-Parameter).

**Methode A – UniFi App / Weboberfläche:**

1. In der UniFi Network Application auf **Clients** (Geräteliste) wechseln
2. Das gewünschte Smartphone in der Liste suchen (es muss gerade verbunden sein)
3. Gerät anklicken → **Details** oder **Properties**
4. Den Wert **MAC Address** notieren (Format: `AA:BB:CC:DD:EE:FF`)

**Methode B – Direkt am Smartphone:**

- **Android:** Einstellungen → Über das Telefon → Status → WLAN-MAC-Adresse
  _(Pfad je nach Hersteller leicht abweichend)_
- **iOS:** Einstellungen → Allgemein → Info → WLAN-Adresse

### 3.3 Hinweis: Zufällige MAC-Adressen (Private Address)

Moderne Smartphones (iOS 14+, Android 10+) verwenden standardmäßig **zufällige (private) MAC-Adressen** pro WLAN-Netzwerk. Dies verhindert zuverlässige Erkennung.

**Private Address deaktivieren (für das Heimnetzwerk):**

- **iOS:** Einstellungen → WLAN → Netzwerkname (ⓘ) → **Private WLAN-Adresse** → ausschalten
  _(Anschließend erneut mit dem WLAN verbinden – die feste MAC wird danach angezeigt)_
- **Android:** Einstellungen → WLAN → Netzwerkname (Zahnrad) → **MAC-Adresse** → "Geräte-MAC verwenden"
  _(Bezeichnung variiert je nach Android-Version und Hersteller)_

Nach dem Deaktivieren erscheint das Gerät mit einer neuen (festen) MAC-Adresse im UniFi Controller – diese neue Adresse in die `unifi.things` eintragen.

---

## 4. Philips Hue API-Key erstellen

Der API-Key (in Hue: "Username") wird einmalig über den physischen Button auf der Hue Bridge erstellt.

> **Hinweis aktuelle Hue Bridge:** Die Seite `/debug/clip.html` ist in aktueller Firmware entfernt worden. Stattdessen den API-Key per `curl` oder PowerShell erstellen (siehe unten).

**Schritte:**

1. IP-Adresse der Hue Bridge herausfinden:
   - Hue App → Einstellungen → Hue Bridges → (i) → IP-Adresse
   - Oder im Router unter verbundenen Geräten nach "Philips Hue" suchen

2. **Bridge-Button drücken** (großer runder Knopf oben auf der Bridge)

3. Innerhalb von **30 Sekunden** den API-Key anfordern:

   **Linux / macOS / openHABian (curl):**

   ```bash
   curl -k -X POST https://<bridge-ip>/api \
     -H "Content-Type: application/json" \
     -d '{"devicetype":"openhab#zuhause"}'
   ```

   **Windows (PowerShell):**

   ```powershell
   Invoke-RestMethod -Method POST `
     -Uri "https://<bridge-ip>/api" `
     -ContentType "application/json" `
     -Body '{"devicetype":"openhab#zuhause"}' `
     -SkipCertificateCheck
   ```

   > Das `-k` (curl) bzw. `-SkipCertificateCheck` (PowerShell) ist nötig, weil die aktuelle Hue Bridge HTTPS mit einem selbstsignierten Zertifikat verwendet.

4. Die Antwort enthält den API-Key:
   ```json
   [{ "success": { "username": "AbCdEfGhIjKlMnOpQrStUvWxYz1234567890AbCd" } }]
   ```
   Den 40-stelligen Wert als Umgebungsvariable `OPENHAB_HUE_APIKEY` setzen (siehe Abschnitt 5).

**Lampen-IDs ermitteln:**

```bash
curl -k https://<bridge-ip>/api/<api-key>/lights
```

Die Antwort listet alle Lampen mit ihren IDs (`"1"`, `"2"`, …). Die gewünschte ID in `things/hue.things` als `lightId` eintragen.

---

## 5. Secrets – Passwörter ohne Klartext

Die `.things`-Dateien enthalten **keine** Passwörter im Klartext. Stattdessen liest OpenHAB die Werte aus **Umgebungsvariablen**:

| Umgebungsvariable        | Verwendung in                                        |
| ------------------------ | ---------------------------------------------------- |
| `OPENHAB_UNIFI_PASSWORD` | `things/unifi.things` – Passwort des UniFi-Benutzers |
| `OPENHAB_HUE_APIKEY`     | `things/hue.things` – Hue Bridge API Key             |

Die Variablen müssen gesetzt sein, **bevor** OpenHAB startet.

### openHABian / systemd (Linux)

Datei `/etc/default/openhab` öffnen (als root) und Zeilen ergänzen:

```bash
sudo nano /etc/default/openhab
```

```
OPENHAB_UNIFI_PASSWORD=MeinGeheimesPasswort
OPENHAB_HUE_APIKEY=AbCdEfGhIjKlMnOpQrStUvWxYz1234567890AbCd
```

Datei speichern, dann OpenHAB neu starten:

```bash
sudo systemctl restart openhab
```

> Die Datei `/etc/default/openhab` ist nur für root lesbar (`chmod 600`), damit andere Systembenutzer die Werte nicht einsehen können.

### Docker

Variablen beim Container-Start übergeben:

```bash
docker run \
  -e OPENHAB_UNIFI_PASSWORD=MeinGeheimesPasswort \
  -e OPENHAB_HUE_APIKEY=AbCdEfGhIjKlMnOpQrStUvWxYz1234567890AbCd \
  ... \
  openhab/openhab
```

Oder in `docker-compose.yml`:

```yaml
environment:
  - OPENHAB_UNIFI_PASSWORD=MeinGeheimesPasswort
  - OPENHAB_HUE_APIKEY=AbCdEfGhIjKlMnOpQrStUvWxYz1234567890AbCd
```

### Windows (OpenHAB als Windows-Dienst)

1. Systemsteuerung → System → Erweiterte Systemeinstellungen → **Umgebungsvariablen**
2. Unter „Systemvariablen" auf **Neu** klicken
3. `OPENHAB_UNIFI_PASSWORD` mit dem Passwort als Wert anlegen
4. `OPENHAB_HUE_APIKEY` analog anlegen
5. OpenHAB-Dienst neu starten

### Alternative: Konfiguration über die UI (kein Klartext, kein Env-Var)

Wer keine Umgebungsvariablen setzen möchte, kann die Things alternativ vollständig über die **OpenHAB MainUI** anlegen (Settings → Things → „+" → Binding wählen). OpenHAB speichert die Konfiguration dann in seiner internen Datenbank – kein Passwort in einer Textdatei. Die bereitgestellten `.things`-Dateien werden in diesem Fall **nicht** verwendet.

---

## 6. Konfigurationsdateien einspielen

Die Dateien gehören in die OpenHAB-Konfigurationsverzeichnisse:

```
<openhab-conf>/
├── things/
│   ├── unifi.things          ← aus diesem Projekt
│   ├── astro.things          ← aus diesem Projekt
│   └── hue.things            ← aus diesem Projekt
├── items/
│   ├── presence.items        ← aus diesem Projekt
│   ├── astro.items           ← aus diesem Projekt
│   └── hue.items             ← aus diesem Projekt
└── rules/
    └── presence_licht.rules  ← aus diesem Projekt
```

Das Standardverzeichnis `<openhab-conf>` ist je nach Installation:

- **Linux (apt/DEB):** `/etc/openhab/`
- **Linux (manuell):** `/opt/openhab/conf/`
- **Docker:** je nach Volume-Mount, meist `/openhab/conf/`
- **openHABian:** `/etc/openhab/`

OpenHAB erkennt neue Dateien in diesen Verzeichnissen **automatisch** und lädt sie – kein Neustart erforderlich.

---

## 7. Platzhalter anpassen

Nach dem Einspielen müssen folgende Werte in den Dateien angepasst werden:

### `things/unifi.things`

| Platzhalter              | Ersetzen durch                                                                                               |
| ------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `192.168.1.1`            | IP-Adresse des UniFi Controllers                                                                             |
| `openhab-reader`         | Benutzername des angelegten Lesezugriffs-Accounts                                                            |
| `OPENHAB_UNIFI_PASSWORD` | Name der Umgebungsvariable (oder umbenennen) – Wert wird **außerhalb** der Datei gesetzt (siehe Abschnitt 5) |
| `AA:BB:CC:DD:EE:FF`      | MAC-Adresse von Handy 1                                                                                      |
| `11:22:33:44:55:66`      | MAC-Adresse von Handy 2                                                                                      |

### `things/astro.things`

| Platzhalter       | Ersetzen durch                                   |
| ----------------- | ------------------------------------------------ |
| `48.1351,11.5820` | Koordinaten des eigenen Standorts (Breite,Länge) |

### `things/hue.things`

| Platzhalter          | Ersetzen durch                                                                                               |
| -------------------- | ------------------------------------------------------------------------------------------------------------ |
| `192.168.1.100`      | IP-Adresse der Hue Bridge                                                                                    |
| `OPENHAB_HUE_APIKEY` | Name der Umgebungsvariable (oder umbenennen) – Wert wird **außerhalb** der Datei gesetzt (siehe Abschnitt 5) |
| `"1"` bei `lightId`  | Tatsächliche ID der gewünschten Lampe                                                                        |

---

## 8. Funktionsprüfung

**Schritt 1 – Things prüfen**
OpenHAB-UI → Settings → Things. Alle drei Things (UniFi Controller, Sonne, Hue Bridge) sowie die einzelnen Client-/Lampen-Things sollten den Status **Online** anzeigen.
Bei Problemen → siehe [Troubleshooting](#10-troubleshooting).

**Schritt 2 – Items prüfen**
OpenHAB-UI → Settings → Items → die Items `Handy_Max_Zuhause`, `IsNacht`, `HueLampe1_Schalter` etc. suchen und aktuelle Zustände prüfen.

**Schritt 3 – Regeln testen**
Am einfachsten: ein Smartphone kurz aus dem WLAN nehmen (Flugzeugmodus) und nach ca. 3–4 Minuten wieder einschalten (oder `considerHome`-Wert temporär auf 10 setzen). Der `gHandys`-Zustand sollte von OFF auf ON wechseln und die Regel auslösen.

Logs in Echtzeit beobachten:

```bash
tail -f /var/log/openhab/openhab.log | grep -E "Anwesenheit|Astro"
```

---

## 9. Astro Binding – Hintergrund

Das Astro Binding berechnet Sonnenzeiten mathematisch anhand der GPS-Koordinaten – ohne Internetzugang.

Die verwendeten Zeitpunkte im Überblick:

| Channel           | Bedeutung                                                                         |
| ----------------- | --------------------------------------------------------------------------------- |
| `set#start`       | Sonnenuntergang (Sonne berührt den Horizont)                                      |
| `civilDusk#start` | Beginn der bürgerlichen Dämmerung (= `set#start`)                                 |
| `civilDusk#end`   | Ende der bürgerlichen Dämmerung (Sonne 6° unter Horizont, es ist wirklich dunkel) |
| `rise#start`      | Sonnenaufgang                                                                     |
| `civilDawn#start` | Beginn der bürgerlichen Morgendämmerung (Sonne 6° unter Horizont)                 |

In den Regeln wird `set#event` mit `START` als Auslöser für den Nachtbeginn genutzt. Wer möchte, dass die Automatik erst bei vollständiger Dunkelheit aktiv wird, ersetzt dies durch:

```
Channel "astro:sun:zuhause:civilDusk#event" triggered END
```

---

## 10. Troubleshooting

**Thing "UniFi Controller" bleibt OFFLINE**

- Verbindung testen: `curl -k https://<ucg-max-ip>` im Terminal ausführen
- ⚠️ **UCG-Max:** Prüfen ob der Benutzer als „Local Access Only" angelegt wurde (kein Cloud-Account). Cloud-Accounts führen zu Authentifizierungsfehlern, auch wenn Benutzername/Passwort korrekt sind.
- Den lokalen Account direkt im Browser testen: `https://<ucg-max-ip>` → mit dem OpenHAB-Account einloggen. Scheitert das, schlägt auch das Binding fehl.
- Falls der Port abweicht (selten): In der UCG-Max-Oberfläche unter Settings → System → Application Port nachschauen

**Thing "UniFi Wireless Client" bleibt OFFLINE**

- Das Gerät muss mindestens einmal verbunden gewesen sein, damit UniFi es kennt
- MAC-Adresse prüfen: Groß-/Kleinschreibung und Trennzeichen (Doppelpunkt `:`) beachten
- Zufällige MAC-Adresse deaktivieren (siehe Abschnitt 3.3)
- `site`-Parameter prüfen: In der UniFi-App unter Settings → System → Site Name nachschauen

**`gHandys` bleibt immer OFF, obwohl Handy verbunden**

- `considerHome`-Wert erhöhen (z. B. auf `300` Sekunden), da das Binding manchmal verzögert
- Prüfen ob das Item `Handy_Max_Zuhause` bei erneutem WLAN-Verbinden seinen Zustand ändert (Item-Events in der UI beobachten)

**Thing "Hue Bridge" bleibt OFFLINE / SSL-Fehler**

- ⚠️ **Aktuelle Hue Bridge:** `useSelfSignedCertificate=true` in `hue.things` muss gesetzt sein (ist bereits konfiguriert). Fehlt dieser Parameter, verweigert OpenHAB die Verbindung wegen des selbstsignierten Zertifikats.
- Erreichbarkeit testen: `curl -k https://<bridge-ip>/api` – Antwort sollte JSON enthalten
- API-Key prüfen: `curl -k https://<bridge-ip>/api/<api-key>` – sollte Gerätedaten zurückgeben, nicht `{"error":...}`

**Regel löst aus, aber Licht geht nicht an**

- Hue Thing Status prüfen (Online?)
- `HueLampe1_Schalter` manuell in der UI auf ON schalten – reagiert die Lampe?
- `lightId` in `hue.things` prüfen: `curl -k https://<bridge-ip>/api/<key>/lights`

**IsNacht bleibt auf OFF obwohl es dunkel ist**

- Koordinaten in `astro.things` prüfen (Format: `Breitengrad,Längengrad` mit Punkt als Dezimaltrenner)
- Astro Thing muss ONLINE sein
- `Sonnenuntergang_Zeit`-Item in der UI prüfen – zeigt es eine plausible Uhrzeit?
- Regel "Systemstart – IsNacht initialisieren" wird nur beim Neustart von OpenHAB ausgeführt; danach steuern die Astro-Events das Flag
