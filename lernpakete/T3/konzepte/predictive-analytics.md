---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: konzept
titel: Predictive Analytics
lernziele: [L11]
wiki: []
quellen: ["DDIA 2e, Kap. 14 „Doing the Right Thing“ S. 585", "DDIA 2e, Kap. 14 „Predictive Analytics“ S. 586"]
klausurrelevant: false
status: Ausblick
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/konzepte/predictive-analytics.md:415fbea4e694]
stand: 2026-12-20
version: 1
---
<!-- Auszug aus dem BID-Wiki (konzepte/predictive-analytics.md), erzeugt am 2026-12-20 mit build_lernpaket.py. Nicht von Hand ändern. -->

# Predictive Analytics

## In einem Satz

Predictive Analytics (vorhersagende Analyse) nutzt Daten der Vergangenheit, um künftiges Verhalten oder künftige Ereignisse vorherzusagen; ethisch heikel wird sie, sobald die Vorhersage direkt über einzelne Menschen entscheidet.

## Warum das wichtig ist

Dieselbe Technik steckt in der Wetterprognose und in der Kreditentscheidung, aber die Folgen sind verschieden. Eine falsche Absatzprognose kostet Geld. Eine falsche Vorhersage über eine Person kann ihr Kredit, Wohnung, Arbeit oder Versicherung verwehren. Wer solche Systeme baut oder beauftragt, trägt Verantwortung für diese Folgen.

## Wie es funktioniert

Ein Vorhersagemodell lernt aus vielen Fällen, welche Merkmale mit welchem Ausgang einhergingen, und wendet das auf neue Fälle an ([ML als Batch](ml-als-batch.md)). Drei Eigenschaften machen Vorhersagen über Menschen problematisch:

- **Sie sind Wahrscheinlichkeiten.** Auch ein gutes Modell irrt im Einzelfall. Bei Tausenden Entscheidungen trifft der Irrtum sicher jemanden.
- **Sie schließen von der Gruppe auf den Einzelnen.** Gefragt wird nicht „Wie hast du dich verhalten?“, sondern „Wie haben sich Menschen verhalten, die dir ähneln?“.
- **Sie summieren sich.** Viele automatisierte Ablehnungen bei verschiedenen Stellen können eine Person dauerhaft ausschließen, ohne dass je ein Mensch den Fall geprüft oder ein Vorwurf bewiesen wurde.

Daraus ergeben sich die Folgefragen: Woher kommen Verzerrungen ([Bias und Diskriminierung](bias-und-diskriminierung.md)), wer steht für Fehler ein (Accountability), und verändert die Vorhersage das, was sie vorhersagt (Feedback Loops)? Die DSGVO gibt Betroffenen bei ausschließlich automatisierten Entscheidungen mit erheblicher Wirkung eigene Rechte (DSGVO-Grundsätze).

## Am Modehändler

Drei Vorhersagen beim Händler, mit steigender Brisanz:

| Vorhersage | Betrifft | Folge eines Irrtums |
|---|---|---|
| Absatz je Artikel und Filiale | Ware | zu viel oder zu wenig Bestand |
| Kaufempfehlung im Shop | Kundin, indirekt | unpassender Vorschlag |
| Retouren- oder Betrugsscore je Kundenkarte | Person, direkt | Kauf auf Rechnung gesperrt, Konto gekündigt |

Der Betrugsscore entscheidet über eine Person: Wer häufig bestellt und viel zurückschickt, weil Größen unterschiedlich ausfallen, sieht für das Modell aus wie ein Betrüger. Bekommt diese Kundin nur noch Vorkasse angeboten, ohne Begründung und ohne Einspruchsweg, hat der Händler ein Problem geschaffen, das er nicht bemerkt, weil die Kundin einfach wegbleibt.

## Trade-offs und Entscheidungsregel

Automatisierte Vorhersagen sparen Arbeit und sind oft gleichmäßiger als menschliche Einzelurteile. Sie kosten Erklärbarkeit und skalieren Fehler. Regel in drei Fragen: Entscheidet die Vorhersage über einen Menschen? Wie schwer wiegt ein Irrtum für ihn? Kann er die Entscheidung erfahren, verstehen und anfechten? Je schwerer die Folge, desto eher gehört ein Mensch in die Entscheidung. Das gilt verstärkt, wenn ein AI-Agent die Vorhersage nicht nur berechnet, sondern selbst danach handelt, etwa Bestellungen storniert.

## Typische Fehlvorstellungen

- „Der Algorithmus ist objektiv.“ Er gibt wieder, was in den Daten steckt, samt aller Verzerrungen.
- „Hohe Trefferquote heißt fair.“ Die Fehler können sich auf eine Gruppe konzentrieren.

## Selbsttest

1. Warum ist eine Absatzprognose ethisch anders zu beurteilen als ein Betrugsscore?
2. Was bedeutet es, dass Vorhersagen „von der Gruppe auf den Einzelnen“ schließen?
3. Nenne die drei Prüffragen vor dem Einsatz einer Vorhersage über Menschen.

<details><summary>Lösung</summary>

1. Die eine betrifft Ware, der andere entscheidet direkt über eine Person und kann sie ausschließen.
2. Die Person wird nach dem Verhalten ähnlicher Personen beurteilt, nicht nach ihrem eigenen.
3. Entscheidet sie über einen Menschen? Wie schwer wiegt ein Irrtum? Kann die Person die Entscheidung erfahren, verstehen und anfechten?

</details>

## Frag deinen AI-Agenten

- „Ich plane einen Retourenscore je Kundin. Stelle mir kritische Fragen aus Sicht einer betroffenen Kundin.“
- „Ordne diese acht Vorhersagen eines Handelsunternehmens nach ihrer Wirkung auf einzelne Menschen und begründe.“

## Verwandt

- Wegweiser Kapitel 14
- [Bias und Diskriminierung](bias-und-diskriminierung.md)
- Accountability
- Feedback Loops
- [ML als Batch](ml-als-batch.md)

## Quelle und Weiterlesen

- DDIA 2e, Kap. 14 „Doing the Right Thing“ S. 585
- DDIA 2e, Kap. 14 „Predictive Analytics“ S. 586
