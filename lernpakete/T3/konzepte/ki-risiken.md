---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: konzept
titel: KI-Risiken
lernziele: [L11]
wiki: []
quellen: ["MIT xPRO: Designing and Building AI Products and Services (executive-ed.xpro.mit.edu), Einheit „AI Cancers“", "Szegedy, C. et al. (2014): Intriguing properties of neural networks. ICLR 2014", "DDIA 2e, Kap. 14 „Bias and Discrimination“ S. 586", "DDIA 2e, Kap. 14 „Feedback Loops“ S. 588"]
klausurrelevant: true
status: Kern
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/konzepte/ki-risiken.md:6de10df522bf]
stand: 2026-12-20
version: 1
---
<!-- Auszug aus dem BID-Wiki (konzepte/ki-risiken.md), erzeugt am 2026-12-20 mit build_lernpaket.py. Nicht von Hand ändern. -->

# KI-Risiken

## In einem Satz

KI-Risiken sind die fünf Arten, auf die ein Modell im Betrieb versagt, obwohl es im Test gut aussah: schlechte Generalisierung, Bias, fehlende Erklärbarkeit, unbeabsichtigtes Verhalten und gezielte Täuschung (Adversarial Attacks).

## Warum das wichtig ist

Ein Modell, das 95 Prozent der Testbilder richtig erkennt, kann in der Filiale trotzdem versagen: anderes Licht, andere Regale, ein Aufkleber am Schild. Wer ein KI-System verantwortet, haftet für seine Entscheidungen, auch für die falschen (Accountability). Die vierte Stufe des [MIT-Vorgehensmodells](mit-vorgehensmodell.md) verlangt deshalb eine Risikoliste mit Gegenmaßnahmen, bevor das System produktiv geht.

## Wie es funktioniert

| Risiko | Was passiert | Gegenmaßnahme |
|---|---|---|
| Modell generalisiert schlecht | Es hat die Trainingsbeispiele auswendig gelernt und scheitert an Neuem | Testdaten strikt trennen, Vielfalt in den Trainingsdaten, im Betrieb messen |
| Bias | Verzerrte Daten führen zu Entscheidungen, die Gruppen benachteiligen, mit dem Anschein von Objektivität | Daten auf Lücken prüfen, Fehler je Gruppe getrennt messen ([Bias und Diskriminierung](bias-und-diskriminierung.md)) |
| Fehlende Erklärbarkeit (Explainability) | Niemand kann sagen, warum das Modell so entschieden hat | einfachere Modelle, Erklärwerkzeuge, Mensch entscheidet im Zweifel |
| Unbeabsichtigtes Verhalten | Das Modell optimiert die Metrik auf eine Weise, die niemand wollte, oder verändert, was es vorhersagt (Feedback Loops) | Metrik gegen Nebenwirkungen prüfen, Monitoring, Abbruchkriterien |
| Adversarial Attacks | gezielt veränderte Eingaben kippen das Resultat: unsichtbares Rauschen im Bild, ein Aufkleber am Stoppschild; bei Sprachmodellen versteckte Anweisungen in Dokumenten (Prompt Injection) | Robustheit testen (etwa mit der Adversarial Robustness Toolbox), Eingaben prüfen, Rechte des Agenten begrenzen |

Szegedy und Kollegen zeigten 2014, dass winzige, für Menschen unsichtbare Änderungen ein Bildmodell sicher in die Irre führen. Seitdem gilt: Ein Modell im Test zu messen reicht nicht, man muss es auch angreifen.

## Am Modehändler

Generalisierung: Die Prognose wurde auf zwölf Filialen trainiert und soll für eine neue Filiale in einer anderen Stadt rechnen; der Fehler in Stück steigt, bis genug eigene Daten da sind. Bias: Kürzt das Modell seit Monaten die Bestellung einer Filiale, weil dort wenig verkauft wurde, dann bleibt dort wenig zu kaufen; die Vorhersage erfüllt sich selbst. Erklärbarkeit: Die Filialleitung fragt, warum sie morgen 20 Stück weniger bekommt. Adversarial: Die Regalkamera meldet „voll“, weil jemand ein Foto vor die Linse hält; der Einkaufsagent liest eine Lieferantenmail, in der eine versteckte Zeile ihn anweist, die Bestellung zu verdoppeln.

## Trade-offs und Entscheidungsregel

Jede Gegenmaßnahme kostet Zeit oder Modellgüte: Ein einfacheres Modell ist erklärbarer und oft etwas schlechter; Monitoring braucht Betrieb. Regel: Je größer der Schaden einer falschen Entscheidung und je weniger ein Mensch dazwischen steht, desto mehr der fünf Risiken müssen vor dem Produktivbetrieb geprüft und gemildert sein. Entscheidungen über Menschen (Kredit, Bewerbung) brauchen immer einen Menschen im Prozess ([Predictive Analytics](predictive-analytics.md)).

## Typische Fehlvorstellungen

- „Gute Testwerte, also sicher.“ Der Test kennt weder das neue Licht noch den Angreifer.
- „Bias kommt vom Modell.“ Er kommt aus den Daten; das Modell macht ihn nur systematisch.
- „Prompt Injection betrifft nur Chatbots.“ Jeder Agent, der fremde Dokumente liest und danach handelt, ist betroffen.

## Selbsttest

1. Nenne die fünf KI-Risiken.
2. Ein Teachable-Machine-Modell erkennt die Tasse nur vor der weißen Wand. Welches Risiko, welche Maßnahme?
3. Warum ist eine Prognose, die seit Monaten eine Filiale kürzt, ein Risiko und nicht nur ein Fehler?

<details><summary>Lösung</summary>

1. Schlechte Generalisierung, Bias, fehlende Erklärbarkeit, unbeabsichtigtes Verhalten, Adversarial Attacks.
2. Schlechte Generalisierung; Trainingsbilder mit verschiedenen Hintergründen, Licht und Abständen aufnehmen, dann mit neuen Bildern testen.
3. Weil die Vorhersage das Verhalten erzeugt, das sie vorhersagt (Rückkopplung), und weil sie eine Filiale systematisch benachteiligt (Bias).

</details>

## Frag deinen AI-Agenten

- „Hier ist mein KI-Anwendungsfall ohne Firmendaten: {Text}. Geh mit mir die fünf KI-Risiken durch und frag mich je Risiko, ob und wie es bei mir auftreten kann. Schlag keine Maßnahmen vor, bevor ich eine genannt habe.“
- „Erkläre mir Prompt Injection an einem Einkaufsagenten, der Lieferantenmails liest, und frag mich dann, welche Rechte so ein Agent haben darf.“

## Verwandt

- [MIT-Vorgehensmodell](mit-vorgehensmodell.md)
- [Bias und Diskriminierung](bias-und-diskriminierung.md)
- Feedback Loops
- [Predictive Analytics](predictive-analytics.md)
- [KI-Werkzeuge in der Praxis](ki-werkzeuge.md)

## Quelle und Weiterlesen

- MIT xPRO: Designing and Building AI Products and Services (executive-ed.xpro.mit.edu), Einheit „AI Cancers“
- Szegedy, C. et al. (2014): Intriguing properties of neural networks. ICLR 2014
- Adversarial Robustness Toolbox (ART), github.com/Trusted-AI/adversarial-robustness-toolbox (Stand 19.12.2026)
- DDIA 2e, Kap. 14 „Bias and Discrimination“ S. 586; DDIA 2e, Kap. 14 „Feedback Loops“ S. 588
