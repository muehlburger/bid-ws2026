---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T2
datum: 2026-12-12
datei: prompts
titel: "Prompts für deinen Agenten zu T2"
lernziele: [L1, L3, L8]
wiki: [konzepte/datenqualitaet-als-reliability.md]
quellen: []
klausurrelevant: false
sprache: de-AT
erzeugt: false
stand: 2026-12-08
version: 1
---

# Prompts für deinen Agenten zu T2

Alle Prompts sind für kostenlose Zugänge gedacht und funktionieren mit jedem Chat-Agenten. Gib dem Agenten zuerst die Datei [T2_komplett.md](T2_komplett.md) (Link zum Einfügen: https://raw.githubusercontent.com/muehlburger/bid-ws2026/main/lernpakete/T2/T2_komplett.md; hochladen, einfügen oder den Link nennen) und beginne mit dem Rahmenprompt. Platzhalter stehen in geschweiften Klammern. Du findest hier keine Prompts, die ein Ergebnis für dich erzeugen; schreiben, rechnen und entscheiden musst du selbst. Neu in T2 ist das Übersetzen: Du formulierst die Prüfregel in einem Satz, der Agent macht daraus eine Abfrage, und du prüfst, ob sie deinen Satz trifft.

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
- Keine echten Firmendaten, Kundendaten, Personendaten oder Zugangsdaten in einen Agenten. Der synthetische Datensatz, sein schmutziger Zwilling und der Modehändler genügen für alles.
- Quiz Q2: Versuch 1 ohne Agent und mit Zeitlimit, damit du siehst, wo du stehst. Weitere Versuche frei, mit Agent erlaubt, bitte deklarieren.
- Klausur und Probeklausur: ohne Agent.
