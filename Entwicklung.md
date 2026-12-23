Der Programmcode steht unter der [MIT-Lizenz](https://github.com/andreasheyden/bus-oder-laufen/blob/main/LICENSE). Ausgenommen sind die Logos des Apostel-Gymnasiums und der Erzbischöflichen Liebfrauenschule Köln, die den Schulen gehören, und die Daten der [Quellen](https://github.com/andreasheyden/bus-oder-laufen/wiki/Daten-und-Quellen).

## Aufbau

| Datei | Inhalt |
|---|---|
| `index.html` | die ganze Web-App: Oberfläche, Stile und Logik |
| `hilfe.html`, `datenschutz.html`, `impressum.html` | Seiten, auf die auch die iPhone-App verweist |
| `ueber.html` | „Über die App“ im Browser |
| `app.html`, `app-*` | Seite über die iPhone-App mit Link zum App Store und ihre Bilder |
| `schulen.json` | Schulen der Städte, dieselbe Datei liegt auch in `ios-app/src`. `l` nennt das Logo, falls es eins gibt |
| `zahlen.php` | anonymer Zähler für Tagessummen |
| `.htaccess` | Regeln für den Webserver: Weiterleitungen, Kompression, Sicherheit |
| `.github` | Hochladen, Überwachen der Dienste und die Tests dazu |
| `ios-app/App.js` | Startseite der iPhone-App |
| `ios-app/src/logik.js` | Fahrplan, Wege, Empfehlung, Wetter, Schulzeiten und Ferien, bewusst ohne React |
| `ios-app/src/Einfuehrung.js`, `Auswahl.js`, `UeberApp.js` | Einführung, Auswahlfenster und „Über die App“ |
| `ios-app/src/erinnerung.js` | Mitteilung ans Losgehen |
| `ios-app/src/widget.js`, `widgetplan.js` | Widget |
| `ios-app/src/speicher.js`, `standort.js` | Speichern auf dem Gerät und Ortung |
| `ios-app/siri` | Siri-Kurzbefehl in Swift und das Expo-Plugin dazu |

**Wichtig:** Die Rechenlogik gibt es zweimal. Dieselben Funktionen aus `ios-app/src/logik.js` stehen ohne `export` auch in `index.html`. Wer eine Seite ändert, ändert bitte auch die andere. Zurzeit ist `index.html` voraus: Die Regel für Glätte (kein Rad bei Schnee, Eisregen und Frost) fehlt in der App-Version 1.2.0 noch.

## Starten

**Web-App:** Einen Bauschritt gibt es nicht. Öffne den Ordner über einen lokalen Webserver, denn die Schulliste lädt nicht, wenn du die Datei direkt öffnest.

**iPhone-App:** Du brauchst einen Mac mit Xcode und Node.js.

```
cd ios-app
npm install
npx expo run:ios
```

Widget und Siri brauchen einen eigenen Build, in Expo Go fehlen sie. Trag für eigene Builds in `app.json` eine eigene Bundle-ID, App-Gruppe und EAS-Projekt-ID ein.

## Hochladen und Überwachen

- **Hochladen:** Jede Änderung der Website auf `main` geht automatisch per SFTP zum Webspace. Vorher läuft ein Test des Zählers, danach vergleicht der Ablauf die Dateien online. Ist die Website danach nicht erreichbar, spielt er die vorige `.htaccess` zurück.
- **Testseite:** Jede Änderung auf dem Zweig `dev` geht nach https://www.busoderlaufen.de/dev/, mit einer roten Leiste „Testversion“, ohne Zähler (dessen Test läuft aber schon mit) und für Suchmaschinen gesperrt. Dort werden neue Fassungen abgenommen, bevor sie auf `main` gehen. Mit einem Zusatz wie `?jetzt=2027-01-11T07:05` an der Adresse lässt sich dort die Uhr stellen, zum Beispiel um in den Ferien einen Schultag zu prüfen. Der Schalter „Debug-Modus“ in der Leiste setzt den Standort auf das Rathaus der gewählten Stadt.
- **Überwachen:** Tagsüber prüft ein zweiter Ablauf Website, Fahrplan, Live-Daten, Wetter und Zähler. Geplant ist er alle 30 Minuten, GitHub lässt aber viele Läufe aus. Bei einer Störung schlägt er fehl, und GitHub schickt eine E-Mail. Zusätzlich schickt `zahlen.php` eine E-Mail, wenn die Web-App in einer Stunde fünf Ausfälle derselben Art meldet. Beide melden dieselbe Störung höchstens alle sechs Stunden.
- **Frühere Adresse:** `andreasheyden.github.io/bus-oder-laufen` leitet auf www.busoderlaufen.de weiter. GitHub Pages muss eingeschaltet bleiben, weil ältere Fassungen der App darauf verweisen.

## Städte, Schulen und Ferien

- **Städte** stehen in der Liste `STAEDTE` mit Verkehrsbetrieb, Bundesland und Mittelpunkt. Für eine neue Stadt kommen Schulen in `schulen.json` und, falls nötig, Ferien und Feiertage des Bundeslands dazu. Gibt es dort Leihräder mit offenen Daten, nennt `leihrad` ihr Netz bei nextbike.
- **Ferien** stehen in `FERIEN` und reichen bis Sommer 2030. Neue Termine findest du im [Ferienkalender der Kultusministerkonferenz](https://www.kmk.org/service/ferienregelung/ferienkalender.html).
- **Feiertage** rechnet die App selbst aus.

## Schnittstellen

- **Transitous:** Bitte lies vorher die [Nutzungsregeln](https://transitous.org/api/). Erlaubt sind nur quelloffene, nicht kommerzielle Projekte. Wer eine eigene Fassung betreibt, trägt in `KENNUNG` den eigenen Namen, die Version und eine Kontaktmöglichkeit ein.
- **Open-Meteo:** Der freie Zugang gilt nur für nicht kommerzielle Nutzung, siehe [Bedingungen](https://open-meteo.com/en/terms).
- **nextbike:** Die Standorte der KVB-Räder kommen als [GBFS-Daten](https://gbfs.nextbike.net/maps/gbfs/v2/nextbike_kg/gbfs.json) ohne Schlüssel, Lizenz CC0 1.0.
