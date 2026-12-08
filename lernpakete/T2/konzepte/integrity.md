---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T2
datum: 2026-12-12
datei: konzept
titel: Integrity
lernziele: [L3]
wiki: []
quellen: ["DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571", "DDIA 2e, Kap. 13 „Enforcing Constraints“ S. 566", "DDIA 2e, Kap. 13 „Aiming for Correctness“ S. 561"]
klausurrelevant: true
status: Pflicht
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/konzepte/integrity.md:c35878c5e8c3]
stand: 2026-12-08
version: 1
---
<!-- Auszug aus dem BID-Wiki (konzepte/integrity.md), erzeugt am 2026-12-08 mit build_lernpaket.py. Nicht von Hand ändern. -->

# Integrity

## In einem Satz

Integrity (Integrität) bedeutet, dass Daten unbeschädigt sind: nichts geht verloren, nichts ist doppelt, widersprüchlich oder falsch; eine Verletzung bleibt bestehen, bis jemand sie findet und repariert.

## Warum das wichtig ist

Eine verspätete Zahl ist lästig, eine falsche Zahl ist gefährlich. Fehlt ein Verkauf im Bestand oder wird eine Zahlung doppelt gebucht, korrigiert sich das nie von selbst, und alle daraus abgeleiteten Berichte, Prognosen und Entscheidungen erben den Fehler. Integrity ist deshalb die Eigenschaft, an der man nicht spart.

## Wie es funktioniert

In Architekturen mit Derived Data heißt Integrity: Jedes abgeleitete System enthält genau das, was sich aus dem System of Record ergibt. Das Bemerkenswerte ist, dass sich dies ohne verteilte Transaktionen erreichen lässt. Vier Bausteine:

1. Eine Eingabe wird als ein einziges, unveränderliches Event in ein Log geschrieben; das ist der eine atomare Schritt.
2. Alles Weitere wird durch deterministische Verarbeitung daraus abgeleitet.
3. Eine eindeutige Kennung der Anfrage läuft durch alle Stufen mit; damit lassen sich Wiederholungen erkennen ([Idempotence](idempotence.md), End-to-End Argument).
4. Events bleiben unverändert erhalten, sodass abgeleitete Daten nach einem Fehler neu berechnet werden können (Replay).

Das Bild zeigt eine Überweisung ohne verteilte Transaktion. Die Anfrage wird in das Log des Quellkontos geschrieben. Ein Prozessor für dieses Konto prüft den Kontostand, bucht ab und schreibt zwei Folge-Events in die Logs des Zielkontos und des Gebührenkontos. Deren Prozessoren buchen ein. Jeder Prozessor arbeitet nur mit seinem eigenen Zustand; stürzt einer ab, setzt er an seinem Log fort.

Harte Regeln wie „jede Reservierungsnummer nur einmal“ lassen sich einhalten, indem alle Anfragen, die einander widersprechen könnten, über denselben Schlüssel in dieselbe Partition gelangen und dort der Reihe nach entschieden werden. Viele Geschäftsregeln sind in Wahrheit weicher: Sie dürfen kurz verletzt und nachträglich bereinigt werden, etwa durch Entschuldigung und Gutschrift.

## Am Modehändler

Eine Umlagerung von fünf Wolljacken von Linz nach Graz darf weder Jacken erzeugen noch vernichten. Die Umlagerung wird als ein Event mit eindeutiger Nummer geschrieben. Der Prozessor für Linz zieht fünf ab und erzeugt ein Folge-Event für Graz; der Prozessor für Graz zählt fünf dazu. Fällt Graz zwischendurch aus, ist der Bestand dort einige Minuten zu niedrig (Timeliness), aber nach dem Neustart stimmt die Summe (Integrity).

## Trade-offs und Entscheidungsregel

Strikte Vorabprüfung jeder Regel verlangt Koordination und macht das System langsamer und anfälliger für Stillstand. Nachträgliches Bereinigen ist robuster, kostet aber gelegentlich eine Entschuldigung. Ob dieser Preis vertretbar ist, entscheidet das Geschäft, nicht die Technik. Regel: Integrity immer sichern; Timeliness nach Bedarf; harte Vorabprüfung nur dort, wo ein Fehler nicht rückholbar ist.

## Typische Fehlvorstellungen

- „Integrity braucht verteilte Transaktionen.“ Ein Log, deterministische Ableitung und Idempotenz genügen in vielen Fällen.
- „Jede Geschäftsregel muss sofort erzwungen werden.“ Viele dürfen kurz verletzt und dann korrigiert werden.

## Selbsttest

1. Eine Zahlung wurde wegen einer Wiederholung doppelt gebucht. Timeliness oder Integrity?
2. Nenne zwei Bausteine, mit denen ein Streaming-System Integrity ohne verteilte Transaktion erreicht.
3. Wer entscheidet, ob eine Regel nachträglich bereinigt werden darf?

<details><summary>Lösung</summary>

1. Integrity; Warten behebt den Fehler nicht.
2. Zum Beispiel: Eingabe als ein unveränderliches Event; durchgängige Kennung zur Erkennung von Wiederholungen (weiters deterministische Ableitung, aufbewahrte Events).
3. Das Geschäft, anhand der Kosten einer Entschuldigung.

</details>

## Frag deinen AI-Agenten

- „Erkläre mir an einer Lagerumbuchung, wie Integrity ohne verteilte Transaktion gewahrt bleibt.“
- „Hier sind fünf Geschäftsregeln eines Händlers. Hilf mir zu unterscheiden, welche hart und welche weich sind.“

## Verwandt

- [Timeliness](timeliness.md)
- [Timeliness vs. Integrity](timeliness-vs-integrity.md)
- End-to-End Argument
- [Auditing](auditing.md)
- Exactly-once im Stream

## Quelle und Weiterlesen

- DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571
- DDIA 2e, Kap. 13 „Enforcing Constraints“ S. 566
- DDIA 2e, Kap. 13 „Aiming for Correctness“ S. 561
