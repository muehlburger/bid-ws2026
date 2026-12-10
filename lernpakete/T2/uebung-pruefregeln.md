---
lv: "Big Data (BID), FH CAMPUS 02, WS 2026/27"
termin: T2
datum: 2026-12-12
datei: uebung
titel: "Übung zu T2: Drei Prüfregeln als Code"
lernziele: [L3]
wiki: [konzepte/datenqualitaet-als-reliability.md, konzepte/timeliness.md, konzepte/integrity.md, konzepte/etl-als-batch.md]
quellen: ["DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571", "DDIA 2e, Kap. 11 „Extract–Transform–Load“ S. 476", "DDIA 2e, Kap. 13 „Trust, but Verify“ S. 575"]
klausurrelevant: true
sprache: de-AT
erzeugt: false
stand: 2026-12-08
version: 1
---

# Übung zu T2: Drei Prüfregeln als Code

## Worum es geht

Die Live-Demo aus Input 2, zum Nachmachen: drei Prüfregeln der nächtlichen Pipeline als je eine Codezelle. Im Termin lief die Demo auf dem Rohdatensatz; hier läuft sie zuerst auf dem sauberen Datensatz aus diesem Repo, und du siehst, wie eine Prüfregel aussieht, wenn alles in Ordnung ist. Die Zahlen des Rohdatensatzes aus der Demo stehen in der Papierfassung. Buchthema: Prüfungen gespeicherter Daten im Transform-Schritt einer Batch-Strecke (DDIA 2e, Kap. 11 „Extract–Transform–Load“ S. 476; DDIA 2e, Kap. 13 „Trust, but Verify“ S. 575) und die Frage, welche Fehler ein späterer Lauf heilt und welche nicht (DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571). Lernziel L3: Prüfregel formulieren, spätere Lieferung einordnen, Urteil ableiten. Dauer: rund 30 Minuten einschließlich Reflexion. Syntax ist nicht klausurrelevant; die Prüfregel in einem Satz und ihre Deutung schon.

## Was du brauchst

Nur einen Browser und ein Google-Konto für Colab. Öffne das Notebook NB1 Teil A über den Startlink https://colab.research.google.com/github/muehlburger/bid-ws2026/blob/main/notebooks/BID_NB1_TeilA.ipynb, führe die Zellen 1 und 2 aus (sie laden `data/clean/variantenumsatz.parquet` und legen die Spalte `date` an) und füge am Ende drei neue Codezellen ein (Menü „Einfügen“, „Codezelle“). Wer kein Colab nutzen will oder kann, arbeitet mit der Papierfassung unten und hat davon keinen Nachteil.

Optional auf dem Rohdatensatz (`data/raw/Variantenumsatz.csv.gz` im Repo, auch in Moodle, Abschnitt T2): statt Zelle 1 diese Zeilen ausführen; die Spalte `date` entsteht dann erst in Schritt 2. Oder du öffnest gleich das Demo-Notebook der Live-Demo: https://colab.research.google.com/github/muehlburger/bid-ws2026/blob/main/notebooks/BID_T2_Demo_Rohdaten.ipynb

```python
url = "https://raw.githubusercontent.com/muehlburger/bid-ws2026/main/data/raw/Variantenumsatz.csv.gz"
df = pd.read_csv(url, sep=";", decimal=",", dtype={"date_bestand_ums": str})
```

## Phase 1 (ohne Agent): Vorhersage

Schreibe vor dem Start drei Vorhersagen auf Papier:

1. Wie viele doppelte Zeilen (gleiches Datum, gleiche Variante, gleiche Filiale) erwartest du im sauberen Datensatz, und wie viele im Rohdatensatz: 0, 100, 1.000 oder 10.000?
2. In welcher Reihenfolge müssen die Prüfregeln „Datumsformat“ und „Duplikate“ laufen, und warum?
3. Wie zählst du „Tage ohne Zeile je Filiale“, ohne dass jede Filiale die Sonntage als Lücke meldet?

## Phase 2 (mit Agent): Schritte

Der Agent darf die Befehle erklären (Prompt E4 aus [prompts.md](prompts.md)); der Code steht vollständig hier. Die Deutung schreibst du selbst.

**Schritt 1: Duplikate.** Prüfregel: Der Schlüssel Datum, Variante, Filiale darf nur einmal vorkommen.

```python
KEY = ["date_bestand_ums", "variantennummer8", "filialnummer3"]
print("Exact duplicates:", int(df.duplicated().sum()))
print("Key duplicates:", int(df.duplicated(subset=KEY).sum()))
```

Erwartete Ausgabe auf dem sauberen Datensatz: `Exact duplicates: 0` und `Key duplicates: 0`. Je Tag gibt es eine Zeile je Variante und Filiale, regulär oder Aktion, nie beide; deshalb gehört das Aktionskennzeichen nicht in den Schlüssel.

**Schritt 2: Datumsformate, dann noch einmal Duplikate.** Prüfregel: Jede Zeile muss als ISO-Datum (JJJJ-MM-TT) lesbar sein. Danach wird explizit normalisiert, mit zwei bekannten Formaten, ohne Raten von Tag und Monat.

```python
s = df["date_bestand_ums"].astype(str)
iso = s.str.match(r"^\d{4}-\d{2}-\d{2}$")
dmy = s.str.match(r"^\d{2}\.\d{2}\.\d{4}$")
print("ISO:", int(iso.sum()), "| DMY:", int(dmy.sum()), "| other:", int((~iso & ~dmy).sum()))
df["date"] = pd.to_datetime(s.where(iso), format="%Y-%m-%d").fillna(pd.to_datetime(s.where(dmy), format="%d.%m.%Y"))
print("Key duplicates after normalising:", int(df.duplicated(subset=["date", "variantennummer8", "filialnummer3"]).sum()))
```

Erwartete Ausgabe auf dem sauberen Datensatz: `ISO: 399994 | DMY: 0 | other: 0` und `Key duplicates after normalising: 0`.

**Schritt 3: Tage ohne Zeile je Filiale.** Prüfregel: Öffnungstage je Filiale ohne eine einzige Zeile zählen; als Öffnungstag gilt ein Tag, an dem irgendeine Filiale eine Zeile hat.

```python
rows_per_store_day = df.groupby(["filialnummer3", "date"]).size().unstack("filialnummer3")  # NaN = no row that day
gaps = rows_per_store_day.isna().sum().sort_values(ascending=False)
print(gaps.to_string())
```

Erwartete Ausgabe auf dem sauberen Datensatz: für alle zwölf Filialen `0`. Die Sonntage fallen heraus, weil an ihnen keine Filiale eine Zeile hat; sie sind kein Öffnungstag im Sinn der Regel.

## Wenn es nicht läuft (Papierfassung)

Ausgaben der drei Zellen auf dem Rohdatensatz (Live-Demo im Termin, Datensatz mit Seed 42, 401.210 Zeilen gegenüber 399.994 im sauberen Datensatz):

| Zelle | Ausgabe auf dem Rohdatensatz | Auf dem sauberen Datensatz |
|---|---|---|
| 1 Duplikate | exakt gleiche Zeilen 1.550; gleicher Schlüssel 1.573 | 0 und 0 |
| 2 Datumsformate | ISO 397.198; Tag.Monat.Jahr 4.012; andere 0; Duplikate nach der Normalisierung 1.598 | 399.994; 0; 0; 0 |
| 3 Tage ohne Zeile | Filiale 9: 6 Tage (07.12.2024 und 09. bis 13.12.2024); Filiale 5: 3 Tage (12., 14. und 15.07.2025); alle anderen 0 | alle 0 |

Dazu im Anhang der Demo: 2.006 Zeilen ohne Preis, 12 Zeilen mit einer Menge ab 100 Stück.

## Phase 3 (ohne Agent): Reflexion

Drei Fragen auf Papier, je zwei Sätze:

1. Warum findet die Duplikatprüfung nach der Datumsnormalisierung 25 Zeilen mehr als davor, und was folgt daraus für die Reihenfolge der Prüfregeln?
2. Filiale 9 hat sechs Tage ohne Zeile. Welche zweite Quelle entscheidet, ob die Lücke von selbst heilt, und was liefert die Pipeline um 6 Uhr, solange das offen ist?
3. Schreibe für den Fehler „Verkaufspreis leer“ eine Prüfregel in einem Satz und die vier Antworten auf „Was bewirkt eine spätere Lieferung?“ auf; kreuze die richtige an.

## Musterreflexion

1. Ein Duplikat, dessen zweite Zeile das Datum als Tag.Monat.Jahr trägt, sieht vor der Normalisierung wie eine neue Zeile aus, weil der Datumstext verschieden ist. Erst nach der Normalisierung stimmen die Schlüssel überein; deshalb läuft die Formatprüfung zuerst, dann die Duplikatprüfung. Beide Fehler bleiben ohne Korrektur bestehen (Integrity): Die Pipeline entdoppelt und weist unlesbare Daten zurück, mit Warnung.
2. Das Kassenprotokoll (oder die Liefermeldung) der Filiale 9: „Kasse ausgefallen, Daten folgen“ heißt heilt von selbst (Timeliness), der Lauf von morgen hat die Zeilen; „Daten verloren“ heißt, die Lücke bleibt ein fehlender Wert. Um 6 Uhr liefert die Pipeline die Prognose ohne diese Tage, gekennzeichnet und mit Warnung; sie füllt nicht mit 0 und bricht nicht ab, weil der Fault einer Filiale nicht zum Failure der Prognose werden darf.
3. Prüfregel: `verkaufspreis_ifw` ist nicht leer und größer 0. Antworten: heilt von selbst (Timeliness); bleibt ohne Korrektur bestehen (Integrity); reparierbar aus Stammdaten; kein Datenfehler. Richtig: reparierbar aus Stammdaten, der Preis steht in der Preisliste der Variante; die Pipeline warnt, zählt die Menge und ergänzt den Wert.

## Optional: lokal installieren

Im Termin nicht unterstützt. Wer lokal arbeiten will: `uv` installieren, dann im Ordner mit dem Notebook und den Dateien aus `data/clean/`:

```bash
uv run --with pandas==3.0.5 --with pyarrow==26.0.1 --with matplotlib==3.11.2 --with jupyterlab jupyter lab
```

## Quelle

DDIA 2e, Kap. 13 „Timeliness and Integrity“ S. 571; DDIA 2e, Kap. 11 „Extract–Transform–Load“ S. 476; DDIA 2e, Kap. 13 „Trust, but Verify“ S. 575. Konzeptseiten im Paket: [Datenqualität als Reliability](konzepte/datenqualitaet-als-reliability.md), [Timeliness](konzepte/timeliness.md), [Integrity](konzepte/integrity.md), [ETL als Batch](konzepte/etl-als-batch.md). Die Zahlen des Rohdatensatzes stammen aus einem Lauf des Demo-Notebooks der Lehrveranstaltung am 08.12.2026; die Zahlen des sauberen Datensatzes aus `data/clean/` dieses Repos.
