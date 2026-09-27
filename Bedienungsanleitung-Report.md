# Bedienungsanleitung: ME.CFS.report

ME.CFS.report ist ein Werkzeug für PC, Laptop oder Tablet, mit dem du aus deinen Tracker-Daten einen **konfigurierbaren Arztbericht (PDF)** erstellst. Alles passiert lokal in deinem Browser — es wird nichts hochgeladen.

## 1. Daten laden

Es gibt drei Wege, deine Daten in das Tool zu bekommen:

* **Tracker:** übernimmt die Daten direkt aus dem ME/CFS-Symptom-Tracker, wenn du beide im selben Browser nutzt.
* **CSV/JSON:** lädt die vom Tracker exportierte CSV- oder JSON-Datei.
* **Beispiel:** zeigt erfundene Daten, um das Tool auszuprobieren.

## 2. Konfiguration (linke Seitenleiste)

Alles, was du links änderst, aktualisiert sofort die Vorschau rechts.

### Kopfdaten

* **Titel** — Überschrift des Berichts.
* **Patient:in / Geburtsdatum / Behandelnde:r Arzt:in** — erscheinen im Berichtskopf, wenn ausgefüllt.
* **Freitext / Kommentar** — z. B. der Anlass des Berichts.

### Zeitraum

* **Alle / 90 Tage / 30 Tage** — begrenzt den Bericht auf die letzten Tage.

### Abschnitte

Jeder Abschnitt lässt sich einzeln ein-/ausschalten:

* **Crash-Risiko** — regelbasierte Ampel (stabil / beobachten / hohes Risiko) mit Begründung und Kennzahlen.
* **Verlauf** — Liniendiagramme der Werte, die du unter „Diagramme" ausgewählt hast.
* **Vergleich** — mehrere Messwerte in einem Diagramm übereinander (Gruppen unter „Diagramme").
* **Heatmap** — alle Tage × Symptombereiche.
* **Symptombereiche** — Mittelwert/Median/Min/Max je Bereich.
* **PEM-Episoden** — Liste der eingetragenen Crashes.
* **Notizen/Kontext** — deine täglichen Notizen.

### Diagramme

Hier wählst du aus, **welche Werte** angezeigt werden — praktisch alle erfassten Messwerte stehen zur Verfügung.

* **Verlauf-Werte:** aufklappbares Panel mit Suchfeld und einer nach Bereichen gruppierten Liste. Jeder angehakte Wert bekommt ein eigenes Liniendiagramm im Abschnitt „Verlauf".
* **Vergleiche:** Du kannst mehrere Vergleichs-Gruppen anlegen („+ Vergleich hinzufügen"), jede mit eigener Wert-Auswahl, und wieder entfernen. Eine Gruppe zeigt alle angehakten Werte **übereinander** in einem Diagramm.
* Das Suchfeld filtert die Liste sofort (z. B. nach „Schmerz" oder „Puls").

### Layout

* **Seitengröße** — A4 oder Letter (für den Druck).
* **Schriftgröße** — Normal oder Groß.

## 3. Das Vergleichs-Diagramm (mehrere Werte übereinander)

Im Vergleichs-Diagramm werden mehrere Messwerte als farbige Linien in **einem** Diagramm gezeichnet.

* Haben alle gewählten Werte **dieselbe Skala** (z. B. drei 0–4-Werte), zeigt die Achse die **Rohwerte**.
* Sind die Skalen **gemischt** (z. B. Zustand 0–10 und Fatigue 0–4), wird jeder Wert automatisch auf **0–100 % seines Skalenbereichs** umgerechnet. Ein Hinweis im Diagramm und die Legende (mit Original-Skala) machen das transparent.

## 4. PDF erstellen

Klicke oben rechts auf **„Drucken / PDF"**. Im Druckdialog wählst du „Als PDF speichern". Es wird nur der Bericht gedruckt — Kopfleiste und Konfiguration werden ausgeblendet.

## 5. Wichtiger Hinweis

Der Bericht wurde automatisch aus deinen selbst erfassten Daten erstellt. Er dient als Übersicht für medizinisches Fachpersonal und ersetzt keine ärztliche Diagnose oder Behandlung.
