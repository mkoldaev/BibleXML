# Piibel — Eesti (`et`)

- **Keelekood**: `et`
- **XML-fail**: [`etbible.xml`](./etbible.xml) (4.57 MB)
- **Riigid**: Eesti
- **Kõnelejaid**: ~1.1 mln
- **Tõlge**: Eesti Piibel (1997)
- **Sisu**: **66 raamatut**, **1189 peatükki**, **31 458 salmi**

## XML-vorming (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="et">Eesti Piibel (1997)</version>
	</descripion>
	<chapterviews>
		<chapter name="Peatükk"/>
		<psalom name="Psalmid"/>
	</chapterviews>
	<booknames>
		<book name="1. Moosese" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Alguses lõi Jumal taeva ja maa.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("etbible.xml")  # Laadi XML-fail
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Kuva raamat 1, peatükk 1, salm 1
```

## Maailma katvuskaart (110 keelt)

![Maailma katvuskaart (110 keelt)](../world_coverage_110.svg)

## Kõik 110 projekti keelt (riikide kaupa rühmitatud)

| # | Riik | Keel | Keelekood | Kõnelejaid | Peatükid / Salmid | XML | Tõlge |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afganistan, Pakistan | [Puštu (پښتو)](../ps/README.md) | `ps` | ~55 mln | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Albaania, Kosovo | [Albaania (Shqip)](../sq/README.md) | `sq` | ~7.5 mln | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Ameerika Ühendriigid, Ühendkuningriik, Kanada, Austraalia | [Inglise (English)](../en/README.md) | `en` | ~1 500 mln | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 4 | Armeenia | [Armeenia (Հայերեն)](../hy/README.md) | `hy` | ~6 mln | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 5 | Aserbaidžaan | [Aserbaidžaani (Azərbaycan)](../az/README.md) | `az` | ~35 mln | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 6 | Bangladesh, India | [Bengali (বাংলা)](../bn/README.md) | `bn` | ~270 mln | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 7 | Bosnia ja Hertsegoviina | [Bosnia (Bosanski)](../bs/README.md) | `bs` | ~2.5 mln | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 8 | Brasiilia, Portugal, Angola, Mosambiik | [Portugali (Português)](../pt/README.md) | `pt` | ~265 mln | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 9 | Bulgaaria | [Bulgaaria (Български)](../bg/README.md) | `bg` | ~8 mln | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 10 | Eesti | **▶ Eesti** | `et` | ~1.1 mln | 1189 / 31 458 | [`etbible.xml`](./etbible.xml) | Eesti Piibel (1997) |
| 11 | Egiptus, Saudi Araabia, Iraak, Maroko | [Araabia (العربية)](../ara/README.md) | `ara` | ~380 mln | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 12 | Eritrea, Etioopia | [Tigrinja (ትግርኛ)](../ti/README.md) | `ti` | ~9 mln | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 13 | Etioopia, Keenia | [Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 mln | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 14 | Etioopia | [Amhara (አማርኛ)](../am/README.md) | `am` | ~57 mln | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 15 | Filipiinid | [Sebu (Cebuano)](../ceb/README.md) | `ceb` | ~25 mln | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 16 | Filipiinid | [Filipiini (Tagalog)](../tl/README.md) | `tl` | ~83 mln | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 17 | Gruusia | [Gruusia (ქართული)](../ka/README.md) | `ka` | ~4 mln | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 18 | Haiti | [Haiti (Kreyòl)](../ht/README.md) | `ht` | ~12 mln | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 19 | Hiina, Kasahstan | [Uiguuri (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 mln | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 20 | Hiina, Taiwan, Singapur | [Hiina (中文)](../zh/README.md) | `zh` | ~1 140 mln | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 21 | Hispaania, Andorra | [Katalaani (Català)](../ca/README.md) | `ca` | ~10 mln | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 22 | Hispaania, Mehhiko, Argentina, Colombia | [Hispaania (Español)](../es/README.md) | `es` | ~560 mln | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 23 | Hispaania, Prantsusmaa | [Baski (Euskara)](../eu/README.md) | `eu` | ~0.8 mln | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 24 | Hispaania | [Galeegi (Galego)](../gl/README.md) | `gl` | ~2.4 mln | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 25 | Holland, Belgia, Suriname | [Hollandi (Nederlands)](../du/README.md) | `du` | ~25 mln | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 26 | Horvaatia, Bosnia ja Hertsegoviina | [Horvaadi (Hrvatski)](../hr/README.md) | `hr` | ~5.5 mln | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 27 | Iirimaa | [Iiri (Gaeilge)](../ga/README.md) | `ga` | ~1.8 mln | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 28 | Iisrael | [Heebrea (עברית)](../heb/README.md) | `heb` | ~9.5 mln | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 29 | Indoneesia | [Indoneesia (Bahasa Indonesia)](../id/README.md) | `id` | ~200 mln | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 30 | Indoneesia | [Jaava (Basa Jawa)](../jv/README.md) | `jv` | ~80 mln | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 31 | Indoneesia | [Sunda (Basa Sunda)](../su/README.md) | `su` | ~42 mln | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 32 | Iraan, Afganistan | [Pärsia (فارسی)](../fa/README.md) | `fa` | ~110 mln | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 33 | Island | [Islandi (Íslenska)](../is/README.md) | `is` | ~0.38 mln | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 34 | Itaalia, Šveits | [Itaalia (Italiano)](../it/README.md) | `it` | ~68 mln | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 35 | Jaapan | [Jaapani (日本語)](../jap/README.md) | `jap` | ~125 mln | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 36 | Kambodža | [Khmeeri (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 mln | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 37 | Kasahstan | [Kasahhi (Қазақша)](../kk/README.md) | `kk` | ~16 mln | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 38 | Kongo DV, Kongo Vabariik | [Lingala (Lingála)](../ln/README.md) | `ln` | ~40 mln | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 39 | Kreeka, Küpros | [Kreeka (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 mln | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 40 | Kõrgõzstan | [Kirgiisi (Кыргызча)](../ky/README.md) | `ky` | ~5 mln | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 41 | Laos | [Lao (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 mln | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 42 | Leedu | [Leedu (Lietuvių)](../lt/README.md) | `lt` | ~3 mln | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 43 | Läti | [Läti (Latviešu)](../lv/README.md) | `lv` | ~1.8 mln | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 44 | Lõuna-Aafrika Vabariik, Namiibia | [Afrikaani (Afrikaans)](../af/README.md) | `af` | ~17 mln | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 45 | Lõuna-Aafrika Vabariik | [Koosa (isiXhosa)](../xh/README.md) | `xh` | ~20 mln | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 46 | Lõuna-Aafrika Vabariik | [Suulu (isiZulu)](../zu/README.md) | `zu` | ~28 mln | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 47 | Lõuna-Korea, Põhja-Korea | [Korea (한국어)](../ko/README.md) | `ko` | ~82 mln | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 48 | Madagaskar | [Malagassi (Malagasy)](../mg/README.md) | `mg` | ~25 mln | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 49 | Malaisia, Brunei, Singapur | [Malai (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 mln | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 50 | Malta | [Malta (Malti)](../mt/README.md) | `mt` | ~0.5 mln | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 51 | Mongoolia, Hiina | [Mongoli (Монгол)](../mn/README.md) | `mn` | ~6 mln | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 52 | Myanmar (Birma) | [Birma (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 mln | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 53 | Nepal, India, Bhutan | [Nepali (नेपाली)](../ne/README.md) | `ne` | ~25 mln | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 54 | Nigeeria, Niger, Ghana | [Hausa](../ha/README.md) | `ha` | ~75 mln | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 55 | Nigeeria | [Ibo (Igbo)](../ig/README.md) | `ig` | ~30 mln | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 56 | Nigeeria, Benin, Togo | [Joruba (Yorùbá)](../yo/README.md) | `yo` | ~45 mln | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 57 | Norra | [Norra (Norsk)](../no/README.md) | `no` | ~5.5 mln | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 58 | Pakistan, India | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 mln | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 59 | Pakistan, India | [Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 mln | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 60 | Pakistan, India | [Pandžabi (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 mln | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 61 | Paraguay, Argentina | [Guaranii (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 mln | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 62 | Peruu, Boliivia, Ecuador | [Ketšua (Runasimi)](../qu/README.md) | `qu` | ~8 mln | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 63 | Poola | [Poola (Polski)](../pl/README.md) | `pl` | ~40 mln | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 64 | Prantsusmaa, Belgia, Šveits, Kanada | [Prantsuse (Français)](../fr/README.md) | `fr` | ~310 mln | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 65 | Põhja-Makedoonia | [Makedoonia (Македонски)](../mk/README.md) | `mk` | ~2 mln | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 66 | Rahvusvaheline | [Esperanto](../eo/README.md) | `eo` | ~2 mln | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 67 | Rootsi, Soome | [Rootsi (Svenska)](../sv/README.md) | `sv` | ~10.5 mln | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 68 | Rumeenia, Moldova | [Rumeenia (Română)](../ro/README.md) | `ro` | ~24 mln | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 69 | Rwanda, Uganda, Kongo DV | [Ruanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 mln | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 70 | Saksamaa, Austria, Šveits | [Saksa (Deutsch)](../de/README.md) | `de` | ~130 mln | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 71 | Serbia, Montenegro, Bosnia ja Hertsegoviina | [Serbia (Српски)](../sr/README.md) | `sr` | ~9 mln | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 72 | Slovakkia | [Slovaki (Slovenčina)](../sk/README.md) | `sk` | ~5.4 mln | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 73 | Sloveenia | [Sloveeni (Slovenščina)](../sl/README.md) | `sl` | ~2.5 mln | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 74 | Somaalia, Etioopia, Djibouti | [Somaali (Soomaali)](../so/README.md) | `so` | ~22 mln | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 75 | Soome | [Soome (Suomi)](../fi/README.md) | `fi` | ~5.5 mln | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 76 | Sri Lanka | [Singali (සිංහල)](../si/README.md) | `si` | ~17 mln | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 77 | Süüria, Iraak, Liibanon | [Süüria (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgiline | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 78 | Taani, Gröönimaa | [Taani (Dansk)](../da/README.md) | `da` | ~6 mln | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 79 | Tadžikistan | [Tadžiki (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 mln | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 80 | Tai | [Tai (ไทย)](../th/README.md) | `th` | ~61 mln | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 81 | Tansaania, Keenia, Uganda, Kongo DV | [Suahiili (Kiswahili)](../sw/README.md) | `sw` | ~100 mln | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 82 | Türgi, Iraak, Iraan, Süüria | [Kurdi (Kurdî)](../ku/README.md) | `ku` | ~30 mln | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 83 | Türgi, Küpros | [Türgi (Türkçe)](../tr/README.md) | `tr` | ~88 mln | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 84 | Türkmenistan | [Türkmeeni (Türkmençe)](../tk/README.md) | `tk` | ~7 mln | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 85 | Tšehhi | [Tšehhi (Čeština)](../cs/README.md) | `cs` | ~10.7 mln | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 86 | Ukraina | [Ukraina (Українська)](../uk/README.md) | `uk` | ~35 mln | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 87 | Ungari | [Ungari (Magyar)](../hu/README.md) | `hu` | ~13 mln | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 88 | Usbekistan, Afganistan | [Usbeki (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 mln | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 89 | Uus-Meremaa | [Maoori (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 mln | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 90 | Valgevene | [Valgevene (Беларуская)](../be/README.md) | `be` | ~6 mln | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 91 | Vatikan | [Ladina (Latina)](../la/README.md) | `la` | liturgiline | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 92 | Venemaa | [Baškiiri (Башҡортса)](../ba/README.md) | `ba` | ~1.2 mln | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 93 | Venemaa | [Tšetšeeni (Нохчийн)](../ce/README.md) | `ce` | ~1.5 mln | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 94 | Venemaa, Valgevene, Kasahstan | [Vene (Русский)](../ru/README.md) | `ru` | ~255 mln | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 95 | Venemaa, Valgevene, Ukraina, Serbia | [Kirikuslaavi (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgiline | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 96 | Venemaa | [Tatari (Татарча)](../tt/README.md) | `tt` | ~5 mln | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 97 | Venemaa | [Tšuvaši (Чӑвашла)](../cv/README.md) | `cv` | ~1 mln | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 98 | Vietnam | [Vietnami (Tiếng Việt)](../vi/README.md) | `vi` | ~86 mln | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 99 | Zimbabwe, Mosambiik | [Šona (chiShona)](../sn/README.md) | `sn` | ~14 mln | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 100 | Ühendkuningriik | [Kõmri (Cymraeg)](../cy/README.md) | `cy` | ~0.9 mln | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 101 | Ühendkuningriik | [Gaeli (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 mln | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 102 | India | [Marathi (मराठी)](../mr/README.md) | `mr` | ~95 mln | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | India | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 mln | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | India | [Assami (অসমীয়া)](../as/README.md) | `as` | ~15 mln | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | India | [Gudžarati (ગુજરાતી)](../gu/README.md) | `gu` | ~60 mln | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | India | [Oria (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 mln | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | India, Sri Lanka, Singapur | [Tamili (தமிழ்)](../tam/README.md) | `tam` | ~85 mln | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | India | [Telugu (తెలుగు)](../te/README.md) | `te` | ~95 mln | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | India | [Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 mln | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | India | [Malajalami (മലയാളം)](../ml/README.md) | `ml` | ~38 mln | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
