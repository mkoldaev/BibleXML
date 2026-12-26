# Bibelen — Norsk (`no`)

- **Språkkode**: `no`
- **XML-fil**: [`nobible.xml`](./nobible.xml) (4.65 MB)
- **Land**: Norge
- **Talere**: ~5.5 mill.
- **Oversettelse**: Det Norsk Bibelselskap (1930)
- **Innhold**: **66 bøker**, **1189 kapitler**, **31 836 vers**

## XML-format (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="no">Bibelen — Det Norsk Bibelselskap (1930)</version>
	</descripion>
	<chapterviews>
		<chapter name="Kapittel"/>
		<psalom name="Salmene"/>
	</chapterviews>
	<booknames>
		<book name="1. Mosebok" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">I begynnelsen skapte Gud himmelen og jorden.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("nobible.xml")  # Last inn XML-filen
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Skriv ut bok 1, kapittel 1, vers 1
```

## Verdenskart over dekning (110 språk)

![Verdenskart over dekning (110 språk)](../world_coverage_110.svg)

## Alle 110 språk i prosjektet (gruppert etter land)

| # | Land | Språk | Språkkode | Talere | Kapitler / Vers | XML | Oversettelse |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afghanistan, Pakistan | [Pashto (پښتو)](../ps/README.md) | `ps` | ~55 mill. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Albania, Kosovo | [Albansk (Shqip)](../sq/README.md) | `sq` | ~7.5 mill. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Armenia | [Armensk (Հայերեն)](../hy/README.md) | `hy` | ~6 mill. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | Aserbajdsjan | [Aserbajdsjansk (Azərbaycan)](../az/README.md) | `az` | ~35 mill. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 5 | Bangladesh, India | [Bengali (বাংলা)](../bn/README.md) | `bn` | ~270 mill. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 6 | Bosnia-Hercegovina | [Bosnisk (Bosanski)](../bs/README.md) | `bs` | ~2.5 mill. | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 7 | Brasil, Portugal, Angola, Mosambik | [Portugisisk (Português)](../pt/README.md) | `pt` | ~265 mill. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 8 | Bulgaria | [Bulgarsk (Български)](../bg/README.md) | `bg` | ~8 mill. | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 9 | Danmark, Grønland | [Dansk](../da/README.md) | `da` | ~6 mill. | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 10 | Egypt, Saudi-Arabia, Irak, Marokko | [Arabisk (العربية)](../ara/README.md) | `ara` | ~380 mill. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 11 | Eritrea, Etiopia | [Tigrinja (ትግርኛ)](../ti/README.md) | `ti` | ~9 mill. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 12 | Estland | [Estisk (Eesti)](../et/README.md) | `et` | ~1.1 mill. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 13 | Etiopia, Kenya | [Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 mill. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 14 | Etiopia | [Amharisk (አማርኛ)](../am/README.md) | `am` | ~57 mill. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 15 | Filippinene | [Cebuansk (Cebuano)](../ceb/README.md) | `ceb` | ~25 mill. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 16 | Filippinene | [Filipino (Tagalog)](../tl/README.md) | `tl` | ~83 mill. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 17 | Finland | [Finsk (Suomi)](../fi/README.md) | `fi` | ~5.5 mill. | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 18 | Frankrike, Belgia, Sveits, Canada | [Fransk (Français)](../fr/README.md) | `fr` | ~310 mill. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 19 | Georgia | [Georgisk (ქართული)](../ka/README.md) | `ka` | ~4 mill. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 20 | Haiti | [Haitisk (Kreyòl)](../ht/README.md) | `ht` | ~12 mill. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 21 | Hellas, Kypros | [Gresk (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 mill. | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 22 | Hviterussland | [Hviterussisk (Беларуская)](../be/README.md) | `be` | ~6 mill. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 23 | Indonesia | [Indonesisk (Bahasa Indonesia)](../id/README.md) | `id` | ~200 mill. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 24 | Indonesia | [Javanesisk (Basa Jawa)](../jv/README.md) | `jv` | ~80 mill. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 25 | Indonesia | [Sundanesisk (Basa Sunda)](../su/README.md) | `su` | ~42 mill. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 26 | Internasjonal | [Esperanto](../eo/README.md) | `eo` | ~2 mill. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 27 | Iran, Afghanistan | [Persisk (فارسی)](../fa/README.md) | `fa` | ~110 mill. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 28 | Irland | [Irsk (Gaeilge)](../ga/README.md) | `ga` | ~1.8 mill. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 29 | Island | [Islandsk (Íslenska)](../is/README.md) | `is` | ~0.38 mill. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 30 | Israel | [Hebraisk (עברית)](../heb/README.md) | `heb` | ~9.5 mill. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 31 | Italia, Sveits | [Italiensk (Italiano)](../it/README.md) | `it` | ~68 mill. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 32 | Japan | [Japansk (日本語)](../jap/README.md) | `jap` | ~125 mill. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 33 | Kambodsja | [Khmer (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 mill. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 34 | Kasakhstan | [Kasakhisk (Қазақша)](../kk/README.md) | `kk` | ~16 mill. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 35 | Kina, Kasakhstan | [Uigurisk (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 mill. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 36 | Kina, Taiwan, Singapore | [Kinesisk (中文)](../zh/README.md) | `zh` | ~1 140 mill. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 37 | Kirgisistan | [Kirgisisk (Кыргызча)](../ky/README.md) | `ky` | ~5 mill. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 38 | Kongo, Kongo-Brazzaville | [Lingala (Lingála)](../ln/README.md) | `ln` | ~40 mill. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 39 | Kroatia, Bosnia-Hercegovina | [Kroatisk (Hrvatski)](../hr/README.md) | `hr` | ~5.5 mill. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 40 | Laos | [Laotisk (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 mill. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 41 | Latvia | [Latvisk (Latviešu)](../lv/README.md) | `lv` | ~1.8 mill. | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 42 | Litauen | [Litauisk (Lietuvių)](../lt/README.md) | `lt` | ~3 mill. | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 43 | Madagaskar | [Gassisk (Malagasy)](../mg/README.md) | `mg` | ~25 mill. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 44 | Malaysia, Brunei, Singapore | [Malayisk (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 mill. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 45 | Malta | [Maltesisk (Malti)](../mt/README.md) | `mt` | ~0.5 mill. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 46 | Mongolia, Kina | [Mongolsk (Монгол)](../mn/README.md) | `mn` | ~6 mill. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 47 | Myanmar (Burma) | [Burmesisk (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 mill. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 48 | Nederland, Belgia, Surinam | [Nederlandsk (Nederlands)](../du/README.md) | `du` | ~25 mill. | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 49 | Nepal, India, Bhutan | [Nepali (नेपाली)](../ne/README.md) | `ne` | ~25 mill. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 50 | New Zealand | [Maori (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 mill. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 51 | Nigeria, Niger, Ghana | [Hausa](../ha/README.md) | `ha` | ~75 mill. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 52 | Nigeria | [Ibo (Igbo)](../ig/README.md) | `ig` | ~30 mill. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 53 | Nigeria, Benin, Togo | [Joruba (Yorùbá)](../yo/README.md) | `yo` | ~45 mill. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 54 | Nord-Makedonia | [Makedonsk (Македонски)](../mk/README.md) | `mk` | ~2 mill. | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 55 | Norge | **▶ Norsk** | `no` | ~5.5 mill. | 1189 / 31 836 | [`nobible.xml`](./nobible.xml) | Det Norsk Bibelselskap (1930) |
| 56 | Pakistan, India | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 mill. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 57 | Pakistan, India | [Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 mill. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 58 | Pakistan, India | [Panjabi (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 mill. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 59 | Paraguay, Argentina | [Guarani (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 mill. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 60 | Peru, Bolivia, Ecuador | [Quechua (Runasimi)](../qu/README.md) | `qu` | ~8 mill. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 61 | Polen | [Polsk (Polski)](../pl/README.md) | `pl` | ~40 mill. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 62 | Romania, Moldova | [Rumensk (Română)](../ro/README.md) | `ro` | ~24 mill. | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 63 | Russland | [Basjkirsk (Башҡортса)](../ba/README.md) | `ba` | ~1.2 mill. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 64 | Russland | [Tsjetsjensk (Нохчийн)](../ce/README.md) | `ce` | ~1.5 mill. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 65 | Russland, Hviterussland, Kasakhstan | [Russisk (Русский)](../ru/README.md) | `ru` | ~255 mill. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 66 | Russland, Hviterussland, Ukraina, Serbia | [Kirkeslavisk (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgisk | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 67 | Russland | [Tatarisk (Татарча)](../tt/README.md) | `tt` | ~5 mill. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 68 | Russland | [Tsjuvasjisk (Чӑвашла)](../cv/README.md) | `cv` | ~1 mill. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 69 | Rwanda, Uganda, Kongo | [Kinyarwanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 mill. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 70 | Serbia, Montenegro, Bosnia-Hercegovina | [Serbisk (Српски)](../sr/README.md) | `sr` | ~9 mill. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 71 | Slovakia | [Slovakisk (Slovenčina)](../sk/README.md) | `sk` | ~5.4 mill. | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 72 | Slovenia | [Slovensk (Slovenščina)](../sl/README.md) | `sl` | ~2.5 mill. | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 73 | Somalia, Etiopia, Djibouti | [Somali (Soomaali)](../so/README.md) | `so` | ~22 mill. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 74 | Spania, Andorra | [Katalansk (Català)](../ca/README.md) | `ca` | ~10 mill. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 75 | Spania, Mexico, Argentina, Colombia | [Spansk (Español)](../es/README.md) | `es` | ~560 mill. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 76 | Spania, Frankrike | [Baskisk (Euskara)](../eu/README.md) | `eu` | ~0.8 mill. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 77 | Spania | [Galisisk (Galego)](../gl/README.md) | `gl` | ~2.4 mill. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 78 | Sri Lanka | [Singalesisk (සිංහල)](../si/README.md) | `si` | ~17 mill. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 79 | Storbritannia | [Walisisk (Cymraeg)](../cy/README.md) | `cy` | ~0.9 mill. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 80 | Storbritannia | [Skotsk-gælisk (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 mill. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 81 | Sverige, Finland | [Svensk (Svenska)](../sv/README.md) | `sv` | ~10.5 mill. | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 82 | Syria, Irak, Libanon | [Syriakisk (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgisk | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 83 | Sør-Afrika, Namibia | [Afrikaans](../af/README.md) | `af` | ~17 mill. | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 84 | Sør-Afrika | [Xhosa (isiXhosa)](../xh/README.md) | `xh` | ~20 mill. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 85 | Sør-Afrika | [Zulu (isiZulu)](../zu/README.md) | `zu` | ~28 mill. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 86 | Sør-Korea, Nord-Korea | [Koreansk (한국어)](../ko/README.md) | `ko` | ~82 mill. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 87 | Tadsjikistan | [Tadsjikisk (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 mill. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 88 | Tanzania, Kenya, Uganda, Kongo | [Swahili (Kiswahili)](../sw/README.md) | `sw` | ~100 mill. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 89 | Thailand | [Thai (ไทย)](../th/README.md) | `th` | ~61 mill. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 90 | Tsjekkia | [Tsjekkisk (Čeština)](../cs/README.md) | `cs` | ~10.7 mill. | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 91 | Turkmenistan | [Turkmensk (Türkmençe)](../tk/README.md) | `tk` | ~7 mill. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 92 | Tyrkia, Irak, Iran, Syria | [Kurdisk (Kurdî)](../ku/README.md) | `ku` | ~30 mill. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 93 | Tyrkia, Kypros | [Tyrkisk (Türkçe)](../tr/README.md) | `tr` | ~88 mill. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 94 | Tyskland, Østerrike, Sveits | [Tysk (Deutsch)](../de/README.md) | `de` | ~130 mill. | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 95 | Ukraina | [Ukrainsk (Українська)](../uk/README.md) | `uk` | ~35 mill. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 96 | Ungarn | [Ungarsk (Magyar)](../hu/README.md) | `hu` | ~13 mill. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 97 | USA, Storbritannia, Canada, Australia | [Engelsk (English)](../en/README.md) | `en` | ~1 500 mill. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 98 | Usbekistan, Afghanistan | [Usbekisk (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 mill. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 99 | Vatikanstaten | [Latin (Latina)](../la/README.md) | `la` | liturgisk | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 100 | Vietnam | [Vietnamesisk (Tiếng Việt)](../vi/README.md) | `vi` | ~86 mill. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 101 | Zimbabwe, Mosambik | [Shona (chiShona)](../sn/README.md) | `sn` | ~14 mill. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 102 | India | [Marathi (मराठी)](../mr/README.md) | `mr` | ~95 mill. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | India | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 mill. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | India | [Assamesisk (অসমীয়া)](../as/README.md) | `as` | ~15 mill. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | India | [Gujarati (ગુજરાતી)](../gu/README.md) | `gu` | ~60 mill. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | India | [Odia (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 mill. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | India, Sri Lanka, Singapore | [Tamil (தமிழ்)](../tam/README.md) | `tam` | ~85 mill. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | India | [Telugu (తెలుగు)](../te/README.md) | `te` | ~95 mill. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | India | [Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 mill. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | India | [Malayalam (മലയാളം)](../ml/README.md) | `ml` | ~38 mill. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
