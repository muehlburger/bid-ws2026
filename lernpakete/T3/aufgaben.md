---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: aufgaben
titel: "Aufgaben zu T3"
lernziele: [L11]
wiki: [konzepte/ki-modell.md, konzepte/training-und-inferenz.md, konzepte/teachable-machine.md, konzepte/problemklassen-der-ki.md, konzepte/mit-vorgehensmodell.md, konzepte/ki-risiken.md]
quellen: ["DDIA 2e, Kap. 11 „Machine Learning“ S. 478", "DDIA 2e, Kap. 14 „Bias and Discrimination“ S. 586"]
begriffe: [KI-Modell, Training und Inferenz, Teachable Machine, Problemklassen der KI, MIT-Vorgehensmodell, KI-Risiken]
klausurrelevant: true
sprache: de-AT
erzeugt: false
stand: 2026-12-20
version: 1
---

# Aufgaben zu T3

Zwei Aufgaben aus dem Termin, hier mit den drei Phasen für die Arbeit zu Hause: ohne Agent, mit Agent, ohne Agent. Im Termin lief Aufgabe 1 als Einzelübung im Browser und Aufgabe 2 als gemeinsame Besprechung des Workbooks; zu Hause arbeitest du Aufgabe 2 selbst durch, allein oder mit deiner Gruppe. Die Schritte zu Teachable Machine im Detail stehen in [uebung-teachable-machine.md](uebung-teachable-machine.md). Die Selbstkontrolle steht am Ende dieser Datei; sieh erst nach, wenn du Phase 3 abgeschlossen hast. Was auf deinem Blatt steht, hat ein Mensch geschrieben.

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

12 Minuten. Trainiere und teste nach den Schritten der Übung. Beschreibe dem Agenten, was bei deinen Tests passiert ist, und lass dich mit zwei Fragen zur Ursache führen (Prompt P4 aus [prompts.md](prompts.md)); lass dir Transfer Learning in drei Sätzen erklären (Prompt E4). Notiere eine Aussage des Agenten, die von den Konzeptseiten abweicht. Ohne Agent: Lies die Seite [Training und Inferenz](konzepte/training-und-inferenz.md) und ordne jeden deiner Schritte der Tabelle dort zu.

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

15 Minuten. Lass dir vom Agenten die Fragen der Stufe 2 stellen, eine nach der anderen, und beantworte sie selbst (Prompt P5 aus [prompts.md](prompts.md)); lass deine Stufe 1 prüfen: Ist die Metrik messbar, ist der Scope eng genug (Prompt P1)? Für Stufe 3 lass dich fragen, nicht beraten: Welche Technologie passt zu welcher Problemklasse, und welche Datenstrategie folgt aus den Prüfregeln aus T2? Notiere eine Aussage des Agenten, die von den Konzeptseiten abweicht. Ohne Agent: Lies die Seite [MIT-Vorgehensmodell](konzepte/mit-vorgehensmodell.md) und vergleiche deine Stufe 1 mit dem Beispiel am Modehändler dort.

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
