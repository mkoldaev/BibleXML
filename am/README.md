# መጽሐፍ ቅዱስ — አማርኛ (`am`)

- **የቋንቋ ኮድ**: `am`
- **የXML ፋይል**: [`ambible.xml`](./ambible.xml) (6.41 MB)
- **ሀገሮች**: ኢትዮጵያ
- **ተናጋሪዎች**: ~57 ሚሊዮን
- **ትርጉም**: Haile Selassie 1962
- **ይዘት**: **66 መጻሕፍት**, **1189 ምዕራፎች**, **30 356 ቁጥሮች**

## የXML ቅርጸት (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="am">መጽሐፍ ቅዱስ — Haile Selassie 1962</version>
	</descripion>
	<chapterviews>
		<chapter name="ምዕራፍ"/>
		<psalom name="መዝሙረ ዳዊት"/>
	</chapterviews>
	<booknames>
		<book name="ኦሪት ዘፍጥረት" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">፤ በመጀመሪያ እግዚአብሔር ሰማይንና ምድርን ፈጠረ።</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("ambible.xml")  # የXML ፋይሉን ይጫኑ
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # መጽሐፍ 1፣ ምዕራፍ 1፣ ቁጥር 1 ያሳዩ
```

## የዓለም ሽፋን ካርታ (110 ቋንቋዎች)

![የዓለም ሽፋን ካርታ (110 ቋንቋዎች)](../world_coverage_110.svg)

## ሁሉም 110 የፕሮጀክቱ ቋንቋዎች (በሀገር የተመደቡ)

| # | ሀገር | ቋንቋ | የቋንቋ ኮድ | ተናጋሪዎች | ምዕራፎች / ቁጥሮች | XML | ትርጉም |
|---:|---|---|---|---:|---:|---|---|
| 1 | ሀንጋሪ | [ሀንጋሪኛ (Magyar)](../hu/README.md) | `hu` | ~13 ሚሊዮን | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 2 | ሀይቲ | [ሃይትኛ (Kreyòl)](../ht/README.md) | `ht` | ~12 ሚሊዮን | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 3 | ሊቱዌኒያ | [ሉቴንያንኛ (Lietuvių)](../lt/README.md) | `lt` | ~3 ሚሊዮን | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 4 | ላትቪያ | [ላትቪያን (Latviešu)](../lv/README.md) | `lv` | ~1.8 ሚሊዮን | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 5 | ላኦስ | [ላኦኛ (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 ሚሊዮን | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 6 | ማሌዢያ, ብሩኒ, ሲንጋፖር | [ማላይኛ (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 ሚሊዮን | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 7 | ማልታ | [ማልቲስኛ (Malti)](../mt/README.md) | `mt` | ~0.5 ሚሊዮን | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 8 | ማይናማር(በርማ) | [ቡርማኛ (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 ሚሊዮን | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 9 | ማዳጋስካር | [ማላጋስኛ (Malagasy)](../mg/README.md) | `mg` | ~25 ሚሊዮን | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 10 | ሞንጎሊያ, ቻይና | [ሞንጎሊያኛ (Монгол)](../mn/README.md) | `mn` | ~6 ሚሊዮን | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 11 | ሩስያ | [ባስኪርኛ (Башҡортса)](../ba/README.md) | `ba` | ~1.2 ሚሊዮን | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 12 | ሩስያ | [ችችን (Нохчийн)](../ce/README.md) | `ce` | ~1.5 ሚሊዮን | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 13 | ሩስያ, ቤላሩስ, ካዛኪስታን | [ራሽያኛ (Русский)](../ru/README.md) | `ru` | ~255 ሚሊዮን | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 14 | ሩስያ, ቤላሩስ, ዩክሬን, ሰርብያ | [ቸርች ስላቪክ (Словѣ́ньскъ)](../cu/README.md) | `cu` | ሥነ-ሥርዓታዊ | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 15 | ሩስያ | [ታታርኛ (Татарча)](../tt/README.md) | `tt` | ~5 ሚሊዮን | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 16 | ሩስያ | [ቹቫሽ (Чӑвашла)](../cv/README.md) | `cv` | ~1 ሚሊዮን | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 17 | ሩዋንዳ, ዩጋንዳ, ኮንጎ-ኪንሻሳ | [ኪንያርዋንድኛ (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 ሚሊዮን | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 18 | ሮሜኒያ, ሞልዶቫ | [ሮማኒያን (Română)](../ro/README.md) | `ro` | ~24 ሚሊዮን | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 19 | ሰሜን መቄዶንያ | [ማሴዶንኛ (Македонски)](../mk/README.md) | `mk` | ~2 ሚሊዮን | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 20 | ሰርብያ, ሞንተኔግሮ, ቦስኒያ እና ሄርዞጎቪኒያ | [ሰርብያኛ (Српски)](../sr/README.md) | `sr` | ~9 ሚሊዮን | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 21 | ሱማሌ, ኢትዮጵያ, ጂቡቲ | [ሱማልኛ (Soomaali)](../so/README.md) | `so` | ~22 ሚሊዮን | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 22 | ሲሪላንካ | [ሲንሃልኛ (සිංහල)](../si/README.md) | `si` | ~17 ሚሊዮን | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 23 | ሲሪያ, ኢራቅ, ሊባኖስ | [ሲሪያክ (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | ሥነ-ሥርዓታዊ | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 24 | ስሎቫኪያ | [ስሎቫክኛ (Slovenčina)](../sk/README.md) | `sk` | ~5.4 ሚሊዮን | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 25 | ስሎቬኒያ | [ስሎቪኛ (Slovenščina)](../sl/README.md) | `sl` | ~2.5 ሚሊዮን | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 26 | ስዊድን, ፊንላንድ | [ስዊድንኛ (Svenska)](../sv/README.md) | `sv` | ~10.5 ሚሊዮን | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 27 | ስፔን, አንዶራ | [ካታላንኛ (Català)](../ca/README.md) | `ca` | ~10 ሚሊዮን | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 28 | ስፔን, ሜክሲኮ, አርጀንቲና, ኮሎምቢያ | [ስፓንሽኛ (Español)](../es/README.md) | `es` | ~560 ሚሊዮን | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 29 | ስፔን, ፈረንሳይ | [ባስክኛ (Euskara)](../eu/README.md) | `eu` | ~0.8 ሚሊዮን | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 30 | ስፔን | [ጋሊሺያ (Galego)](../gl/README.md) | `gl` | ~2.4 ሚሊዮን | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 31 | ቡልጌሪያ | [ቡልጋሪኛ (Български)](../bg/README.md) | `bg` | ~8 ሚሊዮን | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 32 | ባንግላዲሽ, ህንድ | [ቤንጋሊኛ (বাংলা)](../bn/README.md) | `bn` | ~270 ሚሊዮን | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 33 | ቤላሩስ | [ቤላራሻኛ (Беларуская)](../be/README.md) | `be` | ~6 ሚሊዮን | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 34 | ብራዚል, ፖርቱጋል, አንጐላ, ሞዛምቢክ | [ፖርቹጋልኛ (Português)](../pt/README.md) | `pt` | ~265 ሚሊዮን | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 35 | ቦስኒያ እና ሄርዞጎቪኒያ | [ቦስኒያንኛ (Bosanski)](../bs/README.md) | `bs` | ~2.5 ሚሊዮን | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 36 | ቫቲካን ከተማ | [ላቲንኛ (Latina)](../la/README.md) | `la` | ሥነ-ሥርዓታዊ | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 37 | ቬትናም | [ቪየትናምኛ (Tiếng Việt)](../vi/README.md) | `vi` | ~86 ሚሊዮን | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 38 | ቱርክ, ኢራቅ, ኢራን, ሲሪያ | [ኩርድሽኛ (Kurdî)](../ku/README.md) | `ku` | ~30 ሚሊዮን | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 39 | ቱርክ, ሳይፕረስ | [ቱርክኛ (Türkçe)](../tr/README.md) | `tr` | ~88 ሚሊዮን | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 40 | ቱርክሜኒስታን | [ቱርክሜንኛ (Türkmençe)](../tk/README.md) | `tk` | ~7 ሚሊዮን | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 41 | ታንዛኒያ, ኬንያ, ዩጋንዳ, ኮንጎ-ኪንሻሳ | [ስዋሂሊኛ (Kiswahili)](../sw/README.md) | `sw` | ~100 ሚሊዮን | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 42 | ታይላንድ | [ታይኛ (ไทย)](../th/README.md) | `th` | ~61 ሚሊዮን | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 43 | ታጃኪስታን | [ታጂኪኛ (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 ሚሊዮን | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 44 | ቻይና, ካዛኪስታን | [ኡዊግሁርኛ (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 ሚሊዮን | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 45 | ቻይና, ታይዋን, ሲንጋፖር | [ቻይንኛ (中文)](../zh/README.md) | `zh` | ~1 140 ሚሊዮን | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 46 | ቼቺያ | [ቼክኛ (Čeština)](../cs/README.md) | `cs` | ~10.7 ሚሊዮን | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 47 | ኒው ዚላንድ | [ማኦሪኛ (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 ሚሊዮን | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 48 | ናይጄሪያ, ኒጀር, ጋና | [ሃውሳኛ (Hausa)](../ha/README.md) | `ha` | ~75 ሚሊዮን | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 49 | ናይጄሪያ | [ኢግቦኛ (Igbo)](../ig/README.md) | `ig` | ~30 ሚሊዮን | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 50 | ናይጄሪያ, ቤኒን, ቶጐ | [ዮሩባዊኛ (Yorùbá)](../yo/README.md) | `yo` | ~45 ሚሊዮን | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 51 | ኔዘርላንድ, ቤልጄም, ሱሪናም | [ደች (Nederlands)](../du/README.md) | `du` | ~25 ሚሊዮን | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 52 | ኔፓል, ህንድ, ቡህታን | [ኔፓሊኛ (नेपाली)](../ne/README.md) | `ne` | ~25 ሚሊዮን | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 53 | ኖርዌይ | [ኖርዌጂያን (Norsk)](../no/README.md) | `no` | ~5.5 ሚሊዮን | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 54 | አልባኒያ, ኮሶቮ | [አልባንያንኛ (Shqip)](../sq/README.md) | `sq` | ~7.5 ሚሊዮን | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 55 | አርሜኒያ | [አርመናዊ (Հայերեն)](../hy/README.md) | `hy` | ~6 ሚሊዮን | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 56 | አዘርባጃን | [አዘርባጃንኛ (Azərbaycan)](../az/README.md) | `az` | ~35 ሚሊዮን | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 57 | አየርላንድ | [አይሪሽ (Gaeilge)](../ga/README.md) | `ga` | ~1.8 ሚሊዮን | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 58 | አይስላንድ | [አይስላንድኛ (Íslenska)](../is/README.md) | `is` | ~0.38 ሚሊዮን | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 59 | አፍጋኒስታን, ፓኪስታን | [ፓሽቶኛ (پښتو)](../ps/README.md) | `ps` | ~55 ሚሊዮን | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 60 | ኡዝቤኪስታን, አፍጋኒስታን | [ኡዝቤክኛ (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 ሚሊዮን | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 61 | ኢራን, አፍጋኒስታን | [ፐርሺያኛ (فارسی)](../fa/README.md) | `fa` | ~110 ሚሊዮን | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 62 | ኢትዮጵያ, ኬንያ | [ኦሮሞኛ (Afaan Oromoo)](../om/README.md) | `om` | ~40 ሚሊዮን | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 63 | ኢትዮጵያ | **▶ አማርኛ** | `am` | ~57 ሚሊዮን | 1189 / 30 356 | [`ambible.xml`](./ambible.xml) | Haile Selassie 1962 |
| 64 | ኢንዶኔዢያ | [ኢንዶኔዥኛ (Bahasa Indonesia)](../id/README.md) | `id` | ~200 ሚሊዮን | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 65 | ኢንዶኔዢያ | [ጃቫንኛ (Basa Jawa)](../jv/README.md) | `jv` | ~80 ሚሊዮን | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 66 | ኢንዶኔዢያ | [ሱዳንኛ (Basa Sunda)](../su/README.md) | `su` | ~42 ሚሊዮን | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 67 | ኤርትራ, ኢትዮጵያ | [ትግርኛ](../ti/README.md) | `ti` | ~9 ሚሊዮን | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 68 | ኤስቶኒያ | [ኢስቶኒያንኛ (Eesti)](../et/README.md) | `et` | ~1.1 ሚሊዮን | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 69 | እስራኤል | [ዕብራይስጥ﻿ (עברית)](../heb/README.md) | `heb` | ~9.5 ሚሊዮን | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 70 | ኪርጊስታን | [ኪርጊዝኛ (Кыргызча)](../ky/README.md) | `ky` | ~5 ሚሊዮን | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 71 | ካምቦዲያ | [ክህመርኛ (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 ሚሊዮን | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 72 | ካዛኪስታን | [ካዛክኛ (Қазақша)](../kk/README.md) | `kk` | ~16 ሚሊዮን | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 73 | ክሮኤሽያ, ቦስኒያ እና ሄርዞጎቪኒያ | [ክሮሽያንኛ (Hrvatski)](../hr/README.md) | `hr` | ~5.5 ሚሊዮን | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 74 | ኮንጎ-ኪንሻሳ, ኮንጎ ብራዛቪል | [ሊንጋላኛ (Lingála)](../ln/README.md) | `ln` | ~40 ሚሊዮን | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 75 | ዓለም አቀፍ | [ኤስፐራንቶ (Esperanto)](../eo/README.md) | `eo` | ~2 ሚሊዮን | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 76 | ዚምቧቤ, ሞዛምቢክ | [ሾናኛ (chiShona)](../sn/README.md) | `sn` | ~14 ሚሊዮን | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 77 | ዩናይትድ ስቴትስ, ዩናይትድ ኪንግደም, ካናዳ, አውስትራልያ | [እንግሊዝኛ (English)](../en/README.md) | `en` | ~1 500 ሚሊዮን | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 78 | ዩናይትድ ኪንግደም | [ወልሽ (Cymraeg)](../cy/README.md) | `cy` | ~0.9 ሚሊዮን | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 79 | ዩናይትድ ኪንግደም | [የስኮቲሽ ጌልክኛ (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 ሚሊዮን | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 80 | ዩክሬን | [ዩክሬንኛ (Українська)](../uk/README.md) | `uk` | ~35 ሚሊዮን | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 81 | ደቡብ አፍሪካ, ናሚቢያ | [አፍሪካንኛ (Afrikaans)](../af/README.md) | `af` | ~17 ሚሊዮን | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 82 | ደቡብ አፍሪካ | [ዞሳኛ (isiXhosa)](../xh/README.md) | `xh` | ~20 ሚሊዮን | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 83 | ደቡብ አፍሪካ | [ዙሉኛ (isiZulu)](../zu/README.md) | `zu` | ~28 ሚሊዮን | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 84 | ደቡብ ኮሪያ, ሰሜን ኮሪያ | [ኮሪያኛ (한국어)](../ko/README.md) | `ko` | ~82 ሚሊዮን | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 85 | ዴንማርክ, ግሪንላንድ | [ዴኒሽ (Dansk)](../da/README.md) | `da` | ~6 ሚሊዮን | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 86 | ጀርመን, ኦስትሪያ, ስዊዘርላንድ | [ጀርመን (Deutsch)](../de/README.md) | `de` | ~130 ሚሊዮን | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 87 | ጃፓን | [ጃፓንኛ (日本語)](../jap/README.md) | `jap` | ~125 ሚሊዮን | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 88 | ጆርጂያ | [ጆርጂያን (ქართული)](../ka/README.md) | `ka` | ~4 ሚሊዮን | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 89 | ግሪክ, ሳይፕረስ | [ግሪክኛ (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 ሚሊዮን | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 90 | ግብጽ, ሳውድአረቢያ, ኢራቅ, ሞሮኮ | [ዓረብኛ (العربية)](../ara/README.md) | `ara` | ~380 ሚሊዮን | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 91 | ጣሊያን, ስዊዘርላንድ | [ጣሊያንኛ (Italiano)](../it/README.md) | `it` | ~68 ሚሊዮን | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 92 | ፈረንሳይ, ቤልጄም, ስዊዘርላንድ, ካናዳ | [ፈረንሳይኛ (Français)](../fr/README.md) | `fr` | ~310 ሚሊዮን | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 93 | ፊሊፒንስ | [ካቡዋኖ (Cebuano)](../ceb/README.md) | `ceb` | ~25 ሚሊዮን | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 94 | ፊሊፒንስ | [ፊሊፒንኛ (Tagalog)](../tl/README.md) | `tl` | ~83 ሚሊዮን | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 95 | ፊንላንድ | [ፊኒሽ (Suomi)](../fi/README.md) | `fi` | ~5.5 ሚሊዮን | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 96 | ፓራጓይ, አርጀንቲና | [ጓራኒኛ (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 ሚሊዮን | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 97 | ፓኪስታን, ህንድ | [ኡርዱኛ (اردو)](../ur/README.md) | `ur` | ~230 ሚሊዮን | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 98 | ፓኪስታን, ህንድ | [ሲንድሂኛ (سنڌي)](../sd/README.md) | `sd` | ~35 ሚሊዮን | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 99 | ፓኪስታን, ህንድ | [ፑንጃብኛ (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 ሚሊዮን | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 100 | ፔሩ, ቦሊቪያ, ኢኳዶር | [ኵቿኛ (Runasimi)](../qu/README.md) | `qu` | ~8 ሚሊዮን | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 101 | ፖላንድ | [ፖሊሽኛ (Polski)](../pl/README.md) | `pl` | ~40 ሚሊዮን | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 102 | ህንድ | [ማራቲኛ (मराठी)](../mr/README.md) | `mr` | ~95 ሚሊዮን | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | ህንድ | [ሒንዱኛ (हिन्दी)](../hin/README.md) | `hin` | ~610 ሚሊዮን | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | ህንድ | [አሳሜዛዊ (অসমীয়া)](../as/README.md) | `as` | ~15 ሚሊዮን | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | ህንድ | [ጉጃርቲኛ (ગુજરાતી)](../gu/README.md) | `gu` | ~60 ሚሊዮን | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | ህንድ | [ኦዲያኛ (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 ሚሊዮን | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | ህንድ, ሲሪላንካ, ሲንጋፖር | [ታሚልኛ (தமிழ்)](../tam/README.md) | `tam` | ~85 ሚሊዮን | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | ህንድ | [ተሉጉኛ (తెలుగు)](../te/README.md) | `te` | ~95 ሚሊዮን | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | ህንድ | [ካናዳኛ (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 ሚሊዮን | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | ህንድ | [ማላያላምኛ (മലയാളം)](../ml/README.md) | `ml` | ~38 ሚሊዮን | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
