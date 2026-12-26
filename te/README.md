# పరిశుద్ధ గ్రంథం — తెలుగు (`te`)

- **భాషా కోడ్**: `te`
- **XML ఫైల్**: [`tebible.xml`](./tebible.xml) (10.67 MB)
- **దేశాలు**: భారతదేశం
- **మాట్లాడేవారు**: ~95 మిలియన్
- **అనువాదం**: Telugu OV (BSI)
- **వివరాలు**: **66 పుస్తకాలు**, **1189 అధ్యాయాలు**, **31 100 వచనాలు**

## XML ఫార్మాట్ (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="te">పరిశుద్ధ గ్రంథం — Telugu OV (BSI)</version>
	</descripion>
	<chapterviews>
		<chapter name="అధ్యాయము"/>
		<psalom name="కీర్తనలు"/>
	</chapterviews>
	<booknames>
		<book name="ఆది" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">ఆదియందు దేవుడు భూమ్యాకాశములను సృజించెను.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("tebible.xml")  # XML ఫైల్‌ను లోడ్ చేయండి
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # పుస్తకం 1, అధ్యాయం 1, వచనం 1 చూపించు
```

## ప్రపంచ కవరేజ్ మ్యాప్ (110 భాషలు)

![ప్రపంచ కవరేజ్ మ్యాప్ (110 భాషలు)](../world_coverage_110.svg)

## ప్రాజెక్ట్‌లోని మొత్తం 110 భాషలు (దేశాల వారీగా)

| # | దేశం | భాష | భాషా కోడ్ | మాట్లాడేవారు | అధ్యాయాలు / వచనాలు | XML | అనువాదం |
|---:|---|---|---|---:|---:|---|---|
| 1 | అంతర్జాతీయ | [ఎస్పెరాంటో (Esperanto)](../eo/README.md) | `eo` | ~2 మిలియన్ | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 2 | అజర్బైజాన్ | [అజర్బైజాని (Azərbaycan)](../az/README.md) | `az` | ~35 మిలియన్ | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 3 | అల్బేనియా, కొసోవో | [అల్బేనియన్ (Shqip)](../sq/README.md) | `sq` | ~7.5 మిలియన్ | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 4 | ఆఫ్ఘనిస్తాన్, పాకిస్తాన్ | [పాష్టో (پښتو)](../ps/README.md) | `ps` | ~55 మిలియన్ | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 5 | ఆర్మేనియా | [ఆర్మేనియన్ (Հայերեն)](../hy/README.md) | `hy` | ~6 మిలియన్ | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 6 | ఇండోనేషియా | [ఇండోనేషియన్ (Bahasa Indonesia)](../id/README.md) | `id` | ~200 మిలియన్ | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 7 | ఇండోనేషియా | [జావనీస్ (Basa Jawa)](../jv/README.md) | `jv` | ~80 మిలియన్ | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 8 | ఇండోనేషియా | [సండానీస్ (Basa Sunda)](../su/README.md) | `su` | ~42 మిలియన్ | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 9 | ఇజ్రాయెల్ | [హిబ్రూ (עברית)](../heb/README.md) | `heb` | ~9.5 మిలియన్ | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 10 | ఇటలీ, స్విట్జర్లాండ్ | [ఇటాలియన్ (Italiano)](../it/README.md) | `it` | ~68 మిలియన్ | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 11 | ఇథియోపియా, కెన్యా | [ఒరోమో (Afaan Oromoo)](../om/README.md) | `om` | ~40 మిలియన్ | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 12 | ఇథియోపియా | [అమ్హారిక్ (አማርኛ)](../am/README.md) | `am` | ~57 మిలియన్ | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 13 | ఇరాన్, ఆఫ్ఘనిస్తాన్ | [పర్షియన్ (فارسی)](../fa/README.md) | `fa` | ~110 మిలియన్ | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 14 | ఈజిప్ట్, సౌదీ అరేబియా, ఇరాక్, మొరాకో | [అరబిక్ (العربية)](../ara/README.md) | `ara` | ~380 మిలియన్ | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 15 | ఉక్రెయిన్ | [ఉక్రెయినియన్ (Українська)](../uk/README.md) | `uk` | ~35 మిలియన్ | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 16 | ఉజ్బెకిస్తాన్, ఆఫ్ఘనిస్తాన్ | [ఉజ్బెక్ (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 మిలియన్ | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 17 | ఉత్తర మాసిడోనియా | [మాసిడోనియన్ (Македонски)](../mk/README.md) | `mk` | ~2 మిలియన్ | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 18 | ఎరిట్రియా, ఇథియోపియా | [టిగ్రిన్యా (ትግርኛ)](../ti/README.md) | `ti` | ~9 మిలియన్ | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 19 | ఎస్టోనియా | [ఎస్టోనియన్ (Eesti)](../et/README.md) | `et` | ~1.1 మిలియన్ | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 20 | ఐర్లాండ్ | [ఐరిష్ (Gaeilge)](../ga/README.md) | `ga` | ~1.8 మిలియన్ | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 21 | ఐస్లాండ్ | [ఐస్లాండిక్ (Íslenska)](../is/README.md) | `is` | ~0.38 మిలియన్ | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 22 | కంబోడియా | [ఖ్మేర్ (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 మిలియన్ | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 23 | కజకిస్తాన్ | [కజఖ్ (Қазақша)](../kk/README.md) | `kk` | ~16 మిలియన్ | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 24 | కాంగో- కిన్షాసా, కాంగో- బ్రాజావిల్లి | [లింగాల (Lingála)](../ln/README.md) | `ln` | ~40 మిలియన్ | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 25 | కిర్గిజిస్తాన్ | [కిర్గిజ్ (Кыргызча)](../ky/README.md) | `ky` | ~5 మిలియన్ | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 26 | క్రొయేషియా, బోస్నియా మరియు హెర్జిగోవినా | [క్రొయేషియన్ (Hrvatski)](../hr/README.md) | `hr` | ~5.5 మిలియన్ | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 27 | గ్రీస్, సైప్రస్ | [గ్రీక్ (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 మిలియన్ | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 28 | చెకియా | [చెక్ (Čeština)](../cs/README.md) | `cs` | ~10.7 మిలియన్ | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 29 | చైనా, కజకిస్తాన్ | [ఉయ్‌ఘర్ (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 మిలియన్ | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 30 | చైనా, తైవాన్, సింగపూర్ | [చైనీస్ (中文)](../zh/README.md) | `zh` | ~1 140 మిలియన్ | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 31 | జపాన్ | [జపనీస్ (日本語)](../jap/README.md) | `jap` | ~125 మిలియన్ | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 32 | జర్మనీ, ఆస్ట్రియా, స్విట్జర్లాండ్ | [జర్మన్ (Deutsch)](../de/README.md) | `de` | ~130 మిలియన్ | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 33 | జార్జియా | [జార్జియన్ (ქართული)](../ka/README.md) | `ka` | ~4 మిలియన్ | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 34 | జింబాబ్వే, మొజాంబిక్ | [షోన (chiShona)](../sn/README.md) | `sn` | ~14 మిలియన్ | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 35 | టర్కీ, ఇరాక్, ఇరాన్, సిరియా | [కుర్దిష్ (Kurdî)](../ku/README.md) | `ku` | ~30 మిలియన్ | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 36 | టర్కీ, సైప్రస్ | [టర్కిష్ (Türkçe)](../tr/README.md) | `tr` | ~88 మిలియన్ | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 37 | టర్క్‌మెనిస్తాన్ | [తుర్క్‌మెన్ (Türkmençe)](../tk/README.md) | `tk` | ~7 మిలియన్ | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 38 | టాంజానియా, కెన్యా, ఉగాండా, కాంగో- కిన్షాసా | [స్వాహిలి (Kiswahili)](../sw/README.md) | `sw` | ~100 మిలియన్ | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 39 | డెన్మార్క్, గ్రీన్‌ల్యాండ్ | [డానిష్ (Dansk)](../da/README.md) | `da` | ~6 మిలియన్ | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 40 | తజికిస్తాన్ | [తజిక్ (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 మిలియన్ | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 41 | థాయిలాండ్ | [థాయ్ (ไทย)](../th/README.md) | `th` | ~61 మిలియన్ | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 42 | దక్షిణ ఆఫ్రికా, నమీబియా | [ఆఫ్రికాన్స్ (Afrikaans)](../af/README.md) | `af` | ~17 మిలియన్ | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 43 | దక్షిణ ఆఫ్రికా | [షోసా (isiXhosa)](../xh/README.md) | `xh` | ~20 మిలియన్ | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 44 | దక్షిణ ఆఫ్రికా | [జూలూ (isiZulu)](../zu/README.md) | `zu` | ~28 మిలియన్ | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 45 | దక్షిణ కొరియా, ఉత్తర కొరియా | [కొరియన్ (한국어)](../ko/README.md) | `ko` | ~82 మిలియన్ | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 46 | నార్వే | [నార్వేజియన్ (Norsk)](../no/README.md) | `no` | ~5.5 మిలియన్ | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 47 | నెదర్లాండ్స్, బెల్జియం, సూరినామ్ | [డచ్ (Nederlands)](../du/README.md) | `du` | ~25 మిలియన్ | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 48 | నేపాల్, భారతదేశం, భూటాన్ | [నేపాలి (नेपाली)](../ne/README.md) | `ne` | ~25 మిలియన్ | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 49 | నైజీరియా, నైజర్, ఘనా | [హౌసా (Hausa)](../ha/README.md) | `ha` | ~75 మిలియన్ | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 50 | నైజీరియా | [ఇగ్బో (Igbo)](../ig/README.md) | `ig` | ~30 మిలియన్ | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 51 | నైజీరియా, బెనిన్, టోగో | [యోరుబా (Yorùbá)](../yo/README.md) | `yo` | ~45 మిలియన్ | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 52 | న్యూజిలాండ్ | [మావొరీ (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 మిలియన్ | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 53 | పరాగ్వే, అర్జెంటీనా | [గ్వారనీ (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 మిలియన్ | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 54 | పాకిస్తాన్, భారతదేశం | [ఉర్దూ (اردو)](../ur/README.md) | `ur` | ~230 మిలియన్ | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 55 | పాకిస్తాన్, భారతదేశం | [సింధీ (سنڌي)](../sd/README.md) | `sd` | ~35 మిలియన్ | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 56 | పాకిస్తాన్, భారతదేశం | [పంజాబీ (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 మిలియన్ | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 57 | పెరూ, బొలీవియా, ఈక్వడార్ | [కెచువా (Runasimi)](../qu/README.md) | `qu` | ~8 మిలియన్ | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 58 | పోలాండ్ | [పోలిష్ (Polski)](../pl/README.md) | `pl` | ~40 మిలియన్ | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 59 | ఫిన్లాండ్ | [ఫిన్నిష్ (Suomi)](../fi/README.md) | `fi` | ~5.5 మిలియన్ | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 60 | ఫిలిప్పైన్స్ | [సెబువానో (Cebuano)](../ceb/README.md) | `ceb` | ~25 మిలియన్ | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 61 | ఫిలిప్పైన్స్ | [ఫిలిపినో (Tagalog)](../tl/README.md) | `tl` | ~83 మిలియన్ | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 62 | ఫ్రాన్స్‌, బెల్జియం, స్విట్జర్లాండ్, కెనడా | [ఫ్రెంచ్ (Français)](../fr/README.md) | `fr` | ~310 మిలియన్ | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 63 | బంగ్లాదేశ్, భారతదేశం | [బంగ్లా (বাংলা)](../bn/README.md) | `bn` | ~270 మిలియన్ | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 64 | బల్గేరియా | [బల్గేరియన్ (Български)](../bg/README.md) | `bg` | ~8 మిలియన్ | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 65 | బెలారస్ | [బెలారుషియన్ (Беларуская)](../be/README.md) | `be` | ~6 మిలియన్ | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 66 | బోస్నియా మరియు హెర్జిగోవినా | [బోస్నియన్ (Bosanski)](../bs/README.md) | `bs` | ~2.5 మిలియన్ | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 67 | బ్రెజిల్, పోర్చుగల్, అంగోలా, మొజాంబిక్ | [పోర్చుగీస్ (Português)](../pt/README.md) | `pt` | ~265 మిలియన్ | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 68 | మంగోలియా, చైనా | [మంగోలియన్ (Монгол)](../mn/README.md) | `mn` | ~6 మిలియన్ | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 69 | మడగాస్కర్ | [మలగాసి (Malagasy)](../mg/README.md) | `mg` | ~25 మిలియన్ | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 70 | మయన్మార్ | [బర్మీస్ (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 మిలియన్ | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 71 | మలేషియా, బ్రూనే, సింగపూర్ | [మలయ్ (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 మిలియన్ | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 72 | మాల్టా | [మాల్టీస్ (Malti)](../mt/README.md) | `mt` | ~0.5 మిలియన్ | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 73 | యునైటెడ్ కింగ్‌డమ్ | [వెల్ష్ (Cymraeg)](../cy/README.md) | `cy` | ~0.9 మిలియన్ | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 74 | యునైటెడ్ కింగ్‌డమ్ | [స్కాటిష్ గేలిక్ (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 మిలియన్ | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 75 | యునైటెడ్ స్టేట్స్, యునైటెడ్ కింగ్‌డమ్, కెనడా, ఆస్ట్రేలియా | [ఇంగ్లీష్ (English)](../en/README.md) | `en` | ~1 500 మిలియన్ | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 76 | రష్యా | [బాష్కిర్ (Башҡортса)](../ba/README.md) | `ba` | ~1.2 మిలియన్ | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 77 | రష్యా | [చెచెన్ (Нохчийн)](../ce/README.md) | `ce` | ~1.5 మిలియన్ | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 78 | రష్యా, బెలారస్, కజకిస్తాన్ | [రష్యన్ (Русский)](../ru/README.md) | `ru` | ~255 మిలియన్ | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 79 | రష్యా, బెలారస్, ఉక్రెయిన్, సెర్బియా | [చర్చ్ స్లావిక్ (Словѣ́ньскъ)](../cu/README.md) | `cu` | మతపరమైన | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 80 | రష్యా | [టాటర్ (Татарча)](../tt/README.md) | `tt` | ~5 మిలియన్ | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 81 | రష్యా | [చువాష్ (Чӑвашла)](../cv/README.md) | `cv` | ~1 మిలియన్ | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 82 | రువాండా, ఉగాండా, కాంగో- కిన్షాసా | [కిన్యర్వాండా (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 మిలియన్ | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 83 | రోమేనియా, మోల్డోవా | [రోమేనియన్ (Română)](../ro/README.md) | `ro` | ~24 మిలియన్ | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 84 | లాత్వియా | [లాట్వియన్ (Latviešu)](../lv/README.md) | `lv` | ~1.8 మిలియన్ | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 85 | లావోస్ | [లావో (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 మిలియన్ | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 86 | లిథువేనియా | [లిథువేనియన్ (Lietuvių)](../lt/README.md) | `lt` | ~3 మిలియన్ | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 87 | వాటికన్ నగరం | [లాటిన్ (Latina)](../la/README.md) | `la` | మతపరమైన | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 88 | వియత్నాం | [వియత్నామీస్ (Tiếng Việt)](../vi/README.md) | `vi` | ~86 మిలియన్ | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 89 | శ్రీలంక | [సింహళం (සිංහල)](../si/README.md) | `si` | ~17 మిలియన్ | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 90 | సిరియా, ఇరాక్, లెబనాన్ | [సిరియాక్ (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | మతపరమైన | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 91 | సెర్బియా, మాంటెనెగ్రో, బోస్నియా మరియు హెర్జిగోవినా | [సెర్బియన్ (Српски)](../sr/README.md) | `sr` | ~9 మిలియన్ | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 92 | సోమాలియా, ఇథియోపియా, జిబౌటి | [సోమాలి (Soomaali)](../so/README.md) | `so` | ~22 మిలియన్ | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 93 | స్పెయిన్, ఆండోరా | [కాటలాన్ (Català)](../ca/README.md) | `ca` | ~10 మిలియన్ | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 94 | స్పెయిన్, మెక్సికో, అర్జెంటీనా, కొలంబియా | [స్పానిష్ (Español)](../es/README.md) | `es` | ~560 మిలియన్ | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 95 | స్పెయిన్, ఫ్రాన్స్‌ | [బాస్క్యూ (Euskara)](../eu/README.md) | `eu` | ~0.8 మిలియన్ | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 96 | స్పెయిన్ | [గాలిషియన్ (Galego)](../gl/README.md) | `gl` | ~2.4 మిలియన్ | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 97 | స్లొవేకియా | [స్లోవక్ (Slovenčina)](../sk/README.md) | `sk` | ~5.4 మిలియన్ | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 98 | స్లోవేనియా | [స్లోవేనియన్ (Slovenščina)](../sl/README.md) | `sl` | ~2.5 మిలియన్ | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 99 | స్వీడన్, ఫిన్లాండ్ | [స్వీడిష్ (Svenska)](../sv/README.md) | `sv` | ~10.5 మిలియన్ | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 100 | హంగేరీ | [హంగేరియన్ (Magyar)](../hu/README.md) | `hu` | ~13 మిలియన్ | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 101 | హైటి | [హైటియన్ క్రియోల్ (Kreyòl)](../ht/README.md) | `ht` | ~12 మిలియన్ | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 102 | భారతదేశం | [మరాఠీ (मराठी)](../mr/README.md) | `mr` | ~95 మిలియన్ | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | భారతదేశం | [హిందీ (हिन्दी)](../hin/README.md) | `hin` | ~610 మిలియన్ | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | భారతదేశం | [అస్సామీస్ (অসমীয়া)](../as/README.md) | `as` | ~15 మిలియన్ | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | భారతదేశం | [గుజరాతి (ગુજરાતી)](../gu/README.md) | `gu` | ~60 మిలియన్ | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | భారతదేశం | [ఒడియా (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 మిలియన్ | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | భారతదేశం, శ్రీలంక, సింగపూర్ | [తమిళము (தமிழ்)](../tam/README.md) | `tam` | ~85 మిలియన్ | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | భారతదేశం | **▶ తెలుగు** | `te` | ~95 మిలియన్ | 1189 / 31 100 | [`tebible.xml`](./tebible.xml) | Telugu OV (BSI) |
| 109 | భారతదేశం | [కన్నడ (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 మిలియన్ | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | భారతదేశం | [మలయాళం (മലയാളം)](../ml/README.md) | `ml` | ~38 మిలియన్ | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
