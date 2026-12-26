# BibleXML — Полная коллекция Библии в формате XML на 110 языках мира

Единая открытая коллекция полных канонических текстов Библии (все **66 книг** Ветхого и Нового Завета) на **110 языках** в универсальном стандартизированном формате `biblexml` (UTF-8, без пустых глав, всего **3 451 698** стихов, суммарно **733 MB**).

В корне репозитория расположено 110 папок по кодам языков (`am/`, `ara/`, `en/`, `ru/`, `zh/` и т. д.). Внутри каждой папки находятся:
- `<lang>bible.xml` — полный текст Библии в формате `biblexml`;
- `README.md` — описание перевода, пример разбора XML, карта охвата и таблица всех 110 языков на родном языке данной папки.

## Карта охвата мира (110 языков)

![Карта охвата мира (110 языков)](./world_coverage_110.svg)

## Формат `biblexml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="ru">Библия. Русский Синодальный перевод</version>
	</descripion>
	<chapterviews>
		<chapter name="Глава"/>
		<psalom name="Псалтирь"/>
	</chapterviews>
	<booknames>
		<book name="Бытие" idbook="book1" chapters="50"/>
		<book name="Исход" idbook="book2" chapters="40"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">В начале сотворил Бог небо и землю.</verse>
			<verse id="1.1.2">Земля же была безвидна и пуста, и тьма над бездною, и Дух Божий носился над водою.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

### Быстрое чтение на Python

```python
import xml.etree.ElementTree as ET

tree = ET.parse("ru/rubible.xml")
print(tree.find(".//verse[@id='1.1.1']").text)
```

## Все 110 языков проекта (сгруппированы по странам)

| № | Страна | Язык | Код | Носителей | Глав / стихов | XML-файл | Перевод |
|---:|---|---|---|---:|---:|---|---|
| 1 | Азербайджан | [Азербайджанский (Azərbaycan)](./az/README.md) | `az` | ~35 млн | 1189 / 31 057 | [`azbible.xml`](./az/azbible.xml) (4.9 MB) | Müqəddəs Kitab |
| 2 | Албания, Косово | [Албанский (Shqip)](./sq/README.md) | `sq` | ~7.5 млн | 1189 / 31 375 | [`sqbible.xml`](./sq/sqbible.xml) (5.1 MB) | Bibla Shqip |
| 3 | Армения | [Армянский (Հայերեն)](./hy/README.md) | `hy` | ~6 млн | 1195 / 31 544 | [`hybible.xml`](./hy/hybible.xml) (7.4 MB) | Etchmiadzin (1994) |
| 4 | Афганистан, Пакистан | [Пушту (پښتو)](./ps/README.md) | `ps` | ~55 млн | 1189 / 30 280 | [`psbible.xml`](./ps/psbible.xml) (7.3 MB) | Pashto Bible (2019) |
| 5 | Бангладеш, Индия | [Бенгальский (বাংলা)](./bn/README.md) | `bn` | ~270 млн | 1189 / 30 491 | [`bnbible.xml`](./bn/bnbible.xml) (11.5 MB) | Bengali ERV |
| 6 | Беларусь | [Белорусский (Беларуская)](./be/README.md) | `be` | ~6 млн | 1190 / 31 151 | [`bebible.xml`](./be/bebible.xml) (6.7 MB) | Пераклад Васіля Сёмухі |
| 7 | Болгария | [Болгарский (Български)](./bg/README.md) | `bg` | ~8 млн | 1189 / 31 101 | [`bgbible.xml`](./bg/bgbible.xml) (7.0 MB) | Българска Библия (1940) |
| 8 | Босния и Герцеговина | [Боснийский (Bosanski)](./bs/README.md) | `bs` | ~2.5 млн | 1189 / 31 103 | [`bsbible.xml`](./bs/bsbible.xml) (4.3 MB) | Biblija (Bosanski) |
| 9 | Бразилия, Португалия, Ангола, Мозамбик | [Португальский (Português)](./pt/README.md) | `pt` | ~265 млн | 1189 / 31 100 | [`ptbible.xml`](./pt/ptbible.xml) (4.7 MB) | João Ferreira de Almeida |
| 10 | Ватикан | [Латинский (Latina)](./la/README.md) | `la` | богосл. | 1191 / 31 320 | [`labible.xml`](./la/labible.xml) (4.3 MB) | Vulgata |
| 11 | Великобритания | [Валлийский (Cymraeg)](./cy/README.md) | `cy` | ~0.9 млн | 1189 / 30 764 | [`cybible.xml`](./cy/cybible.xml) (4.9 MB) | Beibl Cymraeg (2015) |
| 12 | Великобритания | [Гэльский (Gàidhlig)](./gd/README.md) | `gd` | ~0.1 млн | 1189 / 31 104 | [`gdbible.xml`](./gd/gdbible.xml) (5.4 MB) | Am Bìoball Gàidhlig |
| 13 | Венгрия | [Венгерский (Magyar)](./hu/README.md) | `hu` | ~13 млн | 1189 / 31 340 | [`hubible.xml`](./hu/hubible.xml) (5.0 MB) | Károli Gáspár |
| 14 | Вьетнам | [Вьетнамский (Tiếng Việt)](./vi/README.md) | `vi` | ~86 млн | 1189 / 31 375 | [`vibible.xml`](./vi/vibible.xml) (5.9 MB) | Bản Truyền Thống (1934) |
| 15 | Гаити | [Гаитянский (Kreyòl)](./ht/README.md) | `ht` | ~12 млн | 1189 / 31 103 | [`htbible.xml`](./ht/htbible.xml) (4.7 MB) | Bib La (BSA) |
| 16 | Германия, Австрия, Швейцария | [Немецкий (Deutsch)](./de/README.md) | `de` | ~130 млн | 1189 / 31 077 | [`debible.xml`](./de/debible.xml) (5.0 MB) | Lutherbibel |
| 17 | Греция, Кипр | [Греческий (Ελληνικά)](./gr/README.md) | `gr` | ~13.5 млн | 1189 / 31 102 | [`grbible.xml`](./gr/grbible.xml) (8.2 MB) | Vamvas |
| 18 | Грузия | [Грузинский (ქართული)](./ka/README.md) | `ka` | ~4 млн | 1191 / 31 319 | [`kabible.xml`](./ka/kabible.xml) (9.3 MB) | Georgian Patriarchate |
| 19 | Дания, Гренландия | [Датский (Dansk)](./da/README.md) | `da` | ~6 млн | 1189 / 31 375 | [`dabible.xml`](./da/dabible.xml) (4.5 MB) | Dansk Bibel (1931/1933) |
| 20 | Египет, Саудовская Аравия, Ирак, Марокко | [Арабский (العربية)](./ara/README.md) | `ara` | ~380 млн | 1189 / 31 102 | [`arabible.xml`](./ara/arabible.xml) (5.0 MB) | Smith & Van Dyke |
| 21 | Зимбабве, Мозамбик | [Шона (chiShona)](./sn/README.md) | `sn` | ~14 млн | 1189 / 31 104 | [`snbible.xml`](./sn/snbible.xml) (4.8 MB) | Bhaibheri Dzvene (1949) |
| 22 | Израиль | [Иврит (עברית)](./heb/README.md) | `heb` | ~9.5 млн | 1189 / 31 102 | [`hebbible.xml`](./heb/hebbible.xml) (4.5 MB) | Masoretic OT + NT |
| 23 | Индонезия | [Индонезийский (Bahasa Indonesia)](./id/README.md) | `id` | ~200 млн | 1189 / 31 172 | [`idbible.xml`](./id/idbible.xml) (5.9 MB) | Alkitab Indonesia (TL) |
| 24 | Индонезия | [Яванский (Basa Jawa)](./jv/README.md) | `jv` | ~80 млн | 1189 / 31 172 | [`jvbible.xml`](./jv/jvbible.xml) (5.8 MB) | Kitab Suci (LAI) |
| 25 | Индонезия | [Сунданский (Basa Sunda)](./su/README.md) | `su` | ~42 млн | 1189 / 30 247 | [`subible.xml`](./su/subible.xml) (4.9 MB) | Kitab Suci (LAI) |
| 26 | Иран, Афганистан | [Персидский (فارسی)](./fa/README.md) | `fa` | ~110 млн | 1189 / 31 052 | [`fabible.xml`](./fa/fabible.xml) (7.2 MB) | Tarjumeh-ye Qadim |
| 27 | Ирландия | [Ирландский (Gaeilge)](./ga/README.md) | `ga` | ~1.8 млн | 1189 / 31 102 | [`gabible.xml`](./ga/gabible.xml) (5.5 MB) | An Bíobla Naofa (1817) |
| 28 | Исландия | [Исландский (Íslenska)](./is/README.md) | `is` | ~0.38 млн | 1189 / 31 383 | [`isbible.xml`](./is/isbible.xml) (4.9 MB) | Íslenska Biblían (1981) |
| 29 | Испания, Андорра | [Каталанский (Català)](./ca/README.md) | `ca` | ~10 млн | 1189 / 31 012 | [`cabible.xml`](./ca/cabible.xml) (4.8 MB) | Bíblia Catalana Interconfessional |
| 30 | Испания, Мексика, Аргентина, Колумбия | [Испанский (Español)](./es/README.md) | `es` | ~560 млн | 1189 / 31 056 | [`esbible.xml`](./es/esbible.xml) (4.7 MB) | Reina-Valera |
| 31 | Испания, Франция | [Баскский (Euskara)](./eu/README.md) | `eu` | ~0.8 млн | 1189 / 30 846 | [`eubible.xml`](./eu/eubible.xml) (4.6 MB) | Elizen Arteko Biblia (2008) |
| 32 | Испания | [Галисийский (Galego)](./gl/README.md) | `gl` | ~2.4 млн | 1188 / 31 280 | [`glbible.xml`](./gl/glbible.xml) (4.6 MB) | A Biblia Galega (SEPT) |
| 33 | Италия, Швейцария | [Итальянский (Italiano)](./it/README.md) | `it` | ~68 млн | 1189 / 31 102 | [`itbible.xml`](./it/itbible.xml) (4.9 MB) | Riveduta / Diodati |
| 34 | Казахстан | [Казахский (Қазақша)](./kk/README.md) | `kk` | ~16 млн | 1189 / 31 062 | [`kkbible.xml`](./kk/kkbible.xml) (8.4 MB) | Киелі Кітап |
| 35 | Камбоджа | [Кхмерский (ភាសាខ្មែរ)](./km/README.md) | `km` | ~18 млн | 1189 / 31 102 | [`kmbible.xml`](./km/kmbible.xml) (15.0 MB) | Khmer Standard Version (2005) |
| 36 | Киргизия | [Киргизский (Кыргызча)](./ky/README.md) | `ky` | ~5 млн | 1189 / 31 129 | [`kybible.xml`](./ky/kybible.xml) (7.6 MB) | Ыйык Китеп (2004) |
| 37 | Китай, Казахстан | [Уйгурский (ئۇيغۇرچە)](./ug/README.md) | `ug` | ~13 млн | 1189 / 30 779 | [`ugbible.xml`](./ug/ugbible.xml) (8.6 MB) | Муқәддәс Китап |
| 38 | Китай, Тайвань, Сингапур | [Китайский (中文)](./zh/README.md) | `zh` | ~1 140 млн | 1189 / 31 032 | [`zhbible.xml`](./zh/zhbible.xml) (4.0 MB) | 和合本 (CUV) |
| 39 | Конго - Киншаса, Конго - Браззавиль | [Лингала (Lingála)](./ln/README.md) | `ln` | ~40 млн | 1188 / 31 148 | [`lnbible.xml`](./ln/lnbible.xml) (5.3 MB) | Biblia Lingala (2020) |
| 40 | Лаос | [Лаосский (ພາສາລາວ)](./lo/README.md) | `lo` | ~7 млн | 1189 / 30 468 | [`lobible.xml`](./lo/lobible.xml) (13.9 MB) | Lao Revised Version (2012) |
| 41 | Латвия | [Латышский (Latviešu)](./lv/README.md) | `lv` | ~1.8 млн | 1188 / 31 146 | [`lvbible.xml`](./lv/lvbible.xml) (4.9 MB) | Latviešu Bībele (1965) |
| 42 | Литва | [Литовский (Lietuvių)](./lt/README.md) | `lt` | ~3 млн | 1189 / 31 374 | [`ltbible.xml`](./lt/ltbible.xml) (4.3 MB) | Lietuviška Biblija |
| 43 | Мадагаскар | [Малагасийский (Malagasy)](./mg/README.md) | `mg` | ~25 млн | 1188 / 30 951 | [`mgbible.xml`](./mg/mgbible.xml) (5.2 MB) | Ny Baiboly (1865) |
| 44 | Малайзия, Бруней-Даруссалам, Сингапур | [Малайский (Bahasa Melayu)](./ms/README.md) | `ms` | ~30 млн | 1189 / 31 074 | [`msbible.xml`](./ms/msbible.xml) (5.3 MB) | Alkitab Berita Baik (1996) |
| 45 | Мальта | [Мальтийский (Malti)](./mt/README.md) | `mt` | ~0.5 млн | 1191 / 31 416 | [`mtbible.xml`](./mt/mtbible.xml) (4.7 MB) | Il-Bibbja (GBM) |
| 46 | Международный | [Эсперанто (Esperanto)](./eo/README.md) | `eo` | ~2 млн | 1189 / 31 102 | [`eobible.xml`](./eo/eobible.xml) (4.6 MB) | Londona Biblio (1926) |
| 47 | Монголия, Китай | [Монгольский (Монгол)](./mn/README.md) | `mn` | ~6 млн | 1189 / 31 104 | [`mnbible.xml`](./mn/mnbible.xml) (7.3 MB) | Ариун Библи (2013) |
| 48 | Мьянма (Бирма) | [Бирманский (မြန်မာဘာသာ)](./my/README.md) | `my` | ~43 млн | 1189 / 29 046 | [`mybible.xml`](./my/mybible.xml) (12.0 MB) | Judson Bible (1928) |
| 49 | Непал, Индия, Бутан | [Непальский (नेपाली)](./ne/README.md) | `ne` | ~25 млн | 1189 / 30 548 | [`nebible.xml`](./ne/nebible.xml) (12.2 MB) | Nepali Bible (NBS) |
| 50 | Нигерия, Нигер, Гана | [Хауса (Hausa)](./ha/README.md) | `ha` | ~75 млн | 1189 / 31 087 | [`habible.xml`](./ha/habible.xml) (4.7 MB) | Littafi Mai-tsarki (2013) |
| 51 | Нигерия | [Игбо (Igbo)](./ig/README.md) | `ig` | ~30 млн | 1189 / 31 103 | [`igbible.xml`](./ig/igbible.xml) (5.0 MB) | Baịbụl Nsọ (2006) |
| 52 | Нигерия, Бенин, Того | [Йоруба (Yorùbá)](./yo/README.md) | `yo` | ~45 млн | 1189 / 31 101 | [`yobible.xml`](./yo/yobible.xml) (5.8 MB) | Bíbélì Mímọ́ (2010) |
| 53 | Нидерланды, Бельгия, Суринам | [Нидерландский (Nederlands)](./du/README.md) | `du` | ~25 млн | 1189 / 31 352 | [`dubible.xml`](./du/dubible.xml) (5.1 MB) | Statenvertaling |
| 54 | Новая Зеландия | [Маори (Te Reo Māori)](./mi/README.md) | `mi` | ~0.2 млн | 1189 / 31 102 | [`mibible.xml`](./mi/mibible.xml) (5.2 MB) | Te Paipera Tapu |
| 55 | Норвегия | [Норвежский (Norsk)](./no/README.md) | `no` | ~5.5 млн | 1189 / 31 836 | [`nobible.xml`](./no/nobible.xml) (4.7 MB) | Det Norsk Bibelselskap (1930) |
| 56 | Пакистан, Индия | [Урду (اردو)](./ur/README.md) | `ur` | ~230 млн | 1189 / 30 679 | [`urbible.xml`](./ur/urbible.xml) (7.2 MB) | Urdu Revised Version (OV) |
| 57 | Пакистан, Индия | [Синдхи (سنڌي)](./sd/README.md) | `sd` | ~35 млн | 1189 / 31 103 | [`sdbible.xml`](./sd/sdbible.xml) (7.2 MB) | Sindhi Bible |
| 58 | Пакистан, Индия | [Панджаби (ਪੰਜਾਬੀ)](./pa/README.md) | `pa` | ~120 млн | 1189 / 31 104 | [`pabible.xml`](./pa/pabible.xml) (10.3 MB) | Punjabi IRV |
| 59 | Парагвай, Аргентина | [Гуарани (Avañe'ẽ)](./gn/README.md) | `gn` | ~6.5 млн | 1189 / 31 101 | [`gnbible.xml`](./gn/gnbible.xml) (5.4 MB) | Ñandejára Ñe'ẽ |
| 60 | Перу, Боливия, Эквадор | [Кечуа (Runasimi)](./qu/README.md) | `qu` | ~8 млн | 1189 / 30 871 | [`qubible.xml`](./qu/qubible.xml) (5.4 MB) | Diospa Simin Qellqa (2010) |
| 61 | Польша | [Польский (Polski)](./pl/README.md) | `pl` | ~40 млн | 1189 / 62 419 | [`plbible.xml`](./pl/plbible.xml) (9.6 MB) | Biblia Gdańska (1881) |
| 62 | Республика Корея, КНДР | [Корейский (한국어)](./ko/README.md) | `ko` | ~82 млн | 1189 / 31 287 | [`kobible.xml`](./ko/kobible.xml) (5.3 MB) | 개역한글판 (KRV 1961) |
| 63 | Россия | [Башкирский (Башҡортса)](./ba/README.md) | `ba` | ~1.2 млн | 1189 / 30 909 | [`babible.xml`](./ba/babible.xml) (7.2 MB) | Изге Яҙма (2023) |
| 64 | Россия | [Чеченский (Нохчийн)](./ce/README.md) | `ce` | ~1.5 млн | 1189 / 31 160 | [`cebible.xml`](./ce/cebible.xml) (8.2 MB) | Делан Йозанаш |
| 65 | Россия, Беларусь, Казахстан | [Русский](./ru/README.md) | `ru` | ~255 млн | 1191 / 31 274 | [`rubible.xml`](./ru/rubible.xml) (6.8 MB) | Синодальный перевод |
| 66 | Россия, Беларусь, Украина, Сербия | [Церковнославянский (Словѣ́ньскъ)](./cu/README.md) | `cu` | богосл. | 1192 / 31 307 | [`cubible.xml`](./cu/cubible.xml) (6.5 MB) | Елизаветинская Библия (1757) |
| 67 | Россия | [Татарский (Татарча)](./tt/README.md) | `tt` | ~5 млн | 1189 / 31 078 | [`ttbible.xml`](./tt/ttbible.xml) (7.7 MB) | Изге Язма (2015) |
| 68 | Россия | [Чувашский (Чӑвашла)](./cv/README.md) | `cv` | ~1 млн | 1189 / 31 054 | [`cvbible.xml`](./cv/cvbible.xml) (7.5 MB) | Сӑваплӑ Ҫыру |
| 69 | Руанда, Уганда, Конго - Киншаса | [Киньяруанда (Ikinyarwanda)](./rw/README.md) | `rw` | ~15 млн | 1189 / 31 145 | [`rwbible.xml`](./rw/rwbible.xml) (4.6 MB) | Bibiliya Yera (2001) |
| 70 | Румыния, Молдова | [Румынский (Română)](./ro/README.md) | `ro` | ~24 млн | 1189 / 31 375 | [`robible.xml`](./ro/robible.xml) (5.0 MB) | Dumitru Cornilescu |
| 71 | Северная Македония | [Македонский (Македонски)](./mk/README.md) | `mk` | ~2 млн | 1189 / 31 373 | [`mkbible.xml`](./mk/mkbible.xml) (7.3 MB) | Македонска Библија |
| 72 | Сербия, Черногория, Босния и Герцеговина | [Сербский (Српски)](./sr/README.md) | `sr` | ~9 млн | 1189 / 31 375 | [`srbible.xml`](./sr/srbible.xml) (6.4 MB) | Даничић–Караџић |
| 73 | Сирия, Ирак, Ливан | [Сирийский (ܣܘܪܝܝܐ)](./syr/README.md) | `syr` | богосл. | 1199 / 33 546 | [`syrbible.xml`](./syr/syrbible.xml) (7.1 MB) | Peshitta |
| 74 | Словакия | [Словацкий (Slovenčina)](./sk/README.md) | `sk` | ~5.4 млн | 1197 / 31 711 | [`skbible.xml`](./sk/skbible.xml) (4.5 MB) | Katolícky preklad SSV |
| 75 | Словения | [Словенский (Slovenščina)](./sl/README.md) | `sl` | ~2.5 млн | 1189 / 31 102 | [`slbible.xml`](./sl/slbible.xml) (4.5 MB) | Slovenski standardni prevod |
| 76 | Соединенные Штаты, Великобритания, Канада, Австралия | [Английский (English)](./en/README.md) | `en` | ~1 500 млн | 1189 / 31 094 | [`enbible.xml`](./en/enbible.xml) (4.9 MB) | King James Version (KJV) |
| 77 | Сомали, Эфиопия, Джибути | [Сомали (Soomaali)](./so/README.md) | `so` | ~22 млн | 1189 / 31 103 | [`sobible.xml`](./so/sobible.xml) (5.3 MB) | Kitaabka Quduuska ah (2018) |
| 78 | Таджикистан | [Таджикский (Тоҷикӣ)](./tg/README.md) | `tg` | ~10 млн | 1189 / 31 164 | [`tgbible.xml`](./tg/tgbible.xml) (7.6 MB) | Китоби Муқаддас (1992) |
| 79 | Таиланд | [Тайский (ไทย)](./th/README.md) | `th` | ~61 млн | 1189 / 31 375 | [`thbible.xml`](./th/thbible.xml) (11.5 MB) | Thai KJV |
| 80 | Танзания, Кения, Уганда, Конго - Киншаса | [Суахили (Kiswahili)](./sw/README.md) | `sw` | ~100 млн | 1189 / 31 052 | [`swbible.xml`](./sw/swbible.xml) (4.6 MB) | Swahili Union Version (SUV) |
| 81 | Туркменистан | [Туркменский (Türkmençe)](./tk/README.md) | `tk` | ~7 млн | 1189 / 30 540 | [`tkbible.xml`](./tk/tkbible.xml) (7.3 MB) | Mukaddes Kitap (2016) |
| 82 | Турция, Ирак, Иран, Сирия | [Курдский (Kurdî)](./ku/README.md) | `ku` | ~30 млн | 1189 / 31 103 | [`kubible.xml`](./ku/kubible.xml) (7.0 MB) | Kitêba Pîroz |
| 83 | Турция, Кипр | [Турецкий (Türkçe)](./tr/README.md) | `tr` | ~88 млн | 1189 / 29 688 | [`trbible.xml`](./tr/trbible.xml) (4.5 MB) | Kutsal Kitap (Yeni Çeviri) |
| 84 | Узбекистан, Афганистан | [Узбекский (Oʻzbekcha)](./uz/README.md) | `uz` | ~45 млн | 1189 / 31 161 | [`uzbible.xml`](./uz/uzbible.xml) (7.9 MB) | Muqaddas Kitob (UZB) |
| 85 | Украина | [Украинский (Українська)](./uk/README.md) | `uk` | ~35 млн | 1190 / 31 171 | [`ukbible.xml`](./uk/ukbible.xml) (6.8 MB) | Переклад Івана Огієнка |
| 86 | Филиппины | [Себуано (Cebuano)](./ceb/README.md) | `ceb` | ~25 млн | 1189 / 31 102 | [`cebbible.xml`](./ceb/cebbible.xml) (5.8 MB) | Ang Biblia (PBS) |
| 87 | Филиппины | [Филиппинский (Tagalog)](./tl/README.md) | `tl` | ~83 млн | 1189 / 31 102 | [`tlbible.xml`](./tl/tlbible.xml) (5.6 MB) | Ang Dating Biblia (1905) |
| 88 | Финляндия | [Финский (Suomi)](./fi/README.md) | `fi` | ~5.5 млн | 1189 / 31 360 | [`fibible.xml`](./fi/fibible.xml) (5.0 MB) | Pyhä Raamattu (1933/1938) |
| 89 | Франция, Бельгия, Швейцария, Канада | [Французский (Français)](./fr/README.md) | `fr` | ~310 млн | 1189 / 31 102 | [`frbible.xml`](./fr/frbible.xml) (5.0 MB) | Louis Segond (1910) |
| 90 | Хорватия, Босния и Герцеговина | [Хорватский (Hrvatski)](./hr/README.md) | `hr` | ~5.5 млн | 1191 / 31 607 | [`hrbible.xml`](./hr/hrbible.xml) (4.3 MB) | Biblija (Hrvatski) |
| 91 | Чехия | [Чешский (Čeština)](./cs/README.md) | `cs` | ~10.7 млн | 1189 / 31 353 | [`csbible.xml`](./cs/csbible.xml) (4.7 MB) | Bible kralická (BKR) |
| 92 | Швеция, Финляндия | [Шведский (Svenska)](./sv/README.md) | `sv` | ~10.5 млн | 1189 / 31 424 | [`svbible.xml`](./sv/svbible.xml) (5.1 MB) | Svenska 1917 |
| 93 | Шри-Ланка | [Сингальский (සිංහල)](./si/README.md) | `si` | ~17 млн | 1189 / 31 102 | [`sibible.xml`](./si/sibible.xml) (10.4 MB) | Sinhala NRSV |
| 94 | Эритрея, Эфиопия | [Тигринья (ትግርኛ)](./ti/README.md) | `ti` | ~9 млн | 1189 / 30 740 | [`tibible.xml`](./ti/tibible.xml) (6.9 MB) | መጽሓፍ ቅዱስ (Tigrinya) |
| 95 | Эстония | [Эстонский (Eesti)](./et/README.md) | `et` | ~1.1 млн | 1189 / 31 458 | [`etbible.xml`](./et/etbible.xml) (4.6 MB) | Eesti Piibel (1997) |
| 96 | Эфиопия, Кения | [Оромо (Afaan Oromoo)](./om/README.md) | `om` | ~40 млн | 1189 / 31 068 | [`ombible.xml`](./om/ombible.xml) (5.2 MB) | Macaafa Qulqulluu |
| 97 | Эфиопия | [Амхарский (አማርኛ)](./am/README.md) | `am` | ~57 млн | 1189 / 30 356 | [`ambible.xml`](./am/ambible.xml) (6.4 MB) | Haile Selassie 1962 |
| 98 | Южно-Африканская Республика, Намибия | [Африкаанс (Afrikaans)](./af/README.md) | `af` | ~17 млн | 1189 / 31 203 | [`afbible.xml`](./af/afbible.xml) (4.9 MB) | Afrikaans 1933/1953 |
| 99 | Южно-Африканская Республика | [Коса (isiXhosa)](./xh/README.md) | `xh` | ~20 млн | 1189 / 30 698 | [`xhbible.xml`](./xh/xhbible.xml) (4.7 MB) | IBhayibhile (1996) |
| 100 | Южно-Африканская Республика | [Зулу (isiZulu)](./zu/README.md) | `zu` | ~28 млн | 1189 / 31 103 | [`zubible.xml`](./zu/zubible.xml) (4.6 MB) | IBhayibheli Elingcwele (2020) |
| 101 | Япония | [Японский (日本語)](./jap/README.md) | `jap` | ~125 млн | 1189 / 31 387 | [`japbible.xml`](./jap/japbible.xml) (6.1 MB) | 口語訳聖書 (Kougo-yaku) |
| 102 | Индия | [Маратхи (मराठी)](./mr/README.md) | `mr` | ~95 млн | 1189 / 30 441 | [`mrbible.xml`](./mr/mrbible.xml) (11.4 MB) | Marathi OV (BSI) |
| 103 | Индия | [Хинди (हिन्दी)](./hin/README.md) | `hin` | ~610 млн | 1189 / 31 066 | [`hinbible.xml`](./hin/hinbible.xml) (9.9 MB) | Hindi OV (BSI) |
| 104 | Индия | [Ассамский (অসমীয়া)](./as/README.md) | `as` | ~15 млн | 1189 / 31 093 | [`asbible.xml`](./as/asbible.xml) (10.9 MB) | Assamese OV (BSI) |
| 105 | Индия | [Гуджарати (ગુજરાતી)](./gu/README.md) | `gu` | ~60 млн | 1189 / 30 928 | [`gubible.xml`](./gu/gubible.xml) (10.7 MB) | Gujarati OV (BSI) |
| 106 | Индия | [Ория (ଓଡ଼ିଆ)](./or/README.md) | `or` | ~35 млн | 1189 / 31 102 | [`orbible.xml`](./or/orbible.xml) (12.2 MB) | Odia OV (BSI) |
| 107 | Индия, Шри-Ланка, Сингапур | [Тамильский (தமிழ்)](./tam/README.md) | `tam` | ~85 млн | 1189 / 31 303 | [`tambible.xml`](./tam/tambible.xml) (12.9 MB) | Tamil OV (BSI) |
| 108 | Индия | [Телугу (తెలుగు)](./te/README.md) | `te` | ~95 млн | 1189 / 31 100 | [`tebible.xml`](./te/tebible.xml) (10.7 MB) | Telugu OV (BSI) |
| 109 | Индия | [Каннада (ಕನ್ನಡ)](./kn/README.md) | `kn` | ~55 млн | 1189 / 31 103 | [`knbible.xml`](./kn/knbible.xml) (11.2 MB) | Kannada BSI |
| 110 | Индия | [Малаялам (മലയാളം)](./ml/README.md) | `ml` | ~38 млн | 1189 / 31 098 | [`mlbible.xml`](./ml/mlbible.xml) (11.4 MB) | Satyavedapustakam (1910) |
