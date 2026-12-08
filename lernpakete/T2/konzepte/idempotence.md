---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T2
datum: 2026-12-12
datei: konzept
titel: Idempotence
lernziele: [L3]
wiki: []
quellen: ["DDIA 2e, Kap. 8 „Exactly-Once Message Processing Revisited“ S. 334"]
klausurrelevant: false
status: Ausblick
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/konzepte/idempotence.md:8bb01754d6cc]
stand: 2026-12-08
version: 1
---
<!-- Auszug aus dem BID-Wiki (konzepte/idempotence.md), erzeugt am 2026-12-08 mit build_lernpaket.py. Nicht von Hand ändern. -->

# Idempotence

## In einem Satz
Eine Operation ist idempotent, wenn es keinen Unterschied macht, ob sie einmal oder mehrmals ausgeführt wird: Das Ergebnis ist dasselbe.

## Warum das wichtig ist
In verteilten Systemen ist Wiederholen die einzige Antwort auf Unsicherheit: Bleibt eine Bestätigung aus, weiß der Absender nicht, ob die Anfrage ankam (Timeout). Wiederholt er nicht, geht vielleicht etwas verloren; wiederholt er, passiert es vielleicht doppelt. Idempotente Operationen lösen dieses Dilemma: Man darf beliebig oft wiederholen. Damit ersetzt eine einfache Eigenschaft in vielen Fällen schwere Koordinationsprotokolle.

## Wie es funktioniert
Manche Operationen sind von Natur aus idempotent („setze Status auf bezahlt“, „lösche Eintrag 17“). Andere sind es nicht („verringere Bestand um 1“, „buche 50 Euro ab“). Diese macht man idempotent, indem man Wiederholungen erkennt:

1. Jede Anfrage oder Nachricht bekommt eine eindeutige ID, die der Absender vergibt und bei Wiederholungen beibehält.
2. Der Empfänger speichert die IDs der bereits verarbeiteten Anfragen.
3. Wichtig: Er speichert die ID in derselben Transaction, in der er die eigentliche Änderung vornimmt. Dann sind Wirkung und Vermerk immer zusammen da oder zusammen nicht da.
4. Kommt eine ID zum zweiten Mal, wird nichts mehr geändert und nur der Erfolg bestätigt.

## Am Modehändler
Eine Kasse meldet „Verkauf, Artikel 4711, 1 Stück“ an die Zentrale. Die Antwort bleibt aus, die Kasse sendet erneut. Ohne Vorkehrung sinkt der Bestand um zwei, und „noch 2 Stück in Graz“ wird zu „ausverkauft“, obwohl noch eines da ist. Mit Vorkehrung trägt jeder Verkauf die Bonnummer als ID. Die Zentrale verringert den Bestand und trägt die Bonnummer in eine Tabelle verarbeiteter Bons ein, beides in einer Transaktion. Die zweite Nachricht findet die Bonnummer vor und ändert nichts. Dasselbe schützt die Kundin im Onlineshop, die ungeduldig zweimal auf „Kaufen“ klickt.

## Trade-offs und Entscheidungsregel
- Jede Schnittstelle, die über ein Netz aufgerufen und bei Fehlern wiederholt wird, braucht idempotente Operationen. Das ist fast jede.
- Kosten: IDs vergeben, speichern und irgendwann aufräumen; die ID muss vom Absender kommen, nicht vom Empfänger.
- Grenze: Wirkungen in fremden Systemen ohne eigene Duplikaterkennung (E-Mail-Versand) bleiben doppelt möglich.
- Gegenüber Two-Phase Commit ist Idempotence die leichtere Lösung, wenn es genügt, dass die Wirkung nach einiger Zeit genau einmal eingetreten ist (Vergleich).

## Typische Fehlvorstellungen
- „Idempotent heißt, die Operation ändert nichts.“ Sie ändert beim ersten Mal etwas, bei Wiederholung nichts mehr.
- „Die ID kann der Server beim Empfang vergeben.“ Dann bekäme die Wiederholung eine neue ID und würde nicht erkannt.
- „Erst ändern, dann ID merken, das reicht.“ Stürzt das System dazwischen ab, wird doppelt verarbeitet; beides gehört in eine Transaktion.

## Selbsttest
1. Richtig oder falsch: „Bestand um 1 verringern“ ist idempotent.
2. Warum muss die ID in derselben Transaktion gespeichert werden wie die Änderung?
3. Wer vergibt die ID?

<details><summary>Lösung</summary>

1. Falsch; jede Wiederholung verringert erneut.
2. Sonst kann nach einem Absturz die Änderung ohne Vermerk (doppelte Verarbeitung) oder der Vermerk ohne Änderung (verlorene Verarbeitung) übrig bleiben.
3. Der Absender, und er verwendet sie bei jeder Wiederholung wieder.

</details>

## Frag deinen AI-Agenten
- „Nenne mir zehn Operationen eines Shops und lass mich sagen, welche idempotent sind.“
- „Mein Entwurf: Die Zentrale vergibt beim Empfang eine laufende Nummer. Prüfe meine Begründung.“
- „Erkläre mir den Doppelklick auf ‚Kaufen‘ und wie man ihn entschärft.“

## Verwandt
Exactly-once, 2PC vs. Idempotenz, Timeout, Stream Processing, [Fault Tolerance](fault-tolerance.md)

## Quelle und Weiterlesen
- DDIA 2e, Kap. 8 „Exactly-Once Message Processing Revisited“ S. 334
