# Ариун Библи — Монгол (`mn`)

- **Хэлний код**: `mn`
- **XML файл**: [`mnbible.xml`](./mnbible.xml) (7.29 MB)
- **Улс орнууд**: Монгол, Хятад
- **Хэлэлцэгчид**: ~6 сая
- **Орчуулга**: Ариун Библи (2013)
- **Агуулга**: **66 ном**, **1189 бүлэг**, **31 104 ишлэл**

## XML формат (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="mn">Ариун Библи (2013)</version>
	</descripion>
	<chapterviews>
		<chapter name="Бүлэг"/>
		<psalom name="Дуулал"/>
	</chapterviews>
	<booknames>
		<book name="Эхлэл" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Эхэнд Бурхан тэнгэр ба газрыг бүтээжээ.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("mnbible.xml")  # XML файлыг унших
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # 1-р ном, 1-р бүлэг, 1-р ишлэлийг хэвлэх
```

## Дэлхийн хамрах газрын зураг (110 хэл)

![Дэлхийн хамрах газрын зураг (110 хэл)](../world_coverage_110.svg)

## Төслийн бүх 110 хэл (улс орноор ангилсан)

| № | Улс | Хэл | Хэлний код | Хэлэлцэгчид | Бүлэг / Ишлэл | XML | Орчуулга |
|---:|---|---|---|---:|---:|---|---|
| 1 | Азербайжан | [Азербайжан (Azərbaycan)](../az/README.md) | `az` | ~35 сая | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 2 | Албани, Косово | [Албани (Shqip)](../sq/README.md) | `sq` | ~7.5 сая | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Америкийн Нэгдсэн Улс, Их Британи, Канад, Австрали | [Англи (English)](../en/README.md) | `en` | ~1 500 сая | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 4 | Армени | [Армен (Հայերեն)](../hy/README.md) | `hy` | ~6 сая | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 5 | Афганистан, Пакистан | [Пушту (پښتو)](../ps/README.md) | `ps` | ~55 сая | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 6 | Балба, Энэтхэг, Бутан | [Балба (नेपाली)](../ne/README.md) | `ne` | ~25 сая | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 7 | Бангладеш, Энэтхэг | [Бенгал (বাংলা)](../bn/README.md) | `bn` | ~270 сая | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 8 | Беларусь | [Беларусь (Беларуская)](../be/README.md) | `be` | ~6 сая | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 9 | Болгар | [Болгар (Български)](../bg/README.md) | `bg` | ~8 сая | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 10 | Босни-Герцеговин | [Босни (Bosanski)](../bs/README.md) | `bs` | ~2.5 сая | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 11 | Бразил, Португал, Ангол, Мозамбик | [Португал (Português)](../pt/README.md) | `pt` | ~265 сая | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 12 | Ватикан хот улс | [Латин (Latina)](../la/README.md) | `la` | шашны | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 13 | Вьетнам | [Вьетнам (Tiếng Việt)](../vi/README.md) | `vi` | ~86 сая | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 14 | Гаити | [Гаитийн креол (Kreyòl)](../ht/README.md) | `ht` | ~12 сая | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 15 | Герман, Австри, Швейцарь | [Герман (Deutsch)](../de/README.md) | `de` | ~130 сая | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 16 | Грек, Кипр | [Грек (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 сая | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 17 | Гүрж | [Гүрж (ქართული)](../ka/README.md) | `ka` | ~4 сая | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 18 | Дани, Гренланд | [Дани (Dansk)](../da/README.md) | `da` | ~6 сая | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 19 | Египет, Саудын Араб, Ирак, Морокко | [Араб (العربية)](../ara/README.md) | `ara` | ~380 сая | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 20 | Зимбабве, Мозамбик | [Шона (chiShona)](../sn/README.md) | `sn` | ~14 сая | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 21 | Израиль | [Еврей (עברית)](../heb/README.md) | `heb` | ~9.5 сая | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 22 | Индонез | [Индонези (Bahasa Indonesia)](../id/README.md) | `id` | ~200 сая | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 23 | Индонез | [Ява (Basa Jawa)](../jv/README.md) | `jv` | ~80 сая | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 24 | Индонез | [Сундан (Basa Sunda)](../su/README.md) | `su` | ~42 сая | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 25 | Иран, Афганистан | [Перс (فارسی)](../fa/README.md) | `fa` | ~110 сая | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 26 | Ирланд | [Ирланд (Gaeilge)](../ga/README.md) | `ga` | ~1.8 сая | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 27 | Исланд | [Исланд (Íslenska)](../is/README.md) | `is` | ~0.38 сая | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 28 | Испани, Андорра | [Каталан (Català)](../ca/README.md) | `ca` | ~10 сая | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 29 | Испани, Мексик, Аргентин, Колумби | [Испани (Español)](../es/README.md) | `es` | ~560 сая | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 30 | Испани, Франц | [Баск (Euskara)](../eu/README.md) | `eu` | ~0.8 сая | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 31 | Испани | [Галего (Galego)](../gl/README.md) | `gl` | ~2.4 сая | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 32 | Итали, Швейцарь | [Итали (Italiano)](../it/README.md) | `it` | ~68 сая | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 33 | Их Британи | [Уэльс (Cymraeg)](../cy/README.md) | `cy` | ~0.9 сая | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 34 | Их Британи | [Шотландын гел (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 сая | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 35 | Казахстан | [Казах (Қазақша)](../kk/README.md) | `kk` | ~16 сая | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 36 | Камбож | [Кхмер (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 сая | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 37 | Конго-Киншаса, Конго-Браззавиль | [Лингала (Lingála)](../ln/README.md) | `ln` | ~40 сая | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 38 | Кыргызстан | [Киргиз (Кыргызча)](../ky/README.md) | `ky` | ~5 сая | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 39 | Лаос | [Лаос (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 сая | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 40 | Латви | [Латви (Latviešu)](../lv/README.md) | `lv` | ~1.8 сая | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 41 | Литва | [Литва (Lietuvių)](../lt/README.md) | `lt` | ~3 сая | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 42 | Мадагаскар | [Малагаси (Malagasy)](../mg/README.md) | `mg` | ~25 сая | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 43 | Малайз, Бруней, Сингапур | [Малай (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 сая | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 44 | Мальта | [Малта (Malti)](../mt/README.md) | `mt` | ~0.5 сая | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 45 | Монгол, Хятад | **▶ Монгол** | `mn` | ~6 сая | 1189 / 31 104 | [`mnbible.xml`](./mnbible.xml) | Ариун Библи (2013) |
| 46 | Мьянмар | [Бирм (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 сая | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 47 | Нигери, Нигер, Гана | [Хауса (Hausa)](../ha/README.md) | `ha` | ~75 сая | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 48 | Нигери | [Игбо (Igbo)](../ig/README.md) | `ig` | ~30 сая | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 49 | Нигери, Бенин, Того | [Ёруба (Yorùbá)](../yo/README.md) | `yo` | ~45 сая | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 50 | Нидерланд, Бельги, Суринам | [Нидерланд (Nederlands)](../du/README.md) | `du` | ~25 сая | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 51 | Норвеги | [Норвег (Norsk)](../no/README.md) | `no` | ~5.5 сая | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 52 | Олон улсын | [Эсперанто (Esperanto)](../eo/README.md) | `eo` | ~2 сая | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 53 | Орос | [Башкир (Башҡортса)](../ba/README.md) | `ba` | ~1.2 сая | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 54 | Орос | [Чечень (Нохчийн)](../ce/README.md) | `ce` | ~1.5 сая | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 55 | Орос, Беларусь, Казахстан | [Орос (Русский)](../ru/README.md) | `ru` | ~255 сая | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 56 | Орос, Беларусь, Украин, Серби | [Сүмийн славян (Словѣ́ньскъ)](../cu/README.md) | `cu` | шашны | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 57 | Орос | [Татар (Татарча)](../tt/README.md) | `tt` | ~5 сая | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 58 | Орос | [Чуваш (Чӑвашла)](../cv/README.md) | `cv` | ~1 сая | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 59 | Пакистан, Энэтхэг | [Урду (اردو)](../ur/README.md) | `ur` | ~230 сая | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 60 | Пакистан, Энэтхэг | [Синдхи (سنڌي)](../sd/README.md) | `sd` | ~35 сая | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 61 | Пакистан, Энэтхэг | [Панжаби (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 сая | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 62 | Парагвай, Аргентин | [Гуарани (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 сая | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 63 | Перу, Боливи, Эквадор | [Кечуа (Runasimi)](../qu/README.md) | `qu` | ~8 сая | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 64 | Польш | [Польш (Polski)](../pl/README.md) | `pl` | ~40 сая | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 65 | Руанда, Уганда, Конго-Киншаса | [Киньяруанда (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 сая | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 66 | Румын, Молдова | [Румын (Română)](../ro/README.md) | `ro` | ~24 сая | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 67 | Серби, Монтенегро, Босни-Герцеговин | [Серб (Српски)](../sr/README.md) | `sr` | ~9 сая | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 68 | Сири, Ирак, Ливан | [Сири (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | шашны | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 69 | Словак | [Словак (Slovenčina)](../sk/README.md) | `sk` | ~5.4 сая | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 70 | Словени | [Словени (Slovenščina)](../sl/README.md) | `sl` | ~2.5 сая | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 71 | Сомали, Этиоп, Джибути | [Сомали (Soomaali)](../so/README.md) | `so` | ~22 сая | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 72 | Тажикистан | [Тажик (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 сая | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 73 | Тайланд | [Тай (ไทย)](../th/README.md) | `th` | ~61 сая | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 74 | Танзани, Кени, Уганда, Конго-Киншаса | [Свахили (Kiswahili)](../sw/README.md) | `sw` | ~100 сая | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 75 | Турк, Ирак, Иран, Сири | [Курд (Kurdî)](../ku/README.md) | `ku` | ~30 сая | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 76 | Турк, Кипр | [Турк (Türkçe)](../tr/README.md) | `tr` | ~88 сая | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 77 | Туркменистан | [Туркмен (Türkmençe)](../tk/README.md) | `tk` | ~7 сая | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 78 | Узбекистан, Афганистан | [Узбек (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 сая | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 79 | Украин | [Украин (Українська)](../uk/README.md) | `uk` | ~35 сая | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 80 | Унгар | [Мажар (Magyar)](../hu/README.md) | `hu` | ~13 сая | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 81 | Филиппин | [Себуано (Cebuano)](../ceb/README.md) | `ceb` | ~25 сая | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 82 | Филиппин | [Филипино (Tagalog)](../tl/README.md) | `tl` | ~83 сая | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 83 | Финлянд | [Фин (Suomi)](../fi/README.md) | `fi` | ~5.5 сая | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 84 | Франц, Бельги, Швейцарь, Канад | [Франц (Français)](../fr/README.md) | `fr` | ~310 сая | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 85 | Хойд Македон | [Македон (Македонски)](../mk/README.md) | `mk` | ~2 сая | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 86 | Хорват, Босни-Герцеговин | [Хорват (Hrvatski)](../hr/README.md) | `hr` | ~5.5 сая | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 87 | Хятад, Казахстан | [Уйгур (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 сая | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 88 | Хятад, Тайвань, Сингапур | [Хятад (中文)](../zh/README.md) | `zh` | ~1 140 сая | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 89 | Чех | [Чех (Čeština)](../cs/README.md) | `cs` | ~10.7 сая | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 90 | Швед, Финлянд | [Швед (Svenska)](../sv/README.md) | `sv` | ~10.5 сая | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 91 | Шинэ Зеланд | [Маори (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 сая | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 92 | Шри-Ланка | [Синхала (සිංහල)](../si/README.md) | `si` | ~17 сая | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 93 | Эритрей, Этиоп | [Тигринья (ትግርኛ)](../ti/README.md) | `ti` | ~9 сая | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 94 | Эстони | [Эстони (Eesti)](../et/README.md) | `et` | ~1.1 сая | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 95 | Этиоп, Кени | [Оромо (Afaan Oromoo)](../om/README.md) | `om` | ~40 сая | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 96 | Этиоп | [Амхар (አማርኛ)](../am/README.md) | `am` | ~57 сая | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 97 | Япон | [Япон (日本語)](../jap/README.md) | `jap` | ~125 сая | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 98 | Өмнөд Африк, Намиби | [Африкаанс (Afrikaans)](../af/README.md) | `af` | ~17 сая | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 99 | Өмнөд Африк | [Хоса (isiXhosa)](../xh/README.md) | `xh` | ~20 сая | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 100 | Өмнөд Африк | [Зулу (isiZulu)](../zu/README.md) | `zu` | ~28 сая | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 101 | Өмнөд Солонгос, Хойд Солонгос | [Солонгос (한국어)](../ko/README.md) | `ko` | ~82 сая | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 102 | Энэтхэг | [Марати (मराठी)](../mr/README.md) | `mr` | ~95 сая | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Энэтхэг | [Хинди (हिन्दी)](../hin/README.md) | `hin` | ~610 сая | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Энэтхэг | [Ассам (অসমীয়া)](../as/README.md) | `as` | ~15 сая | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Энэтхэг | [Гужарати (ગુજરાતી)](../gu/README.md) | `gu` | ~60 сая | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Энэтхэг | [Ория (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 сая | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Энэтхэг, Шри-Ланка, Сингапур | [Тамил (தமிழ்)](../tam/README.md) | `tam` | ~85 сая | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Энэтхэг | [Тэлүгү (తెలుగు)](../te/README.md) | `te` | ~95 сая | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Энэтхэг | [Каннада (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 сая | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Энэтхэг | [Малаялам (മലയാളം)](../ml/README.md) | `ml` | ~38 сая | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
