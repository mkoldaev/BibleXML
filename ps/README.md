# مقدس کتاب — پښتو (`ps`)

- **د ژبې کوډ**: `ps`
- **د XML فایل**: [`psbible.xml`](./psbible.xml) (7.31 MB)
- **هېوادونه**: افغانستان, پاکستان
- **ویونکي**: ~55 میلیون
- **ژباړه**: Pashto Bible (2019)
- **منځپانګه**: **66 کتابونه**, **1189 فصلونه**, **30 280 آیتونه**

## د XML بڼه (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="ps">مقدس کتاب — Pashto Bible (2019)</version>
	</descripion>
	<chapterviews>
		<chapter name="باب"/>
		<psalom name="زبور"/>
	</chapterviews>
	<booknames>
		<book name="پېدايښت" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">په شروع کښې چې کله خُدائ پاک ټول کائنات پېدا کړو،</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("psbible.xml")  # د XML فایل پورته کړئ
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # کتاب ۱، باب ۱، آیت ۱ وښایاست
```

## د نړۍ د پوښښ نقشه (۱۱۰ ژبې)

![د نړۍ د پوښښ نقشه (۱۱۰ ژبې)](../world_coverage_110.svg)

## د پروژې ټولې ۱۱۰ ژبې (د هېوادونو له مخې)

| # | هېواد | ژبه | د ژبې کوډ | ویونکي | فصلونه / آیتونه | XML | ژباړه |
|---:|---|---|---|---:|---:|---|---|
| 1 | آيرلېنډ | [ائيرلېنډي (Gaeilge)](../ga/README.md) | `ga` | ~1.8 میلیون | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 2 | آیسلینډ | [ايسلنډي (Íslenska)](../is/README.md) | `is` | ~0.38 میلیون | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 3 | اذربايجان | [اذربایجاني (Azərbaycan)](../az/README.md) | `az` | ~35 میلیون | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 4 | ارمنستان | [آرمينيايي (Հայերեն)](../hy/README.md) | `hy` | ~6 میلیون | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 5 | اریتره, حبشه | [تيګريني (ትግርኛ)](../ti/README.md) | `ti` | ~9 میلیون | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 6 | استونیا | [حبشي (Eesti)](../et/README.md) | `et` | ~1.1 میلیون | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 7 | اسراييل | [عبراني (עברית)](../heb/README.md) | `heb` | ~9.5 میلیون | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 8 | افغانستان, پاکستان | **▶ پښتو** | `ps` | ~55 میلیون | 1189 / 30 280 | [`psbible.xml`](./psbible.xml) | Pashto Bible (2019) |
| 9 | البانیه, کوسوو | [الباني (Shqip)](../sq/README.md) | `sq` | ~7.5 میلیون | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 10 | المان, اتریش, سویس | [الماني (Deutsch)](../de/README.md) | `de` | ~130 میلیون | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 11 | اندونیزیا | [انډونېزي (Bahasa Indonesia)](../id/README.md) | `id` | ~200 میلیون | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 12 | اندونیزیا | [جاوايي (Basa Jawa)](../jv/README.md) | `jv` | ~80 میلیون | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 13 | اندونیزیا | [سوډاني (Basa Sunda)](../su/README.md) | `su` | ~42 میلیون | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 14 | اوزبکستان, افغانستان | [اوزبکي (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 میلیون | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 15 | اوکراین | [اوکرايني (Українська)](../uk/README.md) | `uk` | ~35 میلیون | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 16 | ايران, افغانستان | [فارسي (فارسی)](../fa/README.md) | `fa` | ~110 میلیون | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 17 | ایټالیه, سویس | [ایټالوي (Italiano)](../it/README.md) | `it` | ~68 میلیون | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 18 | برازیل, پورتګال, انګولا, موزمبيق | [پورتګالي (Português)](../pt/README.md) | `pt` | ~265 میلیون | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 19 | برتانیه | [ويلشي (Cymraeg)](../cy/README.md) | `cy` | ~0.9 میلیون | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 20 | برتانیه | [سکاټلېنډي ګېلک (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 میلیون | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 21 | بلغاریه | [بلغاري (Български)](../bg/README.md) | `bg` | ~8 میلیون | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 22 | بنگله دېش, هند | [بنگالي (বাংলা)](../bn/README.md) | `bn` | ~270 میلیون | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 23 | بوسنيا او هېرزګوينا | [بوسني (Bosanski)](../bs/README.md) | `bs` | ~2.5 میلیون | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 24 | بیلاروس | [بېلاروسي (Беларуская)](../be/README.md) | `be` | ~6 میلیون | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 25 | تاجکستان | [تاجکي (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 میلیون | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 26 | ترکي, عراق, ايران, سوریه | [کردي (Kurdî)](../ku/README.md) | `ku` | ~30 میلیون | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 27 | ترکي, قبرس | [ترکي (Türkçe)](../tr/README.md) | `tr` | ~88 میلیون | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 28 | تنزانیا, کینیا, یوګانډا, کانګو - کینشاسا | [سواهېلي (Kiswahili)](../sw/README.md) | `sw` | ~100 میلیون | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 29 | تهايلنډ | [تايلېنډي (ไทย)](../th/README.md) | `th` | ~61 میلیون | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 30 | تورکمنستان | [ترکمني (Türkmençe)](../tk/README.md) | `tk` | ~7 میلیون | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 31 | جاپان | [جاپاني (日本語)](../jap/README.md) | `jap` | ~125 میلیون | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 32 | حبشه, کینیا | [اورومو (Afaan Oromoo)](../om/README.md) | `om` | ~40 میلیون | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 33 | حبشه | [امهاري (አማርኛ)](../am/README.md) | `am` | ~57 میلیون | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 34 | روسیه | [باشکير (Башҡортса)](../ba/README.md) | `ba` | ~1.2 میلیون | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 35 | روسیه | [چيچني (Нохчийн)](../ce/README.md) | `ce` | ~1.5 میلیون | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 36 | روسیه, بیلاروس, قزاقستان | [روسي (Русский)](../ru/README.md) | `ru` | ~255 میلیون | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 37 | روسیه, بیلاروس, اوکراین, سربيا | [د کليسا سلاوي (Словѣ́ньскъ)](../cu/README.md) | `cu` | مذهبي | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 38 | روسیه | [تاتار (Татарча)](../tt/README.md) | `tt` | ~5 میلیون | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 39 | روسیه | [چوواشي (Чӑвашла)](../cv/README.md) | `cv` | ~1 میلیون | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 40 | رومانیا, مولدوا | [رومانیایی (Română)](../ro/README.md) | `ro` | ~24 میلیون | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 41 | روندا, یوګانډا, کانګو - کینشاسا | [کینیارونډا (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 میلیون | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 42 | زیمبابوی, موزمبيق | [شونا (chiShona)](../sn/README.md) | `sn` | ~14 میلیون | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 43 | سربيا, مونټینیګرو, بوسنيا او هېرزګوينا | [سربيائي (Српски)](../sr/README.md) | `sr` | ~9 میلیون | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 44 | سريلنکا | [سينهالي (සිංහල)](../si/README.md) | `si` | ~17 میلیون | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 45 | سلوانیا | [سلوواني (Slovenščina)](../sl/README.md) | `sl` | ~2.5 میلیون | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 46 | سلواکیا | [سلوواکي (Slovenčina)](../sk/README.md) | `sk` | ~5.4 میلیون | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 47 | سوریه, عراق, لبنان | [سوریاني (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | مذهبي | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 48 | سومالیا, حبشه, جبوتي | [سومالي (Soomaali)](../so/README.md) | `so` | ~22 میلیون | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 49 | سویلي افریقا, نیمبیا | [افریکانسي (Afrikaans)](../af/README.md) | `af` | ~17 میلیون | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 50 | سویلي افریقا | [خوسا (isiXhosa)](../xh/README.md) | `xh` | ~20 میلیون | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 51 | سویلي افریقا | [زولو (isiZulu)](../zu/README.md) | `zu` | ~28 میلیون | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 52 | سویلي کوریا, شمالی کوریا | [کوریایی (한국어)](../ko/README.md) | `ko` | ~82 میلیون | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 53 | سویډن, فنلینډ | [سویډنی (Svenska)](../sv/README.md) | `sv` | ~10.5 میلیون | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 54 | شمالي مقدونيه | [مقدوني (Македонски)](../mk/README.md) | `mk` | ~2 میلیون | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 55 | فرانسه, بیلجیم, سویس, کاناډا | [فرانسوي (Français)](../fr/README.md) | `fr` | ~310 میلیون | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 56 | فلپين | [سیبوانوي (Cebuano)](../ceb/README.md) | `ceb` | ~25 میلیون | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 57 | فلپين | [فلیپیني (Tagalog)](../tl/README.md) | `tl` | ~83 میلیون | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 58 | فنلینډ | [فینلنډي (Suomi)](../fi/README.md) | `fi` | ~5.5 میلیون | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 59 | قرغزستان | [کرغيزي (Кыргызча)](../ky/README.md) | `ky` | ~5 میلیون | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 60 | قزاقستان | [قازق (Қазақша)](../kk/README.md) | `kk` | ~16 میلیون | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 61 | لاوس | [لاو (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 میلیون | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 62 | ليتهويا | [لېټواني (Latviešu)](../lv/README.md) | `lv` | ~1.8 میلیون | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 63 | لیتوانیا | [ليتواني (Lietuvių)](../lt/README.md) | `lt` | ~3 میلیون | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 64 | مالټا | [مالټايي (Malti)](../mt/README.md) | `mt` | ~0.5 میلیون | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 65 | مالیزیا, برونائي, سينگاپور | [ملایا (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 میلیون | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 66 | متحده آيالات, برتانیه, کاناډا, آسټرالیا | [انګليسي (English)](../en/README.md) | `en` | ~1 500 میلیون | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 67 | مجارستان | [هنګري (Magyar)](../hu/README.md) | `hu` | ~13 میلیون | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 68 | مدغاسکر | [ملغاسي (Malagasy)](../mg/README.md) | `mg` | ~25 میلیون | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 69 | مصر, سعودي عربستان, عراق, مراکش | [عربي (العربية)](../ara/README.md) | `ara` | ~380 میلیون | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 70 | منګوليا, چین | [منګولیایی (Монгол)](../mn/README.md) | `mn` | ~6 میلیون | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 71 | ميانمار (برما) | [برمایی (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 میلیون | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 72 | ناروۍ | [ناروېئي (Norsk)](../no/README.md) | `no` | ~5.5 میلیون | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 73 | نایجیریا, نايجير, ګانا | [هوسا (Hausa)](../ha/README.md) | `ha` | ~75 میلیون | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 74 | نایجیریا | [اګبو (Igbo)](../ig/README.md) | `ig` | ~30 میلیون | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 75 | نایجیریا, بینن, ټوګو | [یوروبا (Yorùbá)](../yo/README.md) | `yo` | ~45 میلیون | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 76 | نړیوال | [اسپرانتو (Esperanto)](../eo/README.md) | `eo` | ~2 میلیون | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 77 | نیوزیلنډ | [ماوري (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 میلیون | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 78 | نیپال, هند, بهوټان | [نېپالي (नेपाली)](../ne/README.md) | `ne` | ~25 میلیون | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 79 | هالېنډ, بیلجیم, سورینام | [هالېنډي (Nederlands)](../du/README.md) | `du` | ~25 میلیون | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 80 | هایټي | [هيټي کريول (Kreyòl)](../ht/README.md) | `ht` | ~12 میلیون | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 81 | هسپانیه, اندورا | [کټلاني (Català)](../ca/README.md) | `ca` | ~10 میلیون | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 82 | هسپانیه, میکسیکو, ارجنټاين, کولمبیا | [هسپانوي (Español)](../es/README.md) | `es` | ~560 میلیون | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 83 | هسپانیه, فرانسه | [باسکي (Euskara)](../eu/README.md) | `eu` | ~0.8 میلیون | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 84 | هسپانیه | [ګلېشيايي (Galego)](../gl/README.md) | `gl` | ~2.4 میلیون | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 85 | واتیکان ښار | [لاتیني (Latina)](../la/README.md) | `la` | مذهبي | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 86 | وېتنام | [وېتنامي (Tiếng Việt)](../vi/README.md) | `vi` | ~86 میلیون | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 87 | پاراګوی, ارجنټاين | [ګوراني (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 میلیون | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 88 | پاکستان, هند | [اردو](../ur/README.md) | `ur` | ~230 میلیون | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 89 | پاکستان, هند | [سندهي (سنڌي)](../sd/README.md) | `sd` | ~35 میلیون | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 90 | پاکستان, هند | [پنجابي (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 میلیون | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 91 | پولنډ | [پولنډي (Polski)](../pl/README.md) | `pl` | ~40 میلیون | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 92 | پیرو, بولیویا, اکوادور | [کېچوا (Runasimi)](../qu/README.md) | `qu` | ~8 میلیون | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 93 | چکیا | [چېکي (Čeština)](../cs/README.md) | `cs` | ~10.7 میلیون | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 94 | چین, قزاقستان | [اويغوري (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 میلیون | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 95 | چین, تائيوان, سينگاپور | [چیني (中文)](../zh/README.md) | `zh` | ~1 140 میلیون | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 96 | ډنمارک, ګرینلینډ | [ډنمارکي (Dansk)](../da/README.md) | `da` | ~6 میلیون | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 97 | کانګو - کینشاسا, کانګو - بروزوییل | [لنګالا (Lingála)](../ln/README.md) | `ln` | ~40 میلیون | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 98 | کرواشيا, بوسنيا او هېرزګوينا | [کروايشيايي (Hrvatski)](../hr/README.md) | `hr` | ~5.5 میلیون | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 99 | کمبودیا | [خمر (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 میلیون | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 100 | گورجستان | [جورجيائي (ქართული)](../ka/README.md) | `ka` | ~4 میلیون | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 101 | یونان, قبرس | [یوناني (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 میلیون | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 102 | هند | [مراټهي (मराठी)](../mr/README.md) | `mr` | ~95 میلیون | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | هند | [هندي (हिन्दी)](../hin/README.md) | `hin` | ~610 میلیون | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | هند | [اسامي (অসমীয়া)](../as/README.md) | `as` | ~15 میلیون | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | هند | [ګجراتي (ગુજરાતી)](../gu/README.md) | `gu` | ~60 میلیون | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | هند | [اوڊيا (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 میلیون | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | هند, سريلنکا, سينگاپور | [تامل (தமிழ்)](../tam/README.md) | `tam` | ~85 میلیون | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | هند | [تېليګو (తెలుగు)](../te/README.md) | `te` | ~95 میلیون | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | هند | [کناډا (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 میلیون | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | هند | [مالايالم (മലയാളം)](../ml/README.md) | `ml` | ~38 میلیون | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
