# Glätte-Check

Web-App, die für eine Strecke mehrere Routen holt und entlang jeder Route prüft, wo es zum Zeitpunkt der Durchfahrt glatt werden kann. Gedacht als Ergänzung zu Waze, das Glätte nicht berücksichtigt.

**Aufruf:** https://dschw19.github.io/Glaette-check/
**Code:** https://github.com/dschw19/Glaette-check (öffentlich)

Die App läuft komplett im Browser des Handys. Es gibt keinen eigenen Server mehr: Das Handy fragt Routen, Wetter und Warnungen direkt bei den freien Diensten ab. Dadurch funktioniert sie überall (nicht nur im Heim-WLAN) und über https, also auch mit GPS.

## Geschichte

- Erste Version lief als Python/Flask-App auf **kuchenloch5** (Port 8090, systemd-Dienst).
- GPS ging dort nur über https; ein Versuch mit eigenem Zertifikat (mkcert) war wegen der Einrichtung pro Gerät zu umständlich.
- Dezember 2026: Umbau auf eine reine Browser-App auf GitHub Pages. Die Pi-Version wurde danach vollständig entfernt (Dienst, Ordner `/root/glaette-check`, mkcert).

## Funktionen

- Start und Ziel als Ort, Adresse oder Koordinate (`50.08,8.47`)
- 📍 **Aktueller Standort** per GPS
- 🏠 **Heimatadresse** mit einem Tipp ins Von-Feld; beim ersten Tipp fragt die App einmal danach (ändern über „Heimatadresse ändern“ unten auf der Seite)
- ⇅ tauscht Start und Ziel
- 📅 / 🕐 **Abfahrt planen:** Datum und Uhrzeit, bis 7 Tage im Voraus
  - beides leer = jetzt
  - nur Uhrzeit = heute (bzw. morgen, wenn schon vorbei)
  - nur Datum = 8:00 Uhr an diesem Tag
- ⭐ **Favoriten** speichern und löschen; ein Favorit mit GPS-Start wird als „Standort“ gespeichert und nutzt immer die aktuelle Position
- **Adressvorschläge** beim Tippen (ab 3 Zeichen); ein gewählter Vorschlag nutzt die genaue Koordinate
- **Beste Abfahrtszeit:** prüft die gewählte Route für bis zu 3 Stunden vor und 9 Stunden nach der Wunschzeit (nie in der Vergangenheit); Uhrzeit antippen wertet alles neu aus
- **Ausfälle sichtbar:** fehlen DWD-Warnungen, Wetterdaten oder Höhenlagen, erscheint ein Hinweis, und die Route heißt „Nicht vollständig geprüft“ statt „Keine Glätte“
- **Ziel in Waze öffnen** (Waze berechnet die Route selbst)
- 🌉 **Brücken** in glatten Abschnitten werden benannt und ab Zoomstufe 10 auf der Karte gezeigt
- Routen sortiert nach Sicherheit, sicherste oben (👍), Fahrzeit in h/min; Unwetterwarnungen zählen dabei so viel wie Glättegefahr
- Bei mehreren Routen: **Auswahlfeld** über der Karte zum Wechseln; nicht ausgewählte Routen sind nur schemenhaft (grau gestrichelt) zu sehen und lassen sich auch durch Antippen auswählen
- Karte mit farbigen Prüfpunkten (grün / orange / rot = Glätte, blau = andere DWD-Warnung, violett = Unwetter) und einem Schild mit dem Grund an auffälligen Abschnitten
- **Wetter-Übersicht:** an bis zu 5 Punkten (Start … Ziel) Wettersymbol und Temperatur bei Durchfahrt – als Leiste in der Routenkarte; auf der Karte stehen immer bis zu 5 Wetter-Etiketten im sichtbaren Ausschnitt, auch beim Reinzoomen (fehlende Stellen werden bei Open-Meteo nachgeladen); antippen zeigt Details inkl. „Jetzt dort“
- Route antippen → Liste der **kritischen Abschnitte** mit Ort, Straße, km, Uhrzeit der Durchfahrt, Tiefsttemperatur, Grund und **Zeitfenster** laut Vorhersage
- Abschnitt antippen → Karte springt hin
- **Amtliche DWD-Warnungen** entlang der Strecke mit „gilt von … bis …“ und Warntext
- Karte auf dem Handy: 1 Finger scrollt die Seite, 2 Finger bewegen die Karte

### Datenschutz

Heimatadresse und Favoriten stehen **nicht** im öffentlichen Code, sondern nur im Browser-Speicher (localStorage) des jeweiligen Geräts. Auf einem neuen Gerät oder nach dem Löschen der Website-Daten müssen sie neu eingegeben werden.

## Als App auf den Home-Bildschirm

1. Seite in **Safari** öffnen.
2. Teilen-Symbol › **Zum Home-Bildschirm** › Hinzufügen.
3. Die App startet dann im Vollbild mit eigenem Icon (Schneeflocke über Straße).

Hinweis: Die Home-Bildschirm-App hat auf dem iPhone einen eigenen Speicher, getrennt von Safari. Heimatadresse und Favoriten dort einmal neu anlegen.

## Datenquellen (alle kostenlos, ohne API-Key)

| Zweck | Dienst |
|---|---|
| Ort → Koordinaten, Ortsnamen | Nominatim (OpenStreetMap), max. 1 Anfrage/Sekunde |
| Routen inkl. Alternativen | OSRM Demo-Server (`router.project-osrm.org`) |
| Adressvorschläge beim Tippen | Photon (`photon.komoot.io`); Nominatim verbietet Autovervollständigung |
| Höhenlagen | Open-Meteo Elevation API (90-m-Raster) |
| Brücken in glatten Abschnitten | Overpass API (OpenStreetMap), max. 80 km je Route |
| Wettervorhersage stündlich | Open-Meteo (für DE u. a. DWD-Modelle) |
| Amtliche Unwetterwarnungen | Bright Sky (`api.brightsky.dev`, DWD-Daten, nur Deutschland) |
| Kartenkacheln | OpenStreetMap, Leaflet 1.9.4 (unpkg) |

Die Routen kommen von OSRM, nicht von Waze. Sie sind meist ähnlich, aber nicht identisch. Bei kurzen Strecken liefert OSRM oft nur eine Route.

## Bewertungslogik

Entlang jeder Route wird etwa alle 5 km (max. ~40 Punkte) das Wetter zur geschätzten Durchfahrtszeit geprüft.

**Stufe 2 – Glättegefahr (rot):**
- Gefrierender Regen/Niesel (Weathercode 56, 57, 66, 67)
- Schneefall
- Niederschlag bei ≤ 1 °C
- Überfrierende Nässe: Niederschlag in den 3 Stunden davor und jetzt ≤ 0 °C Luft oder Boden

**Stufe 1 – Vorsicht (orange):**
- Bodenfrost (Boden ≤ 0 °C bei Luft ≤ 3 °C)
- Reifglätte möglich (≤ 2 °C, Taupunktabstand ≤ 1 K)
- Nass bei knapp über 0 °C (≤ 3 °C)
- Brücken können glatt sein: ≤ 2 °C nach Regen in den 3 Stunden davor, oder ≤ 3 °C bei Taupunktabstand ≤ 1 K

**Kuppen:** Liegt zwischen zwei Prüfpunkten ein mindestens 60 m höherer Punkt, wird er zusätzlich geprüft (max. 8 je Route).

**Rangfolge der Routen:** 1. schlimmste Einstufung (Glättegefahr = Unwetter „severe“ > Vorsicht Glätte = „moderate“ > „minor“ > frei; „extreme“ ganz oben), 2. betroffene Kilometer (auf 5 km gerundet), 3. Fahrzeit.

**DWD-Warnungen:** Nur Glätte, Glatteis, Schnee und Eisregen zählen als Glätte („minor“ → orange, alles darüber → rot), Frost höchstens als Vorsicht (orange). Alle anderen Warnungen (Sturm, Dauerregen, Gewitter …) erscheinen **blau** und eigenständig, Unwetterwarnungen („severe“/„extreme“) **violett**, ohne die Glätte-Einstufung zu ändern (Hitze/UV ausgeblendet).

Grenzen: Vorhersagen ab ~3 Tagen werden grober. DWD-Warnungen erscheinen erst 1–2 Tage vorher.

## Aufbau des Repos

```
Glaette-check/
├── index.html            # komplette App (HTML, CSS, JavaScript in einer Datei)
├── manifest.webmanifest  # App-Name, Farben, Icons für den Home-Bildschirm
├── icon-180.png          # Apple-Touch-Icon
├── icon-192.png
├── icon-512.png
└── README.md
```

GitHub Pages: Settings › Pages › Deploy from a branch › `main` / `(root)`.

## Änderungen machen

- Datei im Repo bearbeiten (auf github.com auf die Datei › Stift-Symbol) und committen.
- GitHub baut die Seite automatisch neu, das dauert 1–2 Minuten (Status unter dem Reiter **Actions**).
- Danach die App neu laden; auf dem Home-Bildschirm ggf. einmal schließen und neu öffnen.

Die App prüft beim Öffnen selbst auf eine neue Version und lädt sich neu. Dafür bei jeder Änderung `VERSION` in `index.html` hochzählen (steht unten auf der Seite).

## Fehlerbehebung

- **„Für einen Teil der Strecke liefert der DWD keine Warnungen“:** Normal im Ausland. In Deutschland wird für Lücken die nächste abgefragte Stelle bis 12 km genommen.
- **Seite zeigt 404 direkt nach dem Einschalten:** Pages-Build läuft noch, 1–2 Minuten warten (Reiter Actions).
- **📍 meldet „abgelehnt“:** Einstellungen › Datenschutz & Sicherheit › Ortungsdienste › Safari-Websites › „Beim Verwenden der App“.
- **„… antwortet mit Fehler 429“:** Ein freier Dienst bremst zu viele Anfragen, kurz warten und erneut prüfen.
- **Nur eine Route:** Normal bei kurzen Strecken, OSRM liefert dann keine Alternativen.
- **Heimatadresse/Favoriten weg:** Website-Daten wurden gelöscht oder anderes Gerät/Home-Bildschirm-App → neu anlegen.
