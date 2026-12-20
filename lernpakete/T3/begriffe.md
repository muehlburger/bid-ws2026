---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: begriffe
titel: Begriffe zu T3
lernziele: [L11]
wiki: []
quellen: []
klausurrelevant: true
sprache: de-AT
erzeugt: true
erzeugt_aus: [konzepte/ki-modell.md:b521cf7a0703, konzepte/training-und-inferenz.md:66675794ee7a, konzepte/teachable-machine.md:0326ac9baf45, konzepte/ml-als-batch.md:c31385830898, konzepte/derived-data.md:8ee51a482802, konzepte/problemklassen-der-ki.md:8cda0dcf768a, konzepte/mit-vorgehensmodell.md:27567eb2ba08, konzepte/ki-risiken.md:379702e30a45, konzepte/ki-werkzeuge.md:2ce3e779c0d2, konzepte/predictive-analytics.md:806313f178a0, konzepte/bias-und-diskriminierung.md:68032b656934, konzepte/kap-11.md:d3e3e8d319a1]
stand: 2026-12-20
version: 1
---

# Begriffe zu T3

Erzeugt aus den Konzeptseiten des Pakets (Abschnitt „In einem Satz“); nicht von Hand ändern. Fachbegriffe bleiben Englisch, die deutsche Erklärung steht in Klammern. Jede Zeile führt zur Seite mit Mechanismus, Beispiel am Modehändler und Selbsttest.

| Begriff | In einem Satz | Seite |
|---|---|---|
| Derived Data | Derived Data (abgeleitete Daten) entstehen, indem vorhandene Daten kopiert, umgeformt oder verdichtet werden; sie sind redundant, lassen sich aber jederzeit aus ihrer Quelle neu erzeugen. | [Derived Data](konzepte/derived-data.md) |
| KI-Modell | Ein KI-Modell ist eine Rechenvorschrift mit vielen Parametern, die aus Eingabedaten ein Resultat berechnet; die Parameter hat niemand programmiert, sie wurden im Training an Beispiele angepasst. | [KI-Modell](konzepte/ki-modell.md) |
| KI-Risiken | KI-Risiken sind die fünf Arten, auf die ein Modell im Betrieb versagt, obwohl es im Test gut aussah: schlechte Generalisierung, Bias, fehlende Erklärbarkeit, unbeabsichtigtes Verhalten und gezielte Täuschung (Adversarial Attacks). | [KI-Risiken](konzepte/ki-risiken.md) |
| KI-Werkzeuge in der Praxis | Acht Werkzeuge decken die Praxis vom Laptop bis zum Rechenzentrum ab: Modelle ausführen (Ollama, vLLM, Inference Providers), Modelle und Daten finden (Hugging Face), Daten beschriften (Label Studio), Bilder erkennen (Ultralytics), Bilder erzeugen (ComfyUI) und Modelle angreifen, um sie zu prüfen (Adversarial Robustness Toolbox). | [KI-Werkzeuge in der Praxis](konzepte/ki-werkzeuge.md) |
| MIT-Vorgehensmodell | Das MIT-Vorgehensmodell führt in vier Stufen vom Bedarf zur KI-Lösung: Intelligenz (welches Verhalten, gemessen woran, in welchem Umfang), Geschäftsprozess (welcher Ablauf ändert sich wie), KI-Technologie (welches Modell, welche Daten) und Implementieren (wie bauen, welche Risiken). | [MIT-Vorgehensmodell](konzepte/mit-vorgehensmodell.md) |
| ML als Batch | Machine Learning als Batch heißt: Merkmale berechnen, ein Modell trainieren und Vorhersagen für viele Fälle auf einmal erzeugen, jeweils als wiederholbarer Job über einen abgeschlossenen Datenbestand. | [ML als Batch](konzepte/ml-als-batch.md) |
| Problemklassen der KI | Eine Problemklasse sagt, welche Art von Resultat ein Modell liefern soll: eine Klasse (Klassifikation), eine Zahl (Regression), eine Zahl über die Zeit (Zeitreihe), eine Struktur in den Daten (Mustererkennung) oder neuen Inhalt (generative KI). | [Problemklassen der KI](konzepte/problemklassen-der-ki.md) |
| Teachable Machine | Teachable Machine ist ein kostenloses Browserwerkzeug von Google, mit dem man aus eigenen Bildern, Tönen oder Körperhaltungen in Sekunden ein Klassifikationsmodell trainiert und es sofort live testet; es macht Training, Test und Inferenz mit der Hand erfahrbar. | [Teachable Machine](konzepte/teachable-machine.md) |
| Training und Inferenz | Training passt die Parameter eines Modells an Beispiele mit bekanntem Resultat an; Inferenz wendet das fertige Modell auf neue Daten an; Training ist teuer und selten, Inferenz billig und häufig. | [Training und Inferenz](konzepte/training-und-inferenz.md) |
