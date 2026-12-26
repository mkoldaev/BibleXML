# Αγία Γραφή — Ελληνικά (`gr`)

- **Κωδικός γλώσσας**: `gr`
- **Αρχείο XML**: [`grbible.xml`](./grbible.xml) (8.20 MB)
- **Χώρες**: Ελλάδα, Κύπρος
- **Ομιλητές**: ~13.5 εκατ.
- **Μετάφραση**: Vamvas
- **Περιεχόμενο**: **66 βιβλία**, **1189 κεφάλαια**, **31 102 εδάφια**

## Μορφή XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="gr">Αγία Γραφή — Vamvas</version>
	</descripion>
	<chapterviews>
		<chapter name="Κεφάλαιο"/>
		<psalom name="Ψαλμοί"/>
	</chapterviews>
	<booknames>
		<book name="Γένεσις" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Εν αρχή εποίησεν ο Θεός τον ουρανόν και την γην.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("grbible.xml")  # Φόρτωση του αρχείου XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Εμφάνιση: βιβλίο 1, κεφάλαιο 1, στίχος 1
```

## Παγκόσμιος χάρτης κάλυψης (110 γλώσσες)

![Παγκόσμιος χάρτης κάλυψης (110 γλώσσες)](../world_coverage_110.svg)

## Και οι 110 γλώσσες του έργου (ανά χώρα)

| # | Χώρα | Γλώσσα | Κωδικός γλώσσας | Ομιλητές | Κεφάλαια / Εδάφια | XML | Μετάφραση |
|---:|---|---|---|---:|---:|---|---|
| 1 | Αίγυπτος, Σαουδική Αραβία, Ιράκ, Μαρόκο | [Αραβικά (العربية)](../ara/README.md) | `ara` | ~380 εκατ. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 2 | Αζερμπαϊτζάν | [Αζερμπαϊτζανικά (Azərbaycan)](../az/README.md) | `az` | ~35 εκατ. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 3 | Αιθιοπία, Κένυα | [Ορόμο (Afaan Oromoo)](../om/README.md) | `om` | ~40 εκατ. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 4 | Αιθιοπία | [Αμχαρικά (አማርኛ)](../am/README.md) | `am` | ~57 εκατ. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 5 | Αλβανία, Κοσσυφοπέδιο | [Αλβανικά (Shqip)](../sq/README.md) | `sq` | ~7.5 εκατ. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 6 | Αρμενία | [Αρμενικά (Հայերեն)](../hy/README.md) | `hy` | ~6 εκατ. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 7 | Αφγανιστάν, Πακιστάν | [Πάστο (پښتو)](../ps/README.md) | `ps` | ~55 εκατ. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 8 | Αϊτή | [Αϊτιανά (Kreyòl)](../ht/README.md) | `ht` | ~12 εκατ. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 9 | Βατικανό | [Λατινικά (Latina)](../la/README.md) | `la` | λειτουργική | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 10 | Βιετνάμ | [Βιετναμικά (Tiếng Việt)](../vi/README.md) | `vi` | ~86 εκατ. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 11 | Βοσνία - Ερζεγοβίνη | [Βοσνιακά (Bosanski)](../bs/README.md) | `bs` | ~2.5 εκατ. | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 12 | Βουλγαρία | [Βουλγαρικά (Български)](../bg/README.md) | `bg` | ~8 εκατ. | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 13 | Βραζιλία, Πορτογαλία, Αγκόλα, Μοζαμβίκη | [Πορτογαλικά (Português)](../pt/README.md) | `pt` | ~265 εκατ. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 14 | Βόρεια Μακεδονία | [Σλαβομακεδονικά (Македонски)](../mk/README.md) | `mk` | ~2 εκατ. | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 15 | Γαλλία, Βέλγιο, Ελβετία, Καναδάς | [Γαλλικά (Français)](../fr/README.md) | `fr` | ~310 εκατ. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 16 | Γερμανία, Αυστρία, Ελβετία | [Γερμανικά (Deutsch)](../de/README.md) | `de` | ~130 εκατ. | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 17 | Γεωργία | [Γεωργιανά (ქართული)](../ka/README.md) | `ka` | ~4 εκατ. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 18 | Δανία, Γροιλανδία | [Δανικά (Dansk)](../da/README.md) | `da` | ~6 εκατ. | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 19 | Διεθνής | [Εσπεράντο (Esperanto)](../eo/README.md) | `eo` | ~2 εκατ. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 20 | Ελλάδα, Κύπρος | **▶ Ελληνικά** | `gr` | ~13.5 εκατ. | 1189 / 31 102 | [`grbible.xml`](./grbible.xml) | Vamvas |
| 21 | Ερυθραία, Αιθιοπία | [Τιγκρινικά (ትግርኛ)](../ti/README.md) | `ti` | ~9 εκατ. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 22 | Εσθονία | [Εσθονικά (Eesti)](../et/README.md) | `et` | ~1.1 εκατ. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 23 | Ζιμπάμπουε, Μοζαμβίκη | [Σόνα (chiShona)](../sn/README.md) | `sn` | ~14 εκατ. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 24 | Ηνωμένες Πολιτείες, Ηνωμένο Βασίλειο, Καναδάς, Αυστραλία | [Αγγλικά (English)](../en/README.md) | `en` | ~1 500 εκατ. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 25 | Ηνωμένο Βασίλειο | [Ουαλικά (Cymraeg)](../cy/README.md) | `cy` | ~0.9 εκατ. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 26 | Ηνωμένο Βασίλειο | [Σκωτικά Κελτικά (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 εκατ. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 27 | Ιαπωνία | [Ιαπωνικά (日本語)](../jap/README.md) | `jap` | ~125 εκατ. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 28 | Ινδονησία | [Ινδονησιακά (Bahasa Indonesia)](../id/README.md) | `id` | ~200 εκατ. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 29 | Ινδονησία | [Ιαβανικά (Basa Jawa)](../jv/README.md) | `jv` | ~80 εκατ. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 30 | Ινδονησία | [Σουνδανικά (Basa Sunda)](../su/README.md) | `su` | ~42 εκατ. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 31 | Ιράν, Αφγανιστάν | [Περσικά (فارسی)](../fa/README.md) | `fa` | ~110 εκατ. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 32 | Ιρλανδία | [Ιρλανδικά (Gaeilge)](../ga/README.md) | `ga` | ~1.8 εκατ. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 33 | Ισλανδία | [Ισλανδικά (Íslenska)](../is/README.md) | `is` | ~0.38 εκατ. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 34 | Ισπανία, Ανδόρα | [Καταλανικά (Català)](../ca/README.md) | `ca` | ~10 εκατ. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 35 | Ισπανία, Μεξικό, Αργεντινή, Κολομβία | [Ισπανικά (Español)](../es/README.md) | `es` | ~560 εκατ. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 36 | Ισπανία, Γαλλία | [Βασκικά (Euskara)](../eu/README.md) | `eu` | ~0.8 εκατ. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 37 | Ισπανία | [Γαλικιανά (Galego)](../gl/README.md) | `gl` | ~2.4 εκατ. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 38 | Ισραήλ | [Εβραϊκά (עברית)](../heb/README.md) | `heb` | ~9.5 εκατ. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 39 | Ιταλία, Ελβετία | [Ιταλικά (Italiano)](../it/README.md) | `it` | ~68 εκατ. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 40 | Κίνα, Καζακστάν | [Ουιγουρικά (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 εκατ. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 41 | Κίνα, Ταϊβάν, Σιγκαπούρη | [Κινεζικά (中文)](../zh/README.md) | `zh` | ~1 140 εκατ. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 42 | Καζακστάν | [Καζακικά (Қазақша)](../kk/README.md) | `kk` | ~16 εκατ. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 43 | Καμπότζη | [Χμερ (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 εκατ. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 44 | Κιργιστάν | [Κιργιζικά (Кыргызча)](../ky/README.md) | `ky` | ~5 εκατ. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 45 | Κονγκό - Κινσάσα, Κονγκό - Μπραζαβίλ | [Λινγκάλα (Lingála)](../ln/README.md) | `ln` | ~40 εκατ. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 46 | Κροατία, Βοσνία - Ερζεγοβίνη | [Κροατικά (Hrvatski)](../hr/README.md) | `hr` | ~5.5 εκατ. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 47 | Λάος | [Λαοτινά (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 εκατ. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 48 | Λετονία | [Λετονικά (Latviešu)](../lv/README.md) | `lv` | ~1.8 εκατ. | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 49 | Λευκορωσία | [Λευκορωσικά (Беларуская)](../be/README.md) | `be` | ~6 εκατ. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 50 | Λιθουανία | [Λιθουανικά (Lietuvių)](../lt/README.md) | `lt` | ~3 εκατ. | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 51 | Μάλτα | [Μαλτεζικά (Malti)](../mt/README.md) | `mt` | ~0.5 εκατ. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 52 | Μαδαγασκάρη | [Μαλγασικά (Malagasy)](../mg/README.md) | `mg` | ~25 εκατ. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 53 | Μαλαισία, Μπρουνέι, Σιγκαπούρη | [Μαλαισιανά (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 εκατ. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 54 | Μιανμάρ (Βιρμανία) | [Βιρμανικά (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 εκατ. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 55 | Μογγολία, Κίνα | [Μογγολικά (Монгол)](../mn/README.md) | `mn` | ~6 εκατ. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 56 | Μπανγκλαντές, Ινδία | [Βεγγαλικά (বাংলা)](../bn/README.md) | `bn` | ~270 εκατ. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 57 | Νέα Ζηλανδία | [Μαορί (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 εκατ. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 58 | Νεπάλ, Ινδία, Μπουτάν | [Νεπαλικά (नेपाली)](../ne/README.md) | `ne` | ~25 εκατ. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 59 | Νιγηρία, Νίγηρας, Γκάνα | [Χάουσα (Hausa)](../ha/README.md) | `ha` | ~75 εκατ. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 60 | Νιγηρία | [Ίγκμπο (Igbo)](../ig/README.md) | `ig` | ~30 εκατ. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 61 | Νιγηρία, Μπενίν, Τόγκο | [Γιορούμπα (Yorùbá)](../yo/README.md) | `yo` | ~45 εκατ. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 62 | Νορβηγία | [Νορβηγικά (Norsk)](../no/README.md) | `no` | ~5.5 εκατ. | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 63 | Νότια Αφρική, Ναμίμπια | [Αφρικάανς (Afrikaans)](../af/README.md) | `af` | ~17 εκατ. | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 64 | Νότια Αφρική | [Κόσα (isiXhosa)](../xh/README.md) | `xh` | ~20 εκατ. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 65 | Νότια Αφρική | [Ζουλού (isiZulu)](../zu/README.md) | `zu` | ~28 εκατ. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 66 | Νότια Κορέα, Βόρεια Κορέα | [Κορεατικά (한국어)](../ko/README.md) | `ko` | ~82 εκατ. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 67 | Ολλανδία, Βέλγιο, Σουρινάμ | [Ολλανδικά (Nederlands)](../du/README.md) | `du` | ~25 εκατ. | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 68 | Ουγγαρία | [Ουγγρικά (Magyar)](../hu/README.md) | `hu` | ~13 εκατ. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 69 | Ουζμπεκιστάν, Αφγανιστάν | [Ουζμπεκικά (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 εκατ. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 70 | Ουκρανία | [Ουκρανικά (Українська)](../uk/README.md) | `uk` | ~35 εκατ. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 71 | Πακιστάν, Ινδία | [Ούρντου (اردو)](../ur/README.md) | `ur` | ~230 εκατ. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 72 | Πακιστάν, Ινδία | [Σίντι (سنڌي)](../sd/README.md) | `sd` | ~35 εκατ. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 73 | Πακιστάν, Ινδία | [Παντζαπικά (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 εκατ. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 74 | Παραγουάη, Αργεντινή | [Γκουαρανί (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 εκατ. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 75 | Περού, Βολιβία, Ισημερινός | [Κέτσουα (Runasimi)](../qu/README.md) | `qu` | ~8 εκατ. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 76 | Πολωνία | [Πολωνικά (Polski)](../pl/README.md) | `pl` | ~40 εκατ. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 77 | Ρουάντα, Ουγκάντα, Κονγκό - Κινσάσα | [Κινιαρουάντα (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 εκατ. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 78 | Ρουμανία, Μολδαβία | [Ρουμανικά (Română)](../ro/README.md) | `ro` | ~24 εκατ. | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 79 | Ρωσία | [Μπασκίρ (Башҡортса)](../ba/README.md) | `ba` | ~1.2 εκατ. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 80 | Ρωσία | [Τσετσενικά (Нохчийн)](../ce/README.md) | `ce` | ~1.5 εκατ. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 81 | Ρωσία, Λευκορωσία, Καζακστάν | [Ρωσικά (Русский)](../ru/README.md) | `ru` | ~255 εκατ. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 82 | Ρωσία, Λευκορωσία, Ουκρανία, Σερβία | [Εκκλησιαστικά Σλαβικά (Словѣ́ньскъ)](../cu/README.md) | `cu` | λειτουργική | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 83 | Ρωσία | [Ταταρικά (Татарча)](../tt/README.md) | `tt` | ~5 εκατ. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 84 | Ρωσία | [Τσουβασικά (Чӑвашла)](../cv/README.md) | `cv` | ~1 εκατ. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 85 | Σερβία, Μαυροβούνιο, Βοσνία - Ερζεγοβίνη | [Σερβικά (Српски)](../sr/README.md) | `sr` | ~9 εκατ. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 86 | Σλοβακία | [Σλοβακικά (Slovenčina)](../sk/README.md) | `sk` | ~5.4 εκατ. | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 87 | Σλοβενία | [Σλοβενικά (Slovenščina)](../sl/README.md) | `sl` | ~2.5 εκατ. | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 88 | Σομαλία, Αιθιοπία, Τζιμπουτί | [Σομαλικά (Soomaali)](../so/README.md) | `so` | ~22 εκατ. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 89 | Σουηδία, Φινλανδία | [Σουηδικά (Svenska)](../sv/README.md) | `sv` | ~10.5 εκατ. | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 90 | Σρι Λάνκα | [Σινχαλεζικά (සිංහල)](../si/README.md) | `si` | ~17 εκατ. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 91 | Συρία, Ιράκ, Λίβανος | [Συριακά (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | λειτουργική | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 92 | Τανζανία, Κένυα, Ουγκάντα, Κονγκό - Κινσάσα | [Σουαχίλι (Kiswahili)](../sw/README.md) | `sw` | ~100 εκατ. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 93 | Τατζικιστάν | [Τατζικικά (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 εκατ. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 94 | Ταϊλάνδη | [Ταϊλανδικά (ไทย)](../th/README.md) | `th` | ~61 εκατ. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 95 | Τουρκία, Ιράκ, Ιράν, Συρία | [Κουρδικά (Kurdî)](../ku/README.md) | `ku` | ~30 εκατ. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 96 | Τουρκία, Κύπρος | [Τουρκικά (Türkçe)](../tr/README.md) | `tr` | ~88 εκατ. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 97 | Τουρκμενιστάν | [Τουρκμενικά (Türkmençe)](../tk/README.md) | `tk` | ~7 εκατ. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 98 | Τσεχία | [Τσεχικά (Čeština)](../cs/README.md) | `cs` | ~10.7 εκατ. | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 99 | Φιλιππίνες | [Σεμπουάνο (Cebuano)](../ceb/README.md) | `ceb` | ~25 εκατ. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 100 | Φιλιππίνες | [Φιλιππινικά (Tagalog)](../tl/README.md) | `tl` | ~83 εκατ. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 101 | Φινλανδία | [Φινλανδικά (Suomi)](../fi/README.md) | `fi` | ~5.5 εκατ. | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 102 | Ινδία | [Μαραθικά (मराठी)](../mr/README.md) | `mr` | ~95 εκατ. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Ινδία | [Χίντι (हिन्दी)](../hin/README.md) | `hin` | ~610 εκατ. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Ινδία | [Ασαμικά (অসমীয়া)](../as/README.md) | `as` | ~15 εκατ. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Ινδία | [Γκουτζαρατικά (ગુજરાતી)](../gu/README.md) | `gu` | ~60 εκατ. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Ινδία | [Όντια (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 εκατ. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Ινδία, Σρι Λάνκα, Σιγκαπούρη | [Ταμιλικά (தமிழ்)](../tam/README.md) | `tam` | ~85 εκατ. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Ινδία | [Τελούγκου (తెలుగు)](../te/README.md) | `te` | ~95 εκατ. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Ινδία | [Κανάντα (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 εκατ. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Ινδία | [Μαλαγιαλαμικά (മലയാളം)](../ml/README.md) | `ml` | ~38 εκατ. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
