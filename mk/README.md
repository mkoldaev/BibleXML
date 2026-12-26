# Библија — Македонски (`mk`)

- **Код на јазик**: `mk`
- **XML датотека**: [`mkbible.xml`](./mkbible.xml) (7.25 MB)
- **Држави**: Северна Македонија
- **Говорници**: ~2 мил.
- **Превод**: Македонска Библија
- **Содржина**: **66 книги**, **1189 глави**, **31 373 стихови**

## XML формат (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="mk">Македонска Библија</version>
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
			<verse id="1.1.1">Во почетокот Бог ги создаде небото и земјата.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("mkbible.xml")  # Вчитување на XML датотеката
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Приказ: книга 1, глава 1, стих 1
```

## Светска карта на опфат (110 јазици)

![Светска карта на опфат (110 јазици)](../world_coverage_110.svg)

## Сите 110 јазици на проектот (групирани по држави)

| № | Држава | Јазик | Код на јазик | Говорници | Глави / Стихови | XML | Превод |
|---:|---|---|---|---:|---:|---|---|
| 1 | Авганистан, Пакистан | [Паштунски (پښتو)](../ps/README.md) | `ps` | ~55 мил. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Азербејџан | [Азербејџански (Azərbaycan)](../az/README.md) | `az` | ~35 мил. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 3 | Албанија, Косово | [Албански (Shqip)](../sq/README.md) | `sq` | ~7.5 мил. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 4 | Бангладеш, Индија | [Бенгалски (বাংলা)](../bn/README.md) | `bn` | ~270 мил. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 5 | Белорусија | [Белоруски (Беларуская)](../be/README.md) | `be` | ~6 мил. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 6 | Босна и Херцеговина | [Босански (Bosanski)](../bs/README.md) | `bs` | ~2.5 мил. | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 7 | Бразил, Португалија, Ангола, Мозамбик | [Португалски (Português)](../pt/README.md) | `pt` | ~265 мил. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 8 | Бугарија | [Бугарски (Български)](../bg/README.md) | `bg` | ~8 мил. | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 9 | Ватикан | [Латински (Latina)](../la/README.md) | `la` | богослужбен | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 10 | Виетнам | [Виетнамски (Tiếng Việt)](../vi/README.md) | `vi` | ~86 мил. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 11 | Германија, Австрија, Швајцарија | [Германски (Deutsch)](../de/README.md) | `de` | ~130 мил. | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 12 | Грузија | [Грузиски (ქართული)](../ka/README.md) | `ka` | ~4 мил. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 13 | Грција, Кипар | [Грчки (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 мил. | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 14 | Данска, Гренланд | [Дански (Dansk)](../da/README.md) | `da` | ~6 мил. | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 15 | Египет, Саудиска Арабија, Ирак, Мароко | [Арапски (العربية)](../ara/README.md) | `ara` | ~380 мил. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 16 | Еритреја, Етиопија | [Тигриња (ትግርኛ)](../ti/README.md) | `ti` | ~9 мил. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 17 | Ерменија | [Ерменски (Հայերեն)](../hy/README.md) | `hy` | ~6 мил. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 18 | Естонија | [Естонски (Eesti)](../et/README.md) | `et` | ~1.1 мил. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 19 | Етиопија, Кенија | [Оромо (Afaan Oromoo)](../om/README.md) | `om` | ~40 мил. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 20 | Етиопија | [Амхарски (አማርኛ)](../am/README.md) | `am` | ~57 мил. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 21 | Зимбабве, Мозамбик | [Шона (chiShona)](../sn/README.md) | `sn` | ~14 мил. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 22 | Израел | [Хебрејски (עברית)](../heb/README.md) | `heb` | ~9.5 мил. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 23 | Индонезија | [Индонезиски (Bahasa Indonesia)](../id/README.md) | `id` | ~200 мил. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 24 | Индонезија | [Јавански (Basa Jawa)](../jv/README.md) | `jv` | ~80 мил. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 25 | Индонезија | [Сундски (Basa Sunda)](../su/README.md) | `su` | ~42 мил. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 26 | Иран, Авганистан | [Персиски (فارسی)](../fa/README.md) | `fa` | ~110 мил. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 27 | Ирска | [Ирски (Gaeilge)](../ga/README.md) | `ga` | ~1.8 мил. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 28 | Исланд | [Исландски (Íslenska)](../is/README.md) | `is` | ~0.38 мил. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 29 | Италија, Швајцарија | [Италијански (Italiano)](../it/README.md) | `it` | ~68 мил. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 30 | Казахстан | [Казашки (Қазақша)](../kk/README.md) | `kk` | ~16 мил. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 31 | Камбоџа | [Кмерски (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 мил. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 32 | Кина, Казахстан | [Ујгурски (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 мил. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 33 | Кина, Тајван, Сингапур | [Кинески (中文)](../zh/README.md) | `zh` | ~1 140 мил. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 34 | Киргистан | [Киргиски (Кыргызча)](../ky/README.md) | `ky` | ~5 мил. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 35 | Конго - Киншаса, Конго - Бразавил | [Лингала (Lingála)](../ln/README.md) | `ln` | ~40 мил. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 36 | Лаос | [Лаошки (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 мил. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 37 | Латвија | [Латвиски (Latviešu)](../lv/README.md) | `lv` | ~1.8 мил. | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 38 | Литванија | [Литвански (Lietuvių)](../lt/README.md) | `lt` | ~3 мил. | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 39 | Мадагаскар | [Малгашки (Malagasy)](../mg/README.md) | `mg` | ~25 мил. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 40 | Малезија, Брунеј, Сингапур | [Малајски (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 мил. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 41 | Малта | [Малтешки (Malti)](../mt/README.md) | `mt` | ~0.5 мил. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 42 | Меѓународен | [Есперанто (Esperanto)](../eo/README.md) | `eo` | ~2 мил. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 43 | Монголија, Кина | [Монголски (Монгол)](../mn/README.md) | `mn` | ~6 мил. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 44 | Мјанмар (Бурма) | [Бурмански (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 мил. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 45 | Непал, Индија, Бутан | [Непалски (नेपाली)](../ne/README.md) | `ne` | ~25 мил. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 46 | Нигерија, Нигер, Гана | [Хауса (Hausa)](../ha/README.md) | `ha` | ~75 мил. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 47 | Нигерија | [Игбо (Igbo)](../ig/README.md) | `ig` | ~30 мил. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 48 | Нигерија, Бенин, Того | [Јорупски (Yorùbá)](../yo/README.md) | `yo` | ~45 мил. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 49 | Нов Зеланд | [Маорски (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 мил. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 50 | Норвешка | [Норвешки (Norsk)](../no/README.md) | `no` | ~5.5 мил. | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 51 | Обединето Кралство | [Велшки (Cymraeg)](../cy/README.md) | `cy` | ~0.9 мил. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 52 | Обединето Кралство | [Шкотски гелски (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 мил. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 53 | Пакистан, Индија | [Урду (اردو)](../ur/README.md) | `ur` | ~230 мил. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 54 | Пакистан, Индија | [Синди (سنڌي)](../sd/README.md) | `sd` | ~35 мил. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 55 | Пакистан, Индија | [Пенџапски (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 мил. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 56 | Парагвај, Аргентина | [Гварански (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 мил. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 57 | Перу, Боливија, Еквадор | [Кечуански (Runasimi)](../qu/README.md) | `qu` | ~8 мил. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 58 | Полска | [Полски (Polski)](../pl/README.md) | `pl` | ~40 мил. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 59 | Романија, Молдавија | [Романски (Română)](../ro/README.md) | `ro` | ~24 мил. | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 60 | Руанда, Уганда, Конго - Киншаса | [Руандски (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 мил. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 61 | Русија | [Башкирски (Башҡортса)](../ba/README.md) | `ba` | ~1.2 мил. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 62 | Русија | [Чеченски (Нохчийн)](../ce/README.md) | `ce` | ~1.5 мил. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 63 | Русија, Белорусија, Казахстан | [Руски (Русский)](../ru/README.md) | `ru` | ~255 мил. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 64 | Русија, Белорусија, Украина, Србија | [Црковнословенски (Словѣ́ньскъ)](../cu/README.md) | `cu` | богослужбен | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 65 | Русија | [Татарски (Татарча)](../tt/README.md) | `tt` | ~5 мил. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 66 | Русија | [Чувашки (Чӑвашла)](../cv/README.md) | `cv` | ~1 мил. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 67 | Северна Македонија | **▶ Македонски** | `mk` | ~2 мил. | 1189 / 31 373 | [`mkbible.xml`](./mkbible.xml) | Македонска Библија |
| 68 | Сирија, Ирак, Либан | [Сириски (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | богослужбен | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 69 | Словачка | [Словачки (Slovenčina)](../sk/README.md) | `sk` | ~5.4 мил. | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 70 | Словенија | [Словенечки (Slovenščina)](../sl/README.md) | `sl` | ~2.5 мил. | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 71 | Соединети Американски Држави, Обединето Кралство, Канада, Австралија | [Англиски (English)](../en/README.md) | `en` | ~1 500 мил. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 72 | Сомалија, Етиопија, Џибути | [Сомалиски (Soomaali)](../so/README.md) | `so` | ~22 мил. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 73 | Србија, Црна Гора, Босна и Херцеговина | [Српски](../sr/README.md) | `sr` | ~9 мил. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 74 | Танзанија, Кенија, Уганда, Конго - Киншаса | [Свахили (Kiswahili)](../sw/README.md) | `sw` | ~100 мил. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 75 | Тајланд | [Тајландски (ไทย)](../th/README.md) | `th` | ~61 мил. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 76 | Таџикистан | [Таџикистански (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 мил. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 77 | Туркменистан | [Туркменски (Türkmençe)](../tk/README.md) | `tk` | ~7 мил. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 78 | Турција, Ирак, Иран, Сирија | [Курдски (Kurdî)](../ku/README.md) | `ku` | ~30 мил. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 79 | Турција, Кипар | [Турски (Türkçe)](../tr/README.md) | `tr` | ~88 мил. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 80 | Узбекистан, Авганистан | [Узбечки (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 мил. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 81 | Украина | [Украински (Українська)](../uk/README.md) | `uk` | ~35 мил. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 82 | Унгарија | [Унгарски (Magyar)](../hu/README.md) | `hu` | ~13 мил. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 83 | Филипини | [Себуански (Cebuano)](../ceb/README.md) | `ceb` | ~25 мил. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 84 | Филипини | [Филипински (Tagalog)](../tl/README.md) | `tl` | ~83 мил. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 85 | Финска | [Фински (Suomi)](../fi/README.md) | `fi` | ~5.5 мил. | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 86 | Франција, Белгија, Швајцарија, Канада | [Француски (Français)](../fr/README.md) | `fr` | ~310 мил. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 87 | Хаити | [Хаитски (Kreyòl)](../ht/README.md) | `ht` | ~12 мил. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 88 | Холандија, Белгија, Суринам | [Холандски (Nederlands)](../du/README.md) | `du` | ~25 мил. | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 89 | Хрватска, Босна и Херцеговина | [Хрватски (Hrvatski)](../hr/README.md) | `hr` | ~5.5 мил. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 90 | Чешка | [Чешки (Čeština)](../cs/README.md) | `cs` | ~10.7 мил. | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 91 | Шведска, Финска | [Шведски (Svenska)](../sv/README.md) | `sv` | ~10.5 мил. | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 92 | Шпанија, Андора | [Каталонски (Català)](../ca/README.md) | `ca` | ~10 мил. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 93 | Шпанија, Мексико, Аргентина, Колумбија | [Шпански (Español)](../es/README.md) | `es` | ~560 мил. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 94 | Шпанија, Франција | [Баскиски (Euskara)](../eu/README.md) | `eu` | ~0.8 мил. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 95 | Шпанија | [Галициски (Galego)](../gl/README.md) | `gl` | ~2.4 мил. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 96 | Шри Ланка | [Синхалски (සිංහල)](../si/README.md) | `si` | ~17 мил. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 97 | Јапонија | [Јапонски (日本語)](../jap/README.md) | `jap` | ~125 мил. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 98 | Јужна Кореја, Северна Кореја | [Корејски (한국어)](../ko/README.md) | `ko` | ~82 мил. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 99 | Јужноафриканска Република, Намибија | [Африканс (Afrikaans)](../af/README.md) | `af` | ~17 мил. | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 100 | Јужноафриканска Република | [Коса (isiXhosa)](../xh/README.md) | `xh` | ~20 мил. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 101 | Јужноафриканска Република | [Зулу (isiZulu)](../zu/README.md) | `zu` | ~28 мил. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 102 | Индија | [Марати (मराठी)](../mr/README.md) | `mr` | ~95 мил. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Индија | [Хинди (हिन्दी)](../hin/README.md) | `hin` | ~610 мил. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Индија | [Асамски (অসমীয়া)](../as/README.md) | `as` | ~15 мил. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Индија | [Гуџарати (ગુજરાતી)](../gu/README.md) | `gu` | ~60 мил. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Индија | [Одија (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 мил. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Индија, Шри Ланка, Сингапур | [Тамилски (தமிழ்)](../tam/README.md) | `tam` | ~85 мил. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Индија | [Телугу (తెలుగు)](../te/README.md) | `te` | ~95 мил. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Индија | [Каннада (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 мил. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Индија | [Малајалски (മലയാളം)](../ml/README.md) | `ml` | ~38 мил. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
