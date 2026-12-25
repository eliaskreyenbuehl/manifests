# Zürcher Handschriften: IIIF-Manifeste mit Bildindex

Alternative IIIF-Manifeste zu digitalisierten mittelalterlichen und neueren Handschriften in Zürich. Sie zeigen, **wo** in einer
Handschrift Bilder, Wappen und Initialen sind, und schlagen vor, **was** darauf zu sehen ist.

**Maschinell erstellt und ungeprüft. Kein offizielles Angebot der Zentralbibliothek Zürich oder der Portale.**

## Einstieg

| Collection | Inhalt |
|---|---|
| [collection.json](collection.json) | Top-Collection «Zürcher Handschriften» |
| [themen.json](collections/themen.json) | 57 Themen mit Bildausschnitten, von Figureninitialen über Münzen und Festungspläne bis Alchemie |
| [mohlberg.json](collections/mohlberg.json) | 76 Handschriften aus Mohlbergs Katalog (77 Manifeste, LM. 4624 hat zwei Bände) |
| [gagliardi.json](collections/gagliardi.json) | 131 neuere Handschriften seit 1500 aus dem Katalog von Gagliardi und Forrer und eine jüngere Erwerbung (zusammen 140 Manifeste), dazu 15, die auch bei Mohlberg stehen |
| [illustriert.json](collections/illustriert.json) | 88 Handschriften mit gefundenen Bildern oder Figureninitialen |
| [wappen.json](collections/wappen.json) | 48 Handschriften mit gefundenen Wappen |
| `collections/bestand-*.json` | Mohlbergs Handschriften nach Bestand: Stadtbibliothek, Stiftsbibliothek, Rheinau, Zentralbibliothek, Landesmuseum |

Adresse für einen IIIF-Viewer, der die Presentation API 3.0 kennt:

```
https://raw.githubusercontent.com/eliaskreyenbuehl/manifests/main/zuercher-handschriften/collection.json
```

Mohlberg beschreibt 645 Handschriften. Für 76 davon fanden wir ein Digitalisat mit IIIF-Manifest (e-manuscripta, e-codices,
Fragmentarium).

Bei Gagliardi sind es bisher 131 neuere Handschriften, die sich sicher einem Digitalisat zuordnen liessen. Es gibt weitere Digitalisate,
die hier noch fehlen.

## Themen und Motive

Eine IIIF-Collection kann nur Manifeste enthalten, keine einzelnen Bildstellen. Darum hat jedes Thema je Handschrift ein kleines
Manifest, das genau die passenden Ausschnitte zeigt. Jeder Ausschnitt nennt sein Blatt und verweist auf die ganze Handschrift.

Die Kandidaten kamen aus den Embeddings. **Ausgewählt hat sie Claude am Bild, nicht eine Fachperson.** Die Themen sind darum nicht
vollständig, und einzelne Zuordnungen können falsch sein. **Ausnahme Wappen:** Bei den neueren Handschriften wählte der Klassifikator aus
(ab 85 % Sicherheit), Claude sah davon zwei Stichproben mit zusammen 310 Ausschnitten an. Ein Bild kann in mehreren Themen stehen.

**Initialen und Schmuck**

| Thema | Ausschnitte | Handschriften |
|---|---:|---:|
| [Figureninitialen](themen/figureninitialen.json) | 78 | 20 |
| [Blumeninitialen](themen/blumeninitialen.json) | 302 | 10 |
| [Bordüren und Zierleisten](themen/bordueren.json) | 442 | 34 |
| [Kartuschen und Schriftbänder](themen/kartuschen.json) | 70 | 6 |
| [Tiere und Drolerien am Rand](themen/randtiere.json) | 56 | 9 |

**Zeichen und Schemata**

| Thema | Ausschnitte | Handschriften |
|---|---:|---:|
| [Wappen](themen/wappen.json) | 9042 | 35 |
| [Bannerträger](themen/bannertraeger.json) | 16 | 1 |
| [Besitzzeichen](themen/besitzzeichen.json) | 160 | 102 |
| [Münzen und Medaillen](themen/muenzen-und-medaillen.json) | 256 | 13 |
| [Schemata und Diagramme](themen/schemata.json) | 88 | 19 |
| [Geometrie](themen/geometrie.json) | 383 | 1 |
| [Musiknoten und Tabulaturen](themen/musiknoten.json) | 18 | 3 |
| [Schach](themen/schach.json) | 13 | 2 |

**Religiöse Themen**

| Thema | Ausschnitte | Handschriften |
|---|---:|---:|
| [Szenen aus dem Alten Testament](themen/altes-testament.json) | 14 | 2 |
| [Maria und die Kindheit Jesu](themen/maria-und-kindheit-jesu.json) | 19 | 7 |
| [Passion und Auferstehung](themen/passion-und-auferstehung.json) | 15 | 7 |
| [Gott und Christus](themen/gott-und-christus.json) | 11 | 3 |
| [Engel](themen/engel.json) | 15 | 7 |
| [Heilige und Bischöfe](themen/heilige.json) | 31 | 9 |
| [Evangelisten und Schreiber](themen/evangelisten-und-schreiber.json) | 10 | 7 |
| [Gottesdienst und Totenfeier](themen/gottesdienst.json) | 8 | 7 |

**Menschen und Alltag**

| Thema | Ausschnitte | Handschriften |
|---|---:|---:|
| [Herrscherinnen und Herrscher](themen/herrscher.json) | 62 | 7 |
| [Porträts](themen/portraets.json) | 885 | 20 |
| [Paare](themen/paare.json) | 11 | 6 |
| [Ritter und Gerüstete](themen/ritter.json) | 16 | 10 |
| [Reiter](themen/reiter.json) | 54 | 14 |
| [Monatsarbeiten und Landleben](themen/monatsarbeiten.json) | 17 | 2 |
| [Mahlzeiten](themen/mahlzeiten.json) | 23 | 11 |
| [Musik und Tanz](themen/musik-und-tanz.json) | 15 | 9 |
| [Tod und Begräbnis](themen/tod-und-begraebnis.json) | 11 | 9 |
| [Strafen und Hinrichtungen](themen/strafen-und-hinrichtungen.json) | 16 | 5 |
| [Vogelfang und Jagd](themen/vogelfang.json) | 62 | 1 |
| [Embleme](themen/embleme.json) | 219 | 1 |
| [Stammbuchbilder](themen/stammbuecher.json) | 89 | 4 |
| [Reformation in Zürich](themen/reformation.json) | 78 | 1 |
| [Nach der Manessischen Handschrift](themen/manessische-handschrift.json) | 36 | 1 |

**Krieg und Orte**

| Thema | Ausschnitte | Handschriften |
|---|---:|---:|
| [Schlachten und Kriegszüge](themen/schlachten-und-kriegszuege.json) | 303 | 13 |
| [Belagerungen](themen/belagerungen.json) | 39 | 6 |
| [Kriegstechnik](themen/kriegstechnik.json) | 418 | 2 |
| [Burgen](themen/burgen.json) | 124 | 12 |
| [Festungspläne](themen/festungsplaene.json) | 315 | 4 |
| [Kirchen und Klöster](themen/kirchen-und-kloester.json) | 37 | 6 |
| [Architektur](themen/architektur.json) | 394 | 2 |
| [Stadtansichten](themen/stadtansichten.json) | 345 | 14 |
| [Schiffe und Boote](themen/schiffe.json) | 55 | 15 |
| [Landschaften](themen/landschaften.json) | 124 | 11 |
| [Karten und Globen](themen/karten-und-globen.json) | 59 | 6 |
| [Maschinen und Geräte](themen/maschinen.json) | 33 | 6 |

**Natur und Kosmos**

| Thema | Ausschnitte | Handschriften |
|---|---:|---:|
| [Tiere](themen/tiere.json) | 107 | 25 |
| [Vögel](themen/voegel.json) | 16 | 5 |
| [Fische und Meerestiere](themen/fische.json) | 28 | 1 |
| [Blumen und Pflanzen](themen/blumen-und-pflanzen.json) | 9 | 4 |
| [Fabelwesen und Drachen](themen/fabelwesen.json) | 29 | 14 |
| [Tierkreis und Planeten](themen/tierkreis-und-planeten.json) | 51 | 5 |
| [Himmel und Kometen](themen/himmel-und-kometen.json) | 17 | 5 |
| [Körper und Aderlass](themen/koerper-und-aderlass.json) | 8 | 5 |
| [Alchemie](themen/alchemie.json) | 41 | 2 |

## Aufbau

```
collection.json              Top-Collection
collections/                 thematische Collections
mohlberg/<Nr>/manifest.json  Manifest: Bilder, Wappen, Figureninitialen, Schemata und Mohlbergs Angaben eingebettet
mohlberg/<Nr>/schmuck/       Initialen, Zierschmuck und Besitzzeichen je Seite, vom Manifest aus verlinkt
gagliardi/<Signatur>/        gleich gebaut, mit den Angaben aus Gagliardis Katalog
themen/<Thema>.json          Collection je Thema
themen/<Thema>/<Nr>.json     Ausschnitte eines Themas aus einer Handschrift
pruefmethode.md              wie Claude am Bild prüft
pruefprotokoll.csv           einzelne Prüfungen mit Beleg
themen.csv                  alle Ausschnitte der Themen als Tabelle
tei/mohlberg-<Nr>.xml        Mohlbergs Katalog als TEI, alle 645 Beschreibungen
tei/gagliardi/<Id>.xml       Katalog von Gagliardi und Forrer als TEI, alle 6129 Beschreibungen
tei.csv                      Verzeichnis aller TEI-Dateien mit Signatur, Titel und Datierung
bildindex.csv                alle 17'063 Regionen aus Mohlberg als Tabelle, mit Link auf den Bildausschnitt
bildindex-gagliardi.csv      alle 18'648 Regionen aus Gagliardi
```

Die TEI-Dateien decken beide Kataloge ganz ab, also auch Handschriften ohne Digitalisat und damit ohne Manifest. Die Zahl im Id
von Gagliardi ist die Spalte im gedruckten Katalog.

Die Bilder bleiben auf den Servern der Portale. Canvas-IDs, Rechteangaben und Nachweis stammen aus dem Originalmanifest, auf
das jedes Manifest verweist.

**Link zum Archivkatalog:** 213 der 217 Manifeste verlinken den Nachweis in [ZBcollections](https://zbcollections.ch), dem
Archivkatalog der Zentralbibliothek Zürich, als `homepage` und in den Metadaten. Bei 159 nennt ZBcollections selbst den DOI des
Digitalisats, bei 54 ist die Signatur der Schlüssel. Ohne Link sind die vier Manifeste des Landesmuseums. Zuordnung maschinell, ungeprüft.

## Wie der Bildindex entstand

1. **Wo:** Drei Modelle suchten auf jeder Seite nach Bildern und Schmuck: HORAE YOLO12l, SegmOnto Capricciosa X und Britannica
   Seg v2. Übereinstimmende Funde sind zu einer Region zusammengelegt.
2. **Welche Art:** Für jede Region wurde ein SigLIP2-Embedding (so400m, 384 px) berechnet. Ein Klassifikator bestimmt daraus
   die Art. Gelernt hat er an Regionen, die Claude am Bild bestimmt hat: 546 aus
   Mohlberg, für Gagliardi dazu 1'038 aus den neueren Handschriften.
3. **Was:** Das Sujet ist ein Vorschlag aus dem Vergleich von Bild und Begriff (SigLIP2), wo möglich mit Iconclass.
4. **Katalog:** Wo Mohlberg ein Blatt mit Bild oder Schmuck nennt, steht sein Satz als Kommentar an diesem Blatt.

| Art | Mohlberg: Regionen | F1 | Gagliardi: Regionen | F1 |
|---|---:|---:|---:|---:|
| Initiale | 14'248 | 0.91 | 776 | 0.77 |
| Bild | 2'036 | 0.93 | 3'874 | 0.83 |
| Zierschmuck | 440 | 0.59 | 244 | 0.57 |
| Wappen | 149 | 0.93 | 12'551 | 0.87 |
| Figureninitiale | 70 | 0.65 | 17 | 0.88 |
| Besitzzeichen | 65 | 0.92 | 125 | 0.72 |
| Schema | 55 | 0.88 | 1'061 | 0.72 |

F1 ist in Kreuzvalidierung gemessen, getrennt nach Handschriften. Insgesamt stimmte die Art bei Mohlberg bei 89 % der geprüften
Regionen, bei Gagliardi bei 79 %. Die geprüften Regionen aus Gagliardi sind zu einem grossen Teil absichtlich schwierige Fälle. Der
Vergleichsmassstab sind Labels von Claude, nicht von Fachleuten.

## Wer geprüft hat

Geprüft hat ein Sprachmodell, **Claude Opus 5.6** (Anthropic, Modell-ID `claude-opus-5-6`), nicht eine Fachperson. Jedes Manifest nennt in
den Metadaten, wie viele Regionen Claude am Bild bestimmt hat und wie der Katalogtext gelesen wurde. Annotationen mit einem Urteil von
Claude tragen `creator` und `created`.

- [pruefmethode.md](pruefmethode.md): Ablauf und Grenzen der Prüfung
- [pruefprotokoll.csv](pruefprotokoll.csv): die einzelnen Prüfungen am gedruckten Katalog mit Beleg und Gegenprobe

## Grenzen

- **Es fehlen Bilder.** Wie viele die Modelle übersehen haben, ist nicht gemessen. Eine Handschrift ohne Fund ist nicht
  zwingend ohne Schmuck.
- **Sujets sind lückenhaft.** Nur 957 Regionen haben eines, aus 14 Begriffen wie Schlacht, Burg oder Tierkreiszeichen. Biblische
  Szenen erkannte das Verfahren zu schlecht, sie sind im Bildindex darum fast ganz abgeschaltet. Die Themen oben
  gehen weiter, weil sie am Bild ausgewählt sind. Auch die übrigen Vorschläge können falsch
  sein, etwa ein Bischof als «Herrscher».
- **Figureninitialen und Zierschmuck** sind unsicher, siehe Tabelle.
- **Wappen in den neueren Handschriften:** Leere Schilde und durchscheinende Rückseiten gelten teils als Wappen.
- **Berichtigt am 25. Dezember 2026:** Das Manifest `mohlberg/631` trug irrtümlich Signatur und Text von Gal. II. 88. Das
  Digitalisat zeigt P 6336 (Lucidarius), Mohlbergs Nachtrag Nr. 631d.
- **Die Katalogtexte** von Mohlberg und Gagliardi sind maschinell gelesen und können Lesefehler enthalten.

## Rechte

- **Bilder:** Es gelten die Angaben im jeweiligen Manifest (`rights`, `requiredStatement`) und beim Portal.
- **Katalogtext:** Leo Cunibert Mohlberg, *Mittelalterliche Handschriften* (Katalog der Handschriften der Zentralbibliothek
  Zürich I), Zürich 1951. Ernst Gagliardi und Ludwig Forrer, *Neuere Handschriften seit 1500* (Katalog der Handschriften der
  Zentralbibliothek Zürich II). Für diese Texte wird keine freie Lizenz erteilt. **Die MIT-Lizenz dieses Repos gilt nicht für
  sie**, weder in den Manifesten noch in den TEI-Dateien.

Stand: 25. Dezember 2026
