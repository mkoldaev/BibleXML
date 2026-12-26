# תנ"ך והברית החדשה — עברית (`heb`)

- **קוד שפה**: `heb`
- **קובץ XML**: [`hebbible.xml`](./hebbible.xml) (4.53 MB)
- **מדינות**: ישראל
- **דוברים**: ~9.5 מיליון
- **תרגום**: Masoretic OT + NT
- **תוכן**: **66 ספרים**, **1189 פרקים**, **31 102 פסוקים**

## פורמט XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="heb">תנ"ך והברית החדשה — Masoretic OT + NT</version>
	</descripion>
	<chapterviews>
		<chapter name="פרק"/>
		<psalom name="תהילים"/>
	</chapterviews>
	<booknames>
		<book name="בראשית" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">בראשית ברא אלהים את השמים ואת הארץ׃</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("hebbible.xml")  # טעינת קובץ ה-XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # הדפסת ספר 1, פרק 1, פסוק 1
```

## מפת כיסוי עולמית (110 שפות)

![מפת כיסוי עולמית (110 שפות)](../world_coverage_110.svg)

## כל 110 השפות בפרויקט (מקובצות לפי מדינה)

| # | מדינה | שפה | קוד שפה | דוברים | פרקים / פסוקים | XML | תרגום |
|---:|---|---|---|---:|---:|---|---|
| 1 | אוזבקיסטן, אפגניסטן | [אוזבקית (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 מיליון | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 2 | אוקראינה | [אוקראינית (Українська)](../uk/README.md) | `uk` | ~35 מיליון | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 3 | אזרבייג׳ן | [אזרית (Azərbaycan)](../az/README.md) | `az` | ~35 מיליון | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 4 | איטליה, שווייץ | [איטלקית (Italiano)](../it/README.md) | `it` | ~68 מיליון | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 5 | אינדונזיה | [אינדונזית (Bahasa Indonesia)](../id/README.md) | `id` | ~200 מיליון | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 6 | אינדונזיה | [יאוואית (Basa Jawa)](../jv/README.md) | `jv` | ~80 מיליון | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 7 | אינדונזיה | [סונדנזית (Basa Sunda)](../su/README.md) | `su` | ~42 מיליון | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 8 | איסלנד | [איסלנדית (Íslenska)](../is/README.md) | `is` | ~0.38 מיליון | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 9 | איראן, אפגניסטן | [פרסית (فارسی)](../fa/README.md) | `fa` | ~110 מיליון | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 10 | אירלנד | [אירית (Gaeilge)](../ga/README.md) | `ga` | ~1.8 מיליון | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 11 | אלבניה, קוסובו | [אלבנית (Shqip)](../sq/README.md) | `sq` | ~7.5 מיליון | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 12 | אסטוניה | [אסטונית (Eesti)](../et/README.md) | `et` | ~1.1 מיליון | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 13 | אפגניסטן, פקיסטן | [פאשטו (پښتو)](../ps/README.md) | `ps` | ~55 מיליון | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 14 | אריתריאה, אתיופיה | [תיגרינית (ትግርኛ)](../ti/README.md) | `ti` | ~9 מיליון | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 15 | ארמניה | [ארמנית (Հայերեն)](../hy/README.md) | `hy` | ~6 מיליון | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 16 | ארצות הברית, בריטניה, קנדה, אוסטרליה | [אנגלית (English)](../en/README.md) | `en` | ~1 500 מיליון | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 17 | אתיופיה, קניה | [אורומו (Afaan Oromoo)](../om/README.md) | `om` | ~40 מיליון | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 18 | אתיופיה | [אמהרית (አማርኛ)](../am/README.md) | `am` | ~57 מיליון | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 19 | בולגריה | [בולגרית (Български)](../bg/README.md) | `bg` | ~8 מיליון | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 20 | בוסניה והרצגובינה | [בוסנית (Bosanski)](../bs/README.md) | `bs` | ~2.5 מיליון | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 21 | בינלאומי | [אספרנטו (Esperanto)](../eo/README.md) | `eo` | ~2 מיליון | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 22 | בלארוס | [בלארוסית (Беларуская)](../be/README.md) | `be` | ~6 מיליון | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 23 | בנגלדש, הודו | [בנגלית (বাংলা)](../bn/README.md) | `bn` | ~270 מיליון | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 24 | ברזיל, פורטוגל, אנגולה, מוזמביק | [פורטוגזית (Português)](../pt/README.md) | `pt` | ~265 מיליון | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 25 | בריטניה | [וולשית (Cymraeg)](../cy/README.md) | `cy` | ~0.9 מיליון | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 26 | בריטניה | [גאלית סקוטית (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 מיליון | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 27 | גאורגיה | [גאורגית (ქართული)](../ka/README.md) | `ka` | ~4 מיליון | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 28 | גרמניה, אוסטריה, שווייץ | [גרמנית (Deutsch)](../de/README.md) | `de` | ~130 מיליון | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 29 | דנמרק, גרינלנד | [דנית (Dansk)](../da/README.md) | `da` | ~6 מיליון | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 30 | דרום אפריקה, נמיביה | [אפריקאנס (Afrikaans)](../af/README.md) | `af` | ~17 מיליון | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 31 | דרום אפריקה | [קוסה (isiXhosa)](../xh/README.md) | `xh` | ~20 מיליון | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 32 | דרום אפריקה | [זולו (isiZulu)](../zu/README.md) | `zu` | ~28 מיליון | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 33 | האיטי | [קריאולית (האיטי) (Kreyòl)](../ht/README.md) | `ht` | ~12 מיליון | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 34 | הוותיקן | [לטינית (Latina)](../la/README.md) | `la` | ליטורגית | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 35 | הולנד, בלגיה, סורינאם | [הולנדית (Nederlands)](../du/README.md) | `du` | ~25 מיליון | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 36 | הונגריה | [הונגרית (Magyar)](../hu/README.md) | `hu` | ~13 מיליון | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 37 | הפיליפינים | [סבואנו (Cebuano)](../ceb/README.md) | `ceb` | ~25 מיליון | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 38 | הפיליפינים | [פיליפינית (Tagalog)](../tl/README.md) | `tl` | ~83 מיליון | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 39 | וייטנאם | [וייטנאמית (Tiếng Việt)](../vi/README.md) | `vi` | ~86 מיליון | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 40 | זימבבואה, מוזמביק | [שונה (chiShona)](../sn/README.md) | `sn` | ~14 מיליון | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 41 | טג׳יקיסטן | [טג׳יקית (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 מיליון | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 42 | טורקיה, עיראק, איראן, סוריה | [כורדית (Kurdî)](../ku/README.md) | `ku` | ~30 מיליון | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 43 | טורקיה, קפריסין | [טורקית (Türkçe)](../tr/README.md) | `tr` | ~88 מיליון | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 44 | טורקמניסטן | [טורקמנית (Türkmençe)](../tk/README.md) | `tk` | ~7 מיליון | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 45 | טנזניה, קניה, אוגנדה, קונגו - קינשאסה | [סווהילי (Kiswahili)](../sw/README.md) | `sw` | ~100 מיליון | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 46 | יוון, קפריסין | [יוונית (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 מיליון | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 47 | יפן | [יפנית (日本語)](../jap/README.md) | `jap` | ~125 מיליון | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 48 | ישראל | **▶ עברית** | `heb` | ~9.5 מיליון | 1189 / 31 102 | [`hebbible.xml`](./hebbible.xml) | Masoretic OT + NT |
| 49 | לאוס | [לאו (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 מיליון | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 50 | לטביה | [לטבית (Latviešu)](../lv/README.md) | `lv` | ~1.8 מיליון | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 51 | ליטא | [ליטאית (Lietuvių)](../lt/README.md) | `lt` | ~3 מיליון | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 52 | מדגסקר | [מלגשית (Malagasy)](../mg/README.md) | `mg` | ~25 מיליון | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 53 | מונגוליה, סין | [מונגולית (Монгол)](../mn/README.md) | `mn` | ~6 מיליון | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 54 | מיאנמר (בורמה) | [בורמזית (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 מיליון | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 55 | מלזיה, ברוניי, סינגפור | [מלאית (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 מיליון | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 56 | מלטה | [מלטית (Malti)](../mt/README.md) | `mt` | ~0.5 מיליון | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 57 | מצרים, ערב הסעודית, עיראק, מרוקו | [ערבית (العربية)](../ara/README.md) | `ara` | ~380 מיליון | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 58 | מקדוניה הצפונית | [מקדונית (Македонски)](../mk/README.md) | `mk` | ~2 מיליון | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 59 | נורווגיה | [נורווגית (Norsk)](../no/README.md) | `no` | ~5.5 מיליון | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 60 | ניגריה, ניז׳ר, גאנה | [האוסה (Hausa)](../ha/README.md) | `ha` | ~75 מיליון | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 61 | ניגריה | [איגבו (Igbo)](../ig/README.md) | `ig` | ~30 מיליון | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 62 | ניגריה, בנין, טוגו | [יורובה (Yorùbá)](../yo/README.md) | `yo` | ~45 מיליון | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 63 | ניו זילנד | [מאורית (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 מיליון | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 64 | נפאל, הודו, בהוטן | [נפאלית (नेपाली)](../ne/README.md) | `ne` | ~25 מיליון | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 65 | סומליה, אתיופיה, ג׳יבוטי | [סומלית (Soomaali)](../so/README.md) | `so` | ~22 מיליון | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 66 | סוריה, עיראק, לבנון | [סורית (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | ליטורגית | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 67 | סין, קזחסטן | [אויגורית (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 מיליון | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 68 | סין, טייוואן, סינגפור | [סינית (中文)](../zh/README.md) | `zh` | ~1 140 מיליון | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 69 | סלובניה | [סלובנית (Slovenščina)](../sl/README.md) | `sl` | ~2.5 מיליון | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 70 | סלובקיה | [סלובקית (Slovenčina)](../sk/README.md) | `sk` | ~5.4 מיליון | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 71 | ספרד, אנדורה | [קטלאנית (Català)](../ca/README.md) | `ca` | ~10 מיליון | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 72 | ספרד, מקסיקו, ארגנטינה, קולומביה | [ספרדית (Español)](../es/README.md) | `es` | ~560 מיליון | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 73 | ספרד, צרפת | [בסקית (Euskara)](../eu/README.md) | `eu` | ~0.8 מיליון | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 74 | ספרד | [גליציאנית (Galego)](../gl/README.md) | `gl` | ~2.4 מיליון | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 75 | סרביה, מונטנגרו, בוסניה והרצגובינה | [סרבית (Српски)](../sr/README.md) | `sr` | ~9 מיליון | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 76 | סרי לנקה | [סינהלה (සිංහල)](../si/README.md) | `si` | ~17 מיליון | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 77 | פולין | [פולנית (Polski)](../pl/README.md) | `pl` | ~40 מיליון | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 78 | פינלנד | [פינית (Suomi)](../fi/README.md) | `fi` | ~5.5 מיליון | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 79 | פקיסטן, הודו | [אורדו (اردو)](../ur/README.md) | `ur` | ~230 מיליון | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 80 | פקיסטן, הודו | [סינדהית (سنڌي)](../sd/README.md) | `sd` | ~35 מיליון | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 81 | פקיסטן, הודו | [פנג׳אבי (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 מיליון | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 82 | פרגוואי, ארגנטינה | [גוארני (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 מיליון | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 83 | פרו, בוליביה, אקוודור | [קצ׳ואה (Runasimi)](../qu/README.md) | `qu` | ~8 מיליון | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 84 | צרפת, בלגיה, שווייץ, קנדה | [צרפתית (Français)](../fr/README.md) | `fr` | ~310 מיליון | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 85 | צ׳כיה | [צ׳כית (Čeština)](../cs/README.md) | `cs` | ~10.7 מיליון | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 86 | קונגו - קינשאסה, קונגו - ברזאויל | [לינגלה (Lingála)](../ln/README.md) | `ln` | ~40 מיליון | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 87 | קוריאה הדרומית, קוריאה הצפונית | [קוריאנית (한국어)](../ko/README.md) | `ko` | ~82 מיליון | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 88 | קזחסטן | [קזחית (Қазақша)](../kk/README.md) | `kk` | ~16 מיליון | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 89 | קירגיזסטן | [קירגיזית (Кыргызча)](../ky/README.md) | `ky` | ~5 מיליון | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 90 | קמבודיה | [חמרית (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 מיליון | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 91 | קרואטיה, בוסניה והרצגובינה | [קרואטית (Hrvatski)](../hr/README.md) | `hr` | ~5.5 מיליון | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 92 | רואנדה, אוגנדה, קונגו - קינשאסה | [קנירואנדית (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 מיליון | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 93 | רומניה, מולדובה | [רומנית (Română)](../ro/README.md) | `ro` | ~24 מיליון | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 94 | רוסיה | [בשקירית (Башҡортса)](../ba/README.md) | `ba` | ~1.2 מיליון | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 95 | רוסיה | [צ׳צ׳נית (Нохчийн)](../ce/README.md) | `ce` | ~1.5 מיליון | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 96 | רוסיה, בלארוס, קזחסטן | [רוסית (Русский)](../ru/README.md) | `ru` | ~255 מיליון | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 97 | רוסיה, בלארוס, אוקראינה, סרביה | [סלאבית כנסייתית עתיקה (Словѣ́ньскъ)](../cu/README.md) | `cu` | ליטורגית | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 98 | רוסיה | [טטרית (Татарча)](../tt/README.md) | `tt` | ~5 מיליון | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 99 | רוסיה | [צ׳ובאש (Чӑвашла)](../cv/README.md) | `cv` | ~1 מיליון | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 100 | שוודיה, פינלנד | [שוודית (Svenska)](../sv/README.md) | `sv` | ~10.5 מיליון | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 101 | תאילנד | [תאית (ไทย)](../th/README.md) | `th` | ~61 מיליון | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 102 | הודו | [מראטהי (मराठी)](../mr/README.md) | `mr` | ~95 מיליון | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | הודו | [הינדי (हिन्दी)](../hin/README.md) | `hin` | ~610 מיליון | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | הודו | [אסאמית (অসমীয়া)](../as/README.md) | `as` | ~15 מיליון | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | הודו | [גוג׳ארטי (ગુજરાતી)](../gu/README.md) | `gu` | ~60 מיליון | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | הודו | [אורייה (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 מיליון | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | הודו, סרי לנקה, סינגפור | [טמילית (தமிழ்)](../tam/README.md) | `tam` | ~85 מיליון | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | הודו | [טלוגו (తెలుగు)](../te/README.md) | `te` | ~95 מיליון | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | הודו | [קנאדה (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 מיליון | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | הודו | [מליאלאם (മലയാളം)](../ml/README.md) | `ml` | ~38 מיליון | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
