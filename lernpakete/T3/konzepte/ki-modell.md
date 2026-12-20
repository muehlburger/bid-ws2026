---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: konzept
titel: KI-Modell
lernziele: [L11]
wiki: []
quellen: ["McCarthy, J./Minsky, M. L./Rochester, N./Shannon, C. E. (2006): A Proposal for the Dartmouth Summer Research Project on Artificial Intelligence, August 31, 1955. AI Magazine 27(4), doi 10.1609/aimag.v27i4.1904", "Goodfellow, I./Bengio, Y./Courville, A. (2016): Deep Learning. MIT Press, Kapitel 1 (Introduction)", "DDIA 2e, Kap. 11 „Machine Learning“ S. 478"]
klausurrelevant: true
status: Pflicht
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/konzepte/ki-modell.md:a87e222fe1c2]
stand: 2026-12-20
version: 1
---
<!-- Auszug aus dem BID-Wiki (konzepte/ki-modell.md), erzeugt am 2026-12-20 mit build_lernpaket.py. Nicht von Hand ändern. -->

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

Der Kern des Unterschieds zum Programmieren: Beim Programmieren gibt man Daten und Regeln hinein und bekommt ein Resultat. Beim Machine Learning gibt man Daten und bekannte Resultate hinein und bekommt die Regeln heraus. Diese Regeln sind das Modell. Verkürzt: Daten hinein, Resultat heraus, dazwischen das Modell. Wie Training und Anwendung zusammenhängen, steht auf [Training und Inferenz](training-und-inferenz.md); welche Aufgaben ein Modell übernehmen kann, auf [Problemklassen der KI](problemklassen-der-ki.md).

## Am Modehändler

Die nächtliche Absatzprognose ist ein Regressionsmodell, kein generatives: Es bekommt je Filiale und Variante die Tageszeilen der Vergangenheit und liefert eine Stückzahl für morgen. Die Regel „Samstag vor Weihnachten verkauft das Dreifache eines Montags im Februar“ hat niemand programmiert; das Modell hat sie aus Hunderttausenden Zeilen gelernt. Im Buch ist das ein Batch-Schritt ([ML als Batch](ml-als-batch.md)): Das Modell ist [Derived Data](derived-data.md), abgeleitet aus Daten und Code, jederzeit neu erzeugbar.

## Trade-offs und Entscheidungsregel

Machine Learning lohnt sich, wenn die Regeln unbekannt oder zu zahlreich sind, genug Beispiele mit bekanntem Resultat vorliegen und einzelne Fehler tolerierbar sind. Es lohnt sich nicht, wenn die Regeln klar und wenige sind (Mehrwertsteuer berechnen), wenn es kaum Beispiele gibt oder wenn jede Entscheidung erklärbar und nachvollziehbar sein muss ([KI-Risiken](ki-risiken.md)). Regel: zuerst fragen, ob eine Handvoll Regeln reicht; erst dann ein Modell.

## Typische Fehlvorstellungen

- „KI ist ChatGPT.“ Sprachmodelle sind eine Art von KI-Modell; die Absatzprognose ist eine andere.
- „Das Modell versteht den Handel.“ Es hat Zusammenhänge in Zahlen gefunden, mehr nicht.
- „Mehr Daten machen jedes Modell besser.“ Verzerrte Daten machen es nur selbstsicherer ([Bias und Diskriminierung](bias-und-diskriminierung.md)).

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

- [Training und Inferenz](training-und-inferenz.md)
- [Problemklassen der KI](problemklassen-der-ki.md)
- [ML als Batch](ml-als-batch.md)
- [Derived Data](derived-data.md)
- [Teachable Machine](teachable-machine.md)

## Quelle und Weiterlesen

- McCarthy, J./Minsky, M. L./Rochester, N./Shannon, C. E. (2006): A Proposal for the Dartmouth Summer Research Project on Artificial Intelligence, August 31, 1955. AI Magazine 27(4), doi 10.1609/aimag.v27i4.1904
- Goodfellow, I./Bengio, Y./Courville, A. (2016): Deep Learning. MIT Press, Kapitel 1 (Introduction), frei im Netz verfügbar
- Nobelpreis-Vorlesungen 2024: G. Hinton (Physik), D. Hassabis (Chemie), nobelprize.org
- DDIA 2e, Kap. 11 „Machine Learning“ S. 478
