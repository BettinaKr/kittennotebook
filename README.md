# kittennotebook – KittenNotebook (Offline-App)

Eine kostenlose, deutsche Web-App für das Android-Smartphone, in der alle Daten der eigenen
Katzen gesammelt werden: Impfungen, Entwurmungen, Tierarztbesuche, Gewichtsverlauf sowie Fotos
und Dokumente (z. B. Impfpass-Fotos).

**Alle Daten liegen ausschließlich lokal auf dem eigenen Gerät** (IndexedDB im Browser) –
kein Server, keine Cloud, keine Kosten. Erinnerungen erscheinen als fällige Termine in der App.

## 📲 Installation auf dem Handy (für Nutzer)

Am schnellsten: QR-Code scannen oder den Link öffnen –
**https://bettinakr.github.io/kittennotebook/**

![QR-Code zur App](qr-code.svg)

**Android (Chrome):**
1. Link öffnen (oder QR-Code scannen)
2. Auf der Startseite auf **„📲 Jetzt installieren"** tippen
3. Im Dialog **„Installieren"** bestätigen – fertig, die App liegt auf dem Startbildschirm

**iPhone (Safari):**
1. Link öffnen (oder QR-Code scannen)
2. Unten auf das **Teilen**-Symbol tippen (Quadrat mit Pfeil nach oben)
3. **„Zum Home-Bildschirm"** wählen → **„Hinzufügen"** – fertig

Die App funktioniert danach auch ohne Internetverbindung. Alle Daten bleiben
auf dem eigenen Gerät.

## Einrichtung auf dem Android-Smartphone

### Variante A: GitHub Pages (empfohlen, app-ähnlich)

1. Pull Request mergen, damit der App-Code auf `main` liegt.
2. Auf GitHub: **Settings → Pages → Build and deployment → Source: "Deploy from a branch"**,
   Branch `main`, Ordner `/ (root)`, speichern.
3. Hinweis: GitHub Pages ist in **privaten** Repositories nur mit einem bezahlten Plan
   verfügbar. Für die kostenlose Nutzung das Repository auf **Public** stellen – die Daten
   bleiben trotzdem lokal auf dem Handy, im Repo liegen nur der App-Code und keine Katzen-Daten.
4. Die angezeigte URL (z. B. `https://bettinakr.github.io/kittennotebook/`) auf dem Handy in
   Chrome öffnen, Menü (⋮) → **Zum Startbildschirm hinzufügen**.

### Variante B: Dateien direkt auf dem Handy

1. `index.html`, `manifest.webmanifest`, `sw.js` und den Ordner `icons/` herunterladen und
   in denselben Ordner auf dem Handy legen.
2. `index.html` in Chrome öffnen. Offline funktioniert die App damit genauso; der
   "Zum-Startbildschirm"-Komfort ist eingeschränkt.

## Datensicherung

Unter **Sicherung** lassen sich alle Daten als JSON-Datei exportieren und wieder
einspielen. Das regelmäßig zu machen ist wichtig, da die Daten nur auf dem Gerät liegen –
werden die Browser-Daten gelöscht, sind sie weg.

## Technik

- Eine einzige `index.html` (Vanilla JavaScript, keine Abhängigkeiten, funktioniert offline)
- IndexedDB für Katzen, Einträge, Gewichte und Dateianhänge
- Web App Manifest + Service Worker für Offline-Fähigkeit und "Zum Startbildschirm hinzufügen"
