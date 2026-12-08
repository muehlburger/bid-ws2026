---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T2
datum: 2026-12-12
datei: konzept
titel: DataFrames
lernziele: [L8]
wiki: []
quellen: ["DDIA 2e, Kap. 3 „DataFrames, Matrices, and Arrays“ S. 105"]
klausurrelevant: true
status: Kern
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/konzepte/dataframes.md:a92b330d8300]
stand: 2026-12-08
version: 1
---
<!-- Auszug aus dem BID-Wiki (konzepte/dataframes.md), erzeugt am 2026-12-08 mit build_lernpaket.py. Nicht von Hand ändern. -->

# DataFrames

## In einem Satz

Ein DataFrame ist eine tabellenartige Datenstruktur in Werkzeugen der Datenanalyse, mit der sich Daten Schritt für Schritt filtern, verknüpfen, umformen und schließlich in Zahlenmatrizen für statistische Verfahren und Machine Learning überführen lassen.

## Warum das wichtig ist

Analystinnen und Data Scientists arbeiten selten direkt in der Datenbank. Sie holen einen Ausschnitt, probieren aus und formen um, bis ein Modell die Daten verarbeiten kann. Der DataFrame ist das Arbeitsmittel dieser Welt und die Brücke zwischen den Tabellen des Unternehmens und der Mathematik der Modelle.

## Wie es funktioniert

- Ein DataFrame ähnelt einer Tabelle: Zeilen, benannte Spalten, je Spalte ein Datentyp.
- Er bietet ähnliche Operationen wie SQL (filtern, gruppieren, verknüpfen), wird aber meist als Folge einzelner Befehle geschrieben statt als eine deklarative Abfrage.
- Dazu kommen Operationen, die über das relationale Modell hinausgehen, vor allem das Umformen von langen Tabellen in breite Matrizen (Pivot).

Links steht eine lange Tabelle mit einer Zeile je Bewertung (wer, was, wie viele Punkte). Rechts ist daraus eine Matrix geworden: eine Zeile je Person, eine Spalte je bewertetem Gegenstand, in den Zellen die Punkte. Die meisten Zellen sind leer; man nennt das dünn besetzt.

Modelle erwarten Zahlen. Deshalb werden andere Werte kodiert: Kategorien zum Beispiel per One-Hot Encoding, bei dem jede Ausprägung eine eigene Spalte mit 0 oder 1 bekommt. Diese Vorbereitung heißt Feature Engineering.

## Am Modehändler

Für die nächtliche Absatzprognose wird die Faktentabelle zu einer Matrix umgeformt: eine Zeile je Artikel und Filiale, eine Spalte je Kalenderwoche, in den Zellen die verkaufte Menge. Die meisten Zellen sind null, weil ein Artikel nicht jede Woche in jeder Filiale verkauft wird. Die Warengruppe wird One-Hot kodiert, der Feiertag als 0 oder 1. In der Lehrveranstaltung geschieht das im Notebook.

## Trade-offs und Entscheidungsregel

- DataFrames für Erkundung, Aufbereitung und Modelltraining.
- Nicht als dauerhafter Speicher und nicht für Buchungen: Sie bieten weder Mehrbenutzerbetrieb noch Transaktionen.
- Viele DataFrame-Werkzeuge halten alle Daten im Hauptspeicher eines Rechners. Übersteigt die Datenmenge diesen, helfen eine spaltenorientierte Engine wie DuckDB, ein sparsames Dateiformat wie Parquet oder eine verteilte Engine, siehe Dataflow Engine.
- Ein Großteil der Arbeit lässt sich vorab in SQL erledigen; in den DataFrame kommt dann nur das verdichtete Ergebnis.

## Typische Fehlvorstellungen

- „Ein DataFrame ist eine Datenbank.“ Er ist eine Arbeitsstruktur im Speicher eines Programms.
- „Für 50 Mio. Zeilen braucht man ein Cluster.“ Mit spaltenorientierter Speicherung und Voraggregation genügt meist ein Rechner.
- „Die Matrix ist nur eine andere Ansicht.“ Sie ist eine eigene, oft sehr große und dünn besetzte Darstellung.

## Selbsttest

1. Was leistet ein Pivot?
2. Eine Spalte Warengruppe hat fünf Ausprägungen. Wie viele Spalten entstehen beim One-Hot Encoding?
3. Richtig oder falsch: Ein DataFrame eignet sich als System of Record für Kassenbuchungen.

<details><summary>Lösung</summary>

1. Er formt eine lange Tabelle in eine breite Matrix um: Werte einer Spalte werden zu Spaltenüberschriften.
2. Fünf.
3. Falsch. Er ist eine flüchtige Arbeitsstruktur ohne Garantien.

</details>

## Frag deinen AI-Agenten

- *Erkläre mir DataFrames anhand der Seite `dataframes.md` im Lernpaket: zuerst in drei Sätzen für eine Managerin, dann technisch für einen Engineer, jeweils am Modehändler.*
- *Ich habe eine lange Tabelle mit Filiale, Woche und Menge. Erkläre mir ohne Code, wie daraus eine Matrix für ein Prognosemodell wird, und frage mich, welche Zellen leer bleiben.*
- *Stelle mir nacheinander drei Fragen zu DataFrames, warte jeweils auf meine Antwort und korrigiere sie nur anhand der Wiki-Seite; nenne die Stelle, auf die du dich stützt.*

## Verwandt

- [Star Schema](star-schema.md)
- DuckDB
- Parquet
- Vector Embeddings

## Quelle und Weiterlesen

- DDIA 2e, Kap. 3 „DataFrames, Matrices, and Arrays“ S. 105
