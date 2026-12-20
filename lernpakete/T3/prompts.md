---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: prompts
titel: "Prompts für deinen Agenten zu T3"
lernziele: [L11]
wiki: [konzepte/mit-vorgehensmodell.md]
quellen: []
klausurrelevant: false
sprache: de-AT
erzeugt: false
stand: 2026-12-20
version: 1
---

# Prompts für deinen Agenten zu T3

Alle Prompts sind für kostenlose Zugänge gedacht und funktionieren mit jedem Chat-Agenten. Gib dem Agenten zuerst die Datei [T3_komplett.md](T3_komplett.md) (Link zum Einfügen: https://raw.githubusercontent.com/muehlburger/bid-ws2026/main/lernpakete/T3/T3_komplett.md; hochladen, einfügen oder den Link nennen) und beginne mit dem Rahmenprompt. Platzhalter stehen in geschweiften Klammern. Du findest hier keine Prompts, die ein Ergebnis für dich erzeugen; schreiben, entscheiden und das Workbook ausfüllen musst du selbst. Neu in T3 ist das Fragenlassen: Der Agent stellt dir die Fragen einer Workbook-Stufe, du antwortest, er sagt nur, wo eine Antwort nicht messbar oder nicht konkret ist. Das gilt auch für das Gruppenprojekt.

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
