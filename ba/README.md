# Изге Яҙма — Башҡортса (`ba`)

- **Тел коды**: `ba`
- **XML файлы**: [`babible.xml`](./babible.xml) (7.23 MB)
- **Илдәр**: Россия
- **Һөйләшеүселәр**: ~1.2 млн
- **Тәржемә**: Изге Яҙма (2023)
- **Составы**: **66 китап**, **1189 бүлек**, **30 909 аят**

## XML форматы (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="ba">Изге Яҙма (2023)</version>
	</descripion>
	<chapterviews>
		<chapter name="Бүлек"/>
		<psalom name="Зәбүр"/>
	</chapterviews>
	<booknames>
		<book name="Башланмыш" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Иң башта Алла күк менән ерҙе яратты.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("babible.xml")  # XML файлын йөкләү
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # 1-се китап, 1-се бүлек, 1-се аятты сығарыу
```

## Донъя ҡамтыу картаһы (110 тел)

![Донъя ҡамтыу картаһы (110 тел)](../world_coverage_110.svg)

## Проекттың бөтә 110 теле (илдәр буйынса)

| № | Ил | Тел | Тел коды | Һөйләшеүселәр | Бүлектәр / Аяттар | XML | Тәржемә |
|---:|---|---|---|---:|---:|---|---|
| 1 | Myanmar (Burma) | [Бирма (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 млн | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 2 | South Korea, Төньяк Корея | [Корея (한국어)](../ko/README.md) | `ko` | ~82 млн | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 3 | Vatican City | [Латин (Latina)](../la/README.md) | `la` | ғибәҙәт | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 4 | АКШ, Берләшкән Корольлек, Канада, Австралия | [Инглиз (English)](../en/README.md) | `en` | ~1 500 млн | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 5 | Албания, Косово | [Албан (Shqip)](../sq/README.md) | `sq` | ~7.5 млн | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 6 | Бангладеш, Индия | [Бенгали (বাংলা)](../bn/README.md) | `bn` | ~270 млн | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 7 | Беларусь | [Белорус (Беларуская)](../be/README.md) | `be` | ~6 млн | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 8 | Берләшкән Корольлек | [Уэльс (Cymraeg)](../cy/README.md) | `cy` | ~0.9 млн | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 9 | Берләшкән Корольлек | [Шотланд гэль (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 млн | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 10 | Болгария | [Болгар (Български)](../bg/README.md) | `bg` | ~8 млн | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 11 | Босния һәм Герцеговина | [Босния (Bosanski)](../bs/README.md) | `bs` | ~2.5 млн | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 12 | Бразилия, Португалия, Ангола, Мозамбик | [Португал (Português)](../pt/README.md) | `pt` | ~265 млн | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 13 | Венгрия | [Венгр (Magyar)](../hu/README.md) | `hu` | ~13 млн | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 14 | Вьетнам | [Вьетнам (Tiếng Việt)](../vi/README.md) | `vi` | ~86 млн | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 15 | Гаити | [Гаити креол (Kreyòl)](../ht/README.md) | `ht` | ~12 млн | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 16 | Германия, Австрия, Швейцария | [Алман (Deutsch)](../de/README.md) | `de` | ~130 млн | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 17 | Греция, Кипр | [Грек (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 млн | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 18 | Грузия | [Грузин (ქართული)](../ka/README.md) | `ka` | ~4 млн | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 19 | Дания, Гренландия | [Дания (Dansk)](../da/README.md) | `da` | ~6 млн | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 20 | Зимбабве, Мозамбик | [chiShona](../sn/README.md) | `sn` | ~14 млн | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 21 | Израиль | [Яһүд (עברית)](../heb/README.md) | `heb` | ~9.5 млн | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 22 | Индонезия | [Индонезия (Bahasa Indonesia)](../id/README.md) | `id` | ~200 млн | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 23 | Индонезия | [Basa Jawa](../jv/README.md) | `jv` | ~80 млн | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 24 | Индонезия | [Basa Sunda](../su/README.md) | `su` | ~42 млн | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 25 | Иран, Әфганстан | [Фарсы (فارسی)](../fa/README.md) | `fa` | ~110 млн | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 26 | Ирландия | [Ирланд (Gaeilge)](../ga/README.md) | `ga` | ~1.8 млн | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 27 | Исландия | [Исланд (Íslenska)](../is/README.md) | `is` | ~0.38 млн | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 28 | Испания, Андорра | [Каталан (Català)](../ca/README.md) | `ca` | ~10 млн | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 29 | Испания, Мексика, Аргентина, Колумбия | [Испан (Español)](../es/README.md) | `es` | ~560 млн | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 30 | Испания, Франция | [Баск (Euskara)](../eu/README.md) | `eu` | ~0.8 млн | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 31 | Испания | [Галисия (Galego)](../gl/README.md) | `gl` | ~2.4 млн | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 32 | Италия, Швейцария | [Итальян (Italiano)](../it/README.md) | `it` | ~68 млн | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 33 | Казахстан | [Казакъ (Қазақша)](../kk/README.md) | `kk` | ~16 млн | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 34 | Камбоджа | [Кхмер (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 млн | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 35 | Конго (КДР), Congo - Brazzaville | [Lingála](../ln/README.md) | `ln` | ~40 млн | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 36 | Кыргызстан | [Кыргыз (Кыргызча)](../ky/README.md) | `ky` | ~5 млн | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 37 | Кытай, Казахстан | [Уйгыр (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 млн | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 38 | Кытай, Тайвань, Сингапур | [Кытай (中文)](../zh/README.md) | `zh` | ~1 140 млн | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 39 | Көньяк Африка, Намибия | [Африкаанс (Afrikaans)](../af/README.md) | `af` | ~17 млн | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 40 | Көньяк Африка | [isiXhosa](../xh/README.md) | `xh` | ~20 млн | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 41 | Көньяк Африка | [isiZulu](../zu/README.md) | `zu` | ~28 млн | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 42 | Лаос | [Лаос (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 млн | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 43 | Латвия | [Латыш (Latviešu)](../lv/README.md) | `lv` | ~1.8 млн | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 44 | Литва | [Литва (Lietuvių)](../lt/README.md) | `lt` | ~3 млн | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 45 | Мадагаскар | [Малагаси (Malagasy)](../mg/README.md) | `mg` | ~25 млн | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 46 | Малайзия, Бруней, Сингапур | [Малай (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 млн | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 47 | Мальта | [Мальта (Malti)](../mt/README.md) | `mt` | ~0.5 млн | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 48 | Мисыр, Согуд Гарәбстаны, Гыйрак, Марокко | [Гарәп (العربية)](../ara/README.md) | `ara` | ~380 млн | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 49 | Монголия, Кытай | [Монгол](../mn/README.md) | `mn` | ~6 млн | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 50 | Непал, Индия, Бутан | [Непали (नेपाली)](../ne/README.md) | `ne` | ~25 млн | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 51 | Нигерия, Нигер, Гана | [Хауса (Hausa)](../ha/README.md) | `ha` | ~75 млн | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 52 | Нигерия | [Игбо (Igbo)](../ig/README.md) | `ig` | ~30 млн | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 53 | Нигерия, Бенин, Того | [Йоруба (Yorùbá)](../yo/README.md) | `yo` | ~45 млн | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 54 | Нидерланд, Бельгия, Суринам | [Голланд (Nederlands)](../du/README.md) | `du` | ~25 млн | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 55 | Норвегия | [Norsk](../no/README.md) | `no` | ~5.5 млн | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 56 | Пакистан, Индия | [Урду (اردو)](../ur/README.md) | `ur` | ~230 млн | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 57 | Пакистан, Индия | [Синдһи (سنڌي)](../sd/README.md) | `sd` | ~35 млн | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 58 | Пакистан, Индия | [Пәнҗаби (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 млн | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 59 | Парагвай, Аргентина | [Гуарани (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 млн | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 60 | Перу, Боливия, Эквадор | [Кечуа (Runasimi)](../qu/README.md) | `qu` | ~8 млн | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 61 | Польша | [Поляк (Polski)](../pl/README.md) | `pl` | ~40 млн | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 62 | Россия | **▶ Башкорт (Башҡортса)** | `ba` | ~1.2 млн | 1189 / 30 909 | [`babible.xml`](./babible.xml) | Изге Яҙма (2023) |
| 63 | Россия | [Нохчийн](../ce/README.md) | `ce` | ~1.5 млн | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 64 | Россия, Беларусь, Казахстан | [Рус (Русский)](../ru/README.md) | `ru` | ~255 млн | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 65 | Россия, Беларусь, Украина, Сербия | [Словѣ́ньскъ](../cu/README.md) | `cu` | ғибәҙәт | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 66 | Россия | [Татар (Татарча)](../tt/README.md) | `tt` | ~5 млн | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 67 | Россия | [Чӑвашла](../cv/README.md) | `cv` | ~1 млн | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 68 | Руанда, Уганда, Конго (КДР) | [Руанда (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 млн | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 69 | Румыния, Молдова | [Румын (Română)](../ro/README.md) | `ro` | ~24 млн | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 70 | Сербия, Черногория, Босния һәм Герцеговина | [Серб (Српски)](../sr/README.md) | `sr` | ~9 млн | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 71 | Словакия | [Словак (Slovenčina)](../sk/README.md) | `sk` | ~5.4 млн | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 72 | Словения | [Словен (Slovenščina)](../sl/README.md) | `sl` | ~2.5 млн | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 73 | Сомали, Эфиопия, Җибүти | [Сомали (Soomaali)](../so/README.md) | `so` | ~22 млн | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 74 | Сүрия, Гыйрак, Ливан | [Сүрия (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | ғибәҙәт | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 75 | Тайланд | [Тай (ไทย)](../th/README.md) | `th` | ~61 млн | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 76 | Танзания, Кения, Уганда, Конго (КДР) | [Kiswahili](../sw/README.md) | `sw` | ~100 млн | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 77 | Таҗикстан | [Таҗик (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 млн | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 78 | Төньяк Македония | [Македон (Македонски)](../mk/README.md) | `mk` | ~2 млн | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 79 | Төркия, Гыйрак, Иран, Сүрия | [Көрд (Kurdî)](../ku/README.md) | `ku` | ~30 млн | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 80 | Төркия, Кипр | [Төрек (Türkçe)](../tr/README.md) | `tr` | ~88 млн | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 81 | Төркмәнстан | [Төрекмән (Türkmençe)](../tk/README.md) | `tk` | ~7 млн | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 82 | Украина | [Украин (Українська)](../uk/README.md) | `uk` | ~35 млн | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 83 | Филиппин | [Себуано (Cebuano)](../ceb/README.md) | `ceb` | ~25 млн | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 84 | Филиппин | [Филиппин (Tagalog)](../tl/README.md) | `tl` | ~83 млн | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 85 | Финляндия | [Фин (Suomi)](../fi/README.md) | `fi` | ~5.5 млн | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 86 | Франция, Бельгия, Швейцария, Канада | [Француз (Français)](../fr/README.md) | `fr` | ~310 млн | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 87 | Халыҡ-ара | [Эсперанто (Esperanto)](../eo/README.md) | `eo` | ~2 млн | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 88 | Хорватия, Босния һәм Герцеговина | [Хорват (Hrvatski)](../hr/README.md) | `hr` | ~5.5 млн | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 89 | Чехия Республикасы | [Чех (Čeština)](../cs/README.md) | `cs` | ~10.7 млн | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 90 | Швеция, Финляндия | [Швед (Svenska)](../sv/README.md) | `sv` | ~10.5 млн | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 91 | Шри-Ланка | [Сингал (සිංහල)](../si/README.md) | `si` | ~17 млн | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 92 | Эритрея, Эфиопия | [Тигринья (ትግርኛ)](../ti/README.md) | `ti` | ~9 млн | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 93 | Эстония | [Эстон (Eesti)](../et/README.md) | `et` | ~1.1 млн | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 94 | Эфиопия, Кения | [Оромо (Afaan Oromoo)](../om/README.md) | `om` | ~40 млн | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 95 | Эфиопия | [Амхар (አማርኛ)](../am/README.md) | `am` | ~57 млн | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 96 | Япония | [Япон (日本語)](../jap/README.md) | `jap` | ~125 млн | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 97 | Яңа Зеландия | [Маори (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 млн | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 98 | Үзбәкстан, Әфганстан | [Үзбәк (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 млн | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 99 | Әзәрбайҗан | [Әзәрбайҗан (Azərbaycan)](../az/README.md) | `az` | ~35 млн | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 100 | Әрмәнстан | [Әрмән (Հայերեն)](../hy/README.md) | `hy` | ~6 млн | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 101 | Әфганстан, Пакистан | [Пушту (پښتو)](../ps/README.md) | `ps` | ~55 млн | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 102 | Индия | [Маратхи (मराठी)](../mr/README.md) | `mr` | ~95 млн | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Индия | [Һинд (हिन्दी)](../hin/README.md) | `hin` | ~610 млн | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Индия | [Ассам (অসমীয়া)](../as/README.md) | `as` | ~15 млн | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Индия | [Гуҗарати (ગુજરાતી)](../gu/README.md) | `gu` | ~60 млн | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Индия | [Ория (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 млн | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Индия, Шри-Ланка, Сингапур | [Тамил (தமிழ்)](../tam/README.md) | `tam` | ~85 млн | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Индия | [Телугу (తెలుగు)](../te/README.md) | `te` | ~95 млн | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Индия | [Каннада (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 млн | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Индия | [Малаялам (മലയാളം)](../ml/README.md) | `ml` | ~38 млн | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
