---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T2
datum: 2026-12-12
datei: konzept
titel: ETL als Batch
lernziele: [L3]
wiki: []
quellen: ["DDIA 2e, Kap. 11 „Extract–Transform–Load“ S. 476"]
klausurrelevant: true
status: Kern
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/konzepte/etl-als-batch.md:6a07f7180e75]
stand: 2026-12-08
version: 1
---
<!-- Auszug aus dem BID-Wiki (konzepte/etl-als-batch.md), erzeugt am 2026-12-08 mit build_lernpaket.py. Nicht von Hand ändern. -->

# ETL als Batch

## In einem Satz

ETL (Extract, Transform, Load) als Batch bedeutet: In regelmäßigen Läufen werden Daten aus operativen Systemen entnommen, bereinigt und umgeformt und in die Analyseumgebung geladen.

## Warum das wichtig ist

Operative Systeme wie Kassen und Onlineshop sind für den laufenden Betrieb gebaut, nicht für Auswertungen über Jahre. ETL ist die Brücke zwischen beiden Welten (Operational vs. Analytical Systems). Die Qualität jeder Kennzahl und jedes Modells hängt an dieser Strecke; Fehler hier vererben sich in alles Folgende.

## Wie es funktioniert

- **Extract:** Daten aus den Quellen holen, als Abzug oder als Änderungsstrom (Change Data Capture).
- **Transform:** Formate vereinheitlichen, Dubletten entfernen, Fehlwerte behandeln, Schlüssel abgleichen, mit Stammdaten verbinden.
- **Load:** Ergebnis in Data Warehouse oder Lakehouse schreiben.

Wird erst geladen und dann im Zielsystem umgeformt, spricht man von ELT. Batch eignet sich aus drei Gründen: Die Schritte lassen sich je Datensatz parallel ausführen; der Lauf ist wiederholbar, weil die Rohdaten unverändert liegen bleiben; und ein Workflow Scheduler (Job Orchestration) macht Abhängigkeiten, Verspätungen und Fehler sichtbar. Weil viele Teams Daten liefern und nutzen, braucht die Strecke klare Zuständigkeit und vereinbarte Schemas (Schema Evolution).

## Am Modehändler

Die 42 Filialen liefern ihre Bons aus dem Kassensystem, der Onlineshop aus seiner Bestelldatenbank. Die nächtliche Strecke holt beide, bringt Datum und Währung in ein Format, entfernt Testbons, ordnet Retouren dem ursprünglichen Kauf zu und ergänzt Warengruppe und Filialregion. Das Ergebnis ist eine einheitliche Umsatztabelle, aus der Dashboard und Prognose lesen. Meldet eine Filiale ihre Bons wegen einer Leitungsstörung erst am nächsten Tag, wird der betroffene Tag einfach neu geladen.

## Trade-offs und Entscheidungsregel

Batch-ETL ist einfach, robust und nachvollziehbar, liefert aber höchstens die Aktualität des Laufintervalls. Wer Minuten braucht, verkürzt das Intervall oder stellt auf einen Änderungsstrom um und zahlt dafür mit mehr Betriebsaufwand. Regel: Rohdaten immer unverändert aufbewahren, Transformationen als Code versionieren, jeden Lauf wiederholbar halten ([Idempotence](idempotence.md)).

## Typische Fehlvorstellungen

- „ETL ist eine einmalige Migration.“ Es ist ein Dauerbetrieb mit Überwachung.
- „Transformation ist reine Technik.“ Jede Bereinigungsregel ist eine fachliche Entscheidung, etwa was als Storno gilt.
- „Mit ELT entfällt die Transformation.“ Sie wandert nur an eine andere Stelle.

## Selbsttest

1. Was unterscheidet ETL von ELT?
2. Warum sollen Rohdaten unverändert aufbewahrt werden?
3. Richtig oder falsch: Ein ETL-Lauf, der zweimal für denselben Tag startet, darf Umsätze doppelt laden.

<details><summary>Lösung</summary>

1. Die Reihenfolge: Bei ELT wird zuerst geladen und im Zielsystem umgeformt.
2. Damit sich die Transformation nach einem Fehler oder einer Regeländerung neu rechnen lässt.
3. Falsch. Der Lauf muss wiederholbar sein und den Tag ersetzen statt anhängen.

</details>

## Frag deinen AI-Agenten

- „Entwirf mit mir die ETL-Strecke für Kassenbons und frage bei jeder Bereinigungsregel nach der fachlichen Begründung.“
- „Prüfe meinen Vorschlag, Rohdaten nach dem Laden zu löschen.“

## Verwandt

- Batch Use Cases
- Data Warehouse
- Change Data Capture
- Airflow (Werkzeug)
- Data Integration

## Quelle und Weiterlesen

- DDIA 2e, Kap. 11 „Extract–Transform–Load“ S. 476
