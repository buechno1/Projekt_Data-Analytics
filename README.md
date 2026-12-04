# On Time Despite the Weather?

**Wie stark beeinflussen Niederschlag, Temperatur und Schnee Zugverspätungen in der Schweiz?**

Projekt im Modul Data Analytics · Alexander Uhr · Joël Bitschnau · Noah Büchler

Repository: https://github.com/buechno1/Projekt_Data-Analytics

---

## Forschungsfrage

> Wie stark beeinflussen Niederschlag, Temperatur und Schnee die Wahrscheinlichkeit von Zugverspätungen, und unterscheidet sich dieser Effekt zwischen Fern- und Regionalverkehr?

| Hypothese | Inhalt |
|---|---|
| **H1** | Mehr Regen und Schnee erhöhen die Verspätungswahrscheinlichkeit signifikant. |
| **H2** | Fernverkehrszüge zeigen einen stärkeren Wettereffekt als Regionalzüge, weil sich Verspätungen auf langen Strecken aufsummieren. |
| **H3** | Das Wetter erklärt nur einen Teil der Verspätungen; Tageszeit und Linie spielen ebenfalls eine grosse Rolle. |

## Daten

| Quelle | Art | Inhalt |
|---|---|---|
| [opentransportdata.swiss](https://archive.opentransportdata.swiss/) | Archiv (Tagesdateien, CSV) | Ist-Daten: Soll- und Ist-Zeiten pro Halt, Zugart, Linie |
| [Open-Meteo Archive API](https://open-meteo.com/en/docs/historical-weather-api) | Web API | Stündliche Temperatur, Niederschlag, Schneefall pro Stadt |

**Stichprobe**
- **Wo:** Hauptbahnhöfe von Zürich, Bern, Basel, Genf, Lausanne, Winterthur
- **Wann:** 72 Tage im Jahr 2024, je 12 Tage pro Monat von Januar bis Juni
- **Was:** nur gemessene Zeiten (Status `REAL`), Züge, 06–21 Uhr
- **Verspätet:** `delayed = 1`, wenn die Verspätung mindestens 3 Minuten beträgt
- **Ausgeglichen:** 12'551 Halte pro Stadt und Zuggruppe, insgesamt **150'612 Halte**

**Vom Rohdatensatz zur Stichprobe**

| Schritt | Zeilen |
|---|---:|
| Gelesene Zeilen | 108'817'183 |
| In unseren 6 Städten | 28'632'888 |
| Nur Züge | 478'547 |
| Gemessen, 06–21 Uhr | 349'445 |
| Tagesobergrenze (zufällig) | 218'386 |
| Ausgeglichene Stichprobe | 150'612 |

Join-Schlüssel zwischen Zug- und Wetterdaten: **Stadt + Datum + Stunde**. Gespeichert in der SQLite-Datenbank `project_transit_weather.db`, Tabelle `transit_weather_data`.

## Aufbau des Repositorys

| Datei | Inhalt |
|---|---|
| `01_vorbereitung_daten.ipynb` | Datensammlung und Aufbereitung: Ist-Daten einlesen und filtern, Wetter über die API abrufen, Join, Ausgleich der Stichprobe, Speicherung in SQLite |
| `02_internationale_zuege.ipynb` | Rückmeldung aus der Konzeptpräsentation: Einfluss von Zügen aus dem Ausland (ICE, EC, TGV, RJX, NJ, TER) |
| `03_eda.ipynb` | Explorative Datenanalyse: Verteilung der Verspätungen, Zugarten (SQL), Tageszeit, Wetter, Monate, Korrelationen |
| `04_modell.ipynb` | Logistische Regression mit Modellbewertung und Gruppenvergleich Fern- vs. Regionalverkehr |
| `05_tests_clustering_karte.ipynb` | ANOVA, Kruskal-Wallis- und Chi-Quadrat-Test, k-means-Clustering der Wetterlagen, interaktive Karte |
| `karte_verspaetungen.html` | Interaktive Karte der sechs Bahnhöfe (im Browser öffnen) |
| `project_transit_weather.db` | SQLite-Datenbank mit dem fertigen Datensatz |
| `chart_*.png` | Grafiken aus den Notebooks |
| `requirements.txt` | Python-Pakete |

## Ausführen

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
pip install -r requirements.txt
```

Die Notebooks `02` bis `05` lesen direkt aus `project_transit_weather.db` und laufen ohne weitere Downloads.

Die `.venv` wurde mit [uv](https://docs.astral.sh/uv/) erstellt und enthält kein `pip`. Fehlende Pakete installiert man dort mit `uv pip install <paket>` (z.B. `uv pip install folium` für die Karte).

Um den Datensatz mit `01_vorbereitung_daten.ipynb` neu zu erstellen, müssen die Tagesdateien der Ist-Daten von [archive.opentransportdata.swiss](https://archive.opentransportdata.swiss/) in den Ordner `ist_daten/` gelegt werden (wegen ihrer Grösse nicht im Repository). Verwendete Tage 2024: 1.–12. Januar, 8.–19. Februar, 5.–16. März, 12.–23. April, 20.–31. Mai, 16.–27. Juni.

## Bisherige Ergebnisse

### Internationale Züge
- 9.3 % der Halte stammen von internationalen Zügen. Davon sind **22.5 % verspätet**, bei Schweizer Zügen 5.7 %.
- Basel (25 % internationale Halte) ist ohne diese Züge nicht mehr die unpünktlichste Stadt (10.7 % → 6.0 %).
- Die Spalte `international` wird deshalb im Modell als zusätzliche Variable berücksichtigt.

### EDA
- Nur rund **7 %** der Halte sind verspätet → unausgeglichene Klassen, Accuracy allein ist irreführend.
- Verspätungsquote nach Zugart: S-Bahn 3.8 %, IR 6.1 %, IC 8.2 %, internationale Züge 20–42 %.
- Deutliche Spitzen in der Morgen- und Abendspitze. Im Fernverkehr steigt die Quote abends bis 14.6 % (21 Uhr), im Regionalverkehr nicht.
- Wetter: trocken 6.8 %, leichter Regen 8.3 %, starker Regen 10.4 %, Schnee 12.1 %, Frost 10.9 %.

### Modell (logistische Regression, Training Jan–Mai, Test Juni)

| Variable | Odds Ratio | Bedeutung |
|---|---:|---|
| Regen (+1 mm/h) | 1.29 | Chance auf Verspätung +29 % (bei 3 mm/h ≈ 2.15-fach, ca. 7 % → 14 %) |
| Schnee (+1 cm/h) | 1.41 | +41 % |
| Frost (< 0 °C) | 1.76 | +76 % |
| Temperatur (+1 °C) | 1.01 | praktisch kein Effekt |
| Internationaler Zug | 4.20 | rund 4-fache Chance |
| Regionalverkehr (vs. Fernverkehr) | 0.60 | −40 % |
| Morgenspitze / Abendspitze / Abend | 1.72 / 1.49 / 1.82 | gegenüber Nebenzeit |

**Modellbewertung (Testdaten Juni, Schwellenwert 0.10):** Accuracy 84 %, Precision 18 %, Recall 37 %, F1 0.24, AUC 0.69.
Beim Standard-Schwellenwert 0.5 erkennt das Modell praktisch keine Verspätung (Recall ≈ 0), obwohl die Accuracy 93 % beträgt.

### Hypothesen

| Hypothese | Ergebnis |
|---|---|
| **H1** | ✅ bestätigt: Regen, Schnee und Frost erhöhen das Verspätungsrisiko signifikant |
| **H2** | ⚠️ teilweise: Fernzüge sind häufiger verspätet (Aufsummierung), der Effekt des lokalen Wetters ist aber in beiden Gruppen gleich gross |
| **H3** | ✅ bestätigt: Zugherkunft und Tageszeit wirken stärker als das Wetter; mässige Vorhersagegüte (AUC 0.69) |

### Statistische Tests

| Test | Vergleich | Ergebnis | p-Wert | Effektstärke |
|---|---|---|---|---|
| ANOVA | Fern- vs. Regionalverkehr | 1.47 vs. 0.88 Min., F = 825 | < 0.001 | eta² = 0.005 |
| ANOVA | 6 Städte | Basel 1.68 bis Bern 0.91 Min., F = 125 | < 0.001 | eta² = 0.004 |
| Kruskal-Wallis | beide Vergleiche (ohne Normalverteilungsannahme) | H = 605 bzw. 4'036 | < 0.001 | – |
| Chi-Quadrat | Anteil verspätet je Stadt | Chi² = 921.8, df = 5 | < 0.001 | Cramér's V = 0.078 |

Die Unterschiede sind signifikant, aber klein: Bei 150'000 Halten wird auch ein kleiner Effekt signifikant.

### k-means: Wetterlagen

Die 6'912 Wetterstunden wurden standardisiert und mit k = 4 geclustert (Wahl über Ellbogen-Methode und Silhouette-Wert):

| Wetterlage | Merkmale | Verspätete Halte |
|---|---|---:|
| Warm & trocken | ca. 18 °C, kaum Niederschlag | 7.3 % |
| Kühl & trocken | ca. 5 °C, kaum Niederschlag | 6.9 % |
| Starkregen | ca. 2.3 mm/h | 10.9 % |
| Schnee | ca. 0.9 cm/h bei ca. 3 °C | 13.5 % |

→ Bestätigt H1 mit einer unabhängigen Methode.

### Karte

Interaktive Karte (`karte_verspaetungen.html`) mit drei Ansichten:
- **Alle Züge:** Basel am unpünktlichsten (10.7 %), Winterthur am pünktlichsten (4.8 %).
- **Ohne internationale Züge:** Basel sinkt auf 6.0 %, Genf ist dann am unpünktlichsten (7.0 %).
- **Wettereffekt bei starkem Regen:** Genf am anfälligsten (+9.9 Prozentpunkte, 8.2 % → 18.1 %), Bern praktisch ohne Effekt (+0.1).

→ Der Einfluss des Wetters ist räumlich sehr unterschiedlich.

**Einschränkungen:**
- Das Wetter wird nur am Messbahnhof erfasst, nicht entlang der ganzen Strecke.
- Die Wetterdaten sind modelliert (Open-Meteo, Rasterzelle) und nicht am Bahnhof gemessen. Deshalb kann Schneefall auch bei leicht positiven Temperaturen auftreten.
- `precipitation` (mm) enthält Regen und Schnee als Wasseräquivalent; `snowfall` (cm) ist nur der Schneeanteil.
- Im Testmonat Juni gibt es weder Schnee noch Frost.
- Schnee und Starkregen sind selten (z.B. nur 43 Schneestunden); Werte für diese Lagen sind unsicherer.
- Mögliche weitere Ursachen (Störungen, Bauarbeiten, Unfälle) sind nicht in den Daten.

## Nächste Schritte

- [x] ANOVA (mit p-Wert): Verspätungsminuten zwischen Zuggruppen und Städten
- [x] k-means: Wettertypen bilden und Verspätungsquoten vergleichen
- [x] Karte der Bahnhöfe mit Verspätungsquoten (folium)
- [x] Code öffentlich auf GitHub
- [x] Präsentation: Results & Discussion, Conclusions, Reflexion zur KI-Nutzung, Anhang (Entwurf)
- [ ] Videoaufnahme (15 Min.) und Abgabe auf Moodle (10.1.2027)

## KI-Nutzung

Der Einsatz von KI ist im Modul ausdrücklich erwünscht. Wir dokumentieren hier ausführlich, **wofür** wir KI eingesetzt haben, **wie** wir damit gearbeitet haben, **was gut funktioniert hat** und **wo es Probleme gab**. Die Reflexion ist auch Teil der Präsentation (Folien 23–24).

### Eingesetzte Tools

| Tool | Einsatz |
|---|---|
| **Claude (Anthropic)** im Chat, mit Zugriff auf unseren Projektordner | Unterstützung beim Programmieren, Erklären von Methoden, Prüfen von Daten, Entwürfe für Notebook-Texte, README und Präsentation |
| **VS Code** mit Jupyter | Ausführen, Testen und Anpassen aller Notebooks durch uns |
| **Git / GitHub** | Versionierung; jeder Schritt wurde von uns geprüft und committet |

### Unsere Arbeitsweise mit KI

- **Forschungsfrage, Hypothesen und Entscheidungen lagen bei uns.** Die KI hat uns bei der Umsetzung unterstützt, zum Beispiel mit Code-Vorschlägen, Erklärungen und Textentwürfen.
- **Wir haben jede Aufgabe selbst formuliert**, zum Beispiel: „Kann man die internationalen Züge integrieren oder rausnehmen?“, „Die Erklärung zur ANOVA verstehe ich nicht, bitte ausführlicher“ oder „Die Karte muss ohne Klick verständlich sein“.
- **Wir haben jedes Notebook selbst ausgeführt** und die Ergebnisse geprüft. Wenn etwas nicht funktionierte, haben wir das Problem mit Screenshot oder Fehlermeldung zurückgemeldet und die Lösung gemeinsam mit der KI erarbeitet.
- **Wir haben nachgefragt, bis wir die Methoden selbst erklären konnten.** Das betrifft unter anderem Odds Ratios, die Umrechnung von Odds in Wahrscheinlichkeiten, Precision und Recall, die Prüfgrössen F und H sowie den Chi-Quadrat-Test.
- **Alle Zahlen in Präsentation und README stammen aus unseren Notebooks.**

### Einsatz nach Projektphase

| Phase | Unterstützung durch KI | Unser Anteil |
|---|---|---|
| **Rückmeldung zur Konzeptpräsentation** | Auswertung von Anteil und Verspätung internationaler Züge; Vorschlag, sie als Variable zu markieren statt zu entfernen | Rückmeldung des Dozenten eingebracht; Entscheid, die Züge in der Stichprobe zu behalten und als Kontrollvariable zu nutzen; Notebook `02` geprüft und eingebunden |
| **Datenbank** | SQL-Befehl, um die Spalte `international` nachträglich in SQLite zu ergänzen; Anpassung der Pipeline | Code in `01_vorbereitung_daten.ipynb` eingefügt und ausgeführt |
| **Explorative Datenanalyse** | Entwurf für `03_eda.ipynb` mit Tabellen, Grafiken und ersten Interpretationen | Ausgeführt, geprüft, Notebooks neu nummeriert, Verweise angepasst |
| **Modell** | Code für logistische Regression, Train/Test-Split, Gütemasse und Gruppenmodelle; Erklärung der Gütemasse | Ergebnisse hinterfragt (z.B. H2: „Die Aufsummierung stimmt doch trotzdem?“) → Interpretation zu „teilweise bestätigt“ präzisiert; Erklärungen und Rechenbeispiel (3 mm Regen) ergänzt |
| **Statistische Tests** | Code für ANOVA, Kruskal-Wallis und Chi-Quadrat inkl. Effektstärken; ausführliche Erklärungen | Ausführlichere Erklärungen eingefordert (F vs. H, kritische Werte); lesbare p-Werte („< 0.001“) verlangt |
| **k-means** | Code für Standardisierung, Ellbogen-Methode, Silhouette und Clustering | Grafik kritisch geprüft: Frage nach den Einheiten von Regen und Schnee sowie nach Schneefall bei +5 °C |
| **Datenprüfung** | Nachgeprüft, dass `precipitation` den Schnee als Wasseräquivalent enthält (Verhältnis Schnee/Niederschlag nie über 0.70) | Die Frage aufgeworfen; Erklärung als Einschränkung übernommen |
| **Karte** | Code für die folium-Karte in mehreren Iterationen | Im Browser getestet, Probleme zurückgemeldet; verlangt, dass Grösse, Farbe und Wettereffekt direkt auf der Karte verständlich sind |
| **Dokumentation** | Entwürfe für README, Markdown-Zellen und Präsentation | Überprüft, korrigiert und ergänzt; Präsentation im eigenen Design |

### Vorteile

- **Tempo:** Analysen, Grafiken und Dokumentation konnten wir deutlich schneller umsetzen als ohne KI.
- **Erklärungen auf Nachfrage:** Die KI hat Methoden Schritt für Schritt und mit unseren eigenen Zahlen erklärt, zum Beispiel wie aus einer Odds Ratio von 1.29 bei 3 mm Regen eine Wahrscheinlichkeit von ca. 14 % statt 7 % wird.
- **Datenprüfung:** Auf unsere Nachfrage hin hat die KI die Daten direkt überprüft, zum Beispiel ob Schnee im Niederschlag enthalten ist. Sie hat auch die Rückmeldung des Dozenten mit Zahlen belegt.
- **Einheitliche Dokumentation:** Notebooks, README und Präsentation verwenden dieselben Zahlen und Begriffe.
- **Lernen:** Durch das Nachfragen haben wir die Methoden besser verstanden, als wenn wir nur Code kopiert hätten.

### Nachteile und was nicht funktioniert hat

| Problem | Was passiert ist | Lösung |
|---|---|---|
| **Autosave in VS Code** | Änderungen der KI an Notebooks, die bei uns geöffnet waren, wurden vom Autosave sofort wieder überschrieben. | Neue Dateinamen verwenden bzw. Änderungen selbst einfügen; Dateien vor KI-Änderungen schliessen |
| **pip fehlte** | `%pip install folium` scheiterte, weil unsere `.venv` mit uv ohne pip erstellt wurde. | `uv pip install folium` im Terminal |
| **KI konnte nicht alles ausführen** | `statsmodels` und `folium` waren in der Umgebung der KI nicht installiert. Der Code wurde dort mit Ersatzberechnungen geprüft. | Ausführung und Kontrolle bei uns |
| **Karte: Darstellung zerstört** | Ein Vorschlag der KI (`display(HTML(...))`) hat die ganze Notebook-Darstellung in VS Code verstellt. | Vorschlag rückgängig gemacht, Ausgabe gelöscht, Karte im Browser öffnen |
| **Karte: wurde nicht geladen** | Ein Skript zum Umschalten der Legende lief vor der Kartenerstellung, die Karte blieb leer. | Skript erst nach dem Laden der Seite ausführen |
| **Karte: Hintergrund** | CartoDB verlangt inzwischen einen API-Key, OpenStreetMap blockierte die Kacheln lokal. | Wechsel auf Esri-Kartenhintergrund |
| **Karte: Lesbarkeit** | Beschriftungen und Kreise überlappten, und ohne Erklärung war unklar, was Grösse und Farbe bedeuten. | Mehrere Iterationen: kleinere Kreise, Namensschilder, drei getrennte Ansichten, wechselnde Legende |
| **Veraltete Verweise** | Nach unserer Umbenennung der Notebooks verwies ein Text noch auf den alten Dateinamen. | Von uns korrigiert |
| **Zu technische Erklärungen** | Die ersten Erklärungen zur ANOVA und zum Chi-Quadrat-Test waren für uns schwer verständlich. | Ausführlichere Erklärungen mit Beispielen und kritischen Werten eingefordert |
| **Zu einfache Interpretation** | Die erste Interpretation zu H2 lautete „nicht bestätigt“, obwohl die Aufsummierung von Verspätungen in den Daten sichtbar ist. | Nach unserer Rückfrage zu „teilweise bestätigt“ präzisiert |
| **Verbindung** | Der Zugriff der KI auf unseren Ordner war zeitweise unterbrochen. | Datei manuell übernommen |

### Fazit zur KI-Nutzung

KI hat unsere Arbeit stark beschleunigt und uns beim Verstehen der Methoden geholfen. Sie ist aber ein Werkzeug und kein Ersatz für eigenes Verständnis. Mehrere Vorschläge funktionierten nicht auf Anhieb, und einzelne Interpretationen mussten wir korrigieren. Entscheidend war, dass wir jedes Ergebnis selbst ausgeführt, geprüft und hinterfragt haben. Unsere wichtigsten Learnings:

1. Jedes Ergebnis selbst prüfen, ausführen und vergleichen.
2. Nachfragen, bis wir eine Methode selbst erklären können.
3. In kleinen Schritten arbeiten und oft committen.
4. Dateien schliessen, bevor die KI sie ändert, oder Änderungen selbst einfügen.
5. Entscheidungen und Interpretation bleiben beim Team.
