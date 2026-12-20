---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: konzept
titel: ML als Batch
lernziele: [L11]
wiki: []
quellen: ["DDIA 2e, Kap. 11 „Machine Learning“ S. 478"]
klausurrelevant: true
status: Kern
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/konzepte/ml-als-batch.md:9eff0a440b47]
stand: 2026-12-20
version: 1
---
<!-- Auszug aus dem BID-Wiki (konzepte/ml-als-batch.md), erzeugt am 2026-12-20 mit build_lernpaket.py. Nicht von Hand ändern. -->

# ML als Batch

## In einem Satz

Machine Learning als Batch heißt: Merkmale berechnen, ein Modell trainieren und Vorhersagen für viele Fälle auf einmal erzeugen, jeweils als wiederholbarer Job über einen abgeschlossenen Datenbestand.

## Warum das wichtig ist

Ein Modell ist [Derived Data](derived-data.md): Es entsteht aus Daten und Code und muss neu entstehen können, wenn sich eines von beiden ändert. Wer Training und Vorhersage als Batch-Strecke versteht, kann Fragen beantworten, die im Betrieb zählen: Auf welchem Datenstand beruht die Prognose, wer hat sie wann gerechnet, und lässt sich ein Ergebnis nachvollziehen?

## Wie es funktioniert

Die Strecke hat drei Stufen, die alle Batch-Jobs sind:

1. **Feature Engineering:** Aus Rohdaten werden Merkmale (Features), etwa Absatz der Vorwoche, Wochentag, Aktion ja oder nein. Das sind Joins und Gruppierungen über die Historie (Joins im Batch).
2. **Training:** Ein Algorithmus sucht aus den Merkmalen und den bekannten Ergebnissen ein Modell. Das ist rechenintensiv und läuft oft auf spezieller Hardware.
3. **Batch Inference (Vorhersage im Stapel):** Das Modell wird auf alle aktuellen Fälle angewendet; das Ergebnis ist eine Tabelle von Vorhersagen.

Jede Stufe liest unveränderliche Eingaben und schreibt neue Ausgaben. Dadurch ist nachvollziehbar, welches Modell aus welchen Daten entstand. Ein Workflow Scheduler verbindet die Stufen (Job Orchestration). Auch die Aufbereitung großer Textbestände für Sprachmodelle ist Batch-Arbeit.

## Am Modehändler

Die Absatzprognose läuft jede Nacht: Aus rund 50 Mio. Umsatzzeilen werden je Artikel, Filiale und Tag Merkmale berechnet. Das Modell wird in größeren Abständen neu trainiert, etwa wöchentlich; wie oft, ist eine Entscheidung des Händlers, keine technische Vorgabe. Jede Nacht wendet ein Job das aktuelle Modell auf alle Kombinationen aus Artikel und Filiale an und schreibt die erwarteten Stückzahlen der nächsten Tage in eine Tabelle. Niemand fragt das Modell in Echtzeit; die Disposition liest am Morgen die fertige Tabelle.

## Trade-offs und Entscheidungsregel

Batch-Vorhersage ist billig, gut prüfbar und entkoppelt Modell und Anwendung, reagiert aber nicht auf Ereignisse des laufenden Tages. Empfehlungen, die auf den aktuellen Warenkorb reagieren sollen, brauchen eine Online-Vorhersage oder Merkmale aus einem Stream (Stream Processing). Regel: mit Batch beginnen; Echtzeit nur für die Merkmale oder Entscheidungen, deren Wert nachweislich in Minuten verfällt. Bei Vorhersagen über Menschen gelten zusätzlich die Fragen aus [Predictive Analytics](predictive-analytics.md).

## Typische Fehlvorstellungen

- „ML braucht Echtzeit.“ Die meisten Modelle werden im Stapel trainiert und angewendet.
- „Das Modell ist das System of Record.“ Es ist abgeleitet; maßgeblich sind Daten und Code.
- „Mehr Daten machen jedes Modell besser.“ Verzerrte Daten machen es nur selbstsicherer, siehe [Bias und Diskriminierung](bias-und-diskriminierung.md).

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
- [Predictive Analytics](predictive-analytics.md)
- Feedback Loops
- Serving Derived Data
- [Derived Data](derived-data.md)

## Quelle und Weiterlesen

- DDIA 2e, Kap. 11 „Machine Learning“ S. 478
