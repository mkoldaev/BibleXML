# Bibelen — Dansk (`da`)

- **Sprogkode**: `da`
- **XML-fil**: [`dabible.xml`](./dabible.xml) (4.48 MB)
- **Lande**: Danmark, Grønland
- **Talere**: ~6 mio.
- **Oversættelse**: Dansk Bibel (1931/1933)
- **Indhold**: **66 bøger**, **1189 kapitler**, **31 375 vers**

## XML-format (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="da">Bibelen — Dansk Bibel (1931/1933)</version>
	</descripion>
	<chapterviews>
		<chapter name="Kapitel"/>
		<psalom name="Salmernes Bog"/>
	</chapterviews>
	<booknames>
		<book name="1. Mosebog" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">I Begyndelsen skabte Gud Himmelen og Jorden.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("dabible.xml")  # Indlæs XML-filen
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Udskriv bog 1, kapitel 1, vers 1
```

## Verdenskort over dækning (110 sprog)

![Verdenskort over dækning (110 sprog)](../world_coverage_110.svg)

## Alle 110 sprog i projektet (grupperet efter land)

| # | Land | Sprog | Sprogkode | Talere | Kapitler / Vers | XML | Oversættelse |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afghanistan, Pakistan | [Pashto (پښتو)](../ps/README.md) | `ps` | ~55 mio. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Albanien, Kosovo | [Albansk (Shqip)](../sq/README.md) | `sq` | ~7.5 mio. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Armenien | [Armensk (Հայերեն)](../hy/README.md) | `hy` | ~6 mio. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | Aserbajdsjan | [Aserbajdsjansk (Azərbaycan)](../az/README.md) | `az` | ~35 mio. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 5 | Bangladesh, Indien | [Bengali (বাংলা)](../bn/README.md) | `bn` | ~270 mio. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 6 | Bosnien-Hercegovina | [Bosnisk (Bosanski)](../bs/README.md) | `bs` | ~2.5 mio. | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 7 | Brasilien, Portugal, Angola, Mozambique | [Portugisisk (Português)](../pt/README.md) | `pt` | ~265 mio. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 8 | Bulgarien | [Bulgarsk (Български)](../bg/README.md) | `bg` | ~8 mio. | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 9 | Cambodja | [Khmer (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 mio. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 10 | Congo-Kinshasa, Congo-Brazzaville | [Lingala (Lingála)](../ln/README.md) | `ln` | ~40 mio. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 11 | Danmark, Grønland | **▶ Dansk** | `da` | ~6 mio. | 1189 / 31 375 | [`dabible.xml`](./dabible.xml) | Dansk Bibel (1931/1933) |
| 12 | Egypten, Saudi-Arabien, Irak, Marokko | [Arabisk (العربية)](../ara/README.md) | `ara` | ~380 mio. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 13 | Eritrea, Etiopien | [Tigrinya (ትግርኛ)](../ti/README.md) | `ti` | ~9 mio. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 14 | Estland | [Estisk (Eesti)](../et/README.md) | `et` | ~1.1 mio. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 15 | Etiopien, Kenya | [Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 mio. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 16 | Etiopien | [Amharisk (አማርኛ)](../am/README.md) | `am` | ~57 mio. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 17 | Filippinerne | [Cebuano](../ceb/README.md) | `ceb` | ~25 mio. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 18 | Filippinerne | [Filippinsk (Tagalog)](../tl/README.md) | `tl` | ~83 mio. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 19 | Finland | [Finsk (Suomi)](../fi/README.md) | `fi` | ~5.5 mio. | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 20 | Frankrig, Belgien, Schweiz, Canada | [Fransk (Français)](../fr/README.md) | `fr` | ~310 mio. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 21 | Georgien | [Georgisk (ქართული)](../ka/README.md) | `ka` | ~4 mio. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 22 | Grækenland, Cypern | [Græsk (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 mio. | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 23 | Haiti | [Haitisk (Kreyòl)](../ht/README.md) | `ht` | ~12 mio. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 24 | Holland, Belgien, Surinam | [Hollandsk (Nederlands)](../du/README.md) | `du` | ~25 mio. | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 25 | Hviderusland | [Hviderussisk (Беларуская)](../be/README.md) | `be` | ~6 mio. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 26 | Indonesien | [Indonesisk (Bahasa Indonesia)](../id/README.md) | `id` | ~200 mio. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 27 | Indonesien | [Javanesisk (Basa Jawa)](../jv/README.md) | `jv` | ~80 mio. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 28 | Indonesien | [Sundanesisk (Basa Sunda)](../su/README.md) | `su` | ~42 mio. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 29 | International | [Esperanto](../eo/README.md) | `eo` | ~2 mio. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 30 | Iran, Afghanistan | [Persisk (فارسی)](../fa/README.md) | `fa` | ~110 mio. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 31 | Irland | [Irsk (Gaeilge)](../ga/README.md) | `ga` | ~1.8 mio. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 32 | Island | [Islandsk (Íslenska)](../is/README.md) | `is` | ~0.38 mio. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 33 | Israel | [Hebraisk (עברית)](../heb/README.md) | `heb` | ~9.5 mio. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 34 | Italien, Schweiz | [Italiensk (Italiano)](../it/README.md) | `it` | ~68 mio. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 35 | Japan | [Japansk (日本語)](../jap/README.md) | `jap` | ~125 mio. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 36 | Kasakhstan | [Kasakhisk (Қазақша)](../kk/README.md) | `kk` | ~16 mio. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 37 | Kina, Kasakhstan | [Uygurisk (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 mio. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 38 | Kina, Taiwan, Singapore | [Kinesisk (中文)](../zh/README.md) | `zh` | ~1 140 mio. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 39 | Kirgisistan | [Kirgisisk (Кыргызча)](../ky/README.md) | `ky` | ~5 mio. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 40 | Kroatien, Bosnien-Hercegovina | [Kroatisk (Hrvatski)](../hr/README.md) | `hr` | ~5.5 mio. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 41 | Laos | [Lao (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 mio. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 42 | Letland | [Lettisk (Latviešu)](../lv/README.md) | `lv` | ~1.8 mio. | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 43 | Litauen | [Litauisk (Lietuvių)](../lt/README.md) | `lt` | ~3 mio. | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 44 | Madagaskar | [Malagassisk (Malagasy)](../mg/README.md) | `mg` | ~25 mio. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 45 | Malaysia, Brunei, Singapore | [Malajisk (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 mio. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 46 | Malta | [Maltesisk (Malti)](../mt/README.md) | `mt` | ~0.5 mio. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 47 | Mongoliet, Kina | [Mongolsk (Монгол)](../mn/README.md) | `mn` | ~6 mio. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 48 | Myanmar (Burma) | [Burmesisk (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 mio. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 49 | Nepal, Indien, Bhutan | [Nepalesisk (नेपाली)](../ne/README.md) | `ne` | ~25 mio. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 50 | New Zealand | [Maori (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 mio. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 51 | Nigeria, Niger, Ghana | [Hausa](../ha/README.md) | `ha` | ~75 mio. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 52 | Nigeria | [Igbo](../ig/README.md) | `ig` | ~30 mio. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 53 | Nigeria, Benin, Togo | [Yoruba (Yorùbá)](../yo/README.md) | `yo` | ~45 mio. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 54 | Nordmakedonien | [Makedonsk (Македонски)](../mk/README.md) | `mk` | ~2 mio. | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 55 | Norge | [Norsk](../no/README.md) | `no` | ~5.5 mio. | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 56 | Pakistan, Indien | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 mio. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 57 | Pakistan, Indien | [Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 mio. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 58 | Pakistan, Indien | [Punjabisk (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 mio. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 59 | Paraguay, Argentina | [Guarani (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 mio. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 60 | Peru, Bolivia, Ecuador | [Quechua (Runasimi)](../qu/README.md) | `qu` | ~8 mio. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 61 | Polen | [Polsk (Polski)](../pl/README.md) | `pl` | ~40 mio. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 62 | Rumænien, Moldova | [Rumænsk (Română)](../ro/README.md) | `ro` | ~24 mio. | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 63 | Rusland | [Bashkir (Башҡортса)](../ba/README.md) | `ba` | ~1.2 mio. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 64 | Rusland | [Tjetjensk (Нохчийн)](../ce/README.md) | `ce` | ~1.5 mio. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 65 | Rusland, Hviderusland, Kasakhstan | [Russisk (Русский)](../ru/README.md) | `ru` | ~255 mio. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 66 | Rusland, Hviderusland, Ukraine, Serbien | [Kirkeslavisk (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgisk | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 67 | Rusland | [Tatarisk (Татарча)](../tt/README.md) | `tt` | ~5 mio. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 68 | Rusland | [Chuvash (Чӑвашла)](../cv/README.md) | `cv` | ~1 mio. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 69 | Rwanda, Uganda, Congo-Kinshasa | [Kinyarwanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 mio. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 70 | Serbien, Montenegro, Bosnien-Hercegovina | [Serbisk (Српски)](../sr/README.md) | `sr` | ~9 mio. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 71 | Slovakiet | [Slovakisk (Slovenčina)](../sk/README.md) | `sk` | ~5.4 mio. | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 72 | Slovenien | [Slovensk (Slovenščina)](../sl/README.md) | `sl` | ~2.5 mio. | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 73 | Somalia, Etiopien, Djibouti | [Somali (Soomaali)](../so/README.md) | `so` | ~22 mio. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 74 | Spanien, Andorra | [Catalansk (Català)](../ca/README.md) | `ca` | ~10 mio. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 75 | Spanien, Mexico, Argentina, Colombia | [Spansk (Español)](../es/README.md) | `es` | ~560 mio. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 76 | Spanien, Frankrig | [Baskisk (Euskara)](../eu/README.md) | `eu` | ~0.8 mio. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 77 | Spanien | [Galicisk (Galego)](../gl/README.md) | `gl` | ~2.4 mio. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 78 | Sri Lanka | [Singalesisk (සිංහල)](../si/README.md) | `si` | ~17 mio. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 79 | Storbritannien | [Walisisk (Cymraeg)](../cy/README.md) | `cy` | ~0.9 mio. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 80 | Storbritannien | [Skotsk gælisk (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 mio. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 81 | Sverige, Finland | [Svensk (Svenska)](../sv/README.md) | `sv` | ~10.5 mio. | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 82 | Sydafrika, Namibia | [Afrikaans](../af/README.md) | `af` | ~17 mio. | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 83 | Sydafrika | [Xhosa (isiXhosa)](../xh/README.md) | `xh` | ~20 mio. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 84 | Sydafrika | [Zulu (isiZulu)](../zu/README.md) | `zu` | ~28 mio. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 85 | Sydkorea, Nordkorea | [Koreansk (한국어)](../ko/README.md) | `ko` | ~82 mio. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 86 | Syrien, Irak, Libanon | [Syrisk (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgisk | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 87 | Tadsjikistan | [Tadsjikisk (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 mio. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 88 | Tanzania, Kenya, Uganda, Congo-Kinshasa | [Swahili (Kiswahili)](../sw/README.md) | `sw` | ~100 mio. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 89 | Thailand | [Thai (ไทย)](../th/README.md) | `th` | ~61 mio. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 90 | Tjekkiet | [Tjekkisk (Čeština)](../cs/README.md) | `cs` | ~10.7 mio. | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 91 | Turkmenistan | [Turkmensk (Türkmençe)](../tk/README.md) | `tk` | ~7 mio. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 92 | Tyrkiet, Irak, Iran, Syrien | [Kurdisk (Kurdî)](../ku/README.md) | `ku` | ~30 mio. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 93 | Tyrkiet, Cypern | [Tyrkisk (Türkçe)](../tr/README.md) | `tr` | ~88 mio. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 94 | Tyskland, Østrig, Schweiz | [Tysk (Deutsch)](../de/README.md) | `de` | ~130 mio. | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 95 | Ukraine | [Ukrainsk (Українська)](../uk/README.md) | `uk` | ~35 mio. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 96 | Ungarn | [Ungarsk (Magyar)](../hu/README.md) | `hu` | ~13 mio. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 97 | USA, Storbritannien, Canada, Australien | [Engelsk (English)](../en/README.md) | `en` | ~1 500 mio. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 98 | Usbekistan, Afghanistan | [Usbekisk (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 mio. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 99 | Vatikanstaten | [Latin (Latina)](../la/README.md) | `la` | liturgisk | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 100 | Vietnam | [Vietnamesisk (Tiếng Việt)](../vi/README.md) | `vi` | ~86 mio. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 101 | Zimbabwe, Mozambique | [Shona (chiShona)](../sn/README.md) | `sn` | ~14 mio. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 102 | Indien | [Marathisk (मराठी)](../mr/README.md) | `mr` | ~95 mio. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Indien | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 mio. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Indien | [Assamesisk (অসমীয়া)](../as/README.md) | `as` | ~15 mio. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Indien | [Gujarati (ગુજરાતી)](../gu/README.md) | `gu` | ~60 mio. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Indien | [Oriya (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 mio. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Indien, Sri Lanka, Singapore | [Tamil (தமிழ்)](../tam/README.md) | `tam` | ~85 mio. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Indien | [Telugu (తెలుగు)](../te/README.md) | `te` | ~95 mio. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Indien | [Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 mio. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Indien | [Malayalam (മലയാളം)](../ml/README.md) | `ml` | ~38 mio. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
