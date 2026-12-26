# Bibla — Shqip (`sq`)

- **Kodi i gjuhës**: `sq`
- **Skedari XML**: [`sqbible.xml`](./sqbible.xml) (5.13 MB)
- **Vendet**: Shqipëri, Kosovë
- **Folësit**: ~7.5 mln
- **Përkthimi**: Bibla Shqip
- **Përmbajtja**: **66 libra**, **1189 kapituj**, **31 375 vargje**

## Formati XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="sq">Bibla Shqip</version>
	</descripion>
	<chapterviews>
		<chapter name="Kapitulli"/>
		<psalom name="Psalmet"/>
	</chapterviews>
	<booknames>
		<book name="Zanafilla" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Në fillim Perëndia krijoi qiejt dhe tokën.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("sqbible.xml")  # Ngarko skedarin XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Shfaq librin 1, kapitullin 1, vargun 1
```

## Harta e mbulimit botëror (110 gjuhë)

![Harta e mbulimit botëror (110 gjuhë)](../world_coverage_110.svg)

## Të 110 gjuhët e projektit (të grupuara sipas vendit)

| # | Vendi | Gjuha | Kodi i gjuhës | Folësit | Kapituj / Vargje | XML | Përkthimi |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afganistan, Pakistan | [Pashtoisht (پښتو)](../ps/README.md) | `ps` | ~55 mln | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Afrika e Jugut, Namibi | [Afrikanisht (Afrikaans)](../af/README.md) | `af` | ~17 mln | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 3 | Afrika e Jugut | [Xhosaisht (isiXhosa)](../xh/README.md) | `xh` | ~20 mln | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 4 | Afrika e Jugut | [Zuluisht (isiZulu)](../zu/README.md) | `zu` | ~28 mln | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 5 | Armeni | [Armenisht (Հայերեն)](../hy/README.md) | `hy` | ~6 mln | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 6 | Azerbajxhan | [Azerbajxhanisht (Azərbaycan)](../az/README.md) | `az` | ~35 mln | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 7 | Bangladesh, Indi | [Bengalisht (বাংলা)](../bn/README.md) | `bn` | ~270 mln | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 8 | Bjellorusi | [Bjellorusisht (Беларуская)](../be/README.md) | `be` | ~6 mln | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 9 | Bosnjë-Hercegovinë | [Boshnjakisht (Bosanski)](../bs/README.md) | `bs` | ~2.5 mln | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 10 | Brazil, Portugali, Angolë, Mozambik | [Portugalisht (Português)](../pt/README.md) | `pt` | ~265 mln | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 11 | Bullgari | [Bullgarisht (Български)](../bg/README.md) | `bg` | ~8 mln | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 12 | Danimarkë, Grënlandë | [Danisht (Dansk)](../da/README.md) | `da` | ~6 mln | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 13 | Egjipt, Arabi Saudite, Irak, Marok | [Arabisht (العربية)](../ara/README.md) | `ara` | ~380 mln | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 14 | Eritre, Etiopi | [Tigrinjaisht (ትግርኛ)](../ti/README.md) | `ti` | ~9 mln | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 15 | Estoni | [Estonisht (Eesti)](../et/README.md) | `et` | ~1.1 mln | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 16 | Etiopi, Kenia | [Oromoisht (Afaan Oromoo)](../om/README.md) | `om` | ~40 mln | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 17 | Etiopi | [Amarisht (አማርኛ)](../am/README.md) | `am` | ~57 mln | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 18 | Filipine | [Sebuanisht (Cebuano)](../ceb/README.md) | `ceb` | ~25 mln | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 19 | Filipine | [Filipinisht (Tagalog)](../tl/README.md) | `tl` | ~83 mln | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 20 | Finlandë | [Finlandisht (Suomi)](../fi/README.md) | `fi` | ~5.5 mln | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 21 | Francë, Belgjikë, Zvicër, Kanada | [Frëngjisht (Français)](../fr/README.md) | `fr` | ~310 mln | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 22 | Gjeorgji | [Gjeorgjisht (ქართული)](../ka/README.md) | `ka` | ~4 mln | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 23 | Gjermani, Austri, Zvicër | [Gjermanisht (Deutsch)](../de/README.md) | `de` | ~130 mln | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 24 | Greqi, Qipro | [Greqisht (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 mln | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 25 | Haiti | [Haitisht (Kreyòl)](../ht/README.md) | `ht` | ~12 mln | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 26 | Holandë, Belgjikë, Surinami | [Holandisht (Nederlands)](../du/README.md) | `du` | ~25 mln | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 27 | Hungari | [Hungarisht (Magyar)](../hu/README.md) | `hu` | ~13 mln | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 28 | Indonezi | [Indonezisht (Bahasa Indonesia)](../id/README.md) | `id` | ~200 mln | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 29 | Indonezi | [Javanisht (Basa Jawa)](../jv/README.md) | `jv` | ~80 mln | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 30 | Indonezi | [Sundanisht (Basa Sunda)](../su/README.md) | `su` | ~42 mln | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 31 | Iran, Afganistan | [Persisht (فارسی)](../fa/README.md) | `fa` | ~110 mln | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 32 | Irlandë | [Irlandisht (Gaeilge)](../ga/README.md) | `ga` | ~1.8 mln | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 33 | Islandë | [Islandisht (Íslenska)](../is/README.md) | `is` | ~0.38 mln | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 34 | Itali, Zvicër | [Italisht (Italiano)](../it/README.md) | `it` | ~68 mln | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 35 | Izrael | [Hebraisht (עברית)](../heb/README.md) | `heb` | ~9.5 mln | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 36 | Japoni | [Japonisht (日本語)](../jap/README.md) | `jap` | ~125 mln | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 37 | Kamboxhia | [Kmerisht (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 mln | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 38 | Kazakistan | [Kazakisht (Қазақша)](../kk/README.md) | `kk` | ~16 mln | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 39 | Kinë, Kazakistan | [Ujgurisht (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 mln | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 40 | Kinë, Tajvan, Singapor | [Kinezisht (中文)](../zh/README.md) | `zh` | ~1 140 mln | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 41 | Kirgizi | [Kirgizisht (Кыргызча)](../ky/README.md) | `ky` | ~5 mln | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 42 | Kongo-Kinshasa, Kongo-Brazavilë | [Lingalisht (Lingála)](../ln/README.md) | `ln` | ~40 mln | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 43 | Kore e Jugut, Kore e Veriut | [Koreanisht (한국어)](../ko/README.md) | `ko` | ~82 mln | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 44 | Kroaci, Bosnjë-Hercegovinë | [Kroatisht (Hrvatski)](../hr/README.md) | `hr` | ~5.5 mln | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 45 | Laos | [Laosisht (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 mln | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 46 | Letoni | [Letonisht (Latviešu)](../lv/README.md) | `lv` | ~1.8 mln | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 47 | Lituani | [Lituanisht (Lietuvių)](../lt/README.md) | `lt` | ~3 mln | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 48 | Madagaskar | [Madagaskarisht (Malagasy)](../mg/README.md) | `mg` | ~25 mln | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 49 | Malajzi, Brunei, Singapor | [Malajisht (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 mln | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 50 | Maltë | [Maltisht (Malti)](../mt/README.md) | `mt` | ~0.5 mln | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 51 | Maqedonia e Veriut | [Maqedonisht (Македонски)](../mk/README.md) | `mk` | ~2 mln | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 52 | Mbretëria e Bashkuar | [Uellsisht (Cymraeg)](../cy/README.md) | `cy` | ~0.9 mln | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 53 | Mbretëria e Bashkuar | [Galishte skoceze (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 mln | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 54 | Mianmar (Burmë) | [Birmanisht (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 mln | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 55 | Mongoli, Kinë | [Mongolisht (Монгол)](../mn/README.md) | `mn` | ~6 mln | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 56 | Ndërkombëtar | [Esperanto](../eo/README.md) | `eo` | ~2 mln | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 57 | Nepal, Indi, Butan | [Nepalisht (नेपाली)](../ne/README.md) | `ne` | ~25 mln | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 58 | Nigeri, Niger, Ganë | [Hausisht (Hausa)](../ha/README.md) | `ha` | ~75 mln | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 59 | Nigeri | [Igboisht (Igbo)](../ig/README.md) | `ig` | ~30 mln | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 60 | Nigeri, Benin, Togo | [Jorubaisht (Yorùbá)](../yo/README.md) | `yo` | ~45 mln | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 61 | Norvegji | [Norvegjisht (Norsk)](../no/README.md) | `no` | ~5.5 mln | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 62 | Pakistan, Indi | [Urduisht (اردو)](../ur/README.md) | `ur` | ~230 mln | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 63 | Pakistan, Indi | [Sindisht (سنڌي)](../sd/README.md) | `sd` | ~35 mln | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 64 | Pakistan, Indi | [Punxhabisht (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 mln | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 65 | Paraguai, Argjentinë | [Guaranisht (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 mln | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 66 | Peru, Bolivi, Ekuador | [Keçuaisht (Runasimi)](../qu/README.md) | `qu` | ~8 mln | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 67 | Poloni | [Polonisht (Polski)](../pl/README.md) | `pl` | ~40 mln | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 68 | Ruandë, Ugandë, Kongo-Kinshasa | [Kiniaruandisht (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 mln | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 69 | Rumani, Moldavi | [Rumanisht (Română)](../ro/README.md) | `ro` | ~24 mln | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 70 | Rusi | [Bashkirisht (Башҡортса)](../ba/README.md) | `ba` | ~1.2 mln | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 71 | Rusi | [Çeçenisht (Нохчийн)](../ce/README.md) | `ce` | ~1.5 mln | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 72 | Rusi, Bjellorusi, Kazakistan | [Rusisht (Русский)](../ru/README.md) | `ru` | ~255 mln | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 73 | Rusi, Bjellorusi, Ukrainë, Serbi | [Sllavishte kishtare (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgjike | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 74 | Rusi | [Tatarisht (Татарча)](../tt/README.md) | `tt` | ~5 mln | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 75 | Rusi | [Çuvashisht (Чӑвашла)](../cv/README.md) | `cv` | ~1 mln | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 76 | Serbi, Mal i Zi, Bosnjë-Hercegovinë | [Serbisht (Српски)](../sr/README.md) | `sr` | ~9 mln | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 77 | SHBA, Mbretëria e Bashkuar, Kanada, Australi | [Anglisht (English)](../en/README.md) | `en` | ~1 500 mln | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 78 | Shqipëri, Kosovë | **▶ Shqip** | `sq` | ~7.5 mln | 1189 / 31 375 | [`sqbible.xml`](./sqbible.xml) | Bibla Shqip |
| 79 | Siri, Irak, Liban | [Siriakisht (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgjike | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 80 | Sllovaki | [Sllovakisht (Slovenčina)](../sk/README.md) | `sk` | ~5.4 mln | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 81 | Slloveni | [Sllovenisht (Slovenščina)](../sl/README.md) | `sl` | ~2.5 mln | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 82 | Somali, Etiopi, Xhibuti | [Somalisht (Soomaali)](../so/README.md) | `so` | ~22 mln | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 83 | Spanjë, Andorrë | [Katalonisht (Català)](../ca/README.md) | `ca` | ~10 mln | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 84 | Spanjë, Meksikë, Argjentinë, Kolumbi | [Spanjisht (Español)](../es/README.md) | `es` | ~560 mln | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 85 | Spanjë, Francë | [Baskisht (Euskara)](../eu/README.md) | `eu` | ~0.8 mln | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 86 | Spanjë | [Galicisht (Galego)](../gl/README.md) | `gl` | ~2.4 mln | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 87 | Sri-Lankë | [Sinhalisht (සිංහල)](../si/README.md) | `si` | ~17 mln | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 88 | Suedi, Finlandë | [Suedisht (Svenska)](../sv/README.md) | `sv` | ~10.5 mln | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 89 | Tajlandë | [Tajlandisht (ไทย)](../th/README.md) | `th` | ~61 mln | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 90 | Tanzani, Kenia, Ugandë, Kongo-Kinshasa | [Suahilisht (Kiswahili)](../sw/README.md) | `sw` | ~100 mln | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 91 | Taxhikistan | [Taxhikisht (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 mln | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 92 | Turkmenistan | [Turkmenisht (Türkmençe)](../tk/README.md) | `tk` | ~7 mln | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 93 | Turqi, Irak, Iran, Siri | [Kurdisht (Kurdî)](../ku/README.md) | `ku` | ~30 mln | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 94 | Turqi, Qipro | [Turqisht (Türkçe)](../tr/README.md) | `tr` | ~88 mln | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 95 | Ukrainë | [Ukrainisht (Українська)](../uk/README.md) | `uk` | ~35 mln | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 96 | Uzbekistan, Afganistan | [Uzbekisht (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 mln | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 97 | Vatikan | [Latinisht (Latina)](../la/README.md) | `la` | liturgjike | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 98 | Vietnam | [Vietnamisht (Tiếng Việt)](../vi/README.md) | `vi` | ~86 mln | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 99 | Zelandë e Re | [Maorisht (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 mln | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 100 | Zimbabve, Mozambik | [Shonisht (chiShona)](../sn/README.md) | `sn` | ~14 mln | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 101 | Çeki | [Çekisht (Čeština)](../cs/README.md) | `cs` | ~10.7 mln | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 102 | Indi | [Maratisht (मराठी)](../mr/README.md) | `mr` | ~95 mln | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Indi | [Indisht (हिन्दी)](../hin/README.md) | `hin` | ~610 mln | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Indi | [Asamezisht (অসমীয়া)](../as/README.md) | `as` | ~15 mln | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Indi | [Guxharatisht (ગુજરાતી)](../gu/README.md) | `gu` | ~60 mln | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Indi | [Odisht (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 mln | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Indi, Sri-Lankë, Singapor | [Tamilisht (தமிழ்)](../tam/README.md) | `tam` | ~85 mln | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Indi | [Teluguisht (తెలుగు)](../te/README.md) | `te` | ~95 mln | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Indi | [Kanadisht (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 mln | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Indi | [Malajalamisht (മലയാളം)](../ml/README.md) | `ml` | ~38 mln | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
