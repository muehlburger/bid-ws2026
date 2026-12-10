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
erzeugt_aus: [konzepte/skalenniveau-und-kenngroessen.md:9a18e3438aeb, konzepte/percentiles.md:fa169d35b1c6, konzepte/dataframes.md:0d6484d3a403, konzepte/star-schema.md:3ce9284f7aa1, konzepte/datenqualitaet-als-reliability.md:4d7e94ffc89d, konzepte/fault-vs-failure.md:40e7238c33d2, konzepte/timeliness.md:63bf95e8f0cf, konzepte/integrity.md:1fc9d3dfa090, konzepte/timeliness-vs-integrity.md:a8e9069822b1, konzepte/etl-als-batch.md:5af785e67c6d, konzepte/fault-tolerance.md:99ffba25eca8, konzepte/kap-02.md:2727ff9a5aaf, konzepte/idempotence.md:8eface8dbee4, konzepte/auditing.md:1d235a2003c2, konzepte/fragen-kap-01-02.md:d0737512b8ec]
stand: 2026-12-10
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
