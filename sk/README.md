# Biblia — Slovenčina (`sk`)

- **Kód jazyka**: `sk`
- **Súbor XML**: [`skbible.xml`](./skbible.xml) (4.47 MB)
- **Krajiny**: Slovensko
- **Hovoriaci**: ~5.4 mil.
- **Preklad**: Katolícky preklad SSV
- **Obsah**: **66 kníh**, **1197 kapitol**, **31 711 veršov**

## Formát XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="sk">Biblia — Katolícky preklad SSV</version>
	</descripion>
	<chapterviews>
		<chapter name="Kapitola"/>
		<psalom name="Žalmy"/>
	</chapterviews>
	<booknames>
		<book name="Genezis" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Na počiatku stvoril Boh nebo a zem.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("skbible.xml")  # Načítanie súboru XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Výpis: kniha 1, kapitola 1, verš 1
```

## Mapa svetového pokrytia (110 jazykov)

![Mapa svetového pokrytia (110 jazykov)](../world_coverage_110.svg)

## Všetkých 110 jazykov projektu (podľa krajín)

| # | Krajina | Jazyk | Kód jazyka | Hovoriaci | Kapitoly / Verše | XML | Preklad |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afganistan, Pakistan | [Paštčina (پښتو)](../ps/README.md) | `ps` | ~55 mil. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Albánsko, Kosovo | [Albánčina (Shqip)](../sq/README.md) | `sq` | ~7.5 mil. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Arménsko | [Arménčina (Հայերեն)](../hy/README.md) | `hy` | ~6 mil. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | Azerbajdžan | [Azerbajdžančina (Azərbaycan)](../az/README.md) | `az` | ~35 mil. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 5 | Bangladéš, India | [Bengálčina (বাংলা)](../bn/README.md) | `bn` | ~270 mil. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 6 | Bielorusko | [Bieloruština (Беларуская)](../be/README.md) | `be` | ~6 mil. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 7 | Bosna a Hercegovina | [Bosniačtina (Bosanski)](../bs/README.md) | `bs` | ~2.5 mil. | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 8 | Brazília, Portugalsko, Angola, Mozambik | [Portugalčina (Português)](../pt/README.md) | `pt` | ~265 mil. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 9 | Bulharsko | [Bulharčina (Български)](../bg/README.md) | `bg` | ~8 mil. | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 10 | Chorvátsko, Bosna a Hercegovina | [Chorvátčina (Hrvatski)](../hr/README.md) | `hr` | ~5.5 mil. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 11 | Dánsko, Grónsko | [Dánčina (Dansk)](../da/README.md) | `da` | ~6 mil. | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 12 | Egypt, Saudská Arábia, Irak, Maroko | [Arabčina (العربية)](../ara/README.md) | `ara` | ~380 mil. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 13 | Eritrea, Etiópia | [Tigriňa (ትግርኛ)](../ti/README.md) | `ti` | ~9 mil. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 14 | Estónsko | [Estónčina (Eesti)](../et/README.md) | `et` | ~1.1 mil. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 15 | Etiópia, Keňa | [Oromčina (Afaan Oromoo)](../om/README.md) | `om` | ~40 mil. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 16 | Etiópia | [Amharčina (አማርኛ)](../am/README.md) | `am` | ~57 mil. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 17 | Filipíny | [Cebuánčina (Cebuano)](../ceb/README.md) | `ceb` | ~25 mil. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 18 | Filipíny | [Filipínčina (Tagalog)](../tl/README.md) | `tl` | ~83 mil. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 19 | Francúzsko, Belgicko, Švajčiarsko, Kanada | [Francúzština (Français)](../fr/README.md) | `fr` | ~310 mil. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 20 | Fínsko | [Fínčina (Suomi)](../fi/README.md) | `fi` | ~5.5 mil. | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 21 | Gruzínsko | [Gruzínčina (ქართული)](../ka/README.md) | `ka` | ~4 mil. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 22 | Grécko, Cyprus | [Gréčtina (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 mil. | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 23 | Haiti | [Haitská kreolčina (Kreyòl)](../ht/README.md) | `ht` | ~12 mil. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 24 | Holandsko, Belgicko, Surinam | [Holandčina (Nederlands)](../du/README.md) | `du` | ~25 mil. | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 25 | Indonézia | [Indonézština (Bahasa Indonesia)](../id/README.md) | `id` | ~200 mil. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 26 | Indonézia | [Jávčina (Basa Jawa)](../jv/README.md) | `jv` | ~80 mil. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 27 | Indonézia | [Sundčina (Basa Sunda)](../su/README.md) | `su` | ~42 mil. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 28 | Irán, Afganistan | [Perzština (فارسی)](../fa/README.md) | `fa` | ~110 mil. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 29 | Island | [Islandčina (Íslenska)](../is/README.md) | `is` | ~0.38 mil. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 30 | Izrael | [Hebrejčina (עברית)](../heb/README.md) | `heb` | ~9.5 mil. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 31 | Japonsko | [Japončina (日本語)](../jap/README.md) | `jap` | ~125 mil. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 32 | Južná Afrika, Namíbia | [Afrikánčina (Afrikaans)](../af/README.md) | `af` | ~17 mil. | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 33 | Južná Afrika | [Xhoština (isiXhosa)](../xh/README.md) | `xh` | ~20 mil. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 34 | Južná Afrika | [Zuluština (isiZulu)](../zu/README.md) | `zu` | ~28 mil. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 35 | Južná Kórea, Severná Kórea | [Kórejčina (한국어)](../ko/README.md) | `ko` | ~82 mil. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 36 | Kambodža | [Khmérčina (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 mil. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 37 | Kazachstan | [Kazaština (Қазақша)](../kk/README.md) | `kk` | ~16 mil. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 38 | Kirgizsko | [Kirgizština (Кыргызча)](../ky/README.md) | `ky` | ~5 mil. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 39 | Konžská demokratická republika, Konžská republika | [Lingalčina (Lingála)](../ln/README.md) | `ln` | ~40 mil. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 40 | Laos | [Laoština (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 mil. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 41 | Litva | [Litovčina (Lietuvių)](../lt/README.md) | `lt` | ~3 mil. | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 42 | Lotyšsko | [Lotyština (Latviešu)](../lv/README.md) | `lv` | ~1.8 mil. | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 43 | Madagaskar | [Malgaština (Malagasy)](../mg/README.md) | `mg` | ~25 mil. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 44 | Malajzia, Brunej, Singapur | [Malajčina (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 mil. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 45 | Malta | [Maltčina (Malti)](../mt/README.md) | `mt` | ~0.5 mil. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 46 | Maďarsko | [Maďarčina (Magyar)](../hu/README.md) | `hu` | ~13 mil. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 47 | Medzinárodný | [Esperanto](../eo/README.md) | `eo` | ~2 mil. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 48 | Mjanmarsko | [Barmčina (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 mil. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 49 | Mongolsko, Čína | [Mongolčina (Монгол)](../mn/README.md) | `mn` | ~6 mil. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 50 | Nemecko, Rakúsko, Švajčiarsko | [Nemčina (Deutsch)](../de/README.md) | `de` | ~130 mil. | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 51 | Nepál, India, Bhután | [Nepálčina (नेपाली)](../ne/README.md) | `ne` | ~25 mil. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 52 | Nigéria, Niger, Ghana | [Hauština (Hausa)](../ha/README.md) | `ha` | ~75 mil. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 53 | Nigéria | [Igboština (Igbo)](../ig/README.md) | `ig` | ~30 mil. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 54 | Nigéria, Benin, Togo | [Jorubčina (Yorùbá)](../yo/README.md) | `yo` | ~45 mil. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 55 | Nový Zéland | [Maorijčina (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 mil. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 56 | Nórsko | [Nórčina (Norsk)](../no/README.md) | `no` | ~5.5 mil. | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 57 | Pakistan, India | [Urdčina (اردو)](../ur/README.md) | `ur` | ~230 mil. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 58 | Pakistan, India | [Sindhčina (سنڌي)](../sd/README.md) | `sd` | ~35 mil. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 59 | Pakistan, India | [Pandžábčina (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 mil. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 60 | Paraguaj, Argentína | [Guaraníjčina (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 mil. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 61 | Peru, Bolívia, Ekvádor | [Kečuánčina (Runasimi)](../qu/README.md) | `qu` | ~8 mil. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 62 | Poľsko | [Poľština (Polski)](../pl/README.md) | `pl` | ~40 mil. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 63 | Rumunsko, Moldavsko | [Rumunčina (Română)](../ro/README.md) | `ro` | ~24 mil. | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 64 | Rusko | [Baškirčina (Башҡортса)](../ba/README.md) | `ba` | ~1.2 mil. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 65 | Rusko | [Čečenčina (Нохчийн)](../ce/README.md) | `ce` | ~1.5 mil. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 66 | Rusko, Bielorusko, Kazachstan | [Ruština (Русский)](../ru/README.md) | `ru` | ~255 mil. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 67 | Rusko, Bielorusko, Ukrajina, Srbsko | [Cirkevná slovančina (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgický | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 68 | Rusko | [Tatárčina (Татарча)](../tt/README.md) | `tt` | ~5 mil. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 69 | Rusko | [Čuvaština (Чӑвашла)](../cv/README.md) | `cv` | ~1 mil. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 70 | Rwanda, Uganda, Konžská demokratická republika | [Rwandčina (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 mil. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 71 | Severné Macedónsko | [Macedónčina (Македонски)](../mk/README.md) | `mk` | ~2 mil. | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 72 | Slovensko | **▶ Slovenčina** | `sk` | ~5.4 mil. | 1197 / 31 711 | [`skbible.xml`](./skbible.xml) | Katolícky preklad SSV |
| 73 | Slovinsko | [Slovinčina (Slovenščina)](../sl/README.md) | `sl` | ~2.5 mil. | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 74 | Somálsko, Etiópia, Džibutsko | [Somálčina (Soomaali)](../so/README.md) | `so` | ~22 mil. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 75 | Spojené kráľovstvo | [Waleština (Cymraeg)](../cy/README.md) | `cy` | ~0.9 mil. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 76 | Spojené kráľovstvo | [Škótska gaelčina (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 mil. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 77 | Spojené štáty, Spojené kráľovstvo, Kanada, Austrália | [Angličtina (English)](../en/README.md) | `en` | ~1 500 mil. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 78 | Srbsko, Čierna Hora, Bosna a Hercegovina | [Srbčina (Српски)](../sr/README.md) | `sr` | ~9 mil. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 79 | Srí Lanka | [Sinhalčina (සිංහල)](../si/README.md) | `si` | ~17 mil. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 80 | Sýria, Irak, Libanon | [Sýrčina (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgický | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 81 | Tadžikistan | [Tadžičtina (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 mil. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 82 | Taliansko, Švajčiarsko | [Taliančina (Italiano)](../it/README.md) | `it` | ~68 mil. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 83 | Tanzánia, Keňa, Uganda, Konžská demokratická republika | [Swahilčina (Kiswahili)](../sw/README.md) | `sw` | ~100 mil. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 84 | Thajsko | [Thajčina (ไทย)](../th/README.md) | `th` | ~61 mil. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 85 | Turecko, Irak, Irán, Sýria | [Kurdčina (Kurdî)](../ku/README.md) | `ku` | ~30 mil. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 86 | Turecko, Cyprus | [Turečtina (Türkçe)](../tr/README.md) | `tr` | ~88 mil. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 87 | Turkménsko | [Turkménčina (Türkmençe)](../tk/README.md) | `tk` | ~7 mil. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 88 | Ukrajina | [Ukrajinčina (Українська)](../uk/README.md) | `uk` | ~35 mil. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 89 | Uzbekistan, Afganistan | [Uzbečtina (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 mil. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 90 | Vatikán | [Latinčina (Latina)](../la/README.md) | `la` | liturgický | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 91 | Vietnam | [Vietnamčina (Tiếng Việt)](../vi/README.md) | `vi` | ~86 mil. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 92 | Zimbabwe, Mozambik | [Šončina (chiShona)](../sn/README.md) | `sn` | ~14 mil. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 93 | Írsko | [Írčina (Gaeilge)](../ga/README.md) | `ga` | ~1.8 mil. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 94 | Česko | [Čeština](../cs/README.md) | `cs` | ~10.7 mil. | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 95 | Čína, Kazachstan | [Ujgurčina (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 mil. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 96 | Čína, Taiwan, Singapur | [Čínština (中文)](../zh/README.md) | `zh` | ~1 140 mil. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 97 | Španielsko, Andorra | [Katalánčina (Català)](../ca/README.md) | `ca` | ~10 mil. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 98 | Španielsko, Mexiko, Argentína, Kolumbia | [Španielčina (Español)](../es/README.md) | `es` | ~560 mil. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 99 | Španielsko, Francúzsko | [Baskičtina (Euskara)](../eu/README.md) | `eu` | ~0.8 mil. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 100 | Španielsko | [Galícijčina (Galego)](../gl/README.md) | `gl` | ~2.4 mil. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 101 | Švédsko, Fínsko | [Švédčina (Svenska)](../sv/README.md) | `sv` | ~10.5 mil. | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 102 | India | [Maráthčina (मराठी)](../mr/README.md) | `mr` | ~95 mil. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | India | [Hindčina (हिन्दी)](../hin/README.md) | `hin` | ~610 mil. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | India | [Ásamčina (অসমীয়া)](../as/README.md) | `as` | ~15 mil. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | India | [Gudžarátčina (ગુજરાતી)](../gu/README.md) | `gu` | ~60 mil. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | India | [Uríjčina (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 mil. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | India, Srí Lanka, Singapur | [Tamilčina (தமிழ்)](../tam/README.md) | `tam` | ~85 mil. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | India | [Telugčina (తెలుగు)](../te/README.md) | `te` | ~95 mil. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | India | [Kannadčina (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 mil. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | India | [Malajálamčina (മലയാളം)](../ml/README.md) | `ml` | ~38 mil. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
