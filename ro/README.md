# Biblia — Română (`ro`)

- **Cod limbă**: `ro`
- **Fișier XML**: [`robible.xml`](./robible.xml) (5.04 MB)
- **Țări**: România, Republica Moldova
- **Vorbitori**: ~24 mil.
- **Traducere**: Dumitru Cornilescu
- **Conținut**: **66 cărți**, **1189 capitole**, **31 375 versete**

## Format XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="ro">Biblia — Dumitru Cornilescu</version>
	</descripion>
	<chapterviews>
		<chapter name="Capitol"/>
		<psalom name="Psalmii"/>
	</chapterviews>
	<booknames>
		<book name="Geneza" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">La început, Dumnezeu a făcut cerurile şi pămîntul.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("robible.xml")  # Încărcarea fișierului XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Afișare: cartea 1, capitolul 1, versetul 1
```

## Harta acoperirii mondiale (110 limbi)

![Harta acoperirii mondiale (110 limbi)](../world_coverage_110.svg)

## Toate cele 110 limbi ale proiectului (grupate pe țări)

| # | Țară | Limbă | Cod limbă | Vorbitori | Capitole / Versete | XML | Traducere |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afganistan, Pakistan | [Paștună (پښتو)](../ps/README.md) | `ps` | ~55 mil. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Africa de Sud, Namibia | [Afrikaans](../af/README.md) | `af` | ~17 mil. | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 3 | Africa de Sud | [Xhosa (isiXhosa)](../xh/README.md) | `xh` | ~20 mil. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 4 | Africa de Sud | [Zulu (isiZulu)](../zu/README.md) | `zu` | ~28 mil. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 5 | Albania, Kosovo | [Albaneză (Shqip)](../sq/README.md) | `sq` | ~7.5 mil. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 6 | Armenia | [Armeană (Հայերեն)](../hy/README.md) | `hy` | ~6 mil. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 7 | Azerbaidjan | [Azeră (Azərbaycan)](../az/README.md) | `az` | ~35 mil. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 8 | Bangladesh, India | [Bengaleză (বাংলা)](../bn/README.md) | `bn` | ~270 mil. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 9 | Belarus | [Belarusă (Беларуская)](../be/README.md) | `be` | ~6 mil. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 10 | Bosnia și Herțegovina | [Bosniacă (Bosanski)](../bs/README.md) | `bs` | ~2.5 mil. | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 11 | Brazilia, Portugalia, Angola, Mozambic | [Portugheză (Português)](../pt/README.md) | `pt` | ~265 mil. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 12 | Bulgaria | [Bulgară (Български)](../bg/README.md) | `bg` | ~8 mil. | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 13 | Cambodgia | [Khmeră (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 mil. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 14 | Cehia | [Cehă (Čeština)](../cs/README.md) | `cs` | ~10.7 mil. | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 15 | China, Kazahstan | [Uigură (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 mil. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 16 | China, Taiwan, Singapore | [Chineză (中文)](../zh/README.md) | `zh` | ~1 140 mil. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 17 | Congo - Kinshasa, Congo - Brazzaville | [Lingala (Lingála)](../ln/README.md) | `ln` | ~40 mil. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 18 | Coreea de Sud, Coreea de Nord | [Coreeană (한국어)](../ko/README.md) | `ko` | ~82 mil. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 19 | Croația, Bosnia și Herțegovina | [Croată (Hrvatski)](../hr/README.md) | `hr` | ~5.5 mil. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 20 | Danemarca, Groenlanda | [Daneză (Dansk)](../da/README.md) | `da` | ~6 mil. | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 21 | Egipt, Arabia Saudită, Irak, Maroc | [Arabă (العربية)](../ara/README.md) | `ara` | ~380 mil. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 22 | Eritreea, Etiopia | [Tigrină (ትግርኛ)](../ti/README.md) | `ti` | ~9 mil. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 23 | Estonia | [Estonă (Eesti)](../et/README.md) | `et` | ~1.1 mil. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 24 | Etiopia, Kenya | [Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 mil. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 25 | Etiopia | [Amharică (አማርኛ)](../am/README.md) | `am` | ~57 mil. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 26 | Filipine | [Cebuană (Cebuano)](../ceb/README.md) | `ceb` | ~25 mil. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 27 | Filipine | [Filipineză (Tagalog)](../tl/README.md) | `tl` | ~83 mil. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 28 | Finlanda | [Finlandeză (Suomi)](../fi/README.md) | `fi` | ~5.5 mil. | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 29 | Franța, Belgia, Elveția, Canada | [Franceză (Français)](../fr/README.md) | `fr` | ~310 mil. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 30 | Georgia | [Georgiană (ქართული)](../ka/README.md) | `ka` | ~4 mil. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 31 | Germania, Austria, Elveția | [Germană (Deutsch)](../de/README.md) | `de` | ~130 mil. | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 32 | Grecia, Cipru | [Greacă (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 mil. | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 33 | Haiti | [Haitiană (Kreyòl)](../ht/README.md) | `ht` | ~12 mil. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 34 | Indonezia | [Indoneziană (Bahasa Indonesia)](../id/README.md) | `id` | ~200 mil. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 35 | Indonezia | [Javaneză (Basa Jawa)](../jv/README.md) | `jv` | ~80 mil. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 36 | Indonezia | [Sundaneză (Basa Sunda)](../su/README.md) | `su` | ~42 mil. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 37 | Internațional | [Esperanto](../eo/README.md) | `eo` | ~2 mil. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 38 | Iran, Afganistan | [Persană (فارسی)](../fa/README.md) | `fa` | ~110 mil. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 39 | Irlanda | [Irlandeză (Gaeilge)](../ga/README.md) | `ga` | ~1.8 mil. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 40 | Islanda | [Islandeză (Íslenska)](../is/README.md) | `is` | ~0.38 mil. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 41 | Israel | [Ebraică (עברית)](../heb/README.md) | `heb` | ~9.5 mil. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 42 | Italia, Elveția | [Italiană (Italiano)](../it/README.md) | `it` | ~68 mil. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 43 | Japonia | [Japoneză (日本語)](../jap/README.md) | `jap` | ~125 mil. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 44 | Kazahstan | [Kazahă (Қазақша)](../kk/README.md) | `kk` | ~16 mil. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 45 | Kârgâzstan | [Kârgâză (Кыргызча)](../ky/README.md) | `ky` | ~5 mil. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 46 | Laos | [Laoțiană (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 mil. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 47 | Letonia | [Letonă (Latviešu)](../lv/README.md) | `lv` | ~1.8 mil. | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 48 | Lituania | [Lituaniană (Lietuvių)](../lt/README.md) | `lt` | ~3 mil. | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 49 | Macedonia de Nord | [Macedoneană (Македонски)](../mk/README.md) | `mk` | ~2 mil. | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 50 | Madagascar | [Malgașă (Malagasy)](../mg/README.md) | `mg` | ~25 mil. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 51 | Malaysia, Brunei, Singapore | [Malaeză (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 mil. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 52 | Malta | [Malteză (Malti)](../mt/README.md) | `mt` | ~0.5 mil. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 53 | Mongolia, China | [Mongolă (Монгол)](../mn/README.md) | `mn` | ~6 mil. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 54 | Myanmar (Birmania) | [Birmană (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 mil. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 55 | Nepal, India, Bhutan | [Nepaleză (नेपाली)](../ne/README.md) | `ne` | ~25 mil. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 56 | Nigeria, Niger, Ghana | [Hausa](../ha/README.md) | `ha` | ~75 mil. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 57 | Nigeria | [Igbo](../ig/README.md) | `ig` | ~30 mil. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 58 | Nigeria, Benin, Togo | [Yoruba (Yorùbá)](../yo/README.md) | `yo` | ~45 mil. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 59 | Norvegia | [Norvegiană (Norsk)](../no/README.md) | `no` | ~5.5 mil. | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 60 | Noua Zeelandă | [Maori (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 mil. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 61 | Pakistan, India | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 mil. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 62 | Pakistan, India | [Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 mil. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 63 | Pakistan, India | [Punjabi (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 mil. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 64 | Paraguay, Argentina | [Guarani (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 mil. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 65 | Peru, Bolivia, Ecuador | [Quechua (Runasimi)](../qu/README.md) | `qu` | ~8 mil. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 66 | Polonia | [Poloneză (Polski)](../pl/README.md) | `pl` | ~40 mil. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 67 | Regatul Unit | [Galeză (Cymraeg)](../cy/README.md) | `cy` | ~0.9 mil. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 68 | Regatul Unit | [Gaelică scoțiană (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 mil. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 69 | România, Republica Moldova | **▶ Română** | `ro` | ~24 mil. | 1189 / 31 375 | [`robible.xml`](./robible.xml) | Dumitru Cornilescu |
| 70 | Rusia | [Bașkiră (Башҡортса)](../ba/README.md) | `ba` | ~1.2 mil. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 71 | Rusia | [Cecenă (Нохчийн)](../ce/README.md) | `ce` | ~1.5 mil. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 72 | Rusia, Belarus, Kazahstan | [Rusă (Русский)](../ru/README.md) | `ru` | ~255 mil. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 73 | Rusia, Belarus, Ucraina, Serbia | [Slavonă (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgică | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 74 | Rusia | [Tătară (Татарча)](../tt/README.md) | `tt` | ~5 mil. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 75 | Rusia | [Ciuvașă (Чӑвашла)](../cv/README.md) | `cv` | ~1 mil. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 76 | Rwanda, Uganda, Congo - Kinshasa | [Kinyarwanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 mil. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 77 | Serbia, Muntenegru, Bosnia și Herțegovina | [Sârbă (Српски)](../sr/README.md) | `sr` | ~9 mil. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 78 | Siria, Irak, Liban | [Siriacă (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgică | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 79 | Slovacia | [Slovacă (Slovenčina)](../sk/README.md) | `sk` | ~5.4 mil. | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 80 | Slovenia | [Slovenă (Slovenščina)](../sl/README.md) | `sl` | ~2.5 mil. | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 81 | Somalia, Etiopia, Djibouti | [Somaleză (Soomaali)](../so/README.md) | `so` | ~22 mil. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 82 | Spania, Andorra | [Catalană (Català)](../ca/README.md) | `ca` | ~10 mil. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 83 | Spania, Mexic, Argentina, Columbia | [Spaniolă (Español)](../es/README.md) | `es` | ~560 mil. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 84 | Spania, Franța | [Bască (Euskara)](../eu/README.md) | `eu` | ~0.8 mil. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 85 | Spania | [Galiciană (Galego)](../gl/README.md) | `gl` | ~2.4 mil. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 86 | Sri Lanka | [Singhaleză (සිංහල)](../si/README.md) | `si` | ~17 mil. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 87 | Statele Unite ale Americii, Regatul Unit, Canada, Australia | [Engleză (English)](../en/README.md) | `en` | ~1 500 mil. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 88 | Statul Cetății Vaticanului | [Latină (Latina)](../la/README.md) | `la` | liturgică | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 89 | Suedia, Finlanda | [Suedeză (Svenska)](../sv/README.md) | `sv` | ~10.5 mil. | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 90 | Tadjikistan | [Tadjică (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 mil. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 91 | Tanzania, Kenya, Uganda, Congo - Kinshasa | [Swahili (Kiswahili)](../sw/README.md) | `sw` | ~100 mil. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 92 | Thailanda | [Thailandeză (ไทย)](../th/README.md) | `th` | ~61 mil. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 93 | Turcia, Irak, Iran, Siria | [Kurdă (Kurdî)](../ku/README.md) | `ku` | ~30 mil. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 94 | Turcia, Cipru | [Turcă (Türkçe)](../tr/README.md) | `tr` | ~88 mil. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 95 | Turkmenistan | [Turkmenă (Türkmençe)](../tk/README.md) | `tk` | ~7 mil. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 96 | Ucraina | [Ucraineană (Українська)](../uk/README.md) | `uk` | ~35 mil. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 97 | Ungaria | [Maghiară (Magyar)](../hu/README.md) | `hu` | ~13 mil. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 98 | Uzbekistan, Afganistan | [Uzbecă (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 mil. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 99 | Vietnam | [Vietnameză (Tiếng Việt)](../vi/README.md) | `vi` | ~86 mil. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 100 | Zimbabwe, Mozambic | [Shona (chiShona)](../sn/README.md) | `sn` | ~14 mil. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 101 | Țările de Jos, Belgia, Suriname | [Neerlandeză (Nederlands)](../du/README.md) | `du` | ~25 mil. | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 102 | India | [Marathi (मराठी)](../mr/README.md) | `mr` | ~95 mil. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | India | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 mil. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | India | [Asameză (অসমীয়া)](../as/README.md) | `as` | ~15 mil. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | India | [Gujarati (ગુજરાતી)](../gu/README.md) | `gu` | ~60 mil. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | India | [Odia (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 mil. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | India, Sri Lanka, Singapore | [Tamilă (தமிழ்)](../tam/README.md) | `tam` | ~85 mil. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | India | [Telugu (తెలుగు)](../te/README.md) | `te` | ~95 mil. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | India | [Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 mil. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | India | [Malayalam (മലയാളം)](../ml/README.md) | `ml` | ~38 mil. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
