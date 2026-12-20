---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: konzept
titel: KI-Werkzeuge in der Praxis
lernziele: [L11]
wiki: []
quellen: ["Websites der Werkzeuge, Stand 19.12.2026: ollama.com, github.com/vllm-project/vllm, huggingface.co, huggingface.co/docs/inference-providers, labelstud.io, ultralytics.com, comfy.org, github.com/Trusted-AI/adversarial-robustness-toolbox", "DDIA 2e, Kap. 1 „Cloud Versus Self-Hosting“ S. 12"]
klausurrelevant: true
status: Kern
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/werkzeuge/ki-werkzeuge.md:9d6a6293e16d]
stand: 2026-12-20
version: 1
---
<!-- Auszug aus dem BID-Wiki (werkzeuge/ki-werkzeuge.md), erzeugt am 2026-12-20 mit build_lernpaket.py. Nicht von Hand ändern. -->

# KI-Werkzeuge in der Praxis

## In einem Satz

Acht Werkzeuge decken die Praxis vom Laptop bis zum Rechenzentrum ab: Modelle ausführen (Ollama, vLLM, Inference Providers), Modelle und Daten finden (Hugging Face), Daten beschriften (Label Studio), Bilder erkennen (Ultralytics), Bilder erzeugen (ComfyUI) und Modelle angreifen, um sie zu prüfen (Adversarial Robustness Toolbox).

## Warum das wichtig ist

Die Wahl des Werkzeugs ist eine Entscheidung über die Daten: Läuft das Modell auf dem eigenen Rechner, im eigenen Rechenzentrum oder gemietet beim Anbieter? Dieselbe Frage stellt das Buch für jedes Datensystem (Cloud vs. Self-Hosting). Wer die Landkarte kennt, kann einen Vorschlag einordnen, ohne jedes Werkzeug bedienen zu können.

## Wie es funktioniert

| Werkzeug | Wofür | Wo es läuft | Worauf achten |
|---|---|---|---|
| Ollama | offene Sprachmodelle lokal ausführen, mit lokaler API | eigener Rechner | Modellgröße durch Arbeitsspeicher und Grafikkarte begrenzt |
| vLLM | Inferenz-Server für viele Nutzer zugleich, OpenAI-kompatible API | eigener GPU-Server | Betriebsstufe nach Ollama: Durchsatz statt Modellwechsel |
| Inference Providers (Hugging Face) | Modelle mieten statt betreiben, Anbieter als Parameter | Cloud des Anbieters | Abrechnung je Token; Daten verlassen das Haus, Auftragsverarbeitung klären |
| Hugging Face Hub | Modelle, Datensätze, Demos finden; Model Card lesen | Plattform im Web | Lizenz je Modell prüfen |
| Label Studio | Bilder, Texte, Audio, Tabellen beschriften; Export für Training | Browser, eigener Server | Qualität der Labels ist die Obergrenze des Modells (Datenqualität als Reliability) |
| Ultralytics (YOLO) | Objekte erkennen, segmentieren, zählen, auch in Echtzeit | eigener Rechner oder Server | Lizenz AGPL für die freie Fassung, Enterprise-Lizenz für Produkte |
| ComfyUI | Bild- und Videogenerierung als Workflow aus Knoten | eigener Rechner mit GPU | Rechte an Trainingsdaten und Ergebnis, Kennzeichnung generierter Bilder |
| Adversarial Robustness Toolbox (ART) | Modelle mit Standardangriffen prüfen | Python, eigener Rechner | kein Produktwerkzeug, sondern Teil des Tests ([KI-Risiken](ki-risiken.md)) |

Drei Betriebsarten für Sprachmodelle im Vergleich: Ollama lokal für den Prototyp, vLLM im eigenen Rechenzentrum für hundert Mitarbeiter mit Datenhoheit, Inference Providers gemietet zum Ausprobieren und für Lastspitzen. Der Code bleibt bei allen dreien ähnlich, weil die Schnittstellen zueinander kompatibel sind; die Entscheidung ist Datenhoheit gegen Aufwand gegen Kosten.

## Am Modehändler

Lieferantenmails klassifizieren, ohne dass sie das Haus verlassen: Ollama am Laptop als Prototyp, später vLLM auf einem Server. Regallücken erkennen: Fotos mit Label Studio beschriften, Modell mit Ultralytics trainieren; der Prototyp davor war [Teachable Machine](teachable-machine.md). Katalogbilder mit neuem Hintergrund: ComfyUI lokal. Ein fertiges Modell für die Stimmung in Kundenbewertungen: auf dem Hugging Face Hub suchen, Model Card und Lizenz lesen. Vor dem Produktivbetrieb der Regalkamera: mit ART prüfen, wie leicht ein Aufkleber sie kippt.

## Trade-offs und Entscheidungsregel

Lokal heißt volle Datenhoheit und begrenzte Modellgröße; eigenes Rechenzentrum heißt Datenhoheit und Betriebsaufwand; gemietet heißt kein Betrieb, dafür Daten beim Anbieter und laufende Kosten. Regel: mit dem lokalen Prototyp beginnen, gemietet ausprobieren, erst bei nachgewiesenem Bedarf in eigene Hardware investieren; die Frage aus Termin 1 bleibt: Welches Problem zwingt uns zu dieser zusätzlichen Komplexität?

## Typische Fehlvorstellungen

- „vLLM ist ein besseres Modell als Ollama.“ Beide führen dieselben Modelle aus; der Unterschied ist Mehrbenutzerbetrieb und Durchsatz.
- „Offen auf Hugging Face heißt frei nutzbar.“ Die Lizenz steht je Modell in der Model Card.
- „Beschriften macht das Modell.“ Labels kommen von Menschen; das ist der teuerste Schritt.

## Selbsttest

1. Ordne zu: Prototyp am Laptop, hundert Mitarbeiter mit Datenhoheit, Modell ohne eigene Grafikkarte ausprobieren.
2. Welches Werkzeug braucht man vor Ultralytics, und warum?
3. Welche Frage aus dem Buch steckt hinter der Spalte „Wo es läuft“?

<details><summary>Lösung</summary>

1. Ollama; vLLM; Inference Providers.
2. Label Studio: Ohne beschriftete Bilder gibt es keine Trainingsdaten.
3. Cloud oder Self-Hosting: Datenhoheit gegen Aufwand gegen Kosten.

</details>

## Frag deinen AI-Agenten

- „Unser Team will ein Sprachmodell für interne Dokumente. Stell mir die Fragen, mit denen ich zwischen Ollama, vLLM und einem Inference Provider entscheide; nenne keine Empfehlung, bevor ich geantwortet habe.“
- „Frag mich die acht Werkzeuge ab: Du nennst eine Aufgabe, ich das Werkzeug und wo es läuft.“

## Verwandt

- Cloud vs. Self-Hosting
- [Teachable Machine](teachable-machine.md)
- [KI-Risiken](ki-risiken.md)
- Datenqualität als Reliability
- [Training und Inferenz](training-und-inferenz.md)

## Quelle und Weiterlesen

- Websites der Werkzeuge, Stand 19.12.2026: ollama.com, github.com/vllm-project/vllm, huggingface.co, huggingface.co/docs/inference-providers, labelstud.io, ultralytics.com, comfy.org, github.com/Trusted-AI/adversarial-robustness-toolbox
- DDIA 2e, Kap. 1 „Cloud Versus Self-Hosting“ S. 12
