# بائبل مقدس — اردو (`ur`)

- **زبان کا کوڈ**: `ur`
- **XML فائل**: [`urbible.xml`](./urbible.xml) (7.19 MB)
- **ممالک**: پاکستان, بھارت
- **بولنے والے**: ~230 ملین
- **ترجمہ**: Urdu Revised Version (OV)
- **مواد**: **66 کتابیں**, **1189 ابواب**, **30 679 آیات**

## XML فارمیٹ (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="ur">بائبل مقدس — Urdu Revised Version (OV)</version>
	</descripion>
	<chapterviews>
		<chapter name="باب"/>
		<psalom name="زبور"/>
	</chapterviews>
	<booknames>
		<book name="پیدائش" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">خُدا نے ابتدا میں زمین و آسمان کو پَیدا کیا۔</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("urbible.xml")  # XML فائل لوڈ کریں
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # کتاب 1، باب 1، آیت 1 دکھائیں
```

## عالمی نقشہ (110 زبانیں)

![عالمی نقشہ (110 زبانیں)](../world_coverage_110.svg)

## منصوبے کی تمام 110 زبانیں (ممالک کے لحاظ سے)

| # | ملک | زبان | زبان کا کوڈ | بولنے والے | ابواب / آیات | XML | ترجمہ |
|---:|---|---|---|---:|---:|---|---|
| 1 | آئرلینڈ | [آئرش (Gaeilge)](../ga/README.md) | `ga` | ~1.8 ملین | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 2 | آئس لینڈ | [آئس لینڈک (Íslenska)](../is/README.md) | `is` | ~0.38 ملین | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 3 | آذربائیجان | [آذربائیجانی (Azərbaycan)](../az/README.md) | `az` | ~35 ملین | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 4 | آرمینیا | [آرمینیائی (Հայերեն)](../hy/README.md) | `hy` | ~6 ملین | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 5 | اریٹیریا, ایتھوپیا | [ٹگرینیا (ትግርኛ)](../ti/README.md) | `ti` | ~9 ملین | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 6 | ازبکستان, افغانستان | [ازبیک (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 ملین | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 7 | اسرائیل | [عبرانی (עברית)](../heb/README.md) | `heb` | ~9.5 ملین | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 8 | اسٹونیا | [اسٹونین (Eesti)](../et/README.md) | `et` | ~1.1 ملین | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 9 | افغانستان, پاکستان | [پشتو (پښتو)](../ps/README.md) | `ps` | ~55 ملین | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 10 | البانیہ, کوسووو | [البانی (Shqip)](../sq/README.md) | `sq` | ~7.5 ملین | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 11 | انڈونیشیا | [انڈونیثیائی (Bahasa Indonesia)](../id/README.md) | `id` | ~200 ملین | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 12 | انڈونیشیا | [جاوی (Basa Jawa)](../jv/README.md) | `jv` | ~80 ملین | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 13 | انڈونیشیا | [سنڈانیز (Basa Sunda)](../su/README.md) | `su` | ~42 ملین | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 14 | اٹلی, سوئٹزر لینڈ | [اطالوی (Italiano)](../it/README.md) | `it` | ~68 ملین | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 15 | ایتھوپیا, کینیا | [اورومو (Afaan Oromoo)](../om/README.md) | `om` | ~40 ملین | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 16 | ایتھوپیا | [امہاری (አማርኛ)](../am/README.md) | `am` | ~57 ملین | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 17 | ایران, افغانستان | [فارسی](../fa/README.md) | `fa` | ~110 ملین | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 18 | برازیل, پرتگال, انگولا, موزمبیق | [پُرتگالی (Português)](../pt/README.md) | `pt` | ~265 ملین | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 19 | بلغاریہ | [بلغاری (Български)](../bg/README.md) | `bg` | ~8 ملین | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 20 | بنگلہ دیش, بھارت | [بنگلہ (বাংলা)](../bn/README.md) | `bn` | ~270 ملین | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 21 | بوسنیا اور ہرزیگووینا | [بوسنیائی (Bosanski)](../bs/README.md) | `bs` | ~2.5 ملین | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 22 | بیلاروس | [بیلاروسی (Беларуская)](../be/README.md) | `be` | ~6 ملین | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 23 | بین الاقوامی | [ایسپرانٹو (Esperanto)](../eo/README.md) | `eo` | ~2 ملین | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 24 | تاجکستان | [تاجک (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 ملین | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 25 | ترکمانستان | [ترکمان (Türkmençe)](../tk/README.md) | `tk` | ~7 ملین | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 26 | ترکی, عراق, ایران, شام | [کردش (Kurdî)](../ku/README.md) | `ku` | ~30 ملین | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 27 | ترکی, قبرص | [ترکی (Türkçe)](../tr/README.md) | `tr` | ~88 ملین | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 28 | تنزانیہ, کینیا, یوگنڈا, کانگو - کنشاسا | [سواحلی (Kiswahili)](../sw/README.md) | `sw` | ~100 ملین | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 29 | تھائی لینڈ | [تھائی (ไทย)](../th/README.md) | `th` | ~61 ملین | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 30 | جارجیا | [جارجیائی (ქართული)](../ka/README.md) | `ka` | ~4 ملین | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 31 | جاپان | [جاپانی (日本語)](../jap/README.md) | `jap` | ~125 ملین | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 32 | جرمنی, آسٹریا, سوئٹزر لینڈ | [جرمن (Deutsch)](../de/README.md) | `de` | ~130 ملین | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 33 | جنوبی افریقہ, نامیبیا | [افریقی (Afrikaans)](../af/README.md) | `af` | ~17 ملین | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 34 | جنوبی افریقہ | [ژوسا (isiXhosa)](../xh/README.md) | `xh` | ~20 ملین | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 35 | جنوبی افریقہ | [زولو (isiZulu)](../zu/README.md) | `zu` | ~28 ملین | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 36 | جنوبی کوریا, شمالی کوریا | [کوریائی (한국어)](../ko/README.md) | `ko` | ~82 ملین | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 37 | روانڈا, یوگنڈا, کانگو - کنشاسا | [کینیاروانڈا (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 ملین | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 38 | روس | [باشکیر (Башҡортса)](../ba/README.md) | `ba` | ~1.2 ملین | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 39 | روس | [چیچن (Нохчийн)](../ce/README.md) | `ce` | ~1.5 ملین | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 40 | روس, بیلاروس, قزاخستان | [روسی (Русский)](../ru/README.md) | `ru` | ~255 ملین | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 41 | روس, بیلاروس, یوکرین, سربیا | [چرچ سلاوک (Словѣ́ньскъ)](../cu/README.md) | `cu` | مذہبی | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 42 | روس | [تاتار (Татарча)](../tt/README.md) | `tt` | ~5 ملین | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 43 | روس | [چوواش (Чӑвашла)](../cv/README.md) | `cv` | ~1 ملین | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 44 | رومانیہ, مالدووا | [رومینین (Română)](../ro/README.md) | `ro` | ~24 ملین | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 45 | ریاست ہائے متحدہ امریکہ, سلطنت متحدہ, کینیڈا, آسٹریلیا | [انگریزی (English)](../en/README.md) | `en` | ~1 500 ملین | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 46 | زمبابوے, موزمبیق | [شونا (chiShona)](../sn/README.md) | `sn` | ~14 ملین | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 47 | سربیا, مونٹے نیگرو, بوسنیا اور ہرزیگووینا | [سربین (Српски)](../sr/README.md) | `sr` | ~9 ملین | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 48 | سری لنکا | [سنہالا (සිංහල)](../si/README.md) | `si` | ~17 ملین | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 49 | سلطنت متحدہ | [ویلش (Cymraeg)](../cy/README.md) | `cy` | ~0.9 ملین | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 50 | سلطنت متحدہ | [سکاٹش گیلک (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 ملین | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 51 | سلوواکیہ | [سلوواک (Slovenčina)](../sk/README.md) | `sk` | ~5.4 ملین | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 52 | سلووینیا | [سلووینیائی (Slovenščina)](../sl/README.md) | `sl` | ~2.5 ملین | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 53 | سویڈن, فن لینڈ | [سویڈش (Svenska)](../sv/README.md) | `sv` | ~10.5 ملین | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 54 | شام, عراق, لبنان | [سریانی (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | مذہبی | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 55 | شمالی مقدونیہ | [مقدونیائی (Македонски)](../mk/README.md) | `mk` | ~2 ملین | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 56 | صومالیہ, ایتھوپیا, جبوتی | [صومالی (Soomaali)](../so/README.md) | `so` | ~22 ملین | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 57 | فرانس, بیلجیم, سوئٹزر لینڈ, کینیڈا | [فرانسیسی (Français)](../fr/README.md) | `fr` | ~310 ملین | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 58 | فلپائن | [سیبوآنو (Cebuano)](../ceb/README.md) | `ceb` | ~25 ملین | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 59 | فلپائن | [فلیپینو (Tagalog)](../tl/README.md) | `tl` | ~83 ملین | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 60 | فن لینڈ | [فینیش (Suomi)](../fi/README.md) | `fi` | ~5.5 ملین | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 61 | قزاخستان | [قزاخ (Қазақша)](../kk/README.md) | `kk` | ~16 ملین | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 62 | لاؤس | [لاؤ (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 ملین | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 63 | لٹویا | [لیٹوین (Latviešu)](../lv/README.md) | `lv` | ~1.8 ملین | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 64 | لیتھونیا | [لیتھوینین (Lietuvių)](../lt/README.md) | `lt` | ~3 ملین | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 65 | مالٹا | [مالٹی (Malti)](../mt/README.md) | `mt` | ~0.5 ملین | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 66 | مصر, سعودی عرب, عراق, مراکش | [عربی (العربية)](../ara/README.md) | `ara` | ~380 ملین | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 67 | ملائشیا, برونائی, سنگاپور | [مالے (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 ملین | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 68 | منگولیا, چین | [منگولین (Монгол)](../mn/README.md) | `mn` | ~6 ملین | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 69 | مڈغاسکر | [ملاگاسی (Malagasy)](../mg/README.md) | `mg` | ~25 ملین | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 70 | میانمار (برما) | [برمی (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 ملین | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 71 | نائجیریا, نائجر, گھانا | [ہؤسا (Hausa)](../ha/README.md) | `ha` | ~75 ملین | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 72 | نائجیریا | [اِگبو (Igbo)](../ig/README.md) | `ig` | ~30 ملین | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 73 | نائجیریا, بینن, ٹوگو | [یوروبا (Yorùbá)](../yo/README.md) | `yo` | ~45 ملین | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 74 | ناروے | [نارویجین (Norsk)](../no/README.md) | `no` | ~5.5 ملین | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 75 | نیدر لینڈز, بیلجیم, سورینام | [ڈچ (Nederlands)](../du/README.md) | `du` | ~25 ملین | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 76 | نیوزی لینڈ | [ماؤری (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 ملین | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 77 | نیپال, بھارت, بھوٹان | [نیپالی (नेपाली)](../ne/README.md) | `ne` | ~25 ملین | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 78 | ویتنام | [ویتنامی (Tiếng Việt)](../vi/README.md) | `vi` | ~86 ملین | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 79 | ویٹیکن سٹی | [لاطینی (Latina)](../la/README.md) | `la` | مذہبی | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 80 | پاکستان, بھارت | **▶ اردو** | `ur` | ~230 ملین | 1189 / 30 679 | [`urbible.xml`](./urbible.xml) | Urdu Revised Version (OV) |
| 81 | پاکستان, بھارت | [سندھی (سنڌي)](../sd/README.md) | `sd` | ~35 ملین | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 82 | پاکستان, بھارت | [پنجابی (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 ملین | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 83 | پولینڈ | [پولش (Polski)](../pl/README.md) | `pl` | ~40 ملین | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 84 | پیراگوئے, ارجنٹینا | [گُارانی (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 ملین | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 85 | پیرو, بولیویا, ایکواڈور | [کویچوآ (Runasimi)](../qu/README.md) | `qu` | ~8 ملین | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 86 | چین, قزاخستان | [یوئگہر (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 ملین | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 87 | چین, تائیوان, سنگاپور | [چینی (中文)](../zh/README.md) | `zh` | ~1 140 ملین | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 88 | چیکیا | [چیک (Čeština)](../cs/README.md) | `cs` | ~10.7 ملین | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 89 | ڈنمارک, گرین لینڈ | [ڈینش (Dansk)](../da/README.md) | `da` | ~6 ملین | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 90 | کانگو - کنشاسا, کانگو - برازاویلے | [لِنگَلا (Lingála)](../ln/README.md) | `ln` | ~40 ملین | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 91 | کرغزستان | [کرغیزی (Кыргызча)](../ky/README.md) | `ky` | ~5 ملین | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 92 | کروشیا, بوسنیا اور ہرزیگووینا | [کراتی (Hrvatski)](../hr/README.md) | `hr` | ~5.5 ملین | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 93 | کمبوڈیا | [خمیر (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 ملین | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 94 | ہسپانیہ, انڈورا | [کیٹالان (Català)](../ca/README.md) | `ca` | ~10 ملین | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 95 | ہسپانیہ, میکسیکو, ارجنٹینا, کولمبیا | [ہسپانوی (Español)](../es/README.md) | `es` | ~560 ملین | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 96 | ہسپانیہ, فرانس | [باسکی (Euskara)](../eu/README.md) | `eu` | ~0.8 ملین | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 97 | ہسپانیہ | [گالیشیائی (Galego)](../gl/README.md) | `gl` | ~2.4 ملین | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 98 | ہنگری | [ہنگیرین (Magyar)](../hu/README.md) | `hu` | ~13 ملین | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 99 | ہیٹی | [ہیتی (Kreyòl)](../ht/README.md) | `ht` | ~12 ملین | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 100 | یونان, قبرص | [یونانی (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 ملین | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 101 | یوکرین | [یوکرینیائی (Українська)](../uk/README.md) | `uk` | ~35 ملین | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 102 | بھارت | [مراٹهی (मराठी)](../mr/README.md) | `mr` | ~95 ملین | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | بھارت | [ہندی (हिन्दी)](../hin/README.md) | `hin` | ~610 ملین | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | بھارت | [آسامی (অসমীয়া)](../as/README.md) | `as` | ~15 ملین | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | بھارت | [گجراتی (ગુજરાતી)](../gu/README.md) | `gu` | ~60 ملین | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | بھارت | [اڑیہ (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 ملین | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | بھارت, سری لنکا, سنگاپور | [تمل (தமிழ்)](../tam/README.md) | `tam` | ~85 ملین | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | بھارت | [تیلگو (తెలుగు)](../te/README.md) | `te` | ~95 ملین | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | بھارت | [کنّاڈا (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 ملین | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | بھارت | [مالایالم (മലയാളം)](../ml/README.md) | `ml` | ~38 ملین | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
