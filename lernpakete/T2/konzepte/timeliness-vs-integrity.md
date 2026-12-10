---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T2
datum: 2026-12-12
datei: konzept
titel: Timeliness vs. Integrity
lernziele: [L3]
wiki: []
quellen: ["DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571"]
klausurrelevant: true
status: Pflicht
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/vergleiche/timeliness-vs-integrity.md:ca11ad6cf065]
stand: 2026-12-10
version: 1
---
<!-- Auszug aus dem BID-Wiki (vergleiche/timeliness-vs-integrity.md), erzeugt am 2026-12-10 mit build_lernpaket.py. Nicht von Hand ändern. -->

# Timeliness vs. Integrity

## In einem Satz

Timeliness fragt, ob die Daten aktuell sind; Integrity fragt, ob sie richtig sind. Fehlende Aktualität heilt durch Warten, fehlende Richtigkeit nur durch Reparatur.

## Warum das wichtig ist

Das Wort „Konsistenz“ vermischt beide Eigenschaften, und daraus entstehen Fehlentscheidungen: Teams bezahlen teure Koordination, um sofortige Aktualität zu erzwingen, wo sie niemand braucht, oder nehmen stillschweigend falsche Daten hin, weil „eventual consistency eben so ist“. Die Trennung erlaubt eine klare Priorität: Integrity ist nicht verhandelbar, Timeliness ist eine Frage des Bedarfs.

## Wie es funktioniert

| Kriterium | [Timeliness](timeliness.md) | [Integrity](integrity.md) |
|---|---|---|
| Frage | Wie alt ist, was ich sehe? | Stimmt, was ich sehe? |
| Typische Verletzung | Anzeige hinkt Sekunden bis Stunden nach | doppelte Buchung, verlorener Datensatz, Widerspruch |
| Dauer der Verletzung | vorübergehend | dauerhaft |
| Abhilfe | warten oder neu laden | finden und reparieren |
| Folge für Abgeleitetes | keine, sobald aufgeholt | Fehler vererbt sich in alle abgeleiteten Daten |
| Technische Mittel | Streaming, synchrone Verfahren | unveränderliche Events, [Idempotence](idempotence.md), durchgängige Kennungen, [Auditing](auditing.md) |
| Verhandelbar | ja, je Anwendungsfall | nein |

Klassische Transaktionen liefern beides zugleich, aber nur innerhalb eines Systems und um den Preis von Koordination (Transaction). Architekturen mit Event-Log und Derived Data trennen die beiden: Sie sichern Integrity und liefern Timeliness mit kleiner Verzögerung. Das ist für die meisten Geschäftsfälle der bessere Tausch, weil ein Ausfall eines Teilsystems dann nur dessen Aktualität betrifft und nicht alles anhält (Eventual Consistency).

## Am Modehändler

| Situation beim Händler | Welche Eigenschaft | Folge |
|---|---|---|
| Produktseite zeigt 10 Sekunden lang noch 3 statt 2 Stück | Timeliness | behebt sich von selbst |
| Morgen-Dashboard zeigt den Umsatz von vorgestern, weil der Nachtjob hing | Timeliness | nach dem nächsten Lauf richtig |
| Ein Bon wurde nach einem Neustart doppelt in den Bestand eingerechnet | Integrity | bleibt falsch, bis jemand korrigiert |
| Summe der Filialbestände passt nicht zu Wareneingang minus Verkauf | Integrity | Ursache suchen, reparieren |
| Preisänderung ist im Shop schon sichtbar, an der Kasse erst in einer Minute | Timeliness | kurzer Unterschied, vertretbar |

Der Händler legt fest: Die Bestandsanzeige darf einige Sekunden nachhinken. Sie darf nie dauerhaft falsch sein. Deshalb gibt es den nächtlichen Abgleich zwischen Event-Log und Anzeige.

## Trade-offs und Entscheidungsregel

Entscheidungsregel:

1. Integrity immer sichern: Eingaben als unveränderliche Events, Verarbeitung wiederholbar, Wiederholungen erkennbar, regelmäßiger Abgleich.
2. Timeliness je Datenfluss als Zahl festlegen und die einfachste Lösung wählen, die sie erfüllt (Batch vs. Stream).
3. Sofortige Aktualität über Systemgrenzen nur dort erzwingen, wo ein Fehler nicht rückholbar wäre; sonst nachträglich bereinigen und sich entschuldigen.

Mehr Koordination senkt die Zahl der Fälle, in denen man sich für eine Unstimmigkeit entschuldigen muss, und erhöht die Zahl der Fälle, in denen man sich für einen Ausfall entschuldigen muss. Gesucht ist der Punkt, an dem beides zusammen am wenigsten kostet.

## Typische Fehlvorstellungen

- „Eventual Consistency heißt, die Daten sind ungefähr richtig.“ Sie sind verzögert, aber am Ende genau richtig; sonst ist es ein Integritätsfehler.
- „Echtzeit ist ein Qualitätsmerkmal der Daten.“ Sie sagt nichts über Richtigkeit.
- „Wer Streaming einsetzt, verzichtet auf Korrektheit.“ Er verzichtet auf sofortige Aktualität.

## Selbsttest

1. Ordne zu: „Bericht ist einen Tag alt“ und „Zahlung zweimal abgebucht“.
2. Welche der beiden Eigenschaften ist verhandelbar?
3. Was ist der Preis dafür, beide Eigenschaften gleichzeitig über mehrere Systeme zu erzwingen?

<details><summary>Lösung</summary>

1. Timeliness; Integrity.
2. Timeliness, je nach Anwendungsfall.
3. Koordination zwischen den Systemen; fällt eines aus, stehen alle.

</details>

## Frag deinen AI-Agenten

- „Ich schildere dir acht Störfälle. Lass mich je Fall Timeliness oder Integrity zuordnen und korrigiere mich.“
- „Hilf mir, für unsere Datenflüsse die geforderte Aktualität und die nötigen Integritätsprüfungen aufzuschreiben.“

## Verwandt

- [Timeliness](timeliness.md)
- [Integrity](integrity.md)
- [Auditing](auditing.md)
- Eventual Consistency
- Selbsttest Kapitel 13 und 14

## Quelle und Weiterlesen

- DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571
