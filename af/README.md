# Bybel — Afrikaans (`af`)

- **Taalkode**: `af`
- **XML-lêer**: [`afbible.xml`](./afbible.xml) (4.92 MB)
- **Lande**: Suid-Afrika, Namibië
- **Sprekers**: ~17 milj.
- **Vertaling**: Afrikaans 1933/1953
- **Inhoud**: **66 boeke**, **1189 hoofstukke**, **31 203 verse**

## XML-formaat (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="af">Bybel — Afrikaans 1933/1953</version>
	</descripion>
	<chapterviews>
		<chapter name="Hoofstuk"/>
		<psalom name="Psalms"/>
	</chapterviews>
	<booknames>
		<book name="Genesis" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">In die begin het God die hemel en die aarde geskape.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("afbible.xml")  # Laai die XML-lêer
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Druk boek 1, hoofstuk 1, vers 1
```

## Wêrelddekkingkaart (110 tale)

![Wêrelddekkingkaart (110 tale)](../world_coverage_110.svg)

## Al 110 tale van die projek (gegroepeer volgens land)

| # | Land | Taal | Taalkode | Sprekers | Hoofstukke / Verse | XML | Vertaling |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afganistan, Pakistan | [Pasjto (پښتو)](../ps/README.md) | `ps` | ~55 milj. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Albanië, Kosovo | [Albanees (Shqip)](../sq/README.md) | `sq` | ~7.5 milj. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Armenië | [Armeens (Հայերեն)](../hy/README.md) | `hy` | ~6 milj. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | Azerbeidjan | [Azerbeidjans (Azərbaycan)](../az/README.md) | `az` | ~35 milj. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 5 | Bangladesj, Indië | [Bengaals (বাংলা)](../bn/README.md) | `bn` | ~270 milj. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 6 | Belarus | [Belarussies (Беларуская)](../be/README.md) | `be` | ~6 milj. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 7 | Bosnië en Herzegowina | [Bosnies (Bosanski)](../bs/README.md) | `bs` | ~2.5 milj. | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 8 | Brasilië, Portugal, Angola, Mosambiek | [Portugees (Português)](../pt/README.md) | `pt` | ~265 milj. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 9 | Bulgarye | [Bulgaars (Български)](../bg/README.md) | `bg` | ~8 milj. | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 10 | China, Kazakstan | [Uighur (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 milj. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 11 | China, Taiwan, Singapoer | [Chinees (中文)](../zh/README.md) | `zh` | ~1 140 milj. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 12 | Demokratiese Republiek van die Kongo, Kongo - Brazzaville | [Lingaals (Lingála)](../ln/README.md) | `ln` | ~40 milj. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 13 | Denemarke, Groenland | [Deens (Dansk)](../da/README.md) | `da` | ~6 milj. | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 14 | Duitsland, Oostenryk, Switserland | [Duits (Deutsch)](../de/README.md) | `de` | ~130 milj. | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 15 | Egipte, Saoedi-Arabië, Irak, Marokko | [Arabies (العربية)](../ara/README.md) | `ara` | ~380 milj. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 16 | Eritrea, Ethiopië | [Tigrinya (ትግርኛ)](../ti/README.md) | `ti` | ~9 milj. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 17 | Estland | [Estnies (Eesti)](../et/README.md) | `et` | ~1.1 milj. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 18 | Ethiopië, Kenia | [Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 milj. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 19 | Ethiopië | [Amharies (አማርኛ)](../am/README.md) | `am` | ~57 milj. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 20 | Filippyne | [Cebuano](../ceb/README.md) | `ceb` | ~25 milj. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 21 | Filippyne | [Filippyns (Tagalog)](../tl/README.md) | `tl` | ~83 milj. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 22 | Finland | [Fins (Suomi)](../fi/README.md) | `fi` | ~5.5 milj. | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 23 | Frankryk, België, Switserland, Kanada | [Frans (Français)](../fr/README.md) | `fr` | ~310 milj. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 24 | Georgië | [Georgies (ქართული)](../ka/README.md) | `ka` | ~4 milj. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 25 | Griekeland, Siprus | [Grieks (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 milj. | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 26 | Haïti | [Haïtiaans (Kreyòl)](../ht/README.md) | `ht` | ~12 milj. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 27 | Hongarye | [Hongaars (Magyar)](../hu/README.md) | `hu` | ~13 milj. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 28 | Ierland | [Iers (Gaeilge)](../ga/README.md) | `ga` | ~1.8 milj. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 29 | Indonesië | [Indonesies (Bahasa Indonesia)](../id/README.md) | `id` | ~200 milj. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 30 | Indonesië | [Javaans (Basa Jawa)](../jv/README.md) | `jv` | ~80 milj. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 31 | Indonesië | [Sundanees (Basa Sunda)](../su/README.md) | `su` | ~42 milj. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 32 | Internasionaal | [Esperanto](../eo/README.md) | `eo` | ~2 milj. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 33 | Iran, Afganistan | [Persies (فارسی)](../fa/README.md) | `fa` | ~110 milj. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 34 | Israel | [Hebreeus (עברית)](../heb/README.md) | `heb` | ~9.5 milj. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 35 | Italië, Switserland | [Italiaans (Italiano)](../it/README.md) | `it` | ~68 milj. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 36 | Japan | [Japannees (日本語)](../jap/README.md) | `jap` | ~125 milj. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 37 | Kambodja | [Khmer (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 milj. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 38 | Kazakstan | [Kazaks (Қазақша)](../kk/README.md) | `kk` | ~16 milj. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 39 | Kirgistan | [Kirgisies (Кыргызча)](../ky/README.md) | `ky` | ~5 milj. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 40 | Kroasië, Bosnië en Herzegowina | [Kroaties (Hrvatski)](../hr/README.md) | `hr` | ~5.5 milj. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 41 | Laos | [Lao (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 milj. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 42 | Letland | [Letties (Latviešu)](../lv/README.md) | `lv` | ~1.8 milj. | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 43 | Litaue | [Litaus (Lietuvių)](../lt/README.md) | `lt` | ~3 milj. | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 44 | Madagaskar | [Malgassies (Malagasy)](../mg/README.md) | `mg` | ~25 milj. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 45 | Maleisië, Broenei, Singapoer | [Maleis (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 milj. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 46 | Malta | [Maltees (Malti)](../mt/README.md) | `mt` | ~0.5 milj. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 47 | Mianmar (Birma) | [Birmaans (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 milj. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 48 | Mongolië, China | [Mongools (Монгол)](../mn/README.md) | `mn` | ~6 milj. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 49 | Nederland, België, Suriname | [Nederlands](../du/README.md) | `du` | ~25 milj. | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 50 | Nepal, Indië, Bhoetan | [Nepalees (नेपाली)](../ne/README.md) | `ne` | ~25 milj. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 51 | Nieu-Seeland | [Maori (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 milj. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 52 | Nigerië, Niger, Ghana | [Hausa](../ha/README.md) | `ha` | ~75 milj. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 53 | Nigerië | [Igbo](../ig/README.md) | `ig` | ~30 milj. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 54 | Nigerië, Benin, Togo | [Yoruba (Yorùbá)](../yo/README.md) | `yo` | ~45 milj. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 55 | Noord-Macedonië | [Masedonies (Македонски)](../mk/README.md) | `mk` | ~2 milj. | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 56 | Noorweë | [Noors (Norsk)](../no/README.md) | `no` | ~5.5 milj. | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 57 | Oekraïne | [Oekraïens (Українська)](../uk/README.md) | `uk` | ~35 milj. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 58 | Oesbekistan, Afganistan | [Oezbeeks (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 milj. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 59 | Pakistan, Indië | [Oerdoe (اردو)](../ur/README.md) | `ur` | ~230 milj. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 60 | Pakistan, Indië | [Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 milj. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 61 | Pakistan, Indië | [Pandjabi (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 milj. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 62 | Paraguay, Argentinië | [Guarani (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 milj. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 63 | Peru, Bolivië, Ecuador | [Quechua (Runasimi)](../qu/README.md) | `qu` | ~8 milj. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 64 | Pole | [Pools (Polski)](../pl/README.md) | `pl` | ~40 milj. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 65 | Roemenië, Moldowa | [Roemeens (Română)](../ro/README.md) | `ro` | ~24 milj. | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 66 | Rusland | [Baskir (Башҡортса)](../ba/README.md) | `ba` | ~1.2 milj. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 67 | Rusland | [Tsjetsjeens (Нохчийн)](../ce/README.md) | `ce` | ~1.5 milj. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 68 | Rusland, Belarus, Kazakstan | [Russies (Русский)](../ru/README.md) | `ru` | ~255 milj. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 69 | Rusland, Belarus, Oekraïne, Serwië | [Kerkslawies (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgies | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 70 | Rusland | [Tataars (Татарча)](../tt/README.md) | `tt` | ~5 milj. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 71 | Rusland | [Chuvash (Чӑвашла)](../cv/README.md) | `cv` | ~1 milj. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 72 | Rwanda, Uganda, Demokratiese Republiek van die Kongo | [Rwandees (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 milj. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 73 | Serwië, Montenegro, Bosnië en Herzegowina | [Serwies (Српски)](../sr/README.md) | `sr` | ~9 milj. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 74 | Sirië, Irak, Libanon | [Siries (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgies | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 75 | Slowakye | [Slowaaks (Slovenčina)](../sk/README.md) | `sk` | ~5.4 milj. | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 76 | Slowenië | [Sloweens (Slovenščina)](../sl/README.md) | `sl` | ~2.5 milj. | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 77 | Somalië, Ethiopië, Djiboeti | [Somalies (Soomaali)](../so/README.md) | `so` | ~22 milj. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 78 | Spanje, Andorra | [Katalaans (Català)](../ca/README.md) | `ca` | ~10 milj. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 79 | Spanje, Meksiko, Argentinië, Colombië | [Spaans (Español)](../es/README.md) | `es` | ~560 milj. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 80 | Spanje, Frankryk | [Baskies (Euskara)](../eu/README.md) | `eu` | ~0.8 milj. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 81 | Spanje | [Galisies (Galego)](../gl/README.md) | `gl` | ~2.4 milj. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 82 | Sri Lanka | [Sinhala (සිංහල)](../si/README.md) | `si` | ~17 milj. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 83 | Suid-Afrika, Namibië | **▶ Afrikaans** | `af` | ~17 milj. | 1189 / 31 203 | [`afbible.xml`](./afbible.xml) | Afrikaans 1933/1953 |
| 84 | Suid-Afrika | [Xhosa (isiXhosa)](../xh/README.md) | `xh` | ~20 milj. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 85 | Suid-Afrika | [Zoeloe (isiZulu)](../zu/README.md) | `zu` | ~28 milj. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 86 | Suid-Korea, Noord-Korea | [Koreaans (한국어)](../ko/README.md) | `ko` | ~82 milj. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 87 | Swede, Finland | [Sweeds (Svenska)](../sv/README.md) | `sv` | ~10.5 milj. | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 88 | Tadjikistan | [Tadjiks (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 milj. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 89 | Tanzanië, Kenia, Uganda, Demokratiese Republiek van die Kongo | [Swahili (Kiswahili)](../sw/README.md) | `sw` | ~100 milj. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 90 | Thailand | [Thai (ไทย)](../th/README.md) | `th` | ~61 milj. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 91 | Tsjeggië | [Tsjeggies (Čeština)](../cs/README.md) | `cs` | ~10.7 milj. | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 92 | Turkmenistan | [Turkmeens (Türkmençe)](../tk/README.md) | `tk` | ~7 milj. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 93 | Turkye, Irak, Iran, Sirië | [Koerdies (Kurdî)](../ku/README.md) | `ku` | ~30 milj. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 94 | Turkye, Siprus | [Turks (Türkçe)](../tr/README.md) | `tr` | ~88 milj. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 95 | Vatikaanstad | [Latyn (Latina)](../la/README.md) | `la` | liturgies | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 96 | Verenigde Koninkryk | [Wallies (Cymraeg)](../cy/README.md) | `cy` | ~0.9 milj. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 97 | Verenigde Koninkryk | [Skotse Gallies (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 milj. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 98 | Verenigde State van Amerika, Verenigde Koninkryk, Kanada, Australië | [Engels (English)](../en/README.md) | `en` | ~1 500 milj. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 99 | Viëtnam | [Viëtnamees (Tiếng Việt)](../vi/README.md) | `vi` | ~86 milj. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 100 | Ysland | [Yslands (Íslenska)](../is/README.md) | `is` | ~0.38 milj. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 101 | Zimbabwe, Mosambiek | [Shona (chiShona)](../sn/README.md) | `sn` | ~14 milj. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 102 | Indië | [Marathi (मराठी)](../mr/README.md) | `mr` | ~95 milj. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Indië | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 milj. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Indië | [Assamees (অসমীয়া)](../as/README.md) | `as` | ~15 milj. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Indië | [Goedjarati (ગુજરાતી)](../gu/README.md) | `gu` | ~60 milj. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Indië | [Oriya (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 milj. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Indië, Sri Lanka, Singapoer | [Tamil (தமிழ்)](../tam/README.md) | `tam` | ~85 milj. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Indië | [Teloegoe (తెలుగు)](../te/README.md) | `te` | ~95 milj. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Indië | [Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 milj. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Indië | [Malabaars (മലയാളം)](../ml/README.md) | `ml` | ~38 milj. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
