# ME/CFS Apps

**🌐 Apps:**
- **Tracker:** [https://junk495.github.io/ME.CFS/](https://junk495.github.io/ME.CFS/)
- **Auswertung (ME.CFS.graph):** [https://junk495.github.io/ME.CFS.graph/](https://junk495.github.io/ME.CFS.graph/)

## Worum geht es?

Zwei kostenlose, offline-fähige Web-Apps (PWA) für Menschen mit ME/CFS – entwickelt von Betroffenen für Betroffene:

- **ME/CFS-Symptom-Tracker** erfasst deine täglichen Symptome, Belastung und PEM-Crashes.
- **ME.CFS.graph** wertet diese Daten grafisch aus (Verlauf, Heatmap, Crash-Risiko).

Beide Apps arbeiten **rein lokal** auf deinem Gerät – es gibt keinen Server, keine Cloud und keine Datenübertragung.

## Warum diese Apps?

Herkömmliche Excel-Tabellen zur Dokumentation (z. B. für GdB-Verfahren in Österreich oder ärztliche Begutachtungen) sind am Smartphone oft unübersichtlich und erfordern mühsames Scrollen. Diese Apps lösen das durch eine strikt vertikale, für Touch-Eingaben optimierte Oberfläche – und nehmen Rücksicht auf deine Energie (Pacing): An schlechten Tagen dauert die Dokumentation nur wenige Sekunden.

## Installation

Du kannst beide Apps direkt im Browser nutzen. **Wir empfehlen aber, sie als App zu installieren** (PWA): Sie starten dann über ihr eigenes Icon und laufen offline. Beim Tracker ist die Installation zusätzlich wichtig für die **Datensicherheit** — Browser können lokale Daten bei längerer Nicht-Nutzung löschen (iOS-Safari teils schon nach 7 Tagen, wenn die App **nicht** installiert ist).

Ein App-Store ist dafür **nicht** nötig:

1. Den Link im Browser öffnen (Chrome, Firefox oder Safari).
2. Die App „installieren":
   - **Android (Chrome):** Im Browser-Menü **„App installieren"** wählen.
   - **iOS (Safari):** Im Teilen-Menü **„Zum Home-Bildschirm"** wählen.
   - **Desktop (Chrome/Edge):** Auf das Install-Symbol in der Adressleiste klicken.
3. Danach startet die App über ihr Icon wie eine normale App – offline-fähig.

**Wichtig:** Auch als installierte App solltest du regelmäßig **exportieren** — das ist die einzige echte Sicherung deiner Daten.

## Kernfunktionen im Überblick

**Tracker**
- Pacing-optimierte Eingabe (Minimal / Standard / Messwerte) – an schlechten Tagen nur Sekunden.
- Auto-Save – kein manuelles Speichern nötig.
- Zeitreise – Einträge auch nachträglich für vergangene Tage erfassen.
- Export als CSV (Excel-lesbar) oder JSON (Backup & Import in den Graph).
- Arztbericht (PDF) – druckbare Zusammenfassung für Ärzt:innen.

**Graph**
- Trend – beliebige Messwerte als Zeitreihe mit persönlicher Baseline.
- Heatmap – alle Tage × Symptombereiche auf einen Blick.
- Crash-Risiko – transparente, regelbasierte Ampel (stabil / beobachten / hohes Risiko).
- Arztbericht – druckbare PDF-Zusammenfassung (aus dem Tracker aufgerufen).

Beide Apps: 100 % lokal, offline-fähig, reizarmes Dark-Design, keine externen Abhängigkeiten.

## 📚 Dokumentation

### Gemeinsam
- [Datenmodell](Datenmodell) — Feld-Referenz, Skalen-Richtungen, Export/Import, Risiko-Score.
- [Erläuterungen](Erlaeuterungen) — ME/CFS, PEM, 0–4-Skala, GdB (Österreich), Risiko-Regelwerk.

### Tracker
- [Bedienungsanleitung](Bedienungsanleitung-Tracker)
- [FAQ](FAQ-Tracker)
- [Dev-Guide](Dev-Guide-Tracker)

### Graph
- [Bedienungsanleitung](Bedienungsanleitung-Graph)
- [FAQ](FAQ-Graph)
- [Dev-Guide](Dev-Guide-Graph)

## Wichtiger medizinischer Hinweis

Beide Apps sind **kein Medizinprodukt** und **kein Diagnoseinstrument**. Sie ersetzen keine ärztliche Diagnose oder Behandlung. Die Crash-Risiko-Einschätzung ist eine Orientierungshilfe, keine Vorhersage.

## Technische Basis (Zusatzinfo)

Beide Apps sind statische Single Page Applications (SPA) auf GitHub Pages: HTML5, reines CSS, Vanilla JavaScript (ES6+), PWA (`manifest.json`, `sw.js`). Diagramme werden mit nativem Canvas gezeichnet – keine Frameworks, keine externen Bibliotheken, 100 % lokal.

## 🔗 Repositories

- **Tracker:** [junk495/ME.CFS](https://github.com/junk495/ME.CFS) — Changelog & Lizenz im Repo.
- **Graph:** [junk495/ME.CFS.graph](https://github.com/junk495/ME.CFS.graph) — Changelog & Lizenz im Repo.
