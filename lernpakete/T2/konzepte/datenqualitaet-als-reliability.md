---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T2
datum: 2026-12-12
datei: konzept
titel: Datenqualität als Reliability
lernziele: [L3]
wiki: []
quellen: ["DDIA 2e, Kap. 2 „Reliability and Fault Tolerance“ S. 43", "DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571", "DDIA 2e, Kap. 11 „Extract–Transform–Load“ S. 476", "DDIA 2e, Kap. 13 „Trust, but Verify“ S. 575"]
klausurrelevant: true
status: Pflicht
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/konzepte/datenqualitaet-als-reliability.md:fa9e9e352f88]
stand: 2026-12-10
version: 1
---
<!-- Auszug aus dem BID-Wiki (konzepte/datenqualitaet-als-reliability.md), erzeugt am 2026-12-10 mit build_lernpaket.py. Nicht von Hand ändern. -->

# Datenqualität als Reliability

## In einem Satz

Datenqualität ist eine Frage der Reliability: Ein Datenfehler in der Quelle ist ein Fault, und eine Pipeline ist zuverlässig, wenn sie ihn erkennt, richtig einordnet und daraus keinen Failure macht, etwa eine falsche oder fehlende Prognose um 6 Uhr.

## Warum das wichtig ist

Jede nächtliche Pipeline bekommt fehlerhafte Zeilen: eine Kasse liefert nicht, ein Export schreibt doppelt, ein Datum steht im falschen Format. Wer das als Reliability versteht, entscheidet vor dem Bau: Welcher Fehler darf durch, welcher nie, und was tut die Pipeline, wenn er auftritt? Das ist Canvas-Feld 4 des Händlerfalls. Ohne Antwort lernt die Prognose aus Lücken „keine Nachfrage“ oder zählt Umsatz doppelt, und niemand merkt es.

## Wie es funktioniert

Drei Fragen je Fehlertyp, in dieser Reihenfolge (Setzung der LV auf den Begriffen des Buches):

1. **Prüfregel:** ein Satz, der den Fehler in der Pipeline erkennt und sich als Abfrage schreiben lässt.
2. **Was bewirkt eine spätere Lieferung?** Vier Antworten: Der Fehler heilt von selbst ([Timeliness](timeliness.md): der nächste Lauf hat die Daten), er bleibt ohne Korrektur bestehen ([Integrity](integrity.md): falsch gezählt bleibt falsch), er ist aus Stammdaten reparierbar, oder es ist gar kein Datenfehler.
3. **Urteil der Pipeline:** weiterlaufen, warnen und betroffene Zeilen zurückweisen, oder abbrechen.

| Fehler | Prüfregel | Spätere Lieferung | Urteil |
|---|---|---|---|
| Kasse liefert drei Tage nicht | Öffnungstage je Filiale ohne Zeile zählen | heilt von selbst, wenn nachgeliefert wird; sonst fehlender Wert, keine 0 | warnen, ohne diese Tage rechnen, Nachlauf |
| Doppelte Zeile | Schlüssel Datum, Variante, Filiale nur einmal | bleibt bestehen (Integrity) | entdoppeln, sonst zurückweisen und warnen |
| Datum als TT.MM.JJJJ | jede Zeile als ISO-Datum lesbar | bleibt bestehen: 03.11. wird still zum 11.03. | zurückweisen und warnen, Quelle korrigieren |
| Preis fehlt | Preis nicht leer und größer 0 | reparierbar aus der Preisliste | warnen, Menge zählen, Preis ergänzen |
| Menge 300 statt 3 | Tagesmenge unter einer Schwelle | bleibt bestehen | warnen und prüfen lassen |
| Topseller zwei Wochen ohne Zeile, Bestand null bestätigt | Variante ohne Zeile, Filiale verkauft weiter | kein Datenfehler: Stockout | weiterlaufen, als Stockout markieren |

Die Reihenfolge zählt: erst Datum normalisieren, dann Duplikate zählen, sonst übersieht die Duplikatprüfung Zeilen mit abweichendem Format. Zu jeder Diagnose gehört ein Beleg aus einer zweiten Quelle (Öffnungskalender, Kassenprotokoll, Preisliste, Bestandsführung); die Tabelle zeigt nur die Lücke, nicht die Ursache. Prüfregeln laufen im Transform-Schritt der [ETL-Strecke](etl-als-batch.md); das Buch nennt das Prüfen gespeicherter Daten [Auditing](auditing.md).

## Am Modehändler

Um 5:55 fehlt der Dienstag der Filiale 4; die Prognose ist um 6 Uhr fällig. Aus der Tabelle wissen wir nur: drei Öffnungstage ohne Zeile, Montag und Freitag sind da. Das Kassenprotokoll sagt, ob die Kasse ausgefallen ist (dann kommen die Zeilen vielleicht nach) oder ob die Daten verloren sind. Um 6 Uhr liefert die Pipeline die Prognose ohne diese Tage, kennzeichnet den Lauf als unvollständig und rechnet nach, wenn die Zeilen kommen. Der Fault der Kasse wird nicht zum Failure der Prognose; mit dem Vortag füllen würde eine Nachfrage lernen, die niemand beobachtet hat ([Fault vs. Failure](fault-vs-failure.md)).

## Trade-offs und Entscheidungsregel

- **Integrity vor Timeliness:** Lieber eine Stunde später oder ohne eine Filiale liefern als doppelt gezählte Umsätze; was einmal falsch im Modell gelernt ist, korrigiert kein späterer Lauf.
- Abbrechen ist fast immer falsch: Es macht aus dem Fault einer Quelle den Failure des Gesamtsystems. Zurückweisen und warnen hält den Lauf am Leben und den Fehler sichtbar.
- Jede Prüfregel kostet Laufzeit und Pflege; der Katalog bleibt kurz und wächst mit beobachteten Fehlern, nicht mit vermuteten ([Timeliness vs. Integrity](timeliness-vs-integrity.md)).

## Typische Fehlvorstellungen

- „Fehlende Tage füllen wir mit 0.“ Nur eine strukturelle 0 (geschlossen) ist eine 0; ein Kassenausfall ist ein fehlender Wert.
- „Eine Filiale fehlt, also abbrechen.“ Das ist der Failure, den Reliability verhindern soll.
- „Datenqualität ist Sache der Datenbereinigung vor der Analyse.“ Sie ist eine Eigenschaft der Pipeline, mit Prüfregel, Urteil und Beleg, jede Nacht.

## Selbsttest

1. Ein Export liefert dieselbe Zeile zweimal. Heilt der Fehler durch den Lauf von morgen?
2. Welche Prüfregel findet den Fehler „03.11.2025“ zwischen ISO-Daten, und was wäre die Gefahr beim stillen Umdeuten?
3. Um 5:30 fehlt die Preisliste des Tages, alle Mengen sind da. Was liefert die Pipeline um 6 Uhr?

<details><summary>Lösung</summary>

1. Nein. Doppelt gezählt bleibt doppelt (Integrity); die Pipeline muss entdoppeln oder die Zeilen zurückweisen.
2. „Jede Zeile muss als ISO-Datum lesbar sein.“ Gefahr: Der Umsatz landet am 11. März statt am 3. November, in einer anderen Saison.
3. Die Mengenprognose mit der Preisliste von gestern, gekennzeichnet und mit Warnung, Nachlauf wenn die Liste da ist; der Preis ist aus Stammdaten reparierbar, ein Abbruch wäre der Failure.

</details>

## Frag deinen AI-Agenten

- *Erkläre mir anhand der Seite [Datenqualität als Reliability](datenqualitaet-als-reliability.md), warum Datenqualität eine Frage der Reliability ist, in drei Sätzen für eine Geschäftsführerin und in drei Sätzen für einen Entwickler.*
- *Hier ist meine Prüfregel für den Fehler {Fehler}: „{Satz}“. Übersetze sie in eine pandas- oder SQL-Abfrage und sag mir, welche Annahme in meiner Regel steckt, ohne mir eine bessere Regel vorzuschreiben.*
- *Nenne mir einen neuen Datenfehler beim Modehändler und frag mich die drei Fragen Prüfregel, spätere Lieferung, Urteil; korrigiere nur anhand der Seite.*

## Verwandt

- [Fault vs. Failure](fault-vs-failure.md)
- [Timeliness](timeliness.md), [Integrity](integrity.md), [Timeliness vs. Integrity](timeliness-vs-integrity.md)
- [ETL als Batch](etl-als-batch.md)
- [Auditing](auditing.md), [Idempotence](idempotence.md)
- [Kapitel 2: Nonfunctional Requirements](kap-02.md), Kapitel 13

## Quelle und Weiterlesen

- DDIA 2e, Kap. 2 „Reliability and Fault Tolerance“ S. 43
- DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571
- DDIA 2e, Kap. 11 „Extract–Transform–Load“ S. 476
- DDIA 2e, Kap. 13 „Trust, but Verify“ S. 575
- Die vier Antworten auf „Was bewirkt eine spätere Lieferung?“ und die Reihenfolge Prüfregel, Lieferung, Urteil sind eine Setzung der LV; die sechs Fehlertypen stammen aus dem Generator des synthetischen Datensatzes.
