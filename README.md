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

**Kosten und Kostenteilung:** 💰 Kosten öffnet eine schlichte Kostenteilung nach dem Muster gängiger Apps. «Übersicht» zeigt den Saldo jeder Person (grün bekommt Geld, rot schuldet) und «Abrechnen» mit möglichst wenigen Zahlungen («Bezahlt» bucht die Zahlung); «mehr» öffnet Zusammenfassung, Gesamtkosten (Summe, pro Person, pro km, pro Tag, nach Tag), Personen, Wechselkurse (mit «Kurse der EZB holen») und Daten (Export CSV/JSON, Import aus Splid). «Ausgaben» listet alles nach Datum. «+» erfasst eine neue Ausgabe (Titel, Betrag, Währung, Von, Für: gleich, nach Anteilen oder nach Beträgen, Datum; unter «mehr» Kategorie, Tag, Lokal, Hotel, Anreise, Ort und Position), eine Zahlung oder eine Person. «Gemeinsame Kasse» als Zahler zählt zu den Kosten, nicht zum Ausgleich. Ausgaben aus einem Lokal, einem Tag, einem Hotel oder einem Abschnitt der Anreise werden vorbelegt und erscheinen dort; im Admin zeigt der Filter «Kosten» sie auf der Karte. Jede Änderung wird nach einer kurzen Pause automatisch verschlüsselt gespeichert (`data/admin.enc.json`, Commit über den GitHub-Token).

**Import aus Splid:** In Splid «Zusammenfassung» als Excel exportieren, im Admin unter 💰 → «mehr» → «Import aus Splid» wählen. Die Datei wird nur im Browser gelesen und nicht hochgeladen; übernommen wird sie verschlüsselt ins Bündel. Pro Ausgabe kommt der Kurs aus den CHF-Spalten der Datei, darum stimmen Salden und Summe genau mit Splid überein. Namen werden auf die Mitreisenden mit gleichem Vornamen abgebildet, die Kategorie aus dem Titel geschätzt, der Tag aus dem Datum. Ein erneuter Import ersetzt den vorherigen. Hintergrund: [Marktanalyse Kostenteilungs-Apps](https://github.com/MartinJutzMJU/patagonien/blob/main/docs/Marktanalyse_Kostenteilung.md). **Import Kostenliste (CSV):** 💰 → «mehr» → «Import Kostenliste (CSV)» mit den Spalten Kategorie, Position, Anbieter / Ort, Zeitraum / Datum, Beleg / Referenz, Betrag, Währung, Personen, Status, Bemerkungen. In der Vorschau wählen, wem persönliche Kosten gehören (Personen = 1) und wer gemeinsame bezahlt hat, und pro Zeile «nur …» oder «alle». Abgewählt sind Zeilen «zu prüfen», «Guthaben», «erlassen», «nicht belegt», Beträge ≤ 0 und mögliche Doppelungen mit bestehenden Ausgaben (gleiches Stichwort, ±3 Tage; der vorhandene Eintrag wird angezeigt). Hotels werden über den Namen mit dem Aufenthalt verknüpft, Flüge mit dem ersten Flug im Reiter Anreise. Beleg und Bemerkung bleiben als Notiz verschlüsselt; ein erneuter Import ersetzt den vorherigen.

**Anreise** (nur Reisen mit `TRIP.features.anreise`): Reiter «Anreise» mit Abschnitten für Zug, Flug, Bus, Fähre oder Mietauto (Hinreise, unterwegs, Rückreise), öffentlich in `data/anreise.json`. Der freie Zugang zeigt nur die eingetragenen Abschnitte mit Zeiten, Nummer, Anbieter, Status und Notiz, ohne Buchungslinks. Im Admin «+ Abschnitt» bzw. ✎; pro Abschnitt eine Auswahl der Buchungsseiten: Zug SBB, TGV Lyria, SNCF Connect, Deutsche Bahn, Trainline, Omio; Flug SWISS, Edelweiss, Google Flights, Skyscanner, Kayak, LATAM, Omio; Bus FlixBus; Fähre Direct Ferries; Mietauto Rentalcars, Sixt, Europcar, Hertz, Google Maps. Mit ↗ markierte Seiten öffnen die Suche mit Orten und Datum (Skyscanner und Kayak brauchen die Flughafencodes), die übrigen ihre Startseite. Die gewählte Seite wird beim Abschnitt gespeichert; der Buchungslink bleibt im Admin. «💰 Kosten» verknüpft die Ausgabe mit dem Abschnitt. Auf der Karte erscheint die Anreise in eigenem Stil in Violett: Flüge als gestrichelte Bögen (lange Strecken auf dem Grosskreis, Zwischenhalte über `via`), Zug als Schiene mit Schwellen, Bus gepunktet, Fähre gestrichelt, Mietauto als Pin; Pins an Abfahrt und Ankunft, das Verkehrsmittel in der Mitte, ein Klick öffnet den Abschnitt. Der Filter «Anreise» zoomt auf alle Abschnitte. Die Orte (`vonCoords`, `nachCoords`) sucht der Admin beim Speichern über OpenStreetMap, Flüge über den IATA-Code.

**Hotels** (nur Reisen mit `TRIP.features.hotels`): Suchen, Buchen und Rahmenbedingungen nur im Admin. Dort listet der Reiter «Hotels» alle Übernachtungen aus den Etappen («Übernachtung in X»), gleiche Orte hintereinander als ein Aufenthalt. Die Rahmenbedingungen (Erwachsene, Zimmer oder Einzelzimmer, Frühstück, Sterne, Mindestbewertung, kostenlos stornierbar, Parkplatz, Art, Preis bis) gehen mit Ort und Daten als Link an Booking.com und werden mit «Als Standard speichern» festgehalten. Pro Aufenthalt trägt der Admin Hotel, Link, Status (offen, Option, gebucht) und Notiz ein (`data/hotels.json`, ohne Preise). Der freie Zugang zeigt nur die festgelegten Hotels: Reiter, Pins und Abschnitt «Übernachtung» beim Tag erscheinen erst, wenn ein Hotel eingetragen ist. Die Booking-Filtercodes (`nflt`) sind nicht offiziell dokumentiert und können sich ändern. Die Hotel-Karte zeigt öffentlich Bilder, Name, Sterne, Art, Adresse, Ausstattung, Beschreibung und Links (Webseite, «Bilder & Bewertungen auf Booking», Karte, Telefon). Bilder: festgelegte Fotos aus der Galerie oder eigene Uploads (`img/hotels/`, ohne GPS-Daten), sonst automatisch eure Fotos bis 150 m vom Hotel während des Aufenthalts. Im Editor füllt «🔎 OSM» Adresse, Webseite, Telefon, Sterne und Position aus OpenStreetMap (© OpenStreetMap-Mitwirkende, ODbL; Quelle wird angezeigt). Bilder und Texte von Booking oder Hotel-Webseiten werden nicht kopiert (Urheberrecht); dafür gibt es die Links.

## Storys

Sechs Storys entlang der Route, jede mit Punkten auf der Karte: Felsen und Klippen, D-Day 1944, Gezeiten, Bretonische Identität, Megalithen von Carnac, Kulinarik (mit den Vorschlägen aus `data/lokale.json`). Fakten aus öffentlichen Quellen (Wikipedia, Mémorial de Caen, UNESCO, INAO, Tourisme Bretagne u. a.), Stand Dezember 2026. Vor der Reise prüfen: Gezeitenzeiten für Juni 2027, Öffnungszeiten, Ausstellung des Teppichs von Bayeux (bis 11.07.2027 im British Museum in London), Führungen in Carnac.
