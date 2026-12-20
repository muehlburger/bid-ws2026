---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: uebung
titel: "Übung zu T3: Ein eigenes Bildmodell in Teachable Machine"
lernziele: [L11]
wiki: [konzepte/teachable-machine.md, konzepte/training-und-inferenz.md, konzepte/ki-modell.md, konzepte/ki-risiken.md]
quellen: ["DDIA 2e, Kap. 11 „Machine Learning“ S. 478"]
klausurrelevant: true
sprache: de-AT
erzeugt: false
stand: 2026-12-20
version: 1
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

Frag den Agenten, wenn ein Schritt unklar ist (Prompt E4 in [prompts.md](prompts.md)), oder beschreibe ihm dein Versagen aus Schritt 5 und lass dich mit zwei Fragen zur Ursache führen (Prompt P4). Schreibe die Antwort auf F2 der Aufgabe 1 danach selbst.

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
- Werkzeugseite im Lernpaket: [Teachable Machine](konzepte/teachable-machine.md); Konzepte: [Training und Inferenz](konzepte/training-und-inferenz.md), [KI-Risiken](konzepte/ki-risiken.md)
