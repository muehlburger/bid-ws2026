---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: readme
titel: "Lernpaket T3: KI-Einführung, Modelle trainieren"
lernziele: [L11]
wiki: [konzepte/ki-modell.md, konzepte/training-und-inferenz.md, konzepte/problemklassen-der-ki.md, konzepte/mit-vorgehensmodell.md]
quellen: ["DDIA 2e, Kap. 11 „Machine Learning“ S. 478", "DDIA 2e, Kap. 1 „Systems of Record and Derived Data“ S. 10", "DDIA 2e, Kap. 14 „Bias and Discrimination“ S. 586"]
klausurrelevant: true
sprache: de-AT
erzeugt: false
stand: 2026-12-20
version: 1
---

# Lernpaket T3: KI-Einführung, Modelle trainieren

Termin 3 der Lehrveranstaltung Big Data (BID), Samstag, 19.12.2026, 08:00 bis 11:15, online in Teams. Dieses Paket ist die Textfassung des Termins, so wie er gehalten wurde: Es enthält alles, was du für die beiden Aufgaben, das Quiz Q3 und die Klausuritems zu T3 brauchst. Ein Buch brauchst du nicht; Verweise auf das Buch (Kleppmann/Riccomini, Designing Data-Intensive Applications, 2. Auflage) sind Lesehinweise. Die Inhalte dieses Termins stammen nicht aus dem Buch; jede Konzeptseite nennt ihre Quelle.

T3 klärt, was ein KI-Modell ist und wie Training und Inferenz zusammenhängen (Zyklus 1, mit Teachable Machine im Browser), und zeigt mit dem MIT-Vorgehensmodell, wie man vom Fall zur KI-Lösung kommt (Zyklus 2, mit dem Workbook). Die Verkaufsprognose am Händlerdatensatz mit dem Notebook NB2 (Features, Baseline, Fehler in Stück) wurde in T3 nicht mehr behandelt und kommt in T4 mit dem Lernpaket T4; wer vorher hineinschauen will, findet das Notebook unter `notebooks/BID_NB2_Verkaufsprognose.ipynb` in diesem Repo.

## Was du nach T3 kannst

| Nr. | Du kannst … | Wo du es übst |
|---|---|---|
| L11 | erklären, was ein KI-Modell ist und was es nicht ist, Training von Inferenz unterscheiden und sagen, wozu getrennte Testdaten dienen; die Problemklassen Klassifikation, Regression, Zeitreihe, Mustererkennung und generative KI einem Fall zuordnen; die vier Stufen des MIT-Vorgehensmodells (Intelligenz, Geschäftsprozess, KI-Technologie, Implementieren) auf einen Fall anwenden und die fünf KI-Risiken benennen | Aufgabe 1 (Teachable Machine), Aufgabe 2 (Workbook), Übung Teachable Machine, Items K-T3-1 bis K-T3-8 |

## Fahrplan des Termins (wie gehalten)

| Block | Inhalt | Lernziel | Agent |
|---|---|---|---|
| Start und Rückblick | Technik-Check im Chat, Lückensatz aus T2 („Der Lauf um 6 Uhr darf nicht an einer Filiale scheitern, aber auch nie eine falsche Prognose liefern“) | – | – |
| Input 1 | Was ist ein KI-Modell: seit wann es den Begriff gibt, KI, Machine Learning, Deep Learning, Foundation Model, generative KI; Programmieren gegen Machine Learning; Training und Inferenz; Live-Demo in Teachable Machine | L11 | – |
| Pause | 10 Minuten | – | – |
| Übung 1 | 15 Minuten bis 09:50: jede Person trainiert in Teachable Machine ein eigenes Modell mit zwei Klassen und testet es mit neuen Bildern; danach Diskussion: Was war Training, was Inferenz, was Testdaten? | L11 | ohne |
| Input 2 | Das MIT-Vorgehensmodell: Technology First gegen Needs First, die vier Stufen mit allen Teilfragen, Problemklassen, Beispiele, Datenstrategie, Implementieren, KI-Risiken | L11 | – |
| Abschluss | Das MIT-Workbook gemeinsam durchgesprochen: Stufe 1 bis 4 mit den Fragen je Stufe; Hinweis auf das Gruppenprojekt mit dem Workbook; Ende 11:15 | L11 | – |

Nicht gehalten und nach T4 verschoben: Verkaufsprognose mit NB2 (Features aus dem Datum und der Vorwoche, Leakage, Baseline gegen Modell, Fehler in Stück). Im Termin war der Agent in der Übung nicht nötig; zu Hause gelten die drei Phasen aus [aufgaben.md](aufgaben.md): ohne Agent, mit Agent, ohne Agent.

## Gruppenprojekt

Seit T3 gibt es zwei Wege zur positiven Note: die Moodle-Klausur am Ende oder das Gruppenprojekt mit dem MIT-Workbook (Workbook ausfüllen, Präsentation erstellen, in Teams in der Gruppe halten und aufzeichnen, drei Dateien abgeben). Es zählt die bessere der beiden Noten. Aufgabe 2 in [aufgaben.md](aufgaben.md) übt genau das am Händlerfall, mit einem Musterbeispiel in der Selbstkontrolle. Frist, Umfang und Beurteilungskriterien des Gruppenprojekts stehen in Moodle, nicht hier.

## So lernst du mit diesem Paket

1. **Konzeptpfad lesen und Selbsttests machen.** [konzepte.md](konzepte.md) sagt dir, welche Seiten in `konzepte/` Pflicht sind und in welcher Reihenfolge. Jede Seite endet mit drei Selbsttestfragen.
2. **Aufgaben in drei Phasen bearbeiten.** [aufgaben.md](aufgaben.md) und [uebung-teachable-machine.md](uebung-teachable-machine.md): zuerst ohne Agent vorhersagen oder entscheiden, dann mit dem Agenten prüfen, dann ohne Agent in eigenen Worten wiedergeben. Die Selbstkontrolle steht am Ende jeder Datei.
3. **Zum Schluss ohne Agent:** [so-fragt-die-klausur.md](so-fragt-die-klausur.md). Erst lösen, dann mit den Lösungen vergleichen.

Richtwert für zu Hause: rund eine Stunde für dieses Paket, dazu das Quiz Q3 in Moodle (höchstens 15 Fragen, beliebig wiederholbar, unbenotet, mit Rückmeldung je Frage), sobald es freigeschaltet ist. Der Gesamtaufwand des Selbststudiums liegt laut Beschreibung der Lehrveranstaltung bei rund fünf Stunden je Termin einschließlich Klausurvorbereitung.

## Dateien

| Datei | Inhalt |
|---|---|
| [konzepte.md](konzepte.md) | Konzeptpfad: welche Seite wann, Status Pflicht, Kern oder Ausblick |
| `konzepte/` | Konzeptseiten in eigenen Worten mit Beispiel am Modehändler und Selbsttest (erzeugt aus dem Wiki der Lehrveranstaltung) |
| [begriffe.md](begriffe.md) | Glossar: jeder Begriff in einem Satz (erzeugt) |
| [aufgaben.md](aufgaben.md) | Aufgabe 1 Teachable Machine und Aufgabe 2 MIT-Workbook für die Absatzprognose, mit Phasen, zwei Stufen und Selbstkontrolle |
| [uebung-teachable-machine.md](uebung-teachable-machine.md) | Übung: ein eigenes Bildmodell im Browser trainieren und testen, mit Papierfassung |
| [so-fragt-die-klausur.md](so-fragt-die-klausur.md) | die acht Beispielitems K-T3-1 bis K-T3-8 mit Lösungen |
| [prompts.md](prompts.md) | Rahmenprompt und Prompts für deinen Agenten |
| [T3_komplett.md](T3_komplett.md) | alles in einer Datei, zum Hochladen in deinen Agenten (erzeugt) |

Die Lernpakete der vorigen Termine liegen in [../T1/](../T1/README.md) (vier Qualitäten, Fault gegen Failure, Batch gegen Stream) und [../T2/](../T2/README.md) (Datenexploration, Datenqualität als Reliability). Teachable Machine: <https://teachablemachine.withgoogle.com>.

## Regeln für den Agenten

Dein AI-Agent (Claude, ChatGPT oder ein anderer) ist Coach, nicht Ghostwriter: Er erklärt, prüft deine Begründung, stellt dir die Fragen einer Workbook-Stufe und fragt dich ab. In den Phasen „ohne Agent“ bleiben die Geräte zu, weil die Klausur ohne Agent läuft. Gib nie Daten deines Arbeitgebers in einen Agenten; der Modehändler und der synthetische Datensatz genügen für alles, auch für das Gruppenprojekt. Die ausführlichen Regeln stehen in der [AGENTS.md des Repos](../../AGENTS.md).
