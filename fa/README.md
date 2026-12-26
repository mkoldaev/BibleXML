# کتاب مقدس — فارسی (`fa`)

- **کد زبان**: `fa`
- **فایل XML**: [`fabible.xml`](./fabible.xml) (7.16 MB)
- **کشورها**: ایران, افغانستان
- **گویشوران**: ~110 میلیون
- **ترجمه**: Tarjumeh-ye Qadim
- **محتوا**: **66 کتاب**, **1189 باب**, **31 052 آیه**

## قالب XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="fa">کتاب مقدس — Tarjumeh-ye Qadim</version>
	</descripion>
	<chapterviews>
		<chapter name="فصل"/>
		<psalom name="مزامیر"/>
	</chapterviews>
	<booknames>
		<book name="پیدایش" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">در ابتدا، خدا آسمانها و زمین‌ را آفرید.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("fabible.xml")  # بارگذاری فایل XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # نمایش کتاب ۱، فصل ۱، آیه ۱
```

## نقشه پوشش جهانی (۱۱۰ زبان)

![نقشه پوشش جهانی (۱۱۰ زبان)](../world_coverage_110.svg)

## هر ۱۱۰ زبان پروژه (گروه‌بندی بر اساس کشور)

| # | کشور | زبان | کد زبان | گویشوران | باب‌ها / آیات | XML | ترجمه |
|---:|---|---|---|---:|---:|---|---|
| 1 | آلبانی, کوزوو | [آلبانیایی (Shqip)](../sq/README.md) | `sq` | ~7.5 میلیون | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 2 | آلمان, اتریش, سوئیس | [آلمانی (Deutsch)](../de/README.md) | `de` | ~130 میلیون | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 3 | اتیوپی, کنیا | [اورومویی (Afaan Oromoo)](../om/README.md) | `om` | ~40 میلیون | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 4 | اتیوپی | [امهری (አማርኛ)](../am/README.md) | `am` | ~57 میلیون | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 5 | ارمنستان | [ارمنی (Հայերեն)](../hy/README.md) | `hy` | ~6 میلیون | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 6 | اریتره, اتیوپی | [تیگرینیایی (ትግርኛ)](../ti/README.md) | `ti` | ~9 میلیون | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 7 | ازبکستان, افغانستان | [ازبکی (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 میلیون | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 8 | استونی | [استونیایی (Eesti)](../et/README.md) | `et` | ~1.1 میلیون | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 9 | اسرائیل | [عبری (עברית)](../heb/README.md) | `heb` | ~9.5 میلیون | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 10 | اسلواکی | [اسلواکی (Slovenčina)](../sk/README.md) | `sk` | ~5.4 میلیون | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 11 | اسلوونی | [اسلوونیایی (Slovenščina)](../sl/README.md) | `sl` | ~2.5 میلیون | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 12 | اسپانیا, آندورا | [کاتالان (Català)](../ca/README.md) | `ca` | ~10 میلیون | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 13 | اسپانیا, مکزیک, آرژانتین, کلمبیا | [اسپانیایی (Español)](../es/README.md) | `es` | ~560 میلیون | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 14 | اسپانیا, فرانسه | [باسکی (Euskara)](../eu/README.md) | `eu` | ~0.8 میلیون | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 15 | اسپانیا | [گالیسیایی (Galego)](../gl/README.md) | `gl` | ~2.4 میلیون | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 16 | افریقای جنوبی, نامیبیا | [آفریکانس (Afrikaans)](../af/README.md) | `af` | ~17 میلیون | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 17 | افریقای جنوبی | [خوسایی (isiXhosa)](../xh/README.md) | `xh` | ~20 میلیون | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 18 | افریقای جنوبی | [زولویی (isiZulu)](../zu/README.md) | `zu` | ~28 میلیون | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 19 | افغانستان, پاکستان | [پشتو (پښتو)](../ps/README.md) | `ps` | ~55 میلیون | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 20 | اندونزی | [اندونزیایی (Bahasa Indonesia)](../id/README.md) | `id` | ~200 میلیون | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 21 | اندونزی | [جاوه‌ای (Basa Jawa)](../jv/README.md) | `jv` | ~80 میلیون | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 22 | اندونزی | [سوندایی (Basa Sunda)](../su/README.md) | `su` | ~42 میلیون | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 23 | اوکراین | [اوکراینی (Українська)](../uk/README.md) | `uk` | ~35 میلیون | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 24 | ایالات متحده, بریتانیا, کانادا, استرالیا | [انگلیسی (English)](../en/README.md) | `en` | ~1 500 میلیون | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 25 | ایتالیا, سوئیس | [ایتالیایی (Italiano)](../it/README.md) | `it` | ~68 میلیون | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 26 | ایران, افغانستان | **▶ فارسی** | `fa` | ~110 میلیون | 1189 / 31 052 | [`fabible.xml`](./fabible.xml) | Tarjumeh-ye Qadim |
| 27 | ایرلند | [ایرلندی (Gaeilge)](../ga/README.md) | `ga` | ~1.8 میلیون | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 28 | ایسلند | [ایسلندی (Íslenska)](../is/README.md) | `is` | ~0.38 میلیون | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 29 | برزیل, پرتغال, آنگولا, موزامبیک | [پرتغالی (Português)](../pt/README.md) | `pt` | ~265 میلیون | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 30 | بریتانیا | [ولزی (Cymraeg)](../cy/README.md) | `cy` | ~0.9 میلیون | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 31 | بریتانیا | [گیلی اسکاتلندی (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 میلیون | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 32 | بلاروس | [بلاروسی (Беларуская)](../be/README.md) | `be` | ~6 میلیون | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 33 | بلغارستان | [بلغاری (Български)](../bg/README.md) | `bg` | ~8 میلیون | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 34 | بنگلادش, هند | [بنگالی (বাংলা)](../bn/README.md) | `bn` | ~270 میلیون | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 35 | بوسنی و هرزگوین | [بوسنیایی (Bosanski)](../bs/README.md) | `bs` | ~2.5 میلیون | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 36 | بین‌المللی | [اسپرانتو (Esperanto)](../eo/README.md) | `eo` | ~2 میلیون | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 37 | تاجیکستان | [تاجیکی (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 میلیون | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 38 | تانزانیا, کنیا, اوگاندا, کنگو - کینشاسا | [سواحیلی (Kiswahili)](../sw/README.md) | `sw` | ~100 میلیون | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 39 | تایلند | [تایلندی (ไทย)](../th/README.md) | `th` | ~61 میلیون | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 40 | ترکمنستان | [ترکمنی (Türkmençe)](../tk/README.md) | `tk` | ~7 میلیون | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 41 | ترکیه, عراق, ایران, سوریه | [کردی (Kurdî)](../ku/README.md) | `ku` | ~30 میلیون | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 42 | ترکیه, قبرس | [ترکی استانبولی (Türkçe)](../tr/README.md) | `tr` | ~88 میلیون | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 43 | جمهوری آذربایجان | [ترکی آذربایجانی (Azərbaycan)](../az/README.md) | `az` | ~35 میلیون | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 44 | دانمارک, گرینلند | [دانمارکی (Dansk)](../da/README.md) | `da` | ~6 میلیون | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 45 | رواندا, اوگاندا, کنگو - کینشاسا | [کینیارواندایی (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 میلیون | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 46 | روسیه | [باشقیری (Башҡортса)](../ba/README.md) | `ba` | ~1.2 میلیون | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 47 | روسیه | [چچنی (Нохчийн)](../ce/README.md) | `ce` | ~1.5 میلیون | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 48 | روسیه, بلاروس, قزاقستان | [روسی (Русский)](../ru/README.md) | `ru` | ~255 میلیون | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 49 | روسیه, بلاروس, اوکراین, صربستان | [اسلاوی کلیسایی (Словѣ́ньскъ)](../cu/README.md) | `cu` | مذهبی | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 50 | روسیه | [تاتاری (Татарча)](../tt/README.md) | `tt` | ~5 میلیون | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 51 | روسیه | [چوواشی (Чӑвашла)](../cv/README.md) | `cv` | ~1 میلیون | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 52 | رومانی, مولداوی | [رومانیایی (Română)](../ro/README.md) | `ro` | ~24 میلیون | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 53 | زیمبابوه, موزامبیک | [شونایی (chiShona)](../sn/README.md) | `sn` | ~14 میلیون | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 54 | سری‌لانکا | [سینهالی (සිංහල)](../si/README.md) | `si` | ~17 میلیون | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 55 | سوئد, فنلاند | [سوئدی (Svenska)](../sv/README.md) | `sv` | ~10.5 میلیون | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 56 | سوریه, عراق, لبنان | [سریانی (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | مذهبی | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 57 | سومالی, اتیوپی, جیبوتی | [سومالیایی (Soomaali)](../so/README.md) | `so` | ~22 میلیون | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 58 | صربستان, مونته‌نگرو, بوسنی و هرزگوین | [صربی (Српски)](../sr/README.md) | `sr` | ~9 میلیون | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 59 | فرانسه, بلژیک, سوئیس, کانادا | [فرانسوی (Français)](../fr/README.md) | `fr` | ~310 میلیون | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 60 | فنلاند | [فنلاندی (Suomi)](../fi/README.md) | `fi` | ~5.5 میلیون | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 61 | فیلیپین | [سبویی (Cebuano)](../ceb/README.md) | `ceb` | ~25 میلیون | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 62 | فیلیپین | [فیلیپینی (Tagalog)](../tl/README.md) | `tl` | ~83 میلیون | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 63 | قرقیزستان | [قرقیزی (Кыргызча)](../ky/README.md) | `ky` | ~5 میلیون | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 64 | قزاقستان | [قزاقی (Қазақша)](../kk/README.md) | `kk` | ~16 میلیون | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 65 | لائوس | [لائوسی (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 میلیون | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 66 | لتونی | [لتونیایی (Latviešu)](../lv/README.md) | `lv` | ~1.8 میلیون | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 67 | لهستان | [لهستانی (Polski)](../pl/README.md) | `pl` | ~40 میلیون | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 68 | لیتوانی | [لیتوانیایی (Lietuvių)](../lt/README.md) | `lt` | ~3 میلیون | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 69 | ماداگاسکار | [مالاگاسی (Malagasy)](../mg/README.md) | `mg` | ~25 میلیون | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 70 | مالت | [مالتی (Malti)](../mt/README.md) | `mt` | ~0.5 میلیون | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 71 | مالزی, برونئی, سنگاپور | [مالایی (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 میلیون | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 72 | مجارستان | [مجاری (Magyar)](../hu/README.md) | `hu` | ~13 میلیون | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 73 | مصر, عربستان سعودی, عراق, مراکش | [عربی (العربية)](../ara/README.md) | `ara` | ~380 میلیون | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 74 | مغولستان, چین | [مغولی (Монгол)](../mn/README.md) | `mn` | ~6 میلیون | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 75 | مقدونیهٔ شمالی | [مقدونی (Македонски)](../mk/README.md) | `mk` | ~2 میلیون | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 76 | میانمار (برمه) | [برمه‌ای (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 میلیون | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 77 | نروژ | [نروژی (Norsk)](../no/README.md) | `no` | ~5.5 میلیون | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 78 | نپال, هند, بوتان | [نپالی (नेपाली)](../ne/README.md) | `ne` | ~25 میلیون | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 79 | نیجریه, نیجر, غنا | [هوسایی (Hausa)](../ha/README.md) | `ha` | ~75 میلیون | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 80 | نیجریه | [ایگبویی (Igbo)](../ig/README.md) | `ig` | ~30 میلیون | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 81 | نیجریه, بنین, توگو | [یوروبایی (Yorùbá)](../yo/README.md) | `yo` | ~45 میلیون | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 82 | نیوزیلند | [مائوری (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 میلیون | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 83 | هائیتی | [هائیتیایی (Kreyòl)](../ht/README.md) | `ht` | ~12 میلیون | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 84 | هلند, بلژیک, سورینام | [هلندی (Nederlands)](../du/README.md) | `du` | ~25 میلیون | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 85 | واتیکان | [لاتین (Latina)](../la/README.md) | `la` | مذهبی | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 86 | ویتنام | [ویتنامی (Tiếng Việt)](../vi/README.md) | `vi` | ~86 میلیون | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 87 | پاراگوئه, آرژانتین | [گوارانی (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 میلیون | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 88 | پاکستان, هند | [اردو](../ur/README.md) | `ur` | ~230 میلیون | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 89 | پاکستان, هند | [سندی (سنڌي)](../sd/README.md) | `sd` | ~35 میلیون | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 90 | پاکستان, هند | [پنجابی (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 میلیون | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 91 | پرو, بولیوی, اکوادور | [کچوایی (Runasimi)](../qu/README.md) | `qu` | ~8 میلیون | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 92 | چک | [چکی (Čeština)](../cs/README.md) | `cs` | ~10.7 میلیون | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 93 | چین, قزاقستان | [اویغوری (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 میلیون | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 94 | چین, تایوان, سنگاپور | [چینی (中文)](../zh/README.md) | `zh` | ~1 140 میلیون | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 95 | ژاپن | [ژاپنی (日本語)](../jap/README.md) | `jap` | ~125 میلیون | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 96 | کامبوج | [خمری (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 میلیون | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 97 | کرهٔ جنوبی, کرهٔ شمالی | [کره‌ای (한국어)](../ko/README.md) | `ko` | ~82 میلیون | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 98 | کرواسی, بوسنی و هرزگوین | [کروات (Hrvatski)](../hr/README.md) | `hr` | ~5.5 میلیون | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 99 | کنگو - کینشاسا, کنگو - برازویل | [لینگالا (Lingála)](../ln/README.md) | `ln` | ~40 میلیون | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 100 | گرجستان | [گرجی (ქართული)](../ka/README.md) | `ka` | ~4 میلیون | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 101 | یونان, قبرس | [یونانی (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 میلیون | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 102 | هند | [مراتی (मराठी)](../mr/README.md) | `mr` | ~95 میلیون | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | هند | [هندی (हिन्दी)](../hin/README.md) | `hin` | ~610 میلیون | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | هند | [آسامی (অসমীয়া)](../as/README.md) | `as` | ~15 میلیون | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | هند | [گجراتی (ગુજરાતી)](../gu/README.md) | `gu` | ~60 میلیون | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | هند | [اوریه‌ای (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 میلیون | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | هند, سری‌لانکا, سنگاپور | [تامیلی (தமிழ்)](../tam/README.md) | `tam` | ~85 میلیون | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | هند | [تلوگویی (తెలుగు)](../te/README.md) | `te` | ~95 میلیون | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | هند | [کانارا (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 میلیون | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | هند | [مالایالامی (മലയാളം)](../ml/README.md) | `ml` | ~38 میلیون | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
