# መጽሓፍ ቅዱስ — ትግርኛ (`ti`)

- **ኮድ ቋንቋ**: `ti`
- **ፋይል XML**: [`tibible.xml`](./tibible.xml) (6.88 MB)
- **ሃገራት**: ኤርትራ, ኢትዮጵያ
- **ተዛረብቲ**: ~9 ሚልዮን
- **ትርጉም**: መጽሓፍ ቅዱስ (Tigrinya)
- **ትሕዝቶ**: **66 መጻሕፍቲ**, **1189 ምዕራፋት**, **30 740 ፍቕድታት**

## ቅርጺ XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="ti">መጽሓፍ ቅዱስ (Tigrinya)</version>
	</descripion>
	<chapterviews>
		<chapter name="ምዕራፍ"/>
		<psalom name="ዳዊት"/>
	</chapterviews>
	<booknames>
		<book name="ዘፍጥረት" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">እግዚኣብሄር ብመጀመርታ ሰማይን ምድርን ፈጠረ።</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("tibible.xml")  # ፋይል XML ጽዓን
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # መጽሓፍ 1፣ ምዕራፍ 1፣ ፍቕዲ 1 ኣርኢ
```

## ካርታ ዓለም (110 ቋንቋታት)

![ካርታ ዓለም (110 ቋንቋታት)](../world_coverage_110.svg)

## ኩሎም 110 ቋንቋታት እቲ ፕሮጀክት (ብሃገር)

| # | ሃገር | ቋንቋ | ኮድ ቋንቋ | ተዛረብቲ | ምዕራፋት / ፍቕድታት | XML | ትርጉም |
|---:|---|---|---|---:|---:|---|---|
| 1 | ሃንጋሪ | [ሃንጋርኛ (Magyar)](../hu/README.md) | `hu` | ~13 ሚልዮን | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 2 | ሃይቲ | [ክርዮል ሃይትኛ (Kreyòl)](../ht/README.md) | `ht` | ~12 ሚልዮን | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 3 | ሊትዌንያ | [ሊትዌንኛ (Lietuvių)](../lt/README.md) | `lt` | ~3 ሚልዮን | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 4 | ላትቭያ | [ላትቭኛ (Latviešu)](../lv/README.md) | `lv` | ~1.8 ሚልዮን | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 5 | ላኦስ | [ላኦ (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 ሚልዮን | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 6 | ሚያንማር (በርማ) | [በርምኛ (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 ሚልዮን | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 7 | ማለዥያ, ብሩነይ, ሲንጋፖር | [ማላይኛ (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 ሚልዮን | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 8 | ማልታ | [ማልትኛ (Malti)](../mt/README.md) | `mt` | ~0.5 ሚልዮን | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 9 | ማዳጋስካር | [ማላጋሲ (Malagasy)](../mg/README.md) | `mg` | ~25 ሚልዮን | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 10 | ሞንጎልያ, ቻይና | [ሞንጎልኛ (Монгол)](../mn/README.md) | `mn` | ~6 ሚልዮን | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 11 | ሩማንያ, ሞልዶቫ | [ሩማንኛ (Română)](../ro/README.md) | `ro` | ~24 ሚልዮን | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 12 | ሩስያ | [Башҡортса](../ba/README.md) | `ba` | ~1.2 ሚልዮን | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 13 | ሩስያ | [ቸቸንይና (Нохчийн)](../ce/README.md) | `ce` | ~1.5 ሚልዮን | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 14 | ሩስያ, ቤላሩስ, ካዛኪስታን | [ሩስኛ (Русский)](../ru/README.md) | `ru` | ~255 ሚልዮን | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 15 | ሩስያ, ቤላሩስ, ዩክሬን, ሰርብያ | [ቤተ-ክርስትያን ስላቭኛ (Словѣ́ньскъ)](../cu/README.md) | `cu` | ቤተ-ክርስትያናዊ | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 16 | ሩስያ | [ታታር (Татарча)](../tt/README.md) | `tt` | ~5 ሚልዮን | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 17 | ሩስያ | [Чӑвашла](../cv/README.md) | `cv` | ~1 ሚልዮን | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 18 | ርዋንዳ, ኡጋንዳ, ደሞክራስያዊት ሪፓብሊክ ኮንጎ | [ኪንያርዋንዳ (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 ሚልዮን | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 19 | ሰሜን መቄዶንያ | [መቄዶንኛ (Македонски)](../mk/README.md) | `mk` | ~2 ሚልዮን | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 20 | ሰርብያ, ሞንተኔግሮ, ቦዝንያን ሄርዘጎቪናን | [ሰርብኛ (Српски)](../sr/README.md) | `sr` | ~9 ሚልዮን | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 21 | ስሎቫክያ | [ስሎቫክኛ (Slovenčina)](../sk/README.md) | `sk` | ~5.4 ሚልዮን | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 22 | ስሎቬንያ | [ስሎቬንኛ (Slovenščina)](../sl/README.md) | `sl` | ~2.5 ሚልዮን | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 23 | ስሪ ላንካ | [ሲንሃላ (සිංහල)](../si/README.md) | `si` | ~17 ሚልዮን | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 24 | ስጳኛ, ኣንዶራ | [ካታላን (Català)](../ca/README.md) | `ca` | ~10 ሚልዮን | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 25 | ስጳኛ, ሜክሲኮ, ኣርጀንቲና, ኮሎምብያ | [ስጳንኛ (Español)](../es/README.md) | `es` | ~560 ሚልዮን | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 26 | ስጳኛ, ፈረንሳ | [ባስክኛ (Euskara)](../eu/README.md) | `eu` | ~0.8 ሚልዮን | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 27 | ስጳኛ | [ጋሊሽያን (Galego)](../gl/README.md) | `gl` | ~2.4 ሚልዮን | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 28 | ሶማልያ, ኢትዮጵያ, ጅቡቲ | [ሶማሊ (Soomaali)](../so/README.md) | `so` | ~22 ሚልዮን | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 29 | ሶርያ, ዒራቕ, ሊባኖስ | [ܣܘܪܝܝܐ](../syr/README.md) | `syr` | ቤተ-ክርስትያናዊ | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 30 | ሽወደን, ፊንላንድ | [ስዊድንኛ (Svenska)](../sv/README.md) | `sv` | ~10.5 ሚልዮን | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 31 | ቡልጋርያ | [ቡልጋርኛ (Български)](../bg/README.md) | `bg` | ~8 ሚልዮን | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 32 | ባንግላደሽ, ህንዲ | [በንጋሊ (বাংলা)](../bn/README.md) | `bn` | ~270 ሚልዮን | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 33 | ቤላሩስ | [ቤላሩስኛ (Беларуская)](../be/README.md) | `be` | ~6 ሚልዮን | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 34 | ብሪጣንያ | [ዌልስኛ (Cymraeg)](../cy/README.md) | `cy` | ~0.9 ሚልዮን | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 35 | ብሪጣንያ | [ስኮትላንዳዊ ጋኤሊክኛ (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 ሚልዮን | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 36 | ብራዚል, ፖርቱጋል, ኣንጎላ, ሞዛምቢክ | [ፖርቱጊዝኛ (Português)](../pt/README.md) | `pt` | ~265 ሚልዮን | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 37 | ቦዝንያን ሄርዘጎቪናን | [ቦዝንኛ (Bosanski)](../bs/README.md) | `bs` | ~2.5 ሚልዮን | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 38 | ቬትናም | [ቬትናምኛ (Tiếng Việt)](../vi/README.md) | `vi` | ~86 ሚልዮን | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 39 | ቱርኪ, ዒራቕ, ኢራን, ሶርያ | [ኩርዲሽ (Kurdî)](../ku/README.md) | `ku` | ~30 ሚልዮን | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 40 | ቱርኪ, ቆጵሮስ | [ቱርክኛ (Türkçe)](../tr/README.md) | `tr` | ~88 ሚልዮን | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 41 | ቱርክመኒስታን | [ቱርክመንኛ (Türkmençe)](../tk/README.md) | `tk` | ~7 ሚልዮን | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 42 | ታንዛንያ, ኬንያ, ኡጋንዳ, ደሞክራስያዊት ሪፓብሊክ ኮንጎ | [ስዋሂሊ (Kiswahili)](../sw/README.md) | `sw` | ~100 ሚልዮን | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 43 | ታይላንድ | [ታይኛ (ไทย)](../th/README.md) | `th` | ~61 ሚልዮን | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 44 | ታጂኪስታን | [ታጂክኛ (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 ሚልዮን | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 45 | ቸክያ | [ቸክኛ (Čeština)](../cs/README.md) | `cs` | ~10.7 ሚልዮን | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 46 | ቻይና, ካዛኪስታን | [ኡይጉር (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 ሚልዮን | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 47 | ቻይና, ታይዋን, ሲንጋፖር | [ቻይንኛ (中文)](../zh/README.md) | `zh` | ~1 140 ሚልዮን | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 48 | ኒው ዚላንድ | [ማኦሪ (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 ሚልዮን | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 49 | ናይጀርያ, ኒጀር, ጋና | [ሃውሳ (Hausa)](../ha/README.md) | `ha` | ~75 ሚልዮን | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 50 | ናይጀርያ | [ኢግቦ (Igbo)](../ig/README.md) | `ig` | ~30 ሚልዮን | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 51 | ናይጀርያ, ቤኒን, ቶጎ | [ዮሩባ (Yorùbá)](../yo/README.md) | `yo` | ~45 ሚልዮን | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 52 | ኔዘርላንድ, ቤልጅዩም, ሱሪናም | [ዳች (Nederlands)](../du/README.md) | `du` | ~25 ሚልዮን | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 53 | ኔፓል, ህንዲ, ቡታን | [ኔፓሊ (नेपाली)](../ne/README.md) | `ne` | ~25 ሚልዮን | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 54 | ኖርወይ | [ኖርወይኛ (Norsk)](../no/README.md) | `no` | ~5.5 ሚልዮን | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 55 | ኡዝበኪስታን, ኣፍጋኒስታን | [ኡዝበክኛ (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 ሚልዮን | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 56 | ኢራን, ኣፍጋኒስታን | [ፋርስኛ (فارسی)](../fa/README.md) | `fa` | ~110 ሚልዮን | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 57 | ኢትዮጵያ, ኬንያ | [ኦሮሞ (Afaan Oromoo)](../om/README.md) | `om` | ~40 ሚልዮን | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 58 | ኢትዮጵያ | [ኣምሓርኛ (አማርኛ)](../am/README.md) | `am` | ~57 ሚልዮን | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 59 | ኢንዶነዥያ | [ኢንዶነዥኛ (Bahasa Indonesia)](../id/README.md) | `id` | ~200 ሚልዮን | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 60 | ኢንዶነዥያ | [ጃቫንኛ (Basa Jawa)](../jv/README.md) | `jv` | ~80 ሚልዮን | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 61 | ኢንዶነዥያ | [ሱንዳንኛ (Basa Sunda)](../su/README.md) | `su` | ~42 ሚልዮን | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 62 | ኢጣልያ, ስዊዘርላንድ | [ጥልያን (Italiano)](../it/README.md) | `it` | ~68 ሚልዮን | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 63 | ኣልባንያ, ኮሶቮ | [ኣልባንኛ (Shqip)](../sq/README.md) | `sq` | ~7.5 ሚልዮን | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 64 | ኣመሪካ, ብሪጣንያ, ካናዳ, ኣውስትራልያ | [እንግሊዝኛ (English)](../en/README.md) | `en` | ~1 500 ሚልዮን | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 65 | ኣርሜንያ | [ኣርሜንኛ (Հայերեն)](../hy/README.md) | `hy` | ~6 ሚልዮን | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 66 | ኣዘርባጃን | [ኣዘርባጃንኛ (Azərbaycan)](../az/README.md) | `az` | ~35 ሚልዮን | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 67 | ኣየርላንድ | [ኣየርላንድኛ (Gaeilge)](../ga/README.md) | `ga` | ~1.8 ሚልዮን | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 68 | ኣይስላንድ | [ኣይስላንድኛ (Íslenska)](../is/README.md) | `is` | ~0.38 ሚልዮን | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 69 | ኣፍጋኒስታን, ፓኪስታን | [ፓሽቶ (پښتو)](../ps/README.md) | `ps` | ~55 ሚልዮን | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 70 | ኤርትራ, ኢትዮጵያ | **▶ ትግርኛ** | `ti` | ~9 ሚልዮን | 1189 / 30 740 | [`tibible.xml`](./tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 71 | ኤስቶንያ | [ኤስቶንኛ (Eesti)](../et/README.md) | `et` | ~1.1 ሚልዮን | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 72 | እስራኤል | [እብራይስጢ (עברית)](../heb/README.md) | `heb` | ~9.5 ሚልዮን | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 73 | ከተማ ቫቲካን | [ላቲን (Latina)](../la/README.md) | `la` | ቤተ-ክርስትያናዊ | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 74 | ኪርጊዝስታን | [ኪርጊዝኛ (Кыргызча)](../ky/README.md) | `ky` | ~5 ሚልዮን | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 75 | ካምቦድያ | [ክመር (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 ሚልዮን | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 76 | ካዛኪስታን | [ካዛክ (Қазақша)](../kk/README.md) | `kk` | ~16 ሚልዮን | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 77 | ክሮኤሽያ, ቦዝንያን ሄርዘጎቪናን | [ክሮኤሽያን (Hrvatski)](../hr/README.md) | `hr` | ~5.5 ሚልዮን | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 78 | ዓለምለኻዊ | [ኤስፐራንቶ (Esperanto)](../eo/README.md) | `eo` | ~2 ሚልዮን | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 79 | ዚምባብዌ, ሞዛምቢክ | [ሾና (chiShona)](../sn/README.md) | `sn` | ~14 ሚልዮን | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 80 | ዩክሬን | [ዩክረይንኛ (Українська)](../uk/README.md) | `uk` | ~35 ሚልዮን | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 81 | ደሞክራስያዊት ሪፓብሊክ ኮንጎ, ኮንጎ | [ሊንጋላ (Lingála)](../ln/README.md) | `ln` | ~40 ሚልዮን | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 82 | ደቡብ ኣፍሪቃ, ናሚብያ | [ኣፍሪካንስ (Afrikaans)](../af/README.md) | `af` | ~17 ሚልዮን | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 83 | ደቡብ ኣፍሪቃ | [ኮሳ (isiXhosa)](../xh/README.md) | `xh` | ~20 ሚልዮን | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 84 | ደቡብ ኣፍሪቃ | [ዙሉ (isiZulu)](../zu/README.md) | `zu` | ~28 ሚልዮን | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 85 | ደቡብ ኮርያ, ሰሜን ኮርያ | [ኮርይኛ (한국어)](../ko/README.md) | `ko` | ~82 ሚልዮን | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 86 | ደንማርክ, ግሪንላንድ | [ዳኒሽ (Dansk)](../da/README.md) | `da` | ~6 ሚልዮን | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 87 | ጀርመን, ኦስትርያ, ስዊዘርላንድ | [ጀርመን (Deutsch)](../de/README.md) | `de` | ~130 ሚልዮን | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 88 | ጃፓን | [ጃፓንኛ (日本語)](../jap/README.md) | `jap` | ~125 ሚልዮን | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 89 | ጆርጅያ | [ጆርጅያንኛ (ქართული)](../ka/README.md) | `ka` | ~4 ሚልዮን | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 90 | ግሪኽ, ቆጵሮስ | [ግሪኽኛ (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 ሚልዮን | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 91 | ግብጺ, ስዑዲ ዓረብ, ዒራቕ, ሞሮኮ | [ዓረብ (العربية)](../ara/README.md) | `ara` | ~380 ሚልዮን | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 92 | ፈረንሳ, ቤልጅዩም, ስዊዘርላንድ, ካናዳ | [ፈረንሳይኛ (Français)](../fr/README.md) | `fr` | ~310 ሚልዮን | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 93 | ፊሊፒንስ | [ሰብዋኖ (Cebuano)](../ceb/README.md) | `ceb` | ~25 ሚልዮን | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 94 | ፊሊፒንስ | [ፊሊፒንኛ (Tagalog)](../tl/README.md) | `tl` | ~83 ሚልዮን | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 95 | ፊንላንድ | [ፊንላንድኛ (Suomi)](../fi/README.md) | `fi` | ~5.5 ሚልዮን | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 96 | ፓራጓይ, ኣርጀንቲና | [ጓራኒ (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 ሚልዮን | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 97 | ፓኪስታን, ህንዲ | [ኡርዱ (اردو)](../ur/README.md) | `ur` | ~230 ሚልዮን | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 98 | ፓኪስታን, ህንዲ | [ሲንድሂ (سنڌي)](../sd/README.md) | `sd` | ~35 ሚልዮን | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 99 | ፓኪስታን, ህንዲ | [ፑንጃቢ (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 ሚልዮን | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 100 | ፔሩ, ቦሊቭያ, ኤኳዶር | [ቀችዋ (Runasimi)](../qu/README.md) | `qu` | ~8 ሚልዮን | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 101 | ፖላንድ | [ፖሊሽ (Polski)](../pl/README.md) | `pl` | ~40 ሚልዮን | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 102 | ህንዲ | [ማራቲ (मराठी)](../mr/README.md) | `mr` | ~95 ሚልዮን | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | ህንዲ | [ሂንዲ (हिन्दी)](../hin/README.md) | `hin` | ~610 ሚልዮን | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | ህንዲ | [ኣሳሜዝኛ (অসমীয়া)](../as/README.md) | `as` | ~15 ሚልዮን | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | ህንዲ | [ጉጃራቲ (ગુજરાતી)](../gu/README.md) | `gu` | ~60 ሚልዮን | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | ህንዲ | [ኦድያ (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 ሚልዮን | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | ህንዲ, ስሪ ላንካ, ሲንጋፖር | [ታሚል (தமிழ்)](../tam/README.md) | `tam` | ~85 ሚልዮን | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | ህንዲ | [ተሉጉ (తెలుగు)](../te/README.md) | `te` | ~95 ሚልዮን | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | ህንዲ | [ካንናዳ (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 ሚልዮን | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | ህንዲ | [ማላያላም (മലയാളം)](../ml/README.md) | `ml` | ~38 ሚልዮን | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
