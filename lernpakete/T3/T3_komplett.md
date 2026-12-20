---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: komplett
titel: Lernpaket T3 komplett
lernziele: [L11]
wiki: []
quellen: []
klausurrelevant: true
sprache: de-AT
erzeugt: true
erzeugt_aus: [README.md:2588871f5252, begriffe.md:efc7b8e12a0c, konzepte.md:be8c141f9878, konzepte/ki-modell.md:b521cf7a0703, konzepte/training-und-inferenz.md:66675794ee7a, konzepte/teachable-machine.md:0326ac9baf45, konzepte/ml-als-batch.md:c31385830898, konzepte/derived-data.md:8ee51a482802, konzepte/problemklassen-der-ki.md:8cda0dcf768a, konzepte/mit-vorgehensmodell.md:27567eb2ba08, konzepte/ki-risiken.md:379702e30a45, konzepte/ki-werkzeuge.md:2ce3e779c0d2, aufgaben.md:0d19f96ec392, uebung-teachable-machine.md:b596e7d5eb8c, so-fragt-die-klausur.md:c56e3a9e45df, prompts.md:65e1e3a10fe4]
stand: 2026-12-20
version: 1
---
# Lernpaket T3 in einer Datei

Alle Teile des Lernpakets hintereinander, für den Upload in einen AI-Agenten oder zum Lesen am Stück: README, Glossar, Konzeptpfad, die Konzeptseiten mit Status Pflicht und Kern, Aufgaben, Übung, So fragt die Klausur, Prompts. Seiten mit Status Ausblick sind nicht enthalten; Links darauf führen ins Repo. Diese Datei im Repo: https://raw.githubusercontent.com/muehlburger/bid-ws2026/main/lernpakete/T3/T3_komplett.md. Erzeugt mit build_lernpaket.py; nicht von Hand ändern. Für deinen Agenten gilt der Rahmenprompt am Ende der Datei: Er ist Coach, nicht Ghostwriter.

<a id="readme"></a>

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

Nicht gehalten und nach T4 verschoben: Verkaufsprognose mit NB2 (Features aus dem Datum und der Vorwoche, Leakage, Baseline gegen Modell, Fehler in Stück). Im Termin war der Agent in der Übung nicht nötig; zu Hause gelten die drei Phasen aus [aufgaben.md](#aufgaben): ohne Agent, mit Agent, ohne Agent.

## Gruppenprojekt

Seit T3 gibt es zwei Wege zur positiven Note: die Moodle-Klausur am Ende oder das Gruppenprojekt mit dem MIT-Workbook (Workbook ausfüllen, Präsentation erstellen, in Teams in der Gruppe halten und aufzeichnen, drei Dateien abgeben). Es zählt die bessere der beiden Noten. Aufgabe 2 in [aufgaben.md](#aufgaben) übt genau das am Händlerfall, mit einem Musterbeispiel in der Selbstkontrolle. Frist, Umfang und Beurteilungskriterien des Gruppenprojekts stehen in Moodle, nicht hier.

## So lernst du mit diesem Paket

1. **Konzeptpfad lesen und Selbsttests machen.** [konzepte.md](#konzepte) sagt dir, welche Seiten in `konzepte/` Pflicht sind und in welcher Reihenfolge. Jede Seite endet mit drei Selbsttestfragen.
2. **Aufgaben in drei Phasen bearbeiten.** [aufgaben.md](#aufgaben) und [uebung-teachable-machine.md](#uebung-teachable-machine): zuerst ohne Agent vorhersagen oder entscheiden, dann mit dem Agenten prüfen, dann ohne Agent in eigenen Worten wiedergeben. Die Selbstkontrolle steht am Ende jeder Datei.
3. **Zum Schluss ohne Agent:** [so-fragt-die-klausur.md](#so-fragt-die-klausur). Erst lösen, dann mit den Lösungen vergleichen.

Richtwert für zu Hause: rund eine Stunde für dieses Paket, dazu das Quiz Q3 in Moodle (höchstens 15 Fragen, beliebig wiederholbar, unbenotet, mit Rückmeldung je Frage), sobald es freigeschaltet ist. Der Gesamtaufwand des Selbststudiums liegt laut Beschreibung der Lehrveranstaltung bei rund fünf Stunden je Termin einschließlich Klausurvorbereitung.

## Dateien

| Datei | Inhalt |
|---|---|
| [konzepte.md](#konzepte) | Konzeptpfad: welche Seite wann, Status Pflicht, Kern oder Ausblick |
| `konzepte/` | Konzeptseiten in eigenen Worten mit Beispiel am Modehändler und Selbsttest (erzeugt aus dem Wiki der Lehrveranstaltung) |
| [begriffe.md](#begriffe) | Glossar: jeder Begriff in einem Satz (erzeugt) |
| [aufgaben.md](#aufgaben) | Aufgabe 1 Teachable Machine und Aufgabe 2 MIT-Workbook für die Absatzprognose, mit Phasen, zwei Stufen und Selbstkontrolle |
| [uebung-teachable-machine.md](#uebung-teachable-machine) | Übung: ein eigenes Bildmodell im Browser trainieren und testen, mit Papierfassung |
| [so-fragt-die-klausur.md](#so-fragt-die-klausur) | die acht Beispielitems K-T3-1 bis K-T3-8 mit Lösungen |
| [prompts.md](#prompts) | Rahmenprompt und Prompts für deinen Agenten |
| [T3_komplett.md](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T3/T3_komplett.md) | alles in einer Datei, zum Hochladen in deinen Agenten (erzeugt) |

Die Lernpakete der vorigen Termine liegen in [../T1/](#readme) (vier Qualitäten, Fault gegen Failure, Batch gegen Stream) und [../T2/](#readme) (Datenexploration, Datenqualität als Reliability). Teachable Machine: <https://teachablemachine.withgoogle.com>.

## Regeln für den Agenten

Dein AI-Agent (Claude, ChatGPT oder ein anderer) ist Coach, nicht Ghostwriter: Er erklärt, prüft deine Begründung, stellt dir die Fragen einer Workbook-Stufe und fragt dich ab. In den Phasen „ohne Agent“ bleiben die Geräte zu, weil die Klausur ohne Agent läuft. Gib nie Daten deines Arbeitgebers in einen Agenten; der Modehändler und der synthetische Datensatz genügen für alles, auch für das Gruppenprojekt. Die ausführlichen Regeln stehen in der [AGENTS.md des Repos](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T3/../../AGENTS.md).

<a id="begriffe"></a>

---

# Begriffe zu T3

Erzeugt aus den Konzeptseiten des Pakets (Abschnitt „In einem Satz“); nicht von Hand ändern. Fachbegriffe bleiben Englisch, die deutsche Erklärung steht in Klammern. Jede Zeile führt zur Seite mit Mechanismus, Beispiel am Modehändler und Selbsttest.

| Begriff | In einem Satz | Seite |
|---|---|---|
| Derived Data | Derived Data (abgeleitete Daten) entstehen, indem vorhandene Daten kopiert, umgeformt oder verdichtet werden; sie sind redundant, lassen sich aber jederzeit aus ihrer Quelle neu erzeugen. | [Derived Data](#derived-data) |
| KI-Modell | Ein KI-Modell ist eine Rechenvorschrift mit vielen Parametern, die aus Eingabedaten ein Resultat berechnet; die Parameter hat niemand programmiert, sie wurden im Training an Beispiele angepasst. | [KI-Modell](#ki-modell) |
| KI-Risiken | KI-Risiken sind die fünf Arten, auf die ein Modell im Betrieb versagt, obwohl es im Test gut aussah: schlechte Generalisierung, Bias, fehlende Erklärbarkeit, unbeabsichtigtes Verhalten und gezielte Täuschung (Adversarial Attacks). | [KI-Risiken](#ki-risiken) |
| KI-Werkzeuge in der Praxis | Acht Werkzeuge decken die Praxis vom Laptop bis zum Rechenzentrum ab: Modelle ausführen (Ollama, vLLM, Inference Providers), Modelle und Daten finden (Hugging Face), Daten beschriften (Label Studio), Bilder erkennen (Ultralytics), Bilder erzeugen (ComfyUI) und Modelle angreifen, um sie zu prüfen (Adversarial Robustness Toolbox). | [KI-Werkzeuge in der Praxis](#ki-werkzeuge) |
| MIT-Vorgehensmodell | Das MIT-Vorgehensmodell führt in vier Stufen vom Bedarf zur KI-Lösung: Intelligenz (welches Verhalten, gemessen woran, in welchem Umfang), Geschäftsprozess (welcher Ablauf ändert sich wie), KI-Technologie (welches Modell, welche Daten) und Implementieren (wie bauen, welche Risiken). | [MIT-Vorgehensmodell](#mit-vorgehensmodell) |
| ML als Batch | Machine Learning als Batch heißt: Merkmale berechnen, ein Modell trainieren und Vorhersagen für viele Fälle auf einmal erzeugen, jeweils als wiederholbarer Job über einen abgeschlossenen Datenbestand. | [ML als Batch](#ml-als-batch) |
| Problemklassen der KI | Eine Problemklasse sagt, welche Art von Resultat ein Modell liefern soll: eine Klasse (Klassifikation), eine Zahl (Regression), eine Zahl über die Zeit (Zeitreihe), eine Struktur in den Daten (Mustererkennung) oder neuen Inhalt (generative KI). | [Problemklassen der KI](#problemklassen-der-ki) |
| Teachable Machine | Teachable Machine ist ein kostenloses Browserwerkzeug von Google, mit dem man aus eigenen Bildern, Tönen oder Körperhaltungen in Sekunden ein Klassifikationsmodell trainiert und es sofort live testet; es macht Training, Test und Inferenz mit der Hand erfahrbar. | [Teachable Machine](#teachable-machine) |
| Training und Inferenz | Training passt die Parameter eines Modells an Beispiele mit bekanntem Resultat an; Inferenz wendet das fertige Modell auf neue Daten an; Training ist teuer und selten, Inferenz billig und häufig. | [Training und Inferenz](#training-und-inferenz) |

<a id="konzepte"></a>

---

# Konzeptpfad T3

Lies die Seiten in dieser Reihenfolge. **Pflicht** und **Kern** sind klausurrelevant und stehen auch in [T3_komplett.md](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T3/T3_komplett.md); **Ausblick** ist Vertiefung für Interessierte und wird in T3 nicht geprüft. Die Leitfrage sagt, worum es im Termin ging; die Seite erklärt das Konzept zeitlos. Jede Seite endet mit drei Selbsttestfragen. Die Seiten dieses Termins stammen nicht aus dem Buch der Lehrveranstaltung; jede nennt ihre Quelle. Zwei Seiten (ML als Batch, Derived Data) schlagen die Brücke zum Buch: Ein Modell ist abgeleitete Daten, und Training ist ein Batch-Schritt.

## Zyklus 1: Was ist ein KI-Modell?

| Nr. | Seite | Leitfrage im Termin | Lernziel | Status | Lesezeit |
|---|---|---|---|---|---|
| 1 | [KI-Modell](#ki-modell) | Was geht beim Programmieren hinein und heraus, was beim Machine Learning? Was ist generativ, was nicht? | L11 | Pflicht | 6 min |
| 2 | [Training und Inferenz](#training-und-inferenz) | Was war in Teachable Machine Training, was Inferenz, was Testdaten? | L11 | Pflicht | 6 min |
| 3 | [Teachable Machine](#teachable-machine) | Wie trainiert man in einer Viertelstunde ein eigenes Modell, und wofür taugt es nicht? | L11 | Kern | 5 min |
| 4 | [ML als Batch](#ml-als-batch) | Warum läuft das Training des Händlers nachts als Batch und die Inferenz um 6 Uhr? | L11 | Kern | 5 min |
| 5 | [Derived Data](#derived-data) | Warum ist ein Modell abgeleitete Daten und kein System of Record? | L11 | Kern | 5 min |

## Zyklus 2: Vom Fall zur KI-Lösung

| Nr. | Seite | Leitfrage im Termin | Lernziel | Status | Lesezeit |
|---|---|---|---|---|---|
| 6 | [Problemklassen der KI](#problemklassen-der-ki) | Welche Problemklasse ist die Absatzprognose, welche die Regalkamera? | L11 | Pflicht | 6 min |
| 7 | [MIT-Vorgehensmodell](#mit-vorgehensmodell) | Welche vier Stufen führen vom Bedarf zur KI-Lösung, und warum steht die Technologie erst an dritter Stelle? | L11 | Pflicht | 7 min |
| 8 | [KI-Risiken](#ki-risiken) | Woran scheitert ein Modell im Betrieb, das im Test gut war? | L11 | Kern | 6 min |
| 9 | [KI-Werkzeuge in der Praxis](#ki-werkzeuge) | Lokal, im eigenen Rechenzentrum oder gemietet: Was entscheidet die Wahl des Werkzeugs? | L11 | Kern | 6 min |
| 10 | [Predictive Analytics](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T3/konzepte/predictive-analytics.md) | Was ändert sich, sobald die Vorhersage über Menschen entscheidet? | L11 | Ausblick | 5 min |
| 11 | [Bias und Diskriminierung](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T3/konzepte/bias-und-diskriminierung.md) | Wie kommt die Verzerrung in das Modell, und wer trägt die Verantwortung? | L11 | Ausblick | 5 min |
| 12 | [Kapitel 11: Batch Processing](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T3/konzepte/kap-11.md) | Wo im Buch steht Machine Learning als Batch-Schritt? | L11 | Ausblick | 5 min |

Lesezeit für Pflicht und Kern: rund 50 Minuten, verteilt auf die Tage nach dem Termin. Wer wenig Zeit hat, liest die vier Pflichtseiten und macht die Selbsttests; das reicht für Q3. Für das Gruppenprojekt sind MIT-Vorgehensmodell, Problemklassen und KI-Risiken die wichtigsten Seiten.

<a id="ki-modell"></a>

---

# KI-Modell

## In einem Satz

Ein KI-Modell ist eine Rechenvorschrift mit vielen Parametern, die aus Eingabedaten ein Resultat berechnet; die Parameter hat niemand programmiert, sie wurden im Training an Beispiele angepasst.

## Warum das wichtig ist

Der Begriff „Künstliche Intelligenz“ ist fast 70 Jahre alt: Das Forschungsfeld wurde 1956 im Dartmouth Summer Research Project begründet. Neu ist nicht die Idee, sondern der Sprung in der Praxis: Modelle erkennen Bilder, übersetzen Texte, sagen Proteinstrukturen voraus und bekamen dafür 2024 Nobelpreise in Physik und Chemie. Wer über ein KI-Projekt entscheidet, muss wissen, was so ein Modell ist und was nicht: angewandte Mathematik und Statistik, keine Magie. Es löst Routine- und Analyseaufgaben oft schneller und gleichmäßiger als Menschen, aber nur die Aufgaben, für die es Beispiele gab.

## Wie es funktioniert

Die Begriffe liegen wie Schalen ineinander:

| Begriff | Bedeutung |
|---|---|
| Künstliche Intelligenz (KI) | Oberbegriff: Computer erledigen Aufgaben, die sonst menschliche Intelligenz brauchen (Entscheiden, Erkennen, Sprache verstehen) |
| Machine Learning (ML, maschinelles Lernen) | Teilgebiet: Das Programm lernt die Regeln aus Daten, statt dass jemand sie schreibt |
| Deep Learning (DL) | Teilgebiet von ML: neuronale Netze mit vielen Schichten für komplexe Muster in großen Datenmengen |
| Foundation Model | vortrainiertes Modell auf riesigen Daten, das für eigene Zwecke angepasst wird (Large Language Model, Vision Language Model) |
| Generative KI | erzeugt Inhalte (Text, Bild, Musik, Code) aus einer Eingabe; nicht jedes KI-Modell ist generativ: Klassifikations-, Regressions- und Sequenzmodelle sagen Werte voraus |

Der Kern des Unterschieds zum Programmieren: Beim Programmieren gibt man Daten und Regeln hinein und bekommt ein Resultat. Beim Machine Learning gibt man Daten und bekannte Resultate hinein und bekommt die Regeln heraus. Diese Regeln sind das Modell. Verkürzt: Daten hinein, Resultat heraus, dazwischen das Modell. Wie Training und Anwendung zusammenhängen, steht auf [Training und Inferenz](#training-und-inferenz); welche Aufgaben ein Modell übernehmen kann, auf [Problemklassen der KI](#problemklassen-der-ki).

## Am Modehändler

Die nächtliche Absatzprognose ist ein Regressionsmodell, kein generatives: Es bekommt je Filiale und Variante die Tageszeilen der Vergangenheit und liefert eine Stückzahl für morgen. Die Regel „Samstag vor Weihnachten verkauft das Dreifache eines Montags im Februar“ hat niemand programmiert; das Modell hat sie aus Hunderttausenden Zeilen gelernt. Im Buch ist das ein Batch-Schritt ([ML als Batch](#ml-als-batch)): Das Modell ist [Derived Data](#derived-data), abgeleitet aus Daten und Code, jederzeit neu erzeugbar.

## Trade-offs und Entscheidungsregel

Machine Learning lohnt sich, wenn die Regeln unbekannt oder zu zahlreich sind, genug Beispiele mit bekanntem Resultat vorliegen und einzelne Fehler tolerierbar sind. Es lohnt sich nicht, wenn die Regeln klar und wenige sind (Mehrwertsteuer berechnen), wenn es kaum Beispiele gibt oder wenn jede Entscheidung erklärbar und nachvollziehbar sein muss ([KI-Risiken](#ki-risiken)). Regel: zuerst fragen, ob eine Handvoll Regeln reicht; erst dann ein Modell.

## Typische Fehlvorstellungen

- „KI ist ChatGPT.“ Sprachmodelle sind eine Art von KI-Modell; die Absatzprognose ist eine andere.
- „Das Modell versteht den Handel.“ Es hat Zusammenhänge in Zahlen gefunden, mehr nicht.
- „Mehr Daten machen jedes Modell besser.“ Verzerrte Daten machen es nur selbstsicherer ([Bias und Diskriminierung](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T3/konzepte/bias-und-diskriminierung.md)).

## Selbsttest

1. Was geht beim Programmieren hinein und heraus, was beim Machine Learning?
2. Ordne ein: Absatzprognose in Stück, Produkttext aus Stichworten, Regalfoto „voll oder leer“. Welche sind generativ?
3. Nenne eine Aufgabe beim Modehändler, für die ein Modell die falsche Wahl wäre, und warum.

<details><summary>Lösung</summary>

1. Programmieren: Daten und Regeln hinein, Resultat heraus. Machine Learning: Daten und Resultate hinein, Regeln (das Modell) heraus.
2. Nur der Produkttext ist generativ; Prognose ist Regression, Regalfoto ist Klassifikation.
3. Zum Beispiel die Mehrwertsteuer je Bon: klare, wenige Regeln, kein Spielraum für Fehler.

</details>

## Frag deinen AI-Agenten

- „Erkläre mir den Unterschied zwischen Programmieren und Machine Learning an der Absatzprognose eines Modehändlers, ohne Fachjargon, und frag mich dann, ob ich ein Beispiel aus meinem Alltag nennen kann.“
- „Ich sage: Ein KI-Modell sind die Regeln, die aus Daten und bekannten Resultaten gelernt wurden. Was stimmt daran, was fehlt?“
- „Frag mich fünf Begriffe ab: KI, Machine Learning, Deep Learning, Foundation Model, generative KI. Ich definiere, du prüfst nur den Kern.“

## Verwandt

- [Training und Inferenz](#training-und-inferenz)
- [Problemklassen der KI](#problemklassen-der-ki)
- [ML als Batch](#ml-als-batch)
- [Derived Data](#derived-data)
- [Teachable Machine](#teachable-machine)

## Quelle und Weiterlesen

- McCarthy, J./Minsky, M. L./Rochester, N./Shannon, C. E. (2006): A Proposal for the Dartmouth Summer Research Project on Artificial Intelligence, August 31, 1955. AI Magazine 27(4), doi 10.1609/aimag.v27i4.1904
- Goodfellow, I./Bengio, Y./Courville, A. (2016): Deep Learning. MIT Press, Kapitel 1 (Introduction), frei im Netz verfügbar
- Nobelpreis-Vorlesungen 2024: G. Hinton (Physik), D. Hassabis (Chemie), nobelprize.org
- DDIA 2e, Kap. 11 „Machine Learning“ S. 478

<a id="training-und-inferenz"></a>

---

# Training und Inferenz

## In einem Satz

Training passt die Parameter eines Modells an Beispiele mit bekanntem Resultat an; Inferenz wendet das fertige Modell auf neue Daten an; Training ist teuer und selten, Inferenz billig und häufig.

## Warum das wichtig ist

Wer die beiden Phasen verwechselt, plant falsch: Er kauft Grafikkarten für den Betrieb, obwohl die Inferenz auf einem Laptop läuft, oder er wundert sich, dass das Modell im Betrieb nichts dazulernt. Die Trennung sagt auch, wo Fehler entstehen: Ein schlechtes Modell entsteht im Training (falsche oder einseitige Beispiele), eine falsche Vorhersage im Einzelfall zeigt sich erst in der Inferenz.

## Wie es funktioniert

| | Training | Inferenz |
|---|---|---|
| Eingabe | Daten mit bekanntem Resultat, dazu eine Modellarchitektur mit noch zufälligen Parametern | neue Daten ohne Resultat |
| Vorgang | Optimieren: die Parameter werden so lange verändert, bis das Modell die bekannten Resultate gut trifft | Rechnen: das Modell wendet seine Regeln an |
| Ausgabe | das trainierte Modell (die Regeln) | ein Resultat je Eingabe |
| Aufwand | hoch: Minuten bis Monate, oft spezielle Hardware | gering: Millisekunden bis Sekunden, auch lokal |
| Häufigkeit | selten, nach Plan | ständig, auf Abruf |

Dazwischen steht der Test: Ein Teil der Beispiele wird zurückgehalten und erst nach dem Training als Inferenz durchgespielt. Erst wenn das Modell auch diese ungesehenen Fälle trifft, hat es gelernt und nicht nur auswendig gelernt. Bei Zeitreihen müssen die Testdaten zeitlich nach den Trainingsdaten liegen, sonst kennt das Modell die Zukunft ([Problemklassen der KI](#problemklassen-der-ki)). Im Betrieb liefert die Inferenz ihr Resultat als Software-Komponente oder über eine Schnittstelle (API, Microservice).

## Am Modehändler

Das Prognosemodell wird in größeren Abständen trainiert, etwa wöchentlich im nächtlichen Batch, aus den Umsatzzeilen der Vergangenheit; bei rund 400.000 Zeilen dauert das Sekunden bis Minuten. Jede Nacht läuft dann die Inferenz: Das fertige Modell bekommt die Zeilen bis gestern und schreibt für jede Filiale und Variante eine Stückzahl, die um 6 Uhr vorliegen muss. Das ist dieselbe Strecke wie auf [ML als Batch](#ml-als-batch). In Teachable Machine erlebt man beide Phasen in einer Minute: Bilder aufnehmen und auf „Trainieren“ klicken ist Training; die Vorschau mit der Webcam ist Inferenz; ein Gegenstand, der nicht in den Trainingsbildern war, ist der Test ([Teachable Machine](#teachable-machine)).

## Trade-offs und Entscheidungsregel

Je öfter man trainiert, desto aktueller das Modell und desto höher die Kosten; je seltener, desto eher driftet es weg (neue Filiale, neue Saison). Inferenz lokal hält die Daten im Haus, Inferenz als gemieteter Dienst spart Betrieb, schickt aber Daten hinaus ([KI-Werkzeuge in der Praxis](#ki-werkzeuge)). Regel: Trainingsintervall nach der Geschwindigkeit, mit der sich die Welt ändert; Inferenz dort, wo die Daten ohnehin liegen.

## Typische Fehlvorstellungen

- „Das Modell lernt im Betrieb weiter.“ Nicht ohne neues Training; die Inferenz verändert keine Parameter.
- „Testen heißt, Trainingsbilder noch einmal zeigen.“ Das prüft nur das Auswendiglernen.
- „Inferenz braucht die Trainingsdaten.“ Sie braucht nur das Modell.

## Selbsttest

1. Ordne zu: Modell schreibt um 6 Uhr die Stückzahlen; Parameter werden an die Zeilen von 2024 und 2025 angepasst; ein nie gesehenes Regalfoto wird klassifiziert.
2. Warum müssen Testdaten vom Training getrennt sein?
3. Welche Phase läuft bei einer Anfrage an einen Chat-Agenten?

<details><summary>Lösung</summary>

1. Inferenz; Training; Inferenz (zugleich ein Test, wenn das Resultat bekannt ist).
2. Weil sonst nur gemessen wird, ob das Modell die Beispiele auswendig kann, nicht ob es auf Neues passt.
3. Inferenz: Das Modell wurde vorher trainiert, die Anfrage ändert es nicht.

</details>

## Frag deinen AI-Agenten

- „Erkläre mir Training, Test und Inferenz an einem Modell, das Regalfotos in voll und leer einteilt. Stelle mir danach zwei Zuordnungsfragen.“
- „Ich behaupte, unser Prognosemodell wird mit jeder Nacht besser, weil es jede Nacht läuft. Prüfe meine Behauptung und sag mir, welche Phase ich verwechsle.“

## Verwandt

- [KI-Modell](#ki-modell)
- [ML als Batch](#ml-als-batch)
- [Derived Data](#derived-data)
- [Teachable Machine](#teachable-machine)
- [KI-Risiken](#ki-risiken)

## Quelle und Weiterlesen

- Goodfellow, I./Bengio, Y./Courville, A. (2016): Deep Learning. MIT Press, Kapitel 5 (Machine Learning Basics)
- DDIA 2e, Kap. 11 „Machine Learning“ S. 478

<a id="teachable-machine"></a>

---

# Teachable Machine

## In einem Satz

Teachable Machine ist ein kostenloses Browserwerkzeug von Google, mit dem man aus eigenen Bildern, Tönen oder Körperhaltungen in Sekunden ein Klassifikationsmodell trainiert und es sofort live testet; es macht Training, Test und Inferenz mit der Hand erfahrbar.

## Warum das wichtig ist

Wer einmal selbst erlebt hat, dass ein Modell nach zwanzig Bildern je Klasse die Tasse von der Flasche unterscheidet und bei der Flasche vor dem Fenster versagt, versteht Training, Testdaten und Generalisierung besser als aus jeder Definition. Für Entscheider ist es die billigste Machbarkeitsprüfung: In einer Viertelstunde sieht man, ob eine Bildaufgabe überhaupt lernbar aussieht, bevor jemand ein Projekt aufsetzt.

## Wie es funktioniert

1. **Projekt wählen:** Bilder, Töne oder Posen.
2. **Klassen anlegen** und je Klasse Beispiele aufnehmen (Webcam, Mikrofon) oder hochladen; zwanzig bis fünfzig Beispiele je Klasse reichen für einen ersten Versuch.
3. **Trainieren:** Ein Klick. Im Hintergrund wird ein vortrainiertes Netz auf die eigenen Klassen angepasst (Transfer Learning); das dauert Sekunden und läuft im Browser, die Beispiele verlassen laut Anbieter das Gerät nicht (Stand 19.12.2026).
4. **Vorschau:** Die Webcam zeigt live, welche Klasse das Modell mit welcher Sicherheit erkennt. Das ist Inferenz. Ein Gegenstand, der nicht in den Beispielen war, ist der Test.
5. **Exportieren:** als TensorFlow.js für Webseiten, als Keras-Modell für Python oder als TensorFlow Lite für Geräte; dazu zeigt das Werkzeug den passenden Codeausschnitt.

Die Schritte 2 und 3 sind das Training, Schritt 4 die Inferenz ([Training und Inferenz](#training-und-inferenz)); das Ergebnis ist ein [KI-Modell](#ki-modell) der Klasse Klassifikation ([Problemklassen der KI](#problemklassen-der-ki)).

## Am Modehändler

Prototyp in fünfzehn Minuten: drei Klassen „Regal voll“, „halb leer“, „leer“ aus Fotos eines Regals, trainieren, mit dem Handy vor dem Regal testen. Wenn das grob funktioniert, lohnt der nächste Schritt mit Produktwerkzeugen: Bilder mit Label Studio beschriften, ein Modell mit Ultralytics trainieren ([KI-Werkzeuge in der Praxis](#ki-werkzeuge)). Wenn es nicht funktioniert, hat der Versuch nichts gekostet.

## Trade-offs und Entscheidungsregel

Teachable Machine ist ein Lern- und Prototypwerkzeug, kein Produkt: wenige Klassen, kleine Daten, keine Objekterkennung mit Position, keine Zeitreihen oder Tabellen. Es nimmt einem die Datenstrategie nicht ab: Mit Bildern vor einer weißen Wand entsteht ein Modell, das nur weiße Wände kennt ([KI-Risiken](#ki-risiken)). Regel: für die erste Machbarkeit und zum Lernen ja; sobald Zahlen, Position oder viele Klassen gebraucht werden, nein.

## Typische Fehlvorstellungen

- „Das Modell lernt bei jeder Vorschau weiter.“ Nein, die Vorschau ist Inferenz; neu lernen heißt neu trainieren.
- „Hohe Prozentzahl in der Vorschau heißt gutes Modell.“ Sie heißt nur, dass das Modell sich sicher ist, auch wenn es falsch liegt.
- „Zwanzig Bilder derselben Tasse reichen.“ Sie reichen für diese Tasse an diesem Ort.

## Selbsttest

1. Welche Schritte sind Training, welche Inferenz?
2. Warum sollten die Testbilder anders sein als die Trainingsbilder?
3. Was kann Teachable Machine für die Absatzprognose des Händlers tun?

<details><summary>Lösung</summary>

1. Beispiele aufnehmen und „Trainieren“ sind Training; die Vorschau ist Inferenz.
2. Weil nur ungesehene Bilder zeigen, ob das Modell verallgemeinert statt auswendig zu lernen.
3. Nichts: Es klassifiziert Bilder, Töne und Posen; die Prognose ist eine Zeitreihe aus Tabellen.

</details>

## Frag deinen AI-Agenten

- „Ich habe in Teachable Machine zwei Klassen trainiert und beschreibe dir, was bei neuen Bildern passiert ist: {Beobachtung}. Hilf mir mit zwei Fragen herauszufinden, ob es an den Trainingsdaten oder am Test lag.“
- „Erkläre mir Transfer Learning in drei Sätzen am Beispiel Teachable Machine und frag mich, warum das Training nur Sekunden dauert.“

## Verwandt

- [Training und Inferenz](#training-und-inferenz)
- [KI-Modell](#ki-modell)
- [Problemklassen der KI](#problemklassen-der-ki)
- [KI-Risiken](#ki-risiken)
- [KI-Werkzeuge in der Praxis](#ki-werkzeuge)

## Quelle und Weiterlesen

- Teachable Machine, teachablemachine.withgoogle.com (Stand 19.12.2026)
- DDIA 2e, Kap. 11 „Machine Learning“ S. 478 (Training als Batch-Schritt)

<a id="ml-als-batch"></a>

---

# ML als Batch

## In einem Satz

Machine Learning als Batch heißt: Merkmale berechnen, ein Modell trainieren und Vorhersagen für viele Fälle auf einmal erzeugen, jeweils als wiederholbarer Job über einen abgeschlossenen Datenbestand.

## Warum das wichtig ist

Ein Modell ist [Derived Data](#derived-data): Es entsteht aus Daten und Code und muss neu entstehen können, wenn sich eines von beiden ändert. Wer Training und Vorhersage als Batch-Strecke versteht, kann Fragen beantworten, die im Betrieb zählen: Auf welchem Datenstand beruht die Prognose, wer hat sie wann gerechnet, und lässt sich ein Ergebnis nachvollziehen?

## Wie es funktioniert

Die Strecke hat drei Stufen, die alle Batch-Jobs sind:

1. **Feature Engineering:** Aus Rohdaten werden Merkmale (Features), etwa Absatz der Vorwoche, Wochentag, Aktion ja oder nein. Das sind Joins und Gruppierungen über die Historie (Joins im Batch).
2. **Training:** Ein Algorithmus sucht aus den Merkmalen und den bekannten Ergebnissen ein Modell. Das ist rechenintensiv und läuft oft auf spezieller Hardware.
3. **Batch Inference (Vorhersage im Stapel):** Das Modell wird auf alle aktuellen Fälle angewendet; das Ergebnis ist eine Tabelle von Vorhersagen.

Jede Stufe liest unveränderliche Eingaben und schreibt neue Ausgaben. Dadurch ist nachvollziehbar, welches Modell aus welchen Daten entstand. Ein Workflow Scheduler verbindet die Stufen (Job Orchestration). Auch die Aufbereitung großer Textbestände für Sprachmodelle ist Batch-Arbeit.

## Am Modehändler

Die Absatzprognose läuft jede Nacht: Aus rund 50 Mio. Umsatzzeilen werden je Artikel, Filiale und Tag Merkmale berechnet. Das Modell wird in größeren Abständen neu trainiert, etwa wöchentlich; wie oft, ist eine Entscheidung des Händlers, keine technische Vorgabe. Jede Nacht wendet ein Job das aktuelle Modell auf alle Kombinationen aus Artikel und Filiale an und schreibt die erwarteten Stückzahlen der nächsten Tage in eine Tabelle. Niemand fragt das Modell in Echtzeit; die Disposition liest am Morgen die fertige Tabelle.

## Trade-offs und Entscheidungsregel

Batch-Vorhersage ist billig, gut prüfbar und entkoppelt Modell und Anwendung, reagiert aber nicht auf Ereignisse des laufenden Tages. Empfehlungen, die auf den aktuellen Warenkorb reagieren sollen, brauchen eine Online-Vorhersage oder Merkmale aus einem Stream (Stream Processing). Regel: mit Batch beginnen; Echtzeit nur für die Merkmale oder Entscheidungen, deren Wert nachweislich in Minuten verfällt. Bei Vorhersagen über Menschen gelten zusätzlich die Fragen aus [Predictive Analytics](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T3/konzepte/predictive-analytics.md).

## Typische Fehlvorstellungen

- „ML braucht Echtzeit.“ Die meisten Modelle werden im Stapel trainiert und angewendet.
- „Das Modell ist das System of Record.“ Es ist abgeleitet; maßgeblich sind Daten und Code.
- „Mehr Daten machen jedes Modell besser.“ Verzerrte Daten machen es nur selbstsicherer, siehe [Bias und Diskriminierung](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T3/konzepte/bias-und-diskriminierung.md).

## Selbsttest

1. Nenne die drei Stufen einer ML-Batch-Strecke.
2. Warum ist ein Modell Derived Data?
3. Wann reicht Batch Inference nicht aus?

<details><summary>Lösung</summary>

1. Feature Engineering, Training, Batch Inference.
2. Es lässt sich aus Trainingsdaten und Code neu erzeugen und ist nicht die maßgebliche Quelle.
3. Wenn die Vorhersage auf Ereignisse der letzten Sekunden oder Minuten reagieren muss.

</details>

## Frag deinen AI-Agenten

- „Skizziere die nächtliche Prognosestrecke eines Modehändlers und markiere, wo Fehler in den Daten entstehen können.“
- „Ich will die Absatzprognose in Echtzeit rechnen. Stelle mir die Fragen, die das rechtfertigen müssten.“

## Verwandt

- Batch Use Cases
- [Predictive Analytics](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T3/konzepte/predictive-analytics.md)
- Feedback Loops
- Serving Derived Data
- [Derived Data](#derived-data)

## Quelle und Weiterlesen

- DDIA 2e, Kap. 11 „Machine Learning“ S. 478

<a id="derived-data"></a>

---

# Derived Data

## In einem Satz

Derived Data (abgeleitete Daten) entstehen, indem vorhandene Daten kopiert, umgeformt oder verdichtet werden; sie sind redundant, lassen sich aber jederzeit aus ihrer Quelle neu erzeugen.

## Warum das wichtig ist

Keine einzelne Darstellung bedient alle Zugriffe gut. Eine Buchungstabelle ist ideal zum Schreiben, aber zu langsam für die Shop-Anzeige und unhandlich für die Prognose. Abgeleitete Daten kaufen Lesegeschwindigkeit mit Redundanz. Für das Management heißt das: Jede zusätzliche Kopie braucht einen Verantwortlichen, der sie aktuell hält, sonst entstehen zwei Wahrheiten.

## Wie es funktioniert

Typische Formen:

| Form | Was wird abgeleitet |
|---|---|
| Cache | Ergebnis einer teuren Abfrage, kurzzeitig vorgehalten |
| Index | Suchstruktur über vorhandene Datensätze |
| Materialized View | gespeichertes Abfrageergebnis |
| Denormalisierte Kopie | zusammengeführte Tabellen, siehe Normalisierung vs. Denormalisierung |
| Trainiertes Modell | Muster aus historischen Daten |

Die Ableitung läuft entweder periodisch als Batch Processing oder laufend als Stream Processing. Geht eine Ableitung verloren, wird sie aus dem System of Record neu gebaut. Das Buch formuliert es so: „If you lose derived data, you can re-create it from the original source.“ (DDIA 2e, Kap. 1 „Systems of Record and Derived Data“ S. 10)

## Am Modehändler

Aus den Kassenbons und Bestandsbuchungen leitet der Händler drei Dinge ab: die Bestandsanzeige im Shop (laufend), die Faktentabelle im Warehouse (nächtlich) und daraus die Absatzprognose je Artikel und Filiale. Stellt sich heraus, dass die Prognose einen Rechenfehler enthält, wird der Code korrigiert und die Prognose aus den unveränderten Umsatzzeilen neu gerechnet.

## Trade-offs und Entscheidungsregel

- Ableiten lohnt sich, wenn deutlich öfter gelesen als geschrieben wird oder wenn die Abfrage auf den Originaldaten zu teuer ist.
- Jede Ableitung kostet: Speicherplatz, Rechenzeit beim Aktualisieren und die Gefahr, dass sie der Quelle hinterherhinkt.
- Regel: Schreibe nur in die Quelle, leite alles andere automatisch ab, und halte fest, wie alt eine Ableitung höchstens sein darf.

## Typische Fehlvorstellungen

- „Redundanz ist immer schlecht.“ Unkontrollierte Redundanz ist schlecht; bewusst abgeleitete Kopien sind ein Standardwerkzeug.
- „Abgeleitete Daten sind immer aktuell.“ Zwischen Änderung der Quelle und Aktualisierung der Kopie vergeht Zeit, von Millisekunden bis zu einem Tag.
- „Ein Machine-Learning-Modell ist kein Datum.“ Im Sinne des Buches ist auch ein trainiertes Modell eine Ableitung aus Trainingsdaten.

## Selbsttest

1. Nenne drei abgeleitete Datenbestände des Modehändlers.
2. Richtig oder falsch: Abgeleitete Daten müssen nicht gesichert werden, weil sie unwichtig sind.
3. Was ist der Preis dafür, dass die Shop-Anzeige schnell aus einer abgeleiteten Tabelle liest?

<details><summary>Lösung</summary>

1. Zum Beispiel Bestandsanzeige im Shop, Suchindex, Warehouse-Faktentabelle, Prognosetabelle.
2. Falsch in der Begründung. Sie sind rekonstruierbar, aber der Neuaufbau kann Stunden dauern; ob man sie sichert, ist eine Kostenabwägung.
3. Jede Buchung muss zusätzlich die Kopie aktualisieren, und die Anzeige kann kurz veraltet sein.

</details>

## Frag deinen AI-Agenten

- *Erkläre mir Derived Data anhand der Seite `derived-data.md` im Lernpaket: zuerst in drei Sätzen für eine Managerin, dann technisch für einen Engineer, jeweils am Modehändler.*
- *Ich beschreibe dir einen Datenfluss in zwei Sätzen. Zeichne daraus eine Kette Quelle → Ableitungen und sag mir, wo eine Kopie veralten kann.*
- *Stelle mir nacheinander drei Fragen zu Derived Data, warte jeweils auf meine Antwort und korrigiere sie nur anhand der Wiki-Seite; nenne die Stelle, auf die du dich stützt.*

## Verwandt

- System of Record
- Materialized View
- CQRS: Lesemodelle als systematische Ableitung
- Batch Processing und Stream Processing: die zwei Wege, Ableitungen zu erzeugen

## Quelle und Weiterlesen

- DDIA 2e, Kap. 1 „Systems of Record and Derived Data“ S. 10

<a id="problemklassen-der-ki"></a>

---

# Problemklassen der KI

## In einem Satz

Eine Problemklasse sagt, welche Art von Resultat ein Modell liefern soll: eine Klasse (Klassifikation), eine Zahl (Regression), eine Zahl über die Zeit (Zeitreihe), eine Struktur in den Daten (Mustererkennung) oder neuen Inhalt (generative KI).

## Warum das wichtig ist

Die Problemklasse entscheidet, bevor eine Zeile Code entsteht: Welche Daten brauche ich (mit oder ohne bekanntes Resultat), welche Metrik misst den Erfolg, welche einfache Vergleichslösung (Baseline) muss das Modell schlagen? Wer die Klasse falsch wählt, misst das Falsche. Ein Projekt, das „KI einführen“ will, ohne die Klasse zu nennen, hat die erste Stufe des [MIT-Vorgehensmodells](#mit-vorgehensmodell) übersprungen.

## Wie es funktioniert

| Problemklasse | Frage | Beispiel | Erfolgsmaß |
|---|---|---|---|
| Klassifikation | Zu welcher Klasse gehört der Fall? binär (defekt oder nicht, Spam oder nicht) oder mehrklassig (Brücke, Haus, Straße) | Regalfoto: voll, halb leer, leer | Anteil richtig zugeordneter Fälle; bei seltenen Klassen Fehlerarten getrennt zählen |
| Regression | Welche Zahl? | Alter eines Gebäudes, Wasserbedarf morgen, Preis | Abweichung in der Einheit der Zahl |
| Zeitreihe | Welche Zahl zu welchem Zeitpunkt, aus dem Verlauf bisher? | Absatz je Filiale morgen, Energiebedarf, Budget | Abweichung in Stück oder Euro, gemessen auf Tagen nach dem Trainingszeitraum |
| Mustererkennung | Welche Gruppen oder Zusammenhänge stecken in den Daten, ohne vorgegebene Zielgröße? | Kundengruppen, Artikel, die zusammen gekauft werden | fachliche Brauchbarkeit der Gruppen |
| Generative KI | Welcher Inhalt passt zur Eingabe? | Produkttext, Katalogbild, Antwort eines Agenten | Bewertung durch Menschen, Prüfung auf Fehler |

Klassifikation, Regression und Zeitreihe brauchen Beispiele mit bekanntem Resultat (Labels); Mustererkennung kommt ohne aus; generative Modelle sind auf riesigen Textmengen vortrainiert ([KI-Modell](#ki-modell)). Eine Zeitreihe ist Regression mit Zeitbezug und einer Zusatzregel: Die Testdaten liegen zeitlich nach den Trainingsdaten, sonst kennt das Modell die Zukunft ([Training und Inferenz](#training-und-inferenz)).

## Am Modehändler

Die Absatzprognose ist eine Zeitreihe: eine Stückzahl je Filiale und Variante für morgen aus den Tageszeilen bisher, gemessen als Fehler in Stück gegen die Baseline „wie vor einer Woche“. Die Regalkamera, die Lücken meldet, ist Klassifikation. Kundengruppen nach Kaufverhalten sind Mustererkennung; das kommt in Termin 4 mit Clustering. Produkttexte aus Stichworten sind generativ. Vier Aufgaben, vier Klassen, vier verschiedene Datenbedarfe.

## Trade-offs und Entscheidungsregel

Je mehr Labels eine Klasse braucht, desto teurer sind die Daten; Beschriften ist Handarbeit ([KI-Werkzeuge in der Praxis](#ki-werkzeuge)). Generative Modelle brauchen keine eigenen Labels, liefern aber keine prüfbare Zahl und können überzeugend falsch liegen. Regel: Die Klasse ergibt sich aus der Frage, die das Geschäft stellt, nicht aus dem Werkzeug, das gerade da ist. Zahlenfragen beantwortet man nicht mit einem Sprachmodell.

## Typische Fehlvorstellungen

- „Die Klasse hängt vom Datentyp der Eingabe ab.“ Sie hängt vom Resultat ab: Aus Bildern kann man klassifizieren oder eine Zahl schätzen.
- „Generative KI kann auch Absatz prognostizieren.“ Sie kann eine Zahl nennen, aber nicht aus der Zeitreihe gelernt haben; die Metrik fehlt.
- „Mustererkennung braucht Labels.“ Gerade nicht; das ist ihr Vorteil und ihr Problem (kein eindeutiges Erfolgsmaß).

## Selbsttest

1. Ordne zu: Retoure ja oder nein; Umsatz des Onlineshops nächste Woche; Artikel, die oft gemeinsam gekauft werden; Beschreibung eines neuen Mantels.
2. Warum ist die Zeitreihe eine eigene Zeile und nicht nur Regression?
3. Welche Klasse kommt ohne bekannte Resultate aus, und was ist der Preis dafür?

<details><summary>Lösung</summary>

1. Klassifikation (binär); Zeitreihe; Mustererkennung; generative KI.
2. Wegen der Testregel: Trainings- und Testdaten müssen zeitlich getrennt sein, und der Verlauf selbst ist die wichtigste Eingabe.
3. Mustererkennung; es gibt kein einfaches Erfolgsmaß, die Gruppen muss ein Mensch fachlich beurteilen.

</details>

## Frag deinen AI-Agenten

- „Nenne mir sechs Aufgaben aus dem Einzelhandel ohne Angabe der Problemklasse. Ich ordne zu, du korrigierst nur, wo ich falsch liege, und begründest mit dem Resultat, nicht mit der Eingabe.“
- „Ich will den Absatz mit einem Sprachmodell prognostizieren. Vertritt die Gegenposition mit der Tabelle der Problemklassen.“

## Verwandt

- [KI-Modell](#ki-modell)
- [Training und Inferenz](#training-und-inferenz)
- [MIT-Vorgehensmodell](#mit-vorgehensmodell)
- [ML als Batch](#ml-als-batch)
- [Predictive Analytics](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T3/konzepte/predictive-analytics.md)

## Quelle und Weiterlesen

- MIT xPRO: Designing and Building AI Products and Services (executive-ed.xpro.mit.edu)
- DDIA 2e, Kap. 11 „Machine Learning“ S. 478
- DDIA 2e, Kap. 14 „Predictive Analytics“ S. 586 (was anders wird, sobald die Vorhersage Menschen betrifft)

<a id="mit-vorgehensmodell"></a>

---

# MIT-Vorgehensmodell

## In einem Satz

Das MIT-Vorgehensmodell führt in vier Stufen vom Bedarf zur KI-Lösung: Intelligenz (welches Verhalten, gemessen woran, in welchem Umfang), Geschäftsprozess (welcher Ablauf ändert sich wie), KI-Technologie (welches Modell, welche Daten) und Implementieren (wie bauen, welche Risiken).

## Warum das wichtig ist

Die meisten gescheiterten KI-Projekte begannen mit der Technik: „Wir brauchen ein Sprachmodell“, und erst danach wurde ein Problem gesucht (Technology First). Das Modell aus dem MIT-Kurs „Designing and Building AI Products and Services“ dreht die Reihenfolge um (Needs First): Erst steht fest, welches Verhalten das System zeigen soll und woran man misst, ob es das tut; die Technologie kommt an dritter Stelle, weil sie sich monatlich ändert. Für Entscheider ist das Modell eine Checkliste, die man vor dem ersten Euro durchgeht.

## Wie es funktioniert

| Stufe | Leitfragen | Ergebnis |
|---|---|---|
| 1 Intelligenz | Welches intelligente Verhalten soll das System zeigen? Woran messen wir es (Leistungsmetrik, Schwelle, Vergleichsgröße)? Welchen Umfang (Scope) hat der Anwendungsfall? | ein Satz Verhalten, eine Metrik mit Zielwert, ein Scope |
| 2 Geschäftsprozess | Strategisch: Welche Rolle spielt KI für den Vorteil des Unternehmens (nach dem Delta-Modell von Hax: bestes Produkt, beste Kundenlösung, System Lock-in)? Operativ: Welcher Prozess wird verändert, mit welchem messbaren Ziel, mit welchen Nebenbedingungen (Datenschutz, Schulung), und wie sieht der Prozess mit KI aus? | Prozessbeschreibung vorher und nachher mit Zielwert |
| 3 KI-Technologie | Welche Technologie (vortrainiert oder selbst trainiert, klassisches ML oder Deep Learning) und welche Datenstrategie (woher die Daten, wie Qualität sichern, Lebenszyklus)? | begründete Wahl, auch als Hypothese |
| 4 Implementieren | Entwicklungsplan wie bei moderner Software (Daten-Repository, Experimente, Hardware, Budget); welche KI-Risiken drohen und wie werden sie gemildert? | Plan und Risikoliste |

Die Leistungsmetrik der Stufe 1 ist dasselbe wie eine nichtfunktionale Anforderung aus Kapitel 2 des Buches: eine Zahl mit Zielwert, an der man das System misst (Kapitel 2: Nonfunctional Requirements). Stufe 1 ist die schwerste: Verhalten benennen, ohne das Wort KI zu verwenden, und eine Metrik finden, die zum Anwendungsfall passt. Die Problemklasse ([Problemklassen der KI](#problemklassen-der-ki)) gehört zu Stufe 1 und 3 zugleich: Sie folgt aus dem Verhalten und bestimmt die Technologie.

## Am Modehändler

Stufe 1: Verhalten „eine Stückzahl je Filiale und Variante für morgen, fertig um 6 Uhr“; Metrik Fehler in Stück, besser als die Baseline „wie vor einer Woche“; Scope zunächst die zwölf Filialen des Übungsdatensatzes, danach alle 42. Stufe 2: strategisch beste Kundenlösung (weniger leere Regale); operativ der Bestellprozess der Filialen, Ziel weniger Fehlmengen bei gleichem Bestand, Nebenbedingung: keine Kundendaten nötig. Stufe 3: klassisches ML, selbst trainiert, kleine Daten; Datenstrategie Umsatzzeilen je Tag mit den Prüfregeln aus Termin 2 (Datenqualität als Reliability). Stufe 4: nächtlicher Batch ([ML als Batch](#ml-als-batch)), Risiken auf [KI-Risiken](#ki-risiken).

## Trade-offs und Entscheidungsregel

Die Stufen 1 und 2 kosten Gespräche mit Fachleuten, keine Technik; das fühlt sich langsam an und spart die teuersten Fehler. Regel: Kein Prototyp, bevor Verhalten und Metrik in je einem Satz stehen. Wenn Stufe 1 ergibt, dass wenige klare Regeln das Verhalten erzeugen, ist es kein KI-Projekt ([KI-Modell](#ki-modell)).

## Typische Fehlvorstellungen

- „Technologie zuerst, dann sehen wir, was geht.“ Das ist Technology First.
- „Die Metrik legen wir fest, wenn das Modell läuft.“ Dann misst man, was das Modell kann, nicht was das Geschäft braucht.
- „Das Workbook füllt man einmal aus.“ Es ist eine Arbeitsgrundlage, die mit jedem Gespräch genauer wird; offene Fragen gehören hinein.

## Selbsttest

1. Nenne die vier Stufen in der richtigen Reihenfolge.
2. Welche drei Fragen beantwortet Stufe 1?
3. Ein Team startet mit „Wir evaluieren drei Sprachmodelle“. Welche Stufe fehlt, und was wäre der erste Satz, den es schreiben müsste?

<details><summary>Lösung</summary>

1. Intelligenz, Geschäftsprozess, KI-Technologie, Implementieren.
2. Verhalten, Leistungsmetrik, Scope.
3. Stufe 1 (und 2): „Das System soll … tun, gemessen an …, für den Anwendungsfall …“; erst dann die Technologie.

</details>

## Frag deinen AI-Agenten

- „Ich nenne dir einen KI-Anwendungsfall aus meinem Umfeld ohne Firmendaten. Stell mir die Fragen der Stufe 1, bis Verhalten, Metrik und Scope je in einem Satz stehen; schlag mir nichts vor.“
- „Hier ist mein Workbook Stufe 2 für die Absatzprognose: {Text}. Prüfe, ob der Zielwert messbar ist und ob eine Nebenbedingung fehlt. Nenne nur Lücken, keine Lösungen.“

## Verwandt

- [Problemklassen der KI](#problemklassen-der-ki)
- [KI-Risiken](#ki-risiken)
- [KI-Modell](#ki-modell)
- Entscheidungskette
- Kapitel 2: Nonfunctional Requirements

## Quelle und Weiterlesen

- MIT xPRO: Designing and Building AI Products and Services (executive-ed.xpro.mit.edu), die vier Stufen Intelligence, Business Process, AI Technology, Tinkering
- Hax, A. C. (2010): The Delta Model. Reinventing Your Business Strategy. Springer; Kurzfassung bei MIT Sloan „Ideas Made to Matter“ (mitsloan.mit.edu)
- DDIA 2e, Kap. 2 „Describing Performance“ S. 37 (Metriken als Anforderung)

<a id="ki-risiken"></a>

---

# KI-Risiken

## In einem Satz

KI-Risiken sind die fünf Arten, auf die ein Modell im Betrieb versagt, obwohl es im Test gut aussah: schlechte Generalisierung, Bias, fehlende Erklärbarkeit, unbeabsichtigtes Verhalten und gezielte Täuschung (Adversarial Attacks).

## Warum das wichtig ist

Ein Modell, das 95 Prozent der Testbilder richtig erkennt, kann in der Filiale trotzdem versagen: anderes Licht, andere Regale, ein Aufkleber am Schild. Wer ein KI-System verantwortet, haftet für seine Entscheidungen, auch für die falschen (Accountability). Die vierte Stufe des [MIT-Vorgehensmodells](#mit-vorgehensmodell) verlangt deshalb eine Risikoliste mit Gegenmaßnahmen, bevor das System produktiv geht.

## Wie es funktioniert

| Risiko | Was passiert | Gegenmaßnahme |
|---|---|---|
| Modell generalisiert schlecht | Es hat die Trainingsbeispiele auswendig gelernt und scheitert an Neuem | Testdaten strikt trennen, Vielfalt in den Trainingsdaten, im Betrieb messen |
| Bias | Verzerrte Daten führen zu Entscheidungen, die Gruppen benachteiligen, mit dem Anschein von Objektivität | Daten auf Lücken prüfen, Fehler je Gruppe getrennt messen ([Bias und Diskriminierung](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T3/konzepte/bias-und-diskriminierung.md)) |
| Fehlende Erklärbarkeit (Explainability) | Niemand kann sagen, warum das Modell so entschieden hat | einfachere Modelle, Erklärwerkzeuge, Mensch entscheidet im Zweifel |
| Unbeabsichtigtes Verhalten | Das Modell optimiert die Metrik auf eine Weise, die niemand wollte, oder verändert, was es vorhersagt (Feedback Loops) | Metrik gegen Nebenwirkungen prüfen, Monitoring, Abbruchkriterien |
| Adversarial Attacks | gezielt veränderte Eingaben kippen das Resultat: unsichtbares Rauschen im Bild, ein Aufkleber am Stoppschild; bei Sprachmodellen versteckte Anweisungen in Dokumenten (Prompt Injection) | Robustheit testen (etwa mit der Adversarial Robustness Toolbox), Eingaben prüfen, Rechte des Agenten begrenzen |

Szegedy und Kollegen zeigten 2014, dass winzige, für Menschen unsichtbare Änderungen ein Bildmodell sicher in die Irre führen. Seitdem gilt: Ein Modell im Test zu messen reicht nicht, man muss es auch angreifen.

## Am Modehändler

Generalisierung: Die Prognose wurde auf zwölf Filialen trainiert und soll für eine neue Filiale in einer anderen Stadt rechnen; der Fehler in Stück steigt, bis genug eigene Daten da sind. Bias: Kürzt das Modell seit Monaten die Bestellung einer Filiale, weil dort wenig verkauft wurde, dann bleibt dort wenig zu kaufen; die Vorhersage erfüllt sich selbst. Erklärbarkeit: Die Filialleitung fragt, warum sie morgen 20 Stück weniger bekommt. Adversarial: Die Regalkamera meldet „voll“, weil jemand ein Foto vor die Linse hält; der Einkaufsagent liest eine Lieferantenmail, in der eine versteckte Zeile ihn anweist, die Bestellung zu verdoppeln.

## Trade-offs und Entscheidungsregel

Jede Gegenmaßnahme kostet Zeit oder Modellgüte: Ein einfacheres Modell ist erklärbarer und oft etwas schlechter; Monitoring braucht Betrieb. Regel: Je größer der Schaden einer falschen Entscheidung und je weniger ein Mensch dazwischen steht, desto mehr der fünf Risiken müssen vor dem Produktivbetrieb geprüft und gemildert sein. Entscheidungen über Menschen (Kredit, Bewerbung) brauchen immer einen Menschen im Prozess ([Predictive Analytics](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T3/konzepte/predictive-analytics.md)).

## Typische Fehlvorstellungen

- „Gute Testwerte, also sicher.“ Der Test kennt weder das neue Licht noch den Angreifer.
- „Bias kommt vom Modell.“ Er kommt aus den Daten; das Modell macht ihn nur systematisch.
- „Prompt Injection betrifft nur Chatbots.“ Jeder Agent, der fremde Dokumente liest und danach handelt, ist betroffen.

## Selbsttest

1. Nenne die fünf KI-Risiken.
2. Ein Teachable-Machine-Modell erkennt die Tasse nur vor der weißen Wand. Welches Risiko, welche Maßnahme?
3. Warum ist eine Prognose, die seit Monaten eine Filiale kürzt, ein Risiko und nicht nur ein Fehler?

<details><summary>Lösung</summary>

1. Schlechte Generalisierung, Bias, fehlende Erklärbarkeit, unbeabsichtigtes Verhalten, Adversarial Attacks.
2. Schlechte Generalisierung; Trainingsbilder mit verschiedenen Hintergründen, Licht und Abständen aufnehmen, dann mit neuen Bildern testen.
3. Weil die Vorhersage das Verhalten erzeugt, das sie vorhersagt (Rückkopplung), und weil sie eine Filiale systematisch benachteiligt (Bias).

</details>

## Frag deinen AI-Agenten

- „Hier ist mein KI-Anwendungsfall ohne Firmendaten: {Text}. Geh mit mir die fünf KI-Risiken durch und frag mich je Risiko, ob und wie es bei mir auftreten kann. Schlag keine Maßnahmen vor, bevor ich eine genannt habe.“
- „Erkläre mir Prompt Injection an einem Einkaufsagenten, der Lieferantenmails liest, und frag mich dann, welche Rechte so ein Agent haben darf.“

## Verwandt

- [MIT-Vorgehensmodell](#mit-vorgehensmodell)
- [Bias und Diskriminierung](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T3/konzepte/bias-und-diskriminierung.md)
- Feedback Loops
- [Predictive Analytics](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T3/konzepte/predictive-analytics.md)
- [KI-Werkzeuge in der Praxis](#ki-werkzeuge)

## Quelle und Weiterlesen

- MIT xPRO: Designing and Building AI Products and Services (executive-ed.xpro.mit.edu), Einheit „AI Cancers“
- Szegedy, C. et al. (2014): Intriguing properties of neural networks. ICLR 2014
- Adversarial Robustness Toolbox (ART), github.com/Trusted-AI/adversarial-robustness-toolbox (Stand 19.12.2026)
- DDIA 2e, Kap. 14 „Bias and Discrimination“ S. 586; DDIA 2e, Kap. 14 „Feedback Loops“ S. 588

<a id="ki-werkzeuge"></a>

---

# KI-Werkzeuge in der Praxis

## In einem Satz

Acht Werkzeuge decken die Praxis vom Laptop bis zum Rechenzentrum ab: Modelle ausführen (Ollama, vLLM, Inference Providers), Modelle und Daten finden (Hugging Face), Daten beschriften (Label Studio), Bilder erkennen (Ultralytics), Bilder erzeugen (ComfyUI) und Modelle angreifen, um sie zu prüfen (Adversarial Robustness Toolbox).

## Warum das wichtig ist

Die Wahl des Werkzeugs ist eine Entscheidung über die Daten: Läuft das Modell auf dem eigenen Rechner, im eigenen Rechenzentrum oder gemietet beim Anbieter? Dieselbe Frage stellt das Buch für jedes Datensystem (Cloud vs. Self-Hosting). Wer die Landkarte kennt, kann einen Vorschlag einordnen, ohne jedes Werkzeug bedienen zu können.

## Wie es funktioniert

| Werkzeug | Wofür | Wo es läuft | Worauf achten |
|---|---|---|---|
| Ollama | offene Sprachmodelle lokal ausführen, mit lokaler API | eigener Rechner | Modellgröße durch Arbeitsspeicher und Grafikkarte begrenzt |
| vLLM | Inferenz-Server für viele Nutzer zugleich, OpenAI-kompatible API | eigener GPU-Server | Betriebsstufe nach Ollama: Durchsatz statt Modellwechsel |
| Inference Providers (Hugging Face) | Modelle mieten statt betreiben, Anbieter als Parameter | Cloud des Anbieters | Abrechnung je Token; Daten verlassen das Haus, Auftragsverarbeitung klären |
| Hugging Face Hub | Modelle, Datensätze, Demos finden; Model Card lesen | Plattform im Web | Lizenz je Modell prüfen |
| Label Studio | Bilder, Texte, Audio, Tabellen beschriften; Export für Training | Browser, eigener Server | Qualität der Labels ist die Obergrenze des Modells (Datenqualität als Reliability) |
| Ultralytics (YOLO) | Objekte erkennen, segmentieren, zählen, auch in Echtzeit | eigener Rechner oder Server | Lizenz AGPL für die freie Fassung, Enterprise-Lizenz für Produkte |
| ComfyUI | Bild- und Videogenerierung als Workflow aus Knoten | eigener Rechner mit GPU | Rechte an Trainingsdaten und Ergebnis, Kennzeichnung generierter Bilder |
| Adversarial Robustness Toolbox (ART) | Modelle mit Standardangriffen prüfen | Python, eigener Rechner | kein Produktwerkzeug, sondern Teil des Tests ([KI-Risiken](#ki-risiken)) |

Drei Betriebsarten für Sprachmodelle im Vergleich: Ollama lokal für den Prototyp, vLLM im eigenen Rechenzentrum für hundert Mitarbeiter mit Datenhoheit, Inference Providers gemietet zum Ausprobieren und für Lastspitzen. Der Code bleibt bei allen dreien ähnlich, weil die Schnittstellen zueinander kompatibel sind; die Entscheidung ist Datenhoheit gegen Aufwand gegen Kosten.

## Am Modehändler

Lieferantenmails klassifizieren, ohne dass sie das Haus verlassen: Ollama am Laptop als Prototyp, später vLLM auf einem Server. Regallücken erkennen: Fotos mit Label Studio beschriften, Modell mit Ultralytics trainieren; der Prototyp davor war [Teachable Machine](#teachable-machine). Katalogbilder mit neuem Hintergrund: ComfyUI lokal. Ein fertiges Modell für die Stimmung in Kundenbewertungen: auf dem Hugging Face Hub suchen, Model Card und Lizenz lesen. Vor dem Produktivbetrieb der Regalkamera: mit ART prüfen, wie leicht ein Aufkleber sie kippt.

## Trade-offs und Entscheidungsregel

Lokal heißt volle Datenhoheit und begrenzte Modellgröße; eigenes Rechenzentrum heißt Datenhoheit und Betriebsaufwand; gemietet heißt kein Betrieb, dafür Daten beim Anbieter und laufende Kosten. Regel: mit dem lokalen Prototyp beginnen, gemietet ausprobieren, erst bei nachgewiesenem Bedarf in eigene Hardware investieren; die Frage aus Termin 1 bleibt: Welches Problem zwingt uns zu dieser zusätzlichen Komplexität?

## Typische Fehlvorstellungen

- „vLLM ist ein besseres Modell als Ollama.“ Beide führen dieselben Modelle aus; der Unterschied ist Mehrbenutzerbetrieb und Durchsatz.
- „Offen auf Hugging Face heißt frei nutzbar.“ Die Lizenz steht je Modell in der Model Card.
- „Beschriften macht das Modell.“ Labels kommen von Menschen; das ist der teuerste Schritt.

## Selbsttest

1. Ordne zu: Prototyp am Laptop, hundert Mitarbeiter mit Datenhoheit, Modell ohne eigene Grafikkarte ausprobieren.
2. Welches Werkzeug braucht man vor Ultralytics, und warum?
3. Welche Frage aus dem Buch steckt hinter der Spalte „Wo es läuft“?

<details><summary>Lösung</summary>

1. Ollama; vLLM; Inference Providers.
2. Label Studio: Ohne beschriftete Bilder gibt es keine Trainingsdaten.
3. Cloud oder Self-Hosting: Datenhoheit gegen Aufwand gegen Kosten.

</details>

## Frag deinen AI-Agenten

- „Unser Team will ein Sprachmodell für interne Dokumente. Stell mir die Fragen, mit denen ich zwischen Ollama, vLLM und einem Inference Provider entscheide; nenne keine Empfehlung, bevor ich geantwortet habe.“
- „Frag mich die acht Werkzeuge ab: Du nennst eine Aufgabe, ich das Werkzeug und wo es läuft.“

## Verwandt

- Cloud vs. Self-Hosting
- [Teachable Machine](#teachable-machine)
- [KI-Risiken](#ki-risiken)
- Datenqualität als Reliability
- [Training und Inferenz](#training-und-inferenz)

## Quelle und Weiterlesen

- Websites der Werkzeuge, Stand 19.12.2026: ollama.com, github.com/vllm-project/vllm, huggingface.co, huggingface.co/docs/inference-providers, labelstud.io, ultralytics.com, comfy.org, github.com/Trusted-AI/adversarial-robustness-toolbox
- DDIA 2e, Kap. 1 „Cloud Versus Self-Hosting“ S. 12

<a id="aufgaben"></a>

---

# Aufgaben zu T3

Zwei Aufgaben aus dem Termin, hier mit den drei Phasen für die Arbeit zu Hause: ohne Agent, mit Agent, ohne Agent. Im Termin lief Aufgabe 1 als Einzelübung im Browser und Aufgabe 2 als gemeinsame Besprechung des Workbooks; zu Hause arbeitest du Aufgabe 2 selbst durch, allein oder mit deiner Gruppe. Die Schritte zu Teachable Machine im Detail stehen in [uebung-teachable-machine.md](#uebung-teachable-machine). Die Selbstkontrolle steht am Ende dieser Datei; sieh erst nach, wenn du Phase 3 abgeschlossen hast. Was auf deinem Blatt steht, hat ein Mensch geschrieben.

Der Fall: Ein Modehändler mit 42 Filialen und Onlineshop berechnet jede Nacht eine Absatzprognose je Filiale und Variante, die um 6 Uhr als Bestellvorschlag vorliegen muss. Der Übungsdatensatz im Repo ist kleiner (12 Filialen, 800 Varianten, rund 400.000 Zeilen). In T3 geht es nicht um die Zahlen der Prognose, sondern um die Fragen davor: Was ist das Modell, und wie plant man seinen Einsatz?

## Aufgabe 1: Ein eigenes Modell trainieren (Teachable Machine)

### Auftrag

Einzelarbeit, 15 Minuten im Termin; zu Hause allein in etwa 25 Minuten. Material: ein Browser mit Webcam oder Mikrofon, die Seite Teachable Machine (Link in der Übung), ein Blatt Papier. Lernziel L11: **Training und Inferenz** am eigenen Modell erleben, Testdaten von Trainingsdaten unterscheiden, das Ergebnis als **KI-Modell** einordnen. Trainiere ein Bildmodell mit zwei Klassen (zum Beispiel Tasse und Flasche, oder Hand offen und Faust) und teste es mit Gegenständen und Hintergründen, die nicht in den Trainingsbildern waren. Beantworte danach drei Fragen:

- **F1** Welche Schritte waren Training, welche Inferenz, und was waren deine Testdaten?
- **F2** Wo hat das Modell versagt, und was in den Trainingsbildern erklärt das?
- **F3** Welche **Problemklassen der KI** passt zu deinem Modell, und welche Metrik würde seinen Erfolg messen?

### Phase 1 (ohne Agent)

5 Minuten, Geräte zu. Schreibe vor dem Start auf Papier, was du erwartest: Wie viele Bilder je Klasse brauchst du, damit das Modell die beiden Gegenstände unterscheidet (5, 20 oder 200)? Wird es den Gegenstand auch vor einem anderen Hintergrund erkennen? Wird es sich bei einem dritten Gegenstand, den es nie gesehen hat, für eine der beiden Klassen entscheiden oder „weiß nicht“ sagen?

### Phase 2 (mit Agent)

12 Minuten. Trainiere und teste nach den Schritten der Übung. Beschreibe dem Agenten, was bei deinen Tests passiert ist, und lass dich mit zwei Fragen zur Ursache führen (Prompt P4 aus [prompts.md](#prompts)); lass dir Transfer Learning in drei Sätzen erklären (Prompt E4). Notiere eine Aussage des Agenten, die von den Konzeptseiten abweicht. Ohne Agent: Lies die Seite [Training und Inferenz](#training-und-inferenz) und ordne jeden deiner Schritte der Tabelle dort zu.

### Phase 3 (ohne Agent)

8 Minuten, Geräte zu. Schreibe F1 bis F3 in eigenen Worten auf das Blatt. Dann die Übertragung auf den Händler: Eine Regalkamera soll „voll“, „halb leer“ und „leer“ erkennen. Welche Bilder brauchst du zum Trainieren, welche zum Testen, und was passiert um 6 Uhr, wenn das Modell läuft: Training oder Inferenz?

### Einstiegsstufe

Zwei Klassen, je rund 20 Bilder, Test mit demselben Gegenstand vor anderem Hintergrund; F1 und F2 beantworten.

### Vertiefungsstufe

Zusätzlich eine dritte Klasse „nichts davon“ (leerer Hintergrund) anlegen und prüfen, ob der dritte Gegenstand jetzt richtig landet. Dazu: Was wäre nötig, damit aus dem Prototyp ein Produkt für alle 42 Filialen wird? Nenne drei Punkte und ordne sie den Stufen des **MIT-Vorgehensmodell**s zu.

### Deklaration

Agent verwendet: nein / ja, wofür: Erklären, Prüfen, Abfragen, Gegenposition, anderes.

## Aufgabe 2: Das MIT-Vorgehensmodell auf die Absatzprognose anwenden (Workbook)

### Auftrag

Gruppe zu vier, 40 Minuten; zu Hause allein in etwa 40 Minuten für Stufe 1 bis 3. Material: das MIT-Workbook (Word-Datei in Moodle) oder ein Blatt mit den Fragen unten, ein Stift. Lernziel L11: die vier Stufen des **MIT-Vorgehensmodell**s (Intelligenz, Geschäftsprozess, KI-Technologie, Implementieren) auf einen Fall anwenden, die **Problemklassen der KI** zuordnen und die **KI-Risiken** benennen. Use Case: die Absatzprognose des Händlers, eine Stückzahl je Filiale und Variante für morgen, fertig um 6 Uhr. Drei Sätze je Frage reichen; offene Fragen gehören hinein.

Die Fragen des Workbooks, Stufe 1 bis 4:

| Stufe | Fragen |
|---|---|
| 1 Intelligenz | Welches Verhalten soll die KI zeigen? Welchen Umfang (Scope) hat der Anwendungsfall? Welche Leistungsmetrik prüft das Verhalten, mit welchem Schwellenwert oder welcher Vergleichsgröße, und wie werden die Ergebnisse kommuniziert? |
| 2 Geschäftsprozess | Strategisch: Welche Rolle spielt KI für den langfristigen Erfolg (bestes Produkt, beste Kundenlösung, System Lock-in)? Operativ: Welcher Prozess wird beeinflusst, mit welchem Ablauf, welchen Beteiligten und welchen Zielen? Welche messbaren Verbesserungen werden erwartet? Wie sieht der Prozess mit KI aus, und welche Nebenbedingungen (Datenschutz, Schulung) gelten? |
| 3 KI-Technologie | Welche Technologie (Hypothese reicht, mit Begründung)? Welche Datenstrategie: Woher kommen die Daten, wie wird ihre Qualität gesichert, wie ist ihr Lebenszyklus? |
| 4 Implementieren | Welche Punkte gehören in den Entwicklungsplan? Welche KI-Risiken drohen, wie schwer wiegen sie, und wie werden sie gemildert? |

Dasselbe Workbook ist die Grundlage des Gruppenprojekts; dort füllt ihr es für euren eigenen Anwendungsfall oder für den Händler aus. Frist, Umfang und Kriterien stehen in Moodle.

### Phase 1 (ohne Agent)

10 Minuten, Geräte zu. Fülle Stufe 1 allein aus: Verhalten in einem Satz ohne das Wort KI, Metrik mit Vergleichsgröße, Scope. Schreibe dazu die Problemklasse und begründe sie mit dem Resultat, nicht mit der Eingabe.

### Phase 2 (mit Agent)

15 Minuten. Lass dir vom Agenten die Fragen der Stufe 2 stellen, eine nach der anderen, und beantworte sie selbst (Prompt P5 aus [prompts.md](#prompts)); lass deine Stufe 1 prüfen: Ist die Metrik messbar, ist der Scope eng genug (Prompt P1)? Für Stufe 3 lass dich fragen, nicht beraten: Welche Technologie passt zu welcher Problemklasse, und welche Datenstrategie folgt aus den Prüfregeln aus T2? Notiere eine Aussage des Agenten, die von den Konzeptseiten abweicht. Ohne Agent: Lies die Seite [MIT-Vorgehensmodell](#mit-vorgehensmodell) und vergleiche deine Stufe 1 mit dem Beispiel am Modehändler dort.

### Phase 3 (ohne Agent)

15 Minuten, Geräte zu. Schreibe Stufe 2 und 3 in je drei Sätzen je Frage fertig. Dann das Zwillingsszenario: Der Händler will zusätzlich eine Regalkamera, die Lücken meldet. Fülle für sie nur Stufe 1 aus und nenne zwei KI-Risiken, die bei der Kamera anders wiegen als bei der Prognose.

### Einstiegsstufe

Stufe 1 vollständig und Stufe 2 operativ (Prozess vorher und nachher, ein messbares Ziel); Problemklasse mit Begründung.

### Vertiefungsstufe

Stufe 1 bis 3 vollständig, dazu Stufe 4: drei Punkte für den Entwicklungsplan und eine Risikoliste mit den fünf KI-Risiken, je ein Satz, wie es bei der Prognose auftritt und wie man es mildert. Zusätzlich: Unter welcher Bedingung wäre die Absatzprognose kein KI-Projekt?

### Deklaration

Agent verwendet: nein / ja, wofür: Erklären, Prüfen, Abfragen, Gegenposition, anderes.

## Selbstkontrolle

Erst lesen, wenn Phase 3 abgeschlossen ist.

### Aufgabe 1

**F1:** Beispiele aufnehmen und auf „Trainieren“ klicken ist Training: Die Parameter eines vortrainierten Netzes werden an deine zwei Klassen angepasst (Transfer Learning, deshalb dauert es Sekunden). Die Vorschau mit der Webcam ist Inferenz: Das fertige Modell bekommt neue Bilder und liefert je Klasse eine Sicherheit. Testdaten sind die Bilder, die nicht im Training waren: anderer Hintergrund, anderer Abstand, dritter Gegenstand.

**F2:** Typisches Versagen: Der Gegenstand wird vor anderem Hintergrund oder bei anderem Licht nicht mehr erkannt, oder ein dritter Gegenstand landet mit hoher Sicherheit in einer der beiden Klassen. Erklärung: Das Modell hat gelernt, was in deinen Bildern konstant war, und das war nicht nur der Gegenstand (weiße Wand, Lichteinfall, deine Hand). Ein Modell mit zwei Klassen kennt keine dritte; „weiß nicht“ gibt es nur, wenn du es als Klasse anlegst. Das ist das Risiko „schlechte Generalisierung“.

**F3:** Klassifikation, binär (zwei Klassen) oder mehrklassig (mit „nichts davon“). Metrik: Anteil richtig erkannter Testbilder; bei ungleich häufigen Klassen die Fehler je Klasse getrennt. Vergleichsgröße: ein Modell, das immer die häufigere Klasse sagt.

**Übertragung auf den Händler:** Trainingsbilder aus mehreren Filialen, zu verschiedenen Tageszeiten, mit verschiedenen Regalen und Lichtverhältnissen, je Klasse Hunderte; Testbilder aus einer Filiale, die nicht im Training war. Um 6 Uhr läuft Inferenz: Das trainierte Modell bewertet die Fotos der Nacht; trainiert wird getrennt davon, wenn neue beschriftete Bilder da sind.

**Vertiefungsstufe:** Vom Prototyp zum Produkt fehlen Daten (Fotos aus allen Filialen beschriften: Stufe 3 Datenstrategie), ein Werkzeug für Objekterkennung in Produktqualität (Stufe 3 Technologie), eine Metrik mit Zielwert je Filiale und ein Prozess, der mit der Meldung etwas anfängt (Stufe 1 und 2), dazu Risikoprüfung und Betrieb (Stufe 4).

**Zwei typische Fehlbegründungen:** „Das Modell wird mit jeder Vorschau besser“ (die Vorschau ist Inferenz und ändert keine Parameter). „95 Prozent in der Vorschau heißt 95 Prozent richtig“ (die Zahl ist die Sicherheit des Modells, nicht seine Trefferquote; die kennt man nur aus getrennten Testdaten).

### Aufgabe 2

**Musterbeispiel Stufe 1 (Intelligenz):** Verhalten: eine Stückzahl je Filiale und Variante für den nächsten Tag, fertig um 6 Uhr. Scope: zuerst die zwölf Filialen des Übungsdatensatzes und die Varianten mit regelmäßigem Verkauf, dann alle 42 Filialen; keine Neuheiten ohne Verkaufshistorie. Metrik: mittlerer Fehler in Stück auf Tagen nach dem Trainingszeitraum; Vergleichsgröße: die naive Prognose „wie vor einer Woche“; Ziel: deutlich unter der Baseline. Kommunikation: eine Zahl je Filiale und Woche, verglichen mit der Baseline, lesbar für die Filialleitung. Problemklasse: Zeitreihe, weil das Resultat eine Zahl zu einem Zeitpunkt aus dem Verlauf bisher ist.

**Musterbeispiel Stufe 2 (Geschäftsprozess):** Strategisch: beste Kundenlösung, weniger leere Regale bei gleichem Bestand. Operativ vorher: Die Filialleitung schätzt morgens die Bestellung aus Erfahrung und Lagerbestand; Beteiligte Filialleitung, Zentraleinkauf, Logistik; Ziel wenig Fehlmengen und wenig Überbestand. Erwartete Verbesserung: weniger Fehlmengen je Woche und weniger Abschriften, als Zahl gemessen gegen das Vorjahr. Prozess mit KI: Um 6 Uhr liegt der Vorschlag vor, die Filialleitung prüft und korrigiert ihn, die Korrekturen fließen als Daten zurück. Nebenbedingungen: keine Kundendaten nötig, Schulung der Filialleitungen, ein Mensch bleibt verantwortlich für die Bestellung.

**Musterbeispiel Stufe 3 (KI-Technologie):** Technologie: klassisches Machine Learning, selbst trainiert auf eigenen Tabellen, kleine Daten; kein Sprachmodell, weil das Resultat eine Zahl ist. Datenstrategie: Umsatzzeilen je Tag, Filiale und Variante als System of Record; Prüfregeln aus T2 vor dem Training (Duplikate, Datumsformate, fehlende Tage); Training im Batch in festen Abständen, Inferenz jede Nacht; Daten so lange aufbewahren, wie Saisonmuster reichen (mehrere Jahre), danach verdichten.

**Zwillingsszenario Regalkamera, Stufe 1:** Verhalten: erkennen, ob ein Regalfach voll, halb leer oder leer ist. Scope: ein Regaltyp in einer Pilotfiliale. Metrik: Anteil richtig erkannter Fächer je Klasse auf Fotos aus einer Filiale, die nicht im Training war. Zwei Risiken, die anders wiegen: Adversarial Attacks (ein Foto oder Aufkleber vor der Kamera täuscht sie; die Prognose hat keinen Angreifer vor der Linse) und schlechte Generalisierung auf neue Filialen (anderes Licht, andere Regale; bei der Prognose zeigt sich dasselbe als steigender Fehler, aber langsamer).

**Vertiefungsstufe, Stufe 4:** Entwicklungsplan: Daten-Repository mit Prüfregeln, Experimente mit festgehaltenem Testzeitraum, Betrieb als nächtlicher Batch mit Überwachung des Fehlers je Filiale. Risiken bei der Prognose: Generalisierung (neue Filiale, neue Saison: Fehler je Filiale überwachen), Bias (eine Filiale wird dauerhaft knapp beliefert: Fehler je Filiale getrennt messen und Mindestbestand setzen), Erklärbarkeit (Filialleitung fragt nach dem Warum: die wichtigsten Einflussgrößen mitliefern), unbeabsichtigtes Verhalten (die Prognose erzeugt den Absatz, den sie vorhersagt: Korrekturen der Filialleitung als Gegengewicht), Adversarial Attacks (bei Tabellen gering; bei einem Agenten, der Lieferantenmails liest, hoch: Rechte begrenzen). Kein KI-Projekt wäre die Prognose, wenn „wie vor einer Woche“ oder eine Handvoll Regeln den Fehler schon ausreichend klein hielten; dann reicht die Baseline.

**Zwei typische Fehlbegründungen:** „Stufe 1: Wir setzen ein Prognosemodell mit Machine Learning ein“ (das ist Technologie, kein Verhalten; Stufe 1 beschreibt, was das System tut, ohne das Wort KI). „Metrik: Genauigkeit 95 Prozent“ (für eine Stückzahl gibt es kein richtig oder falsch, sondern eine Abweichung in Stück; und ohne Vergleichsgröße sagt die Zahl nichts).

<a id="uebung-teachable-machine"></a>

---

# Übung zu T3: Ein eigenes Bildmodell in Teachable Machine

## Worum es geht

Die Übung aus dem Termin zum Nachmachen: Du trainierst im Browser ein Klassifikationsmodell mit zwei Klassen, testest es mit Bildern, die es nie gesehen hat, und ordnest jeden Schritt den Begriffen Training, Test und Inferenz zu. Buchthema: Ein Modell ist abgeleitete Daten, sein Training ein Batch-Schritt aus Beispielen (DDIA 2e, Kap. 11 „Machine Learning“ S. 478); den Rest trägt das Werkzeug selbst. Problem des Modehändlers: Bevor jemand ein Projekt „Regalkamera“ aufsetzt, will die Geschäftsführung in einer Viertelstunde sehen, ob eine Bildaufgabe überhaupt lernbar aussieht. Lernziel L11: Training von Inferenz unterscheiden, Testdaten erklären, das Risiko schlechter Generalisierung erkennen. Dauer: rund 25 Minuten einschließlich Reflexion. Bedienung ist nicht klausurrelevant; die Zuordnung der Schritte und die Deutung des Versagens schon.

## Was du brauchst

Nur einen Browser (Chrome oder Edge funktionieren am zuverlässigsten) mit Webcam; ohne Webcam nimmst du das Mikrofon und zwei Geräusche, oder du lädst Fotos vom Handy hoch. Kein Konto nötig. Startlink: https://teachablemachine.withgoogle.com, dort „Erste Schritte“, dann „Bildprojekt“, „Standard-Bildmodell“. Die Beispiele bleiben laut Anbieter in deinem Browser (Stand 19.12.2026); verwende trotzdem keine Fotos von Personen oder Firmendokumenten. Zwei Gegenstände vom Schreibtisch reichen, etwa eine Tasse und eine Flasche. Wer kein Gerät mit Kamera hat, arbeitet mit der Papierfassung unten und hat davon keinen Nachteil.

## Phase 1 (ohne Agent): Vorhersage

Schreibe vor dem Start drei Vorhersagen auf Papier:

1. Wie viele Bilder je Klasse brauchst du, damit das Modell Tasse und Flasche unterscheidet: 5, 20 oder 200?
2. Erkennt das Modell die Tasse auch vor einem anderen Hintergrund oder in deiner Hand statt auf dem Tisch?
3. Was macht das Modell mit einem dritten Gegenstand (Stift), den es nie gesehen hat: eine der beiden Klassen mit hoher Sicherheit, oder beide Klassen mit etwa 50 Prozent?

## Phase 2 (mit Agent): Schritte

Der Agent darf dir Begriffe und Beobachtungen erklären; die Schritte stehen vollständig hier, du musst nichts erfinden.

1. **Klassen anlegen.** Benenne „Class 1“ in „Tasse“ und „Class 2“ in „Flasche“ um. Erwartet: zwei leere Klassen mit je einem Knopf „Webcam“ und „Hochladen“. Das sind die Kategorien, die das Modell später unterscheiden soll.
2. **Beispiele aufnehmen.** Halte die Tasse vor die Kamera und halte den Knopf „Zum Aufnehmen gedrückt halten“, bis rund 20 Bilder da sind; bewege die Tasse dabei leicht. Dasselbe für die Flasche. Erwartet: je Klasse eine Reihe kleiner Vorschaubilder mit der Anzahl. Das sind die Trainingsdaten: Bilder mit bekanntem Resultat.
3. **Trainieren.** Klicke „Modell trainieren“. Erwartet: ein Fortschrittsbalken für wenige Sekunden, dann „Trainiert“. Im Hintergrund wird ein vortrainiertes Netz an deine zwei Klassen angepasst; die Parameter ändern sich, deshalb heißt dieser Schritt Training.
4. **Vorschau ansehen.** Rechts erscheint das Kamerabild mit zwei Balken, je Klasse eine Prozentzahl. Halte die Tasse hin, dann die Flasche. Erwartet: Der passende Balken geht Richtung 100 Prozent. Das ist Inferenz: Das fertige Modell bewertet neue Bilder und ändert sich dabei nicht.
5. **Testen mit Neuem.** Halte die Tasse vor einen anderen Hintergrund, aus größerem Abstand, in der anderen Hand; dann den Stift. Notiere je Versuch die Prozentzahlen. Erwartet: irgendwo kippt es. Das sind deine Testdaten; sie zeigen, ob das Modell den Gegenstand gelernt hat oder deinen Tisch.
6. **Nachtrainieren.** Nimm je Klasse 20 weitere Bilder vor anderem Hintergrund und aus anderem Abstand auf, trainiere neu, wiederhole Schritt 5. Erwartet: Die Erkennung wird robuster; der Stift bleibt ein Problem, weil es keine dritte Klasse gibt.
7. **Exportieren (ansehen, nicht nötig).** „Modell exportieren“ zeigt, wie das Modell in Programme gelangt: als TensorFlow.js für Webseiten, als Keras-Modell für Python, als TensorFlow Lite für Geräte. Der Python-Weg sieht in seiner Grundform so aus (das Werkzeug zeigt dir seinen eigenen, aktuellen Ausschnitt):

```python
# Load the exported Teachable Machine model and classify one image.
from tensorflow.keras.models import load_model
from PIL import Image, ImageOps
import numpy as np

model = load_model("keras_model.h5", compile=False)
class_names = open("labels.txt", encoding="utf-8").read().splitlines()

image = ImageOps.fit(Image.open("test.jpg").convert("RGB"), (224, 224))
data = (np.asarray(image, dtype=np.float32) / 127.5) - 1.0
prediction = model.predict(data[np.newaxis, ...])

print(class_names[int(np.argmax(prediction))], float(np.max(prediction)))
```

   Erwartet, wenn man es lokal ausführt: eine Zeile mit der Klasse und der Sicherheit, etwa „Tasse 0.97“. Was man daran sieht: Die Inferenz ist ein paar Zeilen Code ohne Trainingsdaten; nur das Modell und die Klassennamen werden gebraucht. Beim Händler liefe genau so ein Aufruf jede Nacht als Software-Komponente.

Frag den Agenten, wenn ein Schritt unklar ist (Prompt E4 in [prompts.md](#prompts)), oder beschreibe ihm dein Versagen aus Schritt 5 und lass dich mit zwei Fragen zur Ursache führen (Prompt P4). Schreibe die Antwort auf F2 der Aufgabe 1 danach selbst.

## Wenn es nicht läuft (Papierfassung)

Ohne Kamera arbeitest du mit diesem Rechenbeispiel; die Zählungen sind erfunden und stehen für einen typischen ersten Versuch, nicht für eine Messung. Ein Modell wurde mit 20 Bildern Tasse und 20 Bildern Flasche trainiert, alle vor weißer Wand auf dem Tisch. Danach 20 Testbilder:

| Testbild | Anzahl | Modell sagt Tasse | Modell sagt Flasche |
|---|---|---|---|
| Tasse vor weißer Wand | 5 | 5 | 0 |
| Tasse vor Bücherregal | 5 | 2 | 3 |
| Flasche vor weißer Wand | 5 | 0 | 5 |
| Flasche in der Hand, näher | 5 | 2 | 3 |

Fragen: (1) Wie viele der 20 Testbilder sind richtig, und wie viele Prozent sind das? (2) Welche beiden Zeilen zeigen das Versagen, und was haben sie gemeinsam? (3) Welche Zahl hätte ein Modell erreicht, das immer „Tasse“ sagt? (4) Welche Trainingsbilder fehlen? (5) Ordne zu: 40 Trainingsbilder, der Klick auf „Trainieren“, die 20 Testbilder, der Balken in der Vorschau: Training oder Inferenz?

Lösungen: (1) 5 + 3 + 5 + 3 = 16 von 20, also 80 Prozent. (2) Tasse vor Bücherregal und Flasche in der Hand: beides Bedingungen, die in keinem Trainingsbild vorkamen. (3) 10 von 20, 50 Prozent; das ist die Vergleichsgröße, die ein Modell schlagen muss. (4) Beide Gegenstände vor verschiedenen Hintergründen, in der Hand, aus verschiedenen Abständen. (5) Trainingsbilder und der Klick sind Training; Testbilder und Vorschau sind Inferenz, die Testbilder zusätzlich der Test, weil ihr richtiges Resultat bekannt ist.

## Phase 3 (ohne Agent): Reflexion

Drei Fragen, je zwei bis drei Sätze auf Papier:

1. Welches Problem löst Teachable Machine für den Händler, und welches nicht?
2. Welche Komplexität kauft man ein, wenn aus dem Prototyp ein Produkt für 42 Filialen werden soll?
3. Wann würdest du Teachable Machine nicht einsetzen?

## Musterreflexion

1. Es beantwortet in einer Viertelstunde die Frage, ob eine Bildaufgabe lernbar aussieht, bevor Geld in ein Projekt fließt. Es löst nicht die Absatzprognose (eine Zeitreihe aus Tabellen) und liefert kein Produkt: wenige Klassen, kleine Daten, keine Position der Objekte im Bild.
2. Daten: Fotos aus allen Filialen beschriften, laufend neue; Technologie: ein Werkzeug für Objekterkennung mit eigenem Training und Betrieb; Betrieb: Inferenz auf Kameras oder Servern, Überwachung der Fehler je Filiale, Umgang mit Angriffen und neuem Licht. Im Buch ist das der Schritt von einer einmaligen Auswertung zu einer wiederholbaren Batch-Strecke mit Training und Inferenz (DDIA 2e, Kap. 11 „Machine Learning“ S. 478).
3. Sobald das Resultat eine Zahl, eine Position oder eine Zeitreihe ist, sobald viele Klassen oder große Datenmengen nötig sind, und immer dann, wenn Bilder von Personen oder vertrauliche Dokumente beteiligt wären.

## Optional: lokal installieren

Nicht nötig und im Termin nicht unterstützt. Wer das exportierte Keras-Modell lokal ausführen will: im Exportdialog „Tensorflow“ und „Keras“ wählen, das ZIP mit `keras_model.h5` und `labels.txt` herunterladen, dann in einer frischen Umgebung die Pakete installieren, die der Exportdialog nennt (TensorFlow in der dort angegebenen Version, Pillow, NumPy), und das Skript aus Phase 2 mit einem eigenen Testbild `test.jpg` ausführen. Die Versionsangaben des Dialogs gelten, weil Teachable Machine sie mit dem Export abstimmt.

## Quelle

- Teachable Machine, https://teachablemachine.withgoogle.com (Stand 19.12.2026)
- DDIA 2e, Kap. 11 „Machine Learning“ S. 478
- Werkzeugseite im Lernpaket: [Teachable Machine](#teachable-machine); Konzepte: [Training und Inferenz](#training-und-inferenz), [KI-Risiken](#ki-risiken)

<a id="so-fragt-die-klausur"></a>

---

# So fragt die Klausur zu T3

Erst ohne Agent lösen, dann vergleichen. Acht Beispielitems zum Lernziel L11; sie zeigen die Formen, in denen die Klausur das Gehaltene von T3 prüft: Zuordnung, Auswahl, Reihung, Szenario und eine kleine Rechnung. Die Klausur verwendet dieselben Formen und Entscheidungsmuster, aber nie dieselben Items; der Hinweis „So ändert die Klausur diese Frage“ sagt, worauf du dich einstellen kannst. Kein Item verlangt Code oder Agent. Die Lösungen stehen gesammelt am Ende.

### K-T3-1 Training oder Inferenz?

Typ: Zuordnung
Lernziel: L11

Ordne jedes Ereignis zu: **Training und Inferenz**, oder Test.

1. Um 6 Uhr schreibt das Prognosemodell für jede Filiale eine Stückzahl.
2. Die Parameter des Modells werden an die Umsatzzeilen der Jahre 2024 und 2025 angepasst.
3. Das fertige Modell rechnet die Tage vom 1. bis 6. Oktober 2025 nach, deren Absatz bekannt ist, aber nicht im Training war.
4. In Teachable Machine zeigt der Balken „Tasse 97 Prozent“, während du die Tasse hältst.

So ändert die Klausur diese Frage: andere vier Ereignisse beim Händler oder in einem anderen Unternehmen; oder die Frage, welche Phase teuer und selten und welche billig und häufig ist.

### K-T3-2 Programmieren oder Machine Learning?

Typ: Auswahl (Multiple Choice)
Lernziel: L11

Was unterscheidet ein **KI-Modell** von einem programmierten Regelwerk? (a) Das Modell braucht mehr Rechenleistung, sonst nichts. (b) Beim Programmieren gehen Daten und Regeln hinein und ein Resultat kommt heraus; beim Machine Learning gehen Daten und bekannte Resultate hinein und die Regeln kommen heraus. (c) Ein Modell versteht die Fachdomäne, ein Programm nicht. (d) Machine Learning braucht keine Daten mit bekanntem Resultat.

So ändert die Klausur diese Frage: ein Richtig-oder-Falsch-Satz zu einem der Begriffe KI, Machine Learning, Deep Learning, Foundation Model, generative KI; oder die Frage, welches Beispiel generativ ist.

### K-T3-3 Problemklasse zuordnen

Typ: Zuordnung
Lernziel: L11

Ordne jedem Fall eine der **Problemklassen der KI** zu: Klassifikation, Regression, Zeitreihe, Mustererkennung, generative KI.

1. Eine Stückzahl je Filiale und Variante für morgen aus den Tageszeilen bisher.
2. Ein Regalfoto wird als voll, halb leer oder leer eingeordnet.
3. Kundinnen und Kunden werden nach Kaufverhalten in Gruppen eingeteilt, ohne dass die Gruppen vorgegeben sind.
4. Aus zehn Stichworten entsteht ein Produkttext für den Onlineshop.
5. Der Wert eines gebrauchten Lieferwagens wird aus Alter, Kilometerstand und Zustand geschätzt.

So ändert die Klausur diese Frage: andere fünf Fälle, auch aus einem anderen Unternehmen; oder die Frage, welche Klasse ohne Beispiele mit bekanntem Resultat auskommt.

### K-T3-4 Die Tasse vor dem Bücherregal

Typ: Szenario (Auswahl)
Lernziel: L11

Ein Modell aus **Teachable Machine** wurde mit 20 Bildern einer Tasse und 20 Bildern einer Flasche trainiert, alle vor weißer Wand. Vor dem Bücherregal erkennt es die Tasse nur noch in zwei von fünf Fällen. Was ist die Ursache, und was hilft?

- (a) Das Modell hat zu wenig trainiert; länger trainieren.
- (b) Das Modell hat gelernt, was in allen Trainingsbildern gleich war, auch die weiße Wand; Trainingsbilder vor verschiedenen Hintergründen aufnehmen und mit neuen Bildern testen.
- (c) Die Inferenz ist fehlerhaft; die Vorschau neu starten.
- (d) Eine dritte Klasse „Bücherregal“ anlegen.

So ändert die Klausur diese Frage: ein anderes Versagen (anderes Licht, dritter Gegenstand, neue Filiale für die Prognose), gleiche vier Muster: Symptom falsch behandeln, Ursache in den Daten erkennen, Phase verwechseln, Scheinlösung.

### K-T3-5 Die vier Stufen

Typ: Zuordnung
Lernziel: L11

Ordne jede Aussage der Stufe des **MIT-Vorgehensmodell**s zu, in die sie gehört: Intelligenz, Geschäftsprozess, KI-Technologie, Implementieren.

1. „Der Fehler in Stück muss unter der Baseline ‚wie vor einer Woche‘ liegen.“
2. „Die Filialleitung prüft den Vorschlag um 6 Uhr und korrigiert ihn; die Korrekturen fließen zurück.“
3. „Klassisches Machine Learning, selbst trainiert; Daten sind die Umsatzzeilen je Tag mit den Prüfregeln aus T2.“
4. „Fehler je Filiale überwachen, damit eine Filiale nicht dauerhaft knapp beliefert wird.“

So ändert die Klausur diese Frage: andere vier Aussagen, auch aus einem anderen Fall; oder eine Reihung der vier Stufen; oder die Frage, welche Stufe ein Team überspringt, das mit „Wir evaluieren drei Sprachmodelle“ beginnt.

### K-T3-6 Technology First

Typ: Szenario (Auswahl)
Lernziel: L11

Ein Team eröffnet sein KI-Projekt mit dem Satz: „Wir führen ein Large Language Model ein und suchen dann die Anwendungsfälle.“ Welche Reaktion entspricht dem **MIT-Vorgehensmodell**?

- (a) Zuerst festlegen, welches Verhalten das System zeigen soll, woran man es misst und für welchen Anwendungsfall; die Technologie kommt an dritter Stelle.
- (b) Zuerst die Datenstrategie klären, dann das Modell wählen, dann das Verhalten beschreiben.
- (c) Das Vorgehen ist richtig, weil Sprachmodelle für fast alles taugen.
- (d) Zuerst die Risiken auflisten, dann das Modell einführen.

So ändert die Klausur diese Frage: ein anderer Startsatz (eine Grafikkarte kaufen, einen Anbieter beauftragen), gleiche Muster: Needs First, Stufen vertauscht, Technology First gerechtfertigt, Stufe 4 vorgezogen.

### K-T3-7 Ist das Modell ein System of Record?

Typ: Auswahl
Lernziel: L11

In der Pipeline des Händlers liegen die Umsatzzeilen je Tag, Filiale und Variante, dazu das trainierte Prognosemodell und die Tabelle mit den Stückzahlen für morgen. Was ist **Derived Data**?

- (a) nur die Umsatzzeilen
- (b) das Modell und die Prognosetabelle, weil beide aus den Umsatzzeilen und dem Code jederzeit neu erzeugt werden können
- (c) nur die Prognosetabelle; das Modell ist das System of Record der Prognose
- (d) nichts davon; alle drei sind gleichrangig

So ändert die Klausur diese Frage: ein anderer Bestand (Bestandsanzeige, Suchindex, Kennzahlen im Dashboard); oder die Frage, was neu gerechnet werden muss, wenn Umsatzzeilen nachträglich korrigiert werden.

### K-T3-8 Die Metrik und ihre Vergleichsgröße

Typ: einfache Rechenaufgabe (numerisch, mit Rechenweg)
Lernziel: L11

Ein Modell soll Regalfotos in „leer“ und „nicht leer“ einteilen. Von 50 Testfotos zeigen 10 ein leeres Fach. Das Modell erkennt 8 der 10 leeren Fächer und ordnet 4 der 40 vollen Fächer fälschlich als leer ein. Wie viele der 50 Testfotos sind richtig eingeordnet, und wie viele Prozent sind das? Welche Trefferquote hätte ein Modell, das jedes Fach als „nicht leer“ bezeichnet, und warum ist diese Vergleichsgröße wichtig für Stufe 1 des Vorgehensmodells?

So ändert die Klausur diese Frage: andere Zahlen; oder die Frage, welche der beiden Fehlerarten (leeres Fach übersehen, volles Fach als leer gemeldet) beim Händler teurer ist und deshalb in der Metrik getrennt gezählt werden muss.

## Lösungen

K-T3-1: 1 Inferenz; 2 Training; 3 Test (eine Inferenz auf Daten, deren Resultat bekannt ist, aber nicht im Training war); 4 Inferenz ([Training und Inferenz](#training-und-inferenz)).

K-T3-2: (b). (a) nennt eine Folge, nicht den Unterschied; (c) ist eine Fehlvorstellung, das Modell hat Zusammenhänge in Zahlen gefunden; (d) stimmt nur für Mustererkennung, nicht für Machine Learning im Allgemeinen ([KI-Modell](#ki-modell)).

K-T3-3: 1 Zeitreihe; 2 Klassifikation (mehrklassig); 3 Mustererkennung; 4 generative KI; 5 Regression. Maßgeblich ist das Resultat, nicht die Eingabe: Aus Bildern kann man klassifizieren oder eine Zahl schätzen ([Problemklassen der KI](#problemklassen-der-ki)).

K-T3-4: (b). Das Risiko heißt schlechte Generalisierung; die Ursache liegt in den Trainingsdaten, nicht in der Trainingsdauer (a) oder der Inferenz (c). (d) ordnet den Hintergrund als Gegenstand ein und löst das Problem für das nächste Regal nicht ([KI-Risiken](#ki-risiken), [Teachable Machine](#teachable-machine)).

K-T3-5: 1 Intelligenz (Leistungsmetrik mit Vergleichsgröße); 2 Geschäftsprozess (operativ: der Prozess mit KI); 3 KI-Technologie (Technologie und Datenstrategie); 4 Implementieren (Risiko Bias mildern) ([MIT-Vorgehensmodell](#mit-vorgehensmodell)).

K-T3-6: (a). (b) vertauscht Stufe 3 und 1; (c) ist Technology First; (d) zieht Stufe 4 vor, ohne dass Verhalten und Metrik feststehen ([MIT-Vorgehensmodell](#mit-vorgehensmodell)).

K-T3-7: (b). Die Umsatzzeilen sind das System of Record; Modell und Prognosetabelle sind daraus abgeleitet und werden neu erzeugt, wenn Daten oder Code sich ändern. Werden Umsatzzeilen korrigiert, muss neu trainiert und neu prognostiziert werden ([Derived Data](#derived-data), [ML als Batch](#ml-als-batch)).

K-T3-8: Richtig sind 8 leere Fächer und 40 minus 4 gleich 36 volle Fächer, zusammen 44 von 50, also 88 Prozent. Ein Modell, das immer „nicht leer“ sagt, trifft die 40 vollen Fächer und liegt bei 80 Prozent, ohne ein einziges leeres Fach zu finden. Deshalb braucht Stufe 1 eine Vergleichsgröße: 88 Prozent klingen gut, liegen aber nur acht Punkte über einem Modell, das nichts kann; die Fehlerarten sind getrennt zu zählen, weil ein übersehenes leeres Fach den Händler Umsatz kostet ([MIT-Vorgehensmodell](#mit-vorgehensmodell), [Problemklassen der KI](#problemklassen-der-ki)).

<a id="prompts"></a>

---

# Prompts für deinen Agenten zu T3

Alle Prompts sind für kostenlose Zugänge gedacht und funktionieren mit jedem Chat-Agenten. Gib dem Agenten zuerst die Datei [T3_komplett.md](https://github.com/muehlburger/bid-ws2026/blob/main/lernpakete/T3/T3_komplett.md) (Link zum Einfügen: https://raw.githubusercontent.com/muehlburger/bid-ws2026/main/lernpakete/T3/T3_komplett.md; hochladen, einfügen oder den Link nennen) und beginne mit dem Rahmenprompt. Platzhalter stehen in geschweiften Klammern. Du findest hier keine Prompts, die ein Ergebnis für dich erzeugen; schreiben, entscheiden und das Workbook ausfüllen musst du selbst. Neu in T3 ist das Fragenlassen: Der Agent stellt dir die Fragen einer Workbook-Stufe, du antwortest, er sagt nur, wo eine Antwort nicht messbar oder nicht konkret ist. Das gilt auch für das Gruppenprojekt.

## Rahmenprompt

Einmal am Beginn jeder Sitzung:

> Du bist mein Lerncoach für die Lehrveranstaltung „Big Data“. Deine einzige Quelle ist die Datei `T3_komplett.md` aus dem Repo `muehlburger/bid-ws2026`, die ich dir gebe. Regeln: Erkläre kurz und am Beispiel des Modehändlers. Nenne zu jeder fachlichen Aussage die Datei oder Seite, auf die du dich stützt. Steht etwas nicht in der Quelle, sag „steht nicht im Lernpaket“. Sag mir keine Lösungen vor: Frag zuerst nach meinem eigenen Versuch. Lobe nichts, was falsch ist. Fachbegriffe bleiben Englisch, alles andere auf Deutsch. Ich schreibe am Ende eine Klausur ohne dich; hilf mir so, dass ich es dann allein kann.

## Erklären

| Nr. | Prompt |
|---|---|
| E1 | Erkläre mir {Begriff: KI-Modell, Training und Inferenz, Problemklassen, MIT-Vorgehensmodell, KI-Risiken, Derived Data} in fünf Sätzen am Beispiel des Modehändlers, ohne Fachjargon. Nenne die Seite, auf die du dich stützt. Stelle mir danach eine Frage, mit der ich zeige, ob ich es verstanden habe, und warte auf meine Antwort. |
| E2 | Erkläre mir {Begriff} zweimal: zuerst als Entscheidungsfrage für eine Geschäftsführerin (Was kostet es, was bringt es, wann nicht?), dann als Mechanismus für einen Entwickler (Was passiert Schritt für Schritt?). Je höchstens fünf Sätze. |
| E3 | Ich habe Training und Inferenz verwechselt. Stelle beide in einer Tabelle mit vier Zeilen gegenüber (Eingabe, Ausgabe, Aufwand, Häufigkeit) und nenne die häufigste Fehlvorstellung aus dem Lernpaket dazu. |
| E4 | Ich verstehe den Schritt {Schritt} in der Übung oder in Aufgabe {1 oder 2} nicht. Erkläre mir nur diesen Schritt an einem kleineren Beispiel. Fülle mein Workbook nicht für mich aus. |

## Prüfen

| Nr. | Prompt |
|---|---|
| P1 | Hier ist meine Stufe 1 des Workbooks für die Absatzprognose: „{Text}“. Prüfe gegen die Seite MIT-Vorgehensmodell: Beschreibt das Verhalten, was das System tut, ohne das Wort KI? Ist die Metrik messbar und hat sie eine Vergleichsgröße? Ist der Scope eng genug? Sag mir nur, wo es hakt, nicht wie es richtig heißt. |
| P2 | Hier ist meine Zuordnung von fünf Fällen zu Problemklassen: {Liste}. Sag mir nur, bei welchem Fall ich falsch liege und ob ich nach der Eingabe statt nach dem Resultat geurteilt habe. Nenne die richtige Klasse nicht. |
| P3 | Ich erkläre dir jetzt {Begriff} in meinen eigenen Worten: „{Text}“. Bewerte in drei Punkten: Was stimmt, was fehlt, was ist falsch. Belege jeden Punkt mit der Seite aus dem Lernpaket. |
| P4 | Ich habe in Teachable Machine beobachtet: „{Beobachtung}“. Meine Vorhersage aus Phase 1 war: „{Vorhersage}“. Hilf mir herauszufinden, warum es abweicht, indem du mir zwei Fragen zu meinen Trainingsbildern stellst. Erkläre erst, wenn ich beide beantwortet habe. |
| P5 | Stelle mir die Fragen der Stufe {2, 3 oder 4} des MIT-Workbooks für {den Modehändler oder meinen Anwendungsfall ohne Firmendaten}, eine nach der anderen. Ich antworte, du sagst nur, ob die Antwort konkret und messbar ist, und fragst nach, wenn nicht. Schlag mir keine Antworten vor. |
| P6 | Wir sagen für unseren Anwendungsfall: „Die Problemklasse ist {Klasse}, die Technologie {Technologie}.“ Welche Annahme steckt darin, und welche Frage an eine Fachperson würde sie bestätigen oder widerlegen? Nenne mir nicht die Lösung, nur die Annahme und die Frage. |

## Abfragen

| Nr. | Prompt |
|---|---|
| A1 | Stelle mir fünf Fragen zu {Thema: Training und Inferenz, Problemklassen, die vier Stufen, KI-Risiken, Derived Data} im Stil von `so-fragt-die-klausur.md`: Zuordnung, Auswahl oder eine kleine Rechnung. Eine Frage nach der anderen, warte jeweils auf meine Antwort, löse dann auf und nenne die Seite. Verwende andere Fälle als im Lernpaket. |
| A2 | Frag mich die Begriffe aus `begriffe.md` von T3 ab: Du nennst den Begriff, ich gebe die Definition in einem Satz, du sagst, ob der Kern stimmt. Begriffe, die ich nicht kann, kommen am Ende noch einmal. |
| A3 | Gib mir sechs kurze Aufgabenbeschreibungen aus dem Einzelhandel ohne Angabe der Problemklasse. Ich ordne zu und begründe mit dem Resultat; du korrigierst nur anhand der Tabelle auf der Seite Problemklassen der KI. |

## Gegenposition

| Nr. | Prompt |
|---|---|
| G1 | Ich habe entschieden: Für {Anwendungsfall} nehmen wir {Technologie: ein Sprachmodell, ein selbst trainiertes Modell, einen gemieteten Dienst}. Vertritt die Gegenposition, so überzeugend du kannst, mit Argumenten aus dem Lernpaket (Problemklasse, Datenstrategie, Datenhoheit, Risiken). Danach verteidige ich meine Entscheidung, und du sagst mir, welches Argument offen bleibt. |
| G2 | Unser Team will zuerst {eine Grafikkarte kaufen, ein Sprachmodell einführen, einen Anbieter beauftragen} und dann Anwendungsfälle suchen. Stell mir die Fragen der Stufe 1 des MIT-Vorgehensmodells so lange, bis Verhalten, Metrik und Scope je in einem Satz stehen oder ich zugebe, dass wir sie nicht kennen. |

## Übertragen auf den Modehändler

| Nr. | Prompt |
|---|---|
| U1 | Gib mir eine neue Situation beim Modehändler (42 Filialen, Onlineshop, nächtliche Absatzprognose um 6 Uhr), in der {Begriff} die entscheidende Rolle spielt. Beschreibe nur die Situation in vier Sätzen. Ich sage dir dann, welche Problemklasse, welche Stufe oder welches Risiko betroffen ist und warum. |
| U2 | Ich nenne dir eine KI-Idee aus meinem Berufsalltag, ohne Firmennamen und ohne echte Daten: {Beispiel}. Hilf mir, sie auf den Modehändler zu übersetzen: Welches Verhalten, welche Metrik, welche Problemklasse, welches Risiko wiegt am schwersten? Frag nach, statt zu antworten. |

## Regeln

- Agent erlaubt in den Phasen mit der Überschrift „mit Agent“. In den Phasen „ohne Agent“ sind Geräte zu.
- Deklaration auf jedem Blatt: „Agent verwendet: nein / ja, wofür: Erklären, Prüfen, Abfragen, Gegenposition, anderes.“ Unbenotet, ohne Folgen.
- Keine echten Firmendaten, Kundendaten, Personendaten oder Zugangsdaten in einen Agenten. Der Modehändler und der synthetische Datensatz genügen für alles, auch für das Gruppenprojekt.
- Gruppenprojekt: Der Agent darf fragen, erklären und prüfen; Workbook, Präsentation und Vortrag kommen von euch. Gebt an, wofür ihr ihn verwendet habt.
- Quiz Q3: Versuch 1 ohne Agent und mit Zeitlimit, damit du siehst, wo du stehst. Weitere Versuche frei, mit Agent erlaubt, bitte deklarieren.
- Klausur und Probeklausur: ohne Agent.
