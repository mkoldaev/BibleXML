# Библия — Български (`bg`)

- **Код на езика**: `bg`
- **XML файл**: [`bgbible.xml`](./bgbible.xml) (7.04 MB)
- **Държави**: България
- **Говорещи**: ~8 млн.
- **Превод**: Българска Библия (1940)
- **Съдържание**: **66 книги**, **1189 глави**, **31 101 стиха**

## XML формат (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="bg">Българска Библия (1940)</version>
	</descripion>
	<chapterviews>
		<chapter name="Глава"/>
		<psalom name="Псалми"/>
	</chapterviews>
	<booknames>
		<book name="Битие" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">В начало Бог създаде небесата и земята.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("bgbible.xml")  # Зареждане на XML файла
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Извеждане: книга 1, глава 1, стих 1
```

## Световна карта на обхвата (110 езика)

![Световна карта на обхвата (110 езика)](../world_coverage_110.svg)

## Всички 110 езика в проекта (групирани по държави)

| № | Държава | Език | Код на езика | Говорещи | Глави / Стихове | XML | Превод |
|---:|---|---|---|---:|---:|---|---|
| 1 | Азербайджан | [Азербайджански (Azərbaycan)](../az/README.md) | `az` | ~35 млн. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 2 | Албания, Косово | [Албански (Shqip)](../sq/README.md) | `sq` | ~7.5 млн. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Армения | [Арменски (Հայերեն)](../hy/README.md) | `hy` | ~6 млн. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | Афганистан, Пакистан | [Пущу (پښتو)](../ps/README.md) | `ps` | ~55 млн. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 5 | Бангладеш, Индия | [Бенгалски (বাংলা)](../bn/README.md) | `bn` | ~270 млн. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 6 | Беларус | [Беларуски (Беларуская)](../be/README.md) | `be` | ~6 млн. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 7 | Босна и Херцеговина | [Босненски (Bosanski)](../bs/README.md) | `bs` | ~2.5 млн. | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 8 | Бразилия, Португалия, Ангола, Мозамбик | [Португалски (Português)](../pt/README.md) | `pt` | ~265 млн. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 9 | България | **▶ Български** | `bg` | ~8 млн. | 1189 / 31 101 | [`bgbible.xml`](./bgbible.xml) | Българска Библия (1940) |
| 10 | Ватикан | [Латински (Latina)](../la/README.md) | `la` | богослужебен | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 11 | Виетнам | [Виетнамски (Tiếng Việt)](../vi/README.md) | `vi` | ~86 млн. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 12 | Германия, Австрия, Швейцария | [Немски (Deutsch)](../de/README.md) | `de` | ~130 млн. | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 13 | Грузия | [Грузински (ქართული)](../ka/README.md) | `ka` | ~4 млн. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 14 | Гърция, Кипър | [Гръцки (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 млн. | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 15 | Дания, Гренландия | [Датски (Dansk)](../da/README.md) | `da` | ~6 млн. | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 16 | Египет, Саудитска Арабия, Ирак, Мароко | [Арабски (العربية)](../ara/README.md) | `ara` | ~380 млн. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 17 | Еритрея, Етиопия | [Тигриня (ትግርኛ)](../ti/README.md) | `ti` | ~9 млн. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 18 | Естония | [Естонски (Eesti)](../et/README.md) | `et` | ~1.1 млн. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 19 | Етиопия, Кения | [Оромо (Afaan Oromoo)](../om/README.md) | `om` | ~40 млн. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 20 | Етиопия | [Амхарски (አማርኛ)](../am/README.md) | `am` | ~57 млн. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 21 | Зимбабве, Мозамбик | [Шона (chiShona)](../sn/README.md) | `sn` | ~14 млн. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 22 | Израел | [Иврит (עברית)](../heb/README.md) | `heb` | ~9.5 млн. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 23 | Индонезия | [Индонезийски (Bahasa Indonesia)](../id/README.md) | `id` | ~200 млн. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 24 | Индонезия | [Явански (Basa Jawa)](../jv/README.md) | `jv` | ~80 млн. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 25 | Индонезия | [Сундански (Basa Sunda)](../su/README.md) | `su` | ~42 млн. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 26 | Иран, Афганистан | [Персийски (فارسی)](../fa/README.md) | `fa` | ~110 млн. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 27 | Ирландия | [Ирландски (Gaeilge)](../ga/README.md) | `ga` | ~1.8 млн. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 28 | Исландия | [Исландски (Íslenska)](../is/README.md) | `is` | ~0.38 млн. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 29 | Испания, Андора | [Каталонски (Català)](../ca/README.md) | `ca` | ~10 млн. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 30 | Испания, Мексико, Аржентина, Колумбия | [Испански (Español)](../es/README.md) | `es` | ~560 млн. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 31 | Испания, Франция | [Баски (Euskara)](../eu/README.md) | `eu` | ~0.8 млн. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 32 | Испания | [Галисийски (Galego)](../gl/README.md) | `gl` | ~2.4 млн. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 33 | Италия, Швейцария | [Италиански (Italiano)](../it/README.md) | `it` | ~68 млн. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 34 | Казахстан | [Казахски (Қазақша)](../kk/README.md) | `kk` | ~16 млн. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 35 | Камбоджа | [Кхмерски (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 млн. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 36 | Киргизстан | [Киргизки (Кыргызча)](../ky/README.md) | `ky` | ~5 млн. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 37 | Китай, Казахстан | [Уйгурски (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 млн. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 38 | Китай, Тайван, Сингапур | [Китайски (中文)](../zh/README.md) | `zh` | ~1 140 млн. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 39 | Конго (Киншаса), Конго (Бразавил) | [Лингала (Lingála)](../ln/README.md) | `ln` | ~40 млн. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 40 | Лаос | [Лаоски (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 млн. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 41 | Латвия | [Латвийски (Latviešu)](../lv/README.md) | `lv` | ~1.8 млн. | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 42 | Литва | [Литовски (Lietuvių)](../lt/README.md) | `lt` | ~3 млн. | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 43 | Мадагаскар | [Малгашки (Malagasy)](../mg/README.md) | `mg` | ~25 млн. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 44 | Малайзия, Бруней Даруссалам, Сингапур | [Малайски (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 млн. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 45 | Малта | [Малтийски (Malti)](../mt/README.md) | `mt` | ~0.5 млн. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 46 | Международен | [Есперанто (Esperanto)](../eo/README.md) | `eo` | ~2 млн. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 47 | Мианмар (Бирма) | [Бирмански (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 млн. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 48 | Монголия, Китай | [Монголски (Монгол)](../mn/README.md) | `mn` | ~6 млн. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 49 | Непал, Индия, Бутан | [Непалски (नेपाली)](../ne/README.md) | `ne` | ~25 млн. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 50 | Нигерия, Нигер, Гана | [Хауса (Hausa)](../ha/README.md) | `ha` | ~75 млн. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 51 | Нигерия | [Игбо (Igbo)](../ig/README.md) | `ig` | ~30 млн. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 52 | Нигерия, Бенин, Того | [Йоруба (Yorùbá)](../yo/README.md) | `yo` | ~45 млн. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 53 | Нидерландия, Белгия, Суринам | [Нидерландски (Nederlands)](../du/README.md) | `du` | ~25 млн. | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 54 | Нова Зеландия | [Маорски (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 млн. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 55 | Норвегия | [Норвежки (Norsk)](../no/README.md) | `no` | ~5.5 млн. | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 56 | Обединеното кралство | [Уелски (Cymraeg)](../cy/README.md) | `cy` | ~0.9 млн. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 57 | Обединеното кралство | [Шотландски келтски (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 млн. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 58 | Пакистан, Индия | [Урду (اردو)](../ur/README.md) | `ur` | ~230 млн. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 59 | Пакистан, Индия | [Синдхи (سنڌي)](../sd/README.md) | `sd` | ~35 млн. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 60 | Пакистан, Индия | [Пенджабски (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 млн. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 61 | Парагвай, Аржентина | [Гуарани (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 млн. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 62 | Перу, Боливия, Еквадор | [Кечуа (Runasimi)](../qu/README.md) | `qu` | ~8 млн. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 63 | Полша | [Полски (Polski)](../pl/README.md) | `pl` | ~40 млн. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 64 | Руанда, Уганда, Конго (Киншаса) | [Киняруанда (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 млн. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 65 | Румъния, Молдова | [Румънски (Română)](../ro/README.md) | `ro` | ~24 млн. | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 66 | Русия | [Башкирски (Башҡортса)](../ba/README.md) | `ba` | ~1.2 млн. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 67 | Русия | [Чеченски (Нохчийн)](../ce/README.md) | `ce` | ~1.5 млн. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 68 | Русия, Беларус, Казахстан | [Руски (Русский)](../ru/README.md) | `ru` | ~255 млн. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 69 | Русия, Беларус, Украйна, Сърбия | [Църковнославянски (Словѣ́ньскъ)](../cu/README.md) | `cu` | богослужебен | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 70 | Русия | [Татарски (Татарча)](../tt/README.md) | `tt` | ~5 млн. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 71 | Русия | [Чувашки (Чӑвашла)](../cv/README.md) | `cv` | ~1 млн. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 72 | Северна Македония | [Македонски](../mk/README.md) | `mk` | ~2 млн. | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 73 | Сирия, Ирак, Ливан | [Сирийски (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | богослужебен | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 74 | Словакия | [Словашки (Slovenčina)](../sk/README.md) | `sk` | ~5.4 млн. | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 75 | Словения | [Словенски (Slovenščina)](../sl/README.md) | `sl` | ~2.5 млн. | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 76 | Сомалия, Етиопия, Джибути | [Сомалийски (Soomaali)](../so/README.md) | `so` | ~22 млн. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 77 | Съединени щати, Обединеното кралство, Канада, Австралия | [Английски (English)](../en/README.md) | `en` | ~1 500 млн. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 78 | Сърбия, Черна гора, Босна и Херцеговина | [Сръбски (Српски)](../sr/README.md) | `sr` | ~9 млн. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 79 | Таджикистан | [Таджикски (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 млн. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 80 | Тайланд | [Тайски (ไทย)](../th/README.md) | `th` | ~61 млн. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 81 | Танзания, Кения, Уганда, Конго (Киншаса) | [Суахили (Kiswahili)](../sw/README.md) | `sw` | ~100 млн. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 82 | Туркменистан | [Туркменски (Türkmençe)](../tk/README.md) | `tk` | ~7 млн. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 83 | Турция, Ирак, Иран, Сирия | [Кюрдски (Kurdî)](../ku/README.md) | `ku` | ~30 млн. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 84 | Турция, Кипър | [Турски (Türkçe)](../tr/README.md) | `tr` | ~88 млн. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 85 | Узбекистан, Афганистан | [Узбекски (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 млн. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 86 | Украйна | [Украински (Українська)](../uk/README.md) | `uk` | ~35 млн. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 87 | Унгария | [Унгарски (Magyar)](../hu/README.md) | `hu` | ~13 млн. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 88 | Филипини | [Себуански (Cebuano)](../ceb/README.md) | `ceb` | ~25 млн. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 89 | Филипини | [Филипински (Tagalog)](../tl/README.md) | `tl` | ~83 млн. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 90 | Финландия | [Фински (Suomi)](../fi/README.md) | `fi` | ~5.5 млн. | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 91 | Франция, Белгия, Швейцария, Канада | [Френски (Français)](../fr/README.md) | `fr` | ~310 млн. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 92 | Хаити | [Хаитянски креолски (Kreyòl)](../ht/README.md) | `ht` | ~12 млн. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 93 | Хърватия, Босна и Херцеговина | [Хърватски (Hrvatski)](../hr/README.md) | `hr` | ~5.5 млн. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 94 | Чехия | [Чешки (Čeština)](../cs/README.md) | `cs` | ~10.7 млн. | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 95 | Швеция, Финландия | [Шведски (Svenska)](../sv/README.md) | `sv` | ~10.5 млн. | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 96 | Шри Ланка | [Синхалски (සිංහල)](../si/README.md) | `si` | ~17 млн. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 97 | Южна Африка, Намибия | [Африканс (Afrikaans)](../af/README.md) | `af` | ~17 млн. | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 98 | Южна Африка | [Кхоса (isiXhosa)](../xh/README.md) | `xh` | ~20 млн. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 99 | Южна Африка | [Зулуски (isiZulu)](../zu/README.md) | `zu` | ~28 млн. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 100 | Южна Корея, Северна Корея | [Корейски (한국어)](../ko/README.md) | `ko` | ~82 млн. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 101 | Япония | [Японски (日本語)](../jap/README.md) | `jap` | ~125 млн. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 102 | Индия | [Марати (मराठी)](../mr/README.md) | `mr` | ~95 млн. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Индия | [Хинди (हिन्दी)](../hin/README.md) | `hin` | ~610 млн. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Индия | [Асамски (অসমীয়া)](../as/README.md) | `as` | ~15 млн. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Индия | [Гуджарати (ગુજરાતી)](../gu/README.md) | `gu` | ~60 млн. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Индия | [Ория (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 млн. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Индия, Шри Ланка, Сингапур | [Тамилски (தமிழ்)](../tam/README.md) | `tam` | ~85 млн. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Индия | [Телугу (తెలుగు)](../te/README.md) | `te` | ~95 млн. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Индия | [Каннада (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 млн. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Индия | [Малаялам (മലയാളം)](../ml/README.md) | `ml` | ~38 млн. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
