# Bijbel — Nederlands (`du`)

- **Taalcode**: `du`
- **XML-bestand**: [`dubible.xml`](./dubible.xml) (5.13 MB)
- **Landen**: Nederland, België, Suriname
- **Sprekers**: ~25 mln.
- **Vertaling**: Statenvertaling
- **Inhoud**: **66 boeken**, **1189 hoofdstukken**, **31 352 verzen**

## XML-formaat (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="du">Bijbel — Statenvertaling</version>
	</descripion>
	<chapterviews>
		<chapter name="Hoofdstuk"/>
		<psalom name="Psalmen"/>
	</chapterviews>
	<booknames>
		<book name="Genesis" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">In den beginne schiep God den hemel en de aarde.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("dubible.xml")  # Laad het XML-bestand
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Toon boek 1, hoofdstuk 1, vers 1
```

## Wereldkaart van taaldekking (110 talen)

![Wereldkaart van taaldekking (110 talen)](../world_coverage_110.svg)

## Alle 110 talen van het project (gegroepeerd per land)

| # | Land | Taal | Taalcode | Sprekers | Hoofdstukken / Verzen | XML | Vertaling |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afghanistan, Pakistan | [Pasjtoe (پښتو)](../ps/README.md) | `ps` | ~55 mln. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Albanië, Kosovo | [Albanees (Shqip)](../sq/README.md) | `sq` | ~7.5 mln. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Armenië | [Armeens (Հայերեն)](../hy/README.md) | `hy` | ~6 mln. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | Azerbeidzjan | [Azerbeidzjaans (Azərbaycan)](../az/README.md) | `az` | ~35 mln. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 5 | Bangladesh, India | [Bengaals (বাংলা)](../bn/README.md) | `bn` | ~270 mln. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 6 | Belarus | [Belarussisch (Беларуская)](../be/README.md) | `be` | ~6 mln. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 7 | Bosnië en Herzegovina | [Bosnisch (Bosanski)](../bs/README.md) | `bs` | ~2.5 mln. | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 8 | Brazilië, Portugal, Angola, Mozambique | [Portugees (Português)](../pt/README.md) | `pt` | ~265 mln. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 9 | Bulgarije | [Bulgaars (Български)](../bg/README.md) | `bg` | ~8 mln. | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 10 | Cambodja | [Khmer (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 mln. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 11 | China, Kazachstan | [Oeigoers (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 mln. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 12 | China, Taiwan, Singapore | [Chinees (中文)](../zh/README.md) | `zh` | ~1 140 mln. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 13 | Congo-Kinshasa, Congo-Brazzaville | [Lingala (Lingála)](../ln/README.md) | `ln` | ~40 mln. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 14 | Denemarken, Groenland | [Deens (Dansk)](../da/README.md) | `da` | ~6 mln. | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 15 | Duitsland, Oostenrijk, Zwitserland | [Duits (Deutsch)](../de/README.md) | `de` | ~130 mln. | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 16 | Egypte, Saoedi-Arabië, Irak, Marokko | [Arabisch (العربية)](../ara/README.md) | `ara` | ~380 mln. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 17 | Eritrea, Ethiopië | [Tigrinya (ትግርኛ)](../ti/README.md) | `ti` | ~9 mln. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 18 | Estland | [Estisch (Eesti)](../et/README.md) | `et` | ~1.1 mln. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 19 | Ethiopië, Kenia | [Afaan Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 mln. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 20 | Ethiopië | [Amhaars (አማርኛ)](../am/README.md) | `am` | ~57 mln. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 21 | Filipijnen | [Cebuano](../ceb/README.md) | `ceb` | ~25 mln. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 22 | Filipijnen | [Filipijns (Tagalog)](../tl/README.md) | `tl` | ~83 mln. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 23 | Finland | [Fins (Suomi)](../fi/README.md) | `fi` | ~5.5 mln. | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 24 | Frankrijk, België, Zwitserland, Canada | [Frans (Français)](../fr/README.md) | `fr` | ~310 mln. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 25 | Georgië | [Georgisch (ქართული)](../ka/README.md) | `ka` | ~4 mln. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 26 | Griekenland, Cyprus | [Grieks (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 mln. | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 27 | Haïti | [Haïtiaans Creools (Kreyòl)](../ht/README.md) | `ht` | ~12 mln. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 28 | Hongarije | [Hongaars (Magyar)](../hu/README.md) | `hu` | ~13 mln. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 29 | Ierland | [Iers (Gaeilge)](../ga/README.md) | `ga` | ~1.8 mln. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 30 | IJsland | [IJslands (Íslenska)](../is/README.md) | `is` | ~0.38 mln. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 31 | Indonesië | [Indonesisch (Bahasa Indonesia)](../id/README.md) | `id` | ~200 mln. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 32 | Indonesië | [Javaans (Basa Jawa)](../jv/README.md) | `jv` | ~80 mln. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 33 | Indonesië | [Soendanees (Basa Sunda)](../su/README.md) | `su` | ~42 mln. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 34 | Internationaal | [Esperanto](../eo/README.md) | `eo` | ~2 mln. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 35 | Iran, Afghanistan | [Perzisch (فارسی)](../fa/README.md) | `fa` | ~110 mln. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 36 | Israël | [Hebreeuws (עברית)](../heb/README.md) | `heb` | ~9.5 mln. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 37 | Italië, Zwitserland | [Italiaans (Italiano)](../it/README.md) | `it` | ~68 mln. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 38 | Japan | [Japans (日本語)](../jap/README.md) | `jap` | ~125 mln. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 39 | Kazachstan | [Kazachs (Қазақша)](../kk/README.md) | `kk` | ~16 mln. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 40 | Kirgizië | [Kirgizisch (Кыргызча)](../ky/README.md) | `ky` | ~5 mln. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 41 | Kroatië, Bosnië en Herzegovina | [Kroatisch (Hrvatski)](../hr/README.md) | `hr` | ~5.5 mln. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 42 | Laos | [Laotiaans (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 mln. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 43 | Letland | [Lets (Latviešu)](../lv/README.md) | `lv` | ~1.8 mln. | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 44 | Litouwen | [Litouws (Lietuvių)](../lt/README.md) | `lt` | ~3 mln. | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 45 | Madagaskar | [Malagassisch (Malagasy)](../mg/README.md) | `mg` | ~25 mln. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 46 | Maleisië, Brunei, Singapore | [Maleis (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 mln. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 47 | Malta | [Maltees (Malti)](../mt/README.md) | `mt` | ~0.5 mln. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 48 | Mongolië, China | [Mongools (Монгол)](../mn/README.md) | `mn` | ~6 mln. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 49 | Myanmar (Birma) | [Birmaans (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 mln. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 50 | Nederland, België, Suriname | **▶ Nederlands** | `du` | ~25 mln. | 1189 / 31 352 | [`dubible.xml`](./dubible.xml) | Statenvertaling |
| 51 | Nepal, India, Bhutan | [Nepalees (नेपाली)](../ne/README.md) | `ne` | ~25 mln. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 52 | Nieuw-Zeeland | [Maori (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 mln. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 53 | Nigeria, Niger, Ghana | [Hausa](../ha/README.md) | `ha` | ~75 mln. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 54 | Nigeria | [Igbo](../ig/README.md) | `ig` | ~30 mln. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 55 | Nigeria, Benin, Togo | [Yoruba (Yorùbá)](../yo/README.md) | `yo` | ~45 mln. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 56 | Noord-Macedonië | [Macedonisch (Македонски)](../mk/README.md) | `mk` | ~2 mln. | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 57 | Noorwegen | [Noors (Norsk)](../no/README.md) | `no` | ~5.5 mln. | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 58 | Oekraïne | [Oekraïens (Українська)](../uk/README.md) | `uk` | ~35 mln. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 59 | Oezbekistan, Afghanistan | [Oezbeeks (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 mln. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 60 | Pakistan, India | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 mln. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 61 | Pakistan, India | [Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 mln. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 62 | Pakistan, India | [Punjabi (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 mln. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 63 | Paraguay, Argentinië | [Guaraní (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 mln. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 64 | Peru, Bolivia, Ecuador | [Quechua (Runasimi)](../qu/README.md) | `qu` | ~8 mln. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 65 | Polen | [Pools (Polski)](../pl/README.md) | `pl` | ~40 mln. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 66 | Roemenië, Moldavië | [Roemeens (Română)](../ro/README.md) | `ro` | ~24 mln. | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 67 | Rusland | [Basjkiers (Башҡортса)](../ba/README.md) | `ba` | ~1.2 mln. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 68 | Rusland | [Tsjetsjeens (Нохчийн)](../ce/README.md) | `ce` | ~1.5 mln. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 69 | Rusland, Belarus, Kazachstan | [Russisch (Русский)](../ru/README.md) | `ru` | ~255 mln. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 70 | Rusland, Belarus, Oekraïne, Servië | [Kerkslavisch (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgisch | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 71 | Rusland | [Tataars (Татарча)](../tt/README.md) | `tt` | ~5 mln. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 72 | Rusland | [Tsjoevasjisch (Чӑвашла)](../cv/README.md) | `cv` | ~1 mln. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 73 | Rwanda, Oeganda, Congo-Kinshasa | [Kinyarwanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 mln. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 74 | Servië, Montenegro, Bosnië en Herzegovina | [Servisch (Српски)](../sr/README.md) | `sr` | ~9 mln. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 75 | Slovenië | [Sloveens (Slovenščina)](../sl/README.md) | `sl` | ~2.5 mln. | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 76 | Slowakije | [Slowaaks (Slovenčina)](../sk/README.md) | `sk` | ~5.4 mln. | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 77 | Somalië, Ethiopië, Djibouti | [Somalisch (Soomaali)](../so/README.md) | `so` | ~22 mln. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 78 | Spanje, Andorra | [Catalaans (Català)](../ca/README.md) | `ca` | ~10 mln. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 79 | Spanje, Mexico, Argentinië, Colombia | [Spaans (Español)](../es/README.md) | `es` | ~560 mln. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 80 | Spanje, Frankrijk | [Baskisch (Euskara)](../eu/README.md) | `eu` | ~0.8 mln. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 81 | Spanje | [Galicisch (Galego)](../gl/README.md) | `gl` | ~2.4 mln. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 82 | Sri Lanka | [Singalees (සිංහල)](../si/README.md) | `si` | ~17 mln. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 83 | Syrië, Irak, Libanon | [Syrisch (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgisch | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 84 | Tadzjikistan | [Tadzjieks (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 mln. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 85 | Tanzania, Kenia, Oeganda, Congo-Kinshasa | [Swahili (Kiswahili)](../sw/README.md) | `sw` | ~100 mln. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 86 | Thailand | [Thai (ไทย)](../th/README.md) | `th` | ~61 mln. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 87 | Tsjechië | [Tsjechisch (Čeština)](../cs/README.md) | `cs` | ~10.7 mln. | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 88 | Turkije, Irak, Iran, Syrië | [Koerdisch (Kurdî)](../ku/README.md) | `ku` | ~30 mln. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 89 | Turkije, Cyprus | [Turks (Türkçe)](../tr/README.md) | `tr` | ~88 mln. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 90 | Turkmenistan | [Turkmeens (Türkmençe)](../tk/README.md) | `tk` | ~7 mln. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 91 | Vaticaanstad | [Latijn (Latina)](../la/README.md) | `la` | liturgisch | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 92 | Verenigd Koninkrijk | [Welsh (Cymraeg)](../cy/README.md) | `cy` | ~0.9 mln. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 93 | Verenigd Koninkrijk | [Schots-Gaelisch (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 mln. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 94 | Verenigde Staten, Verenigd Koninkrijk, Canada, Australië | [Engels (English)](../en/README.md) | `en` | ~1 500 mln. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 95 | Vietnam | [Vietnamees (Tiếng Việt)](../vi/README.md) | `vi` | ~86 mln. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 96 | Zimbabwe, Mozambique | [Shona (chiShona)](../sn/README.md) | `sn` | ~14 mln. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 97 | Zuid-Afrika, Namibië | [Afrikaans](../af/README.md) | `af` | ~17 mln. | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 98 | Zuid-Afrika | [Xhosa (isiXhosa)](../xh/README.md) | `xh` | ~20 mln. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 99 | Zuid-Afrika | [Zoeloe (isiZulu)](../zu/README.md) | `zu` | ~28 mln. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 100 | Zuid-Korea, Noord-Korea | [Koreaans (한국어)](../ko/README.md) | `ko` | ~82 mln. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 101 | Zweden, Finland | [Zweeds (Svenska)](../sv/README.md) | `sv` | ~10.5 mln. | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 102 | India | [Marathi (मराठी)](../mr/README.md) | `mr` | ~95 mln. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | India | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 mln. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | India | [Assamees (অসমীয়া)](../as/README.md) | `as` | ~15 mln. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | India | [Gujarati (ગુજરાતી)](../gu/README.md) | `gu` | ~60 mln. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | India | [Odia (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 mln. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | India, Sri Lanka, Singapore | [Tamil (தமிழ்)](../tam/README.md) | `tam` | ~85 mln. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | India | [Telugu (తెలుగు)](../te/README.md) | `te` | ~95 mln. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | India | [Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 mln. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | India | [Malayalam (മലയാളം)](../ml/README.md) | `ml` | ~38 mln. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
