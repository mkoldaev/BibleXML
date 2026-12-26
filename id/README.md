# Alkitab — Bahasa Indonesia (`id`)

- **Kode bahasa**: `id`
- **Berkas XML**: [`idbible.xml`](./idbible.xml) (5.88 MB)
- **Negara**: Indonesia
- **Penutur**: ~200 juta
- **Terjemahan**: Alkitab Indonesia (TL)
- **Isi**: **66 kitab**, **1189 pasal**, **31 172 ayat**

## Format XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="id">Alkitab Indonesia (TL)</version>
	</descripion>
	<chapterviews>
		<chapter name="Pasal"/>
		<psalom name="Mazmur"/>
	</chapterviews>
	<booknames>
		<book name="Kejadian" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Bahwa pada mula pertama dijadikan Allah akan langit dan bumi.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("idbible.xml")  # Muat berkas XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Tampilkan kitab 1, pasal 1, ayat 1
```

## Peta Cakupan Dunia (110 Bahasa)

![Peta Cakupan Dunia (110 Bahasa)](../world_coverage_110.svg)

## Semua 110 Bahasa Proyek (dikelompokkan berdasarkan negara)

| # | Negara | Bahasa | Kode bahasa | Penutur | Pasal / Ayat | XML | Terjemahan |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afganistan, Pakistan | [Pashto (پښتو)](../ps/README.md) | `ps` | ~55 juta | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Afrika Selatan, Namibia | [Afrikaans](../af/README.md) | `af` | ~17 juta | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 3 | Afrika Selatan | [Xhosa (isiXhosa)](../xh/README.md) | `xh` | ~20 juta | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 4 | Afrika Selatan | [Zulu (isiZulu)](../zu/README.md) | `zu` | ~28 juta | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 5 | Albania, Kosovo | [Albania (Shqip)](../sq/README.md) | `sq` | ~7.5 juta | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 6 | Amerika Serikat, Inggris Raya, Kanada, Australia | [Inggris (English)](../en/README.md) | `en` | ~1 500 juta | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 7 | Armenia | [Armenia (Հայերեն)](../hy/README.md) | `hy` | ~6 juta | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 8 | Azerbaijan | [Azerbaijani (Azərbaycan)](../az/README.md) | `az` | ~35 juta | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 9 | Bangladesh, India | [Bengali (বাংলা)](../bn/README.md) | `bn` | ~270 juta | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 10 | Belanda, Belgia, Suriname | [Belanda (Nederlands)](../du/README.md) | `du` | ~25 juta | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 11 | Belarus | [Belarusia (Беларуская)](../be/README.md) | `be` | ~6 juta | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 12 | Bosnia dan Herzegovina | [Bosnia (Bosanski)](../bs/README.md) | `bs` | ~2.5 juta | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 13 | Brasil, Portugal, Angola, Mozambik | [Portugis (Português)](../pt/README.md) | `pt` | ~265 juta | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 14 | Bulgaria | [Bulgaria (Български)](../bg/README.md) | `bg` | ~8 juta | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 15 | Ceko | [Cheska (Čeština)](../cs/README.md) | `cs` | ~10.7 juta | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 16 | Denmark, Greenland | [Dansk](../da/README.md) | `da` | ~6 juta | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 17 | Eritrea, Etiopia | [Tigrinya (ትግርኛ)](../ti/README.md) | `ti` | ~9 juta | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 18 | Estonia | [Esti (Eesti)](../et/README.md) | `et` | ~1.1 juta | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 19 | Etiopia, Kenya | [Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 juta | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 20 | Etiopia | [Amharik (አማርኛ)](../am/README.md) | `am` | ~57 juta | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 21 | Filipina | [Cebuano](../ceb/README.md) | `ceb` | ~25 juta | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 22 | Filipina | [Filipino (Tagalog)](../tl/README.md) | `tl` | ~83 juta | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 23 | Finlandia | [Suomi](../fi/README.md) | `fi` | ~5.5 juta | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 24 | Georgia | [Georgia (ქართული)](../ka/README.md) | `ka` | ~4 juta | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 25 | Haiti | [Kreol Haiti (Kreyòl)](../ht/README.md) | `ht` | ~12 juta | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 26 | Hungaria | [Hungaria (Magyar)](../hu/README.md) | `hu` | ~13 juta | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 27 | Indonesia | **▶ Indonesia (Bahasa Indonesia)** | `id` | ~200 juta | 1189 / 31 172 | [`idbible.xml`](./idbible.xml) | Alkitab Indonesia (TL) |
| 28 | Indonesia | [Jawa (Basa Jawa)](../jv/README.md) | `jv` | ~80 juta | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 29 | Indonesia | [Sunda (Basa Sunda)](../su/README.md) | `su` | ~42 juta | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 30 | Inggris Raya | [Welsh (Cymraeg)](../cy/README.md) | `cy` | ~0.9 juta | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 31 | Inggris Raya | [Gaelik Skotlandia (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 juta | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 32 | Internasional | [Esperanto](../eo/README.md) | `eo` | ~2 juta | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 33 | Iran, Afganistan | [Persia (فارسی)](../fa/README.md) | `fa` | ~110 juta | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 34 | Irlandia | [Irlandia (Gaeilge)](../ga/README.md) | `ga` | ~1.8 juta | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 35 | Islandia | [Islandia (Íslenska)](../is/README.md) | `is` | ~0.38 juta | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 36 | Israel | [Ibrani (עברית)](../heb/README.md) | `heb` | ~9.5 juta | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 37 | Italia, Swiss | [Italia (Italiano)](../it/README.md) | `it` | ~68 juta | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 38 | Jepang | [Jepang (日本語)](../jap/README.md) | `jap` | ~125 juta | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 39 | Jerman, Austria, Swiss | [Jerman (Deutsch)](../de/README.md) | `de` | ~130 juta | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 40 | Kamboja | [Khmer (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 juta | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 41 | Kazakhstan | [Kazakh (Қазақша)](../kk/README.md) | `kk` | ~16 juta | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 42 | Kirgizstan | [Kirgiz (Кыргызча)](../ky/README.md) | `ky` | ~5 juta | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 43 | Kongo - Kinshasa, Kongo - Brazzaville | [Lingala (Lingála)](../ln/README.md) | `ln` | ~40 juta | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 44 | Korea Selatan, Korea Utara | [Korea (한국어)](../ko/README.md) | `ko` | ~82 juta | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 45 | Kroasia, Bosnia dan Herzegovina | [Kroasia (Hrvatski)](../hr/README.md) | `hr` | ~5.5 juta | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 46 | Laos | [Lao (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 juta | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 47 | Latvia | [Latvi (Latviešu)](../lv/README.md) | `lv` | ~1.8 juta | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 48 | Lituania | [Lituavi (Lietuvių)](../lt/README.md) | `lt` | ~3 juta | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 49 | Madagaskar | [Malagasi (Malagasy)](../mg/README.md) | `mg` | ~25 juta | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 50 | Makedonia Utara | [Makedonia (Македонски)](../mk/README.md) | `mk` | ~2 juta | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 51 | Malaysia, Brunei, Singapura | [Melayu (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 juta | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 52 | Malta | [Malta (Malti)](../mt/README.md) | `mt` | ~0.5 juta | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 53 | Mesir, Arab Saudi, Irak, Maroko | [Arab (العربية)](../ara/README.md) | `ara` | ~380 juta | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 54 | Mongolia, Tiongkok | [Mongolia (Монгол)](../mn/README.md) | `mn` | ~6 juta | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 55 | Myanmar (Burma) | [Burma (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 juta | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 56 | Nepal, India, Bhutan | [Nepali (नेपाली)](../ne/README.md) | `ne` | ~25 juta | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 57 | Nigeria, Niger, Ghana | [Hausa](../ha/README.md) | `ha` | ~75 juta | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 58 | Nigeria | [Igbo](../ig/README.md) | `ig` | ~30 juta | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 59 | Nigeria, Benin, Togo | [Yoruba (Yorùbá)](../yo/README.md) | `yo` | ~45 juta | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 60 | Norwegia | [Norwegia (Norsk)](../no/README.md) | `no` | ~5.5 juta | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 61 | Pakistan, India | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 juta | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 62 | Pakistan, India | [Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 juta | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 63 | Pakistan, India | [Punjabi (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 juta | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 64 | Paraguay, Argentina | [Guarani (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 juta | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 65 | Peru, Bolivia, Ekuador | [Quechua (Runasimi)](../qu/README.md) | `qu` | ~8 juta | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 66 | Polandia | [Polski](../pl/README.md) | `pl` | ~40 juta | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 67 | Prancis, Belgia, Swiss, Kanada | [Prancis (Français)](../fr/README.md) | `fr` | ~310 juta | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 68 | Rumania, Moldova | [Rumania (Română)](../ro/README.md) | `ro` | ~24 juta | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 69 | Rusia | [Bashkir (Башҡортса)](../ba/README.md) | `ba` | ~1.2 juta | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 70 | Rusia | [Chechen (Нохчийн)](../ce/README.md) | `ce` | ~1.5 juta | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 71 | Rusia, Belarus, Kazakhstan | [Rusia (Русский)](../ru/README.md) | `ru` | ~255 juta | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 72 | Rusia, Belarus, Ukraina, Serbia | [Bahasa Gereja Slavonia (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgis | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 73 | Rusia | [Tatar (Татарча)](../tt/README.md) | `tt` | ~5 juta | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 74 | Rusia | [Chuvash (Чӑвашла)](../cv/README.md) | `cv` | ~1 juta | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 75 | Rwanda, Uganda, Kongo - Kinshasa | [Kinyarwanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 juta | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 76 | Selandia Baru | [Maori (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 juta | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 77 | Serbia, Montenegro, Bosnia dan Herzegovina | [Serbia (Српски)](../sr/README.md) | `sr` | ~9 juta | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 78 | Slovakia | [Slovak (Slovenčina)](../sk/README.md) | `sk` | ~5.4 juta | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 79 | Slovenia | [Sloven (Slovenščina)](../sl/README.md) | `sl` | ~2.5 juta | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 80 | Somalia, Etiopia, Jibuti | [Somalia (Soomaali)](../so/README.md) | `so` | ~22 juta | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 81 | Spanyol, Andorra | [Katalan (Català)](../ca/README.md) | `ca` | ~10 juta | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 82 | Spanyol, Meksiko, Argentina, Kolombia | [Spanyol (Español)](../es/README.md) | `es` | ~560 juta | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 83 | Spanyol, Prancis | [Basque (Euskara)](../eu/README.md) | `eu` | ~0.8 juta | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 84 | Spanyol | [Galisia (Galego)](../gl/README.md) | `gl` | ~2.4 juta | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 85 | Sri Lanka | [Sinhala (සිංහල)](../si/README.md) | `si` | ~17 juta | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 86 | Suriah, Irak, Lebanon | [Suriah (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgis | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 87 | Swedia, Finlandia | [Swedia (Svenska)](../sv/README.md) | `sv` | ~10.5 juta | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 88 | Tajikistan | [Tajik (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 juta | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 89 | Tanzania, Kenya, Uganda, Kongo - Kinshasa | [Swahili (Kiswahili)](../sw/README.md) | `sw` | ~100 juta | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 90 | Thailand | [Thai (ไทย)](../th/README.md) | `th` | ~61 juta | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 91 | Tiongkok, Kazakhstan | [Uyghur (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 juta | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 92 | Tiongkok, Taiwan, Singapura | [Tionghoa (中文)](../zh/README.md) | `zh` | ~1 140 juta | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 93 | Turki, Irak, Iran, Suriah | [Kurdi (Kurdî)](../ku/README.md) | `ku` | ~30 juta | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 94 | Turki, Siprus | [Turki (Türkçe)](../tr/README.md) | `tr` | ~88 juta | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 95 | Turkmenistan | [Turkmen (Türkmençe)](../tk/README.md) | `tk` | ~7 juta | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 96 | Ukraina | [Ukraina (Українська)](../uk/README.md) | `uk` | ~35 juta | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 97 | Uzbekistan, Afganistan | [Uzbek (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 juta | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 98 | Vatikan | [Latin (Latina)](../la/README.md) | `la` | liturgis | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 99 | Vietnam | [Vietnam (Tiếng Việt)](../vi/README.md) | `vi` | ~86 juta | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 100 | Yunani, Siprus | [Yunani (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 juta | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 101 | Zimbabwe, Mozambik | [Shona (chiShona)](../sn/README.md) | `sn` | ~14 juta | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 102 | India | [Marathi (मराठी)](../mr/README.md) | `mr` | ~95 juta | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | India | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 juta | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | India | [Assam (অসমীয়া)](../as/README.md) | `as` | ~15 juta | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | India | [Gujarat (ગુજરાતી)](../gu/README.md) | `gu` | ~60 juta | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | India | [Oriya (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 juta | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | India, Sri Lanka, Singapura | [Tamil (தமிழ்)](../tam/README.md) | `tam` | ~85 juta | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | India | [Telugu (తెలుగు)](../te/README.md) | `te` | ~95 juta | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | India | [Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 juta | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | India | [Malayalam (മലയാളം)](../ml/README.md) | `ml` | ~38 juta | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
