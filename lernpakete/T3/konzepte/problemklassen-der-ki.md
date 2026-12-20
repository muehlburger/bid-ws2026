---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: konzept
titel: Problemklassen der KI
lernziele: [L11]
wiki: []
quellen: ["MIT xPRO: Designing and Building AI Products and Services (executive-ed.xpro.mit.edu), Einheit zu Problemklassen", "DDIA 2e, Kap. 11 „Machine Learning“ S. 478", "DDIA 2e, Kap. 14 „Predictive Analytics“ S. 586"]
klausurrelevant: true
status: Pflicht
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/konzepte/problemklassen-der-ki.md:5ca33a91a6ea]
stand: 2026-12-20
version: 1
---
<!-- Auszug aus dem BID-Wiki (konzepte/problemklassen-der-ki.md), erzeugt am 2026-12-20 mit build_lernpaket.py. Nicht von Hand ändern. -->

# Problemklassen der KI

## In einem Satz

Eine Problemklasse sagt, welche Art von Resultat ein Modell liefern soll: eine Klasse (Klassifikation), eine Zahl (Regression), eine Zahl über die Zeit (Zeitreihe), eine Struktur in den Daten (Mustererkennung) oder neuen Inhalt (generative KI).

## Warum das wichtig ist

Die Problemklasse entscheidet, bevor eine Zeile Code entsteht: Welche Daten brauche ich (mit oder ohne bekanntes Resultat), welche Metrik misst den Erfolg, welche einfache Vergleichslösung (Baseline) muss das Modell schlagen? Wer die Klasse falsch wählt, misst das Falsche. Ein Projekt, das „KI einführen“ will, ohne die Klasse zu nennen, hat die erste Stufe des [MIT-Vorgehensmodells](mit-vorgehensmodell.md) übersprungen.

## Wie es funktioniert

| Problemklasse | Frage | Beispiel | Erfolgsmaß |
|---|---|---|---|
| Klassifikation | Zu welcher Klasse gehört der Fall? binär (defekt oder nicht, Spam oder nicht) oder mehrklassig (Brücke, Haus, Straße) | Regalfoto: voll, halb leer, leer | Anteil richtig zugeordneter Fälle; bei seltenen Klassen Fehlerarten getrennt zählen |
| Regression | Welche Zahl? | Alter eines Gebäudes, Wasserbedarf morgen, Preis | Abweichung in der Einheit der Zahl |
| Zeitreihe | Welche Zahl zu welchem Zeitpunkt, aus dem Verlauf bisher? | Absatz je Filiale morgen, Energiebedarf, Budget | Abweichung in Stück oder Euro, gemessen auf Tagen nach dem Trainingszeitraum |
| Mustererkennung | Welche Gruppen oder Zusammenhänge stecken in den Daten, ohne vorgegebene Zielgröße? | Kundengruppen, Artikel, die zusammen gekauft werden | fachliche Brauchbarkeit der Gruppen |
| Generative KI | Welcher Inhalt passt zur Eingabe? | Produkttext, Katalogbild, Antwort eines Agenten | Bewertung durch Menschen, Prüfung auf Fehler |

Klassifikation, Regression und Zeitreihe brauchen Beispiele mit bekanntem Resultat (Labels); Mustererkennung kommt ohne aus; generative Modelle sind auf riesigen Textmengen vortrainiert ([KI-Modell](ki-modell.md)). Eine Zeitreihe ist Regression mit Zeitbezug und einer Zusatzregel: Die Testdaten liegen zeitlich nach den Trainingsdaten, sonst kennt das Modell die Zukunft ([Training und Inferenz](training-und-inferenz.md)).

## Am Modehändler

Die Absatzprognose ist eine Zeitreihe: eine Stückzahl je Filiale und Variante für morgen aus den Tageszeilen bisher, gemessen als Fehler in Stück gegen die Baseline „wie vor einer Woche“. Die Regalkamera, die Lücken meldet, ist Klassifikation. Kundengruppen nach Kaufverhalten sind Mustererkennung; das kommt in Termin 4 mit Clustering. Produkttexte aus Stichworten sind generativ. Vier Aufgaben, vier Klassen, vier verschiedene Datenbedarfe.

## Trade-offs und Entscheidungsregel

Je mehr Labels eine Klasse braucht, desto teurer sind die Daten; Beschriften ist Handarbeit ([KI-Werkzeuge in der Praxis](ki-werkzeuge.md)). Generative Modelle brauchen keine eigenen Labels, liefern aber keine prüfbare Zahl und können überzeugend falsch liegen. Regel: Die Klasse ergibt sich aus der Frage, die das Geschäft stellt, nicht aus dem Werkzeug, das gerade da ist. Zahlenfragen beantwortet man nicht mit einem Sprachmodell.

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

- [KI-Modell](ki-modell.md)
- [Training und Inferenz](training-und-inferenz.md)
- [MIT-Vorgehensmodell](mit-vorgehensmodell.md)
- [ML als Batch](ml-als-batch.md)
- [Predictive Analytics](predictive-analytics.md)

## Quelle und Weiterlesen

- MIT xPRO: Designing and Building AI Products and Services (executive-ed.xpro.mit.edu)
- DDIA 2e, Kap. 11 „Machine Learning“ S. 478
- DDIA 2e, Kap. 14 „Predictive Analytics“ S. 586 (was anders wird, sobald die Vorhersage Menschen betrifft)
