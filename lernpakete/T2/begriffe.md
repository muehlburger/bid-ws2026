---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T2
datum: 2026-12-12
datei: begriffe
titel: Begriffe zu T2
lernziele: [L1, L3, L8]
wiki: []
quellen: []
klausurrelevant: true
sprache: de-AT
erzeugt: true
erzeugt_aus: [konzepte/skalenniveau-und-kenngroessen.md:95d5141fdd2d, konzepte/percentiles.md:50304cc5bca4, konzepte/dataframes.md:7628d257abca, konzepte/star-schema.md:05315f34bc58, konzepte/datenqualitaet-als-reliability.md:e1f6e5d46136, konzepte/fault-vs-failure.md:f337ce72b07f, konzepte/timeliness.md:f4a1500699a9, konzepte/integrity.md:b4e1d3a06c5d, konzepte/timeliness-vs-integrity.md:0861973f72ab, konzepte/etl-als-batch.md:a74462ddda83, konzepte/fault-tolerance.md:d09b10c0dd38, konzepte/kap-02.md:e1c850685087, konzepte/idempotence.md:94b159804401, konzepte/auditing.md:41faa4c8ea6a, konzepte/fragen-kap-01-02.md:e1e02d465c1a]
stand: 2026-12-08
version: 1
---

# Begriffe zu T2

Erzeugt aus den Konzeptseiten des Pakets (Abschnitt „In einem Satz“); nicht von Hand ändern. Fachbegriffe bleiben Englisch, die deutsche Erklärung steht in Klammern. Jede Zeile führt zur Seite mit Mechanismus, Beispiel am Modehändler und Selbsttest.

| Begriff | In einem Satz | Seite |
|---|---|---|
| DataFrames | Ein DataFrame ist eine tabellenartige Datenstruktur in Werkzeugen der Datenanalyse, mit der sich Daten Schritt für Schritt filtern, verknüpfen, umformen und schließlich in Zahlenmatrizen für statistische Verfahren und Machine Learning überführen lassen. | [DataFrames](konzepte/dataframes.md) |
| Datenqualität als Reliability | Datenqualität ist eine Frage der Reliability: Ein Datenfehler in der Quelle ist ein Fault, und eine Pipeline ist zuverlässig, wenn sie ihn erkennt, richtig einordnet und daraus keinen Failure macht, etwa eine falsche oder fehlende Prognose um 6 Uhr. | [Datenqualität als Reliability](konzepte/datenqualitaet-als-reliability.md) |
| ETL als Batch | ETL (Extract, Transform, Load) als Batch bedeutet: In regelmäßigen Läufen werden Daten aus operativen Systemen entnommen, bereinigt und umgeformt und in die Analyseumgebung geladen. | [ETL als Batch](konzepte/etl-als-batch.md) |
| Fault Tolerance | Fault Tolerance (Fehlertoleranz) ist die Fähigkeit eines Systems, seinen Dienst weiter zu erbringen, obwohl bestimmte Teile fehlerhaft sind. | [Fault Tolerance](konzepte/fault-tolerance.md) |
| Fault vs. Failure | Ein Fault (Fehlerzustand) liegt vor, wenn ein Teil des Systems nicht mehr richtig arbeitet; ein Failure (Ausfall) liegt vor, wenn das System als Ganzes den geforderten Dienst nicht mehr erbringt. | [Fault vs. Failure](konzepte/fault-vs-failure.md) |
| Integrity | Integrity (Integrität) bedeutet, dass Daten unbeschädigt sind: nichts geht verloren, nichts ist doppelt, widersprüchlich oder falsch; eine Verletzung bleibt bestehen, bis jemand sie findet und repariert. | [Integrity](konzepte/integrity.md) |
| Kapitel 2 – Defining Nonfunctional Requirements | Funktionale Anforderungen sagen, was ein System tun soll. Nichtfunktionale Anforderungen (Nonfunctional Requirements) sagen, wie gut: wie schnell, wie zuverlässig, bei welcher Last, mit welchem Pflegeaufwand. Das Kapitel gibt diesen vier Eigenschaften eine genaue Bedeutung und Messgrößen. Damit wird aus dem Wunsch *schnell und stabil* etwas, das sich vereinbaren, prüfen und bezahlen lässt. | [Kapitel 2 – Defining Nonfunctional Requirements](konzepte/kap-02.md) |
| Percentiles | Ein Percentile (Perzentil) gibt an, unter welchem Wert ein bestimmter Anteil aller Messungen liegt: Beim 95. Perzentil (p95) der Response Time sind 95 von 100 Anfragen schneller und 5 langsamer. | [Percentiles](konzepte/percentiles.md) |
| Skalenniveau und Kenngrößen | Das Skalenniveau eines Merkmals (nominal, ordinal, metrisch) bestimmt, welches Diagramm und welche Kenngröße sinnvoll sind; bei schiefen Verteilungen beschreibt der Median den typischen Fall, der Mittelwert das Gesamtvolumen. | [Skalenniveau und Kenngrößen](konzepte/skalenniveau-und-kenngroessen.md) |
| Timeliness | Timeliness (Aktualität) ist die Eigenschaft, dass Nutzer den Zustand eines Systems auf aktuellem Stand sehen; eine Verletzung ist vorübergehend und heilt durch Warten. | [Timeliness](konzepte/timeliness.md) |
| Timeliness vs. Integrity | Timeliness fragt, ob die Daten aktuell sind; Integrity fragt, ob sie richtig sind. Fehlende Aktualität heilt durch Warten, fehlende Richtigkeit nur durch Reparatur. | [Timeliness vs. Integrity](konzepte/timeliness-vs-integrity.md) |
