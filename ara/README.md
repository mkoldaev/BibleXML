# الكتاب المقدس — العربية (`ara`)

- **رمز اللغة**: `ara`
- **ملف XML**: [`arabible.xml`](./arabible.xml) (5.00 MB)
- **الدول**: مصر, المملكة العربية السعودية, العراق, المغرب
- **المتحدثون**: ~380 مليون
- **الترجمة**: Smith & Van Dyke
- **المحتوى**: **66 سفراً**, **1189 إصحاحاً**, **31 102 آية**

## تنسيق XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="ara">الكتاب المقدس — Smith &amp; Van Dyke</version>
	</descripion>
	<chapterviews>
		<chapter name="إصحاح"/>
		<psalom name="المزامير"/>
	</chapterviews>
	<booknames>
		<book name="التكوين" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">في البدء خلق الله السموات والارض</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("arabible.xml")  # تحميل ملف XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # طباعة السفر 1، الإصحاح 1، الآية 1
```

## خريطة التغطية العالمية (110 لغات)

![خريطة التغطية العالمية (110 لغات)](../world_coverage_110.svg)

## جميع لغات المشروع الـ 110 (مجمّعة حسب الدولة)

| # | الدولة | اللغة | رمز اللغة | المتحدثون | الإصحاحات / الآيات | XML | الترجمة |
|---:|---|---|---|---:|---:|---|---|
| 1 | آيسلندا | [الأيسلندية (Íslenska)](../is/README.md) | `is` | ~0.38 مليون | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 2 | أذربيجان | [الأذربيجانية (Azərbaycan)](../az/README.md) | `az` | ~35 مليون | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 3 | أرمينيا | [الأرمنية (Հայերեն)](../hy/README.md) | `hy` | ~6 مليون | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | أفغانستان, باكستان | [البشتو (پښتو)](../ps/README.md) | `ps` | ~55 مليون | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 5 | ألبانيا, كوسوفو | [الألبانية (Shqip)](../sq/README.md) | `sq` | ~7.5 مليون | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 6 | ألمانيا, النمسا, سويسرا | [الألمانية (Deutsch)](../de/README.md) | `de` | ~130 مليون | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 7 | أوزبكستان, أفغانستان | [الأوزبكية (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 مليون | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 8 | أوكرانيا | [الأوكرانية (Українська)](../uk/README.md) | `uk` | ~35 مليون | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 9 | أيرلندا | [الأيرلندية (Gaeilge)](../ga/README.md) | `ga` | ~1.8 مليون | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 10 | إثيوبيا, كينيا | [الأورومية (Afaan Oromoo)](../om/README.md) | `om` | ~40 مليون | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 11 | إثيوبيا | [الأمهرية (አማርኛ)](../am/README.md) | `am` | ~57 مليون | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 12 | إريتريا, إثيوبيا | [التغرينية (ትግርኛ)](../ti/README.md) | `ti` | ~9 مليون | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 13 | إسبانيا, أندورا | [الكتالانية (Català)](../ca/README.md) | `ca` | ~10 مليون | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 14 | إسبانيا, المكسيك, الأرجنتين, كولومبيا | [الإسبانية (Español)](../es/README.md) | `es` | ~560 مليون | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 15 | إسبانيا, فرنسا | [الباسكية (Euskara)](../eu/README.md) | `eu` | ~0.8 مليون | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 16 | إسبانيا | [الجاليكية (Galego)](../gl/README.md) | `gl` | ~2.4 مليون | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 17 | إستونيا | [الإستونية (Eesti)](../et/README.md) | `et` | ~1.1 مليون | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 18 | إسرائيل | [العبرية (עברית)](../heb/README.md) | `heb` | ~9.5 مليون | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 19 | إندونيسيا | [الإندونيسية (Bahasa Indonesia)](../id/README.md) | `id` | ~200 مليون | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 20 | إندونيسيا | [الجاوية (Basa Jawa)](../jv/README.md) | `jv` | ~80 مليون | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 21 | إندونيسيا | [السوندانية (Basa Sunda)](../su/README.md) | `su` | ~42 مليون | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 22 | إيران, أفغانستان | [الفارسية (فارسی)](../fa/README.md) | `fa` | ~110 مليون | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 23 | إيطاليا, سويسرا | [الإيطالية (Italiano)](../it/README.md) | `it` | ~68 مليون | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 24 | البرازيل, البرتغال, أنغولا, موزمبيق | [البرتغالية (Português)](../pt/README.md) | `pt` | ~265 مليون | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 25 | البوسنة والهرسك | [البوسنية (Bosanski)](../bs/README.md) | `bs` | ~2.5 مليون | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 26 | التشيك | [التشيكية (Čeština)](../cs/README.md) | `cs` | ~10.7 مليون | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 27 | الدانمرك, غرينلاند | [الدانمركية (Dansk)](../da/README.md) | `da` | ~6 مليون | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 28 | السويد, فنلندا | [السويدية (Svenska)](../sv/README.md) | `sv` | ~10.5 مليون | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 29 | الصومال, إثيوبيا, جيبوتي | [الصومالية (Soomaali)](../so/README.md) | `so` | ~22 مليون | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 30 | الصين, كازاخستان | [الأويغورية (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 مليون | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 31 | الصين, تايوان, سنغافورة | [الصينية (中文)](../zh/README.md) | `zh` | ~1 140 مليون | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 32 | الفاتيكان | [اللاتينية (Latina)](../la/README.md) | `la` | طقسية | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 33 | الفلبين | [السيبيوانية (Cebuano)](../ceb/README.md) | `ceb` | ~25 مليون | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 34 | الفلبين | [الفلبينية (Tagalog)](../tl/README.md) | `tl` | ~83 مليون | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 35 | الكونغو - كينشاسا, الكونغو - برازافيل | [اللينجالا (Lingála)](../ln/README.md) | `ln` | ~40 مليون | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 36 | المملكة المتحدة | [الويلزية (Cymraeg)](../cy/README.md) | `cy` | ~0.9 مليون | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 37 | المملكة المتحدة | [الغيلية الأسكتلندية (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 مليون | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 38 | النرويج | [النرويجية (Norsk)](../no/README.md) | `no` | ~5.5 مليون | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 39 | الولايات المتحدة, المملكة المتحدة, كندا, أستراليا | [الإنجليزية (English)](../en/README.md) | `en` | ~1 500 مليون | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 40 | اليابان | [اليابانية (日本語)](../jap/README.md) | `jap` | ~125 مليون | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 41 | اليونان, قبرص | [اليونانية (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 مليون | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 42 | باراغواي, الأرجنتين | [الغوارانية (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 مليون | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 43 | باكستان, الهند | [الأوردية (اردو)](../ur/README.md) | `ur` | ~230 مليون | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 44 | باكستان, الهند | [السندية (سنڌي)](../sd/README.md) | `sd` | ~35 مليون | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 45 | باكستان, الهند | [البنجابية (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 مليون | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 46 | بلغاريا | [البلغارية (Български)](../bg/README.md) | `bg` | ~8 مليون | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 47 | بنغلاديش, الهند | [البنغالية (বাংলা)](../bn/README.md) | `bn` | ~270 مليون | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 48 | بولندا | [البولندية (Polski)](../pl/README.md) | `pl` | ~40 مليون | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 49 | بيرو, بوليفيا, الإكوادور | [الكويتشوا (Runasimi)](../qu/README.md) | `qu` | ~8 مليون | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 50 | بيلاروس | [البيلاروسية (Беларуская)](../be/README.md) | `be` | ~6 مليون | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 51 | تايلاند | [التايلاندية (ไทย)](../th/README.md) | `th` | ~61 مليون | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 52 | تركمانستان | [التركمانية (Türkmençe)](../tk/README.md) | `tk` | ~7 مليون | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 53 | تركيا, العراق, إيران, سوريا | [الكردية (Kurdî)](../ku/README.md) | `ku` | ~30 مليون | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 54 | تركيا, قبرص | [التركية (Türkçe)](../tr/README.md) | `tr` | ~88 مليون | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 55 | تنزانيا, كينيا, أوغندا, الكونغو - كينشاسا | [السواحلية (Kiswahili)](../sw/README.md) | `sw` | ~100 مليون | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 56 | جنوب أفريقيا, ناميبيا | [الأفريقانية (Afrikaans)](../af/README.md) | `af` | ~17 مليون | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 57 | جنوب أفريقيا | [الخوسا (isiXhosa)](../xh/README.md) | `xh` | ~20 مليون | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 58 | جنوب أفريقيا | [الزولو (isiZulu)](../zu/README.md) | `zu` | ~28 مليون | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 59 | جورجيا | [الجورجية (ქართული)](../ka/README.md) | `ka` | ~4 مليون | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 60 | دولي | [الإسبرانتو (Esperanto)](../eo/README.md) | `eo` | ~2 مليون | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 61 | رواندا, أوغندا, الكونغو - كينشاسا | [الكينيارواندا (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 مليون | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 62 | روسيا | [الباشكيرية (Башҡортса)](../ba/README.md) | `ba` | ~1.2 مليون | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 63 | روسيا | [الشيشانية (Нохчийн)](../ce/README.md) | `ce` | ~1.5 مليون | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 64 | روسيا, بيلاروس, كازاخستان | [الروسية (Русский)](../ru/README.md) | `ru` | ~255 مليون | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 65 | روسيا, بيلاروس, أوكرانيا, صربيا | [سلافية كنسية (Словѣ́ньскъ)](../cu/README.md) | `cu` | طقسية | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 66 | روسيا | [التترية (Татарча)](../tt/README.md) | `tt` | ~5 مليون | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 67 | روسيا | [التشوفاشي (Чӑвашла)](../cv/README.md) | `cv` | ~1 مليون | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 68 | رومانيا, مولدوفا | [الرومانية (Română)](../ro/README.md) | `ro` | ~24 مليون | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 69 | زيمبابوي, موزمبيق | [الشونا (chiShona)](../sn/README.md) | `sn` | ~14 مليون | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 70 | سريلانكا | [السنهالية (සිංහල)](../si/README.md) | `si` | ~17 مليون | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 71 | سلوفاكيا | [السلوفاكية (Slovenčina)](../sk/README.md) | `sk` | ~5.4 مليون | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 72 | سلوفينيا | [السلوفانية (Slovenščina)](../sl/README.md) | `sl` | ~2.5 مليون | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 73 | سوريا, العراق, لبنان | [السريانية (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | طقسية | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 74 | صربيا, الجبل الأسود, البوسنة والهرسك | [الصربية (Српски)](../sr/README.md) | `sr` | ~9 مليون | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 75 | طاجيكستان | [الطاجيكية (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 مليون | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 76 | فرنسا, بلجيكا, سويسرا, كندا | [الفرنسية (Français)](../fr/README.md) | `fr` | ~310 مليون | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 77 | فنلندا | [الفنلندية (Suomi)](../fi/README.md) | `fi` | ~5.5 مليون | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 78 | فيتنام | [الفيتنامية (Tiếng Việt)](../vi/README.md) | `vi` | ~86 مليون | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 79 | قيرغيزستان | [القيرغيزية (Кыргызча)](../ky/README.md) | `ky` | ~5 مليون | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 80 | كازاخستان | [الكازاخستانية (Қазақша)](../kk/README.md) | `kk` | ~16 مليون | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 81 | كرواتيا, البوسنة والهرسك | [الكرواتية (Hrvatski)](../hr/README.md) | `hr` | ~5.5 مليون | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 82 | كمبوديا | [الخميرية (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 مليون | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 83 | كوريا الجنوبية, كوريا الشمالية | [الكورية (한국어)](../ko/README.md) | `ko` | ~82 مليون | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 84 | لاتفيا | [اللاتفية (Latviešu)](../lv/README.md) | `lv` | ~1.8 مليون | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 85 | لاوس | [اللاوية (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 مليون | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 86 | ليتوانيا | [الليتوانية (Lietuvių)](../lt/README.md) | `lt` | ~3 مليون | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 87 | مالطا | [المالطية (Malti)](../mt/README.md) | `mt` | ~0.5 مليون | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 88 | ماليزيا, بروناي, سنغافورة | [الماليزية (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 مليون | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 89 | مدغشقر | [الملغاشي (Malagasy)](../mg/README.md) | `mg` | ~25 مليون | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 90 | مصر, المملكة العربية السعودية, العراق, المغرب | **▶ العربية** | `ara` | ~380 مليون | 1189 / 31 102 | [`arabible.xml`](./arabible.xml) | Smith & Van Dyke |
| 91 | مقدونيا الشمالية | [المقدونية (Македонски)](../mk/README.md) | `mk` | ~2 مليون | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 92 | منغوليا, الصين | [المنغولية (Монгол)](../mn/README.md) | `mn` | ~6 مليون | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 93 | ميانمار (بورما) | [البورمية (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 مليون | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 94 | نيبال, الهند, بوتان | [النيبالية (नेपाली)](../ne/README.md) | `ne` | ~25 مليون | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 95 | نيجيريا, النيجر, غانا | [الهوسا (Hausa)](../ha/README.md) | `ha` | ~75 مليون | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 96 | نيجيريا | [الإيجبو (Igbo)](../ig/README.md) | `ig` | ~30 مليون | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 97 | نيجيريا, بنين, توغو | [اليوروبا (Yorùbá)](../yo/README.md) | `yo` | ~45 مليون | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 98 | نيوزيلندا | [الماورية (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 مليون | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 99 | هايتي | [الكريولية الهايتية (Kreyòl)](../ht/README.md) | `ht` | ~12 مليون | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 100 | هنغاريا | [الهنغارية (Magyar)](../hu/README.md) | `hu` | ~13 مليون | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 101 | هولندا, بلجيكا, سورينام | [الهولندية (Nederlands)](../du/README.md) | `du` | ~25 مليون | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 102 | الهند | [الماراثية (मराठी)](../mr/README.md) | `mr` | ~95 مليون | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | الهند | [الهندية (हिन्दी)](../hin/README.md) | `hin` | ~610 مليون | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | الهند | [الأسامية (অসমীয়া)](../as/README.md) | `as` | ~15 مليون | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | الهند | [الغوجاراتية (ગુજરાતી)](../gu/README.md) | `gu` | ~60 مليون | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | الهند | [الأورية (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 مليون | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | الهند, سريلانكا, سنغافورة | [التاميلية (தமிழ்)](../tam/README.md) | `tam` | ~85 مليون | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | الهند | [التيلوغوية (తెలుగు)](../te/README.md) | `te` | ~95 مليون | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | الهند | [الكانادا (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 مليون | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | الهند | [المالايالامية (മലയാളം)](../ml/README.md) | `ml` | ~38 مليون | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
