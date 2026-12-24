# Zürcher Handschriften: IIIF-Manifeste mit Bildindex

Alternative IIIF-Manifeste zu digitalisierten mittelalterlichen Handschriften in Zürich. Sie zeigen, **wo** in einer
Handschrift Bilder, Wappen und Initialen sind, und schlagen vor, **was** darauf zu sehen ist.

**Maschinell erstellt und ungeprüft. Kein offizielles Angebot der Zentralbibliothek Zürich oder der Portale.**

## Einstieg

| Collection | Inhalt |
|---|---|
| [collection.json](collection.json) | Top-Collection «Zürcher Handschriften» |
| [themen.json](collections/themen.json) | 35 Themen mit Bildausschnitten, von Figureninitialen bis Alchemie |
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

## Themen und Motive

Eine IIIF-Collection kann nur Manifeste enthalten, keine einzelnen Bildstellen. Darum hat jedes Thema je Handschrift ein kleines
Manifest, das genau die passenden Ausschnitte zeigt. Jeder Ausschnitt nennt sein Blatt und verweist auf die ganze Handschrift.

Die Kandidaten kamen aus den Embeddings. **Ausgewählt hat sie Claude am Bild, nicht eine Fachperson.** Die Themen sind darum nicht
vollständig, und einzelne Zuordnungen können falsch sein. Ein Bild kann in mehreren Themen stehen.

**Initialen und Schmuck**

| Thema | Ausschnitte | Handschriften |
|---|---:|---:|
| [Figureninitialen](themen/figureninitialen.json) | 62 | 15 |
| [Blumeninitialen](themen/blumeninitialen.json) | 302 | 10 |
| [Bordüren und Zierleisten](themen/bordueren.json) | 332 | 19 |
| [Tiere und Drolerien am Rand](themen/randtiere.json) | 56 | 9 |

**Zeichen und Schemata**

| Thema | Ausschnitte | Handschriften |
|---|---:|---:|
| [Wappen](themen/wappen.json) | 127 | 7 |
| [Besitzzeichen](themen/besitzzeichen.json) | 58 | 35 |
| [Schemata und Diagramme](themen/schemata.json) | 45 | 7 |

**Religiöse Themen**

| Thema | Ausschnitte | Handschriften |
|---|---:|---:|
| [Szenen aus dem Alten Testament](themen/altes-testament.json) | 14 | 2 |
| [Maria und die Kindheit Jesu](themen/maria-und-kindheit-jesu.json) | 16 | 6 |
| [Passion und Auferstehung](themen/passion-und-auferstehung.json) | 15 | 7 |
| [Gott und Christus](themen/gott-und-christus.json) | 11 | 3 |
| [Engel](themen/engel.json) | 13 | 5 |
| [Heilige und Bischöfe](themen/heilige.json) | 22 | 5 |
| [Evangelisten und Schreiber](themen/evangelisten-und-schreiber.json) | 9 | 6 |
| [Gottesdienst und Totenfeier](themen/gottesdienst.json) | 6 | 5 |

**Menschen und Alltag**

| Thema | Ausschnitte | Handschriften |
|---|---:|---:|
| [Herrscherinnen und Herrscher](themen/herrscher.json) | 46 | 2 |
| [Paare](themen/paare.json) | 9 | 4 |
| [Ritter und Gerüstete](themen/ritter.json) | 6 | 5 |
| [Reiter](themen/reiter.json) | 33 | 6 |
| [Monatsarbeiten und Landleben](themen/monatsarbeiten.json) | 17 | 2 |
| [Mahlzeiten](themen/mahlzeiten.json) | 17 | 7 |
| [Musik und Tanz](themen/musik-und-tanz.json) | 9 | 5 |
| [Tod und Begräbnis](themen/tod-und-begraebnis.json) | 6 | 5 |

**Krieg und Orte**

| Thema | Ausschnitte | Handschriften |
|---|---:|---:|
| [Schlachten und Kriegszüge](themen/schlachten-und-kriegszuege.json) | 198 | 7 |
| [Belagerungen](themen/belagerungen.json) | 15 | 3 |
| [Kriegstechnik](themen/kriegstechnik.json) | 342 | 1 |
| [Burgen](themen/burgen.json) | 85 | 6 |
| [Stadtansichten](themen/stadtansichten.json) | 87 | 6 |
| [Schiffe und Boote](themen/schiffe.json) | 16 | 5 |
| [Landschaften](themen/landschaften.json) | 72 | 3 |

**Natur und Kosmos**

| Thema | Ausschnitte | Handschriften |
|---|---:|---:|
| [Tiere](themen/tiere.json) | 47 | 14 |
| [Fabelwesen und Drachen](themen/fabelwesen.json) | 24 | 9 |
| [Tierkreis und Planeten](themen/tierkreis-und-planeten.json) | 51 | 5 |
| [Körper und Aderlass](themen/koerper-und-aderlass.json) | 6 | 3 |
| [Alchemie](themen/alchemie.json) | 26 | 1 |

## Aufbau

```
collection.json              Top-Collection
collections/                 thematische Collections
mohlberg/<Nr>/manifest.json  Manifest: Bilder, Wappen, Figureninitialen, Schemata und Mohlbergs Angaben eingebettet
mohlberg/<Nr>/schmuck/       Initialen, Zierschmuck und Besitzzeichen je Seite, vom Manifest aus verlinkt
themen/<Thema>.json         Collection je Thema
themen/<Thema>/<Nr>.json    Ausschnitte eines Themas aus einer Handschrift
themen.csv                  alle Ausschnitte der Themen als Tabelle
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
  Szenen erkannte das Verfahren zu schlecht, sie sind im Bildindex darum fast ganz abgeschaltet. Die Themen oben
  gehen weiter, weil sie am Bild ausgewählt sind. Auch die übrigen Vorschläge können falsch
  sein, etwa ein Bischof als «Herrscher».
- **Figureninitialen und Zierschmuck** sind unsicher, siehe Tabelle.
- **Mohlbergs Text** ist maschinell gelesen und kann Lesefehler enthalten.

## Rechte

- **Bilder:** Es gelten die Angaben im jeweiligen Manifest (`rights`, `requiredStatement`) und beim Portal.
- **Katalogtext:** Leo Cunibert Mohlberg, *Mittelalterliche Handschriften* (Katalog der Handschriften der Zentralbibliothek
  Zürich I), Zürich 1951. Für diesen Text wird keine freie Lizenz erteilt. **Die MIT-Lizenz dieses Repos gilt nicht für ihn**,
  weder in den Manifesten noch in den TEI-Dateien.

Stand: 24. Dezember 2026
