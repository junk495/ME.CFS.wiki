# Erläuterungen und fachliche Grundlagen

Dieses Dokument erklärt den fachlichen Hintergrund: ME/CFS, PEM, die verwendeten Skalen, die Dokumentation für den GdB (Österreich) und das Regelwerk des Crash-Risiko-Scores. Es richtet sich an interessierte Anwender:innen und Fachpersonal und ersetzt in keinem Fall eine ärztliche Diagnose.

**Wichtiger Hinweis:** Diese Apps sind **kein Diagnoseinstrument, kein Gutachten und kein Medizinprodukt**. Die Diagnose, der Ausschluss anderer Erkrankungen und GdB-Einschätzungen erfolgen ausschließlich durch qualifizierte Ärzt:innen bzw. die zuständige Behörde.

## 1. ME/CFS

Myalgische Enzephalomyelitis / Chronisches Fatigue-Syndrom (ME/CFS) ist eine komplexe, chronische Multisystemerkrankung. Leitsymptom ist die **Post-Exertional Malaise (PEM)**: eine unverhältnismäßige und oft verzögerte Verschlechterung nach Belastung.

## 2. Post-Exertional Malaise (PEM)

* **Verzögerung:** typischerweise **12–72 Stunden** nach der Belastung.
* **Dauer:** häufig Tage bis Wochen.
* **Auslöser:** körperliche, kognitive, emotionale oder sensorische (Reiz-)Belastung – oft schon bei geringer Intensität.

Für die Auswertung bedeutet das: Ein „guter" Tag mit hoher Belastung kann der Auslöser des nächsten Crashs sein. Deshalb betrachtet die Crash-Risiko-Einschätzung nicht nur die aktuellen Symptome, sondern auch die aktuelle Belastung und den Verlauf.

Die Erfassung eines Crashs erfolgt im Tracker **pacing-gerecht in zwei Schritten**, um die kognitive Belastung im Akutfall zu minimieren:

* **Schritt 1 (Akut):** Am Tag des Crash-Beginns nur ein Zeitstempel und ggf. eine Kurznotiz zum Auslöser.
* **Schritt 2 (Auswertung):** Erst nach Abklingen (Tage später) zum Crash-Tag zurückspringen und rückwirkend auswerten.

**Warnung:** Es darf niemals eine absichtliche, provozierende Überlastung zur reinen Datenerhebung herbeigeführt werden! (Pacing hat oberste Priorität.)

## 3. Die Schweregrad-Skala (0 bis 4)

Zur Minimierung des kognitiven Aufwands nutzen fast alle Felder eine einheitliche Skala von 0 bis 4:

* **0 = Nicht vorhanden:** Kein Symptom, keine Einschränkung (Aktivität wie üblich).
* **1 = Leicht:** Bemerkbar, kaum Einschränkung.
* **2 = Mittel:** Klare Einschränkung; Pause/Reduktion/Hilfsmittel nötig.
* **3 = Schwer:** Stark; Aktivität nur stark reduziert oder mit Hilfe möglich.
* **4 = Sehr schwer:** Extrem; Aktivität nicht möglich, bett-/hausgebunden.

**Skalen-Richtung:**

* **Alle Skalen 0–4** (Symptome, Belastung, Pacing, Arbeitsfähigkeit, Teilhabe): **höher = schlechter/stärker**.
* **Zustand (0–10) und Bell (0–100): höher = besser.**

Diese Richtung wird bei der Trend-Anzeige und der Risiko-Berechnung berücksichtigt, damit ein sinkender Zustand korrekt als Verschlechterung erkannt wird.

## 4. Symptombereiche

Die Daten gliedern sich in Bereiche, die in der Heatmap sichtbar werden: **Schmerz**, **Kognition**, **Reize**, **Autonom/POTS**, **Neuroendokrin**, **Immun**, **MCAS**, **Schlaf**, **Funktion**.

## 5. Umgang mit Messwerten

Physiologische Daten (Puls, Blutdruck, Temperatur, SpO₂) sollten nur systematisch erfasst werden, wenn dies sicher möglich und medizinisch empfohlen ist. Belastungstests oder Stehtests (NASA Lean, Schellong-Test zur POTS-Diagnostik) dürfen nicht ohne fachliche Anleitung durchgeführt werden.

## 6. Dokumentation für den GdB (Österreich)

Nach der österreichischen Einschätzungsverordnung (BGBl. II Nr. 261/2010 idgF) werden dauerhafte Funktionsbeeinträchtigungen (> 6 Monate) nach Art, Schwere und Auswirkung auf die gesellschaftliche Teilhabe beurteilt.

* **Kein fixer Prozentsatz:** ME/CFS ist (aktuell) nicht als eigener fixer Prozentsatz hinterlegt; oft erfolgt eine analoge Beurteilung vergleichbarer Funktionsbeeinträchtigungen.
* **Gesamtbild zählt:** Bei mehreren Beeinträchtigungen (Komorbiditäten wie POTS, SFN, MCAS) werden Einzelwerte nicht addiert; das Gesamtbild und die Wechselwirkungen sind maßgeblich.

## 7. Regelwerk des Crash-Risiko-Scores

Die Einschätzung ist **transparent und regelbasiert** – kein „Black Box"-Lernen. Sie vergleicht die **letzten 3 Tage** mit dem **persönlichen Basisniveau** (Median der vorangegangenen 14 Tage).

**Sechs Faktoren (Warnpunkte, max. 10):**

1. **Symptom-Anstieg** (Fatigue, PEM, Belastung, Schlafqualität über dem Basisniveau)
2. **Zustand-/Bell-Abfall**
3. **Hohe aktuelle Belastung** (körperlich/kognitiv/Reize)
4. **Aktive PEM** (PEM heute)
5. **Schlaf** (Qualität schlecht oder Dauer sehr kurz)
6. **Objektive Überlastung** (Ruhepuls erhöht oder HRV gesunken)

Die Summe ergibt eine von drei Stufen:

| Punkte | Stufe | Bedeutung |
|---|---|---|
| 0–1 | 🟢 stabil | keine deutlichen Warnsignale |
| 2–3 | 🟡 beobachten | einzelne Warnsignale – Pacing besonders wichtig |
| ≥ 4 | 🔴 hohes Crash-Risiko | mehrere Warnsignale gleichzeitig |

Die genauen Schwellenwerte stehen im [Datenmodell](Datenmodell).

**Warum „Belastung" ein Warnsignal ist:** Da PEM verzögert auftritt, ist hohe Belastung bei bereits steigenden Symptomen ein wichtiger früher Hinweis – oft bevor der Crash messbar ist.

**Warum Ruhepuls und HRV Warnsignale sind:** Ein erhöhter Ruhepuls und eine gesunkene HRV können auf anhaltende körperliche Überlastung hinweisen. Da beide Werte auch durch andere Faktoren (z. B. Infekt, schlechte Nacht, Alkohol) beeinflusst werden können, fließen sie nur **konservativ** ein (max. 1 Warnpunkt).

## 8. Grenzen

* Die Risiko-Einschätzung ist eine **Orientierungshilfe**, keine verlässliche Vorhersage.
* Sie basiert ausschließlich auf selbst erfassten Daten; fehlende Einträge verringern die Aussagekraft.
* Sie ist **kein Diagnose- oder Medizinprodukt** und ersetzt keine ärztliche Beratung.

## Quellen und fachliche Grundlagen

* **ÖG ME/CFS (Für Ärzt:innen und Fachpersonal):** [https://mecfs.at/aerztinnen/](https://mecfs.at/aerztinnen/)
* **MedUni Wien (Diagnostik- und Ersttherapie-Algorithmus 2025):** [Zum PDF (Basisversorgung)](https://public-health.meduniwien.ac.at/fileadmin/content/OE/public-health/Primary_Care_Medicine/PDFs/2025.06.13_Empfehlung__Diagnostik-_und_Ersttherapie-Algorithmus_fuer_MECFS_auf_der_Basisversorgungsebene.pdf)
* **Österreichische Einschätzungsverordnung (RIS):** [Rechtsinformationssystem des Bundes](https://www.ris.bka.gv.at/GeltendeFassung.wxe?Abfrage=Bundesnormen&Gesetzesnummer=20006879)

## Datenschutz-Hinweis

Gesundheitsdaten sind hochsensibel. Beide Apps verarbeiten alle Daten **ausschließlich lokal** im Browser (Tracker: `localStorage`; Graph: flüchtig im Arbeitsspeicher). Es erfolgt keine Übertragung an externe Server. Bei der Export-Funktion liegt es in der Verantwortung der Nutzer:innen, die Datei sicher zu speichern und nur gezielt weiterzugeben.