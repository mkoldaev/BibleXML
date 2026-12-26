# Baịbụl Nsọ — Igbo (`ig`)

- **Koodu asụsụ**: `ig`
- **Faịlụ XML**: [`igbible.xml`](./igbible.xml) (4.96 MB)
- **Mba**: Naịjịrịa
- **Ndị na-asụ**: ~30 nde
- **Nsụgharị**: Baịbụl Nsọ (2006)
- **Ọdịnaya**: **66 akwụkwọ**, **1189 isi**, **31 103 amaokwu**

## Ụdị XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="ig">Baịbụl Nsọ (2006)</version>
	</descripion>
	<chapterviews>
		<chapter name="Isi"/>
		<psalom name="Abù Ọma"/>
	</chapterviews>
	<booknames>
		<book name="Jenesis" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Na mbu Chineke kere elu-igwe na uwa.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("igbible.xml")  # Mepee faịlụ XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Gosi akwụkwọ 1, isi 1, amaokwu 1
```

## Maapụ ụwa (asụsụ 110)

![Maapụ ụwa (asụsụ 110)](../world_coverage_110.svg)

## Asụsụ 110 niile nke ọrụ a (dịka mba si dị)

| # | Mba | Asụsụ | Koodu asụsụ | Ndị na-asụ | Isi / Amaokwu | XML | Nsụgharị |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afghanistan, Pakistan | [Pashọ (پښتو)](../ps/README.md) | `ps` | ~55 nde | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Albania, Kosovo | [Shqip](../sq/README.md) | `sq` | ~7.5 nde | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Armenia | [Հայերեն](../hy/README.md) | `hy` | ~6 nde | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | Azerbaijan | [Azerbajanị (Azərbaycan)](../az/README.md) | `az` | ~35 nde | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 5 | Bangladesh, India | [Bengali (বাংলা)](../bn/README.md) | `bn` | ~270 nde | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 6 | Belarus | [Belarusianụ (Беларуская)](../be/README.md) | `be` | ~6 nde | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 7 | Bosnia & Herzegovina | [Bosnia (Bosanski)](../bs/README.md) | `bs` | ~2.5 nde | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 8 | Brazil, Portugal, Angola, Mozambik | [Pọrtụgụese (Português)](../pt/README.md) | `pt` | ~265 nde | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 9 | Bulgaria | [Bọlụgarịa (Български)](../bg/README.md) | `bg` | ~8 nde | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 10 | Cambodia | [Keme (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 nde | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 11 | China, Kazakhstan | [Ụyghụr (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 nde | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 12 | China, Taiwan, Singapore | [Chainisi (中文)](../zh/README.md) | `zh` | ~1 140 nde | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 13 | Congo - Kinshasa, Congo | [Lịngala (Lingála)](../ln/README.md) | `ln` | ~40 nde | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 14 | Croatia, Bosnia & Herzegovina | [Kọrọtịan (Hrvatski)](../hr/README.md) | `hr` | ~5.5 nde | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 15 | Czechia | [Cheekị (Čeština)](../cs/README.md) | `cs` | ~10.7 nde | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 16 | Denmark, Greenland | [Danịsh (Dansk)](../da/README.md) | `da` | ~6 nde | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 17 | Egypt, Saudi Arabia, Iraq, Morocco | [Arabiikị (العربية)](../ara/README.md) | `ara` | ~380 nde | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 18 | Eritrea, Ethiopia | [Tịgrịnya (ትግርኛ)](../ti/README.md) | `ti` | ~9 nde | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 19 | Estonia | [Ndị Estọnịa (Eesti)](../et/README.md) | `et` | ~1.1 nde | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 20 | Ethiopia, Kenya | [Ọromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 nde | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 21 | Ethiopia | [Amariikị (አማርኛ)](../am/README.md) | `am` | ~57 nde | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 22 | Finland | [Fịnịsh (Suomi)](../fi/README.md) | `fi` | ~5.5 nde | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 23 | France, Belgium, Switzerland, Kanada | [Fụrenchị (Français)](../fr/README.md) | `fr` | ~310 nde | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 24 | Georgia | [Geọjịan (ქართული)](../ka/README.md) | `ka` | ~4 nde | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 25 | Greece, Cyprus | [Giriikị (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 nde | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 26 | Hati | [Haịtịan ndị Cerọle (Kreyòl)](../ht/README.md) | `ht` | ~12 nde | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 27 | Hungary | [Hụngarian (Magyar)](../hu/README.md) | `hu` | ~13 nde | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 28 | Iceland | [Icịlandịk (Íslenska)](../is/README.md) | `is` | ~0.38 nde | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 29 | Indonesia | [Indonisia (Bahasa Indonesia)](../id/README.md) | `id` | ~200 nde | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 30 | Indonesia | [Java (Basa Jawa)](../jv/README.md) | `jv` | ~80 nde | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 31 | Indonesia | [Basa Sunda](../su/README.md) | `su` | ~42 nde | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 32 | Iran, Afghanistan | [Peshianụ (فارسی)](../fa/README.md) | `fa` | ~110 nde | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 33 | Ireland | [Ịrịsh (Gaeilge)](../ga/README.md) | `ga` | ~1.8 nde | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 34 | Israel | [Hebrew (עברית)](../heb/README.md) | `heb` | ~9.5 nde | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 35 | Italy, Switzerland | [Italịanu (Italiano)](../it/README.md) | `it` | ~68 nde | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 36 | Jamanị, Austria, Switzerland | [Jamanị (Deutsch)](../de/README.md) | `de` | ~130 nde | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 37 | Japan | [Japaniisi (日本語)](../jap/README.md) | `jap` | ~125 nde | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 38 | Kazakhstan | [Kazak (Қазақша)](../kk/README.md) | `kk` | ~16 nde | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 39 | Kyrgyzstan | [Kyrayz (Кыргызча)](../ky/README.md) | `ky` | ~5 nde | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 40 | Laos | [Laọ (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 nde | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 41 | Latvia | [Latviani (Latviešu)](../lv/README.md) | `lv` | ~1.8 nde | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 42 | Lithuania | [Lituanian (Lietuvių)](../lt/README.md) | `lt` | ~3 nde | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 43 | Madagaskar | [Malagasị (Malagasy)](../mg/README.md) | `mg` | ~25 nde | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 44 | Malaysia, Brunei, Singapore | [Maleyi (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 nde | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 45 | Malta | [Matịse (Malti)](../mt/README.md) | `mt` | ~0.5 nde | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 46 | Mba ụwa | [Ndị Esperantọ (Esperanto)](../eo/README.md) | `eo` | ~2 nde | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 47 | Mongolia, China | [Mọngolịan (Монгол)](../mn/README.md) | `mn` | ~6 nde | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 48 | Myanmar (Burma) | [Bụrmese (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 nde | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 49 | Naịjịrịa, Niger, Ghana | [Hausa](../ha/README.md) | `ha` | ~75 nde | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 50 | Naịjịrịa | **▶ Igbo** | `ig` | ~30 nde | 1189 / 31 103 | [`igbible.xml`](./igbible.xml) | Baịbụl Nsọ (2006) |
| 51 | Naịjịrịa, Binin, Togo | [Yoruba (Yorùbá)](../yo/README.md) | `yo` | ~45 nde | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 52 | Nepal, India, Bhutan | [Nepali (नेपाली)](../ne/README.md) | `ne` | ~25 nde | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 53 | Netherlands, Belgium, Suriname | [Dọchị (Nederlands)](../du/README.md) | `du` | ~25 nde | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 54 | New Zealand | [Maọrị (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 nde | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 55 | North Macedonia | [Masedọnịa (Македонски)](../mk/README.md) | `mk` | ~2 nde | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 56 | Norway | [Norsk](../no/README.md) | `no` | ~5.5 nde | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 57 | Pakistan, India | [Urdụ (اردو)](../ur/README.md) | `ur` | ~230 nde | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 58 | Pakistan, India | [Sịndh (سنڌي)](../sd/README.md) | `sd` | ~35 nde | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 59 | Pakistan, India | [Punjabi (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 nde | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 60 | Paraguay, Argentina | [Avañe'ẽ](../gn/README.md) | `gn` | ~6.5 nde | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 61 | Peru, Bolivia, Ecuador | [Qụechụa (Runasimi)](../qu/README.md) | `qu` | ~8 nde | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 62 | Philippines | [Cebụanọ (Cebuano)](../ceb/README.md) | `ceb` | ~25 nde | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 63 | Philippines | [Fịlịpịnọ (Tagalog)](../tl/README.md) | `tl` | ~83 nde | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 64 | Poland | [Poliishi (Polski)](../pl/README.md) | `pl` | ~40 nde | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 65 | Romania, Moldova | [Romania (Română)](../ro/README.md) | `ro` | ~24 nde | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 66 | Rwanda, Uganda, Congo - Kinshasa | [Kinyarwanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 nde | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 67 | Rụssịa | [Башҡортса](../ba/README.md) | `ba` | ~1.2 nde | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 68 | Rụssịa | [Chechen (Нохчийн)](../ce/README.md) | `ce` | ~1.5 nde | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 69 | Rụssịa, Belarus, Kazakhstan | [Rọshian (Русский)](../ru/README.md) | `ru` | ~255 nde | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 70 | Rụssịa, Belarus, Ukraine, Serbia | [Church slavic (Словѣ́ньскъ)](../cu/README.md) | `cu` | ofufe | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 71 | Rụssịa | [Tata (Татарча)](../tt/README.md) | `tt` | ~5 nde | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 72 | Rụssịa | [Чӑвашла](../cv/README.md) | `cv` | ~1 nde | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 73 | Serbia, Montenegro, Bosnia & Herzegovina | [Sebịan (Српски)](../sr/README.md) | `sr` | ~9 nde | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 74 | Slovakia | [Slova (Slovenčina)](../sk/README.md) | `sk` | ~5.4 nde | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 75 | Slovenia | [Slovịan (Slovenščina)](../sl/README.md) | `sl` | ~2.5 nde | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 76 | Somalia, Ethiopia, Djibouti | [Somali (Soomaali)](../so/README.md) | `so` | ~22 nde | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 77 | South Africa, Namibia | [Afrikaans](../af/README.md) | `af` | ~17 nde | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 78 | South Africa | [Xhọsa (isiXhosa)](../xh/README.md) | `xh` | ~20 nde | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 79 | South Africa | [Zulu (isiZulu)](../zu/README.md) | `zu` | ~28 nde | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 80 | South Korea, Ugwu Korea | [Korịa (한국어)](../ko/README.md) | `ko` | ~82 nde | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 81 | Spain, Andorra | [Catalan (Català)](../ca/README.md) | `ca` | ~10 nde | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 82 | Spain, Mexico, Argentina, Colombia | [Spanishi (Español)](../es/README.md) | `es` | ~560 nde | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 83 | Spain, France | [Baskwe (Euskara)](../eu/README.md) | `eu` | ~0.8 nde | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 84 | Spain | [Galịcịan (Galego)](../gl/README.md) | `gl` | ~2.4 nde | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 85 | Sri Lanka | [Sinhala (සිංහල)](../si/README.md) | `si` | ~17 nde | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 86 | Sweden, Finland | [Sụwidiishi (Svenska)](../sv/README.md) | `sv` | ~10.5 nde | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 87 | Syria, Iraq, Lebanon | [ܣܘܪܝܝܐ](../syr/README.md) | `syr` | ofufe | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 88 | Tajikistan | [Tajịk (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 nde | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 89 | Tanzania, Kenya, Uganda, Congo - Kinshasa | [Kiswahili](../sw/README.md) | `sw` | ~100 nde | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 90 | Thailand | [Taị (ไทย)](../th/README.md) | `th` | ~61 nde | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 91 | Turkey, Iraq, Iran, Syria | [Ndị Kụrdịsh (Kurdî)](../ku/README.md) | `ku` | ~30 nde | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 92 | Turkey, Cyprus | [Tọkiishi (Türkçe)](../tr/README.md) | `tr` | ~88 nde | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 93 | Turkmenistan | [Turkịs (Türkmençe)](../tk/README.md) | `tk` | ~7 nde | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 94 | Ukraine | [Ukureenị (Українська)](../uk/README.md) | `uk` | ~35 nde | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 95 | United Kingdom | [Wesh (Cymraeg)](../cy/README.md) | `cy` | ~0.9 nde | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 96 | United Kingdom | [Sụkọtịs Gelị (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 nde | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 97 | United States, United Kingdom, Kanada, Australia | [Bekee (English)](../en/README.md) | `en` | ~1 500 nde | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 98 | Uzbekistan, Afghanistan | [Ụzbek (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 nde | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 99 | Vatican City | [Latịn (Latina)](../la/README.md) | `la` | ofufe | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 100 | Vietnam | [Vietnamisi (Tiếng Việt)](../vi/README.md) | `vi` | ~86 nde | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 101 | Zimbabwe, Mozambik | [Shọna (chiShona)](../sn/README.md) | `sn` | ~14 nde | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 102 | India | [Maratị (मराठी)](../mr/README.md) | `mr` | ~95 nde | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | India | [Hindị (हिन्दी)](../hin/README.md) | `hin` | ~610 nde | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | India | [অসমীয়া](../as/README.md) | `as` | ~15 nde | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | India | [Gụaratị (ગુજરાતી)](../gu/README.md) | `gu` | ~60 nde | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | India | [Ọdịa (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 nde | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | India, Sri Lanka, Singapore | [Tamil (தமிழ்)](../tam/README.md) | `tam` | ~85 nde | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | India | [Telụgụ (తెలుగు)](../te/README.md) | `te` | ~95 nde | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | India | [Kanhada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 nde | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | India | [Malayalam (മലയാളം)](../ml/README.md) | `ml` | ~38 nde | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
