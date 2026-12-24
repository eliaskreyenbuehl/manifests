# Zürcher Handschriften: IIIF-Manifeste mit Bildindex

Alternative IIIF-Manifeste zu digitalisierten mittelalterlichen Handschriften in Zürich. Sie zeigen, **wo** in einer
Handschrift Bilder, Wappen und Initialen sind, und schlagen vor, **was** darauf zu sehen ist.

**Maschinell erstellt und ungeprüft. Kein offizielles Angebot der Zentralbibliothek Zürich oder der Portale.**

## Einstieg

| Collection | Inhalt |
|---|---|
| [collection.json](collection.json) | Top-Collection «Zürcher Handschriften» |
| [mohlberg.json](collections/mohlberg.json) | 76 Handschriften aus Mohlbergs Katalog (77 Manifeste, LM. 4624 hat zwei Bände) |
| [illustriert.json](collections/illustriert.json) | 33 Handschriften mit gefundenen Bildern oder Figureninitialen |
| [wappen.json](collections/wappen.json) | 9 Handschriften mit gefundenen Wappen |
| `collections/bestand-*.json` | nach Bestand: Stadtbibliothek, Stiftsbibliothek, Rheinau, Zentralbibliothek, Landesmuseum |

Adresse für einen IIIF-Viewer, der die Presentation API 3.0 kennt:

```
https://raw.githubusercontent.com/eliaskreyenbuehl/manifests/main/zuercher-handschriften/collection.json
```

Mohlberg beschreibt 645 Handschriften. Für 76 davon fanden wir ein Digitalisat mit IIIF-Manifest (e-manuscripta, e-codices,
Fragmentarium).

## Aufbau

```
collection.json              Top-Collection
collections/                 thematische Collections
mohlberg/<Nr>/manifest.json  Manifest: Bilder, Wappen, Figureninitialen, Schemata und Mohlbergs Angaben eingebettet
mohlberg/<Nr>/schmuck/       Initialen, Zierschmuck und Besitzzeichen je Seite, vom Manifest aus verlinkt
tei/mohlberg-<Nr>.xml        Mohlbergs Beschreibung als TEI
bildindex.csv                alle 17'063 Regionen als Tabelle, mit Link auf den Bildausschnitt
```

Die Bilder bleiben auf den Servern der Portale. Canvas-IDs, Rechteangaben und Nachweis stammen aus dem Originalmanifest, auf
das jedes Manifest verweist.

## Wie der Bildindex entstand

1. **Wo:** Drei Modelle suchten auf jeder Seite nach Bildern und Schmuck: HORAE YOLO12l, SegmOnto Capricciosa X und Britannica
   Seg v2. Übereinstimmende Funde sind zu einer Region zusammengelegt.
2. **Welche Art:** Für jede Region wurde ein SigLIP2-Embedding (so400m, 384 px) berechnet. Ein Klassifikator bestimmt daraus
   die Art. Gelernt hat er an 546 Regionen, die Claude am Bild bestimmt hat.
3. **Was:** Das Sujet ist ein Vorschlag aus dem Vergleich von Bild und Begriff (SigLIP2), wo möglich mit Iconclass.
4. **Katalog:** Wo Mohlberg ein Blatt mit Bild oder Schmuck nennt, steht sein Satz als Kommentar an diesem Blatt.

| Art | Regionen | F1 |
|---|---:|---:|
| Initiale | 14'248 | 0.91 |
| Bild | 2'036 | 0.93 |
| Zierschmuck | 440 | 0.59 |
| Wappen | 149 | 0.93 |
| Figureninitiale | 70 | 0.65 |
| Besitzzeichen | 65 | 0.92 |
| Schema | 55 | 0.88 |

F1 ist in Kreuzvalidierung gemessen, getrennt nach Handschriften. Insgesamt stimmte die Art bei 89 % der Regionen. Der
Vergleichsmassstab sind Labels von Claude, nicht von Fachleuten.

## Grenzen

- **Es fehlen Bilder.** Wie viele die Modelle übersehen haben, ist nicht gemessen. Eine Handschrift ohne Fund ist nicht
  zwingend ohne Schmuck.
- **Sujets sind lückenhaft.** Nur 621 Regionen haben eines, aus 14 Begriffen wie Schlacht, Burg oder Tierkreiszeichen. Biblische
  Szenen erkannte das Verfahren zu schlecht, sie sind darum fast ganz abgeschaltet. Auch die übrigen Vorschläge können falsch
  sein, etwa ein Bischof als «Herrscher».
- **Figureninitialen und Zierschmuck** sind unsicher, siehe Tabelle.
- **Mohlbergs Text** ist maschinell gelesen und kann Lesefehler enthalten.

## Rechte

- **Bilder:** Es gelten die Angaben im jeweiligen Manifest (`rights`, `requiredStatement`) und beim Portal.
- **Katalogtext:** Leo Cunibert Mohlberg, *Mittelalterliche Handschriften* (Katalog der Handschriften der Zentralbibliothek
  Zürich I), Zürich 1951. Für diesen Text wird keine freie Lizenz erteilt. **Die MIT-Lizenz dieses Repos gilt nicht für ihn**,
  weder in den Manifesten noch in den TEI-Dateien.

Stand: 24. Dezember 2026
