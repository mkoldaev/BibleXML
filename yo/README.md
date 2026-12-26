# Bíbélì Mímọ́ — Yorùbá (`yo`)

- **Kóòdù èdè**: `yo`
- **Fáìlì XML**: [`yobible.xml`](./yobible.xml) (5.79 MB)
- **Àwọn orílẹ̀-èdè**: Nàìjíríà, Bẹ̀nẹ̀, Togo
- **Àwọn olùsọ̀rọ̀**: ~45 M
- **Ìtumọ̀**: Bíbélì Mímọ́ (2010)
- **Àkóónú**: **66 ìwé**, **1189 orí**, **31 101 ẹsẹ**

## Ìrísí XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="yo">Bíbélì Mímọ́ (2010)</version>
	</descripion>
	<chapterviews>
		<chapter name="Orí"/>
		<psalom name="O. Daf"/>
	</chapterviews>
	<booknames>
		<book name="Gẹn" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Ní ìbẹ̀rẹ̀, nígbà tí Ọlọrun dá ọ̀run ati ayé,</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("yobible.xml")  # Ṣí fáìlì XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Fi ìwé 1, orí 1, ẹsẹ 1 hàn
```

## Máàpù àgbáyé (èdè 110)

![Máàpù àgbáyé (èdè 110)](../world_coverage_110.svg)

## Gbogbo èdè 110 ti iṣẹ́ yìí (nípa orílẹ̀-èdè)

| # | Orílẹ̀-èdè | Èdè | Kóòdù èdè | Àwọn olùsọ̀rọ̀ | Orí / Ẹsẹ | XML | Ìtumọ̀ |
|---:|---|---|---|---:|---:|---|---|
| 1 | Ailandi | [Èdè Ireland (Gaeilge)](../ga/README.md) | `ga` | ~1.8 M | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 2 | Améníà | [Èdè Ile Armenia (Հայերեն)](../hy/README.md) | `hy` | ~6 M | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 3 | Amẹrikà, Gẹ̀ẹ́sì, Kánádà, Ástràlìá | [Èdè Gẹ̀ẹ́sì (English)](../en/README.md) | `en` | ~1 500 M | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 4 | Ariwa Kọria, Guusu Kọria | [Èdè Kòríà (한국어)](../ko/README.md) | `ko` | ~82 M | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 5 | Asẹ́bájánì | [Èdè Azerbaijani (Azərbaycan)](../az/README.md) | `az` | ~35 M | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 6 | Aṣilandi | [Èdè Icelandic (Íslenska)](../is/README.md) | `is` | ~0.38 M | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 7 | Bàràsílì, Pọ́túgà, Ààngólà, Moṣamibiku | [Èdè Pọtogí (Português)](../pt/README.md) | `pt` | ~265 M | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 8 | Bángáládésì, India | [Èdè Bengali (বাংলা)](../bn/README.md) | `bn` | ~270 M | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 9 | Bélárúsì | [Èdè Belarusi (Беларуская)](../be/README.md) | `be` | ~6 M | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 10 | Bùùgáríà | [Èdè Bugaria (Български)](../bg/README.md) | `bg` | ~8 M | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 11 | Bọ̀síníà àti Ẹtisẹgófínà | [Èdè Bosnia (Bosanski)](../bs/README.md) | `bs` | ~2.5 M | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 12 | Dẹ́mákì, Gerelandi | [Èdè Ilẹ̀ Denmark (Dansk)](../da/README.md) | `da` | ~6 M | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 13 | Eritira, Etopia | [Èdè Tigrinya (ትግርኛ)](../ti/README.md) | `ti` | ~9 M | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 14 | Esitonia | [Èdè Estonia (Eesti)](../et/README.md) | `et` | ~1.1 M | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 15 | Etopia, Kenya | [Òròmọ́ (Afaan Oromoo)](../om/README.md) | `om` | ~40 M | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 16 | Etopia | [Èdè Amariki (አማርኛ)](../am/README.md) | `am` | ~57 M | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 17 | Faranse, Bégíọ́mù, switiṣilandi, Kánádà | [Èdè Faransé (Français)](../fr/README.md) | `fr` | ~310 M | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 18 | Filandi | [Èdè Finisi (Suomi)](../fi/README.md) | `fi` | ~5.5 M | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 19 | Filipini | [Èdè Cebuano (Cebuano)](../ceb/README.md) | `ceb` | ~25 M | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 20 | Filipini | [Èdè Filipino (Tagalog)](../tl/README.md) | `tl` | ~83 M | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 21 | Fẹtinami | [Èdè Jetinamu (Tiếng Việt)](../vi/README.md) | `vi` | ~86 M | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 22 | Geriisi, Kúrúsì | [Èdè Giriki (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 M | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 23 | Gúúṣù Áfíríkà, Namibia | [Èdè Afrikani (Afrikaans)](../af/README.md) | `af` | ~17 M | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 24 | Gúúṣù Áfíríkà | [Èdè Xhosa (isiXhosa)](../xh/README.md) | `xh` | ~20 M | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 25 | Gúúṣù Áfíríkà | [Èdè Ṣulu (isiZulu)](../zu/README.md) | `zu` | ~28 M | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 26 | Gẹ̀ẹ́sì | [Èdè Welshi (Cymraeg)](../cy/README.md) | `cy` | ~0.9 M | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 27 | Gẹ̀ẹ́sì | [Èdè Gaelik ti Ilu Scotland (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 M | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 28 | Gọgia | [Èdè Georgia (ქართული)](../ka/README.md) | `ka` | ~4 M | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 29 | Haati | [Haitian Creole (Kreyòl)](../ht/README.md) | `ht` | ~12 M | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 30 | Hungari | [Èdè Hungaria (Magyar)](../hu/README.md) | `hu` | ~13 M | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 31 | Indonesia | [Èdè Indonéṣíà (Bahasa Indonesia)](../id/README.md) | `id` | ~200 M | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 32 | Indonesia | [Èdè Javanasi (Basa Jawa)](../jv/README.md) | `jv` | ~80 M | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 33 | Indonesia | [Èdè Sudanísì (Basa Sunda)](../su/README.md) | `su` | ~42 M | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 34 | Irani, Àfùgànístánì | [Èdè Pasia (فارسی)](../fa/README.md) | `fa` | ~110 M | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 35 | Iserẹli | [Èdè Heberu (עברית)](../heb/README.md) | `heb` | ~9.5 M | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 36 | Itáli, switiṣilandi | [Èdè Ítálì (Italiano)](../it/README.md) | `it` | ~68 M | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 37 | Japani | [Èdè Jàpáànù (日本語)](../jap/README.md) | `jap` | ~125 M | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 38 | Jámánì, Asítíríà, switiṣilandi | [Èdè Jámánì (Deutsch)](../de/README.md) | `de` | ~130 M | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 39 | Kaṣaṣatani | [Kaṣakì (Қазақша)](../kk/README.md) | `kk` | ~16 M | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 40 | Kuriṣisitani | [Kírígíìsì (Кыргызча)](../ky/README.md) | `ky` | ~5 M | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 41 | Kàmùbódíà | [Èdè kameri (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 M | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 42 | Kòróátíà, Bọ̀síníà àti Ẹtisẹgófínà | [Èdè Kroatia (Hrvatski)](../hr/README.md) | `hr` | ~5.5 M | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 43 | Kóńgò – Kinshasa, Kóńgò – Brazaville | [Lìǹgálà (Lingála)](../ln/README.md) | `ln` | ~40 M | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 44 | Laosi | [Láò (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 M | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 45 | Latifia | [Èdè Latvianu (Latviešu)](../lv/README.md) | `lv` | ~1.8 M | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 46 | Lituania | [Èdè Lithuania (Lietuvių)](../lt/README.md) | `lt` | ~3 M | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 47 | Madasika | [Malagasì (Malagasy)](../mg/README.md) | `mg` | ~25 M | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 48 | Malasia, Búrúnẹ́lì, Singapo | [Èdè Malaya (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 M | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 49 | Malata | [Èdè Malta (Malti)](../mt/README.md) | `mt` | ~0.5 M | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 50 | Manamari | [Èdè Bumiisi (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 M | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 51 | Mogolia, Ṣáínà | [Mòngólíà (Монгол)](../mn/README.md) | `mn` | ~6 M | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 52 | Nedalandi, Bégíọ́mù, Surinami | [Èdè Dọ́ọ̀ṣì (Nederlands)](../du/README.md) | `du` | ~25 M | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 53 | Nepa, India, Bútánì | [Èdè Nepali (नेपाली)](../ne/README.md) | `ne` | ~25 M | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 54 | Nàìjíríà, Nàìjá, Gana | [Èdè Hausa (Hausa)](../ha/README.md) | `ha` | ~75 M | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 55 | Nàìjíríà | [Èdè Yíbò (Igbo)](../ig/README.md) | `ig` | ~30 M | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 56 | Nàìjíríà, Bẹ̀nẹ̀, Togo | **▶ Èdè Yorùbá (Yorùbá)** | `yo` | ~45 M | 1189 / 31 101 | [`yobible.xml`](./yobible.xml) | Bíbélì Mímọ́ (2010) |
| 57 | Nṣibẹkisitani, Àfùgànístánì | [Èdè Uzbek (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 M | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 58 | Nọọwii | [Èdè Norway (Norsk)](../no/README.md) | `no` | ~5.5 M | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 59 | Pakisitan, India | [Èdè Udu (اردو)](../ur/README.md) | `ur` | ~230 M | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 60 | Pakisitan, India | [Èdè Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 M | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 61 | Pakisitan, India | [Èdè Punjabi (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 M | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 62 | Paraguye, Agentínà | [Èdè Guarani (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 M | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 63 | Peru, Bọ̀lífíyà, Ekuádò | [Kúẹ́ńjùà (Runasimi)](../qu/README.md) | `qu` | ~8 M | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 64 | Polandi | [Èdè Póláǹdì (Polski)](../pl/README.md) | `pl` | ~40 M | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 65 | Romaniya, Modofia | [Èdè Romania (Română)](../ro/README.md) | `ro` | ~24 M | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 66 | Ruwanda, Uganda, Kóńgò – Kinshasa | [Èdè Ruwanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 M | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 67 | Rọṣia | [Башҡортса](../ba/README.md) | `ba` | ~1.2 M | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 68 | Rọṣia | [Èdè Chechen (Нохчийн)](../ce/README.md) | `ce` | ~1.5 M | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 69 | Rọṣia, Bélárúsì, Kaṣaṣatani | [Èdè Rọ́ṣíà (Русский)](../ru/README.md) | `ru` | ~255 M | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 70 | Rọṣia, Bélárúsì, Ukarini, Sẹ́bíà | [Èdè Síláfííkì Ilé Ìjọ́sìn (Словѣ́ньскъ)](../cu/README.md) | `cu` | ìsìn | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 71 | Rọṣia | [Tatarí (Татарча)](../tt/README.md) | `tt` | ~5 M | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 72 | Rọṣia | [Чӑвашла](../cv/README.md) | `cv` | ~1 M | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 73 | Silofakia | [Èdè Slovaki (Slovenčina)](../sk/README.md) | `sk` | ~5.4 M | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 74 | Silofania | [Èdè Slovenia (Slovenščina)](../sl/README.md) | `sl` | ~2.5 M | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 75 | Sipani, Ààndórà | [Èdè Catala (Català)](../ca/README.md) | `ca` | ~10 M | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 76 | Sipani, Mesiko, Agentínà, Kòlómíbìa | [Èdè Sípáníìṣì (Español)](../es/README.md) | `es` | ~560 M | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 77 | Sipani, Faranse | [Èdè Baski (Euskara)](../eu/README.md) | `eu` | ~0.8 M | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 78 | Sipani | [Èdè Galicia (Galego)](../gl/README.md) | `gl` | ~2.4 M | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 79 | Siri Lanka | [Èdè Sinhalese (සිංහල)](../si/README.md) | `si` | ~17 M | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 80 | Siria, Iraki, Lebanoni | [ܣܘܪܝܝܐ](../syr/README.md) | `syr` | ìsìn | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 81 | Somalia, Etopia, Díbọ́ótì | [Èdè ara Somalia (Soomaali)](../so/README.md) | `so` | ~22 M | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 82 | Swidini, Filandi | [Èdè Suwidiisi (Svenska)](../sv/README.md) | `sv` | ~10.5 M | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 83 | Sẹ́bíà, Montenegro, Bọ̀síníà àti Ẹtisẹgófínà | [Èdè Serbia (Српски)](../sr/README.md) | `sr` | ~9 M | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 84 | Tailandi | [Èdè Tai (ไทย)](../th/README.md) | `th` | ~61 M | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 85 | Takisitani | [Tàjíìkì (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 M | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 86 | Tàǹsáníà, Kenya, Uganda, Kóńgò – Kinshasa | [Èdè Swahili (Kiswahili)](../sw/README.md) | `sw` | ~100 M | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 87 | Tọọki, Iraki, Irani, Siria | [Kọdiṣì (Kurdî)](../ku/README.md) | `ku` | ~30 M | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 88 | Tọọki, Kúrúsì | [Èdè Tọọkisi (Türkçe)](../tr/README.md) | `tr` | ~88 M | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 89 | Tọọkimenisita | [Èdè Turkmen (Türkmençe)](../tk/README.md) | `tk` | ~7 M | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 90 | Ukarini | [Èdè Ukania (Українська)](../uk/README.md) | `uk` | ~35 M | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 91 | Àfùgànístánì, Pakisitan | [Páshítò (پښتو)](../ps/README.md) | `ps` | ~55 M | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 92 | Àgbáyé | [Èdè Esperanto (Esperanto)](../eo/README.md) | `eo` | ~2 M | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 93 | Àlùbàníánì, Kòsófò | [Èdè Albania (Shqip)](../sq/README.md) | `sq` | ~7.5 M | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 94 | Àríwá Macedonia | [Èdè Macedonia (Македонски)](../mk/README.md) | `mk` | ~2 M | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 95 | Égípítì, Saudi Arabia, Iraki, Moroko | [Èdè Árábìkì (العربية)](../ara/README.md) | `ara` | ~380 M | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 96 | Ìlú Vatican | [Èdè Latini (Latina)](../la/README.md) | `la` | ìsìn | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 97 | Ṣilandi Titun | [Màórì (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 M | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 98 | Ṣimibabe, Moṣamibiku | [Ṣọnà (chiShona)](../sn/README.md) | `sn` | ~14 M | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 99 | Ṣáínà, Kaṣaṣatani | [Yúgọ̀ (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 M | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 100 | Ṣáínà, Taiwani, Singapo | [Edè Ṣáínà (中文)](../zh/README.md) | `zh` | ~1 140 M | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 101 | Ṣẹ́ẹ́kì | [Èdè Seeki (Čeština)](../cs/README.md) | `cs` | ~10.7 M | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 102 | India | [Èdè marathi (मराठी)](../mr/README.md) | `mr` | ~95 M | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | India | [Èdè Híńdì (हिन्दी)](../hin/README.md) | `hin` | ~610 M | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | India | [Èdè Ti Assam (অসমীয়া)](../as/README.md) | `as` | ~15 M | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | India | [Èdè Gujarati (ગુજરાતી)](../gu/README.md) | `gu` | ~60 M | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | India | [Òdíà (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 M | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | India, Siri Lanka, Singapo | [Èdè Tamili (தமிழ்)](../tam/README.md) | `tam` | ~85 M | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | India | [Èdè Telugu (తెలుగు)](../te/README.md) | `te` | ~95 M | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | India | [Èdè Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 M | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | India | [Málàyálámù (മലയാളം)](../ml/README.md) | `ml` | ~38 M | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
