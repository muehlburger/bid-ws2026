---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: konzept
titel: "Kapitel 11: Batch Processing (Wegweiser)"
lernziele: [L11]
wiki: []
quellen: ["DDIA 2e, Kap. 11 „Batch Processing“ S. 451", "DDIA 2e, Kap. 11 „Batch Processing with Unix Tools“ S. 454", "DDIA 2e, Kap. 11 „Batch Processing in Distributed Systems“ S. 457", "DDIA 2e, Kap. 11 „Batch Processing Models“ S. 466", "DDIA 2e, Kap. 11 „Batch Use Cases“ S. 476", "DDIA 2e, Kap. 11 „Summary“ S. 481"]
klausurrelevant: false
status: Ausblick
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/kapitel/kap-11.md:5c128c74462f]
stand: 2026-12-20
version: 1
---
<!-- Auszug aus dem BID-Wiki (kapitel/kap-11.md), erzeugt am 2026-12-20 mit build_lernpaket.py. Nicht von Hand ändern. -->

# Kapitel 11: Batch Processing (Wegweiser)

## Worum es geht

Kapitel 11 beantwortet die Frage, wie man sehr große, abgeschlossene Datenmengen auswertet, wenn das Ergebnis nicht sofort gebraucht wird. Es beginnt bewusst klein, mit einer Auswertung auf einem einzigen Rechner, und fragt erst danach, was sich ändert, wenn die Daten nicht mehr auf einen Rechner passen: Wo liegen sie, wer verteilt die Arbeit, wie kommen zusammengehörige Datensätze zueinander? Das Kapitel trägt den Kurs, weil das Curriculum verteilte Dateisysteme und MapReduce verlangt. Der Fall dazu ist die nächtliche Absatzprognose des Modehändlers aus rund 50 Mio. Umsatzzeilen.

## Kernfragen des Kapitels

1. Was macht einen Batch-Job aus, und warum ist er so gut wiederholbar?
2. Wie speichert man Dateien, die für einen Rechner zu groß sind?
3. Wer verteilt die Arbeit im Cluster und was geschieht bei Ausfällen?
4. Wie bringt man gleiche Schlüssel über Rechnergrenzen zusammen?
5. Wofür wird Batch im Unternehmen eingesetzt, und wie gelangt das Ergebnis zur Anwendung?

## Konzeptseiten in empfohlener Reihenfolge

| Schritt | Seite | In einer Zeile |
|---|---|---|
| 1 | Batch Processing | begrenzte Eingabe, neue Ausgabe, Durchsatz als Kennzahl |
| 2 | Unix-Pipeline als Batch | Batch auf einem Rechner als Denkmodell |
| 3 | Sortieren vs. Hash-Aggregation | zwei Wege zum „Summe je Schlüssel“ |
| 4 | Distributed Filesystem | Blöcke, Datenknoten, Metadaten-Dienst |
| 5 | HDFS: Blöcke und Replikation | Blockzahl und Speicherbedarf rechnen |
| 6 | Object Store | Speicherdienst mit unveränderlichen Objekten |
| 7 | Distributed Filesystem vs. Object Store | gekoppelt oder getrennt speichern und rechnen |
| 8 | Job Orchestration | Tasks verteilen, Jobs zu Workflows reihen |
| 9 | Shuffle | gleiche Schlüssel zusammenbringen |
| 10 | MapReduce | Map, Shuffle, Reduce händisch rechnen |
| 11 | Dataflow Engine | ganze Auswertung als ein Job |
| 12 | MapReduce vs. Dataflow Engine | warum MapReduce abgelöst wurde |
| 13 | Joins im Batch | Sort-Merge-Join über den Shuffle |
| 14 | Batch Use Cases | ETL, Analytics, Machine Learning, Serving |
| 15 | ETL als Batch, [ML als Batch](ml-als-batch.md), Serving Derived Data | die Einsatzfelder im Einzelnen |

Werkzeuge als Beispiele: HDFS, Spark, Airflow. Selbsttest: Fragen zu Kapitel 11 und 12.

## Lesehinweis

Für die Klausur zählen die Schritte 1, 4, 5, 9 und 10 am meisten: Eigenschaften von Batch, Aufbau eines verteilten Dateisystems, Blockrechnung, Shuffle und die MapReduce-Tabelle. Wer wenig Zeit hat, liest diese fünf Seiten und rechnet die Aufgaben im Selbsttest. Die Dramaturgie im Kurs stellt den Shuffle als Problem vor MapReduce als Lösung; das Buch reiht umgekehrt. Bewusst nicht als eigene Seiten ausgeführt sind die Einzelheiten der Ressourcenzuteilung im Cluster, die Varianten von Abfragesprachen und die Unterschiede zwischen DataFrame-Bibliotheken. Leitfrage beim Lesen: Welches Problem zwingt zu dieser zusätzlichen Komplexität? Der Anschluss ist Kapitel 12, das dieselben Ideen auf endlose Eingaben überträgt.

## Quelle und Weiterlesen

- DDIA 2e, Kap. 11 „Batch Processing“ S. 451
- DDIA 2e, Kap. 11 „Batch Processing with Unix Tools“ S. 454
- DDIA 2e, Kap. 11 „Batch Processing in Distributed Systems“ S. 457
- DDIA 2e, Kap. 11 „Batch Processing Models“ S. 466
- DDIA 2e, Kap. 11 „Batch Use Cases“ S. 476
- DDIA 2e, Kap. 11 „Summary“ S. 481
