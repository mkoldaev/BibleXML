# Bibel — Deutsch (`de`)

- **Sprachcode**: `de`
- **XML-Datei**: [`debible.xml`](./debible.xml) (5.01 MB)
- **Länder**: Deutschland, Österreich, Schweiz
- **Sprecher**: ~130 Mio.
- **Übersetzung**: Lutherbibel
- **Inhalt**: **66 Bücher**, **1189 Kapitel**, **31 077 Verse**

## XML-Format (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="de">Lutherbibel</version>
	</descripion>
	<chapterviews>
		<chapter name="Kapitel"/>
		<psalom name="Psalmen"/>
	</chapterviews>
	<booknames>
		<book name="1. Mose" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Im Anfang schuf Gott den Himmel und die Erde.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("debible.xml")  # XML-Datei laden
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Buch 1, Kapitel 1, Vers 1 ausgeben
```

## Weltkarte der Sprachabdeckung (110 Sprachen)

![Weltkarte der Sprachabdeckung (110 Sprachen)](../world_coverage_110.svg)

## Alle 110 Sprachen des Projekts (nach Ländern gruppiert)

| # | Land | Sprache | Sprachcode | Sprecher | Kapitel / Verse | XML | Übersetzung |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afghanistan, Pakistan | [Paschtu (پښتو)](../ps/README.md) | `ps` | ~55 Mio. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Albanien, Kosovo | [Albanisch (Shqip)](../sq/README.md) | `sq` | ~7.5 Mio. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Armenien | [Armenisch (Հայերեն)](../hy/README.md) | `hy` | ~6 Mio. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | Aserbaidschan | [Aserbaidschanisch (Azərbaycan)](../az/README.md) | `az` | ~35 Mio. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 5 | Bangladesch, Indien | [Bengalisch (বাংলা)](../bn/README.md) | `bn` | ~270 Mio. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 6 | Belarus | [Belarussisch (Беларуская)](../be/README.md) | `be` | ~6 Mio. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 7 | Bosnien und Herzegowina | [Bosnisch (Bosanski)](../bs/README.md) | `bs` | ~2.5 Mio. | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 8 | Brasilien, Portugal, Angola, Mosambik | [Portugiesisch (Português)](../pt/README.md) | `pt` | ~265 Mio. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 9 | Bulgarien | [Bulgarisch (Български)](../bg/README.md) | `bg` | ~8 Mio. | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 10 | China, Kasachstan | [Uigurisch (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 Mio. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 11 | China, Taiwan, Singapur | [Chinesisch (中文)](../zh/README.md) | `zh` | ~1 140 Mio. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 12 | Deutschland, Österreich, Schweiz | **▶ Deutsch** | `de` | ~130 Mio. | 1189 / 31 077 | [`debible.xml`](./debible.xml) | Lutherbibel |
| 13 | Dänemark, Grönland | [Dänisch (Dansk)](../da/README.md) | `da` | ~6 Mio. | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 14 | Eritrea, Äthiopien | [Tigrinya (ትግርኛ)](../ti/README.md) | `ti` | ~9 Mio. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 15 | Estland | [Estnisch (Eesti)](../et/README.md) | `et` | ~1.1 Mio. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 16 | Finnland | [Finnisch (Suomi)](../fi/README.md) | `fi` | ~5.5 Mio. | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 17 | Frankreich, Belgien, Schweiz, Kanada | [Französisch (Français)](../fr/README.md) | `fr` | ~310 Mio. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 18 | Georgien | [Georgisch (ქართული)](../ka/README.md) | `ka` | ~4 Mio. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 19 | Griechenland, Zypern | [Griechisch (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 Mio. | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 20 | Haiti | [Haiti-Kreolisch (Kreyòl)](../ht/README.md) | `ht` | ~12 Mio. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 21 | Indonesien | [Indonesisch (Bahasa Indonesia)](../id/README.md) | `id` | ~200 Mio. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 22 | Indonesien | [Javanisch (Basa Jawa)](../jv/README.md) | `jv` | ~80 Mio. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 23 | Indonesien | [Sundanesisch (Basa Sunda)](../su/README.md) | `su` | ~42 Mio. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 24 | International | [Esperanto](../eo/README.md) | `eo` | ~2 Mio. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 25 | Iran, Afghanistan | [Persisch (فارسی)](../fa/README.md) | `fa` | ~110 Mio. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 26 | Irland | [Irisch (Gaeilge)](../ga/README.md) | `ga` | ~1.8 Mio. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 27 | Island | [Isländisch (Íslenska)](../is/README.md) | `is` | ~0.38 Mio. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 28 | Israel | [Hebräisch (עברית)](../heb/README.md) | `heb` | ~9.5 Mio. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 29 | Italien, Schweiz | [Italienisch (Italiano)](../it/README.md) | `it` | ~68 Mio. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 30 | Japan | [Japanisch (日本語)](../jap/README.md) | `jap` | ~125 Mio. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 31 | Kambodscha | [Khmer (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 Mio. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 32 | Kasachstan | [Kasachisch (Қазақша)](../kk/README.md) | `kk` | ~16 Mio. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 33 | Kirgisistan | [Kirgisisch (Кыргызча)](../ky/README.md) | `ky` | ~5 Mio. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 34 | Kongo-Kinshasa, Kongo-Brazzaville | [Lingala (Lingála)](../ln/README.md) | `ln` | ~40 Mio. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 35 | Kroatien, Bosnien und Herzegowina | [Kroatisch (Hrvatski)](../hr/README.md) | `hr` | ~5.5 Mio. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 36 | Laos | [Laotisch (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 Mio. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 37 | Lettland | [Lettisch (Latviešu)](../lv/README.md) | `lv` | ~1.8 Mio. | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 38 | Litauen | [Litauisch (Lietuvių)](../lt/README.md) | `lt` | ~3 Mio. | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 39 | Madagaskar | [Malagasy](../mg/README.md) | `mg` | ~25 Mio. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 40 | Malaysia, Brunei Darussalam, Singapur | [Malaiisch (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 Mio. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 41 | Malta | [Maltesisch (Malti)](../mt/README.md) | `mt` | ~0.5 Mio. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 42 | Mongolei, China | [Mongolisch (Монгол)](../mn/README.md) | `mn` | ~6 Mio. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 43 | Myanmar | [Birmanisch (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 Mio. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 44 | Nepal, Indien, Bhutan | [Nepalesisch (नेपाली)](../ne/README.md) | `ne` | ~25 Mio. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 45 | Neuseeland | [Māori (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 Mio. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 46 | Niederlande, Belgien, Suriname | [Niederländisch (Nederlands)](../du/README.md) | `du` | ~25 Mio. | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 47 | Nigeria, Niger, Ghana | [Haussa (Hausa)](../ha/README.md) | `ha` | ~75 Mio. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 48 | Nigeria | [Igbo](../ig/README.md) | `ig` | ~30 Mio. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 49 | Nigeria, Benin, Togo | [Yoruba (Yorùbá)](../yo/README.md) | `yo` | ~45 Mio. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 50 | Nordmazedonien | [Mazedonisch (Македонски)](../mk/README.md) | `mk` | ~2 Mio. | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 51 | Norwegen | [Norwegisch (Norsk)](../no/README.md) | `no` | ~5.5 Mio. | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 52 | Pakistan, Indien | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 Mio. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 53 | Pakistan, Indien | [Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 Mio. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 54 | Pakistan, Indien | [Punjabi (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 Mio. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 55 | Paraguay, Argentinien | [Guaraní (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 Mio. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 56 | Peru, Bolivien, Ecuador | [Quechua (Runasimi)](../qu/README.md) | `qu` | ~8 Mio. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 57 | Philippinen | [Cebuano](../ceb/README.md) | `ceb` | ~25 Mio. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 58 | Philippinen | [Filipino (Tagalog)](../tl/README.md) | `tl` | ~83 Mio. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 59 | Polen | [Polnisch (Polski)](../pl/README.md) | `pl` | ~40 Mio. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 60 | Ruanda, Uganda, Kongo-Kinshasa | [Kinyarwanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 Mio. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 61 | Rumänien, Republik Moldau | [Rumänisch (Română)](../ro/README.md) | `ro` | ~24 Mio. | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 62 | Russland | [Baschkirisch (Башҡортса)](../ba/README.md) | `ba` | ~1.2 Mio. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 63 | Russland | [Tschetschenisch (Нохчийн)](../ce/README.md) | `ce` | ~1.5 Mio. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 64 | Russland, Belarus, Kasachstan | [Russisch (Русский)](../ru/README.md) | `ru` | ~255 Mio. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 65 | Russland, Belarus, Ukraine, Serbien | [Kirchenslawisch (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgisch | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 66 | Russland | [Tatarisch (Татарча)](../tt/README.md) | `tt` | ~5 Mio. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 67 | Russland | [Tschuwaschisch (Чӑвашла)](../cv/README.md) | `cv` | ~1 Mio. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 68 | Schweden, Finnland | [Schwedisch (Svenska)](../sv/README.md) | `sv` | ~10.5 Mio. | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 69 | Serbien, Montenegro, Bosnien und Herzegowina | [Serbisch (Српски)](../sr/README.md) | `sr` | ~9 Mio. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 70 | Simbabwe, Mosambik | [Shona (chiShona)](../sn/README.md) | `sn` | ~14 Mio. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 71 | Slowakei | [Slowakisch (Slovenčina)](../sk/README.md) | `sk` | ~5.4 Mio. | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 72 | Slowenien | [Slowenisch (Slovenščina)](../sl/README.md) | `sl` | ~2.5 Mio. | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 73 | Somalia, Äthiopien, Dschibuti | [Somali (Soomaali)](../so/README.md) | `so` | ~22 Mio. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 74 | Spanien, Andorra | [Katalanisch (Català)](../ca/README.md) | `ca` | ~10 Mio. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 75 | Spanien, Mexiko, Argentinien, Kolumbien | [Spanisch (Español)](../es/README.md) | `es` | ~560 Mio. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 76 | Spanien, Frankreich | [Baskisch (Euskara)](../eu/README.md) | `eu` | ~0.8 Mio. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 77 | Spanien | [Galicisch (Galego)](../gl/README.md) | `gl` | ~2.4 Mio. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 78 | Sri Lanka | [Singhalesisch (සිංහල)](../si/README.md) | `si` | ~17 Mio. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 79 | Syrien, Irak, Libanon | [Syrisch (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgisch | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 80 | Südafrika, Namibia | [Afrikaans](../af/README.md) | `af` | ~17 Mio. | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 81 | Südafrika | [Xhosa (isiXhosa)](../xh/README.md) | `xh` | ~20 Mio. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 82 | Südafrika | [Zulu (isiZulu)](../zu/README.md) | `zu` | ~28 Mio. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 83 | Südkorea, Nordkorea | [Koreanisch (한국어)](../ko/README.md) | `ko` | ~82 Mio. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 84 | Tadschikistan | [Tadschikisch (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 Mio. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 85 | Tansania, Kenia, Uganda, Kongo-Kinshasa | [Suaheli (Kiswahili)](../sw/README.md) | `sw` | ~100 Mio. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 86 | Thailand | [Thailändisch (ไทย)](../th/README.md) | `th` | ~61 Mio. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 87 | Tschechien | [Tschechisch (Čeština)](../cs/README.md) | `cs` | ~10.7 Mio. | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 88 | Turkmenistan | [Turkmenisch (Türkmençe)](../tk/README.md) | `tk` | ~7 Mio. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 89 | Türkei, Irak, Iran, Syrien | [Kurdisch (Kurdî)](../ku/README.md) | `ku` | ~30 Mio. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 90 | Türkei, Zypern | [Türkisch (Türkçe)](../tr/README.md) | `tr` | ~88 Mio. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 91 | Ukraine | [Ukrainisch (Українська)](../uk/README.md) | `uk` | ~35 Mio. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 92 | Ungarn | [Ungarisch (Magyar)](../hu/README.md) | `hu` | ~13 Mio. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 93 | Usbekistan, Afghanistan | [Usbekisch (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 Mio. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 94 | Vatikanstadt | [Latein (Latina)](../la/README.md) | `la` | liturgisch | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 95 | Vereinigte Staaten, Vereinigtes Königreich, Kanada, Australien | [Englisch (English)](../en/README.md) | `en` | ~1 500 Mio. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 96 | Vereinigtes Königreich | [Walisisch (Cymraeg)](../cy/README.md) | `cy` | ~0.9 Mio. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 97 | Vereinigtes Königreich | [Gälisch (Schottland) (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 Mio. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 98 | Vietnam | [Vietnamesisch (Tiếng Việt)](../vi/README.md) | `vi` | ~86 Mio. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 99 | Ägypten, Saudi-Arabien, Irak, Marokko | [Arabisch (العربية)](../ara/README.md) | `ara` | ~380 Mio. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 100 | Äthiopien, Kenia | [Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 Mio. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 101 | Äthiopien | [Amharisch (አማርኛ)](../am/README.md) | `am` | ~57 Mio. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 102 | Indien | [Marathi (मराठी)](../mr/README.md) | `mr` | ~95 Mio. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Indien | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 Mio. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Indien | [Assamesisch (অসমীয়া)](../as/README.md) | `as` | ~15 Mio. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Indien | [Gujarati (ગુજરાતી)](../gu/README.md) | `gu` | ~60 Mio. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Indien | [Oriya (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 Mio. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Indien, Sri Lanka, Singapur | [Tamil (தமிழ்)](../tam/README.md) | `tam` | ~85 Mio. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Indien | [Telugu (తెలుగు)](../te/README.md) | `te` | ~95 Mio. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Indien | [Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 Mio. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Indien | [Malayalam (മലയാളം)](../ml/README.md) | `ml` | ~38 Mio. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
