---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: klausur
titel: "So fragt die Klausur zu T3"
lernziele: [L11]
wiki: [konzepte/ki-modell.md, konzepte/training-und-inferenz.md, konzepte/problemklassen-der-ki.md, konzepte/mit-vorgehensmodell.md, konzepte/ki-risiken.md, konzepte/derived-data.md]
quellen: ["DDIA 2e, Kap. 11 „Machine Learning“ S. 478", "DDIA 2e, Kap. 1 „Systems of Record and Derived Data“ S. 10"]
begriffe: [KI-Modell, Training und Inferenz, Problemklassen der KI, MIT-Vorgehensmodell, KI-Risiken, Derived Data, Teachable Machine]
klausurrelevant: true
sprache: de-AT
erzeugt: false
stand: 2026-12-20
version: 1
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

K-T3-1: 1 Inferenz; 2 Training; 3 Test (eine Inferenz auf Daten, deren Resultat bekannt ist, aber nicht im Training war); 4 Inferenz ([Training und Inferenz](konzepte/training-und-inferenz.md)).

K-T3-2: (b). (a) nennt eine Folge, nicht den Unterschied; (c) ist eine Fehlvorstellung, das Modell hat Zusammenhänge in Zahlen gefunden; (d) stimmt nur für Mustererkennung, nicht für Machine Learning im Allgemeinen ([KI-Modell](konzepte/ki-modell.md)).

K-T3-3: 1 Zeitreihe; 2 Klassifikation (mehrklassig); 3 Mustererkennung; 4 generative KI; 5 Regression. Maßgeblich ist das Resultat, nicht die Eingabe: Aus Bildern kann man klassifizieren oder eine Zahl schätzen ([Problemklassen der KI](konzepte/problemklassen-der-ki.md)).

K-T3-4: (b). Das Risiko heißt schlechte Generalisierung; die Ursache liegt in den Trainingsdaten, nicht in der Trainingsdauer (a) oder der Inferenz (c). (d) ordnet den Hintergrund als Gegenstand ein und löst das Problem für das nächste Regal nicht ([KI-Risiken](konzepte/ki-risiken.md), [Teachable Machine](konzepte/teachable-machine.md)).

K-T3-5: 1 Intelligenz (Leistungsmetrik mit Vergleichsgröße); 2 Geschäftsprozess (operativ: der Prozess mit KI); 3 KI-Technologie (Technologie und Datenstrategie); 4 Implementieren (Risiko Bias mildern) ([MIT-Vorgehensmodell](konzepte/mit-vorgehensmodell.md)).

K-T3-6: (a). (b) vertauscht Stufe 3 und 1; (c) ist Technology First; (d) zieht Stufe 4 vor, ohne dass Verhalten und Metrik feststehen ([MIT-Vorgehensmodell](konzepte/mit-vorgehensmodell.md)).

K-T3-7: (b). Die Umsatzzeilen sind das System of Record; Modell und Prognosetabelle sind daraus abgeleitet und werden neu erzeugt, wenn Daten oder Code sich ändern. Werden Umsatzzeilen korrigiert, muss neu trainiert und neu prognostiziert werden ([Derived Data](konzepte/derived-data.md), [ML als Batch](konzepte/ml-als-batch.md)).

K-T3-8: Richtig sind 8 leere Fächer und 40 minus 4 gleich 36 volle Fächer, zusammen 44 von 50, also 88 Prozent. Ein Modell, das immer „nicht leer“ sagt, trifft die 40 vollen Fächer und liegt bei 80 Prozent, ohne ein einziges leeres Fach zu finden. Deshalb braucht Stufe 1 eine Vergleichsgröße: 88 Prozent klingen gut, liegen aber nur acht Punkte über einem Modell, das nichts kann; die Fehlerarten sind getrennt zu zählen, weil ein übersehenes leeres Fach den Händler Umsatz kostet ([MIT-Vorgehensmodell](konzepte/mit-vorgehensmodell.md), [Problemklassen der KI](konzepte/problemklassen-der-ki.md)).
