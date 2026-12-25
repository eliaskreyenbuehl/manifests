# Wie Claude am Bild prüft

Diese Beschreibung gehört zu den IIIF-Manifesten der Zürcher Handschriften. Sie erklärt, was «von Claude am Bild bestimmt»
und «am Druck geprüft» bedeuten, und wo die Grenzen liegen.

## Wer prüft

| Rolle | Modell | Aufgabe |
|---|---|---|
| Prüfer | **Claude Opus 5.6** (Anthropic, Modell-ID `claude-opus-5-6`), als Agent in Claude Code | Schaut Bildausschnitte an, liest, vergleicht, entscheidet |
| Schiedsrichter der Texterkennung | Claude Haiku 5.5 (`claude-haiku-5.5`) | Entscheidet je unklare Stelle zwischen zwei Lesungen, am Bild der Zeile |
| Texterkennung Gagliardi | ABBYY (Textebene des PDF) und PP-OCRv6 | Zwei unabhängige Lesungen des gedruckten Katalogs |
| Bildsuche | HORAE YOLO12l, SegmOnto Capricciosa X, Britannica Seg v2 | Finden Bilder und Schmuck auf der Seite |
| Klassifikator | logistische Regression auf SigLIP2-Embeddings | Bestimmt die Art der Regionen, die Claude nicht angesehen hat |

Claude Opus 5.6 ist ein multimodales Sprachmodell. Es bekommt den Ausschnitt als Bild und liest ihn direkt, ohne
zusätzliche OCR-Software. Eine Fachperson hat die Urteile nicht geprüft.

## Drei verschiedene Arten von Prüfung

**1. Am Druck.** Der gedruckte Katalog (Antiqua, 20. Jahrhundert) wird gelesen, nicht die Handschrift. Das betrifft Signaturen,
Namen, Zahlen und Grenzen zwischen Einträgen.

**2. Am Digitalisat, Bilder.** Claude sieht Ausschnitte an und bestimmt, ob es ein Bild, ein Wappen, eine Initiale usw. ist. Das
geschah an Kontaktbogen, also an vielen kleinen Ausschnitten nebeneinander.

**3. Am Digitalisat, Schrift.** Claude entziffert die Handschrift selbst. Das ist viel unsicherer als der Druck und bisher nur
an einzelnen Seiten von Ms D 116 (Schachaufgaben) gemacht. Eine solche Lesung ist ein Entwurf.

## Ablauf am Druck

1. **Verdacht.** Ein Skript findet etwas Unstimmiges, zum Beispiel zwei Einträge mit derselben Signatur.
2. **Vermutung vorher festhalten.** Claude notiert, was die Daten nahelegen. So ist später sichtbar, ob das Bild sie bestätigt.
3. **Ausschnitt.** `druckpruefung.py` schneidet die Stelle mit 200 dpi aus dem PDF, mit den Nachbareinträgen darüber und darunter.
   Beginnt der Eintrag oben in einer Spalte, kommt das Ende der vorigen Spalte dazu.
4. **Lesen.** Claude liest den Ausschnitt.
5. **Gegenprobe.** Mindestens ein zweiter Beleg: die Reihenfolge der Nachbarsignaturen, ein Kolumnentitel wie «A 67 (Forts.)» oder
   der Satz in ZBcollections.
6. **Urteil mit Sicherheit.** *hoch*: im Bild klar lesbar und durch die Gegenprobe gestützt. *mittel*: lesbar, aber ohne
   Gegenprobe. *offen*: nicht entscheidbar, geht an einen Menschen.
7. **Protokoll.** Eine Zeile im Prüfprotokoll: Stelle, Vermutung, Gelesenes, Gegenprobe, Urteil, Modell, Datum.
   Erst danach wird korrigiert.

## Grenzen

- **Die Vermutung beeinflusst das Lesen.** Claude kennt sie, bevor es das Bild sieht. Darum die Gegenprobe.
- **Kein unabhängiger Prüfer.** Dasselbe Modell stellt den Verdacht fest und urteilt. Die Prüfung durch einen Menschen steht aus.
- **Nicht genau wiederholbar.** Ein Sprachmodell kann beim zweiten Mal anders antworten. Wiederholbar ist der Ausschnitt.
- **Vor dem 25. Dezember 2026 gibt es kein laufendes Protokoll.** Ältere Prüfungen sind nachgetragen, soweit sie in der
  Dokumentation belegt sind. Ihre Zeilen tragen den Vermerk «nachgetragen».
- **Kontaktbogen sind klein.** Feine Unterschiede, etwa Figureninitiale oder Zierinitiale, sind darauf schwer zu sehen.

## Wo es im JSON steht

- Im Manifest unter `metadata`: «Prüfung der Bilder», «Prüfung des Katalogtexts» und «Prüfmethode».
- An jeder Annotation, deren Art Claude am Bild bestimmt hat: `creator` mit Modellname und das Datum in `created`.
- Unter `seeAlso`: diese Beschreibung und das Prüfprotokoll.
