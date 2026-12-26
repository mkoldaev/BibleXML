# IBhayibheli Elingcwele — isiZulu (`zu`)

- **Ikhodi yolimi**: `zu`
- **Ifayela le-XML**: [`zubible.xml`](./zubible.xml) (4.63 MB)
- **Amazwe**: iNingizimu Afrika
- **Abakhulumi**: ~28 M
- **Ukuhumusha**: IBhayibheli Elingcwele (2020)
- **Okuqukethwe**: **66 izincwadi**, **1189 izahluko**, **31 103 amavesi**

## Ifomethi ye-XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="zu">IBhayibheli Elingcwele (2020)</version>
	</descripion>
	<chapterviews>
		<chapter name="Isahluko"/>
		<psalom name="AmaHubo"/>
	</chapterviews>
	<booknames>
		<book name="Ugenesise" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Ekuqaleni uNkulunkulu wadala izulu nomhlaba.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("zubible.xml")  # Layisha ifayela le-XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Bonisa incwadi 1, isahluko 1, ivesi 1
```

## Imephu yomhlaba (izilimi eziyi-110)

![Imephu yomhlaba (izilimi eziyi-110)](../world_coverage_110.svg)

## Zonke izilimi eziyi-110 zephrojekthi (ngamazwe)

| # | Izwe | Ulimi | Ikhodi yolimi | Abakhulumi | Izahluko / Amavesi | XML | Ukuhumusha |
|---:|---|---|---|---:|---:|---|---|
| 1 | i-Afghanistan, i-Pakistan | [Isi-Pashto (پښتو)](../ps/README.md) | `ps` | ~55 M | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | i-Albania, i-Kosovo | [Isi-Albania (Shqip)](../sq/README.md) | `sq` | ~7.5 M | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | i-Armenia | [Isi-Armenia (Հայերեն)](../hy/README.md) | `hy` | ~6 M | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | i-Azerbaijan | [Isi-Azerbaijani (Azərbaycan)](../az/README.md) | `az` | ~35 M | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 5 | i-Bangladesh, i-India | [Isi-Bengali (বাংলা)](../bn/README.md) | `bn` | ~270 M | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 6 | i-Belarus | [Isi-Belarusian (Беларуская)](../be/README.md) | `be` | ~6 M | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 7 | i-Bosnia ne-Herzegovina | [Isi-Bosnian (Bosanski)](../bs/README.md) | `bs` | ~2.5 M | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 8 | i-Brazil, i-Portugal, i-Angola, i-Mozambique | [Isi-Portuguese (Português)](../pt/README.md) | `pt` | ~265 M | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 9 | i-Bulgaria | [Isi-Bulgari (Български)](../bg/README.md) | `bg` | ~8 M | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 10 | i-Cambodia | [Isi-Khmer (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 M | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 11 | i-China, i-Kazakhstan | [Isi-Uighur (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 M | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 12 | i-China, i-Taiwan, i-Singapore | [Isi-Chinese (中文)](../zh/README.md) | `zh` | ~1 140 M | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 13 | i-Congo - Kinshasa, i-Congo - Brazzaville | [Isi-Lingala (Lingála)](../ln/README.md) | `ln` | ~40 M | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 14 | i-Croatia, i-Bosnia ne-Herzegovina | [Isi-Croatian (Hrvatski)](../hr/README.md) | `hr` | ~5.5 M | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 15 | i-Czechia | [Isi-Czech (Čeština)](../cs/README.md) | `cs` | ~10.7 M | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 16 | i-Denmark, i-Greenland | [Isi-Danish (Dansk)](../da/README.md) | `da` | ~6 M | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 17 | i-Egypt, i-Saudi Arabia, i-Iraq, i-Morocco | [Isi-Arabic (العربية)](../ara/README.md) | `ara` | ~380 M | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 18 | i-Eritrea, i-Ethiopia | [Isi-Tigrinya (ትግርኛ)](../ti/README.md) | `ti` | ~9 M | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 19 | i-Estonia | [Isi-Estonia (Eesti)](../et/README.md) | `et` | ~1.1 M | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 20 | i-Ethiopia, i-Kenya | [Isi-Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 M | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 21 | i-Ethiopia | [Isi-Amharic (አማርኛ)](../am/README.md) | `am` | ~57 M | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 22 | i-Finland | [Isi-Finnish (Suomi)](../fi/README.md) | `fi` | ~5.5 M | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 23 | i-France, i-Belgium, i-Switzerland, i-Canada | [Isi-French (Français)](../fr/README.md) | `fr` | ~310 M | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 24 | i-Georgia | [Isi-Georgian (ქართული)](../ka/README.md) | `ka` | ~4 M | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 25 | i-Germany, i-Austria, i-Switzerland | [Isi-German (Deutsch)](../de/README.md) | `de` | ~130 M | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 26 | i-Greece, i-Cyprus | [Isi-Greek (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 M | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 27 | i-Haiti | [Isi-Haitian (Kreyòl)](../ht/README.md) | `ht` | ~12 M | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 28 | i-Hungary | [Isi-Hungarian (Magyar)](../hu/README.md) | `hu` | ~13 M | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 29 | i-Iceland | [Isi-Icelandic (Íslenska)](../is/README.md) | `is` | ~0.38 M | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 30 | i-Indonesia | [Isi-Indonesian (Bahasa Indonesia)](../id/README.md) | `id` | ~200 M | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 31 | i-Indonesia | [Isi-Javanese (Basa Jawa)](../jv/README.md) | `jv` | ~80 M | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 32 | i-Indonesia | [Isi-Sundanese (Basa Sunda)](../su/README.md) | `su` | ~42 M | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 33 | i-Iran, i-Afghanistan | [Isi-Persian (فارسی)](../fa/README.md) | `fa` | ~110 M | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 34 | i-Ireland | [Isi-Irish (Gaeilge)](../ga/README.md) | `ga` | ~1.8 M | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 35 | i-Italy, i-Switzerland | [Isi-Italian (Italiano)](../it/README.md) | `it` | ~68 M | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 36 | i-Japan | [Isi-Japanese (日本語)](../jap/README.md) | `jap` | ~125 M | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 37 | i-Kazakhstan | [Isi-Kazakh (Қазақша)](../kk/README.md) | `kk` | ~16 M | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 38 | i-Kyrgyzstan | [Isi-Kyrgyz (Кыргызча)](../ky/README.md) | `ky` | ~5 M | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 39 | i-Laos | [Isi-Lao (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 M | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 40 | i-Latvia | [Isi-Latvian (Latviešu)](../lv/README.md) | `lv` | ~1.8 M | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 41 | i-Lithuania | [Isi-Lithuanian (Lietuvių)](../lt/README.md) | `lt` | ~3 M | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 42 | i-Madagascar | [Isi-Malagasy (Malagasy)](../mg/README.md) | `mg` | ~25 M | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 43 | i-Malaysia, i-Brunei, i-Singapore | [Isi-Malay (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 M | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 44 | i-Malta | [Isi-Maltese (Malti)](../mt/README.md) | `mt` | ~0.5 M | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 45 | i-Mongolia, i-China | [Isi-Mongolian (Монгол)](../mn/README.md) | `mn` | ~6 M | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 46 | i-Myanmar (Burma) | [Isi-Burmese (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 M | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 47 | i-Nepal, i-India, i-Bhutan | [Isi-Nepali (नेपाली)](../ne/README.md) | `ne` | ~25 M | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 48 | i-Netherlands, i-Belgium, i-Suriname | [Isi-Dutch (Nederlands)](../du/README.md) | `du` | ~25 M | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 49 | i-New Zealand | [Isi-Maori (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 M | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 50 | i-Nigeria, i-Niger, i-Ghana | [Isi-Hausa (Hausa)](../ha/README.md) | `ha` | ~75 M | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 51 | i-Nigeria | [Isi-Igbo (Igbo)](../ig/README.md) | `ig` | ~30 M | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 52 | i-Nigeria, i-Benin, i-Togo | [Isi-Yoruba (Yorùbá)](../yo/README.md) | `yo` | ~45 M | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 53 | i-North Macedonia | [Isi-Macedonian (Македонски)](../mk/README.md) | `mk` | ~2 M | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 54 | i-Norway | [Isi-Norwegian (Norsk)](../no/README.md) | `no` | ~5.5 M | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 55 | i-Pakistan, i-India | [Isi-Urdu (اردو)](../ur/README.md) | `ur` | ~230 M | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 56 | i-Pakistan, i-India | [Isi-Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 M | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 57 | i-Pakistan, i-India | [Isi-Punjabi (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 M | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 58 | i-Paraguay, i-Argentina | [Isi-Guarani (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 M | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 59 | i-Peru, i-Bolivia, i-Ecuador | [Isi-Quechua (Runasimi)](../qu/README.md) | `qu` | ~8 M | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 60 | i-Philippines | [Isi-Cebuano (Cebuano)](../ceb/README.md) | `ceb` | ~25 M | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 61 | i-Philippines | [Isi-Filipino (Tagalog)](../tl/README.md) | `tl` | ~83 M | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 62 | i-Poland | [Isi-Polish (Polski)](../pl/README.md) | `pl` | ~40 M | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 63 | i-Romania, i-Moldova | [Isi-Romanian (Română)](../ro/README.md) | `ro` | ~24 M | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 64 | i-Russia | [Isi-Bashkir (Башҡортса)](../ba/README.md) | `ba` | ~1.2 M | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 65 | i-Russia | [Isi-Chechen (Нохчийн)](../ce/README.md) | `ce` | ~1.5 M | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 66 | i-Russia, i-Belarus, i-Kazakhstan | [Isi-Russian (Русский)](../ru/README.md) | `ru` | ~255 M | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 67 | i-Russia, i-Belarus, i-Ukraine, i-Serbia | [Isi-Church Slavic (Словѣ́ньскъ)](../cu/README.md) | `cu` | yenkolo | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 68 | i-Russia | [Isi-Tatar (Татарча)](../tt/README.md) | `tt` | ~5 M | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 69 | i-Russia | [Isi-Chuvash (Чӑвашла)](../cv/README.md) | `cv` | ~1 M | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 70 | i-Rwanda, i-Uganda, i-Congo - Kinshasa | [Isi-Kinyarwanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 M | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 71 | i-Serbia, i-Montenegro, i-Bosnia ne-Herzegovina | [Isi-Serbian (Српски)](../sr/README.md) | `sr` | ~9 M | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 72 | i-Slovakia | [Isi-Slovak (Slovenčina)](../sk/README.md) | `sk` | ~5.4 M | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 73 | i-Slovenia | [Isi-Slovenian (Slovenščina)](../sl/README.md) | `sl` | ~2.5 M | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 74 | i-Somalia, i-Ethiopia, i-Djibouti | [Isi-Somali (Soomaali)](../so/README.md) | `so` | ~22 M | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 75 | i-South Korea, i-North Korea | [Isi-Korean (한국어)](../ko/README.md) | `ko` | ~82 M | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 76 | i-Spain, i-Andorra | [Isi-Catalan (Català)](../ca/README.md) | `ca` | ~10 M | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 77 | i-Spain, i-Mexico, i-Argentina, i-Colombia | [Isi-Spanish (Español)](../es/README.md) | `es` | ~560 M | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 78 | i-Spain, i-France | [Isi-Basque (Euskara)](../eu/README.md) | `eu` | ~0.8 M | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 79 | i-Spain | [Isi-Galicia (Galego)](../gl/README.md) | `gl` | ~2.4 M | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 80 | i-Sri Lanka | [Isi-Sinhala (සිංහල)](../si/README.md) | `si` | ~17 M | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 81 | i-Sweden, i-Finland | [Isi-Swedish (Svenska)](../sv/README.md) | `sv` | ~10.5 M | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 82 | i-Syria, i-Iraq, i-Lebanon | [Isi-Syriac (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | yenkolo | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 83 | i-Tajikistan | [Isi-Tajik (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 M | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 84 | i-Tanzania, i-Kenya, i-Uganda, i-Congo - Kinshasa | [IsiSwahili (Kiswahili)](../sw/README.md) | `sw` | ~100 M | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 85 | i-Thailand | [Isi-Thai (ไทย)](../th/README.md) | `th` | ~61 M | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 86 | i-Turkey, i-Iraq, i-Iran, i-Syria | [Isi-Kurdish (Kurdî)](../ku/README.md) | `ku` | ~30 M | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 87 | i-Turkey, i-Cyprus | [Isi-Turkish (Türkçe)](../tr/README.md) | `tr` | ~88 M | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 88 | i-Turkmenistan | [Isi-Turkmen (Türkmençe)](../tk/README.md) | `tk` | ~7 M | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 89 | i-Ukraine | [Isi-Ukrainian (Українська)](../uk/README.md) | `uk` | ~35 M | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 90 | i-United Kingdom | [Isi-Welsh (Cymraeg)](../cy/README.md) | `cy` | ~0.9 M | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 91 | i-United Kingdom | [Isi-Scottish Gaelic (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 M | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 92 | i-United States, i-United Kingdom, i-Canada, i-Australia | [I-English (English)](../en/README.md) | `en` | ~1 500 M | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 93 | i-Uzbekistan, i-Afghanistan | [Isi-Uzbek (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 M | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 94 | i-Vatican City | [Isi-Latin (Latina)](../la/README.md) | `la` | yenkolo | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 95 | i-Vietnam | [Isi-Vietnamese (Tiếng Việt)](../vi/README.md) | `vi` | ~86 M | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 96 | iNingizimu Afrika, i-Namibia | [I-Afrikaans (Afrikaans)](../af/README.md) | `af` | ~17 M | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 97 | iNingizimu Afrika | [isiXhosa](../xh/README.md) | `xh` | ~20 M | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 98 | iNingizimu Afrika | **▶ isiZulu** | `zu` | ~28 M | 1189 / 31 103 | [`zubible.xml`](./zubible.xml) | IBhayibheli Elingcwele (2020) |
| 99 | iZimbabwe, i-Mozambique | [IsiShona (chiShona)](../sn/README.md) | `sn` | ~14 M | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 100 | kwa-Israel | [Isi-Hebrew (עברית)](../heb/README.md) | `heb` | ~9.5 M | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 101 | Umhlaba wonke | [Isi-Esperanto (Esperanto)](../eo/README.md) | `eo` | ~2 M | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 102 | i-India | [Isi-Marathi (मराठी)](../mr/README.md) | `mr` | ~95 M | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | i-India | [Isi-Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 M | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | i-India | [Isi-Assamese (অসমীয়া)](../as/README.md) | `as` | ~15 M | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | i-India | [Isi-Gujarati (ગુજરાતી)](../gu/README.md) | `gu` | ~60 M | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | i-India | [Isi-Odia (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 M | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | i-India, i-Sri Lanka, i-Singapore | [Isi-Tamil (தமிழ்)](../tam/README.md) | `tam` | ~85 M | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | i-India | [Isi-Telugu (తెలుగు)](../te/README.md) | `te` | ~95 M | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | i-India | [Isi-Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 M | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | i-India | [Isi-Malayalam (മലയാളം)](../ml/README.md) | `ml` | ~38 M | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
