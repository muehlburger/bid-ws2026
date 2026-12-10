---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T2
datum: 2026-12-12
datei: readme
titel: "Lernpaket T2: Datenexploration und Datenqualität als Reliability"
lernziele: [L1, L3, L8]
wiki: [konzepte/skalenniveau-und-kenngroessen.md, konzepte/percentiles.md, konzepte/datenqualitaet-als-reliability.md, konzepte/fault-vs-failure.md]
quellen: ["DDIA 2e, Kap. 2 „Average, Median, and Percentiles“ S. 40", "DDIA 2e, Kap. 2 „Reliability and Fault Tolerance“ S. 43", "DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571", "DDIA 2e, Kap. 11 „Extract–Transform–Load“ S. 476"]
klausurrelevant: true
sprache: de-AT
erzeugt: false
stand: 2026-12-08
version: 1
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

Im Termin ist der Agent nur in den Phasen mit der Überschrift „mit Agent“ erlaubt. Zu Hause gelten die drei Phasen aus [aufgaben.md](aufgaben.md): ohne Agent, mit Agent, ohne Agent.

## So lernst du mit diesem Paket

1. **Konzeptpfad lesen und Selbsttests machen.** [konzepte.md](konzepte.md) sagt dir, welche Seiten in `konzepte/` Pflicht sind und in welcher Reihenfolge. Jede Seite endet mit drei Selbsttestfragen.
2. **Aufgaben in drei Phasen bearbeiten.** [aufgaben.md](aufgaben.md) und [uebung-pruefregeln.md](uebung-pruefregeln.md): zuerst ohne Agent entscheiden oder rechnen, dann den Agenten prüfen lassen, dann ohne Agent etwas Neues wiedergeben. Die Selbstkontrolle steht am Ende jeder Datei.
3. **Zum Schluss ohne Agent:** [so-fragt-die-klausur.md](so-fragt-die-klausur.md). Erst lösen, dann mit den Lösungen vergleichen.

Richtwert für zu Hause: rund eine Stunde für dieses Paket, dazu Quiz Q2 in Moodle (höchstens 15 Fragen, beliebig wiederholbar, unbenotet, mit Rückmeldung je Frage). Der Gesamtaufwand des Selbststudiums liegt laut Beschreibung der Lehrveranstaltung bei rund fünf Stunden je Termin einschließlich Klausurvorbereitung.

## Dateien

| Datei | Inhalt |
|---|---|
| [konzepte.md](konzepte.md) | Konzeptpfad: welche Seite wann, Status Pflicht, Kern oder Ausblick |
| `konzepte/` | Konzeptseiten in eigenen Worten mit Beispiel am Modehändler und Selbsttest (erzeugt aus dem Wiki der Lehrveranstaltung) |
| [begriffe.md](begriffe.md) | Glossar: jeder Begriff in einem Satz (erzeugt) |
| [aufgaben.md](aufgaben.md) | Aufgabe 1 Notebook und Aufgabe 2 Stationen mit Phasen, zwei Stufen und Selbstkontrolle (alle sechs Stationenkarten) |
| [uebung-pruefregeln.md](uebung-pruefregeln.md) | Übung: die drei Prüfregeln der Live-Demo als Code auf dem Datensatz, mit Papierfassung |
| [so-fragt-die-klausur.md](so-fragt-die-klausur.md) | die acht Beispielitems K5, K6 und K-T2-1 bis K-T2-6 mit Lösungen |
| [prompts.md](prompts.md) | Rahmenprompt und Prompts für deinen Agenten |
| [T2_komplett.md](T2_komplett.md) | alles in einer Datei, zum Hochladen in deinen Agenten (erzeugt) |

Datensatz und Notebook liegen in diesem Repo unter `data/clean/` und `notebooks/`; der Einstieg steht in der [README des Repos](../../README.md). Der Rohdatensatz (mit den sechs Fehlertypen) liegt unter `data/raw/`, das Demo-Notebook der Live-Demo unter `notebooks/BID_T2_Demo_Rohdaten.ipynb`; welche Zeilen fehlerhaft sind, steht nicht im Repo. Das Lernpaket T1 mit den Grundlagen (vier Qualitäten, Fault gegen Failure, Batch gegen Stream) liegt in [../T1/](../T1/README.md).

## Regeln für den Agenten

Dein AI-Agent (Claude, ChatGPT oder ein anderer) ist Coach, nicht Ghostwriter: Er erklärt, prüft deine Begründung, übersetzt deine Prüfregel in eine Abfrage und fragt dich ab. In den Phasen „ohne Agent“ bleiben die Geräte zu, weil die Klausur ohne Agent läuft. Gib nie Daten deines Arbeitgebers in einen Agenten; der Modehändler und der synthetische Datensatz genügen für alles. Die ausführlichen Regeln stehen in der [AGENTS.md des Repos](../../AGENTS.md).
