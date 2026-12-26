# Bible — Čeština (`cs`)

- **Kód jazyka**: `cs`
- **Soubor XML**: [`csbible.xml`](./csbible.xml) (4.71 MB)
- **Země**: Česko
- **Mluvčí**: ~10.7 mil.
- **Překlad**: Bible kralická (BKR)
- **Obsah**: **66 knih**, **1189 kapitol**, **31 353 veršů**

## Formát XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="cs">Bible kralická (BKR)</version>
	</descripion>
	<chapterviews>
		<chapter name="Kapitola"/>
		<psalom name="Žalmy"/>
	</chapterviews>
	<booknames>
		<book name="Genesis" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Na počátku stvořil Bůh nebe a zemi.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("csbible.xml")  # Načtení souboru XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Výpis: kniha 1, kapitola 1, verš 1
```

## Mapa světového pokrytí (110 jazyků)

![Mapa světového pokrytí (110 jazyků)](../world_coverage_110.svg)

## Všech 110 jazyků projektu (seskupeno podle zemí)

| # | Země | Jazyk | Kód jazyka | Mluvčí | Kapitoly / Verše | XML | Překlad |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afghánistán, Pákistán | [Paštština (پښتو)](../ps/README.md) | `ps` | ~55 mil. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Albánie, Kosovo | [Albánština (Shqip)](../sq/README.md) | `sq` | ~7.5 mil. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Arménie | [Arménština (Հայերեն)](../hy/README.md) | `hy` | ~6 mil. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | Bangladéš, Indie | [Bengálština (বাংলা)](../bn/README.md) | `bn` | ~270 mil. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 5 | Bosna a Hercegovina | [Bosenština (Bosanski)](../bs/README.md) | `bs` | ~2.5 mil. | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 6 | Brazílie, Portugalsko, Angola, Mosambik | [Portugalština (Português)](../pt/README.md) | `pt` | ~265 mil. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 7 | Bulharsko | [Bulharština (Български)](../bg/README.md) | `bg` | ~8 mil. | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 8 | Bělorusko | [Běloruština (Беларуская)](../be/README.md) | `be` | ~6 mil. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 9 | Chorvatsko, Bosna a Hercegovina | [Chorvatština (Hrvatski)](../hr/README.md) | `hr` | ~5.5 mil. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 10 | Dánsko, Grónsko | [Dánština (Dansk)](../da/README.md) | `da` | ~6 mil. | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 11 | Egypt, Saúdská Arábie, Irák, Maroko | [Arabština (العربية)](../ara/README.md) | `ara` | ~380 mil. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 12 | Eritrea, Etiopie | [Tigrinijština (ትግርኛ)](../ti/README.md) | `ti` | ~9 mil. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 13 | Estonsko | [Estonština (Eesti)](../et/README.md) | `et` | ~1.1 mil. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 14 | Etiopie, Keňa | [Oromština (Afaan Oromoo)](../om/README.md) | `om` | ~40 mil. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 15 | Etiopie | [Amharština (አማርኛ)](../am/README.md) | `am` | ~57 mil. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 16 | Filipíny | [Cebuánština (Cebuano)](../ceb/README.md) | `ceb` | ~25 mil. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 17 | Filipíny | [Filipínština (Tagalog)](../tl/README.md) | `tl` | ~83 mil. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 18 | Finsko | [Finština (Suomi)](../fi/README.md) | `fi` | ~5.5 mil. | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 19 | Francie, Belgie, Švýcarsko, Kanada | [Francouzština (Français)](../fr/README.md) | `fr` | ~310 mil. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 20 | Gruzie | [Gruzínština (ქართული)](../ka/README.md) | `ka` | ~4 mil. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 21 | Haiti | [Haitština (Kreyòl)](../ht/README.md) | `ht` | ~12 mil. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 22 | Indonésie | [Indonéština (Bahasa Indonesia)](../id/README.md) | `id` | ~200 mil. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 23 | Indonésie | [Javánština (Basa Jawa)](../jv/README.md) | `jv` | ~80 mil. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 24 | Indonésie | [Sundština (Basa Sunda)](../su/README.md) | `su` | ~42 mil. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 25 | Irsko | [Irština (Gaeilge)](../ga/README.md) | `ga` | ~1.8 mil. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 26 | Island | [Islandština (Íslenska)](../is/README.md) | `is` | ~0.38 mil. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 27 | Itálie, Švýcarsko | [Italština (Italiano)](../it/README.md) | `it` | ~68 mil. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 28 | Izrael | [Hebrejština (עברית)](../heb/README.md) | `heb` | ~9.5 mil. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 29 | Japonsko | [Japonština (日本語)](../jap/README.md) | `jap` | ~125 mil. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 30 | Jihoafrická republika, Namibie | [Afrikánština (Afrikaans)](../af/README.md) | `af` | ~17 mil. | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 31 | Jihoafrická republika | [Xhoština (isiXhosa)](../xh/README.md) | `xh` | ~20 mil. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 32 | Jihoafrická republika | [Zuluština (isiZulu)](../zu/README.md) | `zu` | ~28 mil. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 33 | Jižní Korea, Severní Korea | [Korejština (한국어)](../ko/README.md) | `ko` | ~82 mil. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 34 | Kambodža | [Khmérština (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 mil. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 35 | Kazachstán | [Kazaština (Қазақша)](../kk/README.md) | `kk` | ~16 mil. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 36 | Kongo – Kinshasa, Kongo – Brazzaville | [Lingalština (Lingála)](../ln/README.md) | `ln` | ~40 mil. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 37 | Kyrgyzstán | [Kyrgyzština (Кыргызча)](../ky/README.md) | `ky` | ~5 mil. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 38 | Laos | [Laoština (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 mil. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 39 | Litva | [Litevština (Lietuvių)](../lt/README.md) | `lt` | ~3 mil. | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 40 | Lotyšsko | [Lotyština (Latviešu)](../lv/README.md) | `lv` | ~1.8 mil. | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 41 | Madagaskar | [Malgaština (Malagasy)](../mg/README.md) | `mg` | ~25 mil. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 42 | Malajsie, Brunej, Singapur | [Malajština (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 mil. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 43 | Malta | [Maltština (Malti)](../mt/README.md) | `mt` | ~0.5 mil. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 44 | Maďarsko | [Maďarština (Magyar)](../hu/README.md) | `hu` | ~13 mil. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 45 | Mezinárodní | [Esperanto](../eo/README.md) | `eo` | ~2 mil. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 46 | Mongolsko, Čína | [Mongolština (Монгол)](../mn/README.md) | `mn` | ~6 mil. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 47 | Myanmar (Barma) | [Barmština (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 mil. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 48 | Nepál, Indie, Bhútán | [Nepálština (नेपाली)](../ne/README.md) | `ne` | ~25 mil. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 49 | Nigérie, Niger, Ghana | [Hauština (Hausa)](../ha/README.md) | `ha` | ~75 mil. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 50 | Nigérie | [Igboština (Igbo)](../ig/README.md) | `ig` | ~30 mil. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 51 | Nigérie, Benin, Togo | [Jorubština (Yorùbá)](../yo/README.md) | `yo` | ~45 mil. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 52 | Nizozemsko, Belgie, Surinam | [Nizozemština (Nederlands)](../du/README.md) | `du` | ~25 mil. | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 53 | Norsko | [Norština (Norsk)](../no/README.md) | `no` | ~5.5 mil. | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 54 | Nový Zéland | [Maorština (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 mil. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 55 | Německo, Rakousko, Švýcarsko | [Němčina (Deutsch)](../de/README.md) | `de` | ~130 mil. | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 56 | Paraguay, Argentina | [Guaranština (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 mil. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 57 | Peru, Bolívie, Ekvádor | [Kečuánština (Runasimi)](../qu/README.md) | `qu` | ~8 mil. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 58 | Polsko | [Polština (Polski)](../pl/README.md) | `pl` | ~40 mil. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 59 | Pákistán, Indie | [Urdština (اردو)](../ur/README.md) | `ur` | ~230 mil. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 60 | Pákistán, Indie | [Sindhština (سنڌي)](../sd/README.md) | `sd` | ~35 mil. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 61 | Pákistán, Indie | [Paňdžábština (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 mil. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 62 | Rumunsko, Moldavsko | [Rumunština (Română)](../ro/README.md) | `ro` | ~24 mil. | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 63 | Rusko | [Baškirština (Башҡортса)](../ba/README.md) | `ba` | ~1.2 mil. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 64 | Rusko | [Čečenština (Нохчийн)](../ce/README.md) | `ce` | ~1.5 mil. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 65 | Rusko, Bělorusko, Kazachstán | [Ruština (Русский)](../ru/README.md) | `ru` | ~255 mil. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 66 | Rusko, Bělorusko, Ukrajina, Srbsko | [Staroslověnština (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgický | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 67 | Rusko | [Tatarština (Татарча)](../tt/README.md) | `tt` | ~5 mil. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 68 | Rusko | [Čuvaština (Чӑвашла)](../cv/README.md) | `cv` | ~1 mil. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 69 | Rwanda, Uganda, Kongo – Kinshasa | [Kiňarwandština (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 mil. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 70 | Severní Makedonie | [Makedonština (Македонски)](../mk/README.md) | `mk` | ~2 mil. | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 71 | Slovensko | [Slovenština (Slovenčina)](../sk/README.md) | `sk` | ~5.4 mil. | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 72 | Slovinsko | [Slovinština (Slovenščina)](../sl/README.md) | `sl` | ~2.5 mil. | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 73 | Somálsko, Etiopie, Džibutsko | [Somálština (Soomaali)](../so/README.md) | `so` | ~22 mil. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 74 | Spojené království | [Velština (Cymraeg)](../cy/README.md) | `cy` | ~0.9 mil. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 75 | Spojené království | [Skotská gaelština (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 mil. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 76 | Spojené státy, Spojené království, Kanada, Austrálie | [Angličtina (English)](../en/README.md) | `en` | ~1 500 mil. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 77 | Srbsko, Černá Hora, Bosna a Hercegovina | [Srbština (Српски)](../sr/README.md) | `sr` | ~9 mil. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 78 | Srí Lanka | [Sinhálština (සිංහල)](../si/README.md) | `si` | ~17 mil. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 79 | Sýrie, Irák, Libanon | [Syrština (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgický | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 80 | Tanzanie, Keňa, Uganda, Kongo – Kinshasa | [Svahilština (Kiswahili)](../sw/README.md) | `sw` | ~100 mil. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 81 | Thajsko | [Thajština (ไทย)](../th/README.md) | `th` | ~61 mil. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 82 | Turecko, Irák, Írán, Sýrie | [Kurdština (Kurdî)](../ku/README.md) | `ku` | ~30 mil. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 83 | Turecko, Kypr | [Turečtina (Türkçe)](../tr/README.md) | `tr` | ~88 mil. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 84 | Turkmenistán | [Turkmenština (Türkmençe)](../tk/README.md) | `tk` | ~7 mil. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 85 | Tádžikistán | [Tádžičtina (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 mil. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 86 | Ukrajina | [Ukrajinština (Українська)](../uk/README.md) | `uk` | ~35 mil. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 87 | Uzbekistán, Afghánistán | [Uzbečtina (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 mil. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 88 | Vatikán | [Latina](../la/README.md) | `la` | liturgický | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 89 | Vietnam | [Vietnamština (Tiếng Việt)](../vi/README.md) | `vi` | ~86 mil. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 90 | Zimbabwe, Mosambik | [Šonština (chiShona)](../sn/README.md) | `sn` | ~14 mil. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 91 | Ázerbájdžán | [Ázerbájdžánština (Azərbaycan)](../az/README.md) | `az` | ~35 mil. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 92 | Írán, Afghánistán | [Perština (فارسی)](../fa/README.md) | `fa` | ~110 mil. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 93 | Česko | **▶ Čeština** | `cs` | ~10.7 mil. | 1189 / 31 353 | [`csbible.xml`](./csbible.xml) | Bible kralická (BKR) |
| 94 | Čína, Kazachstán | [Ujgurština (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 mil. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 95 | Čína, Tchaj-wan, Singapur | [Čínština (中文)](../zh/README.md) | `zh` | ~1 140 mil. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 96 | Řecko, Kypr | [Řečtina (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 mil. | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 97 | Španělsko, Andorra | [Katalánština (Català)](../ca/README.md) | `ca` | ~10 mil. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 98 | Španělsko, Mexiko, Argentina, Kolumbie | [Španělština (Español)](../es/README.md) | `es` | ~560 mil. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 99 | Španělsko, Francie | [Baskičtina (Euskara)](../eu/README.md) | `eu` | ~0.8 mil. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 100 | Španělsko | [Galicijština (Galego)](../gl/README.md) | `gl` | ~2.4 mil. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 101 | Švédsko, Finsko | [Švédština (Svenska)](../sv/README.md) | `sv` | ~10.5 mil. | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 102 | Indie | [Maráthština (मराठी)](../mr/README.md) | `mr` | ~95 mil. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Indie | [Hindština (हिन्दी)](../hin/README.md) | `hin` | ~610 mil. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Indie | [Ásámština (অসমীয়া)](../as/README.md) | `as` | ~15 mil. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Indie | [Gudžarátština (ગુજરાતી)](../gu/README.md) | `gu` | ~60 mil. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Indie | [Urijština (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 mil. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Indie, Srí Lanka, Singapur | [Tamilština (தமிழ்)](../tam/README.md) | `tam` | ~85 mil. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Indie | [Telugština (తెలుగు)](../te/README.md) | `te` | ~95 mil. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Indie | [Kannadština (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 mil. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Indie | [Malajálamština (മലയാളം)](../ml/README.md) | `ml` | ~38 mil. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
