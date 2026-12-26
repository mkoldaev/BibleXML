# مقدس ڪتاب — سنڌي (`sd`)

- **ٻولي جو ڪوڊ**: `sd`
- **XML فائل**: [`sdbible.xml`](./sdbible.xml) (7.21 MB)
- **ملڪ**: پاڪستان, ڀارت
- **ڳالهائيندڙ**: ~35 ملين
- **ترجمو**: Sindhi Bible
- **مواد**: **66 ڪتاب**, **1189 باب**, **31 103 آيتون**

## XML فارميٽ (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="sd">مقدس ڪتاب — Sindhi Bible</version>
	</descripion>
	<chapterviews>
		<chapter name="باب"/>
		<psalom name="زبور"/>
	</chapterviews>
	<booknames>
		<book name="پيدائش" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">خدا شروعات ۾ آسمان ۽ زمين کي پيدا ڪيو.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("sdbible.xml")  # XML فائل لوڊ ڪريو
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # ڪتاب 1، باب 1، آيت 1 ڏيکاريو
```

## دنيا جو نقشو (110 ٻوليون)

![دنيا جو نقشو (110 ٻوليون)](../world_coverage_110.svg)

## پروجيڪٽ جون سڀ 110 ٻوليون (ملڪن موجب)

| # | ملڪ | ٻولي | ٻولي جو ڪوڊ | ڳالهائيندڙ | باب / آيتون | XML | ترجمو |
|---:|---|---|---|---:|---:|---|---|
| 1 | آئرلينڊ | [آئرش (Gaeilge)](../ga/README.md) | `ga` | ~1.8 ملين | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 2 | آئس لينڊ | [آئيس لينڊڪ (Íslenska)](../is/README.md) | `is` | ~0.38 ملين | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 3 | آذربائيجان | [آزربائيجاني (Azərbaycan)](../az/README.md) | `az` | ~35 ملين | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 4 | آمريڪا جون گڏيل رياستون, برطانيہ, ڪينيڊا, آسٽريليا | [انگريزي (English)](../en/README.md) | `en` | ~1 500 ملين | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 5 | اتر مقدونيا | [ميسي ڊونيائي (Македонски)](../mk/README.md) | `mk` | ~2 ملين | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 6 | ارمینیا | [ارماني (Հայերեն)](../hy/README.md) | `hy` | ~6 ملين | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 7 | ازبڪستان, افغانستان | [ازبڪ (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 ملين | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 8 | اسرائيل | [عبراني (עברית)](../heb/README.md) | `heb` | ~9.5 ملين | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 9 | اسپين, اندورا | [ڪيٽالان (Català)](../ca/README.md) | `ca` | ~10 ملين | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 10 | اسپين, ميڪسيڪو, ارجنٽينا, ڪولمبيا | [هسپانوي (Español)](../es/README.md) | `es` | ~560 ملين | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 11 | اسپين, فرانس | [باسق (Euskara)](../eu/README.md) | `eu` | ~0.8 ملين | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 12 | اسپين | [گليشئين (Galego)](../gl/README.md) | `gl` | ~2.4 ملين | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 13 | افغانستان, پاڪستان | [پشتو (پښتو)](../ps/README.md) | `ps` | ~55 ملين | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 14 | البانيا, ڪوسووو | [الباني (Shqip)](../sq/README.md) | `sq` | ~7.5 ملين | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 15 | انڊونيشيا | [انڊونيشي (Bahasa Indonesia)](../id/README.md) | `id` | ~200 ملين | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 16 | انڊونيشيا | [جاونيز (Basa Jawa)](../jv/README.md) | `jv` | ~80 ملين | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 17 | انڊونيشيا | [سوڊاني (Basa Sunda)](../su/README.md) | `su` | ~42 ملين | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 18 | ايران, افغانستان | [فارسي (فارسی)](../fa/README.md) | `fa` | ~110 ملين | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 19 | ايريٽيريا, ايٿوپيا | [تگرينيائي (ትግርኛ)](../ti/README.md) | `ti` | ~9 ملين | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 20 | ايسٽونيا | [ايستونائي (Eesti)](../et/README.md) | `et` | ~1.1 ملين | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 21 | ايٿوپيا, ڪينيا | [اورومو (Afaan Oromoo)](../om/README.md) | `om` | ~40 ملين | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 22 | ايٿوپيا | [امهاري (አማርኛ)](../am/README.md) | `am` | ~57 ملين | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 23 | اٽلي, سوئزرلينڊ | [اطالوي (Italiano)](../it/README.md) | `it` | ~68 ملين | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 24 | برازيل, پرتگال, انگولا, موزمبیق | [پورٽگليز (Português)](../pt/README.md) | `pt` | ~265 ملين | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 25 | برطانيہ | [ويلش (Cymraeg)](../cy/README.md) | `cy` | ~0.9 ملين | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 26 | برطانيہ | [اسڪاٽش گيلڪ (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 ملين | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 27 | بلغاريا | [بلغاريائي (Български)](../bg/README.md) | `bg` | ~8 ملين | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 28 | بنگلاديش, ڀارت | [بنگلا (বাংলা)](../bn/README.md) | `bn` | ~270 ملين | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 29 | بوسنيا ۽ ھرزيگوينا | [بوسنيائي (Bosanski)](../bs/README.md) | `bs` | ~2.5 ملين | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 30 | بين الاقوامي | [ايسپرانٽو (Esperanto)](../eo/README.md) | `eo` | ~2 ملين | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 31 | بیلارس | [بيلاروسي (Беларуская)](../be/README.md) | `be` | ~6 ملين | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 32 | تاجڪستان | [تاجڪ (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 ملين | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 33 | ترڪمانستان | [ترڪمين (Türkmençe)](../tk/README.md) | `tk` | ~7 ملين | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 34 | ترڪي, عراق, ايران, شام | [ڪردي (Kurdî)](../ku/README.md) | `ku` | ~30 ملين | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 35 | ترڪي, سائپرس | [ترڪش (Türkçe)](../tr/README.md) | `tr` | ~88 ملين | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 36 | تنزانيا, ڪينيا, يوگنڊا, ڪانگو -ڪنشاسا | [سواحيلي (Kiswahili)](../sw/README.md) | `sw` | ~100 ملين | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 37 | جارجيا | [جارجيائي (ქართული)](../ka/README.md) | `ka` | ~4 ملين | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 38 | جاپان | [جاپاني (日本語)](../jap/README.md) | `jap` | ~125 ملين | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 39 | جرمني, آسٽريا, سوئزرلينڊ | [جرمن (Deutsch)](../de/README.md) | `de` | ~130 ملين | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 40 | روانڊا, يوگنڊا, ڪانگو -ڪنشاسا | [ڪنيار وانڊا (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 ملين | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 41 | روس | [ڪينيڊا (Башҡортса)](../ba/README.md) | `ba` | ~1.2 ملين | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 42 | روس | [چیچن (Нохчийн)](../ce/README.md) | `ce` | ~1.5 ملين | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 43 | روس, بیلارس, قازقستان | [روسي (Русский)](../ru/README.md) | `ru` | ~255 ملين | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 44 | روس, بیلارس, يوڪرين, سربيا | [چرچ سلاوی (Словѣ́ньскъ)](../cu/README.md) | `cu` | مذهبي | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 45 | روس | [تاتار (Татарча)](../tt/README.md) | `tt` | ~5 ملين | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 46 | روس | [چو واش (Чӑвашла)](../cv/README.md) | `cv` | ~1 ملين | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 47 | رومانيا, مالدووا | [روماني (Română)](../ro/README.md) | `ro` | ~24 ملين | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 48 | زمبابوي, موزمبیق | [شونا (chiShona)](../sn/README.md) | `sn` | ~14 ملين | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 49 | سربيا, مونٽي نيگرو, بوسنيا ۽ ھرزيگوينا | [سربيائي (Српски)](../sr/README.md) | `sr` | ~9 ملين | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 50 | سري لنڪا | [سنهالا (සිංහල)](../si/README.md) | `si` | ~17 ملين | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 51 | سلوواڪيا | [سلواڪي (Slovenčina)](../sk/README.md) | `sk` | ~5.4 ملين | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 52 | سلوینیا | [سلوويني (Slovenščina)](../sl/README.md) | `sl` | ~2.5 ملين | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 53 | سوئيڊن, فن لينڊ | [سويڊش (Svenska)](../sv/README.md) | `sv` | ~10.5 ملين | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 54 | سوماليا, ايٿوپيا, ڊجبيوتي | [سومالي (Soomaali)](../so/README.md) | `so` | ~22 ملين | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 55 | شام, عراق, لبنان | [شامي (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | مذهبي | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 56 | فرانس, بيلجيم, سوئزرلينڊ, ڪينيڊا | [فرانسيسي (Français)](../fr/README.md) | `fr` | ~310 ملين | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 57 | فلپائن | [سبوانو (Cebuano)](../ceb/README.md) | `ceb` | ~25 ملين | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 58 | فلپائن | [فلپائني (Tagalog)](../tl/README.md) | `tl` | ~83 ملين | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 59 | فن لينڊ | [فنش (Suomi)](../fi/README.md) | `fi` | ~5.5 ملين | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 60 | قازقستان | [قازق (Қазақша)](../kk/README.md) | `kk` | ~16 ملين | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 61 | لائوس | [لائو (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 ملين | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 62 | لاتويا | [لاتوين (Latviešu)](../lv/README.md) | `lv` | ~1.8 ملين | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 63 | لٿونيا | [ليٿونيائي (Lietuvių)](../lt/README.md) | `lt` | ~3 ملين | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 64 | مالٽا | [مالٽي (Malti)](../mt/README.md) | `mt` | ~0.5 ملين | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 65 | مدگاسڪر | [ملاگاسي (Malagasy)](../mg/README.md) | `mg` | ~25 ملين | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 66 | مصر, سعودي عرب, عراق, مراڪش | [عربي (العربية)](../ara/README.md) | `ara` | ~380 ملين | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 67 | ملائيشيا, برونائي, سنگاپور | [ملي (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 ملين | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 68 | منگوليا, چين | [منگولي (Монгол)](../mn/README.md) | `mn` | ~6 ملين | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 69 | ميانمار (برما) | [برمي (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 ملين | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 70 | نائيجيريا, نائيجر, گهانا | [هوسا (Hausa)](../ha/README.md) | `ha` | ~75 ملين | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 71 | نائيجيريا | [اگبو (Igbo)](../ig/README.md) | `ig` | ~30 ملين | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 72 | نائيجيريا, بينن, ٽوگو | [يوروبا (Yorùbá)](../yo/README.md) | `yo` | ~45 ملين | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 73 | ناروي | [Norsk](../no/README.md) | `no` | ~5.5 ملين | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 74 | نيدرلينڊ, بيلجيم, سورينام | [ڊچ (Nederlands)](../du/README.md) | `du` | ~25 ملين | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 75 | نيو زيلينڊ | [مائوري (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 ملين | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 76 | نيپال, ڀارت, ڀوٽان | [نيپالي (नेपाली)](../ne/README.md) | `ne` | ~25 ملين | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 77 | هنگري | [هنگري (Magyar)](../hu/README.md) | `hu` | ~13 ملين | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 78 | هيٽي | [هيٽي ڪرولي (Kreyòl)](../ht/README.md) | `ht` | ~12 ملين | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 79 | ويتنام | [ويتنامي (Tiếng Việt)](../vi/README.md) | `vi` | ~86 ملين | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 80 | ويٽڪين سٽي | [لاطيني (Latina)](../la/README.md) | `la` | مذهبي | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 81 | يونان, سائپرس | [يوناني (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 ملين | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 82 | يوڪرين | [يوڪراني (Українська)](../uk/README.md) | `uk` | ~35 ملين | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 83 | پاڪستان, ڀارت | [اردو](../ur/README.md) | `ur` | ~230 ملين | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 84 | پاڪستان, ڀارت | **▶ سنڌي** | `sd` | ~35 ملين | 1189 / 31 103 | [`sdbible.xml`](./sdbible.xml) | Sindhi Bible |
| 85 | پاڪستان, ڀارت | [پنجابي (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 ملين | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 86 | پولينڊ | [پولش (Polski)](../pl/README.md) | `pl` | ~40 ملين | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 87 | پيراگوءِ, ارجنٽينا | [گواراني (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 ملين | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 88 | پيرو, بوليويا, ايڪواڊور | [ڪيچوا (Runasimi)](../qu/README.md) | `qu` | ~8 ملين | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 89 | ٿائيليند | [ٿائي (ไทย)](../th/README.md) | `th` | ~61 ملين | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 90 | چين, قازقستان | [يوغور (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 ملين | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 91 | چين, تائیوان, سنگاپور | [چيني (中文)](../zh/README.md) | `zh` | ~1 140 ملين | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 92 | چيڪيا | [چيڪ (Čeština)](../cs/README.md) | `cs` | ~10.7 ملين | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 93 | ڊينمارڪ, گرين لينڊ | [ڊينش (Dansk)](../da/README.md) | `da` | ~6 ملين | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 94 | ڏکڻ آفريقا, نيميبيا | [آفريڪي (Afrikaans)](../af/README.md) | `af` | ~17 ملين | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 95 | ڏکڻ آفريقا | [زھوسا (isiXhosa)](../xh/README.md) | `xh` | ~20 ملين | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 96 | ڏکڻ آفريقا | [زولو (isiZulu)](../zu/README.md) | `zu` | ~28 ملين | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 97 | ڏکڻ ڪوريا, اتر ڪوريا | [ڪوريائي (한국어)](../ko/README.md) | `ko` | ~82 ملين | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 98 | ڪانگو -ڪنشاسا, ڪانگو - برازاویل | [لنگالا (Lingála)](../ln/README.md) | `ln` | ~40 ملين | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 99 | ڪرغستان | [ڪرغيز (Кыргызча)](../ky/README.md) | `ky` | ~5 ملين | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 100 | ڪروئيشيا, بوسنيا ۽ ھرزيگوينا | [ڪروشيائي (Hrvatski)](../hr/README.md) | `hr` | ~5.5 ملين | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 101 | ڪمبوڊيا | [خمر (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 ملين | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 102 | ڀارت | [مراٺي (मराठी)](../mr/README.md) | `mr` | ~95 ملين | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | ڀارت | [هندي (हिन्दी)](../hin/README.md) | `hin` | ~610 ملين | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | ڀارت | [آسامي (অসমীয়া)](../as/README.md) | `as` | ~15 ملين | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | ڀارت | [گجراتي (ગુજરાતી)](../gu/README.md) | `gu` | ~60 ملين | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | ڀارت | [اوڊيا (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 ملين | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | ڀارت, سري لنڪا, سنگاپور | [تامل (தமிழ்)](../tam/README.md) | `tam` | ~85 ملين | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | ڀارت | [تلگو (తెలుగు)](../te/README.md) | `te` | ~95 ملين | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | ڀارت | [ڪناڊا (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 ملين | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | ڀارت | [مليالم (മലയാളം)](../ml/README.md) | `ml` | ~38 ملين | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
