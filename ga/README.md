# An Bíobla — Gaeilge (`ga`)

- **Cód teanga**: `ga`
- **Comhad XML**: [`gabible.xml`](./gabible.xml) (5.49 MB)
- **Tíortha**: Éire
- **Cainteoirí**: ~1.8 M
- **Aistriúchán**: An Bíobla Naofa (1817)
- **Ábhar**: **66 leabhar**, **1189 caibidil**, **31 102 véarsa**

## Formáid XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="ga">An Bíobla Naofa (1817)</version>
	</descripion>
	<chapterviews>
		<chapter name="Caibidil"/>
		<psalom name="Salm"/>
	</chapterviews>
	<booknames>
		<book name="Geineasas" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Ar ttús do chruthaidh Día neamh agus talamh.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("gabible.xml")  # Lódáil an comhad XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Taispeáin leabhar 1, caibidil 1, véarsa 1
```

## Léarscáil chlúdaigh dhomhanda (110 teanga)

![Léarscáil chlúdaigh dhomhanda (110 teanga)](../world_coverage_110.svg)

## Gach ceann de na 110 teanga sa tionscadal (de réir tíre)

| # | Tír | Teanga | Cód teanga | Cainteoirí | Caibidlí / Véarsaí | XML | Aistriúchán |
|---:|---|---|---|---:|---:|---|---|
| 1 | an Aetóip, an Chéinia | [Oraimis (Afaan Oromoo)](../om/README.md) | `om` | ~40 M | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 2 | an Aetóip | [Amáiris (አማርኛ)](../am/README.md) | `am` | ~57 M | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 3 | an Afganastáin, an Phacastáin | [Paistis (پښتو)](../ps/README.md) | `ps` | ~55 M | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 4 | an Afraic Theas, an Namaib | [Afracáinis (Afrikaans)](../af/README.md) | `af` | ~17 M | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 5 | an Afraic Theas | [Cóisis (isiXhosa)](../xh/README.md) | `xh` | ~20 M | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 6 | an Afraic Theas | [Súlúis (isiZulu)](../zu/README.md) | `zu` | ~28 M | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 7 | an Airméin | [Airméinis (Հայերեն)](../hy/README.md) | `hy` | ~6 M | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 8 | an Albáin, an Chosaiv | [Albáinis (Shqip)](../sq/README.md) | `sq` | ~7.5 M | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 9 | an Asarbaiseáin | [Asarbaiseáinis (Azərbaycan)](../az/README.md) | `az` | ~35 M | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 10 | an Bhanglaidéis, an India | [Beangáilis (বাংলা)](../bn/README.md) | `bn` | ~270 M | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 11 | an Bhealarúis | [Bealarúisis (Беларуская)](../be/README.md) | `be` | ~6 M | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 12 | an Bhoisnia agus an Heirseagaivéin | [Boisnis (Bosanski)](../bs/README.md) | `bs` | ~2.5 M | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 13 | an Bhrasaíl, an Phortaingéil, Angóla, Mósaimbíc | [Portaingéilis (Português)](../pt/README.md) | `pt` | ~265 M | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 14 | an Bhulgáir | [Bulgáiris (Български)](../bg/README.md) | `bg` | ~8 M | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 15 | an Chambóid | [Ciméiris (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 M | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 16 | an Chasacstáin | [Casaicis (Қазақша)](../kk/README.md) | `kk` | ~16 M | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 17 | an Chirgeastáin | [Cirgisis (Кыргызча)](../ky/README.md) | `ky` | ~5 M | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 18 | an Chróit, an Bhoisnia agus an Heirseagaivéin | [Cróitis (Hrvatski)](../hr/README.md) | `hr` | ~5.5 M | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 19 | an Chóiré Theas, an Chóiré Thuaidh | [Cóiréis (한국어)](../ko/README.md) | `ko` | ~82 M | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 20 | an Danmhairg, an Ghraonlainn | [Danmhairgis (Dansk)](../da/README.md) | `da` | ~6 M | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 21 | an Eastóin | [Eastóinis (Eesti)](../et/README.md) | `et` | ~1.1 M | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 22 | an Eiritré, an Aetóip | [Tigrinis (ትግርኛ)](../ti/README.md) | `ti` | ~9 M | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 23 | an Fhionlainn | [Fionlainnis (Suomi)](../fi/README.md) | `fi` | ~5.5 M | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 24 | an Fhrainc, an Bheilg, an Eilvéis, Ceanada | [Fraincis (Français)](../fr/README.md) | `fr` | ~310 M | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 25 | an Ghearmáin, an Ostair, an Eilvéis | [Gearmáinis (Deutsch)](../de/README.md) | `de` | ~130 M | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 26 | an Ghréig, an Chipir | [Gréigis (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 M | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 27 | an Iaráin, an Afganastáin | [Peirsis (فارسی)](../fa/README.md) | `fa` | ~110 M | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 28 | an Indinéis | [Indinéisis (Bahasa Indonesia)](../id/README.md) | `id` | ~200 M | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 29 | an Indinéis | [Iáivis (Basa Jawa)](../jv/README.md) | `jv` | ~80 M | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 30 | an Indinéis | [Sundais (Basa Sunda)](../su/README.md) | `su` | ~42 M | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 31 | an Iodáil, an Eilvéis | [Iodáilis (Italiano)](../it/README.md) | `it` | ~68 M | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 32 | an Iorua | [Ioruais (Norsk)](../no/README.md) | `no` | ~5.5 M | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 33 | an Laitvia | [Laitvis (Latviešu)](../lv/README.md) | `lv` | ~1.8 M | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 34 | an Liotuáin | [Liotuáinis (Lietuvių)](../lt/README.md) | `lt` | ~3 M | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 35 | an Mhacadóin Thuaidh | [Macadóinis (Македонски)](../mk/README.md) | `mk` | ~2 M | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 36 | an Mhalaeisia, Brúiné, Singeapór | [Malaeis (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 M | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 37 | an Mhongóil, an tSín | [Mongóilis (Монгол)](../mn/README.md) | `mn` | ~6 M | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 38 | an Nigéir, an Nígir, Gána | [Hásais (Hausa)](../ha/README.md) | `ha` | ~75 M | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 39 | an Nigéir | [Íogbóis (Igbo)](../ig/README.md) | `ig` | ~30 M | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 40 | an Nigéir, Beinin, Tóga | [Iarúibis (Yorùbá)](../yo/README.md) | `yo` | ~45 M | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 41 | an Nua-Shéalainn | [Maorais (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 M | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 42 | an Phacastáin, an India | [Urdúis (اردو)](../ur/README.md) | `ur` | ~230 M | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 43 | an Phacastáin, an India | [Sindis (سنڌي)](../sd/README.md) | `sd` | ~35 M | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 44 | an Phacastáin, an India | [Puinseáibis (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 M | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 45 | an Pholainn | [Polainnis (Polski)](../pl/README.md) | `pl` | ~40 M | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 46 | an Ríocht Aontaithe | [Breatnais (Cymraeg)](../cy/README.md) | `cy` | ~0.9 M | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 47 | an Ríocht Aontaithe | [Gaeilge na hAlban (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 M | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 48 | an Rómáin, an Mholdóiv | [Rómáinis (Română)](../ro/README.md) | `ro` | ~24 M | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 49 | an Rúis | [Baiscíris (Башҡортса)](../ba/README.md) | `ba` | ~1.2 M | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 50 | an Rúis | [Seisnis (Нохчийн)](../ce/README.md) | `ce` | ~1.5 M | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 51 | an Rúis, an Bhealarúis, an Chasacstáin | [Rúisis (Русский)](../ru/README.md) | `ru` | ~255 M | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 52 | an Rúis, an Bhealarúis, an Úcráin, an tSeirbia | [Slavais na hEaglaise (Словѣ́ньскъ)](../cu/README.md) | `cu` | liotúirgeach | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 53 | an Rúis | [Tatairis (Татарча)](../tt/README.md) | `tt` | ~5 M | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 54 | an Rúis | [Suvaisis (Чӑвашла)](../cv/README.md) | `cv` | ~1 M | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 55 | an Spáinn, Andóra | [Catalóinis (Català)](../ca/README.md) | `ca` | ~10 M | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 56 | an Spáinn, Meicsiceo, an Airgintín, an Cholóim | [Spáinnis (Español)](../es/README.md) | `es` | ~560 M | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 57 | an Spáinn, an Fhrainc | [Bascais (Euskara)](../eu/README.md) | `eu` | ~0.8 M | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 58 | an Spáinn | [Gailísis (Galego)](../gl/README.md) | `gl` | ~2.4 M | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 59 | an Tansáin, an Chéinia, Uganda, Poblacht Dhaonlathach an Chongó | [Svahaílis (Kiswahili)](../sw/README.md) | `sw` | ~100 M | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 60 | an tSeapáin | [Seapáinis (日本語)](../jap/README.md) | `jap` | ~125 M | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 61 | an tSeicia | [Seicis (Čeština)](../cs/README.md) | `cs` | ~10.7 M | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 62 | an tSeirbia, Montainéagró, an Bhoisnia agus an Heirseagaivéin | [Seirbis (Српски)](../sr/README.md) | `sr` | ~9 M | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 63 | an tSeoirsia | [Seoirsis (ქართული)](../ka/README.md) | `ka` | ~4 M | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 64 | an tSiombáib, Mósaimbíc | [Seoinis (chiShona)](../sn/README.md) | `sn` | ~14 M | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 65 | an tSiria, an Iaráic, an Liobáin | [Siricis (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liotúirgeach | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 66 | an tSlóivéin | [Slóivéinis (Slovenščina)](../sl/README.md) | `sl` | ~2.5 M | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 67 | an tSlóvaic | [Slóvaicis (Slovenčina)](../sk/README.md) | `sk` | ~5.4 M | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 68 | an tSomáil, an Aetóip, Djibouti | [Somáilis (Soomaali)](../so/README.md) | `so` | ~22 M | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 69 | an tSualainn, an Fhionlainn | [Sualainnis (Svenska)](../sv/README.md) | `sv` | ~10.5 M | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 70 | an tSín, an Chasacstáin | [Uigiúiris (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 M | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 71 | an tSín, an Téaváin, Singeapór | [Sínis (中文)](../zh/README.md) | `zh` | ~1 140 M | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 72 | an Tuirc, an Iaráic, an Iaráin, an tSiria | [Coirdis (Kurdî)](../ku/README.md) | `ku` | ~30 M | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 73 | an Tuirc, an Chipir | [Tuircis (Türkçe)](../tr/README.md) | `tr` | ~88 M | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 74 | an Tuircméanastáin | [Tuircméinis (Türkmençe)](../tk/README.md) | `tk` | ~7 M | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 75 | an Táidsíceastáin | [Taidsícis (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 M | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 76 | an Téalainn | [Téalainnis (ไทย)](../th/README.md) | `th` | ~61 M | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 77 | an Ungáir | [Ungáiris (Magyar)](../hu/README.md) | `hu` | ~13 M | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 78 | an Éigipt, an Araib Shádach, an Iaráic, Maracó | [Araibis (العربية)](../ara/README.md) | `ara` | ~380 M | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 79 | an Íoslainn | [Íoslainnis (Íslenska)](../is/README.md) | `is` | ~0.38 M | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 80 | an Ísiltír, an Bheilg, Suranam | [Ollainnis (Nederlands)](../du/README.md) | `du` | ~25 M | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 81 | an Úcráin | [Úcráinis (Українська)](../uk/README.md) | `uk` | ~35 M | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 82 | an Úisbéiceastáin, an Afganastáin | [Úisbéiceastáinis (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 M | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 83 | Cathair na Vatacáine | [Laidin (Latina)](../la/README.md) | `la` | liotúirgeach | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 84 | Háítí | [Criól Háítíoch (Kreyòl)](../ht/README.md) | `ht` | ~12 M | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 85 | Idirnáisiúnta | [Esperanto](../eo/README.md) | `eo` | ~2 M | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 86 | Iosrael | [Eabhrais (עברית)](../heb/README.md) | `heb` | ~9.5 M | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 87 | Laos | [Laoisis (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 M | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 88 | Madagascar | [Malagáisis (Malagasy)](../mg/README.md) | `mg` | ~25 M | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 89 | Maenmar (Burma) | [Burmais (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 M | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 90 | Málta | [Máltais (Malti)](../mt/README.md) | `mt` | ~0.5 M | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 91 | na hOileáin Fhilipíneacha | [Seabúáinis (Cebuano)](../ceb/README.md) | `ceb` | ~25 M | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 92 | na hOileáin Fhilipíneacha | [Filipínis (Tagalog)](../tl/README.md) | `tl` | ~83 M | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 93 | Neipeal, an India, an Bhútáin | [Neipeailis (नेपाली)](../ne/README.md) | `ne` | ~25 M | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 94 | Paragua, an Airgintín | [Guaráinis (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 M | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 95 | Peiriú, an Bholaiv, Eacuadór | [Ceatsuais (Runasimi)](../qu/README.md) | `qu` | ~8 M | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 96 | Poblacht Dhaonlathach an Chongó, Congó-Brazzaville | [Liongáilis (Lingála)](../ln/README.md) | `ln` | ~40 M | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 97 | Ruanda, Uganda, Poblacht Dhaonlathach an Chongó | [Ciniaruaindis (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 M | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 98 | Srí Lanca | [Siolóinis (සිංහල)](../si/README.md) | `si` | ~17 M | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 99 | Stáit Aontaithe Mheiriceá, an Ríocht Aontaithe, Ceanada, an Astráil | [Béarla (English)](../en/README.md) | `en` | ~1 500 M | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 100 | Vítneam | [Vítneaimis (Tiếng Việt)](../vi/README.md) | `vi` | ~86 M | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 101 | Éire | **▶ Gaeilge** | `ga` | ~1.8 M | 1189 / 31 102 | [`gabible.xml`](./gabible.xml) | An Bíobla Naofa (1817) |
| 102 | an India | [Maraitis (मराठी)](../mr/README.md) | `mr` | ~95 M | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | an India | [Hiondúis (हिन्दी)](../hin/README.md) | `hin` | ~610 M | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | an India | [Asaimis (অসমীয়া)](../as/README.md) | `as` | ~15 M | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | an India | [Gúisearáitis (ગુજરાતી)](../gu/README.md) | `gu` | ~60 M | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | an India | [Odia (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 M | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | an India, Srí Lanca, Singeapór | [Tamailis (தமிழ்)](../tam/README.md) | `tam` | ~85 M | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | an India | [Teileagúis (తెలుగు)](../te/README.md) | `te` | ~95 M | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | an India | [Cannadais (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 M | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | an India | [Mailéalaimis (മലയാളം)](../ml/README.md) | `ml` | ~38 M | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
