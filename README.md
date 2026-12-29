# frankreich

Interaktive Karte «Frankreich 2027 - Normandie & Bretagne»: 16 Tage, rund 1775 km mit dem Mietauto von Paris durch die Normandie und die Bretagne, 10.–25.06.2027.

- Freier Zugang: https://martinjutzmju.github.io/frankreich/
- Admin: https://martinjutzmju.github.io/frankreich/admin.html (eigenes Passwort)

## Aufbau

Die Seite nutzt denselben Motor wie https://martinjutzmju.github.io/patagonien/.

| Datei | Inhalt | Gepflegt in |
|---|---|---|
| `index.html`, `admin.html`, `admin/admin.js` | Motor (Liste in `engine.txt`) | **patagonien**, wird automatisch übernommen |
| `trip/trip.js` | Konfiguration `TRIP` und Inhalte dieser Reise (Etappen, Route, Storys) | hier |
| `img/` | Fotos und `img/manifest.json` | hier (über den Admin) |
| `data/admin.enc.json` | Kosten und GitHub-Token, verschlüsselt (entsteht bei der Ersteinrichtung) | hier |

**Automatische Übernahme:** Die GitHub Action `.github/workflows/motor-sync.yml` holt alle 15 Minuten die Motor-Dateien aus `patagonien` und veröffentlicht sie. Von Hand: Actions → «Motor aus patagonien übernehmen» → Run workflow. Änderungen an den Motor-Dateien hier werden überschrieben; Verbesserungen am Motor deshalb in `patagonien` machen.

GitHub schaltet zeitgesteuerte Actions nach 60 Tagen ohne Aktivität im Repo ab. Dann unter Actions wieder einschalten.

## Route

Der Strassenverlauf je Etappe (`ROUTE_GEOMETRY` in `trip/trip.js`) ist einmal mit OSRM auf OpenStreetMap-Daten über die Zwischenhalte des Reiseplans berechnet und auf rund 200 m vereinfacht. Kilometer und Fahrzeiten sind Werte des Routenplaners ohne Abstecher.

## Admin

Beim ersten Öffnen von `admin.html` ein eigenes Passwort festlegen und einen GitHub-Token einfügen (Fine-grained, Repository `frankreich`, Contents: Read and write). Ein Token mit beiden Repos (`patagonien` und `frankreich`) funktioniert für beide Seiten.
