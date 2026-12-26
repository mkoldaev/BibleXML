# Biblia — Polski (`pl`)

- **Kod języka**: `pl`
- **Plik XML**: [`plbible.xml`](./plbible.xml) (9.56 MB)
- **Kraje**: Polska
- **Użytkownicy**: ~40 mln
- **Przekład**: Biblia Gdańska (1881)
- **Zawartość**: **66 ksiąg**, **1189 rozdziałów**, **62 419 wersetów**

## Format XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="pl">Biblia Gdańska (1881)</version>
	</descripion>
	<chapterviews>
		<chapter name="Rozdział"/>
		<psalom name="Księga Psalmów"/>
	</chapterviews>
	<booknames>
		<book name="Księga Rodzaju" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Na początku stworzył Bóg niebo i ziemię.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("plbible.xml")  # Wczytaj plik XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Wypisz księgę 1, rozdział 1, werset 1
```

## Mapa zasięgu na świecie (110 języków)

![Mapa zasięgu na świecie (110 języków)](../world_coverage_110.svg)

## Wszystkie 110 języków projektu (według krajów)

| # | Kraj | Język | Kod języka | Użytkownicy | Rozdziały / Wersety | XML | Przekład |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afganistan, Pakistan | [Paszto (پښتو)](../ps/README.md) | `ps` | ~55 mln | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Albania, Kosowo | [Albański (Shqip)](../sq/README.md) | `sq` | ~7.5 mln | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Armenia | [Ormiański (Հայերեն)](../hy/README.md) | `hy` | ~6 mln | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | Azerbejdżan | [Azerbejdżański (Azərbaycan)](../az/README.md) | `az` | ~35 mln | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 5 | Bangladesz, Indie | [Bengalski (বাংলা)](../bn/README.md) | `bn` | ~270 mln | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 6 | Białoruś | [Białoruski (Беларуская)](../be/README.md) | `be` | ~6 mln | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 7 | Bośnia i Hercegowina | [Bośniacki (Bosanski)](../bs/README.md) | `bs` | ~2.5 mln | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 8 | Brazylia, Portugalia, Angola, Mozambik | [Portugalski (Português)](../pt/README.md) | `pt` | ~265 mln | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 9 | Bułgaria | [Bułgarski (Български)](../bg/README.md) | `bg` | ~8 mln | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 10 | Chiny, Kazachstan | [Ujgurski (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 mln | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 11 | Chiny, Tajwan, Singapur | [Chiński (中文)](../zh/README.md) | `zh` | ~1 140 mln | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 12 | Chorwacja, Bośnia i Hercegowina | [Chorwacki (Hrvatski)](../hr/README.md) | `hr` | ~5.5 mln | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 13 | Czechy | [Czeski (Čeština)](../cs/README.md) | `cs` | ~10.7 mln | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 14 | Dania, Grenlandia | [Duński (Dansk)](../da/README.md) | `da` | ~6 mln | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 15 | Demokratyczna Republika Konga, Kongo | [Lingala (Lingála)](../ln/README.md) | `ln` | ~40 mln | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 16 | Egipt, Arabia Saudyjska, Irak, Maroko | [Arabski (العربية)](../ara/README.md) | `ara` | ~380 mln | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 17 | Erytrea, Etiopia | [Tigrinia (ትግርኛ)](../ti/README.md) | `ti` | ~9 mln | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 18 | Estonia | [Estoński (Eesti)](../et/README.md) | `et` | ~1.1 mln | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 19 | Etiopia, Kenia | [Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 mln | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 20 | Etiopia | [Amharski (አማርኛ)](../am/README.md) | `am` | ~57 mln | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 21 | Filipiny | [Cebuański (Cebuano)](../ceb/README.md) | `ceb` | ~25 mln | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 22 | Filipiny | [Filipiński (Tagalog)](../tl/README.md) | `tl` | ~83 mln | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 23 | Finlandia | [Fiński (Suomi)](../fi/README.md) | `fi` | ~5.5 mln | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 24 | Francja, Belgia, Szwajcaria, Kanada | [Francuski (Français)](../fr/README.md) | `fr` | ~310 mln | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 25 | Grecja, Cypr | [Grecki (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 mln | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 26 | Gruzja | [Gruziński (ქართული)](../ka/README.md) | `ka` | ~4 mln | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 27 | Haiti | [Kreolski haitański (Kreyòl)](../ht/README.md) | `ht` | ~12 mln | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 28 | Hiszpania, Andora | [Kataloński (Català)](../ca/README.md) | `ca` | ~10 mln | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 29 | Hiszpania, Meksyk, Argentyna, Kolumbia | [Hiszpański (Español)](../es/README.md) | `es` | ~560 mln | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 30 | Hiszpania, Francja | [Baskijski (Euskara)](../eu/README.md) | `eu` | ~0.8 mln | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 31 | Hiszpania | [Galicyjski (Galego)](../gl/README.md) | `gl` | ~2.4 mln | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 32 | Holandia, Belgia, Surinam | [Niderlandzki (Nederlands)](../du/README.md) | `du` | ~25 mln | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 33 | Indonezja | [Indonezyjski (Bahasa Indonesia)](../id/README.md) | `id` | ~200 mln | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 34 | Indonezja | [Jawajski (Basa Jawa)](../jv/README.md) | `jv` | ~80 mln | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 35 | Indonezja | [Sundajski (Basa Sunda)](../su/README.md) | `su` | ~42 mln | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 36 | Iran, Afganistan | [Perski (فارسی)](../fa/README.md) | `fa` | ~110 mln | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 37 | Irlandia | [Irlandzki (Gaeilge)](../ga/README.md) | `ga` | ~1.8 mln | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 38 | Islandia | [Islandzki (Íslenska)](../is/README.md) | `is` | ~0.38 mln | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 39 | Izrael | [Hebrajski (עברית)](../heb/README.md) | `heb` | ~9.5 mln | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 40 | Japonia | [Japoński (日本語)](../jap/README.md) | `jap` | ~125 mln | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 41 | Kambodża | [Khmerski (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 mln | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 42 | Kazachstan | [Kazachski (Қазақша)](../kk/README.md) | `kk` | ~16 mln | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 43 | Kirgistan | [Kirgiski (Кыргызча)](../ky/README.md) | `ky` | ~5 mln | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 44 | Korea Południowa, Korea Północna | [Koreański (한국어)](../ko/README.md) | `ko` | ~82 mln | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 45 | Laos | [Laotański (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 mln | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 46 | Litwa | [Litewski (Lietuvių)](../lt/README.md) | `lt` | ~3 mln | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 47 | Macedonia Północna | [Macedoński (Македонски)](../mk/README.md) | `mk` | ~2 mln | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 48 | Madagaskar | [Malgaski (Malagasy)](../mg/README.md) | `mg` | ~25 mln | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 49 | Malezja, Brunei, Singapur | [Malajski (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 mln | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 50 | Malta | [Maltański (Malti)](../mt/README.md) | `mt` | ~0.5 mln | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 51 | Międzynarodowy | [Esperanto](../eo/README.md) | `eo` | ~2 mln | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 52 | Mjanma (Birma) | [Birmański (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 mln | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 53 | Mongolia, Chiny | [Mongolski (Монгол)](../mn/README.md) | `mn` | ~6 mln | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 54 | Nepal, Indie, Bhutan | [Nepalski (नेपाली)](../ne/README.md) | `ne` | ~25 mln | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 55 | Niemcy, Austria, Szwajcaria | [Niemiecki (Deutsch)](../de/README.md) | `de` | ~130 mln | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 56 | Nigeria, Niger, Ghana | [Hausa](../ha/README.md) | `ha` | ~75 mln | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 57 | Nigeria | [Igbo](../ig/README.md) | `ig` | ~30 mln | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 58 | Nigeria, Benin, Togo | [Joruba (Yorùbá)](../yo/README.md) | `yo` | ~45 mln | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 59 | Norwegia | [Norweski (Norsk)](../no/README.md) | `no` | ~5.5 mln | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 60 | Nowa Zelandia | [Maoryjski (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 mln | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 61 | Pakistan, Indie | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 mln | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 62 | Pakistan, Indie | [Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 mln | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 63 | Pakistan, Indie | [Pendżabski (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 mln | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 64 | Paragwaj, Argentyna | [Guarani (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 mln | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 65 | Peru, Boliwia, Ekwador | [Keczua (Runasimi)](../qu/README.md) | `qu` | ~8 mln | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 66 | Polska | **▶ Polski** | `pl` | ~40 mln | 1189 / 62 419 | [`plbible.xml`](./plbible.xml) | Biblia Gdańska (1881) |
| 67 | Republika Południowej Afryki, Namibia | [Afrikaans](../af/README.md) | `af` | ~17 mln | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 68 | Republika Południowej Afryki | [Khosa (isiXhosa)](../xh/README.md) | `xh` | ~20 mln | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 69 | Republika Południowej Afryki | [Zulu (isiZulu)](../zu/README.md) | `zu` | ~28 mln | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 70 | Rosja | [Baszkirski (Башҡортса)](../ba/README.md) | `ba` | ~1.2 mln | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 71 | Rosja | [Czeczeński (Нохчийн)](../ce/README.md) | `ce` | ~1.5 mln | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 72 | Rosja, Białoruś, Kazachstan | [Rosyjski (Русский)](../ru/README.md) | `ru` | ~255 mln | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 73 | Rosja, Białoruś, Ukraina, Serbia | [Cerkiewnosłowiański (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgiczny | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 74 | Rosja | [Tatarski (Татарча)](../tt/README.md) | `tt` | ~5 mln | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 75 | Rosja | [Czuwaski (Чӑвашла)](../cv/README.md) | `cv` | ~1 mln | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 76 | Rumunia, Mołdawia | [Rumuński (Română)](../ro/README.md) | `ro` | ~24 mln | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 77 | Rwanda, Uganda, Demokratyczna Republika Konga | [Kinya-ruanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 mln | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 78 | Serbia, Czarnogóra, Bośnia i Hercegowina | [Serbski (Српски)](../sr/README.md) | `sr` | ~9 mln | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 79 | Somalia, Etiopia, Dżibuti | [Somalijski (Soomaali)](../so/README.md) | `so` | ~22 mln | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 80 | Sri Lanka | [Syngaleski (සිංහල)](../si/README.md) | `si` | ~17 mln | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 81 | Stany Zjednoczone, Wielka Brytania, Kanada, Australia | [Angielski (English)](../en/README.md) | `en` | ~1 500 mln | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 82 | Syria, Irak, Liban | [Syryjski (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgiczny | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 83 | Szwecja, Finlandia | [Szwedzki (Svenska)](../sv/README.md) | `sv` | ~10.5 mln | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 84 | Słowacja | [Słowacki (Slovenčina)](../sk/README.md) | `sk` | ~5.4 mln | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 85 | Słowenia | [Słoweński (Slovenščina)](../sl/README.md) | `sl` | ~2.5 mln | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 86 | Tadżykistan | [Tadżycki (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 mln | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 87 | Tajlandia | [Tajski (ไทย)](../th/README.md) | `th` | ~61 mln | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 88 | Tanzania, Kenia, Uganda, Demokratyczna Republika Konga | [Suahili (Kiswahili)](../sw/README.md) | `sw` | ~100 mln | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 89 | Turcja, Irak, Iran, Syria | [Kurdyjski (Kurdî)](../ku/README.md) | `ku` | ~30 mln | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 90 | Turcja, Cypr | [Turecki (Türkçe)](../tr/README.md) | `tr` | ~88 mln | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 91 | Turkmenistan | [Turkmeński (Türkmençe)](../tk/README.md) | `tk` | ~7 mln | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 92 | Ukraina | [Ukraiński (Українська)](../uk/README.md) | `uk` | ~35 mln | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 93 | Uzbekistan, Afganistan | [Uzbecki (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 mln | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 94 | Watykan | [Łaciński (Latina)](../la/README.md) | `la` | liturgiczny | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 95 | Wielka Brytania | [Walijski (Cymraeg)](../cy/README.md) | `cy` | ~0.9 mln | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 96 | Wielka Brytania | [Szkocki gaelicki (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 mln | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 97 | Wietnam | [Wietnamski (Tiếng Việt)](../vi/README.md) | `vi` | ~86 mln | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 98 | Węgry | [Węgierski (Magyar)](../hu/README.md) | `hu` | ~13 mln | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 99 | Włochy, Szwajcaria | [Włoski (Italiano)](../it/README.md) | `it` | ~68 mln | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 100 | Zimbabwe, Mozambik | [Shona (chiShona)](../sn/README.md) | `sn` | ~14 mln | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 101 | Łotwa | [Łotewski (Latviešu)](../lv/README.md) | `lv` | ~1.8 mln | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 102 | Indie | [Marathi (मराठी)](../mr/README.md) | `mr` | ~95 mln | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Indie | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 mln | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Indie | [Asamski (অসমীয়া)](../as/README.md) | `as` | ~15 mln | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Indie | [Gudżarati (ગુજરાતી)](../gu/README.md) | `gu` | ~60 mln | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Indie | [Orija (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 mln | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Indie, Sri Lanka, Singapur | [Tamilski (தமிழ்)](../tam/README.md) | `tam` | ~85 mln | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Indie | [Telugu (తెలుగు)](../te/README.md) | `te` | ~95 mln | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Indie | [Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 mln | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Indie | [Malajalam (മലയാളം)](../ml/README.md) | `ml` | ~38 mln | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
