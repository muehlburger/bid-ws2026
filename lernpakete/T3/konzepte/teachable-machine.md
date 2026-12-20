---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: konzept
titel: Teachable Machine
lernziele: [L11]
wiki: []
quellen: ["Teachable Machine, teachablemachine.withgoogle.com (Stand 19.12.2026)", "DDIA 2e, Kap. 11 „Machine Learning“ S. 478"]
klausurrelevant: true
status: Kern
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/werkzeuge/teachable-machine.md:42b83495dfb0]
stand: 2026-12-20
version: 1
---
<!-- Auszug aus dem BID-Wiki (werkzeuge/teachable-machine.md), erzeugt am 2026-12-20 mit build_lernpaket.py. Nicht von Hand ändern. -->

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

Die Schritte 2 und 3 sind das Training, Schritt 4 die Inferenz ([Training und Inferenz](training-und-inferenz.md)); das Ergebnis ist ein [KI-Modell](ki-modell.md) der Klasse Klassifikation ([Problemklassen der KI](problemklassen-der-ki.md)).

## Am Modehändler

Prototyp in fünfzehn Minuten: drei Klassen „Regal voll“, „halb leer“, „leer“ aus Fotos eines Regals, trainieren, mit dem Handy vor dem Regal testen. Wenn das grob funktioniert, lohnt der nächste Schritt mit Produktwerkzeugen: Bilder mit Label Studio beschriften, ein Modell mit Ultralytics trainieren ([KI-Werkzeuge in der Praxis](ki-werkzeuge.md)). Wenn es nicht funktioniert, hat der Versuch nichts gekostet.

## Trade-offs und Entscheidungsregel

Teachable Machine ist ein Lern- und Prototypwerkzeug, kein Produkt: wenige Klassen, kleine Daten, keine Objekterkennung mit Position, keine Zeitreihen oder Tabellen. Es nimmt einem die Datenstrategie nicht ab: Mit Bildern vor einer weißen Wand entsteht ein Modell, das nur weiße Wände kennt ([KI-Risiken](ki-risiken.md)). Regel: für die erste Machbarkeit und zum Lernen ja; sobald Zahlen, Position oder viele Klassen gebraucht werden, nein.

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

- [Training und Inferenz](training-und-inferenz.md)
- [KI-Modell](ki-modell.md)
- [Problemklassen der KI](problemklassen-der-ki.md)
- [KI-Risiken](ki-risiken.md)
- [KI-Werkzeuge in der Praxis](ki-werkzeuge.md)

## Quelle und Weiterlesen

- Teachable Machine, teachablemachine.withgoogle.com (Stand 19.12.2026)
- DDIA 2e, Kap. 11 „Machine Learning“ S. 478 (Training als Batch-Schritt)
