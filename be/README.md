# Біблія — Беларуская (`be`)

- **Код мовы**: `be`
- **Файл XML**: [`bebible.xml`](./bebible.xml) (6.71 MB)
- **Краіны**: Беларусь
- **Носьбіты**: ~6 млн
- **Пераклад**: Пераклад Васіля Сёмухі
- **Склад**: **66 кніг**, **1190 раздзелаў**, **31 151 вершаў**

## Фармат XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="be">Біблія — Пераклад Васіля Сёмухі</version>
	</descripion>
	<chapterviews>
		<chapter name="Разьдзел"/>
		<psalom name="Псалмы"/>
	</chapterviews>
	<booknames>
		<book name="Быццё" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">На пачатку стварыў Бог неба і зямлю.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("bebible.xml")  # Загрузка файла XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Вывад: кніга 1, разьдзел 1, верш 1
```

## Карта ахопу свету (110 моў)

![Карта ахопу свету (110 моў)](../world_coverage_110.svg)

## Усе 110 моў праекта (згрупаваны па краінах)

| № | Краіна | Мова | Код мовы | Носьбіты | Раздзелы / Вершы | XML | Пераклад |
|---:|---|---|---|---:|---:|---|---|
| 1 | Азербайджан | [Азербайджанская (Azərbaycan)](../az/README.md) | `az` | ~35 млн | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 2 | Албанія, Косава | [Албанская (Shqip)](../sq/README.md) | `sq` | ~7.5 млн | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Арменія | [Армянская (Հայերեն)](../hy/README.md) | `hy` | ~6 млн | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | Афганістан, Пакістан | [Пушту (پښتو)](../ps/README.md) | `ps` | ~55 млн | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 5 | Балгарыя | [Балгарская (Български)](../bg/README.md) | `bg` | ~8 млн | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 6 | Бангладэш, Індыя | [Бенгальская (বাংলা)](../bn/README.md) | `bn` | ~270 млн | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 7 | Беларусь | **▶ Беларуская** | `be` | ~6 млн | 1190 / 31 151 | [`bebible.xml`](./bebible.xml) | Пераклад Васіля Сёмухі |
| 8 | Боснія і Герцагавіна | [Баснійская (Bosanski)](../bs/README.md) | `bs` | ~2.5 млн | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 9 | Бразілія, Партугалія, Ангола, Мазамбік | [Партугальская (Português)](../pt/README.md) | `pt` | ~265 млн | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 10 | Ватыкан | [Лацінская (Latina)](../la/README.md) | `la` | богаслуж. | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 11 | Венгрыя | [Венгерская (Magyar)](../hu/README.md) | `hu` | ~13 млн | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 12 | Вялікабрытанія | [Валійская (Cymraeg)](../cy/README.md) | `cy` | ~0.9 млн | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 13 | Вялікабрытанія | [Шатландская гэльская (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 млн | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 14 | В’етнам | [В’етнамская (Tiếng Việt)](../vi/README.md) | `vi` | ~86 млн | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 15 | Гаіці | [Гаіцянская крэольская (Kreyòl)](../ht/README.md) | `ht` | ~12 млн | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 16 | Германія, Аўстрыя, Швейцарыя | [Нямецкая (Deutsch)](../de/README.md) | `de` | ~130 млн | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 17 | Грузія | [Грузінская (ქართული)](../ka/README.md) | `ka` | ~4 млн | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 18 | Грэцыя, Кіпр | [Грэчаская (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 млн | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 19 | Данія, Грэнландыя | [Дацкая (Dansk)](../da/README.md) | `da` | ~6 млн | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 20 | Егіпет, Саудаўская Аравія, Ірак, Марока | [Арабская (العربية)](../ara/README.md) | `ara` | ~380 млн | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 21 | Злучаныя Штаты, Вялікабрытанія, Канада, Аўстралія | [Англійская (English)](../en/README.md) | `en` | ~1 500 млн | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 22 | Зімбабвэ, Мазамбік | [Шона (chiShona)](../sn/README.md) | `sn` | ~14 млн | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 23 | Казахстан | [Казахская (Қазақша)](../kk/README.md) | `kk` | ~16 млн | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 24 | Камбоджа | [Кхмерская (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 млн | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 25 | Конга (Кіншаса), Конга - Бразавіль | [Лінгала (Lingála)](../ln/README.md) | `ln` | ~40 млн | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 26 | Кыргызстан | [Кіргізская (Кыргызча)](../ky/README.md) | `ky` | ~5 млн | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 27 | Кітай, Казахстан | [Уйгурская (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 млн | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 28 | Кітай, Тайвань, Сінгапур | [Кітайская (中文)](../zh/README.md) | `zh` | ~1 140 млн | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 29 | Лаос | [Лаоская (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 млн | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 30 | Латвія | [Латышская (Latviešu)](../lv/README.md) | `lv` | ~1.8 млн | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 31 | Літва | [Літоўская (Lietuvių)](../lt/README.md) | `lt` | ~3 млн | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 32 | Мадагаскар | [Малагасійская (Malagasy)](../mg/README.md) | `mg` | ~25 млн | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 33 | Малайзія, Бруней, Сінгапур | [Малайская (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 млн | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 34 | Мальта | [Мальтыйская (Malti)](../mt/README.md) | `mt` | ~0.5 млн | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 35 | Манголія, Кітай | [Мангольская (Монгол)](../mn/README.md) | `mn` | ~6 млн | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 36 | Міжнародны | [Эсперанта (Esperanto)](../eo/README.md) | `eo` | ~2 млн | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 37 | М’янма (Бірма) | [Бірманская (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 млн | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 38 | Нарвегія | [Нарвежская (Norsk)](../no/README.md) | `no` | ~5.5 млн | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 39 | Непал, Індыя, Бутан | [Непальская (नेपाली)](../ne/README.md) | `ne` | ~25 млн | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 40 | Новая Зеландыя | [Маары (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 млн | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 41 | Нігерыя, Нігер, Гана | [Хауса (Hausa)](../ha/README.md) | `ha` | ~75 млн | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 42 | Нігерыя | [Ігба (Igbo)](../ig/README.md) | `ig` | ~30 млн | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 43 | Нігерыя, Бенін, Тога | [Ёруба (Yorùbá)](../yo/README.md) | `yo` | ~45 млн | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 44 | Нідэрланды, Бельгія, Сурынам | [Нідэрландская (Nederlands)](../du/README.md) | `du` | ~25 млн | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 45 | Пакістан, Індыя | [Урду (اردو)](../ur/README.md) | `ur` | ~230 млн | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 46 | Пакістан, Індыя | [Сіндхі (سنڌي)](../sd/README.md) | `sd` | ~35 млн | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 47 | Пакістан, Індыя | [Панджабі (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 млн | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 48 | Парагвай, Аргенціна | [Гуарані (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 млн | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 49 | Паўднёва-Афрыканская Рэспубліка, Намібія | [Афрыкаанс (Afrikaans)](../af/README.md) | `af` | ~17 млн | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 50 | Паўднёва-Афрыканская Рэспубліка | [Коса (isiXhosa)](../xh/README.md) | `xh` | ~20 млн | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 51 | Паўднёва-Афрыканская Рэспубліка | [Зулу (isiZulu)](../zu/README.md) | `zu` | ~28 млн | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 52 | Паўднёвая Карэя, Паўночная Карэя | [Карэйская (한국어)](../ko/README.md) | `ko` | ~82 млн | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 53 | Паўночная Македонія | [Македонская (Македонски)](../mk/README.md) | `mk` | ~2 млн | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 54 | Перу, Балівія, Эквадор | [Кечуа (Runasimi)](../qu/README.md) | `qu` | ~8 млн | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 55 | Польшча | [Польская (Polski)](../pl/README.md) | `pl` | ~40 млн | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 56 | Расія | [Башкірская (Башҡортса)](../ba/README.md) | `ba` | ~1.2 млн | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 57 | Расія | [Чачэнская (Нохчийн)](../ce/README.md) | `ce` | ~1.5 млн | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 58 | Расія, Беларусь, Казахстан | [Руская (Русский)](../ru/README.md) | `ru` | ~255 млн | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 59 | Расія, Беларусь, Украіна, Сербія | [Царкоўнаславянская (Словѣ́ньскъ)](../cu/README.md) | `cu` | богаслуж. | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 60 | Расія | [Татарская (Татарча)](../tt/README.md) | `tt` | ~5 млн | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 61 | Расія | [Чувашская (Чӑвашла)](../cv/README.md) | `cv` | ~1 млн | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 62 | Руанда, Уганда, Конга (Кіншаса) | [Руанда (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 млн | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 63 | Румынія, Малдова | [Румынская (Română)](../ro/README.md) | `ro` | ~24 млн | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 64 | Самалі, Эфіопія, Джыбуці | [Самалі (Soomaali)](../so/README.md) | `so` | ~22 млн | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 65 | Сербія, Чарнагорыя, Боснія і Герцагавіна | [Сербская (Српски)](../sr/README.md) | `sr` | ~9 млн | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 66 | Славакія | [Славацкая (Slovenčina)](../sk/README.md) | `sk` | ~5.4 млн | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 67 | Славенія | [Славенская (Slovenščina)](../sl/README.md) | `sl` | ~2.5 млн | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 68 | Сірыя, Ірак, Ліван | [Сірыйская (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | богаслуж. | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 69 | Таджыкістан | [Таджыкская (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 млн | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 70 | Тайланд | [Тайская (ไทย)](../th/README.md) | `th` | ~61 млн | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 71 | Танзанія, Кенія, Уганда, Конга (Кіншаса) | [Суахілі (Kiswahili)](../sw/README.md) | `sw` | ~100 млн | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 72 | Туркменістан | [Туркменская (Türkmençe)](../tk/README.md) | `tk` | ~7 млн | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 73 | Турцыя, Ірак, Іран, Сірыя | [Курдская (Kurdî)](../ku/README.md) | `ku` | ~30 млн | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 74 | Турцыя, Кіпр | [Турэцкая (Türkçe)](../tr/README.md) | `tr` | ~88 млн | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 75 | Узбекістан, Афганістан | [Узбекская (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 млн | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 76 | Украіна | [Украінская (Українська)](../uk/README.md) | `uk` | ~35 млн | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 77 | Францыя, Бельгія, Швейцарыя, Канада | [Французская (Français)](../fr/README.md) | `fr` | ~310 млн | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 78 | Філіпіны | [Себуана (Cebuano)](../ceb/README.md) | `ceb` | ~25 млн | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 79 | Філіпіны | [Філіпінская (Tagalog)](../tl/README.md) | `tl` | ~83 млн | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 80 | Фінляндыя | [Фінская (Suomi)](../fi/README.md) | `fi` | ~5.5 млн | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 81 | Харватыя, Боснія і Герцагавіна | [Харвацкая (Hrvatski)](../hr/README.md) | `hr` | ~5.5 млн | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 82 | Чэхія | [Чэшская (Čeština)](../cs/README.md) | `cs` | ~10.7 млн | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 83 | Швецыя, Фінляндыя | [Шведская (Svenska)](../sv/README.md) | `sv` | ~10.5 млн | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 84 | Шры-Ланка | [Сінгальская (සිංහල)](../si/README.md) | `si` | ~17 млн | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 85 | Эрытрэя, Эфіопія | [Тыгрынья (ትግርኛ)](../ti/README.md) | `ti` | ~9 млн | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 86 | Эстонія | [Эстонская (Eesti)](../et/README.md) | `et` | ~1.1 млн | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 87 | Эфіопія, Кенія | [Арома (Afaan Oromoo)](../om/README.md) | `om` | ~40 млн | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 88 | Эфіопія | [Амхарская (አማርኛ)](../am/README.md) | `am` | ~57 млн | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 89 | Японія | [Японская (日本語)](../jap/README.md) | `jap` | ~125 млн | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 90 | Ізраіль | [Іўрыт (עברית)](../heb/README.md) | `heb` | ~9.5 млн | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 91 | Інданезія | [Інданезійская (Bahasa Indonesia)](../id/README.md) | `id` | ~200 млн | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 92 | Інданезія | [Яванская (Basa Jawa)](../jv/README.md) | `jv` | ~80 млн | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 93 | Інданезія | [Сунда (Basa Sunda)](../su/README.md) | `su` | ~42 млн | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 94 | Іран, Афганістан | [Фарсі (فارسی)](../fa/README.md) | `fa` | ~110 млн | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 95 | Ірландыя | [Ірландская (Gaeilge)](../ga/README.md) | `ga` | ~1.8 млн | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 96 | Ісландыя | [Ісландская (Íslenska)](../is/README.md) | `is` | ~0.38 млн | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 97 | Іспанія, Андора | [Каталанская (Català)](../ca/README.md) | `ca` | ~10 млн | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 98 | Іспанія, Мексіка, Аргенціна, Калумбія | [Іспанская (Español)](../es/README.md) | `es` | ~560 млн | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 99 | Іспанія, Францыя | [Баскская (Euskara)](../eu/README.md) | `eu` | ~0.8 млн | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 100 | Іспанія | [Галісійская (Galego)](../gl/README.md) | `gl` | ~2.4 млн | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 101 | Італія, Швейцарыя | [Італьянская (Italiano)](../it/README.md) | `it` | ~68 млн | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 102 | Індыя | [Маратхі (मराठी)](../mr/README.md) | `mr` | ~95 млн | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Індыя | [Хіндзі (हिन्दी)](../hin/README.md) | `hin` | ~610 млн | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Індыя | [Асамская (অসমীয়া)](../as/README.md) | `as` | ~15 млн | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Індыя | [Гуджараці (ગુજરાતી)](../gu/README.md) | `gu` | ~60 млн | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Індыя | [Орыя (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 млн | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Індыя, Шры-Ланка, Сінгапур | [Тамільская (தமிழ்)](../tam/README.md) | `tam` | ~85 млн | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Індыя | [Тэлугу (తెలుగు)](../te/README.md) | `te` | ~95 млн | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Індыя | [Канада (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 млн | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Індыя | [Малаялам (മലയാളം)](../ml/README.md) | `ml` | ~38 млн | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
