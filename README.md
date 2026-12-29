# frankreich

Interaktive Karte «Frankreich 2027 - Normandie & Bretagne»: 16 Tage, rund 1775 km mit dem Mietauto von Paris durch die Normandie und die Bretagne, 10.–25.06.2027.

- Freier Zugang: https://martinjutzmju.github.io/frankreich/
- Admin: https://martinjutzmju.github.io/frankreich/admin.html (eigenes Passwort)

## Aufbau

Die Seite nutzt denselben Motor wie https://martinjutzmju.github.io/patagonien/.

| Datei | Inhalt | Gepflegt in |
|---|---|---|
| `index.html`, `admin.html`, `admin/admin.js` | Motor (Liste in `engine.txt`) | **patagonien**, wird automatisch übernommen |
| `trip/trip.js` | Konfiguration `TRIP` und Inhalte dieser Reise (Etappen, Route, sechs Storys mit Kartenpunkten) | hier |
| `img/` | Fotos und `img/manifest.json` | hier (über den Admin) |
| `data/lokale.json` | Restaurant-Vorschläge (Mittag, Abend) und Stationen (Café, Bar, Divebar) je Tag, öffentlich | hier (über den Admin) |
| `data/anreise.json` | Abschnitte der Anreise (TGV, Mietauto …), öffentlich ohne Buchungslinks | hier (über den Admin) |
| `data/hotels.json` | Rahmenbedingungen für Booking und gewählte Hotels je Aufenthalt, öffentlich (ohne Preise) | hier (über den Admin) |
| `data/admin.enc.json` | Kosten mit Aufteilung, Mitreisende und GitHub-Token, verschlüsselt (entsteht bei der Ersteinrichtung) | hier |

**Automatische Übernahme:** Die GitHub Action `.github/workflows/motor-sync.yml` holt alle 15 Minuten die Motor-Dateien aus `patagonien` und veröffentlicht sie. Von Hand: Actions → «Motor aus patagonien übernehmen» → Run workflow. Änderungen an den Motor-Dateien hier werden überschrieben; Verbesserungen am Motor deshalb in `patagonien` machen.

GitHub schaltet zeitgesteuerte Actions nach 60 Tagen ohne Aktivität im Repo ab. Dann unter Actions wieder einschalten.

## Route

Der Strassenverlauf je Etappe (`ROUTE_GEOMETRY` in `trip/trip.js`) ist einmal mit OSRM auf OpenStreetMap-Daten über die Zwischenhalte des Reiseplans berechnet und auf rund 200 m vereinfacht. Kilometer und Fahrzeiten sind Werte des Routenplaners ohne Abstecher.

## Admin

Beim ersten Öffnen von `admin.html` ein eigenes Passwort festlegen und einen GitHub-Token einfügen (Fine-grained, Repository `frankreich`, Contents: Read and write). Ein Token mit beiden Repos (`patagonien` und `frankreich`) funktioniert für beide Seiten.

**Restaurants und Stationen:** Im Admin bei jedem Tag unter «🍽️ Essen & Stationen» → «+ Vorschlag». Art wählen: Mittagessen, Abendessen, Café, Bar, Divebar (z. B. «Chez Mike») oder Station. Dazu Name, Ort, Zeit, Position, Link, Notiz und Status (Vorschlag, reserviert, besucht, verworfen). «📍 Suchen» sucht die Position über OpenStreetMap; ein Google-Maps-Link oder «Breite, Länge» geht auch. Gespeichert wird öffentlich in `data/lokale.json` als ein Commit. Die Vorschläge erscheinen beim Tag, als Pins im Filter «Kulinarik» und in einer Story mit `showLokale: true`. Bearbeiten und Entfernen über den Eintrag.

**Kosten und Kostenteilung (wie Splid):** 💰 Kosten → Mitreisende eintragen (Namen bleiben verschlüsselt) → Ausgaben mit Datum, Tag, Kategorie, Betrag, Währung und «bezahlt von» erfassen. Aufteilen gleich, nach Anteilen oder nach Beträgen auf die gewählten Personen. «Gemeinsam» ist die gemeinsame Kasse und zählt nicht zum Ausgleich. Der Bereich «⚖️ Ausgleich» zeigt den Saldo jeder Person und die kleinste Zahl von Überweisungen; «✓ Bezahlt» bucht die Rückzahlung. Ausgaben lassen sich mit einem Lokal (Kulinarik), einem Tag (z. B. Anreise mit dem TGV) oder einem Hotel verknüpfen und verorten (Ort, Koordinaten, 📍 aktueller Standort). Verknüpfte Ausgaben erscheinen beim Lokal, beim Tag («💰 Kosten des Tages») und im Admin als Filter «Kosten» auf der Karte. «↻ EZB-Kurse» holt die Tageskurse über die Frankfurter-API (CLP und ARS bleiben von Hand). Export als CSV oder JSON (Format nach dem Muster von Spliit, mit Ort und Bezug). Alles bleibt verschlüsselt in `data/admin.enc.json` und erst mit «🔒 Speichern» im Repo. Hintergrund: [Marktanalyse Kostenteilungs-Apps](https://github.com/MartinJutzMJU/patagonien/blob/main/docs/Marktanalyse_Kostenteilung.md).

**Anreise** (nur Reisen mit `TRIP.features.anreise`): Reiter «Anreise» mit Abschnitten für Zug, Flug, Bus, Fähre oder Mietauto (Hinreise, unterwegs, Rückreise), öffentlich in `data/anreise.json`. Der freie Zugang zeigt nur die eingetragenen Abschnitte mit Zeiten, Nummer, Anbieter, Status und Notiz, ohne Buchungslinks. Im Admin «+ Abschnitt» bzw. ✎; pro Abschnitt eine Auswahl der Buchungsseiten: Zug SBB, TGV Lyria, SNCF Connect, Deutsche Bahn, Trainline, Omio; Flug SWISS, Edelweiss, Google Flights, Skyscanner, Kayak, LATAM, Omio; Bus FlixBus; Fähre Direct Ferries; Mietauto Rentalcars, Sixt, Europcar, Hertz, Google Maps. Mit ↗ markierte Seiten öffnen die Suche mit Orten und Datum (Skyscanner und Kayak brauchen die Flughafencodes), die übrigen ihre Startseite. Die gewählte Seite wird beim Abschnitt gespeichert; der Buchungslink bleibt im Admin. «💰 Kosten» verknüpft die Ausgabe mit dem Abschnitt.

**Hotels** (nur Reisen mit `TRIP.features.hotels`): Suchen, Buchen und Rahmenbedingungen nur im Admin. Dort listet der Reiter «Hotels» alle Übernachtungen aus den Etappen («Übernachtung in X»), gleiche Orte hintereinander als ein Aufenthalt. Die Rahmenbedingungen (Erwachsene, Zimmer oder Einzelzimmer, Frühstück, Sterne, Mindestbewertung, kostenlos stornierbar, Parkplatz, Art, Preis bis) gehen mit Ort und Daten als Link an Booking.com und werden mit «Als Standard speichern» festgehalten. Pro Aufenthalt trägt der Admin Hotel, Link, Status (offen, Option, gebucht) und Notiz ein (`data/hotels.json`, ohne Preise). Der freie Zugang zeigt nur die festgelegten Hotels: Reiter, Pins und Abschnitt «Übernachtung» beim Tag erscheinen erst, wenn ein Hotel eingetragen ist. Die Booking-Filtercodes (`nflt`) sind nicht offiziell dokumentiert und können sich ändern.

## Storys

Sechs Storys entlang der Route, jede mit Punkten auf der Karte: Felsen und Klippen, D-Day 1944, Gezeiten, Bretonische Identität, Megalithen von Carnac, Kulinarik (mit den Vorschlägen aus `data/lokale.json`). Fakten aus öffentlichen Quellen (Wikipedia, Mémorial de Caen, UNESCO, INAO, Tourisme Bretagne u. a.), Stand Dezember 2026. Vor der Reise prüfen: Gezeitenzeiten für Juni 2027, Öffnungszeiten, Ausstellung des Teppichs von Bayeux (bis 11.07.2027 im British Museum in London), Führungen in Carnac.
