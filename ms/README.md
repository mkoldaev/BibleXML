# Alkitab — Bahasa Melayu (`ms`)

- **Kod bahasa**: `ms`
- **Fail XML**: [`msbible.xml`](./msbible.xml) (5.30 MB)
- **Negara**: Malaysia, Brunei, Singapura
- **Penutur**: ~30 juta
- **Terjemahan**: Alkitab Berita Baik (1996)
- **Kandungan**: **66 kitab**, **1189 bab**, **31 074 ayat**

## Format XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="ms">Alkitab Berita Baik (1996)</version>
	</descripion>
	<chapterviews>
		<chapter name="Fasal"/>
		<psalom name="Mazmur"/>
	</chapterviews>
	<booknames>
		<book name="Kejadian" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Pada mulanya, ketika Allah mula menciptakan alam semesta,</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("msbible.xml")  # Muatkan fail XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Paparkan kitab 1, fasal 1, ayat 1
```

## Peta Liputan Dunia (110 Bahasa)

![Peta Liputan Dunia (110 Bahasa)](../world_coverage_110.svg)

## Semua 110 Bahasa Projek (dikelompokkan mengikut negara)

| # | Negara | Bahasa | Kod bahasa | Penutur | Bab / Ayat | XML | Terjemahan |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afghanistan, Pakistan | [Pashto (پښتو)](../ps/README.md) | `ps` | ~55 juta | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Afrika Selatan, Namibia | [Afrikaans](../af/README.md) | `af` | ~17 juta | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 3 | Afrika Selatan | [Xhosa (isiXhosa)](../xh/README.md) | `xh` | ~20 juta | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 4 | Afrika Selatan | [Zulu (isiZulu)](../zu/README.md) | `zu` | ~28 juta | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 5 | Albania, Kosovo | [Albania (Shqip)](../sq/README.md) | `sq` | ~7.5 juta | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 6 | Amerika Syarikat, United Kingdom, Kanada, Australia | [Inggeris (English)](../en/README.md) | `en` | ~1 500 juta | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 7 | Antarabangsa | [Esperanto](../eo/README.md) | `eo` | ~2 juta | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 8 | Armenia | [Armenia (Հայերեն)](../hy/README.md) | `hy` | ~6 juta | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 9 | Azerbaijan | [Azerbaijan (Azərbaycan)](../az/README.md) | `az` | ~35 juta | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 10 | Bangladesh, India | [Benggali (বাংলা)](../bn/README.md) | `bn` | ~270 juta | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 11 | Belanda, Belgium, Surinam | [Belanda (Nederlands)](../du/README.md) | `du` | ~25 juta | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 12 | Belarus | [Belarus (Беларуская)](../be/README.md) | `be` | ~6 juta | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 13 | Bosnia dan Herzegovina | [Bosnia (Bosanski)](../bs/README.md) | `bs` | ~2.5 juta | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 14 | Brazil, Portugal, Angola, Mozambique | [Portugis (Português)](../pt/README.md) | `pt` | ~265 juta | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 15 | Bulgaria | [Bulgaria (Български)](../bg/README.md) | `bg` | ~8 juta | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 16 | China, Kazakhstan | [Uyghur (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 juta | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 17 | China, Taiwan, Singapura | [Cina (中文)](../zh/README.md) | `zh` | ~1 140 juta | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 18 | Congo - Kinshasa, Congo - Brazzaville | [Lingala (Lingála)](../ln/README.md) | `ln` | ~40 juta | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 19 | Croatia, Bosnia dan Herzegovina | [Croatia (Hrvatski)](../hr/README.md) | `hr` | ~5.5 juta | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 20 | Czechia | [Czech (Čeština)](../cs/README.md) | `cs` | ~10.7 juta | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 21 | Denmark, Greenland | [Denmark (Dansk)](../da/README.md) | `da` | ~6 juta | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 22 | Eritrea, Ethiopia | [Tigrinya (ትግርኛ)](../ti/README.md) | `ti` | ~9 juta | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 23 | Estonia | [Estonia (Eesti)](../et/README.md) | `et` | ~1.1 juta | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 24 | Ethiopia, Kenya | [Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 juta | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 25 | Ethiopia | [Amharic (አማርኛ)](../am/README.md) | `am` | ~57 juta | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 26 | Filipina | [Cebuano](../ceb/README.md) | `ceb` | ~25 juta | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 27 | Filipina | [Filipina (Tagalog)](../tl/README.md) | `tl` | ~83 juta | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 28 | Finland | [Finland (Suomi)](../fi/README.md) | `fi` | ~5.5 juta | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 29 | Georgia | [Georgia (ქართული)](../ka/README.md) | `ka` | ~4 juta | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 30 | Greece, Cyprus | [Greek (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 juta | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 31 | Haiti | [Haiti (Kreyòl)](../ht/README.md) | `ht` | ~12 juta | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 32 | Hungary | [Hungary (Magyar)](../hu/README.md) | `hu` | ~13 juta | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 33 | Iceland | [Iceland (Íslenska)](../is/README.md) | `is` | ~0.38 juta | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 34 | Indonesia | [Indonesia (Bahasa Indonesia)](../id/README.md) | `id` | ~200 juta | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 35 | Indonesia | [Jawa (Basa Jawa)](../jv/README.md) | `jv` | ~80 juta | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 36 | Indonesia | [Sunda (Basa Sunda)](../su/README.md) | `su` | ~42 juta | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 37 | Iran, Afghanistan | [Parsi (فارسی)](../fa/README.md) | `fa` | ~110 juta | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 38 | Ireland | [Ireland (Gaeilge)](../ga/README.md) | `ga` | ~1.8 juta | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 39 | Israel | [Ibrani (עברית)](../heb/README.md) | `heb` | ~9.5 juta | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 40 | Itali, Switzerland | [Itali (Italiano)](../it/README.md) | `it` | ~68 juta | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 41 | Jepun | [Jepun (日本語)](../jap/README.md) | `jap` | ~125 juta | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 42 | Jerman, Austria, Switzerland | [Jerman (Deutsch)](../de/README.md) | `de` | ~130 juta | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 43 | Kazakhstan | [Kazakhstan (Қазақша)](../kk/README.md) | `kk` | ~16 juta | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 44 | Kemboja | [Khmer (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 juta | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 45 | Korea Selatan, Korea Utara | [Korea (한국어)](../ko/README.md) | `ko` | ~82 juta | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 46 | Kota Vatican | [Latin (Latina)](../la/README.md) | `la` | liturgi | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 47 | Kyrgyzstan | [Kirghiz (Кыргызча)](../ky/README.md) | `ky` | ~5 juta | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 48 | Laos | [Laos (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 juta | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 49 | Latvia | [Latvia (Latviešu)](../lv/README.md) | `lv` | ~1.8 juta | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 50 | Lithuania | [Lithuania (Lietuvių)](../lt/README.md) | `lt` | ~3 juta | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 51 | Macedonia Utara | [Macedonia (Македонски)](../mk/README.md) | `mk` | ~2 juta | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 52 | Madagaskar | [Malagasy](../mg/README.md) | `mg` | ~25 juta | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 53 | Malaysia, Brunei, Singapura | **▶ Melayu (Bahasa Melayu)** | `ms` | ~30 juta | 1189 / 31 074 | [`msbible.xml`](./msbible.xml) | Alkitab Berita Baik (1996) |
| 54 | Malta | [Malta (Malti)](../mt/README.md) | `mt` | ~0.5 juta | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 55 | Mesir, Arab Saudi, Iraq, Maghribi | [Arab (العربية)](../ara/README.md) | `ara` | ~380 juta | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 56 | Mongolia, China | [Mongolia (Монгол)](../mn/README.md) | `mn` | ~6 juta | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 57 | Myanmar (Burma) | [Burma (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 juta | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 58 | Nepal, India, Bhutan | [Nepal (नेपाली)](../ne/README.md) | `ne` | ~25 juta | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 59 | New Zealand | [Maori (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 juta | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 60 | Nigeria, Niger, Ghana | [Hausa](../ha/README.md) | `ha` | ~75 juta | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 61 | Nigeria | [Igbo](../ig/README.md) | `ig` | ~30 juta | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 62 | Nigeria, Benin, Togo | [Yoruba (Yorùbá)](../yo/README.md) | `yo` | ~45 juta | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 63 | Norway | [Norway (Norsk)](../no/README.md) | `no` | ~5.5 juta | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 64 | Pakistan, India | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 juta | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 65 | Pakistan, India | [Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 juta | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 66 | Pakistan, India | [Punjabi (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 juta | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 67 | Paraguay, Argentina | [Guarani (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 juta | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 68 | Perancis, Belgium, Switzerland, Kanada | [Perancis (Français)](../fr/README.md) | `fr` | ~310 juta | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 69 | Peru, Bolivia, Ecuador | [Quechua (Runasimi)](../qu/README.md) | `qu` | ~8 juta | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 70 | Poland | [Poland (Polski)](../pl/README.md) | `pl` | ~40 juta | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 71 | Romania, Moldova | [Romania (Română)](../ro/README.md) | `ro` | ~24 juta | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 72 | Rusia | [Bashkir (Башҡортса)](../ba/README.md) | `ba` | ~1.2 juta | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 73 | Rusia | [Chechen (Нохчийн)](../ce/README.md) | `ce` | ~1.5 juta | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 74 | Rusia, Belarus, Kazakhstan | [Rusia (Русский)](../ru/README.md) | `ru` | ~255 juta | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 75 | Rusia, Belarus, Ukraine, Serbia | [Slavik Gereja (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgi | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 76 | Rusia | [Tatar (Татарча)](../tt/README.md) | `tt` | ~5 juta | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 77 | Rusia | [Chuvash (Чӑвашла)](../cv/README.md) | `cv` | ~1 juta | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 78 | Rwanda, Uganda, Congo - Kinshasa | [Kinyarwanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 juta | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 79 | Sepanyol, Andorra | [Catalonia (Català)](../ca/README.md) | `ca` | ~10 juta | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 80 | Sepanyol, Mexico, Argentina, Colombia | [Sepanyol (Español)](../es/README.md) | `es` | ~560 juta | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 81 | Sepanyol, Perancis | [Basque (Euskara)](../eu/README.md) | `eu` | ~0.8 juta | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 82 | Sepanyol | [Galicia (Galego)](../gl/README.md) | `gl` | ~2.4 juta | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 83 | Serbia, Montenegro, Bosnia dan Herzegovina | [Serbia (Српски)](../sr/README.md) | `sr` | ~9 juta | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 84 | Slovakia | [Slovak (Slovenčina)](../sk/README.md) | `sk` | ~5.4 juta | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 85 | Slovenia | [Slovenia (Slovenščina)](../sl/README.md) | `sl` | ~2.5 juta | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 86 | Somalia, Ethiopia, Djibouti | [Somali (Soomaali)](../so/README.md) | `so` | ~22 juta | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 87 | Sri Lanka | [Sinhala (සිංහල)](../si/README.md) | `si` | ~17 juta | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 88 | Sweden, Finland | [Sweden (Svenska)](../sv/README.md) | `sv` | ~10.5 juta | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 89 | Syria, Iraq, Lubnan | [Syriac (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgi | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 90 | Tajikistan | [Tajik (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 juta | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 91 | Tanzania, Kenya, Uganda, Congo - Kinshasa | [Swahili (Kiswahili)](../sw/README.md) | `sw` | ~100 juta | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 92 | Thailand | [Thai (ไทย)](../th/README.md) | `th` | ~61 juta | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 93 | Turki, Iraq, Iran, Syria | [Kurdish (Kurdî)](../ku/README.md) | `ku` | ~30 juta | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 94 | Turki, Cyprus | [Turki (Türkçe)](../tr/README.md) | `tr` | ~88 juta | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 95 | Turkmenistan | [Turkmen (Türkmençe)](../tk/README.md) | `tk` | ~7 juta | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 96 | Ukraine | [Ukraine (Українська)](../uk/README.md) | `uk` | ~35 juta | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 97 | United Kingdom | [Wales (Cymraeg)](../cy/README.md) | `cy` | ~0.9 juta | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 98 | United Kingdom | [Scots Gaelic (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 juta | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 99 | Uzbekistan, Afghanistan | [Uzbekistan (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 juta | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 100 | Vietnam | [Vietnam (Tiếng Việt)](../vi/README.md) | `vi` | ~86 juta | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 101 | Zimbabwe, Mozambique | [Shona (chiShona)](../sn/README.md) | `sn` | ~14 juta | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 102 | India | [Marathi (मराठी)](../mr/README.md) | `mr` | ~95 juta | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | India | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 juta | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | India | [Assam (অসমীয়া)](../as/README.md) | `as` | ~15 juta | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | India | [Gujerat (ગુજરાતી)](../gu/README.md) | `gu` | ~60 juta | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | India | [Odia (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 juta | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | India, Sri Lanka, Singapura | [Tamil (தமிழ்)](../tam/README.md) | `tam` | ~85 juta | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | India | [Telugu (తెలుగు)](../te/README.md) | `te` | ~95 juta | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | India | [Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 juta | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | India | [Malayalam (മലയാളം)](../ml/README.md) | `ml` | ~38 juta | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
