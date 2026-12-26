# Ny Baiboly — Malagasy (`mg`)

- **Kaody fiteny**: `mg`
- **Rakitra XML**: [`mgbible.xml`](./mgbible.xml) (5.17 MB)
- **Firenena**: Madagasikara
- **Mpiteny**: ~25 M
- **Fandikan-teny**: Ny Baiboly (1865)
- **Votoatiny**: **66 boky**, **1188 toko**, **30 951 andininy**

## Endrika XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="mg">Ny Baiboly (1865)</version>
	</descripion>
	<chapterviews>
		<chapter name="Toko"/>
		<psalom name="Salamo"/>
	</chapterviews>
	<booknames>
		<book name="Genesisy" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Tamin'ny voalohany Andriamanitra nahary ny lanitra sy ny tany.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("mgbible.xml")  # Sokafy ny rakitra XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Asehoy ny boky 1, toko 1, andininy 1
```

## Sarintany maneran-tany (fiteny 110)

![Sarintany maneran-tany (fiteny 110)](../world_coverage_110.svg)

## Ireo fiteny 110 rehetra (voasokajy araka ny firenena)

| # | Firenena | Fiteny | Kaody fiteny | Mpiteny | Toko / Andininy | XML | Fandikan-teny |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afghanistan, Pakistan | [پښتو](../ps/README.md) | `ps` | ~55 M | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Afrika Atsimo, Namibia | [Afrikaans](../af/README.md) | `af` | ~17 M | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 3 | Afrika Atsimo | [isiXhosa](../xh/README.md) | `xh` | ~20 M | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 4 | Afrika Atsimo | [Zolò (isiZulu)](../zu/README.md) | `zu` | ~28 M | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 5 | Albania, Kosovo | [Shqip](../sq/README.md) | `sq` | ~7.5 M | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 6 | Alemaina, Aotrisy, Soisa | [Alemanina (Deutsch)](../de/README.md) | `de` | ~130 M | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 7 | Angletera | [Cymraeg](../cy/README.md) | `cy` | ~0.9 M | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 8 | Angletera | [Gàidhlig](../gd/README.md) | `gd` | ~0.1 M | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 9 | Armenia | [Հայերեն](../hy/README.md) | `hy` | ~6 M | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 10 | Azerbaidjan | [Azərbaycan](../az/README.md) | `az` | ~35 M | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 11 | Bangladesy, Indy | [Bengali (বাংলা)](../bn/README.md) | `bn` | ~270 M | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 12 | Belarosy | [Bielorosy (Беларуская)](../be/README.md) | `be` | ~6 M | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 13 | Biolgaria | [Biolgara (Български)](../bg/README.md) | `bg` | ~8 M | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 14 | Bosnia sy Herzegovina | [Bosanski](../bs/README.md) | `bs` | ~2.5 M | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 15 | Brezila, Pôrtiogala, Angola, Mozambika | [Portiogey (Português)](../pt/README.md) | `pt` | ~265 M | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 16 | Danmarka, Groenland | [Dansk](../da/README.md) | `da` | ~6 M | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 17 | Ejypta, Arabia saodita, Irak, Marôka | [Arabo (العربية)](../ara/README.md) | `ara` | ~380 M | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 18 | Eritrea, Ethiopia | [ትግርኛ](../ti/README.md) | `ti` | ~9 M | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 19 | Espaina, Andorra | [Català](../ca/README.md) | `ca` | ~10 M | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 20 | Espaina, Meksika, Arzantina, Kôlômbia | [Espaniola (Español)](../es/README.md) | `es` | ~560 M | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 21 | Espaina, Frantsa | [Euskara](../eu/README.md) | `eu` | ~0.8 M | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 22 | Espaina | [Galego](../gl/README.md) | `gl` | ~2.4 M | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 23 | Estonia | [Eesti](../et/README.md) | `et` | ~1.1 M | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 24 | Etazonia, Angletera, Kanada, Aostralia | [Anglisy (English)](../en/README.md) | `en` | ~1 500 M | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 25 | Ethiopia, Kenya | [Afaan Oromoo](../om/README.md) | `om` | ~40 M | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 26 | Ethiopia | [Amharika (አማርኛ)](../am/README.md) | `am` | ~57 M | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 27 | Filipina | [Cebuano](../ceb/README.md) | `ceb` | ~25 M | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 28 | Filipina | [Tagalog](../tl/README.md) | `tl` | ~83 M | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 29 | Finlandy | [Suomi](../fi/README.md) | `fi` | ~5.5 M | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 30 | Firenen’i Vatikana | [Latina](../la/README.md) | `la` | litorjika | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 31 | Frantsa, Belzika, Soisa, Kanada | [Frantsay (Français)](../fr/README.md) | `fr` | ~310 M | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 32 | Gresy, Sypra | [Grika (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 M | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 33 | Haiti | [Kreyòl](../ht/README.md) | `ht` | ~12 M | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 34 | Holanda, Belzika, Sorinam | [Holandey (Nederlands)](../du/README.md) | `du` | ~25 M | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 35 | Hongria | [Hongroà (Magyar)](../hu/README.md) | `hu` | ~13 M | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 36 | Indonezia | [Indonezianina (Bahasa Indonesia)](../id/README.md) | `id` | ~200 M | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 37 | Indonezia | [Javaney (Basa Jawa)](../jv/README.md) | `jv` | ~80 M | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 38 | Indonezia | [Basa Sunda](../su/README.md) | `su` | ~42 M | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 39 | Iraisam-pirenena | [Esperanto](../eo/README.md) | `eo` | ~2 M | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 40 | Iran, Afghanistan | [Persa (فارسی)](../fa/README.md) | `fa` | ~110 M | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 41 | Irlandy | [Gaeilge](../ga/README.md) | `ga` | ~1.8 M | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 42 | Islandy | [Íslenska](../is/README.md) | `is` | ~0.38 M | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 43 | Israely | [עברית](../heb/README.md) | `heb` | ~9.5 M | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 44 | Italia, Soisa | [Italianina (Italiano)](../it/README.md) | `it` | ~68 M | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 45 | Japana | [Japoney (日本語)](../jap/README.md) | `jap` | ~125 M | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 46 | Kambôdja | [Khmer (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 M | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 47 | Kazakhstan | [Қазақша](../kk/README.md) | `kk` | ~16 M | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 48 | Kiordistan | [Кыргызча](../ky/README.md) | `ky` | ~5 M | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 49 | Korea Atsimo, Korea Avaratra | [Koreanina (한국어)](../ko/README.md) | `ko` | ~82 M | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 50 | Kroasia, Bosnia sy Herzegovina | [Hrvatski](../hr/README.md) | `hr` | ~5.5 M | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 51 | Laôs | [ພາສາລາວ](../lo/README.md) | `lo` | ~7 M | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 52 | Letonia | [Latviešu](../lv/README.md) | `lv` | ~1.8 M | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 53 | Litoania | [Lietuvių](../lt/README.md) | `lt` | ~3 M | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 54 | Madagasikara | **▶ Malagasy** | `mg` | ~25 M | 1188 / 30 951 | [`mgbible.xml`](./mgbible.xml) | Ny Baiboly (1865) |
| 55 | Malaizia, Brunei, Singaporo | [Malay (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 M | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 56 | Malta | [Malti](../mt/README.md) | `mt` | ~0.5 M | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 57 | Myanmar | [Birmana (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 M | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 58 | Môngôlia, Sina | [Монгол](../mn/README.md) | `mn` | ~6 M | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 59 | Nepala, Indy, Bhotana | [Nepale (नेपाली)](../ne/README.md) | `ne` | ~25 M | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 60 | Nizeria, Niger, Ghana | [Haoussa (Hausa)](../ha/README.md) | `ha` | ~75 M | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 61 | Nizeria | [Igbo](../ig/README.md) | `ig` | ~30 M | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 62 | Nizeria, Benin, Togo | [Yôrobà (Yorùbá)](../yo/README.md) | `yo` | ~45 M | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 63 | North Macedonia | [Македонски](../mk/README.md) | `mk` | ~2 M | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 64 | Nouvelle-Zélande | [Te Reo Māori](../mi/README.md) | `mi` | ~0.2 M | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 65 | Nôrvezy | [Norsk](../no/README.md) | `no` | ~5.5 M | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 66 | Okraina | [Okrainianina (Українська)](../uk/README.md) | `uk` | ~35 M | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 67 | Ozbekistan, Afghanistan | [Oʻzbekcha](../uz/README.md) | `uz` | ~45 M | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 68 | Pakistan, Indy | [Ordò (اردو)](../ur/README.md) | `ur` | ~230 M | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 69 | Pakistan, Indy | [سنڌي](../sd/README.md) | `sd` | ~35 M | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 70 | Pakistan, Indy | [Penjabi (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 M | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 71 | Paragoay, Arzantina | [Avañe'ẽ](../gn/README.md) | `gn` | ~6.5 M | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 72 | Peroa, Bolivia, Ekoatera | [Runasimi](../qu/README.md) | `qu` | ~8 M | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 73 | Pôlôna | [Poloney (Polski)](../pl/README.md) | `pl` | ~40 M | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 74 | Repoblikan’i Kongo, Kôngô | [Lingála](../ln/README.md) | `ln` | ~40 M | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 75 | Repoblikan’i Tseky | [Tseky (Čeština)](../cs/README.md) | `cs` | ~10.7 M | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 76 | Roanda, Oganda, Repoblikan’i Kongo | [Roande (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 M | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 77 | Romania, Môldavia | [Romanianina (Română)](../ro/README.md) | `ro` | ~24 M | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 78 | Rosia | [Башҡортса](../ba/README.md) | `ba` | ~1.2 M | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 79 | Rosia | [Нохчийн](../ce/README.md) | `ce` | ~1.5 M | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 80 | Rosia, Belarosy, Kazakhstan | [Rosianina (Русский)](../ru/README.md) | `ru` | ~255 M | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 81 | Rosia, Belarosy, Okraina, Serbia | [Словѣ́ньскъ](../cu/README.md) | `cu` | litorjika | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 82 | Rosia | [Татарча](../tt/README.md) | `tt` | ~5 M | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 83 | Rosia | [Чӑвашла](../cv/README.md) | `cv` | ~1 M | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 84 | Serbia, Montenegro, Bosnia sy Herzegovina | [Српски](../sr/README.md) | `sr` | ~9 M | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 85 | Sina, Kazakhstan | [ئۇيغۇرچە](../ug/README.md) | `ug` | ~13 M | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 86 | Sina, Taioana, Singaporo | [Sinoa, Mandarin (中文)](../zh/README.md) | `zh` | ~1 140 M | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 87 | Slovakia | [Slovenčina](../sk/README.md) | `sk` | ~5.4 M | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 88 | Slovenia | [Slovenščina](../sl/README.md) | `sl` | ~2.5 M | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 89 | Soedy, Finlandy | [Soisa (Svenska)](../sv/README.md) | `sv` | ~10.5 M | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 90 | Somalia, Ethiopia, Djiboti | [Somalianina (Soomaali)](../so/README.md) | `so` | ~22 M | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 91 | Sri Lanka | [සිංහල](../si/README.md) | `si` | ~17 M | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 92 | Syria, Irak, Libana | [ܣܘܪܝܝܐ](../syr/README.md) | `syr` | litorjika | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 93 | Tajikistan | [Тоҷикӣ](../tg/README.md) | `tg` | ~10 M | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 94 | Tanzania, Kenya, Oganda, Repoblikan’i Kongo | [Kiswahili](../sw/README.md) | `sw` | ~100 M | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 95 | Thailandy | [Taioaney (ไทย)](../th/README.md) | `th` | ~61 M | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 96 | Torkia, Irak, Iran, Syria | [Kurdî](../ku/README.md) | `ku` | ~30 M | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 97 | Torkia, Sypra | [Tiorka (Türkçe)](../tr/README.md) | `tr` | ~88 M | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 98 | Torkmenistan | [Türkmençe](../tk/README.md) | `tk` | ~7 M | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 99 | Vietnam | [Vietnamianina (Tiếng Việt)](../vi/README.md) | `vi` | ~86 M | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 100 | Zeorzia | [ქართული](../ka/README.md) | `ka` | ~4 M | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 101 | Zimbaboe, Mozambika | [chiShona](../sn/README.md) | `sn` | ~14 M | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 102 | Indy | [मराठी](../mr/README.md) | `mr` | ~95 M | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Indy | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 M | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Indy | [অসমীয়া](../as/README.md) | `as` | ~15 M | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Indy | [ગુજરાતી](../gu/README.md) | `gu` | ~60 M | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Indy | [ଓଡ଼ିଆ](../or/README.md) | `or` | ~35 M | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Indy, Sri Lanka, Singaporo | [Tamoila (தமிழ்)](../tam/README.md) | `tam` | ~85 M | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Indy | [తెలుగు](../te/README.md) | `te` | ~95 M | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Indy | [ಕನ್ನಡ](../kn/README.md) | `kn` | ~55 M | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Indy | [മലയാളം](../ml/README.md) | `ml` | ~38 M | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
