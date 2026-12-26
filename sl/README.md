# Sveto pismo — Slovenščina (`sl`)

- **Koda jezika**: `sl`
- **Datoteka XML**: [`slbible.xml`](./slbible.xml) (4.55 MB)
- **Države**: Slovenija
- **Govorci**: ~2.5 mio.
- **Prevod**: Slovenski standardni prevod
- **Vsebina**: **66 knjig**, **1189 poglavij**, **31 102 vrstic**

## Format XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="sl">Sveto pismo — Slovenski standardni prevod</version>
	</descripion>
	<chapterviews>
		<chapter name="Poglavje"/>
		<psalom name="Psalmi"/>
	</chapterviews>
	<booknames>
		<book name="1 Mojzes" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">V začetku je ustvaril Bog nebesa in zemljo.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("slbible.xml")  # Nalaganje datoteke XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Izpis: knjiga 1, poglavje 1, vrstica 1
```

## Zemljevid svetovne pokritosti (110 jezikov)

![Zemljevid svetovne pokritosti (110 jezikov)](../world_coverage_110.svg)

## Vseh 110 jezikov projekta (razvrščeno po državah)

| # | Država | Jezik | Koda jezika | Govorci | Poglavja / Vrstice | XML | Prevod |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afganistan, Pakistan | [Paštunščina (پښتو)](../ps/README.md) | `ps` | ~55 mio. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Albanija, Kosovo | [Albanščina (Shqip)](../sq/README.md) | `sq` | ~7.5 mio. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Armenija | [Armenščina (Հայերեն)](../hy/README.md) | `hy` | ~6 mio. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | Azerbajdžan | [Azerbajdžanščina (Azərbaycan)](../az/README.md) | `az` | ~35 mio. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 5 | Bangladeš, Indija | [Bengalščina (বাংলা)](../bn/README.md) | `bn` | ~270 mio. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 6 | Belorusija | [Beloruščina (Беларуская)](../be/README.md) | `be` | ~6 mio. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 7 | Bolgarija | [Bolgarščina (Български)](../bg/README.md) | `bg` | ~8 mio. | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 8 | Bosna in Hercegovina | [Bosanščina (Bosanski)](../bs/README.md) | `bs` | ~2.5 mio. | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 9 | Brazilija, Portugalska, Angola, Mozambik | [Portugalščina (Português)](../pt/README.md) | `pt` | ~265 mio. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 10 | Danska, Grenlandija | [Danščina (Dansk)](../da/README.md) | `da` | ~6 mio. | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 11 | Demokratična republika Kongo, Kongo - Brazzaville | [Lingala (Lingála)](../ln/README.md) | `ln` | ~40 mio. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 12 | Egipt, Saudova Arabija, Irak, Maroko | [Arabščina (العربية)](../ara/README.md) | `ara` | ~380 mio. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 13 | Eritreja, Etiopija | [Tigrajščina (ትግርኛ)](../ti/README.md) | `ti` | ~9 mio. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 14 | Estonija | [Estonščina (Eesti)](../et/README.md) | `et` | ~1.1 mio. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 15 | Etiopija, Kenija | [Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 mio. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 16 | Etiopija | [Amharščina (አማርኛ)](../am/README.md) | `am` | ~57 mio. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 17 | Filipini | [Sebuanščina (Cebuano)](../ceb/README.md) | `ceb` | ~25 mio. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 18 | Filipini | [Filipinščina (Tagalog)](../tl/README.md) | `tl` | ~83 mio. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 19 | Finska | [Finščina (Suomi)](../fi/README.md) | `fi` | ~5.5 mio. | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 20 | Francija, Belgija, Švica, Kanada | [Francoščina (Français)](../fr/README.md) | `fr` | ~310 mio. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 21 | Gruzija | [Gruzijščina (ქართული)](../ka/README.md) | `ka` | ~4 mio. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 22 | Grčija, Ciper | [Grščina (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 mio. | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 23 | Haiti | [Haitijska kreolščina (Kreyòl)](../ht/README.md) | `ht` | ~12 mio. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 24 | Hrvaška, Bosna in Hercegovina | [Hrvaščina (Hrvatski)](../hr/README.md) | `hr` | ~5.5 mio. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 25 | Indonezija | [Indonezijščina (Bahasa Indonesia)](../id/README.md) | `id` | ~200 mio. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 26 | Indonezija | [Javanščina (Basa Jawa)](../jv/README.md) | `jv` | ~80 mio. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 27 | Indonezija | [Sundanščina (Basa Sunda)](../su/README.md) | `su` | ~42 mio. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 28 | Iran, Afganistan | [Perzijščina (فارسی)](../fa/README.md) | `fa` | ~110 mio. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 29 | Irska | [Irščina (Gaeilge)](../ga/README.md) | `ga` | ~1.8 mio. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 30 | Islandija | [Islandščina (Íslenska)](../is/README.md) | `is` | ~0.38 mio. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 31 | Italija, Švica | [Italijanščina (Italiano)](../it/README.md) | `it` | ~68 mio. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 32 | Izrael | [Hebrejščina (עברית)](../heb/README.md) | `heb` | ~9.5 mio. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 33 | Japonska | [Japonščina (日本語)](../jap/README.md) | `jap` | ~125 mio. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 34 | Južna Koreja, Severna Koreja | [Korejščina (한국어)](../ko/README.md) | `ko` | ~82 mio. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 35 | Južnoafriška republika, Namibija | [Afrikanščina (Afrikaans)](../af/README.md) | `af` | ~17 mio. | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 36 | Južnoafriška republika | [Koščina (isiXhosa)](../xh/README.md) | `xh` | ~20 mio. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 37 | Južnoafriška republika | [Zulujščina (isiZulu)](../zu/README.md) | `zu` | ~28 mio. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 38 | Kambodža | [Kmerščina (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 mio. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 39 | Kazahstan | [Kazaščina (Қазақша)](../kk/README.md) | `kk` | ~16 mio. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 40 | Kirgizistan | [Kirgiščina (Кыргызча)](../ky/README.md) | `ky` | ~5 mio. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 41 | Kitajska, Kazahstan | [Ujgurščina (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 mio. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 42 | Kitajska, Tajvan, Singapur | [Kitajščina (中文)](../zh/README.md) | `zh` | ~1 140 mio. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 43 | Laos | [Laoščina (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 mio. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 44 | Latvija | [Latvijščina (Latviešu)](../lv/README.md) | `lv` | ~1.8 mio. | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 45 | Litva | [Litovščina (Lietuvių)](../lt/README.md) | `lt` | ~3 mio. | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 46 | Madagaskar | [Malgaščina (Malagasy)](../mg/README.md) | `mg` | ~25 mio. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 47 | Madžarska | [Madžarščina (Magyar)](../hu/README.md) | `hu` | ~13 mio. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 48 | Malezija, Brunej, Singapur | [Malajščina (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 mio. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 49 | Malta | [Malteščina (Malti)](../mt/README.md) | `mt` | ~0.5 mio. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 50 | Mednarodni | [Esperanto](../eo/README.md) | `eo` | ~2 mio. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 51 | Mjanmar (Burma) | [Burmanščina (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 mio. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 52 | Mongolija, Kitajska | [Mongolščina (Монгол)](../mn/README.md) | `mn` | ~6 mio. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 53 | Nemčija, Avstrija, Švica | [Nemščina (Deutsch)](../de/README.md) | `de` | ~130 mio. | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 54 | Nepal, Indija, Butan | [Nepalščina (नेपाली)](../ne/README.md) | `ne` | ~25 mio. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 55 | Nigerija, Niger, Gana | [Havščina (Hausa)](../ha/README.md) | `ha` | ~75 mio. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 56 | Nigerija | [Igboščina (Igbo)](../ig/README.md) | `ig` | ~30 mio. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 57 | Nigerija, Benin, Togo | [Jorubščina (Yorùbá)](../yo/README.md) | `yo` | ~45 mio. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 58 | Nizozemska, Belgija, Surinam | [Nizozemščina (Nederlands)](../du/README.md) | `du` | ~25 mio. | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 59 | Norveška | [Norveščina (Norsk)](../no/README.md) | `no` | ~5.5 mio. | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 60 | Nova Zelandija | [Maorščina (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 mio. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 61 | Pakistan, Indija | [Urdujščina (اردو)](../ur/README.md) | `ur` | ~230 mio. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 62 | Pakistan, Indija | [Sindščina (سنڌي)](../sd/README.md) | `sd` | ~35 mio. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 63 | Pakistan, Indija | [Pandžabščina (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 mio. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 64 | Paragvaj, Argentina | [Gvaranijščina (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 mio. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 65 | Peru, Bolivija, Ekvador | [Kečuanščina (Runasimi)](../qu/README.md) | `qu` | ~8 mio. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 66 | Poljska | [Poljščina (Polski)](../pl/README.md) | `pl` | ~40 mio. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 67 | Romunija, Moldavija | [Romunščina (Română)](../ro/README.md) | `ro` | ~24 mio. | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 68 | Ruanda, Uganda, Demokratična republika Kongo | [Ruandščina (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 mio. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 69 | Rusija | [Baškirščina (Башҡортса)](../ba/README.md) | `ba` | ~1.2 mio. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 70 | Rusija | [Čečenščina (Нохчийн)](../ce/README.md) | `ce` | ~1.5 mio. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 71 | Rusija, Belorusija, Kazahstan | [Ruščina (Русский)](../ru/README.md) | `ru` | ~255 mio. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 72 | Rusija, Belorusija, Ukrajina, Srbija | [Stara cerkvena slovanščina (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgični | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 73 | Rusija | [Tatarščina (Татарча)](../tt/README.md) | `tt` | ~5 mio. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 74 | Rusija | [Čuvaščina (Чӑвашла)](../cv/README.md) | `cv` | ~1 mio. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 75 | Severna Makedonija | [Makedonščina (Македонски)](../mk/README.md) | `mk` | ~2 mio. | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 76 | Sirija, Irak, Libanon | [Sirščina (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgični | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 77 | Slovaška | [Slovaščina (Slovenčina)](../sk/README.md) | `sk` | ~5.4 mio. | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 78 | Slovenija | **▶ Slovenščina** | `sl` | ~2.5 mio. | 1189 / 31 102 | [`slbible.xml`](./slbible.xml) | Slovenski standardni prevod |
| 79 | Somalija, Etiopija, Džibuti | [Somalščina (Soomaali)](../so/README.md) | `so` | ~22 mio. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 80 | Srbija, Črna gora, Bosna in Hercegovina | [Srbščina (Српски)](../sr/README.md) | `sr` | ~9 mio. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 81 | Tadžikistan | [Tadžiščina (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 mio. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 82 | Tajska | [Tajščina (ไทย)](../th/README.md) | `th` | ~61 mio. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 83 | Tanzanija, Kenija, Uganda, Demokratična republika Kongo | [Svahili (Kiswahili)](../sw/README.md) | `sw` | ~100 mio. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 84 | Turkmenistan | [Turkmenščina (Türkmençe)](../tk/README.md) | `tk` | ~7 mio. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 85 | Turčija, Irak, Iran, Sirija | [Kurdščina (Kurdî)](../ku/README.md) | `ku` | ~30 mio. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 86 | Turčija, Ciper | [Turščina (Türkçe)](../tr/README.md) | `tr` | ~88 mio. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 87 | Ukrajina | [Ukrajinščina (Українська)](../uk/README.md) | `uk` | ~35 mio. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 88 | Uzbekistan, Afganistan | [Uzbeščina (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 mio. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 89 | Vatikan | [Latinščina (Latina)](../la/README.md) | `la` | liturgični | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 90 | Vietnam | [Vietnamščina (Tiếng Việt)](../vi/README.md) | `vi` | ~86 mio. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 91 | Združene države Amerike, Združeno kraljestvo, Kanada, Avstralija | [Angleščina (English)](../en/README.md) | `en` | ~1 500 mio. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 92 | Združeno kraljestvo | [Valižanščina (Cymraeg)](../cy/README.md) | `cy` | ~0.9 mio. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 93 | Združeno kraljestvo | [Škotska gelščina (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 mio. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 94 | Zimbabve, Mozambik | [Šonščina (chiShona)](../sn/README.md) | `sn` | ~14 mio. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 95 | Češka | [Češčina (Čeština)](../cs/README.md) | `cs` | ~10.7 mio. | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 96 | Španija, Andora | [Katalonščina (Català)](../ca/README.md) | `ca` | ~10 mio. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 97 | Španija, Mehika, Argentina, Kolumbija | [Španščina (Español)](../es/README.md) | `es` | ~560 mio. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 98 | Španija, Francija | [Baskovščina (Euskara)](../eu/README.md) | `eu` | ~0.8 mio. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 99 | Španija | [Galicijščina (Galego)](../gl/README.md) | `gl` | ~2.4 mio. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 100 | Šrilanka | [Sinhalščina (සිංහල)](../si/README.md) | `si` | ~17 mio. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 101 | Švedska, Finska | [Švedščina (Svenska)](../sv/README.md) | `sv` | ~10.5 mio. | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 102 | Indija | [Maratščina (मराठी)](../mr/README.md) | `mr` | ~95 mio. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Indija | [Hindijščina (हिन्दी)](../hin/README.md) | `hin` | ~610 mio. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Indija | [Asamščina (অসমীয়া)](../as/README.md) | `as` | ~15 mio. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Indija | [Gudžaratščina (ગુજરાતી)](../gu/README.md) | `gu` | ~60 mio. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Indija | [Odijščina (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 mio. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Indija, Šrilanka, Singapur | [Tamilščina (தமிழ்)](../tam/README.md) | `tam` | ~85 mio. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Indija | [Telugijščina (తెలుగు)](../te/README.md) | `te` | ~95 mio. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Indija | [Kanareščina (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 mio. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Indija | [Malajalamščina (മലയാളം)](../ml/README.md) | `ml` | ~38 mio. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
