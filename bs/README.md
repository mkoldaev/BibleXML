# Biblija — Bosanski (`bs`)

- **Kod jezika**: `bs`
- **XML datoteka**: [`bsbible.xml`](./bsbible.xml) (4.28 MB)
- **Države**: Bosna i Hercegovina
- **Govornici**: ~2.5 mil.
- **Prijevod**: Biblija (Bosanski)
- **Sadržaj**: **66 knjiga**, **1189 poglavlja**, **31 103 stihova**

## XML format (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="bs">Biblija (Bosanski)</version>
	</descripion>
	<chapterviews>
		<chapter name="Poglavlje"/>
		<psalom name="Psalmi"/>
	</chapterviews>
	<booknames>
		<book name="Postanak" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">U početku Bog stvori nebo i zemlju.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("bsbible.xml")  # Učitavanje XML datoteke
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Ispis: knjiga 1, poglavlje 1, stih 1
```

## Karta svjetske pokrivenosti (110 jezika)

![Karta svjetske pokrivenosti (110 jezika)](../world_coverage_110.svg)

## Svih 110 jezika projekta (grupisano po državama)

| # | Država | Jezik | Kod jezika | Govornici | Poglavlja / Stihovi | XML | Prijevod |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afganistan, Pakistan | [Paštu (پښتو)](../ps/README.md) | `ps` | ~55 mil. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Albanija, Kosovo | [Albanski (Shqip)](../sq/README.md) | `sq` | ~7.5 mil. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Armenija | [Armenski (Հայերեն)](../hy/README.md) | `hy` | ~6 mil. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | Azerbejdžan | [Azerbejdžanski (Azərbaycan)](../az/README.md) | `az` | ~35 mil. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 5 | Bangladeš, Indija | [Bengalski (বাংলা)](../bn/README.md) | `bn` | ~270 mil. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 6 | Bjelorusija | [Bjeloruski (Беларуская)](../be/README.md) | `be` | ~6 mil. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 7 | Bosna i Hercegovina | **▶ Bosanski** | `bs` | ~2.5 mil. | 1189 / 31 103 | [`bsbible.xml`](./bsbible.xml) | Biblija (Bosanski) |
| 8 | Brazil, Portugal, Angola, Mozambik | [Portugalski (Português)](../pt/README.md) | `pt` | ~265 mil. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 9 | Bugarska | [Bugarski (Български)](../bg/README.md) | `bg` | ~8 mil. | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 10 | Danska, Grenland | [Danski (Dansk)](../da/README.md) | `da` | ~6 mil. | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 11 | Demokratska Republika Kongo, Kongo | [Lingala (Lingála)](../ln/README.md) | `ln` | ~40 mil. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 12 | Egipat, Saudijska Arabija, Irak, Maroko | [Arapski (العربية)](../ara/README.md) | `ara` | ~380 mil. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 13 | Eritreja, Etiopija | [Tigrinja (ትግርኛ)](../ti/README.md) | `ti` | ~9 mil. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 14 | Estonija | [Estonski (Eesti)](../et/README.md) | `et` | ~1.1 mil. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 15 | Etiopija, Kenija | [Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 mil. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 16 | Etiopija | [Amharski (አማርኛ)](../am/README.md) | `am` | ~57 mil. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 17 | Filipini | [Cebuano](../ceb/README.md) | `ceb` | ~25 mil. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 18 | Filipini | [Filipino (Tagalog)](../tl/README.md) | `tl` | ~83 mil. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 19 | Finska | [Finski (Suomi)](../fi/README.md) | `fi` | ~5.5 mil. | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 20 | Francuska, Belgija, Švicarska, Kanada | [Francuski (Français)](../fr/README.md) | `fr` | ~310 mil. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 21 | Gruzija | [Gruzijski (ქართული)](../ka/README.md) | `ka` | ~4 mil. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 22 | Grčka, Kipar | [Grčki (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 mil. | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 23 | Haiti | [Haićanski kreolski (Kreyòl)](../ht/README.md) | `ht` | ~12 mil. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 24 | Holandija, Belgija, Surinam | [Holandski (Nederlands)](../du/README.md) | `du` | ~25 mil. | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 25 | Hrvatska, Bosna i Hercegovina | [Hrvatski](../hr/README.md) | `hr` | ~5.5 mil. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 26 | Indonezija | [Indonezijski (Bahasa Indonesia)](../id/README.md) | `id` | ~200 mil. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 27 | Indonezija | [Javanski (Basa Jawa)](../jv/README.md) | `jv` | ~80 mil. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 28 | Indonezija | [Sundanski (Basa Sunda)](../su/README.md) | `su` | ~42 mil. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 29 | Iran, Afganistan | [Perzijski (فارسی)](../fa/README.md) | `fa` | ~110 mil. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 30 | Irska | [Irski (Gaeilge)](../ga/README.md) | `ga` | ~1.8 mil. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 31 | Island | [Islandski (Íslenska)](../is/README.md) | `is` | ~0.38 mil. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 32 | Italija, Švicarska | [Italijanski (Italiano)](../it/README.md) | `it` | ~68 mil. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 33 | Izrael | [Hebrejski (עברית)](../heb/README.md) | `heb` | ~9.5 mil. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 34 | Japan | [Japanski (日本語)](../jap/README.md) | `jap` | ~125 mil. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 35 | Južna Koreja, Sjeverna Koreja | [Korejski (한국어)](../ko/README.md) | `ko` | ~82 mil. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 36 | Južnoafrička Republika, Namibija | [Afrikans (Afrikaans)](../af/README.md) | `af` | ~17 mil. | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 37 | Južnoafrička Republika | [Hosa (isiXhosa)](../xh/README.md) | `xh` | ~20 mil. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 38 | Južnoafrička Republika | [Zulu (isiZulu)](../zu/README.md) | `zu` | ~28 mil. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 39 | Kambodža | [Kmerski (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 mil. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 40 | Kazahstan | [Kazaški (Қазақша)](../kk/README.md) | `kk` | ~16 mil. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 41 | Kina, Kazahstan | [Ujgurski (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 mil. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 42 | Kina, Tajvan, Singapur | [Kineski (中文)](../zh/README.md) | `zh` | ~1 140 mil. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 43 | Kirgistan | [Kirgiški (Кыргызча)](../ky/README.md) | `ky` | ~5 mil. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 44 | Laos | [Laoski (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 mil. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 45 | Latvija | [Latvijski (Latviešu)](../lv/README.md) | `lv` | ~1.8 mil. | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 46 | Litvanija | [Litvanski (Lietuvių)](../lt/README.md) | `lt` | ~3 mil. | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 47 | Madagaskar | [Malgaški (Malagasy)](../mg/README.md) | `mg` | ~25 mil. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 48 | Malezija, Brunej, Singapur | [Malajski (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 mil. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 49 | Malta | [Malteški (Malti)](../mt/README.md) | `mt` | ~0.5 mil. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 50 | Mađarska | [Mađarski (Magyar)](../hu/README.md) | `hu` | ~13 mil. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 51 | Međunarodni | [Esperanto](../eo/README.md) | `eo` | ~2 mil. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 52 | Mjanmar | [Burmanski (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 mil. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 53 | Mongolija, Kina | [Mongolski (Монгол)](../mn/README.md) | `mn` | ~6 mil. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 54 | Nepal, Indija, Butan | [Nepalski (नेपाली)](../ne/README.md) | `ne` | ~25 mil. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 55 | Nigerija, Niger, Gana | [Hausa](../ha/README.md) | `ha` | ~75 mil. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 56 | Nigerija | [Igbo](../ig/README.md) | `ig` | ~30 mil. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 57 | Nigerija, Benin, Togo | [Jorubanski (Yorùbá)](../yo/README.md) | `yo` | ~45 mil. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 58 | Njemačka, Austrija, Švicarska | [Njemački (Deutsch)](../de/README.md) | `de` | ~130 mil. | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 59 | Norveška | [Norveški (Norsk)](../no/README.md) | `no` | ~5.5 mil. | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 60 | Novi Zeland | [Maorski (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 mil. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 61 | Pakistan, Indija | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 mil. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 62 | Pakistan, Indija | [Sindi (سنڌي)](../sd/README.md) | `sd` | ~35 mil. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 63 | Pakistan, Indija | [Pandžapski (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 mil. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 64 | Paragvaj, Argentina | [Gvarani (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 mil. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 65 | Peru, Bolivija, Ekvador | [Kečua (Runasimi)](../qu/README.md) | `qu` | ~8 mil. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 66 | Poljska | [Poljski (Polski)](../pl/README.md) | `pl` | ~40 mil. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 67 | Ruanda, Uganda, Demokratska Republika Kongo | [Kinjaruanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 mil. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 68 | Rumunija, Moldavija | [Rumunski (Română)](../ro/README.md) | `ro` | ~24 mil. | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 69 | Rusija | [Baškirski (Башҡортса)](../ba/README.md) | `ba` | ~1.2 mil. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 70 | Rusija | [Čečenski (Нохчийн)](../ce/README.md) | `ce` | ~1.5 mil. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 71 | Rusija, Bjelorusija, Kazahstan | [Ruski (Русский)](../ru/README.md) | `ru` | ~255 mil. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 72 | Rusija, Bjelorusija, Ukrajina, Srbija | [Staroslavenski (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgijski | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 73 | Rusija | [Tatarski (Татарча)](../tt/README.md) | `tt` | ~5 mil. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 74 | Rusija | [Čuvaški (Чӑвашла)](../cv/README.md) | `cv` | ~1 mil. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 75 | Sirija, Irak, Liban | [Sirijski (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgijski | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 76 | Sjedinjene Države, Ujedinjeno Kraljevstvo, Kanada, Australija | [Engleski (English)](../en/README.md) | `en` | ~1 500 mil. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 77 | Sjeverna Makedonija | [Makedonski (Македонски)](../mk/README.md) | `mk` | ~2 mil. | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 78 | Slovačka | [Slovački (Slovenčina)](../sk/README.md) | `sk` | ~5.4 mil. | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 79 | Slovenija | [Slovenski (Slovenščina)](../sl/README.md) | `sl` | ~2.5 mil. | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 80 | Somalija, Etiopija, Džibuti | [Somalski (Soomaali)](../so/README.md) | `so` | ~22 mil. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 81 | Srbija, Crna Gora, Bosna i Hercegovina | [Srpski (Српски)](../sr/README.md) | `sr` | ~9 mil. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 82 | Tadžikistan | [Tadžički (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 mil. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 83 | Tajland | [Tajlandski (ไทย)](../th/README.md) | `th` | ~61 mil. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 84 | Tanzanija, Kenija, Uganda, Demokratska Republika Kongo | [Svahili (Kiswahili)](../sw/README.md) | `sw` | ~100 mil. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 85 | Turkmenistan | [Turkmenski (Türkmençe)](../tk/README.md) | `tk` | ~7 mil. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 86 | Turska, Irak, Iran, Sirija | [Kurdski (Kurdî)](../ku/README.md) | `ku` | ~30 mil. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 87 | Turska, Kipar | [Turski (Türkçe)](../tr/README.md) | `tr` | ~88 mil. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 88 | Ujedinjeno Kraljevstvo | [Velški (Cymraeg)](../cy/README.md) | `cy` | ~0.9 mil. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 89 | Ujedinjeno Kraljevstvo | [Škotski galski (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 mil. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 90 | Ukrajina | [Ukrajinski (Українська)](../uk/README.md) | `uk` | ~35 mil. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 91 | Uzbekistan, Afganistan | [Uzbečki (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 mil. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 92 | Vatikan | [Latinski (Latina)](../la/README.md) | `la` | liturgijski | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 93 | Vijetnam | [Vijetnamski (Tiếng Việt)](../vi/README.md) | `vi` | ~86 mil. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 94 | Zimbabve, Mozambik | [Šona (chiShona)](../sn/README.md) | `sn` | ~14 mil. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 95 | Češka | [Češki (Čeština)](../cs/README.md) | `cs` | ~10.7 mil. | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 96 | Španija, Andora | [Katalonski (Català)](../ca/README.md) | `ca` | ~10 mil. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 97 | Španija, Meksiko, Argentina, Kolumbija | [Španski (Español)](../es/README.md) | `es` | ~560 mil. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 98 | Španija, Francuska | [Baskijski (Euskara)](../eu/README.md) | `eu` | ~0.8 mil. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 99 | Španija | [Galicijski (Galego)](../gl/README.md) | `gl` | ~2.4 mil. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 100 | Šri Lanka | [Sinhaleški (සිංහල)](../si/README.md) | `si` | ~17 mil. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 101 | Švedska, Finska | [Švedski (Svenska)](../sv/README.md) | `sv` | ~10.5 mil. | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 102 | Indija | [Marati (मराठी)](../mr/README.md) | `mr` | ~95 mil. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Indija | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 mil. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Indija | [Asamski (অসমীয়া)](../as/README.md) | `as` | ~15 mil. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Indija | [Gudžarati (ગુજરાતી)](../gu/README.md) | `gu` | ~60 mil. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Indija | [Odija (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 mil. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Indija, Šri Lanka, Singapur | [Tamilski (தமிழ்)](../tam/README.md) | `tam` | ~85 mil. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Indija | [Telugu (తెలుగు)](../te/README.md) | `te` | ~95 mil. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Indija | [Kanada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 mil. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Indija | [Malajalam (മലയാളം)](../ml/README.md) | `ml` | ~38 mil. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
