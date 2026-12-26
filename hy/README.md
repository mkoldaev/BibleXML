# Աստվածաշունչ — Հայերեն (`hy`)

- **Լեզվի կոդ**: `hy`
- **XML ֆայլ**: [`hybible.xml`](./hybible.xml) (7.39 MB)
- **Երկրներ**: Հայաստան
- **Խոսողներ**: ~6 մլն
- **Թարգմանություն**: Etchmiadzin (1994)
- **Բովանդակություն**: **66 գիրք**, **1195 գլուխ**, **31 544 համար**

## XML ձևաչափ (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="hy">Աստվածաշունչ — Etchmiadzin (1994)</version>
	</descripion>
	<chapterviews>
		<chapter name="Գլուխ"/>
		<psalom name="Սաղմոսներ"/>
	</chapterviews>
	<booknames>
		<book name="Ծննդոց" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Ի սկզբանէ Աստուած ստեղծեց երկինքն ու երկիրը։</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("hybible.xml")  # Բեռնել XML ֆայլը
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Ցուցադրել գիրք 1, գլուխ 1, համար 1
```

## Աշխարհի ընդգրկման քարտեզ (110 լեզու)

![Աշխարհի ընդգրկման քարտեզ (110 լեզու)](../world_coverage_110.svg)

## Ծրագրի բոլոր 110 լեզուները (ըստ երկրների)

| # | Երկիր | Լեզու | Լեզվի կոդ | Խոսողներ | Գլուխներ / Համարներ | XML | Թարգմանություն |
|---:|---|---|---|---:|---:|---|---|
| 1 | Ադրբեջան | [Ադրբեջաներեն (Azərbaycan)](../az/README.md) | `az` | ~35 մլն | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 2 | Ալբանիա, Կոսովո | [Ալբաներեն (Shqip)](../sq/README.md) | `sq` | ~7.5 մլն | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Աֆղանստան, Պակիստան | [Փուշթու (پښتو)](../ps/README.md) | `ps` | ~55 մլն | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 4 | Բանգլադեշ, Հնդկաստան | [Բենգալերեն (বাংলা)](../bn/README.md) | `bn` | ~270 մլն | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 5 | Բելառուս | [Բելառուսերեն (Беларуская)](../be/README.md) | `be` | ~6 մլն | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 6 | Բոսնիա և Հերցեգովինա | [Բոսնիերեն (Bosanski)](../bs/README.md) | `bs` | ~2.5 մլն | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 7 | Բուլղարիա | [Բուլղարերեն (Български)](../bg/README.md) | `bg` | ~8 մլն | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 8 | Բրազիլիա, Պորտուգալիա, Անգոլա, Մոզամբիկ | [Պորտուգալերեն (Português)](../pt/README.md) | `pt` | ~265 մլն | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 9 | Գերմանիա, Ավստրիա, Շվեյցարիա | [Գերմաներեն (Deutsch)](../de/README.md) | `de` | ~130 մլն | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 10 | Դանիա, Գրենլանդիա | [Դանիերեն (Dansk)](../da/README.md) | `da` | ~6 մլն | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 11 | Եգիպտոս, Սաուդյան Արաբիա, Իրաք, Մարոկկո | [Արաբերեն (العربية)](../ara/README.md) | `ara` | ~380 մլն | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 12 | Եթովպիա, Քենիա | [Օրոմո (Afaan Oromoo)](../om/README.md) | `om` | ~40 մլն | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 13 | Եթովպիա | [Ամհարերեն (አማርኛ)](../am/README.md) | `am` | ~57 մլն | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 14 | Զիմբաբվե, Մոզամբիկ | [Շոնա (chiShona)](../sn/README.md) | `sn` | ~14 մլն | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 15 | Էստոնիա | [Էստոներեն (Eesti)](../et/README.md) | `et` | ~1.1 մլն | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 16 | Էրիթրեա, Եթովպիա | [Տիգրինյա (ትግርኛ)](../ti/README.md) | `ti` | ~9 մլն | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 17 | Թայլանդ | [Թայերեն (ไทย)](../th/README.md) | `th` | ~61 մլն | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 18 | Թուրքիա, Իրաք, Իրան, Սիրիա | [Քրդերեն (Kurdî)](../ku/README.md) | `ku` | ~30 մլն | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 19 | Թուրքիա, Կիպրոս | [Թուրքերեն (Türkçe)](../tr/README.md) | `tr` | ~88 մլն | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 20 | Թուրքմենստան | [Թուրքմեներեն (Türkmençe)](../tk/README.md) | `tk` | ~7 մլն | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 21 | Ինդոնեզիա | [Ինդոնեզերեն (Bahasa Indonesia)](../id/README.md) | `id` | ~200 մլն | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 22 | Ինդոնեզիա | [Ճավայերեն (Basa Jawa)](../jv/README.md) | `jv` | ~80 մլն | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 23 | Ինդոնեզիա | [Սունդաներեն (Basa Sunda)](../su/README.md) | `su` | ~42 մլն | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 24 | Իռլանդիա | [Իռլանդերեն (Gaeilge)](../ga/README.md) | `ga` | ~1.8 մլն | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 25 | Իսլանդիա | [Իսլանդերեն (Íslenska)](../is/README.md) | `is` | ~0.38 մլն | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 26 | Իսպանիա, Անդորրա | [Կատալաներեն (Català)](../ca/README.md) | `ca` | ~10 մլն | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 27 | Իսպանիա, Մեքսիկա, Արգենտինա, Կոլումբիա | [Իսպաներեն (Español)](../es/README.md) | `es` | ~560 մլն | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 28 | Իսպանիա, Ֆրանսիա | [Բասկերեն (Euskara)](../eu/README.md) | `eu` | ~0.8 մլն | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 29 | Իսպանիա | [Գալիսերեն (Galego)](../gl/README.md) | `gl` | ~2.4 մլն | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 30 | Իսրայել | [Եբրայերեն (עברית)](../heb/README.md) | `heb` | ~9.5 մլն | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 31 | Իտալիա, Շվեյցարիա | [Իտալերեն (Italiano)](../it/README.md) | `it` | ~68 մլն | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 32 | Իրան, Աֆղանստան | [Պարսկերեն (فارسی)](../fa/README.md) | `fa` | ~110 մլն | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 33 | Լաոս | [Լաոսերեն (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 մլն | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 34 | Լատվիա | [Լատվիերեն (Latviešu)](../lv/README.md) | `lv` | ~1.8 մլն | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 35 | Լեհաստան | [Լեհերեն (Polski)](../pl/README.md) | `pl` | ~40 մլն | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 36 | Լիտվա | [Լիտվերեն (Lietuvių)](../lt/README.md) | `lt` | ~3 մլն | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 37 | Խորվաթիա, Բոսնիա և Հերցեգովինա | [Խորվաթերեն (Hrvatski)](../hr/README.md) | `hr` | ~5.5 մլն | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 38 | Կամբոջա | [Քմերերեն (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 մլն | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 39 | Կոնգո - Կինշասա, Կոնգո - Բրազավիլ | [Լինգալա (Lingála)](../ln/README.md) | `ln` | ~40 մլն | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 40 | Հայաստան | **▶ Հայերեն** | `hy` | ~6 մլն | 1195 / 31 544 | [`hybible.xml`](./hybible.xml) | Etchmiadzin (1994) |
| 41 | Հայիթի | [Խառնակերտ հայիթերեն (Kreyòl)](../ht/README.md) | `ht` | ~12 մլն | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 42 | Հարավային Կորեա, Հյուսիսային Կորեա | [Կորեերեն (한국어)](../ko/README.md) | `ko` | ~82 մլն | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 43 | Հարավաֆրիկյան Հանրապետություն, Նամիբիա | [Աֆրիկաանս (Afrikaans)](../af/README.md) | `af` | ~17 մլն | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 44 | Հարավաֆրիկյան Հանրապետություն | [Քոսա (isiXhosa)](../xh/README.md) | `xh` | ~20 մլն | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 45 | Հարավաֆրիկյան Հանրապետություն | [Զուլուերեն (isiZulu)](../zu/README.md) | `zu` | ~28 մլն | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 46 | Հյուսիսային Մակեդոնիա | [Մակեդոներեն (Македонски)](../mk/README.md) | `mk` | ~2 մլն | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 47 | Հունաստան, Կիպրոս | [Հունարեն (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 մլն | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 48 | Հունգարիա | [Հունգարերեն (Magyar)](../hu/README.md) | `hu` | ~13 մլն | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 49 | Ղազախստան | [Ղազախերեն (Қазақша)](../kk/README.md) | `kk` | ~16 մլն | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 50 | Ղրղզստան | [Ղրղզերեն (Кыргызча)](../ky/README.md) | `ky` | ~5 մլն | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 51 | Ճապոնիա | [Ճապոներեն (日本語)](../jap/README.md) | `jap` | ~125 մլն | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 52 | Մադագասկար | [Մալգաշերեն (Malagasy)](../mg/README.md) | `mg` | ~25 մլն | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 53 | Մալայզիա, Բրունեյ, Սինգապուր | [Մալայերեն (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 մլն | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 54 | Մալթա | [Մալթայերեն (Malti)](../mt/README.md) | `mt` | ~0.5 մլն | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 55 | Միացյալ Թագավորություն | [Ուելսերեն (Cymraeg)](../cy/README.md) | `cy` | ~0.9 մլն | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 56 | Միացյալ Թագավորություն | [Շոտլանդական գաելերեն (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 մլն | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 57 | Միացյալ Նահանգներ, Միացյալ Թագավորություն, Կանադա, Ավստրալիա | [Անգլերեն (English)](../en/README.md) | `en` | ~1 500 մլն | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 58 | Միջազգային | [Էսպերանտո (Esperanto)](../eo/README.md) | `eo` | ~2 մլն | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 59 | Մյանմա (Բիրմա) | [Բիրմայերեն (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 մլն | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 60 | Մոնղոլիա, Չինաստան | [Մոնղոլերեն (Монгол)](../mn/README.md) | `mn` | ~6 մլն | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 61 | Նեպալ, Հնդկաստան, Բութան | [Նեպալերեն (नेपाली)](../ne/README.md) | `ne` | ~25 մլն | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 62 | Նիգերիա, Նիգեր, Գանա | [Հաուսա (Hausa)](../ha/README.md) | `ha` | ~75 մլն | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 63 | Նիգերիա | [Իգբո (Igbo)](../ig/README.md) | `ig` | ~30 մլն | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 64 | Նիգերիա, Բենին, Տոգո | [Յորուբա (Yorùbá)](../yo/README.md) | `yo` | ~45 մլն | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 65 | Նիդեռլանդներ, Բելգիա, Սուրինամ | [Հոլանդերեն (Nederlands)](../du/README.md) | `du` | ~25 մլն | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 66 | Նոր Զելանդիա | [Մաորի (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 մլն | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 67 | Նորվեգիա | [Նորվեգերեն (Norsk)](../no/README.md) | `no` | ~5.5 մլն | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 68 | Շվեդիա, Ֆինլանդիա | [Շվեդերեն (Svenska)](../sv/README.md) | `sv` | ~10.5 մլն | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 69 | Շրի Լանկա | [Սինհալերեն (සිංහල)](../si/README.md) | `si` | ~17 մլն | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 70 | Ուզբեկստան, Աֆղանստան | [Ուզբեկերեն (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 մլն | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 71 | Ուկրաինա | [Ուկրաիներեն (Українська)](../uk/README.md) | `uk` | ~35 մլն | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 72 | Չեխիա | [Չեխերեն (Čeština)](../cs/README.md) | `cs` | ~10.7 մլն | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 73 | Չինաստան, Ղազախստան | [Ույղուրերեն (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 մլն | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 74 | Չինաստան, Թայվան, Սինգապուր | [Չինարեն (中文)](../zh/README.md) | `zh` | ~1 140 մլն | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 75 | Պակիստան, Հնդկաստան | [Ուրդու (اردو)](../ur/README.md) | `ur` | ~230 մլն | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 76 | Պակիստան, Հնդկաստան | [Սինդհի (سنڌي)](../sd/README.md) | `sd` | ~35 մլն | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 77 | Պակիստան, Հնդկաստան | [Փենջաբերեն (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 մլն | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 78 | Պարագվայ, Արգենտինա | [Գուարանի (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 մլն | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 79 | Պերու, Բոլիվիա, Էկվադոր | [Կեչուա (Runasimi)](../qu/README.md) | `qu` | ~8 մլն | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 80 | Ռուանդա, Ուգանդա, Կոնգո - Կինշասա | [Կինյառուանդա (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 մլն | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 81 | Ռումինիա, Մոլդովա | [Ռումիներեն (Română)](../ro/README.md) | `ro` | ~24 մլն | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 82 | Ռուսաստան | [Բաշկիրերեն (Башҡортса)](../ba/README.md) | `ba` | ~1.2 մլն | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 83 | Ռուսաստան | [Չեչեներեն (Нохчийн)](../ce/README.md) | `ce` | ~1.5 մլն | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 84 | Ռուսաստան, Բելառուս, Ղազախստան | [Ռուսերեն (Русский)](../ru/README.md) | `ru` | ~255 մլն | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 85 | Ռուսաստան, Բելառուս, Ուկրաինա, Սերբիա | [Սլավոներեն, եկեղեցական (Словѣ́ньскъ)](../cu/README.md) | `cu` | ծիսական | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 86 | Ռուսաստան | [Թաթարերեն (Татарча)](../tt/README.md) | `tt` | ~5 մլն | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 87 | Ռուսաստան | [Չուվաշերեն (Чӑвашла)](../cv/README.md) | `cv` | ~1 մլն | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 88 | Սերբիա, Չեռնոգորիա, Բոսնիա և Հերցեգովինա | [Սերբերեն (Српски)](../sr/README.md) | `sr` | ~9 մլն | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 89 | Սիրիա, Իրաք, Լիբանան | [Ասորերեն (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | ծիսական | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 90 | Սլովակիա | [Սլովակերեն (Slovenčina)](../sk/README.md) | `sk` | ~5.4 մլն | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 91 | Սլովենիա | [Սլովեներեն (Slovenščina)](../sl/README.md) | `sl` | ~2.5 մլն | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 92 | Սոմալի, Եթովպիա, Ջիբութի | [Սոմալիերեն (Soomaali)](../so/README.md) | `so` | ~22 մլն | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 93 | Վատիկան | [Լատիներեն (Latina)](../la/README.md) | `la` | ծիսական | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 94 | Վիետնամ | [Վիետնամերեն (Tiếng Việt)](../vi/README.md) | `vi` | ~86 մլն | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 95 | Վրաստան | [Վրացերեն (ქართული)](../ka/README.md) | `ka` | ~4 մլն | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 96 | Տանզանիա, Քենիա, Ուգանդա, Կոնգո - Կինշասա | [Սուահիլի (Kiswahili)](../sw/README.md) | `sw` | ~100 մլն | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 97 | Տաջիկստան | [Տաջիկերեն (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 մլն | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 98 | Ֆիլիպիններ | [Սեբուերեն (Cebuano)](../ceb/README.md) | `ceb` | ~25 մլն | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 99 | Ֆիլիպիններ | [Ֆիլիպիներեն (Tagalog)](../tl/README.md) | `tl` | ~83 մլն | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 100 | Ֆինլանդիա | [Ֆիններեն (Suomi)](../fi/README.md) | `fi` | ~5.5 մլն | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 101 | Ֆրանսիա, Բելգիա, Շվեյցարիա, Կանադա | [Ֆրանսերեն (Français)](../fr/README.md) | `fr` | ~310 մլն | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 102 | Հնդկաստան | [Մարաթի (मराठी)](../mr/README.md) | `mr` | ~95 մլն | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Հնդկաստան | [Հինդի (हिन्दी)](../hin/README.md) | `hin` | ~610 մլն | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Հնդկաստան | [Ասամերեն (অসমীয়া)](../as/README.md) | `as` | ~15 մլն | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Հնդկաստան | [Գուջարաթի (ગુજરાતી)](../gu/README.md) | `gu` | ~60 մլն | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Հնդկաստան | [Օրիյա (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 մլն | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Հնդկաստան, Շրի Լանկա, Սինգապուր | [Թամիլերեն (தமிழ்)](../tam/README.md) | `tam` | ~85 մլն | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Հնդկաստան | [Թելուգու (తెలుగు)](../te/README.md) | `te` | ~95 մլն | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Հնդկաստան | [Կաննադա (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 մլն | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Հնդկաստան | [Մալայալամ (മലയാളം)](../ml/README.md) | `ml` | ~38 մլն | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
