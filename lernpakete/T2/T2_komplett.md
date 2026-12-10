---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T2
datum: 2026-12-12
datei: komplett
titel: Lernpaket T2 komplett
lernziele: [L1, L3, L8]
wiki: []
quellen: []
klausurrelevant: true
sprache: de-AT
erzeugt: true
erzeugt_aus: [README.md:795d85e7e6a2, begriffe.md:e5577a3af653, konzepte.md:9f87f8c913a8, konzepte/skalenniveau-und-kenngroessen.md:9a18e3438aeb, konzepte/percentiles.md:fa169d35b1c6, konzepte/dataframes.md:0d6484d3a403, konzepte/datenqualitaet-als-reliability.md:4d7e94ffc89d, konzepte/fault-vs-failure.md:40e7238c33d2, konzepte/timeliness.md:63bf95e8f0cf, konzepte/integrity.md:1fc9d3dfa090, konzepte/timeliness-vs-integrity.md:a8e9069822b1, konzepte/etl-als-batch.md:5af785e67c6d, konzepte/fault-tolerance.md:99ffba25eca8, konzepte/kap-02.md:2727ff9a5aaf, aufgaben.md:47882dd7a179, uebung-pruefregeln.md:f92b66e45d32, so-fragt-die-klausur.md:c8ba862bd02c, prompts.md:66588e89bd0a]
stand: 2026-12-10
version: 1
---
# Lernpaket T2 in einer Datei

Alle Teile des Lernpakets hintereinander, für den Upload in einen AI-Agenten oder zum Lesen am Stück: README, Glossar, Konzeptpfad, die Konzeptseiten mit Status Pflicht und Kern, Aufgaben, Übung, So fragt die Klausur, Prompts. Seiten mit Status Ausblick sind nicht enthalten; Links darauf führen ins Repo. Diese Datei im Repo: https://raw.githubusercontent.com/muehlburger/bid-ws2026/main/lernpakete/T2/T2_komplett.md. Erzeugt mit build_lernpaket.py; nicht von Hand ändern. Für deinen Agenten gilt der Rahmenprompt am Ende der Datei: Er ist Coach, nicht Ghostwriter.

<a id="readme"></a>

---

# Lernpaket T2: Datenexploration und Datenqualität als Reliability

Termin 2 der Lehrveranstaltung Big Data (BID), Samstag, 12.12.2026, 10:30 bis 15:15, Raum RC403. Dieses Paket ist die Textfassung des Termins: Es enthält alles, was du für die beiden Aufgaben, das Quiz Q2 und die Klausuritems zu T2 brauchst. Ein Buch brauchst du nicht; Verweise auf das Buch (Kleppmann/Riccomini, Designing Data-Intensive Applications, 2. Auflage) sind Lesehinweise.

T2 holt den in T1 ausgefallenen Zyklus zur Datenexploration nach (Zyklus 1, Notebook NB1 Teil A) und führt Datenqualität als Frage der Reliability ein (Zyklus 2, sechs Stationen mit Fehlerzeilen aus dem Rohdatensatz). Beide Zyklen arbeiten am Händlerfall: 42 Filialen, Onlineshop, nächtliche Absatzprognose, die um 6 Uhr fertig sein muss.

## Was du nach T2 kannst

| Nr. | Du kannst … | Wo du es übst |
|---|---|---|
| L8 | für eine Spalte das Skalenniveau bestimmen und daraus Diagramm und Kenngröße wählen; aus einer Messreihe Median und p95 nach der Rangregel bestimmen und erklären, warum der Median den Normaltag und p95 die seltenen teuren Fälle beschreibt | Aufgabe 1 (Notebook), Items K5, K6, K-T2-1, K-T2-2 |
| L3 | für einen Datenfehler eine Prüfregel angeben, beantworten, was eine spätere Lieferung bewirkt (heilt von selbst: Timeliness; bleibt ohne Korrektur bestehen: Integrity; reparierbar aus Stammdaten; kein Datenfehler), und daraus das Urteil der Pipeline ableiten (abbrechen, warnen, weiterlaufen) | Aufgabe 2 (Stationen), Übung Prüfregeln, Items K-T2-3, K-T2-4, K-T2-6 |
| L1 | einen Kassenausfall als Fault und eine fehlende Prognose um 6 Uhr als Failure einordnen und Reliability als Toleranz gegenüber Faults erklären | Aufgabe 2 (Vertiefung), Items K-T2-4, K-T2-5 |

## Fahrplan des Termins

| Uhrzeit | Block | Inhalt | Lernziel | Agent |
|---|---|---|---|---|
| 10:30 | Start | Zuruf ohne Folie (die vier Qualitäten aus T1), Eine-Minute-Papier, Abstimmung: Was war der schwerste Begriff aus T1? Fahrplan, Regeln für die Phasen mit und ohne Agent | – | – |
| 10:45 | Input 1 | Skalenniveau, Diagramm, Kenngröße; Median gegen Mittelwert; Percentiles und die Rangregel; der Datensatz und seine Zeile | L8 | – |
| 11:05 | Aufgabe 1 | Notebook NB1 Teil A, drei Fragen an den Datensatz (Paare): 10 Minuten Vorhersage ohne Agent, 18 Minuten im Notebook mit Agent, 12 Minuten Befunde ohne Agent | L8 | Phase 2 |
| 11:45 | Musterlösung 1 | Fehlersuche: drei Fehler in einer Deutung; der Sonntag ohne Zeile gegen den Dienstag mit Kassenausfall; Fault ist nicht Failure; Items K5, K6, K-T2-1 | L8, L1 | – |
| 12:00 | Pause | | – | – |
| 12:45 | Kurzquiz 1 | fünf Fragen zur Datenexploration in Moodle, im Raum, unbenotet | L8 | ohne |
| 12:55 | Input 2 | Datenqualität als Reliability: sechs Fehlertypen, Prüfregel, „Was bewirkt eine spätere Lieferung?“, Integrity vor Timeliness; Live-Demo am Rohdatensatz (Duplikate, Datumsformate, Tage ohne Zeile je Filiale) mit Beobachtungsauftrag | L3 | – |
| 13:25 | Aufgabe 2 | Sechs Stationen, zwei Gruppen je Station: Fehler erkennen, Prüfregel, spätere Lieferung, Urteil; 10 Minuten ohne Agent, 15 mit Agent (Prüfregel übersetzen lassen), 20 ohne Agent (Canvas-Feld 4, Tafelkarte) | L3 | Phase 2 |
| 14:10 | Pause | | – | – |
| 14:25 | Musterlösung 2 | Stationenrundgang: je Station zwei Minuten Vortrag, 30 Sekunden Ergänzung; Lösungstabelle, „Faults ja, Failures nein“, Canvas-Feld 4; Items K-T2-3, K-T2-4, K-T2-5 | L3, L1 | – |
| 14:55 | Kurzquiz 2 | vier Fragen in Moodle, im Raum, unbenotet | L3, L1 | ohne |
| 15:03 | Abschluss | Eine-Minute-Papier zum Fall „Um 5:55 fehlt der Dienstag einer Filiale“; Q2, Lernpaket T2, Ausblick auf T3 | – | – |

Im Termin ist der Agent nur in den Phasen mit der Überschrift „mit Agent“ erlaubt. Zu Hause gelten die drei Phasen aus [aufgaben.md](#aufgaben): ohne Agent, mit Agent, ohne Agent.

## So lernst du mit diesem Paket

1. **Konzeptpfad lesen und Selbsttests machen.** [konzepte.md](#konzepte) sagt dir, welche Seiten in `konzepte/` Pflicht sind und in welcher Reihenfolge. Jede Seite endet mit drei Selbsttestfragen.
2. **Aufgaben in drei Phasen bearbeiten.** [aufgaben.md](#aufgaben) und [uebung-pruefregeln.md](#uebung-pruefregeln): zuerst ohne Agent entscheiden oder rechnen, dann den Agenten prüfen lassen, dann ohne Agent etwas Neues wiedergeben. Die Selbstkontrolle steht am Ende jeder Datei.
3. **Zum Schluss ohne Agent:** [so-fragt-die-klausur.md](#so-fragt-die-klausur). Erst lösen, dann mit den Lösungen vergleichen.

Richtwert für zu Hause: rund eine Stunde für dieses Paket, dazu Quiz Q2 in Moodle (höchstens 15 Fragen, beliebig wiederholbar, unbenotet, mit Rückmeldung je Frage). Der Gesamtaufwand des Selbststudiums liegt laut Beschreibung der Lehrveranstaltung bei rund fünf Stunden je Termin einschließlich Klausurvorbereitung.

## Dateien

| Datei | Inhalt |
|---|---|
| [konzepte.md](#konzepte) | Konzeptpfad: welche Seite wann, Status Pflicht, Kern oder Ausblick |
| `konzepte/` | Konzeptseiten in eigenen Worten mit Beispiel am Modehändler und Selbsttest (erzeugt aus dem Wiki der Lehrveranstaltung) |
| [begriffe.md](#begriffe) | Glossar: jeder Begriff in einem Satz (erzeugt) |
| [aufgaben.md](#aufgaben) | Aufgabe 1 Notebook und Aufgabe 2 Stationen mit Phasen, zwei Stufen und Selbstkontrolle (alle sechs Stationenkarten) |
| [uebung-pruefregeln.md](#uebung-pruefregeln) | Übung: die drei Prüfregeln der Live-Demo als Code auf dem Datensatz, mit Papierfassung |
| [so-fragt-die-klausur.md](#so-fragt-die-klausur) | die acht Beispielitems K5, K6 und K-T2-1 bis K-T2-6 mit Lösungen |
| [prompts.md](#prompts) | Rahmenprompt und Prompts für deinen Agenten |
| [T2_komplett.md](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/T2_komplett.md) | alles in einer Datei, zum Hochladen in deinen Agenten (erzeugt) |

Datensatz und Notebook liegen in diesem Repo unter `data/clean/` und `notebooks/`; der Einstieg steht in der [README des Repos](#readme). Der Rohdatensatz (mit den sechs Fehlertypen) liegt unter `data/raw/`, das Demo-Notebook der Live-Demo unter `notebooks/BID_T2_Demo_Rohdaten.ipynb`; welche Zeilen fehlerhaft sind, steht nicht im Repo. Das Lernpaket T1 mit den Grundlagen (vier Qualitäten, Fault gegen Failure, Batch gegen Stream) liegt in [../T1/](#readme).

## Regeln für den Agenten

Dein AI-Agent (Claude, ChatGPT oder ein anderer) ist Coach, nicht Ghostwriter: Er erklärt, prüft deine Begründung, übersetzt deine Prüfregel in eine Abfrage und fragt dich ab. In den Phasen „ohne Agent“ bleiben die Geräte zu, weil die Klausur ohne Agent läuft. Gib nie Daten deines Arbeitgebers in einen Agenten; der Modehändler und der synthetische Datensatz genügen für alles. Die ausführlichen Regeln stehen in der [AGENTS.md des Repos](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/../../AGENTS.md).

<a id="begriffe"></a>

---

# Begriffe zu T2

Erzeugt aus den Konzeptseiten des Pakets (Abschnitt „In einem Satz“); nicht von Hand ändern. Fachbegriffe bleiben Englisch, die deutsche Erklärung steht in Klammern. Jede Zeile führt zur Seite mit Mechanismus, Beispiel am Modehändler und Selbsttest.

| Begriff | In einem Satz | Seite |
|---|---|---|
| DataFrames | Ein DataFrame ist eine tabellenartige Datenstruktur in Werkzeugen der Datenanalyse, mit der sich Daten Schritt für Schritt filtern, verknüpfen, umformen und schließlich in Zahlenmatrizen für statistische Verfahren und Machine Learning überführen lassen. | [DataFrames](#dataframes) |
| Datenqualität als Reliability | Datenqualität ist eine Frage der Reliability: Ein Datenfehler in der Quelle ist ein Fault, und eine Pipeline ist zuverlässig, wenn sie ihn erkennt, richtig einordnet und daraus keinen Failure macht, etwa eine falsche oder fehlende Prognose um 6 Uhr. | [Datenqualität als Reliability](#datenqualitaet-als-reliability) |
| ETL als Batch | ETL (Extract, Transform, Load) als Batch bedeutet: In regelmäßigen Läufen werden Daten aus operativen Systemen entnommen, bereinigt und umgeformt und in die Analyseumgebung geladen. | [ETL als Batch](#etl-als-batch) |
| Fault Tolerance | Fault Tolerance (Fehlertoleranz) ist die Fähigkeit eines Systems, seinen Dienst weiter zu erbringen, obwohl bestimmte Teile fehlerhaft sind. | [Fault Tolerance](#fault-tolerance) |
| Fault vs. Failure | Ein Fault (Fehlerzustand) liegt vor, wenn ein Teil des Systems nicht mehr richtig arbeitet; ein Failure (Ausfall) liegt vor, wenn das System als Ganzes den geforderten Dienst nicht mehr erbringt. | [Fault vs. Failure](#fault-vs-failure) |
| Integrity | Integrity (Integrität) bedeutet, dass Daten unbeschädigt sind: nichts geht verloren, nichts ist doppelt, widersprüchlich oder falsch; eine Verletzung bleibt bestehen, bis jemand sie findet und repariert. | [Integrity](#integrity) |
| Kapitel 2 – Defining Nonfunctional Requirements | Funktionale Anforderungen sagen, was ein System tun soll. Nichtfunktionale Anforderungen (Nonfunctional Requirements) sagen, wie gut: wie schnell, wie zuverlässig, bei welcher Last, mit welchem Pflegeaufwand. Das Kapitel gibt diesen vier Eigenschaften eine genaue Bedeutung und Messgrößen. Damit wird aus dem Wunsch *schnell und stabil* etwas, das sich vereinbaren, prüfen und bezahlen lässt. | [Kapitel 2 – Defining Nonfunctional Requirements](#kap-02) |
| Percentiles | Ein Percentile (Perzentil) gibt an, unter welchem Wert ein bestimmter Anteil aller Messungen liegt: Beim 95. Perzentil (p95) der Response Time sind 95 von 100 Anfragen schneller und 5 langsamer. | [Percentiles](#percentiles) |
| Skalenniveau und Kenngrößen | Das Skalenniveau eines Merkmals (nominal, ordinal, metrisch) bestimmt, welches Diagramm und welche Kenngröße sinnvoll sind; bei schiefen Verteilungen beschreibt der Median den typischen Fall, der Mittelwert das Gesamtvolumen. | [Skalenniveau und Kenngrößen](#skalenniveau-und-kenngroessen) |
| Timeliness | Timeliness (Aktualität) ist die Eigenschaft, dass Nutzer den Zustand eines Systems auf aktuellem Stand sehen; eine Verletzung ist vorübergehend und heilt durch Warten. | [Timeliness](#timeliness) |
| Timeliness vs. Integrity | Timeliness fragt, ob die Daten aktuell sind; Integrity fragt, ob sie richtig sind. Fehlende Aktualität heilt durch Warten, fehlende Richtigkeit nur durch Reparatur. | [Timeliness vs. Integrity](#timeliness-vs-integrity) |

<a id="konzepte"></a>

---

# Konzeptpfad T2

Lies die Seiten in dieser Reihenfolge. **Pflicht** und **Kern** sind klausurrelevant und stehen auch in [T2_komplett.md](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/T2_komplett.md); **Ausblick** ist Vertiefung für Interessierte und wird in T2 nicht geprüft. Die Leitfrage sagt, worum es im Termin geht; die Seite erklärt das Konzept zeitlos. Jede Seite endet mit drei Selbsttestfragen. Drei Seiten kennst du schon aus dem Lernpaket T1 (Skalenniveau und Kenngrößen, Percentiles, Fault vs. Failure); sie stehen hier noch einmal, weil T2 sie prüft.

## Zyklus 1: Datenexploration – was sagt eine Spalte, was sagt eine Kenngröße?

| Nr. | Seite | Leitfrage im Termin | Lernziel | Status | Lesezeit |
|---|---|---|---|---|---|
| 1 | [Skalenniveau und Kenngrößen](#skalenniveau-und-kenngroessen) | Welches Diagramm und welche Kenngröße passen zum Merkmal? Was ist der Sonntag ohne Zeile? | L8 | Pflicht | 6 min |
| 2 | [Percentiles](#percentiles) | Warum beschreiben Median und p95 eine Verteilung besser als der Mittelwert, und wie rechnet die Rangregel? | L8 | Pflicht | 6 min |
| 3 | [DataFrames](#dataframes) | Welches Problem löst das Notebook, und welche Komplexität kauft es ein? | L8 | Kern | 4 min |
| 4 | [Star Schema](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/star-schema.md) | Wie ist der Übungsdatensatz aufgebaut? (Vertiefung; wo das Thema geprüft wird, steht noch nicht fest) | L8 | Ausblick | 4 min |

## Zyklus 2: Datenqualität als Reliability – welcher Fehler darf durch?

| Nr. | Seite | Leitfrage im Termin | Lernziel | Status | Lesezeit |
|---|---|---|---|---|---|
| 5 | [Datenqualität als Reliability](#datenqualitaet-als-reliability) | Prüfregel, spätere Lieferung, Urteil: die drei Fragen an jeden Datenfehler | L3 | Pflicht | 7 min |
| 6 | [Fault vs. Failure](#fault-vs-failure) | Ist der Kassenausfall ein Fault oder ein Failure, und für welches System? | L1 | Pflicht | 5 min |
| 7 | [Timeliness](#timeliness) | Welche Fehler heilt der Lauf von morgen? | L3 | Pflicht | 5 min |
| 8 | [Integrity](#integrity) | Welche Fehler bleiben, bis jemand sie korrigiert? | L3 | Pflicht | 5 min |
| 9 | [Timeliness vs. Integrity](#timeliness-vs-integrity) | Warum geht Integrity vor Timeliness, wenn die Pipeline entscheiden muss? | L3 | Pflicht | 5 min |
| 10 | [ETL als Batch](#etl-als-batch) | Wo in der nächtlichen Strecke laufen die Prüfregeln? | L3 | Kern | 5 min |
| 11 | [Fault Tolerance](#fault-tolerance) | Wie verhindert die Pipeline, dass aus dem Fault einer Filiale der Failure der Prognose wird? | L1 | Kern | 5 min |
| 12 | [Kapitel 2: Nonfunctional Requirements](#kap-02) | Welche der vier Qualitäten beschreibt Datenqualität, und mit welcher Messgröße? | L1 | Kern | 5 min |
| 13 | [Idempotence](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/idempotence.md) | Warum darf ein Nachlauf dieselben Zeilen noch einmal laden, ohne doppelt zu zählen? | L3 | Ausblick | 4 min |
| 14 | [Auditing](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/auditing.md) | Wie prüft man gespeicherte Daten regelmäßig nach? | L3 | Ausblick | 4 min |
| 15 | [Selbsttest Kapitel 1 und 2](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/fragen-kap-01-02.md) | Zwölf Fragen in den Formen der Klausur | L1 | Ausblick | 15 min |

Lesezeit für Pflicht und Kern: rund 60 Minuten, verteilt auf die Woche vor und nach dem Termin. Wer wenig Zeit hat, liest die Pflichtseiten und macht die Selbsttests; das reicht für Q2.

<a id="skalenniveau-und-kenngroessen"></a>

---

# Skalenniveau und Kenngrößen

## In einem Satz

Das Skalenniveau eines Merkmals (nominal, ordinal, metrisch) bestimmt, welches Diagramm und welche Kenngröße sinnvoll sind; bei schiefen Verteilungen beschreibt der Median den typischen Fall, der Mittelwert das Gesamtvolumen.

## Warum das wichtig ist

Der Datentyp in einem Programm ist nicht das Skalenniveau: Eine Filialnummer ist eine Zahl, aber ein Name. Wer mit Filialnummern rechnet oder den Mittelwert eines schiefen Merkmals als „typisch“ berichtet, zieht falsche Schlüsse. Dieselbe Überlegung führt das Buch für Antwortzeiten: rechtsschief verteilt, deshalb Median und Perzentile statt Mittelwert ([Percentiles](#percentiles)).

## Wie es funktioniert

| Skalenniveau | Beispiel im Übungsdatensatz | Diagramm | Kenngrößen |
|---|---|---|---|
| nominal (Namen, keine Reihenfolge) | Filialnummer, Aktionskennzeichen, Marke | Balken- oder Säulendiagramm, Kreisdiagramm bei wenigen Kategorien | Häufigkeiten, Modus |
| ordinal (Reihenfolge, keine gleichen Abstände) | Größen XS bis L, Preislage | Balken in der Reihenfolge | Median, Quantile |
| metrisch (Abstände oder Verhältnisse sinnvoll) | Verkaufspreis, verkaufte Stück, Datum (Differenzen sinnvoll) | Histogramm, Boxplot | Mittelwert, Median, Quantile |

Reihenfolge der Entscheidung: zuerst das Skalenniveau, dann das Diagramm, dann die Kenngröße.

Median gegen Mittelwert am Beispiel: Tagesmengen eines Artikels 1, 1, 2, 1, 5, 1, 3. Sortiert 1, 1, 1, 1, 2, 3, 5: Der Median ist der mittlere Wert, also 1. Der Mittelwert ist 14 geteilt durch 7, also 2. Der Ausreißer 5 verschiebt den Mittelwert, den Median nicht. Regel: erst die Verteilung ansehen, dann die Kenngröße wählen.

## Am Modehändler

Im Übungsdatensatz (12 Filialen, rund 400.000 Zeilen) hat die Tagesmenge je Variante und Filiale den Median 1 und den Mittelwert rund 1,6: Zwei Drittel der Verkaufstage bringen genau ein Stück, wenige Aktionstage bis 19 Stück. Der Median beschreibt den typischen Tag; der Mittelwert berücksichtigt das Gesamtvolumen und zählt für aggregierte Mengen. Als Planungszahl taugt er nicht: Eine echte Planung braucht Kalender-, Saison- und Aktionseffekte.

Besonderheit Sonntag: Im Rohdatensatz gibt es für Sonntage keine Zeile. Erst das Domänenwissen „Filialen geschlossen“ erlaubt, in einem vollständigen Kalender eine strukturelle 0 einzutragen. Das ist kein fehlender Wert und wird weder bereinigt noch durch Nachbarwerte ersetzt. Ein Kassenausfall an einem Dienstag sieht in den Daten gleich aus und ist ein fehlender Wert. Ob die 0 in eine Prognose eingeht, hängt davon ab, ob je Kalendertag oder je Öffnungstag prognostiziert wird.

## Trade-offs und Entscheidungsregel

- Typischer Fall: Median. Gesamtvolumen und Kapazität: Mittelwert. Ausreißer und Ziele: Perzentile.
- Nominale Merkmale nie als Zahlen behandeln, auch wenn sie als Zahl gespeichert sind.
- Vor jeder Kenngröße die Verteilung zeichnen; Schiefe sieht man im Histogramm sofort.

## Typische Fehlvorstellungen

- „int64 heißt metrisch.“ Die Filialnummer ist nominal.
- „Der Mittelwert ist die Planungssumme.“ Er berücksichtigt das Volumen, ersetzt aber keine Planung.
- „Keine Zeile heißt Wert 0.“ Ohne Domänenwissen ist der Wert unbekannt.

## Selbsttest

1. Welches Diagramm zeigt die Verteilung des Verkaufspreises angemessen: Kreisdiagramm, Histogramm, Liniendiagramm über die Artikelnummer oder Balkendiagramm der Filialen?
2. Tagesmengen 2, 1, 1, 6, 1, 2, 1: Median und Mittelwert?
3. Ein Händler prognostiziert je Öffnungstag. Wie behandelt er Sonntage in der Zielreihe?

<details><summary>Lösung</summary>

1. Histogramm; der Preis ist metrisch.
2. Sortiert 1, 1, 1, 1, 2, 2, 6: Median 1, Mittelwert 14 durch 7 gleich 2.
3. Ausschließen, wie Feiertage; bei einer Prognose je Kalendertag wäre die strukturelle 0 richtig.

</details>

## Frag deinen AI-Agenten

- *Erkläre mir Skalenniveau und Kenngrößen anhand der Seite `skalenniveau-und-kenngroessen.md` im Lernpaket und nenne mir dann vier Merkmale, die ich einordne; korrigiere nur, wo ich falsch liege.*
- *Gib mir sieben Tagesmengen mit einem Ausreißer. Ich bestimme Median und Mittelwert; du sagst mir nur, in welchem Schritt ein Fehler steckt.*

## Verwandt

- [Percentiles](#percentiles)
- Response Time
- [DataFrames](#dataframes)
- [Star Schema](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/star-schema.md)

## Quelle und Weiterlesen

- Fahrmeir, L. et al.: Statistik. Der Weg zur Datenanalyse, Kap. 2 (deskriptive Statistik). Ergänzungsquelle dieser Lehrveranstaltung.
- DDIA 2e, Kap. 2 „Average, Median, and Percentiles“ S. 40: dieselbe Argumentation für Antwortzeiten.

<a id="percentiles"></a>

---

# Percentiles

## In einem Satz

Ein Percentile (Perzentil) gibt an, unter welchem Wert ein bestimmter Anteil aller Messungen liegt: Beim 95. Perzentil (p95) der Response Time sind 95 von 100 Anfragen schneller und 5 langsamer.

## Warum das wichtig ist

Antwortzeiten streuen stark und sind rechtsschief: viele schnelle, wenige sehr langsame Anfragen. Der Mittelwert sagt dann wenig über die typische Erfahrung und nichts über die schlechteste. Wer Leistung vereinbart oder überwacht, braucht eine Kennzahl, die Ausreißer sichtbar macht.

## Wie es funktioniert

Alle Messwerte werden aufsteigend sortiert:

- **Median (p50):** Die Hälfte der Anfragen ist schneller. Gutes Maß für die typische Wartezeit.
- **p95, p99, p999:** hohe Perzentile, zusammen *Tail Latency* genannt. Sie zeigen, wie schlimm die Ausreißer sind.
- **Mittelwert:** taugt zur Abschätzung des Throughput, nicht als typische Antwortzeit.

Das Diagramm zeigt Balken für hundert Anfragen. Die meisten sind kurz, einige ragen weit heraus. Der Mittelwert liegt über dem Median; p95 und p99 liegen deutlich höher.

Hohe Perzentile zählen aus zwei Gründen. Die langsamsten Anfragen gehören oft zu den Kundinnen mit den meisten Daten, also den wertvollsten. Und wenn eine Seite mehrere Dienste aufruft, genügt ein langsamer Aufruf, um die ganze Seite zu bremsen (*Tail Latency Amplification*).

Hier ruft eine Webanwendung sieben Backends parallel auf. Sechs antworten rasch, eines braucht ein Vielfaches; die Nutzerin wartet auf das langsamste.

Rechenregel: Perzentile verschiedener Maschinen oder Zeitfenster darf man nicht mitteln. Man führt die Messwerte oder ihre Histogramme zusammen und bestimmt das Perzentil neu.

Rangregel der LV (Setzung für Übung, Quiz und Klausur): Das Perzentil p ist der Wert an der aufgerundeten Position n mal p der sortierten Reihe; der Median ist bei gerader Anzahl das Mittel der beiden mittleren Werte. Beispiel: zehn Antwortzeiten in Millisekunden, sortiert 12, 15, 18, 20, 22, 25, 30, 41, 85, 190. Median (22 + 25) / 2 = 23,5 ms; p95: Position 10 mal 0,95 = 9,5, aufgerundet 10, also 190 ms. Ein Ziel „p95 unter 100 ms“ ist damit verfehlt, obwohl der Mittelwert 45,8 ms beträgt.

## Am Modehändler

Rechenbeispiel mit angenommenen Werten: Die Bestandsanzeige liefert 20 gemessene Antwortzeiten in Millisekunden, sortiert: 18 Werte zwischen 40 und 120, dann 400 und 1.900. Der Median liegt zwischen dem 10. und 11. Wert, also um 80. Das p95 ist der 19. Wert: 400. Der Mittelwert wird vom Ausreißer 1.900 auf rund 190 gezogen und beschreibt weder die typische noch die schlechte Erfahrung.

Für die Prognose gibt es je Nacht nur eine Laufzeit; Perzentile sind dort erst über viele Nächte sinnvoll.

## Trade-offs und Entscheidungsregel

- Typische Erfahrung: Median. Ausreißer: p95 oder p99. Kapazitätsrechnung: Mittelwert.
- Je höher das Perzentil, desto teurer die Optimierung. Irgendwann übersteigen die Kosten den Nutzen.
- Ziele in Perzentilen formulieren, siehe SLO und SLA.

## Typische Fehlvorstellungen

- „Der Durchschnitt ist die typische Antwortzeit.“ Bei schiefen Verteilungen nicht.
- „p99 betrifft nur ein Prozent, also egal.“ Bei vielen Aufrufen je Seite trifft es einen großen Teil der Seitenaufrufe.
- „Das p95 des Tages ist der Mittelwert der stündlichen p95.“ Rechnerisch sinnlos.

## Selbsttest

1. 100 Anfragen, p99 beträgt 2 Sekunden. Wie viele Anfragen dauerten länger?
2. Warum ist der Median robuster als der Mittelwert?
3. Eine Seite ruft zehn Dienste auf, jeder ist in einem von hundert Fällen langsam. Ist die Seite auch nur in einem von hundert Fällen langsam?

<details><summary>Lösung</summary>

1. Eine.
2. Einzelne extreme Werte verschieben ihn nicht.
3. Nein, deutlich öfter: Die Wahrscheinlichkeit, dass alle zehn schnell sind, ist 0,99 hoch 10, also rund 90 Prozent; etwa jeder zehnte Seitenaufruf ist langsam.

</details>

## Frag deinen AI-Agenten

- *Erkläre mir Percentiles anhand der Seite `percentiles.md` im Lernpaket: zuerst in drei Sätzen für eine Managerin, dann technisch für einen Engineer, jeweils am Modehändler.*
- *Gib mir eine Liste von 20 Antwortzeiten und lass mich Median, p95 und Mittelwert bestimmen. Prüfe meinen Rechenweg Schritt für Schritt.*
- *Stelle mir nacheinander drei Fragen zu Percentiles, warte jeweils auf meine Antwort und korrigiere sie nur anhand der Wiki-Seite; nenne die Stelle, auf die du dich stützt.*

## Verwandt

- Response Time
- SLO und SLA
- Throughput
- [Selbsttest Kapitel 1 und 2](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/fragen-kap-01-02.md)

## Quelle und Weiterlesen

- DDIA 2e, Kap. 2 „Average, Median, and Percentiles“ S. 40
- DDIA 2e, Kap. 2 „Use of Response Time Metrics“ S. 41

<a id="dataframes"></a>

---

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

- [Star Schema](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/star-schema.md)
- DuckDB
- Parquet
- Vector Embeddings

## Quelle und Weiterlesen

- DDIA 2e, Kap. 3 „DataFrames, Matrices, and Arrays“ S. 105

<a id="datenqualitaet-als-reliability"></a>

---

# Datenqualität als Reliability

## In einem Satz

Datenqualität ist eine Frage der Reliability: Ein Datenfehler in der Quelle ist ein Fault, und eine Pipeline ist zuverlässig, wenn sie ihn erkennt, richtig einordnet und daraus keinen Failure macht, etwa eine falsche oder fehlende Prognose um 6 Uhr.

## Warum das wichtig ist

Jede nächtliche Pipeline bekommt fehlerhafte Zeilen: eine Kasse liefert nicht, ein Export schreibt doppelt, ein Datum steht im falschen Format. Wer das als Reliability versteht, entscheidet vor dem Bau: Welcher Fehler darf durch, welcher nie, und was tut die Pipeline, wenn er auftritt? Das ist Canvas-Feld 4 des Händlerfalls. Ohne Antwort lernt die Prognose aus Lücken „keine Nachfrage“ oder zählt Umsatz doppelt, und niemand merkt es.

## Wie es funktioniert

Drei Fragen je Fehlertyp, in dieser Reihenfolge (Setzung der LV auf den Begriffen des Buches):

1. **Prüfregel:** ein Satz, der den Fehler in der Pipeline erkennt und sich als Abfrage schreiben lässt.
2. **Was bewirkt eine spätere Lieferung?** Vier Antworten: Der Fehler heilt von selbst ([Timeliness](#timeliness): der nächste Lauf hat die Daten), er bleibt ohne Korrektur bestehen ([Integrity](#integrity): falsch gezählt bleibt falsch), er ist aus Stammdaten reparierbar, oder es ist gar kein Datenfehler.
3. **Urteil der Pipeline:** weiterlaufen, warnen und betroffene Zeilen zurückweisen, oder abbrechen.

| Fehler | Prüfregel | Spätere Lieferung | Urteil |
|---|---|---|---|
| Kasse liefert drei Tage nicht | Öffnungstage je Filiale ohne Zeile zählen | heilt von selbst, wenn nachgeliefert wird; sonst fehlender Wert, keine 0 | warnen, ohne diese Tage rechnen, Nachlauf |
| Doppelte Zeile | Schlüssel Datum, Variante, Filiale nur einmal | bleibt bestehen (Integrity) | entdoppeln, sonst zurückweisen und warnen |
| Datum als TT.MM.JJJJ | jede Zeile als ISO-Datum lesbar | bleibt bestehen: 03.11. wird still zum 11.03. | zurückweisen und warnen, Quelle korrigieren |
| Preis fehlt | Preis nicht leer und größer 0 | reparierbar aus der Preisliste | warnen, Menge zählen, Preis ergänzen |
| Menge 300 statt 3 | Tagesmenge unter einer Schwelle | bleibt bestehen | warnen und prüfen lassen |
| Topseller zwei Wochen ohne Zeile, Bestand null bestätigt | Variante ohne Zeile, Filiale verkauft weiter | kein Datenfehler: Stockout | weiterlaufen, als Stockout markieren |

Die Reihenfolge zählt: erst Datum normalisieren, dann Duplikate zählen, sonst übersieht die Duplikatprüfung Zeilen mit abweichendem Format. Zu jeder Diagnose gehört ein Beleg aus einer zweiten Quelle (Öffnungskalender, Kassenprotokoll, Preisliste, Bestandsführung); die Tabelle zeigt nur die Lücke, nicht die Ursache. Prüfregeln laufen im Transform-Schritt der [ETL-Strecke](#etl-als-batch); das Buch nennt das Prüfen gespeicherter Daten [Auditing](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/auditing.md).

## Am Modehändler

Um 5:55 fehlt der Dienstag der Filiale 4; die Prognose ist um 6 Uhr fällig. Aus der Tabelle wissen wir nur: drei Öffnungstage ohne Zeile, Montag und Freitag sind da. Das Kassenprotokoll sagt, ob die Kasse ausgefallen ist (dann kommen die Zeilen vielleicht nach) oder ob die Daten verloren sind. Um 6 Uhr liefert die Pipeline die Prognose ohne diese Tage, kennzeichnet den Lauf als unvollständig und rechnet nach, wenn die Zeilen kommen. Der Fault der Kasse wird nicht zum Failure der Prognose; mit dem Vortag füllen würde eine Nachfrage lernen, die niemand beobachtet hat ([Fault vs. Failure](#fault-vs-failure)).

## Trade-offs und Entscheidungsregel

- **Integrity vor Timeliness:** Lieber eine Stunde später oder ohne eine Filiale liefern als doppelt gezählte Umsätze; was einmal falsch im Modell gelernt ist, korrigiert kein späterer Lauf.
- Abbrechen ist fast immer falsch: Es macht aus dem Fault einer Quelle den Failure des Gesamtsystems. Zurückweisen und warnen hält den Lauf am Leben und den Fehler sichtbar.
- Jede Prüfregel kostet Laufzeit und Pflege; der Katalog bleibt kurz und wächst mit beobachteten Fehlern, nicht mit vermuteten ([Timeliness vs. Integrity](#timeliness-vs-integrity)).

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

- *Erkläre mir anhand der Seite [Datenqualität als Reliability](#datenqualitaet-als-reliability), warum Datenqualität eine Frage der Reliability ist, in drei Sätzen für eine Geschäftsführerin und in drei Sätzen für einen Entwickler.*
- *Hier ist meine Prüfregel für den Fehler {Fehler}: „{Satz}“. Übersetze sie in eine pandas- oder SQL-Abfrage und sag mir, welche Annahme in meiner Regel steckt, ohne mir eine bessere Regel vorzuschreiben.*
- *Nenne mir einen neuen Datenfehler beim Modehändler und frag mich die drei Fragen Prüfregel, spätere Lieferung, Urteil; korrigiere nur anhand der Seite.*

## Verwandt

- [Fault vs. Failure](#fault-vs-failure)
- [Timeliness](#timeliness), [Integrity](#integrity), [Timeliness vs. Integrity](#timeliness-vs-integrity)
- [ETL als Batch](#etl-als-batch)
- [Auditing](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/auditing.md), [Idempotence](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/idempotence.md)
- [Kapitel 2: Nonfunctional Requirements](#kap-02), Kapitel 13

## Quelle und Weiterlesen

- DDIA 2e, Kap. 2 „Reliability and Fault Tolerance“ S. 43
- DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571
- DDIA 2e, Kap. 11 „Extract–Transform–Load“ S. 476
- DDIA 2e, Kap. 13 „Trust, but Verify“ S. 575
- Die vier Antworten auf „Was bewirkt eine spätere Lieferung?“ und die Reihenfolge Prüfregel, Lieferung, Urteil sind eine Setzung der LV; die sechs Fehlertypen stammen aus dem Generator des synthetischen Datensatzes.

<a id="fault-vs-failure"></a>

---

# Fault vs. Failure

## In einem Satz

Ein Fault (Fehlerzustand) liegt vor, wenn ein Teil des Systems nicht mehr richtig arbeitet; ein Failure (Ausfall) liegt vor, wenn das System als Ganzes den geforderten Dienst nicht mehr erbringt.

## Warum das wichtig ist

Reliability (Zuverlässigkeit) bedeutet, dass ein System auch dann korrekt weiterarbeitet, wenn etwas schiefgeht. Teile gehen in jedem größeren System ständig kaputt. Das Ziel ist deshalb nicht, Faults zu verhindern, sondern zu verhindern, dass aus einem Fault ein Failure wird. Die Unterscheidung lenkt Geld dorthin, wo es wirkt.

## Wie es funktioniert

| | Fault | Failure |
|---|---|---|
| Ebene | einzelne Komponente | gesamter Dienst |
| Beispiele | Festplatte defekt, Rechner abgestürzt, externer Dienst nicht erreichbar | Nutzerinnen bekommen keine oder falsche Antworten |
| Maßstab | Komponente weicht von ihrer Spezifikation ab | Dienst verfehlt sein SLO |

Ob etwas Fault oder Failure ist, hängt von der Betrachtungsebene ab: Der Ausfall einer Festplatte ist für die Platte ein Failure, für den Rechner mit gespiegelten Platten nur ein Fault.

```mermaid
flowchart LR
  F[Fault in einer Komponente] --> T{abgefangen?}
  T -- ja --> OK[Dienst läuft weiter]
  T -- nein --> X[Failure: SLO verfehlt]
```

Eine Komponente, deren Fault unmittelbar zum Failure führt, heißt *Single Point of Failure*. Das Abfangen leistet [Fault Tolerance](#fault-tolerance).

## Am Modehändler

- Kasse 3 in Graz stürzt ab, die übrigen Kassen verkaufen weiter: Fault.
- Die Internetleitung einer Filiale fällt aus, die Kasse puffert Buchungen lokal: Fault.
- Die Bestandsanzeige für ganz Graz bleibt deshalb eine Stunde leer, obwohl Bestand da ist und die Anzeige zugesagt war: Failure (betrachtetes System: die Bestandsanzeige).
- Die Absatzprognose ist um 6 Uhr nicht fertig, das Ziel ist verfehlt: Failure.
- Ein Rechenfehler lässt alle Bestände falsch erscheinen: Failure, auch wenn technisch alles läuft.

## Trade-offs und Entscheidungsregel

- Für jede Komponente fragen: Was passiert mit dem Dienst, wenn genau sie ausfällt?
- Faults, die sich abfangen lassen, toleriert man. Faults, die sich nicht rückgängig machen lassen, etwa ein Datenabfluss an Unbefugte, muss man verhindern.
- Wie viel Zuverlässigkeit nötig ist, hängt vom Schaden ab: Ein Prototyp darf mehr riskieren als die Kassenabrechnung.

## Typische Fehlvorstellungen

- „Zuverlässig heißt: Es geht nichts kaputt.“ Zuverlässig heißt: Der Dienst bleibt erhalten, obwohl etwas kaputtgeht.
- „Ein Failure ist immer ein Absturz.“ Auch falsche Ergebnisse oder verfehlte Antwortzeiten sind Failures.
- „Faults sind seltene Ausnahmen.“ In großen Systemen sind sie Alltag.

## Selbsttest

1. Eine Festplatte im Bestandsserver fällt aus, die gespiegelte Platte übernimmt. Fault oder Failure?
2. Woran misst man, ob ein Failure vorliegt?
3. Richtig oder falsch: Ein System ohne Abstürze kann kein Failure haben.

<details><summary>Lösung</summary>

1. Fault. Der Dienst läuft weiter.
2. Am geforderten Dienst, konkret am SLO.
3. Falsch. Falsche Daten oder zu langsame Antworten sind ebenfalls Failures.

</details>

## Frag deinen AI-Agenten

- *Erkläre mir Fault vs. Failure anhand der Seite `fault-vs-failure.md` im Lernpaket: zuerst in drei Sätzen für eine Managerin, dann technisch für einen Engineer, jeweils am Modehändler.*
- *Ich nenne dir sechs Störungen aus meinem Betrieb. Lass mich jede als Fault oder Failure einordnen und frage bei jeder nach der Betrachtungsebene.*
- *Stelle mir nacheinander drei Fragen zu Fault vs. Failure, warte jeweils auf meine Antwort und korrigiere sie nur anhand der Wiki-Seite; nenne die Stelle, auf die du dich stützt.*

## Verwandt

- [Fault Tolerance](#fault-tolerance)
- SLO und SLA
- Replication
- [Wegweiser Kapitel 2](#kap-02)

## Quelle und Weiterlesen

- DDIA 2e, Kap. 2 „Reliability and Fault Tolerance“ S. 43

<a id="timeliness"></a>

---

# Timeliness

## In einem Satz

Timeliness (Aktualität) ist die Eigenschaft, dass Nutzer den Zustand eines Systems auf aktuellem Stand sehen; eine Verletzung ist vorübergehend und heilt durch Warten.

## Warum das wichtig ist

„Wie aktuell müssen die Daten sein?“ ist die Frage, die über Batch oder Streaming entscheidet, und sie ist eine fachliche Frage mit einer Zahl als Antwort: Sekunden, Minuten, ein Tag. Wer sie nicht stellt, baut entweder zu teuer oder liefert veraltete Information. Aktualität ist außerdem nicht dasselbe wie Geschwindigkeit: Eine Abfrage kann in Millisekunden antworten und trotzdem den Stand von gestern liefern (Response Time).

## Wie es funktioniert

In Systemen mit Derived Data entsteht eine Verzögerung zwischen dem Schreiben im System of Record und dem Sichtbarwerden in den abgeleiteten Systemen:

| Weg der Daten | typische Verzögerung (Größenordnung) |
|---|---|
| nächtlicher Batch | bis zu einem Tag |
| Batch im Stundentakt | bis zu einer Stunde |
| Stream über ein Log | Sekunden |
| gemeinsame Transaktion | keine |

Solange nur die Aktualität leidet, ist das System in einem Zustand, der „noch nicht fertig“, aber nicht falsch ist. Sobald alle Änderungen verarbeitet sind, stimmt alles (Eventual Consistency). Das unterscheidet Timeliness grundlegend von [Integrity](#integrity): Dort hilft Warten nicht. Wer in bestimmten Situationen sofortige Aktualität braucht, etwa dass eine Kundin ihre eigene Bestellung sofort sieht, löst das gezielt für diesen Fall (Read-after-Write).

## Am Modehändler

Drei Anforderungen des Händlers, drei verschiedene Antworten:

- **Absatzprognose:** Sie darf den Stand von gestern Abend verwenden. Ein nächtlicher Batch genügt.
- **Bestandsanzeige „noch 2 Stück in Graz“:** Ist sie eine Stunde alt, fährt die Kundin umsonst in die Filiale. Gefordert sind Sekunden bis wenige Minuten; das rechtfertigt einen Stream.
- **Kassenbon:** Der Betrag muss sofort stimmen. Das leistet die Transaktion des Kassensystems, kein abgeleitetes System.

Zeigt die Anzeige zehn Sekunden lang noch drei statt zwei Stück, ist das eine kleine Verletzung der Timeliness: ärgerlich, aber in zehn Sekunden behoben.

## Trade-offs und Entscheidungsregel

Mehr Aktualität kostet: dauerhaft laufende Verarbeitung, Überwachung, schwierigere Fehlerbehandlung. Sofortige Aktualität über Systemgrenzen verlangt Koordination, die bei Ausfällen alles anhält. Regel: Für jeden Datenfluss die geforderte Aktualität als Zahl festhalten und die einfachste Lösung wählen, die sie erfüllt. Im Zweifel ist Integrity wichtiger als Timeliness, siehe [Timeliness vs. Integrity](#timeliness-vs-integrity).

## Typische Fehlvorstellungen

- „Aktuell heißt schnell.“ Antwortzeit und Aktualität sind verschiedene Größen.
- „Veraltete Daten sind falsche Daten.“ Sie sind richtig für einen früheren Zeitpunkt.
- „Alle Daten müssen in Echtzeit vorliegen.“ Die meisten Entscheidungen brauchen das nicht.

## Selbsttest

1. Worin unterscheidet sich eine Verletzung der Timeliness von einer Verletzung der Integrity?
2. Eine Abfrage antwortet in 20 Millisekunden mit dem Bestand von gestern. Welche Eigenschaft ist gut, welche schlecht?
3. Szenario: Die Personalplanung für nächste Woche nutzt Umsatzdaten. Welche Aktualität reicht?

<details><summary>Lösung</summary>

1. Sie ist vorübergehend und verschwindet durch Warten; eine Integritätsverletzung bleibt, bis sie repariert wird.
2. Die Antwortzeit ist gut, die Timeliness schlecht.
3. Tagesaktualität; ein nächtlicher Batch genügt.

</details>

## Frag deinen AI-Agenten

- „Ich nenne dir sechs Datenflüsse eines Händlers. Frage mich je Fluss nach der geforderten Aktualität und schlage die einfachste Lösung vor.“
- „Erkläre den Unterschied zwischen Antwortzeit und Aktualität mit einem Alltagsbeispiel.“

## Verwandt

- [Integrity](#integrity)
- [Timeliness vs. Integrity](#timeliness-vs-integrity)
- Batch vs. Stream
- Replication Lag
- Response Time

## Quelle und Weiterlesen

- DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571

<a id="integrity"></a>

---

# Integrity

## In einem Satz

Integrity (Integrität) bedeutet, dass Daten unbeschädigt sind: nichts geht verloren, nichts ist doppelt, widersprüchlich oder falsch; eine Verletzung bleibt bestehen, bis jemand sie findet und repariert.

## Warum das wichtig ist

Eine verspätete Zahl ist lästig, eine falsche Zahl ist gefährlich. Fehlt ein Verkauf im Bestand oder wird eine Zahlung doppelt gebucht, korrigiert sich das nie von selbst, und alle daraus abgeleiteten Berichte, Prognosen und Entscheidungen erben den Fehler. Integrity ist deshalb die Eigenschaft, an der man nicht spart.

## Wie es funktioniert

In Architekturen mit Derived Data heißt Integrity: Jedes abgeleitete System enthält genau das, was sich aus dem System of Record ergibt. Das Bemerkenswerte ist, dass sich dies ohne verteilte Transaktionen erreichen lässt. Vier Bausteine:

1. Eine Eingabe wird als ein einziges, unveränderliches Event in ein Log geschrieben; das ist der eine atomare Schritt.
2. Alles Weitere wird durch deterministische Verarbeitung daraus abgeleitet.
3. Eine eindeutige Kennung der Anfrage läuft durch alle Stufen mit; damit lassen sich Wiederholungen erkennen ([Idempotence](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/idempotence.md), End-to-End Argument).
4. Events bleiben unverändert erhalten, sodass abgeleitete Daten nach einem Fehler neu berechnet werden können (Replay).

Das Bild zeigt eine Überweisung ohne verteilte Transaktion. Die Anfrage wird in das Log des Quellkontos geschrieben. Ein Prozessor für dieses Konto prüft den Kontostand, bucht ab und schreibt zwei Folge-Events in die Logs des Zielkontos und des Gebührenkontos. Deren Prozessoren buchen ein. Jeder Prozessor arbeitet nur mit seinem eigenen Zustand; stürzt einer ab, setzt er an seinem Log fort.

Harte Regeln wie „jede Reservierungsnummer nur einmal“ lassen sich einhalten, indem alle Anfragen, die einander widersprechen könnten, über denselben Schlüssel in dieselbe Partition gelangen und dort der Reihe nach entschieden werden. Viele Geschäftsregeln sind in Wahrheit weicher: Sie dürfen kurz verletzt und nachträglich bereinigt werden, etwa durch Entschuldigung und Gutschrift.

## Am Modehändler

Eine Umlagerung von fünf Wolljacken von Linz nach Graz darf weder Jacken erzeugen noch vernichten. Die Umlagerung wird als ein Event mit eindeutiger Nummer geschrieben. Der Prozessor für Linz zieht fünf ab und erzeugt ein Folge-Event für Graz; der Prozessor für Graz zählt fünf dazu. Fällt Graz zwischendurch aus, ist der Bestand dort einige Minuten zu niedrig (Timeliness), aber nach dem Neustart stimmt die Summe (Integrity).

## Trade-offs und Entscheidungsregel

Strikte Vorabprüfung jeder Regel verlangt Koordination und macht das System langsamer und anfälliger für Stillstand. Nachträgliches Bereinigen ist robuster, kostet aber gelegentlich eine Entschuldigung. Ob dieser Preis vertretbar ist, entscheidet das Geschäft, nicht die Technik. Regel: Integrity immer sichern; Timeliness nach Bedarf; harte Vorabprüfung nur dort, wo ein Fehler nicht rückholbar ist.

## Typische Fehlvorstellungen

- „Integrity braucht verteilte Transaktionen.“ Ein Log, deterministische Ableitung und Idempotenz genügen in vielen Fällen.
- „Jede Geschäftsregel muss sofort erzwungen werden.“ Viele dürfen kurz verletzt und dann korrigiert werden.

## Selbsttest

1. Eine Zahlung wurde wegen einer Wiederholung doppelt gebucht. Timeliness oder Integrity?
2. Nenne zwei Bausteine, mit denen ein Streaming-System Integrity ohne verteilte Transaktion erreicht.
3. Wer entscheidet, ob eine Regel nachträglich bereinigt werden darf?

<details><summary>Lösung</summary>

1. Integrity; Warten behebt den Fehler nicht.
2. Zum Beispiel: Eingabe als ein unveränderliches Event; durchgängige Kennung zur Erkennung von Wiederholungen (weiters deterministische Ableitung, aufbewahrte Events).
3. Das Geschäft, anhand der Kosten einer Entschuldigung.

</details>

## Frag deinen AI-Agenten

- „Erkläre mir an einer Lagerumbuchung, wie Integrity ohne verteilte Transaktion gewahrt bleibt.“
- „Hier sind fünf Geschäftsregeln eines Händlers. Hilf mir zu unterscheiden, welche hart und welche weich sind.“

## Verwandt

- [Timeliness](#timeliness)
- [Timeliness vs. Integrity](#timeliness-vs-integrity)
- End-to-End Argument
- [Auditing](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/auditing.md)
- Exactly-once im Stream

## Quelle und Weiterlesen

- DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571
- DDIA 2e, Kap. 13 „Enforcing Constraints“ S. 566
- DDIA 2e, Kap. 13 „Aiming for Correctness“ S. 561

<a id="timeliness-vs-integrity"></a>

---

# Timeliness vs. Integrity

## In einem Satz

Timeliness fragt, ob die Daten aktuell sind; Integrity fragt, ob sie richtig sind. Fehlende Aktualität heilt durch Warten, fehlende Richtigkeit nur durch Reparatur.

## Warum das wichtig ist

Das Wort „Konsistenz“ vermischt beide Eigenschaften, und daraus entstehen Fehlentscheidungen: Teams bezahlen teure Koordination, um sofortige Aktualität zu erzwingen, wo sie niemand braucht, oder nehmen stillschweigend falsche Daten hin, weil „eventual consistency eben so ist“. Die Trennung erlaubt eine klare Priorität: Integrity ist nicht verhandelbar, Timeliness ist eine Frage des Bedarfs.

## Wie es funktioniert

| Kriterium | [Timeliness](#timeliness) | [Integrity](#integrity) |
|---|---|---|
| Frage | Wie alt ist, was ich sehe? | Stimmt, was ich sehe? |
| Typische Verletzung | Anzeige hinkt Sekunden bis Stunden nach | doppelte Buchung, verlorener Datensatz, Widerspruch |
| Dauer der Verletzung | vorübergehend | dauerhaft |
| Abhilfe | warten oder neu laden | finden und reparieren |
| Folge für Abgeleitetes | keine, sobald aufgeholt | Fehler vererbt sich in alle abgeleiteten Daten |
| Technische Mittel | Streaming, synchrone Verfahren | unveränderliche Events, [Idempotence](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/idempotence.md), durchgängige Kennungen, [Auditing](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/auditing.md) |
| Verhandelbar | ja, je Anwendungsfall | nein |

Klassische Transaktionen liefern beides zugleich, aber nur innerhalb eines Systems und um den Preis von Koordination (Transaction). Architekturen mit Event-Log und Derived Data trennen die beiden: Sie sichern Integrity und liefern Timeliness mit kleiner Verzögerung. Das ist für die meisten Geschäftsfälle der bessere Tausch, weil ein Ausfall eines Teilsystems dann nur dessen Aktualität betrifft und nicht alles anhält (Eventual Consistency).

## Am Modehändler

| Situation beim Händler | Welche Eigenschaft | Folge |
|---|---|---|
| Produktseite zeigt 10 Sekunden lang noch 3 statt 2 Stück | Timeliness | behebt sich von selbst |
| Morgen-Dashboard zeigt den Umsatz von vorgestern, weil der Nachtjob hing | Timeliness | nach dem nächsten Lauf richtig |
| Ein Bon wurde nach einem Neustart doppelt in den Bestand eingerechnet | Integrity | bleibt falsch, bis jemand korrigiert |
| Summe der Filialbestände passt nicht zu Wareneingang minus Verkauf | Integrity | Ursache suchen, reparieren |
| Preisänderung ist im Shop schon sichtbar, an der Kasse erst in einer Minute | Timeliness | kurzer Unterschied, vertretbar |

Der Händler legt fest: Die Bestandsanzeige darf einige Sekunden nachhinken. Sie darf nie dauerhaft falsch sein. Deshalb gibt es den nächtlichen Abgleich zwischen Event-Log und Anzeige.

## Trade-offs und Entscheidungsregel

Entscheidungsregel:

1. Integrity immer sichern: Eingaben als unveränderliche Events, Verarbeitung wiederholbar, Wiederholungen erkennbar, regelmäßiger Abgleich.
2. Timeliness je Datenfluss als Zahl festlegen und die einfachste Lösung wählen, die sie erfüllt (Batch vs. Stream).
3. Sofortige Aktualität über Systemgrenzen nur dort erzwingen, wo ein Fehler nicht rückholbar wäre; sonst nachträglich bereinigen und sich entschuldigen.

Mehr Koordination senkt die Zahl der Fälle, in denen man sich für eine Unstimmigkeit entschuldigen muss, und erhöht die Zahl der Fälle, in denen man sich für einen Ausfall entschuldigen muss. Gesucht ist der Punkt, an dem beides zusammen am wenigsten kostet.

## Typische Fehlvorstellungen

- „Eventual Consistency heißt, die Daten sind ungefähr richtig.“ Sie sind verzögert, aber am Ende genau richtig; sonst ist es ein Integritätsfehler.
- „Echtzeit ist ein Qualitätsmerkmal der Daten.“ Sie sagt nichts über Richtigkeit.
- „Wer Streaming einsetzt, verzichtet auf Korrektheit.“ Er verzichtet auf sofortige Aktualität.

## Selbsttest

1. Ordne zu: „Bericht ist einen Tag alt“ und „Zahlung zweimal abgebucht“.
2. Welche der beiden Eigenschaften ist verhandelbar?
3. Was ist der Preis dafür, beide Eigenschaften gleichzeitig über mehrere Systeme zu erzwingen?

<details><summary>Lösung</summary>

1. Timeliness; Integrity.
2. Timeliness, je nach Anwendungsfall.
3. Koordination zwischen den Systemen; fällt eines aus, stehen alle.

</details>

## Frag deinen AI-Agenten

- „Ich schildere dir acht Störfälle. Lass mich je Fall Timeliness oder Integrity zuordnen und korrigiere mich.“
- „Hilf mir, für unsere Datenflüsse die geforderte Aktualität und die nötigen Integritätsprüfungen aufzuschreiben.“

## Verwandt

- [Timeliness](#timeliness)
- [Integrity](#integrity)
- [Auditing](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/auditing.md)
- Eventual Consistency
- Selbsttest Kapitel 13 und 14

## Quelle und Weiterlesen

- DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571

<a id="etl-als-batch"></a>

---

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

Batch-ETL ist einfach, robust und nachvollziehbar, liefert aber höchstens die Aktualität des Laufintervalls. Wer Minuten braucht, verkürzt das Intervall oder stellt auf einen Änderungsstrom um und zahlt dafür mit mehr Betriebsaufwand. Regel: Rohdaten immer unverändert aufbewahren, Transformationen als Code versionieren, jeden Lauf wiederholbar halten ([Idempotence](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/idempotence.md)).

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

<a id="fault-tolerance"></a>

---

# Fault Tolerance

## In einem Satz

Fault Tolerance (Fehlertoleranz) ist die Fähigkeit eines Systems, seinen Dienst weiter zu erbringen, obwohl bestimmte Teile fehlerhaft sind.

## Warum das wichtig ist

Fehlertoleranz ist der Mechanismus, der einen [Fault](#fault-vs-failure) daran hindert, zum Failure zu werden. Sie kostet Geld, weil sie Redundanz verlangt. Die Managementfrage lautet daher: Welche Fehler wollen wir überstehen, und was ist uns das wert?

## Wie es funktioniert

Fehlertoleranz gilt immer nur für bestimmte Arten und eine bestimmte Zahl von Faults. Kein System übersteht alles. Drei Fehlerquellen:

| Quelle | Eigenheit | Gegenmittel |
|---|---|---|
| Hardware | häufig, aber meist voneinander unabhängig | Redundanz: gespiegelte Platten, mehrere Rechner, mehrere Standorte |
| Software | stark korreliert, weil überall derselbe Code läuft; kann viele Knoten zugleich treffen | Tests, Isolation von Prozessen, Überwachung, schrittweises Ausrollen |
| Menschen | Konfigurationsänderungen sind eine Hauptursache von Ausfällen | sichere Bedienoberflächen, Testumgebungen, schnelles Zurückrollen, Lernen ohne Schuldzuweisung |

Redundanz auf Softwareebene über mehrere Maschinen hat einen Zusatznutzen: Einzelne Rechner können für Wartung abgeschaltet werden, während der Dienst weiterläuft (Rolling Upgrade).

Ob die Toleranz tatsächlich funktioniert, zeigt nur der Ernstfall. Deshalb lösen manche Organisationen Faults absichtlich aus (Fault Injection, Chaos Engineering), um die Mechanismen laufend zu prüfen.

## Am Modehändler

- Hardware: Der Bestandsdienst läuft auf mehreren Rechnern mit Replication; fällt einer aus, übernehmen die anderen.
- Software: Alle Kassen der 42 Filialen laufen mit derselben Version. Ein Programmfehler, etwa bei der Zeitumstellung, trifft alle gleichzeitig; Redundanz hilft hier nicht. Neue Versionen werden daher zuerst in wenigen Filialen ausgerollt.
- Menschen: Eine falsch eingespielte Preisliste ist wahrscheinlicher als ein Hardwaredefekt. Wichtig sind ein rascher Weg zurück und eine Nachbesprechung, die nach Ursachen im Ablauf sucht.
- Test: In einer ruhigen Nacht wird die Leitung einer Filiale gezielt getrennt, um zu sehen, ob die Kasse puffert.

## Trade-offs und Entscheidungsregel

- Zuerst festlegen, welche Faults toleriert werden müssen: ein Rechner, ein Standort, ein Bedienfehler.
- Hardware-Redundanz hilft nur gegen unabhängige Fehler. Gegen korrelierte Fehler helfen Vielfalt, schrittweises Ausrollen und Rückwege.
- Fehlertoleranz macht das System komplexer; nicht mehr einbauen, als der Schaden rechtfertigt, siehe Simplicity.
- Verteilte Fehlertoleranz bringt eigene Probleme mit, siehe Kapitel 9.

## Typische Fehlvorstellungen

- „Mit Redundanz ist das System sicher.“ Nur gegen die Fehlerart, für die sie gebaut wurde.
- „Hardware ist die Hauptursache von Ausfällen.“ Häufiger sind Software- und Bedienfehler.
- „Wer den Fehler gemacht hat, ist schuld.“ Fehler von Menschen zeigen meist Schwächen im Gesamtsystem aus Technik und Organisation.

## Selbsttest

1. Warum schützt Redundanz schlecht gegen Softwarefehler?
2. Was ist der Zweck von Chaos Engineering?
3. Nenne zwei Maßnahmen gegen Bedienfehler.

<details><summary>Lösung</summary>

1. Weil alle redundanten Knoten denselben Code ausführen und der Fehler sie gleichzeitig trifft.
2. Fehlertoleranz-Mechanismen durch absichtlich ausgelöste Faults regelmäßig zu prüfen.
3. Zum Beispiel Testumgebung, schnelles Zurückrollen, schrittweises Ausrollen, klare Bedienoberflächen.

</details>

## Frag deinen AI-Agenten

- *Erkläre mir Fault Tolerance anhand der Seite `fault-tolerance.md` im Lernpaket: zuerst in drei Sätzen für eine Managerin, dann technisch für einen Engineer, jeweils am Modehändler.*
- *Ich beschreibe dir ein System mit seinen Komponenten. Finde mit mir die Single Points of Failure und frage bei jedem, ob sich Fehlertoleranz dort lohnt.*
- *Stelle mir nacheinander drei Fragen zu Fault Tolerance, warte jeweils auf meine Antwort und korrigiere sie nur anhand der Wiki-Seite; nenne die Stelle, auf die du dich stützt.*

## Verwandt

- [Fault vs. Failure](#fault-vs-failure)
- Replication
- Verteilt vs. Single-Node
- Backward und Forward Compatibility: Voraussetzung für Rolling Upgrades

## Quelle und Weiterlesen

- DDIA 2e, Kap. 2 „Fault Tolerance“ S. 43
- DDIA 2e, Kap. 2 „Hardware and Software Faults“ S. 44
- DDIA 2e, Kap. 2 „Humans and Reliability“ S. 47

<a id="kap-02"></a>

---

# Kapitel 2 – Defining Nonfunctional Requirements

## Worum es geht

Funktionale Anforderungen sagen, was ein System tun soll. Nichtfunktionale Anforderungen (Nonfunctional Requirements) sagen, wie gut: wie schnell, wie zuverlässig, bei welcher Last, mit welchem Pflegeaufwand. Das Kapitel gibt diesen vier Eigenschaften eine genaue Bedeutung und Messgrößen. Damit wird aus dem Wunsch *schnell und stabil* etwas, das sich vereinbaren, prüfen und bezahlen lässt.

Für diese Lehrveranstaltung ist es das wichtigste Grundlagenkapitel: Die Anforderungsliste, mit der jede Architekturentscheidung beginnt, entspricht seiner Gliederung.

## Die vier Eigenschaften

| Eigenschaft | Leitfrage | Seiten |
|---|---|---|
| **Performance** | Wie schnell antwortet das System, und wie viel schafft es? | Response Time, Throughput, [Percentiles](#percentiles), SLO und SLA |
| **Reliability** | Arbeitet es korrekt weiter, wenn etwas schiefgeht? | [Fault vs. Failure](#fault-vs-failure), [Fault Tolerance](#fault-tolerance) |
| **Scalability** | Was geschieht, wenn die Last wächst? | Load, Scalability, Shared-Nothing, Scaling up vs. Scaling out |
| **Maintainability** | Lässt es sich über Jahre betreiben, verstehen und ändern? | Maintainability (mit Operability und Evolvability), Simplicity |

## Die Fallstudie des Kapitels

Das Kapitel beginnt mit einem Rechenbeispiel aus einem sozialen Netzwerk: Soll die Startseite bei jedem Aufruf frisch aus den Tabellen zusammengestellt oder beim Schreiben vorbereitet werden? Die Lehre daraus: Lastzahlen entscheiden über die Architektur, und vorbereitete Ergebnisse verlagern Arbeit vom Lesen zum Schreiben. In diesem Wiki steht dieselbe Überlegung am Modehändler in Load und Materialized View.

## Am Modehändler

- Performance: Die Bestandsanzeige braucht ein Ziel für das 99. Perzentil der Response Time; die nächtliche Absatzprognose braucht einen Fertigstellungszeitpunkt.
- Reliability: Der Ausfall einer Kasse darf nicht zum Ausfall der Anzeige für eine ganze Stadt werden.
- Scalability: Die Frage lautet nicht, ob das System skaliert, sondern was bei 84 statt 42 Filialen geschieht.
- Maintainability: Ein neues Bonfeld muss sich einführen lassen, ohne alle Kassen am selben Tag umzustellen.

## Lesehinweis

- Reihenfolge für den Einstieg: Response Time, [Percentiles](#percentiles), SLO und SLA, dann [Fault vs. Failure](#fault-vs-failure), Load, Scalability, zuletzt Simplicity.
- Wer aus der Statistik kommt, beginnt mit [Percentiles](#percentiles): Antwortzeiten sind rechtsschief verteilt, deshalb Median und Perzentile statt Mittelwert.
- Wer aus dem Management kommt, beginnt mit SLO und SLA und Maintainability.
- Achtung auf einen häufigen Kurzschluss: Eine kurze Response Time sagt nichts darüber, wie aktuell die gezeigten Daten sind. Das ist eine eigene Anforderung, siehe [Timeliness](#timeliness).
- Die Klausur fragt aus diesem Kapitel vor allem Zuordnungen (Fault oder Failure), kleine Rechnungen (Perzentile, Last, Verfügbarkeit) und Szenario-Entscheidungen (Scaling up oder out).

## Selbsttest

[Selbsttest zu Kapitel 1 und 2](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/konzepte/fragen-kap-01-02.md)

## Quelle und Weiterlesen

- DDIA 2e, Kap. 2 „Defining Nonfunctional Requirements“ S. 33
- DDIA 2e, Kap. 2 „Case Study: Social Network Home Timelines“ S. 34
- DDIA 2e, Kap. 2 „Describing Performance“ S. 37
- DDIA 2e, Kap. 2 „Reliability and Fault Tolerance“ S. 43
- DDIA 2e, Kap. 2 „Scalability“ S. 49
- DDIA 2e, Kap. 2 „Maintainability“ S. 52

<a id="aufgaben"></a>

---

# Aufgaben zu T2

Zwei Aufgaben aus dem Termin, hier mit den drei Phasen für die Arbeit zu Hause: ohne Agent, mit Agent, ohne Agent. Im Termin laufen beide Aufgaben mit denselben Phasen und einem Timer am Beamer. Die Übung mit den Prüfregeln als Code steht in [uebung-pruefregeln.md](#uebung-pruefregeln). Die Selbstkontrolle steht am Ende dieser Datei; sieh erst nach, wenn du Phase 3 abgeschlossen hast. Was auf deinem Blatt steht, hat ein Mensch geschrieben.

Der Fall: Ein Modehändler mit 42 Filialen und Onlineshop berechnet jede Nacht eine Absatzprognose je Filiale und Variante, die um 6 Uhr als Bestellvorschlag vorliegen muss. Der Übungsdatensatz im Repo ist kleiner (12 Filialen, 800 Varianten, rund 400.000 Zeilen); sein Rohdatensatz enthält sechs eingebaute Fehlertypen und liegt in Moodle.

## Aufgabe 1: Drei Fragen an den Datensatz (Notebook NB1 Teil A)

### Auftrag

Paare, 40 Minuten im Termin; zu Hause allein in etwa 45 Minuten. Material: das Notebook NB1 Teil A in Colab oder die Papierfassung, ein Blatt Papier. Lernziel L8: **Skalenniveau und Kenngrößen** wählen, Median und Mittelwert deuten, eine strukturelle 0 von einem fehlenden Wert unterscheiden. Beantwortet zu zweit die drei Fragen:

- **F1** Skalenniveau von `filialnummer3`, `verkaufspreis_ifw`, `kz_aktion` und `date_bestand_ums`, dazu das passende Diagramm für (a) Absatzmenge je Wochentag, (b) Verteilung des Verkaufspreises, (c) Anteil Aktions- gegen Normalverkäufe.
- **F2** Median und Mittelwert der Tagesmenge je Variante, Filiale und Verkaufstag (nur Verkäufe): Warum unterscheiden sie sich, und welche Kenngröße beschreibt den Normaltag?
- **F3** Wochentagsprofil der Gesamtmenge: Welcher Tag fehlt, und was heißt das für eine Prognose?
- **Zusatz** Verteilung des Verkaufspreises: Preislagen benennen.

Die Schritte im Notebook, die erwarteten Ausgaben und die Papierfassung stehen in der Übung des Lernpakets T1: [../T1/uebung-notebook.md](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/../T1/uebung-notebook.md). Bedienung und Syntax sind nicht klausurrelevant; die Befunde und ihre Deutung schon.

### Phase 1 (ohne Agent)

10 Minuten, Geräte zu. Schreibt zuerst auf Papier, was ihr erwartet: die vier Skalenniveaus, eine Schätzung für Median und Mittelwert der Tagesmenge (1, 5 oder 20 Stück? Mittelwert darüber oder darunter?), den Wochentag, der fehlen wird, und warum.

### Phase 2 (mit Agent)

18 Minuten. Ergänzt nur die mit `___` markierten Stellen und führt die Zellen aus. Lasst euch den Code erklären („Was macht groupby hier?“, Prompt E4 aus [prompts.md](#prompts)) und eure Deutung prüfen („Ich sage, der Median beschreibt den Normaltag. Stimmt das, und warum?“, Prompt P3). Notiert eine Aussage des Agenten, die von den Konzeptseiten abweicht. Ohne Agent: Lies die Seite [Skalenniveau und Kenngrößen](#skalenniveau-und-kenngroessen) und prüfe deine Antwort zu F1 an der Tabelle dort.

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

Jede Karte zeigt drei bis vier Zeilen aus dem Rohdatensatz; der Fehlertyp steht nicht darauf. Spalten wie im Datensatz: `date_bestand_ums` (Buchungstag), `variantennummer8` (Variante), `filialnummer3` (Filiale), `umsatz_menge_mk9` (Stück), `verkaufspreis_ifw` (Euro), `kz_aktion` (A Aktion, R regulär). Beantworte vier Fragen:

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

15 Minuten, ohne Datenzugriff: Der Agent sieht nur deine Karte, nicht den Datensatz. Formuliere die Prüfregel in einem Satz und lass sie vom Agenten in eine Abfrage (SQL oder pandas) übersetzen (Prompt P5 aus [prompts.md](#prompts)); lass deine Begründung prüfen („Wir sagen, dieser Fehler heilt von selbst. Welche Annahme steckt darin?“, Prompt P6). Notiere eine Aussage des Agenten, die von den Konzeptseiten abweicht. Ohne Agent: Lies die Seite [Datenqualität als Reliability](#datenqualitaet-als-reliability) und vergleiche deine Prüfregel mit der Tabelle dort.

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

<a id="uebung-pruefregeln"></a>

---

# Übung zu T2: Drei Prüfregeln als Code

## Worum es geht

Die Live-Demo aus Input 2, zum Nachmachen: drei Prüfregeln der nächtlichen Pipeline als je eine Codezelle. Im Termin lief die Demo auf dem Rohdatensatz; hier läuft sie zuerst auf dem sauberen Datensatz aus diesem Repo, und du siehst, wie eine Prüfregel aussieht, wenn alles in Ordnung ist. Die Zahlen des Rohdatensatzes aus der Demo stehen in der Papierfassung. Buchthema: Prüfungen gespeicherter Daten im Transform-Schritt einer Batch-Strecke (DDIA 2e, Kap. 11 „Extract–Transform–Load“ S. 476; DDIA 2e, Kap. 13 „Trust, but Verify“ S. 575) und die Frage, welche Fehler ein späterer Lauf heilt und welche nicht (DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571). Lernziel L3: Prüfregel formulieren, spätere Lieferung einordnen, Urteil ableiten. Dauer: rund 30 Minuten einschließlich Reflexion. Syntax ist nicht klausurrelevant; die Prüfregel in einem Satz und ihre Deutung schon.

## Was du brauchst

Nur einen Browser und ein Google-Konto für Colab. Öffne das Notebook NB1 Teil A über den Startlink https://colab.research.google.com/github/muehlburger/bid-ws2026/blob/main/notebooks/BID_NB1_TeilA.ipynb, führe die Zellen 1 und 2 aus (sie laden `data/clean/variantenumsatz.parquet` und legen die Spalte `date` an) und füge am Ende drei neue Codezellen ein (Menü „Einfügen“, „Codezelle“). Wer kein Colab nutzen will oder kann, arbeitet mit der Papierfassung unten und hat davon keinen Nachteil.

Optional auf dem Rohdatensatz (`data/raw/Variantenumsatz.csv.gz` im Repo, auch in Moodle, Abschnitt T2): statt Zelle 1 diese Zeilen ausführen; die Spalte `date` entsteht dann erst in Schritt 2. Oder du öffnest gleich das Demo-Notebook der Live-Demo: https://colab.research.google.com/github/muehlburger/bid-ws2026/blob/main/notebooks/BID_T2_Demo_Rohdaten.ipynb

```python
url = "https://raw.githubusercontent.com/muehlburger/bid-ws2026/main/data/raw/Variantenumsatz.csv.gz"
df = pd.read_csv(url, sep=";", decimal=",", dtype={"date_bestand_ums": str})
```

## Phase 1 (ohne Agent): Vorhersage

Schreibe vor dem Start drei Vorhersagen auf Papier:

1. Wie viele doppelte Zeilen (gleiches Datum, gleiche Variante, gleiche Filiale) erwartest du im sauberen Datensatz, und wie viele im Rohdatensatz: 0, 100, 1.000 oder 10.000?
2. In welcher Reihenfolge müssen die Prüfregeln „Datumsformat“ und „Duplikate“ laufen, und warum?
3. Wie zählst du „Tage ohne Zeile je Filiale“, ohne dass jede Filiale die Sonntage als Lücke meldet?

## Phase 2 (mit Agent): Schritte

Der Agent darf die Befehle erklären (Prompt E4 aus [prompts.md](#prompts)); der Code steht vollständig hier. Die Deutung schreibst du selbst.

**Schritt 1: Duplikate.** Prüfregel: Der Schlüssel Datum, Variante, Filiale darf nur einmal vorkommen.

```python
KEY = ["date_bestand_ums", "variantennummer8", "filialnummer3"]
print("Exact duplicates:", int(df.duplicated().sum()))
print("Key duplicates:", int(df.duplicated(subset=KEY).sum()))
```

Erwartete Ausgabe auf dem sauberen Datensatz: `Exact duplicates: 0` und `Key duplicates: 0`. Je Tag gibt es eine Zeile je Variante und Filiale, regulär oder Aktion, nie beide; deshalb gehört das Aktionskennzeichen nicht in den Schlüssel.

**Schritt 2: Datumsformate, dann noch einmal Duplikate.** Prüfregel: Jede Zeile muss als ISO-Datum (JJJJ-MM-TT) lesbar sein. Danach wird explizit normalisiert, mit zwei bekannten Formaten, ohne Raten von Tag und Monat.

```python
s = df["date_bestand_ums"].astype(str)
iso = s.str.match(r"^\d{4}-\d{2}-\d{2}$")
dmy = s.str.match(r"^\d{2}\.\d{2}\.\d{4}$")
print("ISO:", int(iso.sum()), "| DMY:", int(dmy.sum()), "| other:", int((~iso & ~dmy).sum()))
df["date"] = pd.to_datetime(s.where(iso), format="%Y-%m-%d").fillna(pd.to_datetime(s.where(dmy), format="%d.%m.%Y"))
print("Key duplicates after normalising:", int(df.duplicated(subset=["date", "variantennummer8", "filialnummer3"]).sum()))
```

Erwartete Ausgabe auf dem sauberen Datensatz: `ISO: 399994 | DMY: 0 | other: 0` und `Key duplicates after normalising: 0`.

**Schritt 3: Tage ohne Zeile je Filiale.** Prüfregel: Öffnungstage je Filiale ohne eine einzige Zeile zählen; als Öffnungstag gilt ein Tag, an dem irgendeine Filiale eine Zeile hat.

```python
rows_per_store_day = df.groupby(["filialnummer3", "date"]).size().unstack("filialnummer3")  # NaN = no row that day
gaps = rows_per_store_day.isna().sum().sort_values(ascending=False)
print(gaps.to_string())
```

Erwartete Ausgabe auf dem sauberen Datensatz: für alle zwölf Filialen `0`. Die Sonntage fallen heraus, weil an ihnen keine Filiale eine Zeile hat; sie sind kein Öffnungstag im Sinn der Regel.

## Wenn es nicht läuft (Papierfassung)

Ausgaben der drei Zellen auf dem Rohdatensatz (Live-Demo im Termin, Datensatz mit Seed 42, 401.210 Zeilen gegenüber 399.994 im sauberen Datensatz):

| Zelle | Ausgabe auf dem Rohdatensatz | Auf dem sauberen Datensatz |
|---|---|---|
| 1 Duplikate | exakt gleiche Zeilen 1.550; gleicher Schlüssel 1.573 | 0 und 0 |
| 2 Datumsformate | ISO 397.198; Tag.Monat.Jahr 4.012; andere 0; Duplikate nach der Normalisierung 1.598 | 399.994; 0; 0; 0 |
| 3 Tage ohne Zeile | Filiale 9: 6 Tage (07.12.2024 und 09. bis 13.12.2024); Filiale 5: 3 Tage (12., 14. und 15.07.2025); alle anderen 0 | alle 0 |

Dazu im Anhang der Demo: 2.006 Zeilen ohne Preis, 12 Zeilen mit einer Menge ab 100 Stück.

## Phase 3 (ohne Agent): Reflexion

Drei Fragen auf Papier, je zwei Sätze:

1. Warum findet die Duplikatprüfung nach der Datumsnormalisierung 25 Zeilen mehr als davor, und was folgt daraus für die Reihenfolge der Prüfregeln?
2. Filiale 9 hat sechs Tage ohne Zeile. Welche zweite Quelle entscheidet, ob die Lücke von selbst heilt, und was liefert die Pipeline um 6 Uhr, solange das offen ist?
3. Schreibe für den Fehler „Verkaufspreis leer“ eine Prüfregel in einem Satz und die vier Antworten auf „Was bewirkt eine spätere Lieferung?“ auf; kreuze die richtige an.

## Musterreflexion

1. Ein Duplikat, dessen zweite Zeile das Datum als Tag.Monat.Jahr trägt, sieht vor der Normalisierung wie eine neue Zeile aus, weil der Datumstext verschieden ist. Erst nach der Normalisierung stimmen die Schlüssel überein; deshalb läuft die Formatprüfung zuerst, dann die Duplikatprüfung. Beide Fehler bleiben ohne Korrektur bestehen (Integrity): Die Pipeline entdoppelt und weist unlesbare Daten zurück, mit Warnung.
2. Das Kassenprotokoll (oder die Liefermeldung) der Filiale 9: „Kasse ausgefallen, Daten folgen“ heißt heilt von selbst (Timeliness), der Lauf von morgen hat die Zeilen; „Daten verloren“ heißt, die Lücke bleibt ein fehlender Wert. Um 6 Uhr liefert die Pipeline die Prognose ohne diese Tage, gekennzeichnet und mit Warnung; sie füllt nicht mit 0 und bricht nicht ab, weil der Fault einer Filiale nicht zum Failure der Prognose werden darf.
3. Prüfregel: `verkaufspreis_ifw` ist nicht leer und größer 0. Antworten: heilt von selbst (Timeliness); bleibt ohne Korrektur bestehen (Integrity); reparierbar aus Stammdaten; kein Datenfehler. Richtig: reparierbar aus Stammdaten, der Preis steht in der Preisliste der Variante; die Pipeline warnt, zählt die Menge und ergänzt den Wert.

## Optional: lokal installieren

Im Termin nicht unterstützt. Wer lokal arbeiten will: `uv` installieren, dann im Ordner mit dem Notebook und den Dateien aus `data/clean/`:

```bash
uv run --with pandas==3.0.5 --with pyarrow==26.0.1 --with matplotlib==3.11.2 --with jupyterlab jupyter lab
```

## Quelle

DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571; DDIA 2e, Kap. 11 „Extract–Transform–Load“ S. 476; DDIA 2e, Kap. 13 „Trust, but Verify“ S. 575. Konzeptseiten im Paket: [Datenqualität als Reliability](#datenqualitaet-als-reliability), [Timeliness](#timeliness), [Integrity](#integrity), [ETL als Batch](#etl-als-batch). Die Zahlen des Rohdatensatzes stammen aus einem Lauf des Demo-Notebooks der Lehrveranstaltung am 08.12.2026; die Zahlen des sauberen Datensatzes aus `data/clean/` dieses Repos.

<a id="so-fragt-die-klausur"></a>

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

K5: (b) Histogramm; der Preis ist metrisch. Kreis- und Balkendiagramme passen zu nominalen Merkmalen, die Artikelnummer ist ein Name ([Skalenniveau und Kenngrößen](#skalenniveau-und-kenngroessen)).

K6: Median 2 (vierter Wert der sortierten Reihe), Mittelwert 28 durch 7 gleich 4. Der Median, weil der Ausreißer 14 den Mittelwert verdoppelt ([Skalenniveau und Kenngrößen](#skalenniveau-und-kenngroessen), [Percentiles](#percentiles)).

K-T2-1: Median (22 + 25) / 2 = 23,5 ms. p95: Position 10 mal 0,95 = 9,5, aufgerundet 10, also 190 ms. Ziel nicht erfüllt. Die Rangregel allein ergäbe für p50 die Position 5, also 22 ms; deshalb verlangt das Item beide Schritte getrennt. Botschaft: p95 sagt, wie lange jeder Zwanzigste wartet; der Mittelwert 45,8 ms sagt das nicht ([Percentiles](#percentiles)).

K-T2-2: `filialnummer3` nominal (Zahl, aber Name), `verkaufspreis_ifw` metrisch, `kz_aktion` nominal, Größe XS bis L ordinal ([Skalenniveau und Kenngrößen](#skalenniveau-und-kenngroessen)).

K-T2-3: 1 heilt von selbst (Timeliness): die Kasse liefert nach, der Lauf von morgen hat die Zeilen. 2, 3, 5 bleiben ohne Korrektur bestehen (Integrity); Reparatur daneben: entdoppeln, zurückweisen, prüfen. 4 reparierbar aus Stammdaten: Preis aus der Preisliste. 6 kein Datenfehler: Stockout ist ein Signal, der Beleg ist der bestätigte Bestand null ([Datenqualität als Reliability](#datenqualitaet-als-reliability)).

K-T2-4: (b). (a) macht aus einem Fault einen Failure, (c) macht aus einem reparierbaren Fehler einen Integrity-Fehler (Umsatz 0), (d) ist Overengineering: Die Verspätung einer Quelle löst kein Streaming ([Datenqualität als Reliability](#datenqualitaet-als-reliability), [Fault vs. Failure](#fault-vs-failure)).

K-T2-5: Fault: (1), (3). Failure: (2), (4). Fehlertoleranz heißt: Faults ja, Failures nein. Ohne das betrachtete System wäre (1) mehrdeutig (für die Kasse ein Failure), ohne „bestätigter Bestand, zugesagte Anzeige“ wäre (4) mehrdeutig ([Fault vs. Failure](#fault-vs-failure)).

K-T2-6: (b). Dieselbe Variante wird am selben Tag in mehreren Filialen verkauft, (a) würde diese Verkäufe löschen; (c) und (d) fassen verschiedene Tage beziehungsweise Varianten zusammen. Das Aktionskennzeichen gehört erst dann in den Schlüssel, wenn ein Export regulär und Aktion am selben Tag getrennt bucht ([Datenqualität als Reliability](#datenqualitaet-als-reliability)).

<a id="prompts"></a>

---

# Prompts für deinen Agenten zu T2

Alle Prompts sind für kostenlose Zugänge gedacht und funktionieren mit jedem Chat-Agenten. Gib dem Agenten zuerst die Datei [T2_komplett.md](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T2/T2_komplett.md) (Link zum Einfügen: https://raw.githubusercontent.com/muehlburger/bid-ws2026/main/lernpakete/T2/T2_komplett.md; hochladen, einfügen oder den Link nennen) und beginne mit dem Rahmenprompt. Platzhalter stehen in geschweiften Klammern. Du findest hier keine Prompts, die ein Ergebnis für dich erzeugen; schreiben, rechnen und entscheiden musst du selbst. Neu in T2 ist das Übersetzen: Du formulierst die Prüfregel in einem Satz, der Agent macht daraus eine Abfrage, und du prüfst, ob sie deinen Satz trifft.

## Rahmenprompt

Einmal am Beginn jeder Sitzung:

> Du bist mein Lerncoach für die Lehrveranstaltung „Big Data“. Deine einzige Quelle ist die Datei `T2_komplett.md` aus dem Repo `muehlburger/bid-ws2026`, die ich dir gebe. Regeln: Erkläre kurz und am Beispiel des Modehändlers. Nenne zu jeder fachlichen Aussage die Datei oder Seite, auf die du dich stützt. Steht etwas nicht in der Quelle, sag „steht nicht im Lernpaket“. Sag mir keine Lösungen vor: Frag zuerst nach meinem eigenen Versuch. Lobe nichts, was falsch ist. Fachbegriffe bleiben Englisch, alles andere auf Deutsch. Ich schreibe am Ende eine Klausur ohne dich; hilf mir so, dass ich es dann allein kann.

## Erklären

| Nr. | Prompt |
|---|---|
| E1 | Erkläre mir {Begriff: Skalenniveau, Median und Mittelwert, Percentiles und die Rangregel, Prüfregel, Timeliness und Integrity, Fault und Failure} in fünf Sätzen am Beispiel des Modehändlers, ohne Fachjargon. Nenne die Seite, auf die du dich stützt. Stelle mir danach eine Frage, mit der ich zeige, ob ich es verstanden habe, und warte auf meine Antwort. |
| E2 | Erkläre mir {Begriff} zweimal: zuerst als Entscheidungsfrage für eine Geschäftsführerin (Was kostet es, was bringt es, wann nicht?), dann als Mechanismus für einen Entwickler (Was passiert Schritt für Schritt?). Je höchstens fünf Sätze. |
| E3 | Ich habe „heilt von selbst (Timeliness)“ und „bleibt ohne Korrektur bestehen (Integrity)“ verwechselt. Stelle beide in einer Tabelle mit drei Zeilen gegenüber (Was passiert beim Lauf von morgen? Was muss die Pipeline tun? Beispiel beim Modehändler) und nenne die häufigste Fehlvorstellung aus dem Lernpaket dazu. |
| E4 | Ich verstehe den Schritt {Schritt} in der Übung oder in Aufgabe {1 oder 2} nicht. Erkläre mir nur diesen Schritt an einem kleineren Beispiel mit anderen Zahlen. Rechne mein Beispiel nicht für mich. |

## Prüfen

| Nr. | Prompt |
|---|---|
| P1 | Hier ist meine Deutung der drei Befunde aus dem Notebook: „{Text}“. Prüfe sie gegen die Seite Skalenniveau und Kenngrößen: Verwechsle ich Datentyp und Skalenniveau, Mittelwert und Normaltag, fehlenden Wert und strukturelle 0? Sag mir nur, wo, nicht wie es richtig heißt. |
| P2 | Hier ist mein Rechenweg für Median und p95 von {Zahlen} nach der Rangregel: {Rechenweg}. Sag mir nur, in welcher Zeile der erste Fehler steckt und welche Regel ich dort verletzt habe. Nenne das richtige Ergebnis nicht. |
| P3 | Ich erkläre dir jetzt {Begriff} in meinen eigenen Worten: „{Text}“. Bewerte in drei Punkten: Was stimmt, was fehlt, was ist falsch. Belege jeden Punkt mit der Seite aus dem Lernpaket. |
| P4 | Ich habe in Phase 1 der Übung vorhergesagt: „{Vorhersage}“. Die Zelle zeigt: {Ergebnis}. Hilf mir herauszufinden, warum meine Vorhersage abweicht, indem du mir zwei Fragen stellst. Erkläre erst, wenn ich beide beantwortet habe. |
| P5 | Hier ist meine Prüfregel für die Station {1 bis 6} in einem Satz: „{Satz}“. Übersetze sie in eine pandas- oder SQL-Abfrage auf einer Tabelle mit den Spalten date_bestand_ums, variantennummer8, filialnummer3, umsatz_menge_mk9, verkaufspreis_ifw, kz_aktion. Erkläre mir danach, welche Annahme meine Regel macht, die in der Abfrage sichtbar wird, und frag mich, ob sie stimmt. Schlag mir keine andere Regel vor. |
| P6 | Wir sagen für die Station {1 bis 6}: „Dieser Fehler {heilt von selbst, bleibt ohne Korrektur bestehen, ist reparierbar aus Stammdaten, ist kein Datenfehler}, und die Pipeline {bricht ab, weist zurück und warnt, läuft weiter}.“ Welche Annahme steckt darin, und welcher Beleg aus einer zweiten Quelle würde sie bestätigen oder widerlegen? Nenne mir nicht die Lösung, sondern nur die Annahme und die Quelle. |

## Abfragen

| Nr. | Prompt |
|---|---|
| A1 | Stelle mir fünf Fragen zu {Thema: Skalenniveau und Diagramm, Median und Perzentile, Prüfregeln, spätere Lieferung, Fault und Failure} im Stil von `so-fragt-die-klausur.md`: Auswahl, Zuordnung oder eine kleine Rechnung. Eine Frage nach der anderen, warte jeweils auf meine Antwort, löse dann auf und nenne die Seite. Verwende andere Zahlen und Fehlerzeilen als im Lernpaket. |
| A2 | Frag mich die Begriffe aus `begriffe.md` von T2 ab: Du nennst den Begriff, ich gebe die Definition in einem Satz, du sagst, ob der Kern stimmt. Begriffe, die ich nicht kann, kommen am Ende noch einmal. |
| A3 | Gib mir drei bis vier Zeilen einer erfundenen Stationenkarte (Spalten wie im Datensatz, Filialen 2 bis 12, Varianten 10000000 bis 10000799) mit genau einem der sechs Fehlertypen, ohne ihn zu nennen. Ich beantworte die vier Fragen der Station; du korrigierst nur anhand der Lösungstabelle in `aufgaben.md`. |

## Gegenposition

| Nr. | Prompt |
|---|---|
| G1 | Ich habe entschieden: Die Pipeline soll bei {Fehler} {abbrechen, zurückweisen und warnen, weiterlaufen}. Vertritt die Gegenposition, so überzeugend du kannst, mit Argumenten aus dem Lernpaket (Fault gegen Failure, Integrity vor Timeliness). Danach verteidige ich meine Entscheidung, und du sagst mir, welches Argument offen bleibt. |
| G2 | Unser Team will {Technologie: ein Streaming-System, eine Datenqualitätsplattform, einen Cluster} einführen, damit Datenfehler nie wieder passieren. Stell mir die Prüffrage der Lehrveranstaltung: Welches Problem zwingt uns zu dieser zusätzlichen Komplexität? Frag so lange nach, bis ich ein konkretes Problem nenne oder zugebe, dass eine Prüfregel reicht. |

## Übertragen auf den Modehändler

| Nr. | Prompt |
|---|---|
| U1 | Gib mir eine neue Situation beim Modehändler (42 Filialen, Onlineshop, nächtliche Absatzprognose um 6 Uhr), in der {Begriff} die entscheidende Rolle spielt. Beschreibe nur die Situation in vier Sätzen. Ich sage dir dann, was die Pipeline tun soll und warum. |
| U2 | Ich nenne dir einen Datenfehler aus meinem Berufsalltag, ohne Firmennamen und ohne echte Daten: {Beispiel}. Hilf mir, ihn auf den Modehändler zu übersetzen: Welchem der sechs Fehlertypen entspricht er, was wäre die Prüfregel, und was bewirkt eine spätere Lieferung? |

## Regeln

- Agent erlaubt in den Phasen mit der Überschrift „mit Agent“. In den Phasen „ohne Agent“ sind Geräte zu.
- Deklaration auf jedem Blatt: „Agent verwendet: nein / ja, wofür: Erklären, Prüfen, Übersetzen der Prüfregel, Abfragen, Gegenposition, anderes.“ Unbenotet, ohne Folgen.
- Keine echten Firmendaten, Kundendaten, Personendaten oder Zugangsdaten in einen Agenten. Der synthetische Datensatz, sein Rohdatensatz und der Modehändler genügen für alles.
- Quiz Q2: Versuch 1 ohne Agent und mit Zeitlimit, damit du siehst, wo du stehst. Weitere Versuche frei, mit Agent erlaubt, bitte deklarieren.
- Klausur und Probeklausur: ohne Agent.
