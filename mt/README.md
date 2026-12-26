# Il-Bibbja — Malti (`mt`)

- **Kodiċi tal-lingwa**: `mt`
- **Fajl XML**: [`mtbible.xml`](./mtbible.xml) (4.70 MB)
- **Pajjiżi**: Malta
- **Kelliema**: ~0.5 M
- **Traduzzjoni**: Il-Bibbja (GBM)
- **Kontenut**: **66 kotba**, **1191 kapitli**, **31 416 versi**

## Format XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="mt">Il-Bibbja (GBM)</version>
	</descripion>
	<chapterviews>
		<chapter name="Kapitlu"/>
		<psalom name="Salmi"/>
	</chapterviews>
	<booknames>
		<book name="Ġenesi" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Fil-bidu Alla ħalaq is-sema u l-art:</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("mtbible.xml")  # Iftaħ il-fajl XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Uri ktieb 1, kapitlu 1, vers 1
```

## Mappa tad-dinja (110 lingwa)

![Mappa tad-dinja (110 lingwa)](../world_coverage_110.svg)

## Il-110 lingwa kollha tal-proġett (miġbura skont il-pajjiż)

| # | Pajjiż | Lingwa | Kodiċi tal-lingwa | Kelliema | Kapitli / Versi | XML | Traduzzjoni |
|---:|---|---|---|---:|---:|---|---|
| 1 | Franza, il-Belġju, l-Iżvizzera, il-Kanada | [Franċiż (Français)](../fr/README.md) | `fr` | ~310 M | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 2 | id-Danimarka, Greenland | [Daniż (Dansk)](../da/README.md) | `da` | ~6 M | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 3 | il-Bangladesh, l-Indja | [Bengali (বাংলা)](../bn/README.md) | `bn` | ~270 M | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 4 | il-Belarussja | [Belarussu (Беларуская)](../be/README.md) | `be` | ~6 M | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 5 | il-Bożnija-Ħerzegovina | [Bożnijaku (Bosanski)](../bs/README.md) | `bs` | ~2.5 M | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 6 | Il-Brażil, il-Portugall, l-Angola, il-Mozambique | [Portugiż (Português)](../pt/README.md) | `pt` | ~265 M | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 7 | il-Bulgarija | [Bulgaru (Български)](../bg/README.md) | `bg` | ~8 M | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 8 | il-Filippini | [Cebuano](../ceb/README.md) | `ceb` | ~25 M | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 9 | il-Filippini | [Filippin (Tagalog)](../tl/README.md) | `tl` | ~83 M | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 10 | il-Finlandja | [Finlandiż (Suomi)](../fi/README.md) | `fi` | ~5.5 M | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 11 | il-Georgia | [Ġorġjan (ქართული)](../ka/README.md) | `ka` | ~4 M | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 12 | il-Greċja, Ċipru | [Grieg (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 M | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 13 | il-Haiti | [Creole ta’ Haiti (Kreyòl)](../ht/README.md) | `ht` | ~12 M | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 14 | il-Kambodja | [Khmer (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 M | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 15 | il-Każakistan | [Każak (Қазақша)](../kk/README.md) | `kk` | ~16 M | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 16 | il-Kirgiżistan | [Kirgiż (Кыргызча)](../ky/README.md) | `ky` | ~5 M | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 17 | il-Korea t’Isfel, il-Korea ta’ Fuq | [Korean (한국어)](../ko/README.md) | `ko` | ~82 M | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 18 | il-Kroazja, il-Bożnija-Ħerzegovina | [Kroat (Hrvatski)](../hr/README.md) | `hr` | ~5.5 M | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 19 | il-Laos | [Laosjan (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 M | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 20 | il-Latvja | [Latvjan (Latviešu)](../lv/README.md) | `lv` | ~1.8 M | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 21 | il-Litwanja | [Litwan (Lietuvių)](../lt/README.md) | `lt` | ~3 M | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 22 | il-Malasja, il-Brunei, Singapore | [Malay (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 M | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 23 | il-Maċedonja ta’ Fuq | [Maċedonjan (Македонски)](../mk/README.md) | `mk` | ~2 M | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 24 | il-Mongolja, iċ-Ċina | [Mongoljan (Монгол)](../mn/README.md) | `mn` | ~6 M | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 25 | il-Myanmar/Burma | [Burmiż (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 M | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 26 | il-Pakistan, l-Indja | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 M | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 27 | il-Pakistan, l-Indja | [Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 M | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 28 | il-Pakistan, l-Indja | [Punjabi (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 M | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 29 | il-Paragwaj, l-Arġentina | [Guarani (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 M | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 30 | il-Perù, il-Bolivja, l-Ekwador | [Quechua (Runasimi)](../qu/README.md) | `qu` | ~8 M | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 31 | il-Polonja | [Pollakk (Polski)](../pl/README.md) | `pl` | ~40 M | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 32 | il-Vjetnam | [Vjetnamiż (Tiếng Việt)](../vi/README.md) | `vi` | ~86 M | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 33 | il-Ġappun | [Ġappuniż (日本語)](../jap/README.md) | `jap` | ~125 M | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 34 | il-Ġermanja, l-Awstrija, l-Iżvizzera | [Ġermaniż (Deutsch)](../de/README.md) | `de` | ~130 M | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 35 | in-Nepal, l-Indja, il-Bhutan | [Nepaliż (नेपाली)](../ne/README.md) | `ne` | ~25 M | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 36 | in-Netherlands, il-Belġju, is-Suriname | [Olandiż (Nederlands)](../du/README.md) | `du` | ~25 M | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 37 | in-Niġerja, in-Niġer, il-Ghana | [Hausa](../ha/README.md) | `ha` | ~75 M | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 38 | in-Niġerja | [Igbo](../ig/README.md) | `ig` | ~30 M | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 39 | in-Niġerja, il-Benin, it-Togo | [Yoruba (Yorùbá)](../yo/README.md) | `yo` | ~45 M | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 40 | in-Norveġja | [Norveġiż (Norsk)](../no/README.md) | `no` | ~5.5 M | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 41 | Internazzjonali | [Esperanto](../eo/README.md) | `eo` | ~2 M | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 42 | ir-Renju Unit | [Welsh (Cymraeg)](../cy/README.md) | `cy` | ~0.9 M | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 43 | ir-Renju Unit | [Galliku Skoċċiż (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 M | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 44 | ir-Repubblika Demokratika tal-Kongo, il-Kongo - Brazzaville | [Lingaljan (Lingála)](../ln/README.md) | `ln` | ~40 M | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 45 | ir-Repubblika Ċeka | [Ċek (Čeština)](../cs/README.md) | `cs` | ~10.7 M | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 46 | ir-Rumanija, il-Moldova | [Rumen (Română)](../ro/README.md) | `ro` | ~24 M | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 47 | ir-Russja | [Bashkir (Башҡортса)](../ba/README.md) | `ba` | ~1.2 M | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 48 | ir-Russja | [Chechen (Нохчийн)](../ce/README.md) | `ce` | ~1.5 M | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 49 | ir-Russja, il-Belarussja, il-Każakistan | [Russu (Русский)](../ru/README.md) | `ru` | ~255 M | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 50 | ir-Russja, il-Belarussja, l-Ukrajna, is-Serbja | [Slaviku tal-Knisja (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturġika | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 51 | ir-Russja | [Tatar (Татарча)](../tt/README.md) | `tt` | ~5 M | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 52 | ir-Russja | [Chuvash (Чӑвашла)](../cv/README.md) | `cv` | ~1 M | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 53 | ir-Rwanda, l-Uganda, ir-Repubblika Demokratika tal-Kongo | [Kinjarwanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 M | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 54 | is-Serbja, il-Montenegro, il-Bożnija-Ħerzegovina | [Serb (Српски)](../sr/README.md) | `sr` | ~9 M | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 55 | is-Sirja, l-Iraq, il-Libanu | [Sirjan (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturġika | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 56 | is-Slovakkja | [Slovakk (Slovenčina)](../sk/README.md) | `sk` | ~5.4 M | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 57 | is-Slovenja | [Sloven (Slovenščina)](../sl/README.md) | `sl` | ~2.5 M | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 58 | is-Somalja, l-Etjopja, il-Djibouti | [Somali (Soomaali)](../so/README.md) | `so` | ~22 M | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 59 | is-Sri Lanka | [Sinhala (සිංහල)](../si/README.md) | `si` | ~17 M | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 60 | it-Tajlandja | [Tajlandiż (ไทย)](../th/README.md) | `th` | ~61 M | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 61 | it-Tanzanija, il-Kenja, l-Uganda, ir-Repubblika Demokratika tal-Kongo | [Swahili (Kiswahili)](../sw/README.md) | `sw` | ~100 M | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 62 | it-Taġikistan | [Taġik (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 M | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 63 | it-Turkija, l-Iraq, l-Iran, is-Sirja | [Kurd (Kurdî)](../ku/README.md) | `ku` | ~30 M | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 64 | it-Turkija, Ċipru | [Tork (Türkçe)](../tr/README.md) | `tr` | ~88 M | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 65 | it-Turkmenistan | [Turkmeni (Türkmençe)](../tk/README.md) | `tk` | ~7 M | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 66 | iċ-Ċina, il-Każakistan | [Uyghur (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 M | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 67 | iċ-Ċina, it-Tajwan, Singapore | [Ċiniż (中文)](../zh/README.md) | `zh` | ~1 140 M | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 68 | iż-Żimbabwe, il-Mozambique | [Shona (chiShona)](../sn/README.md) | `sn` | ~14 M | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 69 | Iżrael | [Ebrajk (עברית)](../heb/README.md) | `heb` | ~9.5 M | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 70 | l-Afganistan, il-Pakistan | [Pashto (پښتو)](../ps/README.md) | `ps` | ~55 M | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 71 | l-Afrika t’Isfel, in-Namibja | [Afrikans (Afrikaans)](../af/README.md) | `af` | ~17 M | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 72 | l-Afrika t’Isfel | [Xhosa (isiXhosa)](../xh/README.md) | `xh` | ~20 M | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 73 | l-Afrika t’Isfel | [Zulu (isiZulu)](../zu/README.md) | `zu` | ~28 M | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 74 | l-Albanija, il-Kosovo | [Albaniż (Shqip)](../sq/README.md) | `sq` | ~7.5 M | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 75 | l-Armenja | [Armen (Հայերեն)](../hy/README.md) | `hy` | ~6 M | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 76 | l-Ażerbajġan | [Ażerbajġani (Azərbaycan)](../az/README.md) | `az` | ~35 M | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 77 | l-Eritrea, l-Etjopja | [Tigrinya (ትግርኛ)](../ti/README.md) | `ti` | ~9 M | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 78 | l-Estonja | [Estonjan (Eesti)](../et/README.md) | `et` | ~1.1 M | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 79 | l-Etjopja, il-Kenja | [Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 M | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 80 | l-Etjopja | [Amhariku (አማርኛ)](../am/README.md) | `am` | ~57 M | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 81 | l-Eġittu, l-Arabja Sawdija, l-Iraq, il-Marokk | [Għarbi (العربية)](../ara/README.md) | `ara` | ~380 M | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 82 | l-Indoneżja | [Indoneżjan (Bahasa Indonesia)](../id/README.md) | `id` | ~200 M | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 83 | l-Indoneżja | [Ġavaniż (Basa Jawa)](../jv/README.md) | `jv` | ~80 M | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 84 | l-Indoneżja | [Sundaniż (Basa Sunda)](../su/README.md) | `su` | ~42 M | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 85 | l-Iran, l-Afganistan | [Persjan (فارسی)](../fa/README.md) | `fa` | ~110 M | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 86 | l-Irlanda | [Irlandiż (Gaeilge)](../ga/README.md) | `ga` | ~1.8 M | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 87 | l-Istat tal-Belt tal-Vatikan | [Latin (Latina)](../la/README.md) | `la` | liturġika | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 88 | l-Istati Uniti, ir-Renju Unit, il-Kanada, l-Awstralja | [Ingliż (English)](../en/README.md) | `en` | ~1 500 M | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 89 | l-Italja, l-Iżvizzera | [Taljan (Italiano)](../it/README.md) | `it` | ~68 M | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 90 | l-Iżlanda | [Iżlandiż (Íslenska)](../is/README.md) | `is` | ~0.38 M | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 91 | l-Iżvezja, il-Finlandja | [Żvediż (Svenska)](../sv/README.md) | `sv` | ~10.5 M | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 92 | l-Ukrajna | [Ukren (Українська)](../uk/README.md) | `uk` | ~35 M | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 93 | l-Ungerija | [Ungeriż (Magyar)](../hu/README.md) | `hu` | ~13 M | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 94 | l-Użbekistan, l-Afganistan | [Uzbek (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 M | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 95 | Madagascar | [Malagasy](../mg/README.md) | `mg` | ~25 M | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 96 | Malta | **▶ Malti** | `mt` | ~0.5 M | 1191 / 31 416 | [`mtbible.xml`](./mtbible.xml) | Il-Bibbja (GBM) |
| 97 | New Zealand | [Maori (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 M | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 98 | Spanja, Andorra | [Katalan (Català)](../ca/README.md) | `ca` | ~10 M | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 99 | Spanja, il-Messiku, l-Arġentina, il-Kolombja | [Spanjol (Español)](../es/README.md) | `es` | ~560 M | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 100 | Spanja, Franza | [Bask (Euskara)](../eu/README.md) | `eu` | ~0.8 M | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 101 | Spanja | [Galiċjan (Galego)](../gl/README.md) | `gl` | ~2.4 M | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 102 | l-Indja | [Marathi (मराठी)](../mr/README.md) | `mr` | ~95 M | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | l-Indja | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 M | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | l-Indja | [Assamiż (অসমীয়া)](../as/README.md) | `as` | ~15 M | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | l-Indja | [Gujarati (ગુજરાતી)](../gu/README.md) | `gu` | ~60 M | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | l-Indja | [Odia (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 M | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | l-Indja, is-Sri Lanka, Singapore | [Tamil (தமிழ்)](../tam/README.md) | `tam` | ~85 M | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | l-Indja | [Telugu (తెలుగు)](../te/README.md) | `te` | ~95 M | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | l-Indja | [Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 M | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | l-Indja | [Malayalam (മലയാളം)](../ml/README.md) | `ml` | ~38 M | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
