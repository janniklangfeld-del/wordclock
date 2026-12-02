# Fernzugriff auf die Uhr – WireGuard-VPN der FRITZ!Box

Ziel: Von unterwegs mit dem Handy die Webseite der Uhr in Majas Heimnetz öffnen (Texte, Laufschrift, Einstellungen, Live-Ansicht), **ohne Portfreigabe** und ohne Extra-Gerät. Die Uhr selbst muss dafür nicht geändert werden.

Voraussetzungen: FRITZ!Box mit **FRITZ!OS 7.50 oder neuer** (System → Update), Admin-Zugang zur FRITZ!Box, einmal vor Ort sein (Bestätigung am Gerät).

## 1. Anschluss prüfen (Glasfaser!)

FRITZ!Box → **Internet → Online-Monitor**:

- Steht dort eine **öffentliche IPv4-Adresse** → alles gut, VPN geht von überall.
- Steht dort **„DS-Lite“** (z. B. bei Deutsche Glasfaser üblich) → VPN geht nur über **IPv6**. Mobilfunk (Telekom, Vodafone, o2) kann IPv6 meist → klappt unterwegs. In fremden WLANs (Hotel, Café) oft nur IPv4 → dann im Zweifel Mobilfunk nehmen.

## 2. MyFRITZ! einrichten (feste Adresse)

**Internet → MyFRITZ!-Konto** → mit E-Mail registrieren, Bestätigungs-Mail anklicken. Danach hat die Box eine Adresse wie `xxxxxxxx.myfritz.net` – die nutzt die VPN-Konfiguration automatisch.

## 3. Uhr immer gleiche Adresse geben

**Heimnetz → Netzwerk → Netzwerkverbindungen** → Gerät **„wordclock“** → Bearbeiten → **„Diesem Netzwerkgerät immer die gleiche IPv4-Adresse zuweisen“** → OK. IP notieren (z. B. `192.168.178.50`).

## 4. VPN für dein Handy anlegen

1. **Internet → Freigaben → VPN (WireGuard)** → WireGuard aktivieren (falls gefragt).
2. **„Verbindung hinzufügen“** → **„Vereinfachte Einrichtung“** → **„Einzelnes Gerät (Smartphone, Tablet, Notebook) verbinden“**.
3. Name vergeben, z. B. „Handy Wordclock“. Frage nach Internetverkehr: **nur Heimnetz** reicht (sonst läuft dein ganzer Handy-Verkehr über Majas Anschluss).
4. Bestätigen – je nach Box am **Gerät per Taste** oder per DECT-Telefon.
5. Es erscheint ein **QR-Code** (und eine Datei zum Herunterladen – gut aufheben, wie ein Schlüssel).

**Prüfen, bevor du scannst** (in der WireGuard-App unter Bearbeiten):
- **Endpunkt** muss `….myfritz.net:<Port>` sein, **keine** IP-Adresse wie `[2003:…]`. Eine feste Adresse ändert sich (Telekom vergibt IPv6 neu) → Tunnel tot, „Letzter Handshake“ fehlt. Passiert, wenn MyFRITZ! beim Anlegen noch nicht aktiv war → MyFRITZ! einrichten, Zugang neu anlegen (oder Endpunkt von Hand ersetzen, Port behalten).
- **Zulässige IPs** nur `192.168.178.0/24` (+ fdc4-Eintrag). Steht `0.0.0.0/0` dabei, läuft alles durch den Tunnel – fällt er aus, hat das Handy gar kein Internet.

## 5. Handy einrichten

1. App **„WireGuard“** installieren (iOS/Android, kostenlos).
2. **+ → QR-Code scannen** → Namen geben → Erlauben.
3. Schalter in der App an → verbunden.

## 6. Uhr aufrufen

Mit eingeschaltetem VPN im Browser:

- **`http://wordclock.fritz.box`** (die FRITZ!Box kennt den Namen der Uhr), oder
- **`http://192.168.178.50`** (die IP aus Schritt 3).

`wordclock.local` funktioniert über VPN **nicht** (der Name wird nur direkt im WLAN aufgelöst). Lesezeichen bzw. „Zum Home-Bildschirm“ auf die fritz.box-Adresse setzen.

Alles geht wie zu Hause: Einstellungen, Laufschrift (Anzeige → Eigener Text → Laufschrift), Live-3D-Ansicht. Danach VPN wieder ausschalten.

## Stand bei Maja (02.12.2026)

- FRITZ!Box 5630, congstar-Glasfaser mit öffentlicher IPv4 (wechselt) + IPv6 → VPN geht auch aus reinen IPv4-Netzen.
- Heimnetz auf **192.168.179.0/24** umgestellt (Box `192.168.179.1`), weil das Netz beim Nutzer zu Hause auch `192.168.178.x` ist.
- MyFRITZ! aktiv; Adresse und Port nur in `private/` (öffentliches Repo!).
- Zugänge: „Jannik Laptop“ (`192.168.179.201`, Konfiguration in `private/Maja-Wordclock.conf`, ohne `0.0.0.0/0`) und „Jannik iPhone“ (`192.168.179.203`, per LTE getestet). Alter Zugang „Jannik Wordclock“ gelöscht.
- Laptop (Windows): WireGuard-App → „Tunnel aus Datei importieren“ (einmalig, Adminrechte) → dann per „Aktivieren“/„Deaktivieren“ in der App oder über das WireGuard-Symbol im Infobereich. Nicht im WLAN von Maja einschalten.
- Die FRITZ!Box selbst ist über das VPN unter `http://192.168.179.1` erreichbar (Anmeldung mit eigenem Benutzer). Kein HTTPS-Internetzugriff.
- Neue Zugänge verlangen einen Tastendruck an der Box → Maja anrufen, oder 2FA-App einrichten (System → FRITZ!Box-Benutzer → Anmeldung).

## Hinweise

- **Adressbereich:** Hat dein eigenes WLAN zu Hause denselben Bereich wie Majas Box (beide `192.168.178.x`, FRITZ!Box-Standard), kommt das Handy über VPN aus deinem WLAN nicht an die Uhr – es sucht 192.168.178.43 dann bei dir. Abhilfe: VPN per Mobilfunk nutzen (WLAN aus), oder in einer der beiden Boxen den Bereich ändern (Heimnetz → Netzwerk → Netzwerkeinstellungen → IPv4-Einstellungen, z. B. 192.168.179.1). Ändert man Majas Box, bekommt die Uhr eine neue IP.
- Über das VPN ist **nichts im Internet offen** – nur Geräte mit dem Schlüssel kommen ins Heimnetz. Deshalb ist keine Portfreigabe und kein zusätzlicher Login an der Uhr nötig.
- Der VPN-Zugang erlaubt dir Zugriff auf **Majas ganzes Heimnetz** – mit ihr absprechen. Zugang jederzeit in der FRITZ!Box unter VPN (WireGuard) löschbar.
- Admin-Passwort der Uhr (Standard `wordclock`) trotzdem ändern: System → Wartung → Admin-Passwort.
- Firmware-Updates kommen ohnehin über GitHub (siehe docs/OTA.md), dafür braucht es das VPN nicht.
