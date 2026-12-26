# Bibeln — Svenska (`sv`)

- **Språkkod**: `sv`
- **XML-fil**: [`svbible.xml`](./svbible.xml) (5.06 MB)
- **Länder**: Sverige, Finland
- **Talare**: ~10.5 milj.
- **Översättning**: Svenska 1917
- **Innehåll**: **66 böcker**, **1189 kapitel**, **31 424 verser**

## XML-format (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="sv">Bibeln — Svenska 1917</version>
	</descripion>
	<chapterviews>
		<chapter name="Kapitel"/>
		<psalom name="Psaltaren"/>
	</chapterviews>
	<booknames>
		<book name="Första Moseboken" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">I begynnelsen skapade Gud himmel och jord.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("svbible.xml")  # Läs in XML-filen
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Skriv ut bok 1, kapitel 1, vers 1
```

## Världskarta över täckning (110 språk)

![Världskarta över täckning (110 språk)](../world_coverage_110.svg)

## Alla 110 språk i projektet (grupperade efter land)

| # | Land | Språk | Språkkod | Talare | Kapitel / Verser | XML | Översättning |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afghanistan, Pakistan | [Afghanska (پښتو)](../ps/README.md) | `ps` | ~55 milj. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Albanien, Kosovo | [Albanska (Shqip)](../sq/README.md) | `sq` | ~7.5 milj. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Armenien | [Armeniska (Հայերեն)](../hy/README.md) | `hy` | ~6 milj. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | Azerbajdzjan | [Azerbajdzjanska (Azərbaycan)](../az/README.md) | `az` | ~35 milj. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 5 | Bangladesh, Indien | [Bengali (বাংলা)](../bn/README.md) | `bn` | ~270 milj. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 6 | Bosnien och Hercegovina | [Bosniska (Bosanski)](../bs/README.md) | `bs` | ~2.5 milj. | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 7 | Brasilien, Portugal, Angola, Moçambique | [Portugisiska (Português)](../pt/README.md) | `pt` | ~265 milj. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 8 | Bulgarien | [Bulgariska (Български)](../bg/README.md) | `bg` | ~8 milj. | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 9 | Danmark, Grönland | [Danska (Dansk)](../da/README.md) | `da` | ~6 milj. | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 10 | Egypten, Saudiarabien, Irak, Marocko | [Arabiska (العربية)](../ara/README.md) | `ara` | ~380 milj. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 11 | Eritrea, Etiopien | [Tigrinja (ትግርኛ)](../ti/README.md) | `ti` | ~9 milj. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 12 | Estland | [Estniska (Eesti)](../et/README.md) | `et` | ~1.1 milj. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 13 | Etiopien, Kenya | [Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 milj. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 14 | Etiopien | [Amhariska (አማርኛ)](../am/README.md) | `am` | ~57 milj. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 15 | Filippinerna | [Cebuano](../ceb/README.md) | `ceb` | ~25 milj. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 16 | Filippinerna | [Filippinska (Tagalog)](../tl/README.md) | `tl` | ~83 milj. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 17 | Finland | [Finska (Suomi)](../fi/README.md) | `fi` | ~5.5 milj. | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 18 | Frankrike, Belgien, Schweiz, Kanada | [Franska (Français)](../fr/README.md) | `fr` | ~310 milj. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 19 | Georgien | [Georgiska (ქართული)](../ka/README.md) | `ka` | ~4 milj. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 20 | Grekland, Cypern | [Grekiska (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 milj. | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 21 | Haiti | [Haitiska (Kreyòl)](../ht/README.md) | `ht` | ~12 milj. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 22 | Indonesien | [Indonesiska (Bahasa Indonesia)](../id/README.md) | `id` | ~200 milj. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 23 | Indonesien | [Javanesiska (Basa Jawa)](../jv/README.md) | `jv` | ~80 milj. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 24 | Indonesien | [Sundanesiska (Basa Sunda)](../su/README.md) | `su` | ~42 milj. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 25 | Internationell | [Esperanto](../eo/README.md) | `eo` | ~2 milj. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 26 | Iran, Afghanistan | [Persiska (فارسی)](../fa/README.md) | `fa` | ~110 milj. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 27 | Irland | [Iriska (Gaeilge)](../ga/README.md) | `ga` | ~1.8 milj. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 28 | Island | [Isländska (Íslenska)](../is/README.md) | `is` | ~0.38 milj. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 29 | Israel | [Hebreiska (עברית)](../heb/README.md) | `heb` | ~9.5 milj. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 30 | Italien, Schweiz | [Italienska (Italiano)](../it/README.md) | `it` | ~68 milj. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 31 | Japan | [Japanska (日本語)](../jap/README.md) | `jap` | ~125 milj. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 32 | Kambodja | [Kambodjanska (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 milj. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 33 | Kazakstan | [Kazakiska (Қазақша)](../kk/README.md) | `kk` | ~16 milj. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 34 | Kina, Kazakstan | [Uiguriska (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 milj. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 35 | Kina, Taiwan, Singapore | [Kinesiska (中文)](../zh/README.md) | `zh` | ~1 140 milj. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 36 | Kirgizistan | [Kirgiziska (Кыргызча)](../ky/README.md) | `ky` | ~5 milj. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 37 | Kongo-Kinshasa, Kongo-Brazzaville | [Lingala (Lingála)](../ln/README.md) | `ln` | ~40 milj. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 38 | Kroatien, Bosnien och Hercegovina | [Kroatiska (Hrvatski)](../hr/README.md) | `hr` | ~5.5 milj. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 39 | Laos | [Laotiska (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 milj. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 40 | Lettland | [Lettiska (Latviešu)](../lv/README.md) | `lv` | ~1.8 milj. | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 41 | Litauen | [Litauiska (Lietuvių)](../lt/README.md) | `lt` | ~3 milj. | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 42 | Madagaskar | [Malagassiska (Malagasy)](../mg/README.md) | `mg` | ~25 milj. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 43 | Malaysia, Brunei, Singapore | [Malajiska (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 milj. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 44 | Malta | [Maltesiska (Malti)](../mt/README.md) | `mt` | ~0.5 milj. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 45 | Mongoliet, Kina | [Mongoliska (Монгол)](../mn/README.md) | `mn` | ~6 milj. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 46 | Myanmar (Burma) | [Burmesiska (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 milj. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 47 | Nederländerna, Belgien, Surinam | [Nederländska (Nederlands)](../du/README.md) | `du` | ~25 milj. | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 48 | Nepal, Indien, Bhutan | [Nepalesiska (नेपाली)](../ne/README.md) | `ne` | ~25 milj. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 49 | Nigeria, Niger, Ghana | [Hausa](../ha/README.md) | `ha` | ~75 milj. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 50 | Nigeria | [Igbo](../ig/README.md) | `ig` | ~30 milj. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 51 | Nigeria, Benin, Togo | [Yoruba (Yorùbá)](../yo/README.md) | `yo` | ~45 milj. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 52 | Nordmakedonien | [Makedonska (Македонски)](../mk/README.md) | `mk` | ~2 milj. | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 53 | Norge | [Norska (Norsk)](../no/README.md) | `no` | ~5.5 milj. | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 54 | Nya Zeeland | [Maori (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 milj. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 55 | Pakistan, Indien | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 milj. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 56 | Pakistan, Indien | [Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 milj. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 57 | Pakistan, Indien | [Punjabi (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 milj. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 58 | Paraguay, Argentina | [Guaraní (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 milj. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 59 | Peru, Bolivia, Ecuador | [Quechua (Runasimi)](../qu/README.md) | `qu` | ~8 milj. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 60 | Polen | [Polska (Polski)](../pl/README.md) | `pl` | ~40 milj. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 61 | Rumänien, Moldavien | [Rumänska (Română)](../ro/README.md) | `ro` | ~24 milj. | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 62 | Rwanda, Uganda, Kongo-Kinshasa | [Kinjarwanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 milj. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 63 | Ryssland | [Basjkiriska (Башҡортса)](../ba/README.md) | `ba` | ~1.2 milj. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 64 | Ryssland | [Tjetjenska (Нохчийн)](../ce/README.md) | `ce` | ~1.5 milj. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 65 | Ryssland, Vitryssland, Kazakstan | [Ryska (Русский)](../ru/README.md) | `ru` | ~255 milj. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 66 | Ryssland, Vitryssland, Ukraina, Serbien | [Kyrkslaviska (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgiskt | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 67 | Ryssland | [Tatariska (Татарча)](../tt/README.md) | `tt` | ~5 milj. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 68 | Ryssland | [Tjuvasjiska (Чӑвашла)](../cv/README.md) | `cv` | ~1 milj. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 69 | Serbien, Montenegro, Bosnien och Hercegovina | [Serbiska (Српски)](../sr/README.md) | `sr` | ~9 milj. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 70 | Slovakien | [Slovakiska (Slovenčina)](../sk/README.md) | `sk` | ~5.4 milj. | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 71 | Slovenien | [Slovenska (Slovenščina)](../sl/README.md) | `sl` | ~2.5 milj. | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 72 | Somalia, Etiopien, Djibouti | [Somaliska (Soomaali)](../so/README.md) | `so` | ~22 milj. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 73 | Spanien, Andorra | [Katalanska (Català)](../ca/README.md) | `ca` | ~10 milj. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 74 | Spanien, Mexiko, Argentina, Colombia | [Spanska (Español)](../es/README.md) | `es` | ~560 milj. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 75 | Spanien, Frankrike | [Baskiska (Euskara)](../eu/README.md) | `eu` | ~0.8 milj. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 76 | Spanien | [Galiciska (Galego)](../gl/README.md) | `gl` | ~2.4 milj. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 77 | Sri Lanka | [Singalesiska (සිංහල)](../si/README.md) | `si` | ~17 milj. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 78 | Storbritannien | [Walesiska (Cymraeg)](../cy/README.md) | `cy` | ~0.9 milj. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 79 | Storbritannien | [Skotsk gäliska (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 milj. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 80 | Sverige, Finland | **▶ Svenska** | `sv` | ~10.5 milj. | 1189 / 31 424 | [`svbible.xml`](./svbible.xml) | Svenska 1917 |
| 81 | Sydafrika, Namibia | [Afrikaans](../af/README.md) | `af` | ~17 milj. | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 82 | Sydafrika | [Xhosa (isiXhosa)](../xh/README.md) | `xh` | ~20 milj. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 83 | Sydafrika | [Zulu (isiZulu)](../zu/README.md) | `zu` | ~28 milj. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 84 | Sydkorea, Nordkorea | [Koreanska (한국어)](../ko/README.md) | `ko` | ~82 milj. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 85 | Syrien, Irak, Libanon | [Syriska (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgiskt | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 86 | Tadzjikistan | [Tadzjikiska (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 milj. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 87 | Tanzania, Kenya, Uganda, Kongo-Kinshasa | [Swahili (Kiswahili)](../sw/README.md) | `sw` | ~100 milj. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 88 | Thailand | [Thailändska (ไทย)](../th/README.md) | `th` | ~61 milj. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 89 | Tjeckien | [Tjeckiska (Čeština)](../cs/README.md) | `cs` | ~10.7 milj. | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 90 | Turkiet, Irak, Iran, Syrien | [Kurdiska (Kurdî)](../ku/README.md) | `ku` | ~30 milj. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 91 | Turkiet, Cypern | [Turkiska (Türkçe)](../tr/README.md) | `tr` | ~88 milj. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 92 | Turkmenistan | [Turkmeniska (Türkmençe)](../tk/README.md) | `tk` | ~7 milj. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 93 | Tyskland, Österrike, Schweiz | [Tyska (Deutsch)](../de/README.md) | `de` | ~130 milj. | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 94 | Ukraina | [Ukrainska (Українська)](../uk/README.md) | `uk` | ~35 milj. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 95 | Ungern | [Ungerska (Magyar)](../hu/README.md) | `hu` | ~13 milj. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 96 | USA, Storbritannien, Kanada, Australien | [Engelska (English)](../en/README.md) | `en` | ~1 500 milj. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 97 | Uzbekistan, Afghanistan | [Uzbekiska (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 milj. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 98 | Vatikanstaten | [Latin (Latina)](../la/README.md) | `la` | liturgiskt | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 99 | Vietnam | [Vietnamesiska (Tiếng Việt)](../vi/README.md) | `vi` | ~86 milj. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 100 | Vitryssland | [Vitryska (Беларуская)](../be/README.md) | `be` | ~6 milj. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 101 | Zimbabwe, Moçambique | [Shona (chiShona)](../sn/README.md) | `sn` | ~14 milj. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 102 | Indien | [Marathi (मराठी)](../mr/README.md) | `mr` | ~95 milj. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Indien | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 milj. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Indien | [Assamesiska (অসমীয়া)](../as/README.md) | `as` | ~15 milj. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Indien | [Gujarati (ગુજરાતી)](../gu/README.md) | `gu` | ~60 milj. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Indien | [Oriya (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 milj. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Indien, Sri Lanka, Singapore | [Tamil (தமிழ்)](../tam/README.md) | `tam` | ~85 milj. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Indien | [Telugu (తెలుగు)](../te/README.md) | `te` | ~95 milj. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Indien | [Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 milj. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Indien | [Malayalam (മലയാളം)](../ml/README.md) | `ml` | ~38 milj. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
