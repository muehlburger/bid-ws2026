---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T2
datum: 2026-12-12
datei: konzept
titel: Auditing
lernziele: [L3]
wiki: []
quellen: ["DDIA 2e, Kap. 13 „Trust, but Verify“ S. 575"]
klausurrelevant: false
status: Ausblick
sprache: de-AT
erzeugt: true
erzeugt_aus: [wiki/konzepte/auditing.md:7f6e34ed3521]
stand: 2026-12-08
version: 1
---
<!-- Auszug aus dem BID-Wiki (konzepte/auditing.md), erzeugt am 2026-12-08 mit build_lernpaket.py. Nicht von Hand ändern. -->

# Auditing

## In einem Satz

Auditing (Prüfen der Datenintegrität) heißt, regelmäßig nachzurechnen, ob die Daten in einem System tatsächlich vorhanden, unbeschädigt und zueinander stimmig sind, statt sich auf die Zusagen von Hardware, Software und Anbietern zu verlassen.

## Warum das wichtig ist

Jede Garantie beruht auf Annahmen: Die Platte verfälscht nichts, die Datenbank hat keinen Fehler, der eigene Code rechnet richtig. Bei großen Datenmengen und langer Laufzeit trifft irgendwann eine dieser Annahmen nicht zu. Wer nicht prüft, erfährt es von der Kundin oder der Steuerprüfung. Auditing macht Fehler früh sichtbar, solange sie noch klein und reparierbar sind; es ist die technische Seite von Rechenschaft (Accountability).

## Wie es funktioniert

Fehlerquellen reichen von seltenen Hardwarefehlern über Fehler in Datenbanken bis zu den häufigsten: Fehlern im eigenen Anwendungscode. Transaktionen schützen davor nicht, denn sie speichern auch falsche Daten zuverlässig. Bausteine einer prüfbaren Architektur:

- **Unveränderliche Events als Quelle:** Wenn das Log festhält, was geschah, ist jeder abgeleitete Stand nachrechenbar (Event, Derived Data).
- **Deterministische Ableitung:** Dieselbe Eingabe mit demselben Code ergibt dasselbe Ergebnis; ein zweiter Lauf kann den ersten bestätigen (Replay).
- **Abgleich (Reconciliation):** Kennzahlen zweier unabhängiger Wege werden verglichen, etwa Summe der Events gegen Stand der Sicht.
- **Ende-zu-Ende-Prüfung:** Geprüft wird über die ganze Kette, nicht nur jede Stufe für sich (End-to-End Argument).
- **Prüfsummen und verkettete Hashes:** Sie zeigen, ob Daten nachträglich verändert wurden.
- **Backups zurückspielen:** Ein Backup, das nie testweise wiederhergestellt wurde, ist eine Hoffnung.

## Am Modehändler

Jede Nacht läuft beim Händler ein Abgleich für jede Filiale: Anfangsbestand plus Wareneingänge minus Verkäufe plus Retouren laut Event-Log muss dem Stand der Bestandsanzeige entsprechen. Weicht Graz um drei Stück ab, entsteht ein Hinweis für das Datenteam, lange bevor eine Kundin vergeblich in die Filiale fährt. Die jährliche Inventur ist der Abgleich mit der Wirklichkeit; zeigt sie Differenzen, die das Log nicht erklärt, handelt es sich um Schwund oder um nicht erfasste Vorgänge. Zusätzlich vergleicht ein Job die Tagessumme der Bons aus den Kassen mit der Summe im Data Warehouse.

## Trade-offs und Entscheidungsregel

Auditing kostet Rechenzeit, Speicher für die aufbewahrten Events und Arbeitszeit für die Klärung von Abweichungen. Dem steht gegenüber, dass unentdeckte Fehler mit der Zeit teurer werden. Die Aufbewahrung von Events steht in Spannung zur Löschpflicht für personenbezogene Daten (DSGVO-Grundsätze). Regel: Für jede wichtige abgeleitete Zahl mindestens einen unabhängigen Abgleich einrichten; je mehr an einer Zahl hängt, desto häufiger prüfen.

## Typische Fehlvorstellungen

- „Die Datenbank ist ACID, also stimmen die Daten.“ Sie speichert zuverlässig, was die Anwendung ihr gibt, auch Falsches.
- „Der Cloud-Anbieter garantiert Haltbarkeit.“ Sicher ist man erst, wenn man gelesen und verglichen hat.
- „Auditing ist Sache der Revision.“ Es ist eine laufende technische Aufgabe.

## Selbsttest

1. Warum schützt eine Transaktion nicht vor Fehlern im Anwendungscode?
2. Was vergleicht ein Abgleich typischerweise?
3. Wie macht ein unveränderliches Event-Log Systeme prüfbar?

<details><summary>Lösung</summary>

1. Sie sichert, dass geschrieben wird, was die Anwendung verlangt; ob das inhaltlich richtig ist, prüft sie nicht.
2. Zwei unabhängig ermittelte Werte derselben Größe, etwa Summe der Events und Stand der Sicht.
3. Jeder abgeleitete Stand lässt sich aus dem Log neu berechnen und mit dem gespeicherten vergleichen.

</details>

## Frag deinen AI-Agenten

- „Schlage mir drei Abgleiche vor, mit denen ein Händler seine Bestandsanzeige laufend prüfen kann.“
- „Ich vertraue darauf, dass unser Cloud-Speicher nichts verliert. Welche Prüfungen sollte ich trotzdem einrichten?“

## Verwandt

- [Integrity](integrity.md)
- End-to-End Argument
- Accountability
- Replay
- [Fault Tolerance](fault-tolerance.md)

## Quelle und Weiterlesen

- DDIA 2e, Kap. 13 „Trust, but Verify“ S. 575
