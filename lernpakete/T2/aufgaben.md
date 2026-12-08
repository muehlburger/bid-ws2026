---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T2
datum: 2026-12-12
datei: aufgaben
titel: "Aufgaben zu T2"
lernziele: [L1, L3, L8]
wiki: [konzepte/skalenniveau-und-kenngroessen.md, konzepte/percentiles.md, konzepte/datenqualitaet-als-reliability.md, konzepte/fault-vs-failure.md, konzepte/timeliness.md, konzepte/integrity.md]
quellen: ["DDIA 2e, Kap. 2 „Average, Median, and Percentiles“ S. 40", "DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571", "DDIA 2e, Kap. 2 „Reliability and Fault Tolerance“ S. 43"]
begriffe: [Skalenniveau und Kenngrößen, Percentiles, Datenqualität als Reliability, Fault vs. Failure, Timeliness, Integrity]
klausurrelevant: true
sprache: de-AT
erzeugt: false
stand: 2026-12-08
version: 1
---

# Aufgaben zu T2

Zwei Aufgaben aus dem Termin, hier mit den drei Phasen für die Arbeit zu Hause: ohne Agent, mit Agent, ohne Agent. Im Termin laufen beide Aufgaben mit denselben Phasen und einem Timer am Beamer. Die Übung mit den Prüfregeln als Code steht in [uebung-pruefregeln.md](uebung-pruefregeln.md). Die Selbstkontrolle steht am Ende dieser Datei; sieh erst nach, wenn du Phase 3 abgeschlossen hast. Was auf deinem Blatt steht, hat ein Mensch geschrieben.

Der Fall: Ein Modehändler mit 42 Filialen und Onlineshop berechnet jede Nacht eine Absatzprognose je Filiale und Variante, die um 6 Uhr als Bestellvorschlag vorliegen muss. Der Übungsdatensatz im Repo ist kleiner (12 Filialen, 800 Varianten, rund 400.000 Zeilen); sein schmutziger Zwilling enthält sechs eingebaute Fehlertypen und liegt in Moodle.

## Aufgabe 1: Drei Fragen an den Datensatz (Notebook NB1 Teil A)

### Auftrag

Paare, 40 Minuten im Termin; zu Hause allein in etwa 45 Minuten. Material: das Notebook NB1 Teil A in Colab oder die Papierfassung, ein Blatt Papier. Lernziel L8: **Skalenniveau und Kenngrößen** wählen, Median und Mittelwert deuten, eine strukturelle 0 von einem fehlenden Wert unterscheiden. Beantwortet zu zweit die drei Fragen:

- **F1** Skalenniveau von `filialnummer3`, `verkaufspreis_ifw`, `kz_aktion` und `date_bestand_ums`, dazu das passende Diagramm für (a) Absatzmenge je Wochentag, (b) Verteilung des Verkaufspreises, (c) Anteil Aktions- gegen Normalverkäufe.
- **F2** Median und Mittelwert der Tagesmenge je Variante, Filiale und Verkaufstag (nur Verkäufe): Warum unterscheiden sie sich, und welche Kenngröße beschreibt den Normaltag?
- **F3** Wochentagsprofil der Gesamtmenge: Welcher Tag fehlt, und was heißt das für eine Prognose?
- **Zusatz** Verteilung des Verkaufspreises: Preislagen benennen.

Die Schritte im Notebook, die erwarteten Ausgaben und die Papierfassung stehen in der Übung des Lernpakets T1: [../T1/uebung-notebook.md](../T1/uebung-notebook.md). Bedienung und Syntax sind nicht klausurrelevant; die Befunde und ihre Deutung schon.

### Phase 1 (ohne Agent)

10 Minuten, Geräte zu. Schreibt zuerst auf Papier, was ihr erwartet: die vier Skalenniveaus, eine Schätzung für Median und Mittelwert der Tagesmenge (1, 5 oder 20 Stück? Mittelwert darüber oder darunter?), den Wochentag, der fehlen wird, und warum.

### Phase 2 (mit Agent)

18 Minuten. Ergänzt nur die mit `___` markierten Stellen und führt die Zellen aus. Lasst euch den Code erklären („Was macht groupby hier?“, Prompt E4 aus [prompts.md](prompts.md)) und eure Deutung prüfen („Ich sage, der Median beschreibt den Normaltag. Stimmt das, und warum?“, Prompt P3). Notiert eine Aussage des Agenten, die von den Konzeptseiten abweicht. Ohne Agent: Lies die Seite [Skalenniveau und Kenngrößen](konzepte/skalenniveau-und-kenngroessen.md) und prüfe deine Antwort zu F1 an der Tabelle dort.

### Phase 3 (ohne Agent)

12 Minuten, Geräte zu. Schreibt die drei Befunde in eigenen Worten auf das Blatt, dazu die Zusatzfrage (welche Preislagen seht ihr?) und drei Sätze zum Werkzeug: Welches Problem löst das Notebook? Welche Komplexität kauft es ein? Wann würde ich es nicht einsetzen? Dann die Wiedergabe mit neuen Zahlen: Tagesmengen 1, 2, 2, 2, 3, 4, 14. Median, Mittelwert, und welche Kenngröße den typischen Tag beschreibt.

### Einstiegsstufe

F1 bis F3 mit den vorbereiteten Ausgaben der Papierfassung beantworten; keine Codeänderung nötig.

### Vertiefungsstufe

Zusatzaufgabe Preisverteilung im Notebook; dazu: Gilt die Erklärung „Filialen geschlossen“ für den Sonntag auch für den Onlineshop (Filiale 1)? Was müsste eine zweite Quelle bestätigen, bevor du die Sonntage des Onlineshops als strukturelle 0 kodierst?

### Deklaration

Agent verwendet: nein / ja, wofür: Erklären, Prüfen, Abfragen, Gegenposition, anderes.

## Aufgabe 2: Welcher Fehler darf durch? (sechs Stationen)

### Auftrag

Gruppe zu vier bis fünf, 45 Minuten im Termin (zwei Gruppen je Station); zu Hause allein in etwa 40 Minuten für zwei Stationen deiner Wahl, am besten Station 1 oder 6 und eine aus 2 bis 5. Material: die Stationenkarte (unten), das Case Canvas, ein Stift. Lernziele L3 (**Datenqualität als Reliability**: Prüfregel, spätere Lieferung, Urteil) und L1 (**Fault vs. Failure**).

Jede Karte zeigt drei bis vier Zeilen aus dem schmutzigen Zwilling des Datensatzes; der Fehlertyp steht nicht darauf. Spalten wie im Datensatz: `date_bestand_ums` (Buchungstag), `variantennummer8` (Variante), `filialnummer3` (Filiale), `umsatz_menge_mk9` (Stück), `verkaufspreis_ifw` (Euro), `kz_aktion` (A Aktion, R regulär). Beantworte vier Fragen:

1. Welcher Fehler steckt in den Zeilen?
2. Welche Prüfregel würde ihn in der nächtlichen Pipeline erkennen (ein Satz)?
3. Was bewirkt eine spätere Lieferung: Heilt er von selbst (**Timeliness**), bleibt er ohne Korrektur bestehen (**Integrity**), ist er reparierbar aus Stammdaten, oder ist es kein Datenfehler?
4. Was tut die Pipeline: abbrechen, zurückweisen und warnen, oder weiterlaufen?

Zu jeder Diagnose gehört der Beleg: die Beobachtung auf der Karte und eine zweite Quelle (Öffnungskalender, Kassenprotokoll, Liefermeldung, Preisliste, Bestandsführung).

**Station 1** (Filiale 4, Woche vom 10.03.2025)

| date_bestand_ums | variantennummer8 | filialnummer3 | umsatz_menge_mk9 | verkaufspreis_ifw | kz_aktion |
|---|---|---|---|---|---|
| 2025-03-10 | 10000311 | 4 | 2 | 29,95 | R |
| 2025-03-14 | 10000311 | 4 | 3 | 29,95 | R |
| 2025-03-10 | 10000322 | 4 | 1 | 19,95 | A |
| 2025-03-14 | 10000322 | 4 | 1 | 19,95 | A |

Aggregatzeile: Zeilen je Tag, Filiale 4, Woche vom 10.03.2025: Mo 412, Di 0, Mi 0, Do 0, Fr 398, Sa 455.

**Station 2**

| date_bestand_ums | variantennummer8 | filialnummer3 | umsatz_menge_mk9 | verkaufspreis_ifw | kz_aktion |
|---|---|---|---|---|---|
| 2025-05-02 | 10000333 | 7 | 1 | 44,95 | R |
| 2025-05-02 | 10000333 | 7 | 1 | 44,95 | R |
| 2025-05-02 | 10000333 | 12 | 2 | 44,95 | R |

**Station 3**

| date_bestand_ums | variantennummer8 | filialnummer3 | umsatz_menge_mk9 | verkaufspreis_ifw | kz_aktion |
|---|---|---|---|---|---|
| 2025-11-03 | 10000344 | 3 | 1 | 59,95 | R |
| 03.11.2025 | 10000344 | 5 | 2 | 59,95 | R |
| 2025-11-03 | 10000344 | 9 | 1 | 59,95 | A |

**Station 4**

| date_bestand_ums | variantennummer8 | filialnummer3 | umsatz_menge_mk9 | verkaufspreis_ifw | kz_aktion |
|---|---|---|---|---|---|
| 2025-08-21 | 10000355 | 5 | 1 |  | R |
| 2025-08-21 | 10000355 | 6 | 2 | 34,95 | R |
| 2025-08-21 | 10000355 | 2 | 1 | 34,95 | A |

**Station 5**

| date_bestand_ums | variantennummer8 | filialnummer3 | umsatz_menge_mk9 | verkaufspreis_ifw | kz_aktion |
|---|---|---|---|---|---|
| 2025-06-12 | 10000366 | 8 | 300 | 24,95 | R |
| 2025-06-11 | 10000366 | 8 | 3 | 24,95 | R |
| 2025-06-13 | 10000366 | 8 | 2 | 24,95 | R |

**Station 6** (Variante 10000377, Filiale 2, September 2025)

| date_bestand_ums | variantennummer8 | filialnummer3 | umsatz_menge_mk9 | verkaufspreis_ifw | kz_aktion |
|---|---|---|---|---|---|
| 2025-09-01 | 10000377 | 2 | 4 | 39,95 | R |
| 2025-09-16 | 10000377 | 2 | 5 | 39,95 | R |
| 2025-09-08 | 10000388 | 2 | 2 | 14,95 | R |
| 2025-09-10 | 10000388 | 2 | 1 | 14,95 | R |

Aggregatzeile: Tage mit Zeile je Woche, Variante 10000377, Filiale 2, Wochen ab 01.09.2025: 6, 6, 0, 0, 6; Filiale 2 gesamt in denselben Wochen: 6, 6, 6, 6, 6. Bestandsführung: Bestand der Variante 10000377 in Filiale 2 vom 15.09. bis 28.09.2025 bestätigt null.

**Vertiefung (im Termin für die Zweitgruppe):** Die Prognose muss um 6 Uhr fertig sein, eine Filiale liefert erst um 7 Uhr. Abbrechen, ohne die Filiale rechnen oder mit dem Vortag füllen? Begründe mit Fault gegen Failure.

### Phase 1 (ohne Agent)

10 Minuten, Geräte zu. Fehlertyp, spätere Lieferung (eine der vier Antworten) und Urteil ankreuzen, ein Satz Begründung mit dem Beleg.

### Phase 2 (mit Agent)

15 Minuten, ohne Datenzugriff: Der Agent sieht nur deine Karte, nicht den Datensatz. Formuliere die Prüfregel in einem Satz und lass sie vom Agenten in eine Abfrage (SQL oder pandas) übersetzen (Prompt P5 aus [prompts.md](prompts.md)); lass deine Begründung prüfen („Wir sagen, dieser Fehler heilt von selbst. Welche Annahme steckt darin?“, Prompt P6). Notiere eine Aussage des Agenten, die von den Konzeptseiten abweicht. Ohne Agent: Lies die Seite [Datenqualität als Reliability](konzepte/datenqualitaet-als-reliability.md) und vergleiche deine Prüfregel mit der Tabelle dort.

### Phase 3 (ohne Agent)

20 Minuten, Geräte zu. Fülle Canvas-Feld 4 (Datenqualität) für den Händler: Welche Fehler darf die Pipeline durchlassen, welche nie? Was heilt von selbst? Schreibe eine Tafelkarte: Fehler, Prüfregel, spätere Lieferung, Urteil. Zu Hause zusätzlich: Beantworte die Vertiefung in drei Sätzen.

### Einstiegsstufe

Eine Station, vier Antworten ankreuzen und je einen Satz Begründung; Phase 3 nur die Tafelkarte.

### Vertiefungsstufe

Zwei Stationen, dazu die Vertiefung (Filiale liefert um 7 Uhr) und Canvas-Feld 4 als zusammenhängender Text. Zusätzlich: Für Station 6 die Bedingung nennen, unter der dieselben Zeilen doch ein Datenfehler wären.

### Deklaration

Agent verwendet: nein / ja, wofür: Erklären, Prüfen, Übersetzen der Prüfregel, Abfragen, Gegenposition, anderes.

## Selbstkontrolle

Erst lesen, wenn Phase 3 abgeschlossen ist.

### Aufgabe 1

**Fehlersuche (so lief die Musterlösung im Termin):** Eine Gruppe hat gefunden: „(1) Die Filialnummer ist eine Zahl, also metrisch; wir zeichnen ein Histogramm der Filialen. (2) Der Mittelwert der Tagesmenge ist 1,57; das ist der normale Verkaufstag. (3) Am Sonntag fehlt der Wert; wir bereinigen die Zeile oder setzen den Mittelwert ein.“ Drei Fehler:

| Fehler | Was falsch ist | Auflösung |
|---|---|---|
| 1 | Datentyp mit Skalenniveau verwechselt | Die Filialnummer ist nominal: eine Zahl als Name. Diagramm: Balken je Filiale, kein Histogramm |
| 2 | Mittelwert als Normaltag | Median 1 beschreibt den typischen Verkaufstag; 1,57 ist durch wenige große Tage nach oben gezogen. Für die Bestellmenge einer Woche zählt dagegen die Summe, also Mittelwert mal Tage |
| 3 | Sonntag als fehlender Wert behandelt | Es gibt keine Zeile, nicht einen fehlenden Wert. Zuerst die Ursache klären (geschlossen, Export, Kassenausfall). „Geschlossen“ ist Domänenwissen und ergibt eine strukturelle 0; ein Kassenausfall am Dienstag ergäbe dieselbe Lücke und wäre ein fehlender Wert. Nichts bereinigen, nichts einsetzen, ohne die Ursache zu kennen |

**Befunde:** F1 `filialnummer3` nominal (Balken), `verkaufspreis_ifw` metrisch (Histogramm, Boxplot), `kz_aktion` nominal (Balken), `date_bestand_ums` metrisch als Zeitachse (Linie, Säulen je Wochentag). F2 Median 1, Mittelwert 1,57 (66 Prozent der Verkaufstage genau ein Stück, Maximum 19): rechtsschief mit Ausreißern, der Median beschreibt den Normaltag, der Mittelwert das Volumen. F3 Samstag 125.881 Stück vor Freitag 102.635, Montag 76.742 der schwächste Werktag; der Sonntag hat keine Zeile. Zusatz: Median 38,95 Euro, Mittelwert 44,63 Euro, Maximum 182,95 Euro; häufigste Preise 24,95, 37,95 und 22,95 Euro, also drei Preislagen mit Schwellenpreisen.

**Fault ist nicht Failure:** Kasse 3 in Filiale 4 fällt aus, die anderen Kassen verkaufen weiter, der Lauf um 6 Uhr läuft: ein Fault. Der Failure wäre die fehlende Prognose. Für die Kasse selbst ist ihr Absturz ein Failure; deshalb immer das betrachtete System nennen.

**Werkzeug:** Das Notebook löst das Problem, 400.000 Zeilen in Sekunden zu befragen, zu gruppieren und zu zeichnen, wiederholbar (DDIA 2e, Kap. 3 „DataFrames, Matrices, and Arrays“ S. 105); es kauft Code und eine Laufzeitumgebung ein; für eine einmalige Frage an 84 Zeilen reicht die Tabellenkalkulation. Wiedergabe: sortiert 1, 2, 2, 2, 3, 4, 14; Median 2 (vierter Wert), Mittelwert 28 durch 7 gleich 4; der Median, weil der Ausreißer 14 den Mittelwert verdoppelt.

**Vertiefungsstufe:** Für den Onlineshop fehlt der Sonntag ebenfalls; „geschlossen“ erklärt das nicht. Die Buchungslogik des Exports muss bestätigen, dass Online-Bestellungen vom Sonntag auf den Montag gebucht werden; erst dann ist die 0 eine strukturelle 0.

### Aufgabe 2

**Lösungstabelle**

| Station | Fehlertyp | Prüfregel | Spätere Lieferung | Urteil der Pipeline |
|---|---|---|---|---|
| 1 | POS-Ausfall (fehlendes Intervall): Filiale 4 hat Dienstag bis Donnerstag für keine Variante eine Zeile, Montag und Freitag sind da | Öffnungstage je Filiale ohne eine einzige Zeile zählen; Sonntage ausgenommen | heilt von selbst (Timeliness), wenn die Kasse nachliefert: der Lauf von morgen hat die Zeilen; sind die Daten verloren, bleibt die Lücke ein fehlender Wert, keine 0 | warnen; Prognose ohne diese Tage rechnen, nicht mit 0 füllen; Nachlauf, wenn die Zeilen kommen |
| 2 | Duplikate: zwei Zeilen sind in allen Spalten gleich | Der Schlüssel Datum, Variante, Filiale darf nur einmal vorkommen | bleibt ohne Korrektur bestehen (Integrity): doppelt gezählt bleibt doppelt, auch morgen; Reparatur: entdoppeln | vor dem Laden entdoppeln, dann weiterlaufen; gelingt das nicht, betroffene Zeilen zurückweisen, warnen, Lauf weiter; sonst kontrolliert nicht liefern (Integrity vor Timeliness) |
| 3 | gemischtes Datumsformat: eine Zeile schreibt Tag.Monat.Jahr | Jede Zeile muss als ISO-Datum (JJJJ-MM-TT) lesbar sein | bleibt ohne Korrektur bestehen (Integrity): falsch gelesen landet der Umsatz am 11. März statt am 3. November | betroffene Zeilen zurückweisen, warnen, Lauf weiter; sonst kontrolliert nicht liefern; Format in der Quelle vereinheitlichen, Nachlauf |
| 4 | fehlender Preis: eine Zeile hat keinen Verkaufspreis, die Menge ist da | `verkaufspreis_ifw` ist nicht leer und größer 0 | reparierbar aus Stammdaten: der Preis der Variante steht in der Preisliste; bis zur Reparatur bleibt der Umsatzwert dieser Zeile offen | warnen; Menge zählen, Wert aus der Preisliste der Variante ergänzen |
| 5 | Mengenausreißer: eine Zeile hat die hundertfache Tagesmenge | Tagesmenge je Variante und Filiale unter einer Schwelle, zum Beispiel 20 Stück; alles darüber prüfen | bleibt ohne Korrektur bestehen (Integrity): ein Tippfehler an der Kasse bleibt im Datensatz | warnen und prüfen lassen; nicht stillschweigend löschen, nicht stillschweigend behalten |
| 6 | Stockout (Kontraststation): ein Topseller hat zwei Wochen keine Zeile, andere Varianten derselben Filiale verkaufen weiter, die Bestandsführung bestätigt Bestand null | Variante ohne Zeile an Tagen, an denen dieselbe Filiale andere Varianten verkauft hat, über mehr als eine Woche | kein Datenfehler: der Artikel war nicht da; die Lücke ist eine strukturelle 0 und ein Signal für die Bestellung | weiterlaufen; Lücke als Stockout markieren, nicht als Nachfrage 0 lernen |

**Begründung in einem Satz je Station:** (1) Drei Tage ohne Zeile in einer offenen Filiale sind kein Sonntag; die Kasse war ausgefallen (Fault), die Prognose läuft trotzdem (kein Failure); ob die Lücke heilt, entscheidet die Frage „nachgeliefert oder verloren?“. (2) Der Umsatz der Variante in Filiale 7 wäre um 44,95 Euro zu hoch; kein späterer Lauf korrigiert das. (3) Ein stilles Umdeuten von Tag und Monat verschiebt Umsatz zwischen Saisonen; das sieht niemand mehr. (4) Die Menge ist richtig, nur der Wert fehlt; für die Absatzprognose zählt die Menge. (5) 300 Stück einer Variante an einem Tag in einer Filiale sind ein Erfassungsfehler oder ein Großkunde; die Prognose darf das nicht als Nachfrage lernen. (6) Hier liegt kein Fault vor; das Problem ist fachlich: Die Prognose würde aus der Lücke „keine Nachfrage“ lernen und zu wenig bestellen.

**Canvas-Feld 4, Musterbeispiel:** Die Pipeline lässt durch: fehlende Tage einer Filiale (mit Warnung, ohne 0), fehlende Preise (Wert aus der Preisliste), Stockout-Lücken (markiert). Sie lässt nie durch: Duplikate, gemischte Datumsformate, Mengen über der Schwelle ohne Prüfung; solche Zeilen weist sie zurück und warnt, und wenn das nicht geht, liefert sie lieber keine Prognose als eine falsche (Integrity vor Timeliness). Von selbst heilt nur, was eine spätere Lieferung nachträgt (Timeliness); was einmal falsch gezählt oder falsch gelesen wurde, bleibt falsch (Integrity); ein fehlender Preis ist aus den Stammdaten reparierbar; ein Stockout ist kein Datenfehler.

**Vertiefung:** Ohne die Filiale rechnen und warnen. Abbrechen macht aus dem Fault der Filiale den Failure der Prognose; mit dem Vortag füllen lernt eine Nachfrage, die niemand beobachtet hat. Nachlauf, wenn die Daten um 7 Uhr da sind.

**Vertiefungsstufe, Station 6:** Dieselben Zeilen wären ein Datenfehler, wenn die Bestandsführung für den Zeitraum Bestand größer null zeigte: Dann hätte die Filiale verkauft, ohne dass Zeilen ankamen, also ein fehlendes Intervall für eine Variante (Export- oder Kassenfehler), und die Lücke wäre ein fehlender Wert statt einer strukturellen 0.

**Zwei typische Fehlbegründungen:** „Eine Filiale fehlt, also abbrechen“ (das ist der Failure, den Reliability verhindern soll). „Fehlende Tage füllen wir mit 0 oder mit dem Mittelwert“ (nur eine belegte strukturelle 0 ist eine 0; ohne Beleg lernt das Modell eine Nachfrage, die es nicht gab).
