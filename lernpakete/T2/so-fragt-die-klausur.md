---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T2
datum: 2026-12-12
datei: klausur
titel: "So fragt die Klausur zu T2"
lernziele: [L1, L3, L8]
wiki: [konzepte/skalenniveau-und-kenngroessen.md, konzepte/percentiles.md, konzepte/datenqualitaet-als-reliability.md, konzepte/fault-vs-failure.md]
quellen: ["DDIA 2e, Kap. 2 „Average, Median, and Percentiles“ S. 40", "DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571", "DDIA 2e, Kap. 2 „Reliability and Fault Tolerance“ S. 43", "DDIA 2e, Kap. 11 „Extract–Transform–Load“ S. 476"]
begriffe: [Skalenniveau und Kenngrößen, Percentiles, Datenqualität als Reliability, Fault vs. Failure, Timeliness, Integrity]
klausurrelevant: true
sprache: de-AT
erzeugt: false
stand: 2026-12-08
version: 1
---

# So fragt die Klausur zu T2

Erst ohne Agent lösen, dann vergleichen. Acht Beispielitems aus dem Termin: sechs wurden live gezeigt (K5, K6, K-T2-1 in Musterlösung 1; K-T2-3, K-T2-4, K-T2-5 in Musterlösung 2), zwei kommen in Kurzquiz 2 und Q2 (K-T2-2, K-T2-6). K5 und K6 stammen aus dem Lernpaket T1 und wurden dort noch nicht geprüft, weil der Zyklus in T2 nachgeholt wurde. Die Klausur verwendet dieselben Formen und Entscheidungsmuster, aber nie dieselben Items; der Hinweis „So ändert die Klausur diese Frage“ sagt, worauf du dich einstellen kannst. Kein Item verlangt Code oder Agent. Die Lösungen stehen gesammelt am Ende.

### K5 Diagramm wählen

Typ: Auswahl (Multiple Choice)
Lernziel: L8

Der Verkaufspreis ist metrisch skaliert. Welches Diagramm zeigt seine Verteilung angemessen? (a) Kreisdiagramm, (b) Histogramm, (c) Liniendiagramm über die Artikelnummer, (d) Balkendiagramm der Filialen.

So ändert die Klausur diese Frage: ein nominales Merkmal mit zwei Kategorien (Aktion oder regulär) oder eine Zuordnung von vier Merkmalen zu **Skalenniveau und Kenngrößen**.

### K6 Median und Mittelwert

Typ: einfache Rechenaufgabe (numerisch, mit Rechenweg)
Lernziel: L8

Tagesmengen eines Artikels an sieben Verkaufstagen: 1, 2, 2, 2, 3, 4, 14. Gib Median und Mittelwert an. Welche Kenngröße beschreibt den typischen Tag robuster?

So ändert die Klausur diese Frage: andere sieben Zahlen, oder du deutest Median 1 und Mittelwert 1,57 aus dem Datensatz (Schiefe erkennen, Kenngröße begründen).

### K-T2-1 Median und p95 nach der Rangregel

Typ: Rechenaufgabe (numerisch, zwei Schritte)
Lernziel: L8

Zehn Antwortzeiten in Millisekunden, sortiert: 12, 15, 18, 20, 22, 25, 30, 41, 85, 190. Regel der Lehrveranstaltung (Rangregel): Das Perzentil p ist der Wert an der aufgerundeten Position n mal p der sortierten Reihe; der Median ist bei gerader Anzahl das Mittel der beiden mittleren Werte. Berechne den Median. Bestimme anschließend p95 mit der angegebenen Rangregel. Erfüllt die Messung das Ziel „p95 unter 100 ms“?

So ändert die Klausur diese Frage: andere zehn oder zwanzig Werte, p99 statt p95, oder die Frage, was ein p99 von 1,5 Sekunden für die Nutzer bedeutet (**Percentiles**).

### K-T2-2 Skalenniveau zuordnen

Typ: Zuordnung
Lernziel: L8

Ordne das Skalenniveau zu (nominal, ordinal, metrisch): `filialnummer3`, `verkaufspreis_ifw`, `kz_aktion`, Größe XS bis L.

So ändert die Klausur diese Frage: andere vier Merkmale aus dem Datensatz oder aus einem anderen Unternehmen; der Datentyp steht dabei, um dich zu verleiten.

### K-T2-3 Was bewirkt eine spätere Lieferung?

Typ: Zuordnung
Lernziel: L3

Ordne jedem Fehler eine der vier Antworten zu: heilt von selbst (**Timeliness**), bleibt ohne Korrektur bestehen (**Integrity**), reparierbar aus Stammdaten, kein Datenfehler.

1. Die Kasse einer Filiale liefert drei Tage nach.
2. Zwei Zeilen sind in allen Spalten identisch.
3. Ein Datum steht als 03.11.2025 zwischen ISO-Daten.
4. Der Verkaufspreis einer Zeile ist leer.
5. Eine Zeile zeigt Menge 300 statt 3.
6. Ein Topseller hat 14 Tage keine Zeile; die Bestandsführung bestätigt für den gesamten Zeitraum Bestand null.

So ändert die Klausur diese Frage: andere sechs Fehler, oder du ordnest Prüfregeln den Fehlern zu, oder du wählst zu einem Fehler das Urteil der Pipeline (**Datenqualität als Reliability**).

### K-T2-4 Die Preisliste fehlt um 5:30

Typ: Szenario (Auswahl)
Lernziel: L3, L1

Die Prognose muss um 6 Uhr vorliegen. Um 5:30 fehlt die Preisliste des Tages; die Verkaufsmengen aller Filialen sind da. Was tut die Pipeline?

- (a) abbrechen und auf die Preisliste warten
- (b) die Mengen prognostizieren, Umsatzwerte mit der Preisliste von gestern kennzeichnen, warnen, Nachlauf, wenn die Preisliste da ist
- (c) die fehlenden Preise mit 0 füllen
- (d) auf ein Streaming-System umstellen, damit das nie wieder passiert

So ändert die Klausur diese Frage: eine andere Quelle fehlt (eine Filiale liefert erst um 7 Uhr, der Aktionskalender fehlt), gleiche vier Muster: Failure erzeugen, richtig handeln, Integrity verletzen, Overengineering.

### K-T2-5 Fault oder Failure?

Typ: Zuordnung
Lernziel: L1

Betrachtetes System: die Prognose-Pipeline für (1) bis (3), die Bestandsanzeige für (4). Ordne zu: **Fault vs. Failure**.

1. Kasse 3 in Filiale 4 stürzt ab, die anderen Kassen verkaufen weiter.
2. Die Prognose liegt um 6 Uhr nicht vor.
3. Der Export liefert eine Datei mit gemischten Datumsformaten.
4. Die Bestandsanzeige für Graz bleibt trotz bestätigtem Bestand und zugesagter Anzeige leer.

So ändert die Klausur diese Frage: andere vier Ereignisse beim Händler oder in einem anderen Unternehmen, immer mit dem betrachteten System; oder die Frage, für welches System derselbe Vorfall Fault und für welches Failure ist.

### K-T2-6 Welcher Schlüssel erkennt Duplikate?

Typ: Auswahl
Lernziel: L3

Im Datensatz gibt es je Datum, Variante und Filiale höchstens eine Zeile (regulär oder Aktion, nie beide). Welcher Schlüssel erkennt Duplikate, ohne echte Verkäufe zu löschen? (a) Datum und Variante, (b) Datum, Variante und Filiale, (c) Variante und Filiale, (d) Datum und Filiale.

So ändert die Klausur diese Frage: eine andere Tabelle (Bestand je Filiale und Variante je Stunde) mit anderem Schlüssel; oder die Frage, was passiert, wenn der Export regulär und Aktion am selben Tag getrennt bucht.

## Lösungen

K5: (b) Histogramm; der Preis ist metrisch. Kreis- und Balkendiagramme passen zu nominalen Merkmalen, die Artikelnummer ist ein Name ([Skalenniveau und Kenngrößen](konzepte/skalenniveau-und-kenngroessen.md)).

K6: Median 2 (vierter Wert der sortierten Reihe), Mittelwert 28 durch 7 gleich 4. Der Median, weil der Ausreißer 14 den Mittelwert verdoppelt ([Skalenniveau und Kenngrößen](konzepte/skalenniveau-und-kenngroessen.md), [Percentiles](konzepte/percentiles.md)).

K-T2-1: Median (22 + 25) / 2 = 23,5 ms. p95: Position 10 mal 0,95 = 9,5, aufgerundet 10, also 190 ms. Ziel nicht erfüllt. Die Rangregel allein ergäbe für p50 die Position 5, also 22 ms; deshalb verlangt das Item beide Schritte getrennt. Botschaft: p95 sagt, wie lange jeder Zwanzigste wartet; der Mittelwert 45,8 ms sagt das nicht ([Percentiles](konzepte/percentiles.md)).

K-T2-2: `filialnummer3` nominal (Zahl, aber Name), `verkaufspreis_ifw` metrisch, `kz_aktion` nominal, Größe XS bis L ordinal ([Skalenniveau und Kenngrößen](konzepte/skalenniveau-und-kenngroessen.md)).

K-T2-3: 1 heilt von selbst (Timeliness): die Kasse liefert nach, der Lauf von morgen hat die Zeilen. 2, 3, 5 bleiben ohne Korrektur bestehen (Integrity); Reparatur daneben: entdoppeln, zurückweisen, prüfen. 4 reparierbar aus Stammdaten: Preis aus der Preisliste. 6 kein Datenfehler: Stockout ist ein Signal, der Beleg ist der bestätigte Bestand null ([Datenqualität als Reliability](konzepte/datenqualitaet-als-reliability.md)).

K-T2-4: (b). (a) macht aus einem Fault einen Failure, (c) macht aus einem reparierbaren Fehler einen Integrity-Fehler (Umsatz 0), (d) ist Overengineering: Die Verspätung einer Quelle löst kein Streaming ([Datenqualität als Reliability](konzepte/datenqualitaet-als-reliability.md), [Fault vs. Failure](konzepte/fault-vs-failure.md)).

K-T2-5: Fault: (1), (3). Failure: (2), (4). Fehlertoleranz heißt: Faults ja, Failures nein. Ohne das betrachtete System wäre (1) mehrdeutig (für die Kasse ein Failure), ohne „bestätigter Bestand, zugesagte Anzeige“ wäre (4) mehrdeutig ([Fault vs. Failure](konzepte/fault-vs-failure.md)).

K-T2-6: (b). Dieselbe Variante wird am selben Tag in mehreren Filialen verkauft, (a) würde diese Verkäufe löschen; (c) und (d) fassen verschiedene Tage beziehungsweise Varianten zusammen. Das Aktionskennzeichen gehört erst dann in den Schlüssel, wenn ein Export regulär und Aktion am selben Tag getrennt bucht ([Datenqualität als Reliability](konzepte/datenqualitaet-als-reliability.md)).
