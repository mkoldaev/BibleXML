# Raamattu — Suomi (`fi`)

- **Kielikoodi**: `fi`
- **XML-tiedosto**: [`fibible.xml`](./fibible.xml) (5.03 MB)
- **Maat**: Suomi
- **Puhujia**: ~5.5 milj.
- **Käännös**: Pyhä Raamattu (1933/1938)
- **Sisältö**: **66 kirjaa**, **1189 lukua**, **31 360 jaetta**

## XML-muoto (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="fi">Pyhä Raamattu (1933/1938)</version>
	</descripion>
	<chapterviews>
		<chapter name="Luku"/>
		<psalom name="Psalmit"/>
	</chapterviews>
	<booknames>
		<book name="1. Mooseksen kirja" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Alussa loi Jumala taivaan ja maan.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("fibible.xml")  # Lataa XML-tiedosto
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Tulosta kirja 1, luku 1, jae 1
```

## Maailman kattavuuskartta (110 kieltä)

![Maailman kattavuuskartta (110 kieltä)](../world_coverage_110.svg)

## Kaikki projektin 110 kieltä (maittain ryhmiteltynä)

| # | Maa | Kieli | Kielikoodi | Puhujia | Luvut / Jakeet | XML | Käännös |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afganistan, Pakistan | [Paštu (پښتو)](../ps/README.md) | `ps` | ~55 milj. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Alankomaat, Belgia, Suriname | [Hollanti (Nederlands)](../du/README.md) | `du` | ~25 milj. | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 3 | Albania, Kosovo | [Albania (Shqip)](../sq/README.md) | `sq` | ~7.5 milj. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 4 | Armenia | [Armenia (Հայերեն)](../hy/README.md) | `hy` | ~6 milj. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 5 | Azerbaidžan | [Azeri (Azərbaycan)](../az/README.md) | `az` | ~35 milj. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 6 | Bangladesh, Intia | [Bengali (বাংলা)](../bn/README.md) | `bn` | ~270 milj. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 7 | Bosnia ja Hertsegovina | [Bosnia (Bosanski)](../bs/README.md) | `bs` | ~2.5 milj. | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 8 | Brasilia, Portugali, Angola, Mosambik | [Portugali (Português)](../pt/README.md) | `pt` | ~265 milj. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 9 | Bulgaria | [Bulgaria (Български)](../bg/README.md) | `bg` | ~8 milj. | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 10 | Egypti, Saudi-Arabia, Irak, Marokko | [Arabia (العربية)](../ara/README.md) | `ara` | ~380 milj. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 11 | Eritrea, Etiopia | [Tigrinja (ትግርኛ)](../ti/README.md) | `ti` | ~9 milj. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 12 | Espanja, Andorra | [Katalaani (Català)](../ca/README.md) | `ca` | ~10 milj. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 13 | Espanja, Meksiko, Argentiina, Kolumbia | [Espanja (Español)](../es/README.md) | `es` | ~560 milj. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 14 | Espanja, Ranska | [Baski (Euskara)](../eu/README.md) | `eu` | ~0.8 milj. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 15 | Espanja | [Galicia (Galego)](../gl/README.md) | `gl` | ~2.4 milj. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 16 | Etelä-Afrikka, Namibia | [Afrikaans](../af/README.md) | `af` | ~17 milj. | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 17 | Etelä-Afrikka | [Xhosa (isiXhosa)](../xh/README.md) | `xh` | ~20 milj. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 18 | Etelä-Afrikka | [Zulu (isiZulu)](../zu/README.md) | `zu` | ~28 milj. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 19 | Etelä-Korea, Pohjois-Korea | [Korea (한국어)](../ko/README.md) | `ko` | ~82 milj. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 20 | Etiopia, Kenia | [Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 milj. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 21 | Etiopia | [Amhara (አማርኛ)](../am/README.md) | `am` | ~57 milj. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 22 | Filippiinit | [Cebuano](../ceb/README.md) | `ceb` | ~25 milj. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 23 | Filippiinit | [Filipino (Tagalog)](../tl/README.md) | `tl` | ~83 milj. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 24 | Georgia | [Georgia (ქართული)](../ka/README.md) | `ka` | ~4 milj. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 25 | Haiti | [Haiti (Kreyòl)](../ht/README.md) | `ht` | ~12 milj. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 26 | Indonesia | [Indonesia (Bahasa Indonesia)](../id/README.md) | `id` | ~200 milj. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 27 | Indonesia | [Jaava (Basa Jawa)](../jv/README.md) | `jv` | ~80 milj. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 28 | Indonesia | [Sunda (Basa Sunda)](../su/README.md) | `su` | ~42 milj. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 29 | Iran, Afganistan | [Persia (فارسی)](../fa/README.md) | `fa` | ~110 milj. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 30 | Irlanti | [Iiri (Gaeilge)](../ga/README.md) | `ga` | ~1.8 milj. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 31 | Islanti | [Islanti (Íslenska)](../is/README.md) | `is` | ~0.38 milj. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 32 | Iso-Britannia | [Kymri (Cymraeg)](../cy/README.md) | `cy` | ~0.9 milj. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 33 | Iso-Britannia | [Gaeli (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 milj. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 34 | Israel | [Heprea (עברית)](../heb/README.md) | `heb` | ~9.5 milj. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 35 | Italia, Sveitsi | [Italia (Italiano)](../it/README.md) | `it` | ~68 milj. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 36 | Japani | [Japani (日本語)](../jap/README.md) | `jap` | ~125 milj. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 37 | Kambodža | [Khmer (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 milj. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 38 | Kansainvälinen | [Esperanto](../eo/README.md) | `eo` | ~2 milj. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 39 | Kazakstan | [Kazakki (Қазақша)](../kk/README.md) | `kk` | ~16 milj. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 40 | Kiina, Kazakstan | [Uiguuri (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 milj. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 41 | Kiina, Taiwan, Singapore | [Kiina (中文)](../zh/README.md) | `zh` | ~1 140 milj. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 42 | Kirgisia | [Kirgiisi (Кыргызча)](../ky/README.md) | `ky` | ~5 milj. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 43 | Kongon demokraattinen tasavalta, Kongon tasavalta | [Lingala (Lingála)](../ln/README.md) | `ln` | ~40 milj. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 44 | Kreikka, Kypros | [Kreikka (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 milj. | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 45 | Kroatia, Bosnia ja Hertsegovina | [Kroatia (Hrvatski)](../hr/README.md) | `hr` | ~5.5 milj. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 46 | Laos | [Lao (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 milj. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 47 | Latvia | [Latvia (Latviešu)](../lv/README.md) | `lv` | ~1.8 milj. | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 48 | Liettua | [Liettua (Lietuvių)](../lt/README.md) | `lt` | ~3 milj. | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 49 | Madagaskar | [Malagassi (Malagasy)](../mg/README.md) | `mg` | ~25 milj. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 50 | Malesia, Brunei, Singapore | [Malaiji (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 milj. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 51 | Malta | [Malta (Malti)](../mt/README.md) | `mt` | ~0.5 milj. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 52 | Mongolia, Kiina | [Mongoli (Монгол)](../mn/README.md) | `mn` | ~6 milj. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 53 | Myanmar (Burma) | [Burma (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 milj. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 54 | Nepal, Intia, Bhutan | [Nepali (नेपाली)](../ne/README.md) | `ne` | ~25 milj. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 55 | Nigeria, Niger, Ghana | [Hausa](../ha/README.md) | `ha` | ~75 milj. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 56 | Nigeria | [Igbo](../ig/README.md) | `ig` | ~30 milj. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 57 | Nigeria, Benin, Togo | [Joruba (Yorùbá)](../yo/README.md) | `yo` | ~45 milj. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 58 | Norja | [Norja (Norsk)](../no/README.md) | `no` | ~5.5 milj. | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 59 | Pakistan, Intia | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 milj. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 60 | Pakistan, Intia | [Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 milj. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 61 | Pakistan, Intia | [Pandžabi (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 milj. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 62 | Paraguay, Argentiina | [Guarani (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 milj. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 63 | Peru, Bolivia, Ecuador | [Ketšua (Runasimi)](../qu/README.md) | `qu` | ~8 milj. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 64 | Pohjois-Makedonia | [Makedonia (Македонски)](../mk/README.md) | `mk` | ~2 milj. | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 65 | Puola | [Puola (Polski)](../pl/README.md) | `pl` | ~40 milj. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 66 | Ranska, Belgia, Sveitsi, Kanada | [Ranska (Français)](../fr/README.md) | `fr` | ~310 milj. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 67 | Romania, Moldova | [Romania (Română)](../ro/README.md) | `ro` | ~24 milj. | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 68 | Ruanda, Uganda, Kongon demokraattinen tasavalta | [Ruanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 milj. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 69 | Ruotsi, Suomi | [Ruotsi (Svenska)](../sv/README.md) | `sv` | ~10.5 milj. | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 70 | Saksa, Itävalta, Sveitsi | [Saksa (Deutsch)](../de/README.md) | `de` | ~130 milj. | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 71 | Serbia, Montenegro, Bosnia ja Hertsegovina | [Serbia (Српски)](../sr/README.md) | `sr` | ~9 milj. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 72 | Slovakia | [Slovakki (Slovenčina)](../sk/README.md) | `sk` | ~5.4 milj. | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 73 | Slovenia | [Sloveeni (Slovenščina)](../sl/README.md) | `sl` | ~2.5 milj. | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 74 | Somalia, Etiopia, Djibouti | [Somali (Soomaali)](../so/README.md) | `so` | ~22 milj. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 75 | Sri Lanka | [Sinhala (සිංහල)](../si/README.md) | `si` | ~17 milj. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 76 | Suomi | **▶ Suomi** | `fi` | ~5.5 milj. | 1189 / 31 360 | [`fibible.xml`](./fibible.xml) | Pyhä Raamattu (1933/1938) |
| 77 | Syyria, Irak, Libanon | [Syyria (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturginen | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 78 | Tadžikistan | [Tadžikki (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 milj. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 79 | Tansania, Kenia, Uganda, Kongon demokraattinen tasavalta | [Swahili (Kiswahili)](../sw/README.md) | `sw` | ~100 milj. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 80 | Tanska, Grönlanti | [Tanska (Dansk)](../da/README.md) | `da` | ~6 milj. | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 81 | Thaimaa | [Thai (ไทย)](../th/README.md) | `th` | ~61 milj. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 82 | Turkki, Irak, Iran, Syyria | [Kurdi (Kurdî)](../ku/README.md) | `ku` | ~30 milj. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 83 | Turkki, Kypros | [Turkki (Türkçe)](../tr/README.md) | `tr` | ~88 milj. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 84 | Turkmenistan | [Turkmeeni (Türkmençe)](../tk/README.md) | `tk` | ~7 milj. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 85 | Tšekki | [Tšekki (Čeština)](../cs/README.md) | `cs` | ~10.7 milj. | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 86 | Ukraina | [Ukraina (Українська)](../uk/README.md) | `uk` | ~35 milj. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 87 | Unkari | [Unkari (Magyar)](../hu/README.md) | `hu` | ~13 milj. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 88 | Uusi-Seelanti | [Maori (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 milj. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 89 | Uzbekistan, Afganistan | [Uzbekki (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 milj. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 90 | Valko-Venäjä | [Valkovenäjä (Беларуская)](../be/README.md) | `be` | ~6 milj. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 91 | Vatikaani | [Latina](../la/README.md) | `la` | liturginen | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 92 | Venäjä | [Baškiiri (Башҡортса)](../ba/README.md) | `ba` | ~1.2 milj. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 93 | Venäjä | [Tšetšeeni (Нохчийн)](../ce/README.md) | `ce` | ~1.5 milj. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 94 | Venäjä, Valko-Venäjä, Kazakstan | [Venäjä (Русский)](../ru/README.md) | `ru` | ~255 milj. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 95 | Venäjä, Valko-Venäjä, Ukraina, Serbia | [Kirkkoslaavi (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturginen | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 96 | Venäjä | [Tataari (Татарча)](../tt/README.md) | `tt` | ~5 milj. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 97 | Venäjä | [Tšuvassi (Чӑвашла)](../cv/README.md) | `cv` | ~1 milj. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 98 | Vietnam | [Vietnam (Tiếng Việt)](../vi/README.md) | `vi` | ~86 milj. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 99 | Viro | [Viro (Eesti)](../et/README.md) | `et` | ~1.1 milj. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 100 | Yhdysvallat, Iso-Britannia, Kanada, Australia | [Englanti (English)](../en/README.md) | `en` | ~1 500 milj. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 101 | Zimbabwe, Mosambik | [Šona (chiShona)](../sn/README.md) | `sn` | ~14 milj. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 102 | Intia | [Marathi (मराठी)](../mr/README.md) | `mr` | ~95 milj. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Intia | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 milj. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Intia | [Assami (অসমীয়া)](../as/README.md) | `as` | ~15 milj. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Intia | [Gudžarati (ગુજરાતી)](../gu/README.md) | `gu` | ~60 milj. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Intia | [Orija (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 milj. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Intia, Sri Lanka, Singapore | [Tamili (தமிழ்)](../tam/README.md) | `tam` | ~85 milj. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Intia | [Telugu (తెలుగు)](../te/README.md) | `te` | ~95 milj. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Intia | [Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 milj. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Intia | [Malajalam (മലയാളം)](../ml/README.md) | `ml` | ~38 milj. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
