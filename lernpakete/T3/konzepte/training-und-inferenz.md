---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: konzept
titel: Training und Inferenz
lernziele: [L11]
wiki: []
quellen: ["Goodfellow, I./Bengio, Y./Courville, A. (2016): Deep Learning. MIT Press, Kapitel 5 (Machine Learning Basics)", "DDIA 2e, Kap. 11 „Machine Learning“ S. 478"]
klausurrelevant: true
status: Pflicht
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/konzepte/training-und-inferenz.md:5b79eb96ae08]
stand: 2026-12-20
version: 1
---
<!-- Auszug aus dem BID-Wiki (konzepte/training-und-inferenz.md), erzeugt am 2026-12-20 mit build_lernpaket.py. Nicht von Hand ändern. -->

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

Dazwischen steht der Test: Ein Teil der Beispiele wird zurückgehalten und erst nach dem Training als Inferenz durchgespielt. Erst wenn das Modell auch diese ungesehenen Fälle trifft, hat es gelernt und nicht nur auswendig gelernt. Bei Zeitreihen müssen die Testdaten zeitlich nach den Trainingsdaten liegen, sonst kennt das Modell die Zukunft ([Problemklassen der KI](problemklassen-der-ki.md)). Im Betrieb liefert die Inferenz ihr Resultat als Software-Komponente oder über eine Schnittstelle (API, Microservice).

## Am Modehändler

Das Prognosemodell wird in größeren Abständen trainiert, etwa wöchentlich im nächtlichen Batch, aus den Umsatzzeilen der Vergangenheit; bei rund 400.000 Zeilen dauert das Sekunden bis Minuten. Jede Nacht läuft dann die Inferenz: Das fertige Modell bekommt die Zeilen bis gestern und schreibt für jede Filiale und Variante eine Stückzahl, die um 6 Uhr vorliegen muss. Das ist dieselbe Strecke wie auf [ML als Batch](ml-als-batch.md). In Teachable Machine erlebt man beide Phasen in einer Minute: Bilder aufnehmen und auf „Trainieren“ klicken ist Training; die Vorschau mit der Webcam ist Inferenz; ein Gegenstand, der nicht in den Trainingsbildern war, ist der Test ([Teachable Machine](teachable-machine.md)).

## Trade-offs und Entscheidungsregel

Je öfter man trainiert, desto aktueller das Modell und desto höher die Kosten; je seltener, desto eher driftet es weg (neue Filiale, neue Saison). Inferenz lokal hält die Daten im Haus, Inferenz als gemieteter Dienst spart Betrieb, schickt aber Daten hinaus ([KI-Werkzeuge in der Praxis](ki-werkzeuge.md)). Regel: Trainingsintervall nach der Geschwindigkeit, mit der sich die Welt ändert; Inferenz dort, wo die Daten ohnehin liegen.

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

- [KI-Modell](ki-modell.md)
- [ML als Batch](ml-als-batch.md)
- [Derived Data](derived-data.md)
- [Teachable Machine](teachable-machine.md)
- [KI-Risiken](ki-risiken.md)

## Quelle und Weiterlesen

- Goodfellow, I./Bengio, Y./Courville, A. (2016): Deep Learning. MIT Press, Kapitel 5 (Machine Learning Basics)
- DDIA 2e, Kap. 11 „Machine Learning“ S. 478
