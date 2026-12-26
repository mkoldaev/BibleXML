# Kitab Suci — Basa Jawa (`jv`)

- **Kodhe basa**: `jv`
- **Berkas XML**: [`jvbible.xml`](./jvbible.xml) (5.78 MB)
- **Negara**: Indonésia
- **Panutur**: ~80 yuta
- **Terjemahan**: Kitab Suci (LAI)
- **Isi**: **66 kitab**, **1189 bab**, **31 172 ayat**

## Format XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="jv">Kitab Suci (LAI)</version>
	</descripion>
	<chapterviews>
		<chapter name="Bab"/>
		<psalom name="Jabur"/>
	</chapterviews>
	<booknames>
		<book name="Purwaning Dumadi" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Ing jaman kawitan Gusti Allah nitahake langit lan bumi.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("jvbible.xml")  # Muat berkas XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Tampilake kitab 1, bab 1, ayat 1
```

## Peta Cakupan Donya (110 Basa)

![Peta Cakupan Donya (110 Basa)](../world_coverage_110.svg)

## Kabeh 110 Basa Proyek (miturut negara)

| # | Negara | Basa | Kodhe basa | Panutur | Bab / Ayat | XML | Terjemahan |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afganistan, Pakistan | [Pashto (پښتو)](../ps/README.md) | `ps` | ~55 yuta | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Afrika Kidul, Namibia | [Afrika (Afrikaans)](../af/README.md) | `af` | ~17 yuta | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 3 | Afrika Kidul | [Xhosa (isiXhosa)](../xh/README.md) | `xh` | ~20 yuta | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 4 | Afrika Kidul | [Zulu (isiZulu)](../zu/README.md) | `zu` | ~28 yuta | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 5 | Albani, Kosovo | [Albania (Shqip)](../sq/README.md) | `sq` | ~7.5 yuta | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 6 | Amérika Sarékat, Karajan Manunggal, Kanada, Ostrali | [Inggris (English)](../en/README.md) | `en` | ~1 500 yuta | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 7 | Arménia | [Armenia (Հայերեն)](../hy/README.md) | `hy` | ~6 yuta | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 8 | Azerbaijan | [Azerbaijan (Azərbaycan)](../az/README.md) | `az` | ~35 yuta | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 9 | Banggaladésa, Indhia | [Bengali (বাংলা)](../bn/README.md) | `bn` | ~270 yuta | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 10 | Bosnia lan Hèrségovina | [Bosnia lan Hercegovina (Bosanski)](../bs/README.md) | `bs` | ~2.5 yuta | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 11 | Brasil, Portugal, Angola, Mosambik | [Portugis (Português)](../pt/README.md) | `pt` | ~265 yuta | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 12 | Bulgari | [Bulgaria (Български)](../bg/README.md) | `bg` | ~8 yuta | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 13 | Bélarus | [Belarus (Беларуская)](../be/README.md) | `be` | ~6 yuta | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 14 | Céko | [Ceska (Čeština)](../cs/README.md) | `cs` | ~10.7 yuta | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 15 | Dhènemarken, Greenland | [Dansk](../da/README.md) | `da` | ~6 yuta | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 16 | Finlan | [Suomi](../fi/README.md) | `fi` | ~5.5 yuta | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 17 | Grikenlan, Siprus | [Yunani (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 yuta | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 18 | Géorgia | [Georgia (ქართული)](../ka/README.md) | `ka` | ~4 yuta | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 19 | Haiti | [Kreol Haiti (Kreyòl)](../ht/README.md) | `ht` | ~12 yuta | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 20 | Honggari | [Hungaria (Magyar)](../hu/README.md) | `hu` | ~13 yuta | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 21 | Indonésia | [Indonesia (Bahasa Indonesia)](../id/README.md) | `id` | ~200 yuta | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 22 | Indonésia | **▶ Jawa (Basa Jawa)** | `jv` | ~80 yuta | 1189 / 31 172 | [`jvbible.xml`](./jvbible.xml) | Kitab Suci (LAI) |
| 23 | Indonésia | [Sunda (Basa Sunda)](../su/README.md) | `su` | ~42 yuta | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 24 | Internasional | [Esperanto](../eo/README.md) | `eo` | ~2 yuta | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 25 | Iran, Afganistan | [Persia (فارسی)](../fa/README.md) | `fa` | ~110 yuta | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 26 | Israèl | [Ibrani (עברית)](../heb/README.md) | `heb` | ~9.5 yuta | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 27 | Itali, Switserlan | [Italia (Italiano)](../it/README.md) | `it` | ~68 yuta | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 28 | Jepang | [Jepang (日本語)](../jap/README.md) | `jap` | ~125 yuta | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 29 | Jérman, Ostenrik, Switserlan | [Jérman (Deutsch)](../de/README.md) | `de` | ~130 yuta | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 30 | Kamboja | [Khmer (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 yuta | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 31 | Karajan Manunggal | [Welsh (Cymraeg)](../cy/README.md) | `cy` | ~0.9 yuta | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 32 | Karajan Manunggal | [Gaulia (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 yuta | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 33 | Kasakstan | [Kazakh (Қазақша)](../kk/README.md) | `kk` | ~16 yuta | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 34 | Kirgistan | [Kirgis (Кыргызча)](../ky/README.md) | `ky` | ~5 yuta | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 35 | Kongo - Kinshasa, Kongo - Brassaville | [Lingala (Lingála)](../ln/README.md) | `ln` | ~40 yuta | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 36 | Koréa Kidul, Korea Lor | [Korea (한국어)](../ko/README.md) | `ko` | ~82 yuta | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 37 | Kroasia, Bosnia lan Hèrségovina | [Kroasia (Hrvatski)](../hr/README.md) | `hr` | ~5.5 yuta | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 38 | Kutha Vatikan | [Latin (Latina)](../la/README.md) | `la` | liturgi | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 39 | Laos | [Laos (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 yuta | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 40 | Latvia | [Latvia (Latviešu)](../lv/README.md) | `lv` | ~1.8 yuta | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 41 | Litowen | [Lithuania (Lietuvių)](../lt/README.md) | `lt` | ~3 yuta | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 42 | Madagaskar | [Malagasi (Malagasy)](../mg/README.md) | `mg` | ~25 yuta | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 43 | Malaysia, Brunéi, Singapura | [Melayu (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 yuta | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 44 | Malta | [Malta (Malti)](../mt/README.md) | `mt` | ~0.5 yuta | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 45 | Mesir, Arab Saudi, Irak, Maroko | [Arab (العربية)](../ara/README.md) | `ara` | ~380 yuta | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 46 | Mongolia, Tyongkok | [Mongolia (Монгол)](../mn/README.md) | `mn` | ~6 yuta | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 47 | Myanmar (Burma) | [Myanmar (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 yuta | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 48 | Nigéria, Nigér, Ghana | [Hausa](../ha/README.md) | `ha` | ~75 yuta | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 49 | Nigéria | [Iqbo (Igbo)](../ig/README.md) | `ig` | ~30 yuta | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 50 | Nigéria, Bénin, Togo | [Yoruba (Yorùbá)](../yo/README.md) | `yo` | ~45 yuta | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 51 | Nurwègen | [Norwegia (Norsk)](../no/README.md) | `no` | ~5.5 yuta | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 52 | Népal, Indhia, Bhutan | [Nepal (नेपाली)](../ne/README.md) | `ne` | ~25 yuta | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 53 | Pakistan, Indhia | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 yuta | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 54 | Pakistan, Indhia | [Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 yuta | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 55 | Pakistan, Indhia | [Punjab (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 yuta | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 56 | Paraguay, Argèntina | [Avañe'ẽ](../gn/README.md) | `gn` | ~6.5 yuta | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 57 | Peru, Bolivia, Ékuadhor | [Quechua (Runasimi)](../qu/README.md) | `qu` | ~8 yuta | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 58 | Pilipina | [Cebuano](../ceb/README.md) | `ceb` | ~25 yuta | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 59 | Pilipina | [Tagalog](../tl/README.md) | `tl` | ~83 yuta | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 60 | Polen | [Polandia (Polski)](../pl/README.md) | `pl` | ~40 yuta | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 61 | Prancis, Bèlgi, Switserlan, Kanada | [Prancis (Français)](../fr/README.md) | `fr` | ~310 yuta | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 62 | Ruméni, Moldova | [Rumania (Română)](../ro/README.md) | `ro` | ~24 yuta | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 63 | Rusia | [Башҡортса](../ba/README.md) | `ba` | ~1.2 yuta | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 64 | Rusia | [Chechen (Нохчийн)](../ce/README.md) | `ce` | ~1.5 yuta | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 65 | Rusia, Bélarus, Kasakstan | [Rusia (Русский)](../ru/README.md) | `ru` | ~255 yuta | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 66 | Rusia, Bélarus, Ukrania, Sèrbi | [Slavia Gerejani (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgi | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 67 | Rusia | [Tatar (Татарча)](../tt/README.md) | `tt` | ~5 yuta | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 68 | Rusia | [Чӑвашла](../cv/README.md) | `cv` | ~1 yuta | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 69 | Rwanda, Uganda, Kongo - Kinshasa | [Kinyarwanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 yuta | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 70 | Républik Irlan | [Irlandia (Gaeilge)](../ga/README.md) | `ga` | ~1.8 yuta | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 71 | Républik Makédonia Lor | [Makedonia (Македонски)](../mk/README.md) | `mk` | ~2 yuta | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 72 | Selandia Anyar | [Maori (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 yuta | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 73 | Sepanyol, Andora | [Katala (Català)](../ca/README.md) | `ca` | ~10 yuta | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 74 | Sepanyol, Mèksiko, Argèntina, Kolombia | [Spanyol (Español)](../es/README.md) | `es` | ~560 yuta | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 75 | Sepanyol, Prancis | [Basque (Euskara)](../eu/README.md) | `eu` | ~0.8 yuta | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 76 | Sepanyol | [Galisia (Galego)](../gl/README.md) | `gl` | ~2.4 yuta | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 77 | Simbabwe, Mosambik | [Shona (chiShona)](../sn/README.md) | `sn` | ~14 yuta | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 78 | Slovénia | [Slovenia (Slovenščina)](../sl/README.md) | `sl` | ~2.5 yuta | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 79 | Slowak | [Slowakia (Slovenčina)](../sk/README.md) | `sk` | ~5.4 yuta | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 80 | Somalia, Étiopia, Jibuti | [Somalia (Soomaali)](../so/README.md) | `so` | ~22 yuta | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 81 | Sri Lanka | [Sinhala (සිංහල)](../si/README.md) | `si` | ~17 yuta | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 82 | Suriah, Irak, Libanon | [ܣܘܪܝܝܐ](../syr/README.md) | `syr` | liturgi | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 83 | Swèdhen, Finlan | [Swedia (Svenska)](../sv/README.md) | `sv` | ~10.5 yuta | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 84 | Sèrbi, Montenégro, Bosnia lan Hèrségovina | [Serbia (Српски)](../sr/README.md) | `sr` | ~9 yuta | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 85 | Tajikistan | [Tajik (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 yuta | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 86 | Tanah Thai | [Thailand (ไทย)](../th/README.md) | `th` | ~61 yuta | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 87 | Tansania, Kénya, Uganda, Kongo - Kinshasa | [Swahili (Kiswahili)](../sw/README.md) | `sw` | ~100 yuta | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 88 | Turki, Irak, Iran, Suriah | [Kurdis (Kurdî)](../ku/README.md) | `ku` | ~30 yuta | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 89 | Turki, Siprus | [Turki (Türkçe)](../tr/README.md) | `tr` | ~88 yuta | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 90 | Turkménistan | [Turkmen (Türkmençe)](../tk/README.md) | `tk` | ~7 yuta | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 91 | Tyongkok, Kasakstan | [Uighur (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 yuta | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 92 | Tyongkok, Taiwan, Singapura | [Tyonghwa (中文)](../zh/README.md) | `zh` | ~1 140 yuta | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 93 | Ukrania | [Ukraina (Українська)](../uk/README.md) | `uk` | ~35 yuta | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 94 | Usbèkistan, Afganistan | [Uzbek (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 yuta | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 95 | Viètnam | [Vietnam (Tiếng Việt)](../vi/README.md) | `vi` | ~86 yuta | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 96 | Walanda, Bèlgi, Suriname | [Walanda (Nederlands)](../du/README.md) | `du` | ~25 yuta | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 97 | Èslan | [Islandia (Íslenska)](../is/README.md) | `is` | ~0.38 yuta | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 98 | Éritréa, Étiopia | [Tigrinya (ትግርኛ)](../ti/README.md) | `ti` | ~9 yuta | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 99 | Éstonia | [Estonia (Eesti)](../et/README.md) | `et` | ~1.1 yuta | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 100 | Étiopia, Kénya | [Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 yuta | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 101 | Étiopia | [Amharik (አማርኛ)](../am/README.md) | `am` | ~57 yuta | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 102 | Indhia | [Marathi (मराठी)](../mr/README.md) | `mr` | ~95 yuta | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Indhia | [India (हिन्दी)](../hin/README.md) | `hin` | ~610 yuta | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Indhia | [Assam (অসমীয়া)](../as/README.md) | `as` | ~15 yuta | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Indhia | [Gujarat (ગુજરાતી)](../gu/README.md) | `gu` | ~60 yuta | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Indhia | [Odia (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 yuta | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Indhia, Sri Lanka, Singapura | [Tamil (தமிழ்)](../tam/README.md) | `tam` | ~85 yuta | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Indhia | [Telugu (తెలుగు)](../te/README.md) | `te` | ~95 yuta | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Indhia | [Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 yuta | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Indhia | [Malayalam (മലയാളം)](../ml/README.md) | `ml` | ~38 yuta | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
