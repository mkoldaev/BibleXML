# مۇقەددەس كىتاب — ئۇيغۇرچە (`ug`)

- **تىل كودى**: `ug`
- **XML ھۆججىتى**: [`ugbible.xml`](./ugbible.xml) (8.59 MB)
- **دۆلەتلەر**: جۇڭگو, قازاقىستان
- **سۆزلىگۈچىلەر**: ~13 مىليون
- **تەرجىمە**: Муқәддәс Китап
- **مەزمۇن**: **66 كىتاب**, **1189 باب**, **30 779 ئايەت**

## XML فورماتى (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="ug">مۇقەددەس كىتاب — Муқәддәс Китап</version>
	</descripion>
	<chapterviews>
		<chapter name="باب"/>
		<psalom name="زەبۇر"/>
	</chapterviews>
	<booknames>
		<book name="ئالەمنىڭ يارىتىلىشى" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">خۇدا ھەممىدىن بۇرۇن پۈتۈن ئالەمنى ياراتتى.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("ugbible.xml")  # XML ھۆججىتىنى يۈكلەش
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # 1-كىتاب، 1-باب، 1-ئايەتنى كۆرسىتىش
```

## دۇنيا خەرىتىسى (110 تىل)

![دۇنيا خەرىتىسى (110 تىل)](../world_coverage_110.svg)

## تۈردىكى بارلىق 110 تىل (دۆلەتلەر بويىچە)

| # | دۆلەت | تىل | تىل كودى | سۆزلىگۈچىلەر | بابلار / ئايەتلەر | XML | تەرجىمە |
|---:|---|---|---|---:|---:|---|---|
| 1 | ئافغانىستان, پاكىستان | [پۇشتۇچە (پښتو)](../ps/README.md) | `ps` | ~55 مىليون | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | ئالبانىيە, كوسوۋو | [ئالبانچە (Shqip)](../sq/README.md) | `sq` | ~7.5 مىليون | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | ئامېرىكا قوشما ئىشتاتلىرى, بىرلەشمە پادىشاھلىق, كانادا, ئاۋسترالىيە | [ئىنگلىزچە (English)](../en/README.md) | `en` | ~1 500 مىليون | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 4 | ئىتالىيە, شىۋېتسارىيە | [ئىتالىيانچە (Italiano)](../it/README.md) | `it` | ~68 مىليون | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 5 | ئىران, ئافغانىستان | [پارسچە (فارسی)](../fa/README.md) | `fa` | ~110 مىليون | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 6 | ئىرېلاندىيە | [ئىرېلاندچە (Gaeilge)](../ga/README.md) | `ga` | ~1.8 مىليون | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 7 | ئىسرائىلىيە | [ئىبرانىيچە (עברית)](../heb/README.md) | `heb` | ~9.5 مىليون | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 8 | ئىسلاندىيە | [ئىسلاندچە (Íslenska)](../is/README.md) | `is` | ~0.38 مىليون | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 9 | ئىسپانىيە, ئاندوررا | [كاتالانچە (Català)](../ca/README.md) | `ca` | ~10 مىليون | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 10 | ئىسپانىيە, مېكسىكا, ئارگېنتىنا, كولومبىيە | [ئىسپانچە (Español)](../es/README.md) | `es` | ~560 مىليون | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 11 | ئىسپانىيە, فىرانسىيە | [باسكىچە (Euskara)](../eu/README.md) | `eu` | ~0.8 مىليون | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 12 | ئىسپانىيە | [گالىچە (Galego)](../gl/README.md) | `gl` | ~2.4 مىليون | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 13 | ئۆزبېكىستان, ئافغانىستان | [ئۆزبېكچە (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 مىليون | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 14 | ئۇكرائىنا | [ئۇكرائىنچە (Українська)](../uk/README.md) | `uk` | ~35 مىليون | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 15 | ئېرىترىيە, ئېفىيوپىيە | [تىگرىنياچە (ትግርኛ)](../ti/README.md) | `ti` | ~9 مىليون | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 16 | ئېستونىيە | [ئېستونچە (Eesti)](../et/README.md) | `et` | ~1.1 مىليون | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 17 | ئېفىيوپىيە, كېنىيە | [ئوروموچە (Afaan Oromoo)](../om/README.md) | `om` | ~40 مىليون | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 18 | ئېفىيوپىيە | [ئامھارچە (አማርኛ)](../am/README.md) | `am` | ~57 مىليون | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 19 | ئەرمېنىيە | [ئەرمېنچە (Հայերեն)](../hy/README.md) | `hy` | ~6 مىليون | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 20 | ئەزەربەيجان | [ئەزەربەيجانچە (Azərbaycan)](../az/README.md) | `az` | ~35 مىليون | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 21 | بوسىنىيە ۋە گېرتسېگوۋىنا | [بوسىنچە (Bosanski)](../bs/README.md) | `bs` | ~2.5 مىليون | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 22 | بىرازىلىيە, پورتۇگالىيە, ئانگولا, موزامبىك | [پورتۇگالچە (Português)](../pt/README.md) | `pt` | ~265 مىليون | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 23 | بىرلەشمە پادىشاھلىق | [ۋېلشچە (Cymraeg)](../cy/README.md) | `cy` | ~0.9 مىليون | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 24 | بىرلەشمە پادىشاھلىق | [شوتلاندىيە گايلچىسى (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 مىليون | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 25 | بىرما | [بىرماچە (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 مىليون | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 26 | بۇلغارىيە | [بۇلغارچە (Български)](../bg/README.md) | `bg` | ~8 مىليون | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 27 | بېلارۇسىيە | [بېلارۇسچە (Беларуская)](../be/README.md) | `be` | ~6 مىليون | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 28 | بېنگال, ھىندىستان | [بېنگالچە (বাংলা)](../bn/README.md) | `bn` | ~270 مىليون | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 29 | تاجىكىستان | [تاجىكچە (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 مىليون | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 30 | تانزانىيە, كېنىيە, ئۇگاندا, كونگو - كىنشاسا | [سىۋاھىلچە (Kiswahili)](../sw/README.md) | `sw` | ~100 مىليون | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 31 | تايلاند | [تايلاندچە (ไทย)](../th/README.md) | `th` | ~61 مىليون | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 32 | تۈركمەنىستان | [تۈركمەنچە (Türkmençe)](../tk/README.md) | `tk` | ~7 مىليون | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 33 | تۈركىيە, ئىراق, ئىران, سۇرىيە | [كۇردچە (Kurdî)](../ku/README.md) | `ku` | ~30 مىليون | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 34 | تۈركىيە, سىپرۇس | [تۈركچە (Türkçe)](../tr/README.md) | `tr` | ~88 مىليون | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 35 | جۇڭگو, قازاقىستان | **▶ ئۇيغۇرچە** | `ug` | ~13 مىليون | 1189 / 30 779 | [`ugbible.xml`](./ugbible.xml) | Муқәддәс Китап |
| 36 | جۇڭگو, تەيۋەن, سىنگاپور | [خەنزۇچە (中文)](../zh/README.md) | `zh` | ~1 140 مىليون | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 37 | جەنۇبىي ئافرىقا, نامىبىيە | [ئافرىكانچە (Afrikaans)](../af/README.md) | `af` | ~17 مىليون | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 38 | جەنۇبىي ئافرىقا | [خوساچە (isiXhosa)](../xh/README.md) | `xh` | ~20 مىليون | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 39 | جەنۇبىي ئافرىقا | [زۇلۇچە (isiZulu)](../zu/README.md) | `zu` | ~28 مىليون | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 40 | خەلقئارالىق | [ئېسپرانتوچە (Esperanto)](../eo/README.md) | `eo` | ~2 مىليون | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 41 | دانىيە, گىرېنلاندىيە | [دانىشچە (Dansk)](../da/README.md) | `da` | ~6 مىليون | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 42 | رومىنىيە, مولدوۋا | [رومىنچە (Română)](../ro/README.md) | `ro` | ~24 مىليون | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 43 | رىۋاندا, ئۇگاندا, كونگو - كىنشاسا | [كېنىيەرىۋانداچە (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 مىليون | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 44 | رۇسىيە | [باشقىرتچە (Башҡортса)](../ba/README.md) | `ba` | ~1.2 مىليون | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 45 | رۇسىيە | [چېچىنچە (Нохчийн)](../ce/README.md) | `ce` | ~1.5 مىليون | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 46 | رۇسىيە, بېلارۇسىيە, قازاقىستان | [رۇسچە (Русский)](../ru/README.md) | `ru` | ~255 مىليون | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 47 | رۇسىيە, بېلارۇسىيە, ئۇكرائىنا, سېربىيە | [قەدىمكى سلاۋيانچە (Словѣ́ньскъ)](../cu/README.md) | `cu` | دىنىي | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 48 | رۇسىيە | [تاتارچە (Татарча)](../tt/README.md) | `tt` | ~5 مىليون | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 49 | رۇسىيە | [چۇۋاشچە (Чӑвашла)](../cv/README.md) | `cv` | ~1 مىليون | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 50 | زىمبابۋې, موزامبىك | [شوناچە (chiShona)](../sn/README.md) | `sn` | ~14 مىليون | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 51 | سومالى, ئېفىيوپىيە, جىبۇتى | [سومالىچە (Soomaali)](../so/README.md) | `so` | ~22 مىليون | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 52 | سىرىلانكا | [سىنگالچە (සිංහල)](../si/README.md) | `si` | ~17 مىليون | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 53 | سىلوۋاكىيە | [سىلوۋاكچە (Slovenčina)](../sk/README.md) | `sk` | ~5.4 مىليون | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 54 | سىلوۋېنىيە | [سىلوۋېنچە (Slovenščina)](../sl/README.md) | `sl` | ~2.5 مىليون | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 55 | سۇرىيە, ئىراق, لىۋان | [سۇرىيەچە (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | دىنىي | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 56 | سېربىيە, قارا تاغ, بوسىنىيە ۋە گېرتسېگوۋىنا | [سېربچە (Српски)](../sr/README.md) | `sr` | ~9 مىليون | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 57 | شىمالىي ماكېدونىيە | [ماكېدونچە (Македонски)](../mk/README.md) | `mk` | ~2 مىليون | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 58 | شىۋېتسىيە, فىنلاندىيە | [شىۋېدچە (Svenska)](../sv/README.md) | `sv` | ~10.5 مىليون | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 59 | فىرانسىيە, بېلگىيە, شىۋېتسارىيە, كانادا | [فىرانسۇزچە (Français)](../fr/README.md) | `fr` | ~310 مىليون | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 60 | فىلىپپىن | [سېبۇچە (Cebuano)](../ceb/README.md) | `ceb` | ~25 مىليون | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 61 | فىلىپپىن | [فىلىپپىنچە (Tagalog)](../tl/README.md) | `tl` | ~83 مىليون | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 62 | فىنلاندىيە | [فىنچە (Suomi)](../fi/README.md) | `fi` | ~5.5 مىليون | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 63 | قازاقىستان | [قازاقچە (Қазақша)](../kk/README.md) | `kk` | ~16 مىليون | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 64 | قىرغىزىستان | [قىرغىزچە (Кыргызча)](../ky/README.md) | `ky` | ~5 مىليون | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 65 | كامبودژا | [كىمېرچە (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 مىليون | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 66 | كورېيە, چاۋشيەن | [كورېيەچە (한국어)](../ko/README.md) | `ko` | ~82 مىليون | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 67 | كونگو - كىنشاسا, كونگو - بىراززاۋىل | [لىنگالاچە (Lingála)](../ln/README.md) | `ln` | ~40 مىليون | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 68 | كىرودىيە, بوسىنىيە ۋە گېرتسېگوۋىنا | [كىرودىچە (Hrvatski)](../hr/README.md) | `hr` | ~5.5 مىليون | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 69 | لائوس | [لائوسچە (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 مىليون | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 70 | لاتۋىيە | [لاتچە (Latviešu)](../lv/README.md) | `lv` | ~1.8 مىليون | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 71 | لىتۋانىيە | [لىتۋانىچە (Lietuvių)](../lt/README.md) | `lt` | ~3 مىليون | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 72 | ماداغاسقار | [مالاگاسچە (Malagasy)](../mg/README.md) | `mg` | ~25 مىليون | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 73 | مالايسىيا, بىرۇنېي, سىنگاپور | [مالايچە (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 مىليون | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 74 | مالتا | [مالتاچە (Malti)](../mt/README.md) | `mt` | ~0.5 مىليون | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 75 | موڭغۇلىيە, جۇڭگو | [موڭغۇلچە (Монгол)](../mn/README.md) | `mn` | ~6 مىليون | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 76 | مىسىر, سەئۇدىي ئەرەبىستان, ئىراق, ماراكەش | [ئەرەبچە (العربية)](../ara/README.md) | `ara` | ~380 مىليون | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 77 | نورۋېگىيە | [نورۋېگچە (Norsk)](../no/README.md) | `no` | ~5.5 مىليون | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 78 | نىگېرىيە, نىگېر, گانا | [خائۇساچە (Hausa)](../ha/README.md) | `ha` | ~75 مىليون | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 79 | نىگېرىيە | [ئىگبوچە (Igbo)](../ig/README.md) | `ig` | ~30 مىليون | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 80 | نىگېرىيە, بېنىن, توگو | [يورۇباچە (Yorùbá)](../yo/README.md) | `yo` | ~45 مىليون | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 81 | نېپال, ھىندىستان, بۇتان | [نېپالچە (नेपाली)](../ne/README.md) | `ne` | ~25 مىليون | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 82 | ياپونىيە | [ياپونچە (日本語)](../jap/README.md) | `jap` | ~125 مىليون | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 83 | يېڭى زېلاندىيە | [ماۋرىچە (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 مىليون | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 84 | پاراگۋاي, ئارگېنتىنا | [گۇئارانىچە (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 مىليون | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 85 | پاكىستان, ھىندىستان | [ئوردۇچە (اردو)](../ur/README.md) | `ur` | ~230 مىليون | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 86 | پاكىستان, ھىندىستان | [سىندىچە (سنڌي)](../sd/README.md) | `sd` | ~35 مىليون | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 87 | پاكىستان, ھىندىستان | [پەنجابچە (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 مىليون | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 88 | پولشا | [پولەكچە (Polski)](../pl/README.md) | `pl` | ~40 مىليون | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 89 | پېرۇ, بولىۋىيە, ئېكۋاتور | [كېچىۋاچە (Runasimi)](../qu/README.md) | `qu` | ~8 مىليون | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 90 | چېخ جۇمھۇرىيىتى | [چېخچە (Čeština)](../cs/README.md) | `cs` | ~10.7 مىليون | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 91 | گوللاندىيە, بېلگىيە, سۇرىنام | [گوللاندچە (Nederlands)](../du/README.md) | `du` | ~25 مىليون | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 92 | گىرۇزىيە | [گىرۇزچە (ქართული)](../ka/README.md) | `ka` | ~4 مىليون | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 93 | گىرېتسىيە, سىپرۇس | [گىرېكچە (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 مىليون | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 94 | گېرمانىيە, ئاۋىستىرىيە, شىۋېتسارىيە | [گېرمانچە (Deutsch)](../de/README.md) | `de` | ~130 مىليون | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 95 | ھايتى | [ھايتىچە (Kreyòl)](../ht/README.md) | `ht` | ~12 مىليون | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 96 | ھىندونېزىيە | [ھىندونېزچە (Bahasa Indonesia)](../id/README.md) | `id` | ~200 مىليون | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 97 | ھىندونېزىيە | [ياۋاچە (Basa Jawa)](../jv/README.md) | `jv` | ~80 مىليون | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 98 | ھىندونېزىيە | [سۇنداچە (Basa Sunda)](../su/README.md) | `su` | ~42 مىليون | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 99 | ۋاتىكان | [لاتىنچە (Latina)](../la/README.md) | `la` | دىنىي | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 100 | ۋىيېتنام | [ۋىيېتنامچە (Tiếng Việt)](../vi/README.md) | `vi` | ~86 مىليون | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 101 | ۋېنگىرىيە | [ۋېنگىرچە (Magyar)](../hu/README.md) | `hu` | ~13 مىليون | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 102 | ھىندىستان | [ماراتىچە (मराठी)](../mr/README.md) | `mr` | ~95 مىليون | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | ھىندىستان | [ھىندىچە (हिन्दी)](../hin/README.md) | `hin` | ~610 مىليون | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | ھىندىستان | [ئاسامچە (অসমীয়া)](../as/README.md) | `as` | ~15 مىليون | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | ھىندىستان | [گۇجاراتچە (ગુજરાતી)](../gu/README.md) | `gu` | ~60 مىليون | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | ھىندىستان | [ئودىياچە (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 مىليون | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | ھىندىستان, سىرىلانكا, سىنگاپور | [تامىلچە (தமிழ்)](../tam/README.md) | `tam` | ~85 مىليون | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | ھىندىستان | [تېلۇگۇچە (తెలుగు)](../te/README.md) | `te` | ~95 مىليون | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | ھىندىستان | [كانناداچە (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 مىليون | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | ھىندىستان | [مالايالامچە (മലയാളം)](../ml/README.md) | `ml` | ~38 مىليون | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
