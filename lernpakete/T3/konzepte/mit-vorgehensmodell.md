---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T3
datum: 2026-12-19
datei: konzept
titel: MIT-Vorgehensmodell
lernziele: [L11]
wiki: []
quellen: ["MIT xPRO: Designing and Building AI Products and Services (executive-ed.xpro.mit.edu)", "Hax, A. C. (2010): The Delta Model. Reinventing Your Business Strategy. Springer; Kurzfassung MIT Sloan „Ideas Made to Matter“ (mitsloan.mit.edu)", "DDIA 2e, Kap. 2 „Describing Performance“ S. 37"]
klausurrelevant: true
status: Pflicht
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/konzepte/mit-vorgehensmodell.md:38bf1f8e9ca0]
stand: 2026-12-20
version: 1
---
<!-- Auszug aus dem BID-Wiki (konzepte/mit-vorgehensmodell.md), erzeugt am 2026-12-20 mit build_lernpaket.py. Nicht von Hand ändern. -->

# MIT-Vorgehensmodell

## In einem Satz

Das MIT-Vorgehensmodell führt in vier Stufen vom Bedarf zur KI-Lösung: Intelligenz (welches Verhalten, gemessen woran, in welchem Umfang), Geschäftsprozess (welcher Ablauf ändert sich wie), KI-Technologie (welches Modell, welche Daten) und Implementieren (wie bauen, welche Risiken).

## Warum das wichtig ist

Die meisten gescheiterten KI-Projekte begannen mit der Technik: „Wir brauchen ein Sprachmodell“, und erst danach wurde ein Problem gesucht (Technology First). Das Modell aus dem MIT-Kurs „Designing and Building AI Products and Services“ dreht die Reihenfolge um (Needs First): Erst steht fest, welches Verhalten das System zeigen soll und woran man misst, ob es das tut; die Technologie kommt an dritter Stelle, weil sie sich monatlich ändert. Für Entscheider ist das Modell eine Checkliste, die man vor dem ersten Euro durchgeht.

## Wie es funktioniert

| Stufe | Leitfragen | Ergebnis |
|---|---|---|
| 1 Intelligenz | Welches intelligente Verhalten soll das System zeigen? Woran messen wir es (Leistungsmetrik, Schwelle, Vergleichsgröße)? Welchen Umfang (Scope) hat der Anwendungsfall? | ein Satz Verhalten, eine Metrik mit Zielwert, ein Scope |
| 2 Geschäftsprozess | Strategisch: Welche Rolle spielt KI für den Vorteil des Unternehmens (nach dem Delta-Modell von Hax: bestes Produkt, beste Kundenlösung, System Lock-in)? Operativ: Welcher Prozess wird verändert, mit welchem messbaren Ziel, mit welchen Nebenbedingungen (Datenschutz, Schulung), und wie sieht der Prozess mit KI aus? | Prozessbeschreibung vorher und nachher mit Zielwert |
| 3 KI-Technologie | Welche Technologie (vortrainiert oder selbst trainiert, klassisches ML oder Deep Learning) und welche Datenstrategie (woher die Daten, wie Qualität sichern, Lebenszyklus)? | begründete Wahl, auch als Hypothese |
| 4 Implementieren | Entwicklungsplan wie bei moderner Software (Daten-Repository, Experimente, Hardware, Budget); welche KI-Risiken drohen und wie werden sie gemildert? | Plan und Risikoliste |

Die Leistungsmetrik der Stufe 1 ist dasselbe wie eine nichtfunktionale Anforderung aus Kapitel 2 des Buches: eine Zahl mit Zielwert, an der man das System misst (Kapitel 2: Nonfunctional Requirements). Stufe 1 ist die schwerste: Verhalten benennen, ohne das Wort KI zu verwenden, und eine Metrik finden, die zum Anwendungsfall passt. Die Problemklasse ([Problemklassen der KI](problemklassen-der-ki.md)) gehört zu Stufe 1 und 3 zugleich: Sie folgt aus dem Verhalten und bestimmt die Technologie.

## Am Modehändler

Stufe 1: Verhalten „eine Stückzahl je Filiale und Variante für morgen, fertig um 6 Uhr“; Metrik Fehler in Stück, besser als die Baseline „wie vor einer Woche“; Scope zunächst die zwölf Filialen des Übungsdatensatzes, danach alle 42. Stufe 2: strategisch beste Kundenlösung (weniger leere Regale); operativ der Bestellprozess der Filialen, Ziel weniger Fehlmengen bei gleichem Bestand, Nebenbedingung: keine Kundendaten nötig. Stufe 3: klassisches ML, selbst trainiert, kleine Daten; Datenstrategie Umsatzzeilen je Tag mit den Prüfregeln aus Termin 2 (Datenqualität als Reliability). Stufe 4: nächtlicher Batch ([ML als Batch](ml-als-batch.md)), Risiken auf [KI-Risiken](ki-risiken.md).

## Trade-offs und Entscheidungsregel

Die Stufen 1 und 2 kosten Gespräche mit Fachleuten, keine Technik; das fühlt sich langsam an und spart die teuersten Fehler. Regel: Kein Prototyp, bevor Verhalten und Metrik in je einem Satz stehen. Wenn Stufe 1 ergibt, dass wenige klare Regeln das Verhalten erzeugen, ist es kein KI-Projekt ([KI-Modell](ki-modell.md)).

## Typische Fehlvorstellungen

- „Technologie zuerst, dann sehen wir, was geht.“ Das ist Technology First.
- „Die Metrik legen wir fest, wenn das Modell läuft.“ Dann misst man, was das Modell kann, nicht was das Geschäft braucht.
- „Das Workbook füllt man einmal aus.“ Es ist eine Arbeitsgrundlage, die mit jedem Gespräch genauer wird; offene Fragen gehören hinein.

## Selbsttest

1. Nenne die vier Stufen in der richtigen Reihenfolge.
2. Welche drei Fragen beantwortet Stufe 1?
3. Ein Team startet mit „Wir evaluieren drei Sprachmodelle“. Welche Stufe fehlt, und was wäre der erste Satz, den es schreiben müsste?

<details><summary>Lösung</summary>

1. Intelligenz, Geschäftsprozess, KI-Technologie, Implementieren.
2. Verhalten, Leistungsmetrik, Scope.
3. Stufe 1 (und 2): „Das System soll … tun, gemessen an …, für den Anwendungsfall …“; erst dann die Technologie.

</details>

## Frag deinen AI-Agenten

- „Ich nenne dir einen KI-Anwendungsfall aus meinem Umfeld ohne Firmendaten. Stell mir die Fragen der Stufe 1, bis Verhalten, Metrik und Scope je in einem Satz stehen; schlag mir nichts vor.“
- „Hier ist mein Workbook Stufe 2 für die Absatzprognose: {Text}. Prüfe, ob der Zielwert messbar ist und ob eine Nebenbedingung fehlt. Nenne nur Lücken, keine Lösungen.“

## Verwandt

- [Problemklassen der KI](problemklassen-der-ki.md)
- [KI-Risiken](ki-risiken.md)
- [KI-Modell](ki-modell.md)
- Entscheidungskette
- Kapitel 2: Nonfunctional Requirements

## Quelle und Weiterlesen

- MIT xPRO: Designing and Building AI Products and Services (executive-ed.xpro.mit.edu), die vier Stufen Intelligence, Business Process, AI Technology, Tinkering
- Hax, A. C. (2010): The Delta Model. Reinventing Your Business Strategy. Springer; Kurzfassung bei MIT Sloan „Ideas Made to Matter“ (mitsloan.mit.edu)
- DDIA 2e, Kap. 2 „Describing Performance“ S. 37 (Metriken als Anforderung)
