---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: konzept
titel: Bias und Diskriminierung
lernziele: [L11]
wiki: []
quellen: ["DDIA 2e, Kap. 14 „Bias and Discrimination“ S. 586"]
klausurrelevant: false
status: Ausblick
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/konzepte/bias-und-diskriminierung.md:da1a07a0a1f7]
stand: 2026-12-20
version: 1
---
<!-- Auszug aus dem BID-Wiki (konzepte/bias-und-diskriminierung.md), erzeugt am 2026-12-20 mit build_lernpaket.py. Nicht von Hand ändern. -->

# Bias und Diskriminierung

## In einem Satz

Bias (systematische Verzerrung) in Daten führt dazu, dass ein daraus gelerntes Modell bestimmte Gruppen benachteiligt; es lernt die Verzerrung nicht nur, sondern verstärkt sie und gibt ihr den Anschein von Objektivität.

## Warum das wichtig ist

Unternehmen haften für Diskriminierung, auch wenn sie unbeabsichtigt aus einem Modell kommt. Merkmale wie Herkunft, Alter, Geschlecht, Behinderung oder Religion sind rechtlich geschützt. Ein Modell, das sie nie gesehen hat, kann trotzdem danach unterscheiden. Das zu erkennen ist Aufgabe derer, die das System verantworten, nicht derer, die es trifft.

## Wie es funktioniert

Drei Wege, auf denen Bias entsteht:

- **Verzerrte Vergangenheit:** Die Daten zeigen, wie früher entschieden wurde. War das unfair, lernt das Modell die Unfairness als Regel.
- **Lückenhafte Erfassung:** Gruppen, die in den Daten kaum vorkommen, werden schlecht vorhergesagt.
- **Proxy-Merkmale (Stellvertreter):** Ein scheinbar neutrales Merkmal hängt eng mit einem geschützten zusammen. Die Postleitzahl verrät oft Einkommen und Herkunft, der Vorname Geschlecht und Alter, die Konfektionsgröße Körpermerkmale.

Das Weglassen des geschützten Merkmals hilft deshalb nicht: Das Modell findet den Stellvertreter. Dazu kommt die Wirkung des Verfahrens: Eine Zahl aus einem Modell wird weniger hinterfragt als das Urteil eines Menschen. Ein treffendes Wort dafür, im Buch nach M. Cegłowski zitiert, lautet: „machine learning is like money laundering for bias“ (DDIA 2e, Kap. 14 „Bias and Discrimination“ S. 586).

Gegenmaßnahmen: Ergebnisse getrennt nach Gruppen auswerten, Merkmale auf Stellvertreterwirkung prüfen, Betroffene einbeziehen, und im Zweifel auf ein Merkmal oder auf die Automatisierung verzichten.

## Am Modehändler

Der Händler will Kundinnen mit Kundenkarte Gutscheine nach „Kundenwert“ zuteilen. Das Modell lernt aus den Umsätzen der letzten Jahre und verwendet unter anderem die Postleitzahl. Ergebnis: Kundinnen aus Stadtteilen mit niedrigerem Einkommen erhalten systematisch kleinere Gutscheine. Niemand hat das beabsichtigt, und die Herkunft steht in keiner Spalte. Ein zweites Beispiel betrifft die Ware: Weil bestimmte Filialen jahrelang kaum große Größen führten, wurden dort auch kaum welche verkauft. Die Prognose schließt daraus „kein Bedarf“ und schreibt die Lücke fort (Feedback Loops).

## Trade-offs und Entscheidungsregel

Mehr Merkmale verbessern meist die Trefferquote und erhöhen zugleich das Risiko von Stellvertretern. Der Verzicht auf ein Merkmal kostet etwas Genauigkeit und gewinnt Vertretbarkeit. Regel: Jedes Merkmal, das eng mit einem geschützten Merkmal zusammenhängt, wie das geschützte Merkmal selbst behandeln; vor dem Einsatz und laufend danach die Ergebnisse je Gruppe vergleichen. Ein AI-Agent, der Texte, Angebote oder Bewertungen erzeugt, bringt den Bias seiner Trainingsdaten mit; auch seine Ausgaben gehören geprüft.

## Typische Fehlvorstellungen

- „Wir verwenden das Geschlecht nicht, also diskriminieren wir nicht.“ Stellvertreter-Merkmale wirken genauso.
- „Daten sind neutral.“ Sie sind das Protokoll früherer Entscheidungen und Umstände.
- „Mehr Daten beseitigen Bias.“ Mehr verzerrte Daten festigen ihn.
- „Bias ist ein Programmierfehler.“ Er steckt in den Daten und in der Wahl des Ziels.

## Selbsttest

1. Was ist ein Proxy-Merkmal? Nenne ein Beispiel.
2. Warum genügt es nicht, geschützte Merkmale aus den Daten zu entfernen?
3. Nenne zwei Gegenmaßnahmen.

<details><summary>Lösung</summary>

1. Ein scheinbar neutrales Merkmal, das eng mit einem geschützten zusammenhängt, etwa die Postleitzahl mit Einkommen und Herkunft.
2. Das Modell erschließt sie aus Stellvertretern.
3. Zum Beispiel: Ergebnisse getrennt nach Gruppen auswerten; Merkmale auf Stellvertreterwirkung prüfen; auf heikle Merkmale verzichten.

</details>

## Frag deinen AI-Agenten

- „Hier ist die Merkmalsliste meines Kundenwert-Modells. Welche Merkmale könnten Stellvertreter für geschützte Merkmale sein?“
- „Erkläre mir an einem Beispiel aus dem Modehandel, wie ein Modell diskriminieren kann, ohne das Merkmal zu kennen.“

## Verwandt

- [Predictive Analytics](predictive-analytics.md)
- Feedback Loops
- Accountability
- Datenminimierung

## Quelle und Weiterlesen

- DDIA 2e, Kap. 14 „Bias and Discrimination“ S. 586
