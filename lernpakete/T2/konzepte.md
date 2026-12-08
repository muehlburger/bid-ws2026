---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T2
datum: 2026-12-12
datei: konzeptpfad
titel: "Konzeptpfad T2"
lernziele: [L1, L3, L8]
wiki: [konzepte/skalenniveau-und-kenngroessen.md, konzepte/percentiles.md, konzepte/datenqualitaet-als-reliability.md, konzepte/timeliness-vs-integrity.md]
quellen: ["DDIA 2e, Kap. 2 „Average, Median, and Percentiles“ S. 40", "DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571"]
klausurrelevant: true
sprache: de-AT
erzeugt: false
stand: 2026-12-08
version: 1
---

# Konzeptpfad T2

Lies die Seiten in dieser Reihenfolge. **Pflicht** und **Kern** sind klausurrelevant und stehen auch in [T2_komplett.md](T2_komplett.md); **Ausblick** ist Vertiefung für Interessierte und wird in T2 nicht geprüft. Die Leitfrage sagt, worum es im Termin geht; die Seite erklärt das Konzept zeitlos. Jede Seite endet mit drei Selbsttestfragen. Drei Seiten kennst du schon aus dem Lernpaket T1 (Skalenniveau und Kenngrößen, Percentiles, Fault vs. Failure); sie stehen hier noch einmal, weil T2 sie prüft.

## Zyklus 1: Datenexploration – was sagt eine Spalte, was sagt eine Kenngröße?

| Nr. | Seite | Leitfrage im Termin | Lernziel | Status | Lesezeit |
|---|---|---|---|---|---|
| 1 | [Skalenniveau und Kenngrößen](konzepte/skalenniveau-und-kenngroessen.md) | Welches Diagramm und welche Kenngröße passen zum Merkmal? Was ist der Sonntag ohne Zeile? | L8 | Pflicht | 6 min |
| 2 | [Percentiles](konzepte/percentiles.md) | Warum beschreiben Median und p95 eine Verteilung besser als der Mittelwert, und wie rechnet die Rangregel? | L8 | Pflicht | 6 min |
| 3 | [DataFrames](konzepte/dataframes.md) | Welches Problem löst das Notebook, und welche Komplexität kauft es ein? | L8 | Kern | 4 min |
| 4 | [Star Schema](konzepte/star-schema.md) | Wie ist der Übungsdatensatz aufgebaut? (Vertiefung; wo das Thema geprüft wird, steht noch nicht fest) | L8 | Ausblick | 4 min |

## Zyklus 2: Datenqualität als Reliability – welcher Fehler darf durch?

| Nr. | Seite | Leitfrage im Termin | Lernziel | Status | Lesezeit |
|---|---|---|---|---|---|
| 5 | [Datenqualität als Reliability](konzepte/datenqualitaet-als-reliability.md) | Prüfregel, spätere Lieferung, Urteil: die drei Fragen an jeden Datenfehler | L3 | Pflicht | 7 min |
| 6 | [Fault vs. Failure](konzepte/fault-vs-failure.md) | Ist der Kassenausfall ein Fault oder ein Failure, und für welches System? | L1 | Pflicht | 5 min |
| 7 | [Timeliness](konzepte/timeliness.md) | Welche Fehler heilt der Lauf von morgen? | L3 | Pflicht | 5 min |
| 8 | [Integrity](konzepte/integrity.md) | Welche Fehler bleiben, bis jemand sie korrigiert? | L3 | Pflicht | 5 min |
| 9 | [Timeliness vs. Integrity](konzepte/timeliness-vs-integrity.md) | Warum geht Integrity vor Timeliness, wenn die Pipeline entscheiden muss? | L3 | Pflicht | 5 min |
| 10 | [ETL als Batch](konzepte/etl-als-batch.md) | Wo in der nächtlichen Strecke laufen die Prüfregeln? | L3 | Kern | 5 min |
| 11 | [Fault Tolerance](konzepte/fault-tolerance.md) | Wie verhindert die Pipeline, dass aus dem Fault einer Filiale der Failure der Prognose wird? | L1 | Kern | 5 min |
| 12 | [Kapitel 2: Nonfunctional Requirements](konzepte/kap-02.md) | Welche der vier Qualitäten beschreibt Datenqualität, und mit welcher Messgröße? | L1 | Kern | 5 min |
| 13 | [Idempotence](konzepte/idempotence.md) | Warum darf ein Nachlauf dieselben Zeilen noch einmal laden, ohne doppelt zu zählen? | L3 | Ausblick | 4 min |
| 14 | [Auditing](konzepte/auditing.md) | Wie prüft man gespeicherte Daten regelmäßig nach? | L3 | Ausblick | 4 min |
| 15 | [Selbsttest Kapitel 1 und 2](konzepte/fragen-kap-01-02.md) | Zwölf Fragen in den Formen der Klausur | L1 | Ausblick | 15 min |

Lesezeit für Pflicht und Kern: rund 60 Minuten, verteilt auf die Woche vor und nach dem Termin. Wer wenig Zeit hat, liest die Pflichtseiten und macht die Selbsttests; das reicht für Q2.
