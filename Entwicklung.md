Der Programmcode steht unter der [MIT-Lizenz](https://github.com/andreasheyden/bus-oder-laufen/blob/main/LICENSE). Ausgenommen sind das Logo des Apostel-Gymnasiums und die Daten der [Quellen](https://github.com/andreasheyden/bus-oder-laufen/wiki/Daten-und-Quellen).

## Aufbau

| Datei | Inhalt |
|---|---|
| `index.html` | die ganze Web-App: Oberfläche, Stile und Logik |
| `schulen.json` | Schulen der vier Städte, gleichlautend auch in `ios-app/src` |
| `ios-app/App.js` | Startseite der iPhone-App |
| `ios-app/src/logik.js` | Fahrplan, Wege, Empfehlung, Wetter, Schulzeiten und Ferien, bewusst ohne React |
| `ios-app/src/Einfuehrung.js`, `Auswahl.js`, `UeberApp.js` | Einführung, Auswahlfenster und Hilfe |
| `ios-app/src/erinnerung.js` | Mitteilung ans Losgehen |
| `ios-app/src/widget.js`, `widgetplan.js` | Widget |
| `ios-app/src/speicher.js`, `standort.js` | Speichern auf dem Gerät und Ortung |
| `ios-app/siri` | Siri-Kurzbefehl in Swift und das Expo-Plugin dazu |

**Wichtig:** Die Rechenlogik gibt es zweimal. Dieselben Funktionen aus `ios-app/src/logik.js` stehen ohne `export` auch in `index.html`. Wer eine Seite ändert, ändert bitte auch die andere.

## Starten

**Web-App:** Einen Bauschritt gibt es nicht. Öffne den Ordner über einen lokalen Webserver, denn die Schulliste lädt nicht, wenn du die Datei direkt öffnest.

**iPhone-App:** Du brauchst einen Mac mit Xcode und Node.js.

```
cd ios-app
npm install
npx expo run:ios
```

Widget und Siri brauchen einen eigenen Build, in Expo Go fehlen sie. Trag für eigene Builds in `app.json` eine eigene Bundle-ID, App-Gruppe und EAS-Projekt-ID ein.

## Städte, Schulen und Ferien

- **Städte** stehen in der Liste `STAEDTE` mit Verkehrsbetrieb, Bundesland und Mittelpunkt. Für eine neue Stadt kommen Schulen in `schulen.json` und, falls nötig, Ferien und Feiertage des Bundeslands dazu.
- **Ferien** stehen in `FERIEN` und reichen bis Sommer 2030. Neue Termine findest du im [Ferienkalender der Kultusministerkonferenz](https://www.kmk.org/service/ferienregelung/ferienkalender.html).
- **Feiertage** rechnet die App selbst aus.

## Schnittstellen

- **Transitous:** Bitte lies vorher die [Nutzungsregeln](https://transitous.org/api/). Erlaubt sind nur quelloffene, nicht kommerzielle Projekte. Wer eine eigene Fassung betreibt, trägt in `KENNUNG` den eigenen Namen, die Version und eine Kontaktmöglichkeit ein.
- **Open-Meteo:** Der freie Zugang gilt nur für nicht kommerzielle Nutzung, siehe [Bedingungen](https://open-meteo.com/en/terms).
