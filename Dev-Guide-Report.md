# Entwickler-Handbuch: ME.CFS.report

Kurze technische Referenz für Wartung und Weiterentwicklung von **ME.CFS.report**.

## Projektstruktur

| Datei | Zweck |
|---|---|
| `index.html` | Einzige Seite: Kopfleiste (Import/PDF) + linke Konfigurations-Sidebar + rechte Vorschau |
| `style.css` | Reines CSS: Desktop/Tablet-Layout, Dark-Theme; Bericht hell für den Druck |
| `app.js` | Komplette Logik (Vanilla JS, IIFE) |
| `core.js` | Reine Hilfsfunktionen (Parsing, Statistik) — ohne DOM-Abhängigkeit |
| `README.md` / `CHANGELOG.md` / `LICENSE.md` | Einstieg, Versionshistorie, Lizenz + Haftungsausschluss |

## Datenkonventionen

* Import: Semikolon-getrenntes CSV (UTF-8) oder JSON — identisch zu Tracker/Graph.
* **null-Konvention:** leere Felder werden als `null` behandelt (nie 0).
* **Skalen-Richtung:** in `FIELD_DEFS` je Feld (`worse` / `better` / `neutral`).
* Datum: `YYYY-MM-DD` (Pflichtfeld `datum`).
* Ausführliche Feld-Referenz: siehe [Datenmodell](Datenmodell).

## Wo liegt was in `app.js`?

| Bereich | Funktionen |
|---|---|
| Konstanten | `FIELD_DEFS`, `DOMAINS`, `REPORT_METRICS`, `WORSENING_METRICS`, `LOAD_METRICS`, `OVERLAY_GROUPS`, `RECENT_WINDOW`, `BASELINE_WINDOW`, `PALETTE`, `METRIC_GROUPS`, `state` |
| Parser | `recordsFromCSV`, `recordsFromJSON`, `normalizeRecords` |
| Import | `loadRecords`, `updateStatus`, `handleFile`, `loadFromTracker`, `buildDemo`, `mulberry32` |
| Konfiguration | `val`, `secOn`, `getVisibleRecords`, `applyLayout` |
| Diagramm-Auswahl | `renderDiagramConfig`, `groupedCheckboxList`, `filterPicker`, `toggleVerlauf`, `toggleVergleichMetric`, `addVergleichGroup`, `removeVergleichGroup`, `updateCounts`, `findVergleichGroup`, `matchesSearch` |
| Diagramme | `drawTrend`, `drawHeatmap`, `drawOverlay`, `colorForScale`, `reportChart` |
| Skalen/Overlay | `scaleType`, `scaleUnit`, `normRangeFor`, `overlayYValue`, `overlayChartHeight` |
| Risiko | `metricStats`, `deltaText`, `computeRisk`, `riskFactorsHtml`, `riskTableHtml` |
| Bericht | `renderPreview`, `domainSummaryHtml`, `pemEpisodesHtml`, `notesHtml`, `escapeHtml`, `hasValue` |

`REPORT_METRICS` und `OVERLAY_GROUPS` sind nur die Startwerte; zur Laufzeit arbeitet die App mit `state.verlauf` / `state.vergleich`.

## Neues Feld hinzufügen (Checkliste)

1. In `FIELD_DEFS` ergänzen — **gleichzeitig** im Tracker (`EXPORT_COLUMNS`) und in der Graph-App (`FIELD_DEFS`).
2. Falls zugehörig: in `DOMAINS` aufnehmen.
3. Bei Relevanz für das Risiko: `WORSENING_METRICS` / `LOAD_METRICS` ergänzen und das Regelwerk im [Datenmodell](Datenmodell) aktualisieren.

## Release-Prozess

1. Code ändern.
2. `<meta name="app-version">` in `index.html` erhöhen (Semantic Versioning).
3. Eintrag in `CHANGELOG.md` mit derselben Versionsnummer ergänzen.
4. Pushen → GitHub Pages deployt automatisch.

## Lokale Entwicklung

* Keine Build-Tools. `index.html` direkt im Browser öffnen oder über einen lokalen Webserver laden.
* Den Daten-Vertrag mit `scripts/check.ps1` prüfen (`pwsh ./scripts/check.ps1`).

## Hinweise zur `.clinerules`

* Keine Frameworks, kein Build-Tool, kein Backend, keine externen Bibliotheken.
* Reines Vanilla JS + CSS, Diagramme mit nativem Canvas, 100 % lokal, bewusst **ohne PWA**.
* PDF-Ausgabe nur über `window.print()` + `@media print`.
