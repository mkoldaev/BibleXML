# Mukaddes Kitap — Türkmençe (`tk`)

- **Dil kody**: `tk`
- **XML faýly**: [`tkbible.xml`](./tkbible.xml) (7.31 MB)
- **Ýurtlar**: Türkmenistan
- **Gürleýjiler**: ~7 mln
- **Terjime**: Mukaddes Kitap (2016)
- **Mazmuny**: **66 kitap**, **1189 bap**, **30 540 aýat**

## XML formaty (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="tk">Mukaddes Kitap (2016)</version>
	</descripion>
	<chapterviews>
		<chapter name="Бап"/>
		<psalom name="Зебур"/>
	</chapterviews>
	<booknames>
		<book name="Гелип чыкыш" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Башда Худай гөги ве ери яратды.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("tkbible.xml")  # XML faýlyny ýüklemek
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # 1-nji kitap, 1-nji bap, 1-nji aýat
```

## Dünýä kartasy (110 dil)

![Dünýä kartasy (110 dil)](../world_coverage_110.svg)

## Taslamanyň ähli 110 dili (ýurtlar boýunça)

| # | Ýurt | Dil | Dil kody | Gürleýjiler | Baplar / Aýatlar | XML | Terjime |
|---:|---|---|---|---:|---:|---|---|
| 1 | Albaniýa, Kosowo | [Alban dili (Shqip)](../sq/README.md) | `sq` | ~7.5 mln | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 2 | Amerikanyň Birleşen Ştatlary, Birleşen Patyşalyk, Kanada, Awstraliýa | [Iňlis dili (English)](../en/README.md) | `en` | ~1 500 mln | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 3 | Azerbaýjan | [Azerbaýjan dili (Azərbaycan)](../az/README.md) | `az` | ~35 mln | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 4 | Bangladeş, Hindistan | [Bengal dili (বাংলা)](../bn/README.md) | `bn` | ~270 mln | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 5 | Belarus | [Belarus dili (Беларуская)](../be/README.md) | `be` | ~6 mln | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 6 | Birleşen Patyşalyk | [Walliý dili (Cymraeg)](../cy/README.md) | `cy` | ~0.9 mln | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 7 | Birleşen Patyşalyk | [Şotland kelt dili (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 mln | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 8 | Bolgariýa | [Bolgar dili (Български)](../bg/README.md) | `bg` | ~8 mln | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 9 | Bosniýa we Gersegowina | [Bosniýa dili (Bosanski)](../bs/README.md) | `bs` | ~2.5 mln | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 10 | Braziliýa, Portugaliýa, Angola, Mozambik | [Portugal dili (Português)](../pt/README.md) | `pt` | ~265 mln | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 11 | Daniýa, Grenlandiýa | [Daniýa dili (Dansk)](../da/README.md) | `da` | ~6 mln | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 12 | Demirgazyk Makedoniýa | [Makedon dili (Македонски)](../mk/README.md) | `mk` | ~2 mln | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 13 | Efiopiýa, Keniýa | [Oromo dili (Afaan Oromoo)](../om/README.md) | `om` | ~40 mln | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 14 | Efiopiýa | [Amhar dili (አማርኛ)](../am/README.md) | `am` | ~57 mln | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 15 | Eritreýa, Efiopiýa | [Tigrinýa dili (ትግርኛ)](../ti/README.md) | `ti` | ~9 mln | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 16 | Ermenistan | [Ermeni dili (Հայերեն)](../hy/README.md) | `hy` | ~6 mln | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 17 | Estoniýa | [Eston dili (Eesti)](../et/README.md) | `et` | ~1.1 mln | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 18 | Eýran, Owganystan | [Pars dili (فارسی)](../fa/README.md) | `fa` | ~110 mln | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 19 | Filippinler | [Sebuan dili (Cebuano)](../ceb/README.md) | `ceb` | ~25 mln | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 20 | Filippinler | [Filippin dili (Tagalog)](../tl/README.md) | `tl` | ~83 mln | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 21 | Finlýandiýa | [Fin dili (Suomi)](../fi/README.md) | `fi` | ~5.5 mln | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 22 | Fransiýa, Belgiýa, Şweýsariýa, Kanada | [Fransuz dili (Français)](../fr/README.md) | `fr` | ~310 mln | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 23 | Gaiti | [Gaiti kreol dili (Kreyòl)](../ht/README.md) | `ht` | ~12 mln | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 24 | Gazagystan | [Gazak dili (Қазақша)](../kk/README.md) | `kk` | ~16 mln | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 25 | Germaniýa, Awstriýa, Şweýsariýa | [Nemes dili (Deutsch)](../de/README.md) | `de` | ~130 mln | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 26 | Gresiýa, Kipr | [Grek dili (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 mln | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 27 | Gruziýa | [Gruzin dili (ქართული)](../ka/README.md) | `ka` | ~4 mln | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 28 | Gyrgyzystan | [Gyrgyz dili (Кыргызча)](../ky/README.md) | `ky` | ~5 mln | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 29 | Günorta Afrika, Namibiýa | [Afrikaans dili (Afrikaans)](../af/README.md) | `af` | ~17 mln | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 30 | Günorta Afrika | [Kosa dili (isiXhosa)](../xh/README.md) | `xh` | ~20 mln | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 31 | Günorta Afrika | [Zulu dili (isiZulu)](../zu/README.md) | `zu` | ~28 mln | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 32 | Günorta Koreýa, Demirgazyk Koreýa | [Koreý dili (한국어)](../ko/README.md) | `ko` | ~82 mln | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 33 | Halkara | [Esperanto dili (Esperanto)](../eo/README.md) | `eo` | ~2 mln | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 34 | Horwatiýa, Bosniýa we Gersegowina | [Horwat dili (Hrvatski)](../hr/README.md) | `hr` | ~5.5 mln | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 35 | Hytaý, Gazagystan | [Uýgur dili (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 mln | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 36 | Hytaý, Taýwan, Singapur | [Hytaý dili (中文)](../zh/README.md) | `zh` | ~1 140 mln | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 37 | Indoneziýa | [Indonez dili (Bahasa Indonesia)](../id/README.md) | `id` | ~200 mln | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 38 | Indoneziýa | [Ýawa dili (Basa Jawa)](../jv/README.md) | `jv` | ~80 mln | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 39 | Indoneziýa | [Sundan dili (Basa Sunda)](../su/README.md) | `su` | ~42 mln | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 40 | Irlandiýa | [Irland dili (Gaeilge)](../ga/README.md) | `ga` | ~1.8 mln | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 41 | Islandiýa | [Island dili (Íslenska)](../is/README.md) | `is` | ~0.38 mln | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 42 | Ispaniýa, Andorra | [Katalan dili (Català)](../ca/README.md) | `ca` | ~10 mln | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 43 | Ispaniýa, Meksika, Argentina, Kolumbiýa | [Ispan dili (Español)](../es/README.md) | `es` | ~560 mln | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 44 | Ispaniýa, Fransiýa | [Bask dili (Euskara)](../eu/README.md) | `eu` | ~0.8 mln | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 45 | Ispaniýa | [Galisiý dili (Galego)](../gl/README.md) | `gl` | ~2.4 mln | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 46 | Italiýa, Şweýsariýa | [Italýan dili (Italiano)](../it/README.md) | `it` | ~68 mln | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 47 | Kamboja | [Khmer dili (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 mln | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 48 | Kongo - Kinşasa, Kongo - Brazzawil | [Lingala dili (Lingála)](../ln/README.md) | `ln` | ~40 mln | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 49 | Laos | [Laos dili (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 mln | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 50 | Latwiýa | [Latyş dili (Latviešu)](../lv/README.md) | `lv` | ~1.8 mln | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 51 | Litwa | [Litwa dili (Lietuvių)](../lt/README.md) | `lt` | ~3 mln | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 52 | Madagaskar | [Malagasiý dili (Malagasy)](../mg/README.md) | `mg` | ~25 mln | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 53 | Malaýziýa, Bruneý, Singapur | [Malaý dili (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 mln | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 54 | Malta | [Malta dili (Malti)](../mt/README.md) | `mt` | ~0.5 mln | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 55 | Mongoliýa, Hytaý | [Mongol dili (Монгол)](../mn/README.md) | `mn` | ~6 mln | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 56 | Müsür, Saud Arabystany, Yrak, Marokko | [Arap dili (العربية)](../ara/README.md) | `ara` | ~380 mln | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 57 | Mýanma (Birma) | [Birma dili (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 mln | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 58 | Nepal, Hindistan, Butan | [Nepal dili (नेपाली)](../ne/README.md) | `ne` | ~25 mln | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 59 | Niderlandlar, Belgiýa, Surinam | [Niderland dili (Nederlands)](../du/README.md) | `du` | ~25 mln | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 60 | Nigeriýa, Niger, Gana | [Hausa dili (Hausa)](../ha/README.md) | `ha` | ~75 mln | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 61 | Nigeriýa | [Igbo dili (Igbo)](../ig/README.md) | `ig` | ~30 mln | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 62 | Nigeriýa, Benin, Togo | [Ýoruba dili (Yorùbá)](../yo/README.md) | `yo` | ~45 mln | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 63 | Norwegiýa | [Norweg dili (Norsk)](../no/README.md) | `no` | ~5.5 mln | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 64 | Owganystan, Pakistan | [Peştun dili (پښتو)](../ps/README.md) | `ps` | ~55 mln | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 65 | Pakistan, Hindistan | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 mln | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 66 | Pakistan, Hindistan | [Sindhi dili (سنڌي)](../sd/README.md) | `sd` | ~35 mln | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 67 | Pakistan, Hindistan | [Penjab dili (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 mln | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 68 | Paragwaý, Argentina | [Guarani dili (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 mln | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 69 | Peru, Boliwiýa, Ekwador | [Keçua dili (Runasimi)](../qu/README.md) | `qu` | ~8 mln | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 70 | Polşa | [Polýak dili (Polski)](../pl/README.md) | `pl` | ~40 mln | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 71 | Ruanda, Uganda, Kongo - Kinşasa | [Kinýaruanda dili (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 mln | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 72 | Rumyniýa, Moldowa | [Rumyn dili (Română)](../ro/README.md) | `ro` | ~24 mln | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 73 | Russiýa | [Başgyrt dili (Башҡортса)](../ba/README.md) | `ba` | ~1.2 mln | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 74 | Russiýa | [Çeçen dili (Нохчийн)](../ce/README.md) | `ce` | ~1.5 mln | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 75 | Russiýa, Belarus, Gazagystan | [Rus dili (Русский)](../ru/README.md) | `ru` | ~255 mln | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 76 | Russiýa, Belarus, Ukraina, Serbiýa | [Buthana slaw dili (Словѣ́ньскъ)](../cu/README.md) | `cu` | dini | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 77 | Russiýa | [Tatar dili (Татарча)](../tt/README.md) | `tt` | ~5 mln | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 78 | Russiýa | [Çuwaş dili (Чӑвашла)](../cv/README.md) | `cv` | ~1 mln | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 79 | Serbiýa, Çernogoriýa, Bosniýa we Gersegowina | [Serb dili (Српски)](../sr/README.md) | `sr` | ~9 mln | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 80 | Siriýa, Yrak, Liwan | [Siriýa dili (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | dini | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 81 | Slowakiýa | [Slowak dili (Slovenčina)](../sk/README.md) | `sk` | ~5.4 mln | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 82 | Sloweniýa | [Slowen dili (Slovenščina)](../sl/README.md) | `sl` | ~2.5 mln | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 83 | Somali, Efiopiýa, Jibuti | [Somali dili (Soomaali)](../so/README.md) | `so` | ~22 mln | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 84 | Tanzaniýa, Keniýa, Uganda, Kongo - Kinşasa | [Suahili dili (Kiswahili)](../sw/README.md) | `sw` | ~100 mln | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 85 | Taýland | [Taý dili (ไทย)](../th/README.md) | `th` | ~61 mln | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 86 | Täjigistan | [Täjik dili (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 mln | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 87 | Täze Zelandiýa | [Maori dili (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 mln | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 88 | Türkiýe, Yrak, Eýran, Siriýa | [Kürt dili (Kurdî)](../ku/README.md) | `ku` | ~30 mln | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 89 | Türkiýe, Kipr | [Türk dili (Türkçe)](../tr/README.md) | `tr` | ~88 mln | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 90 | Türkmenistan | **▶ Türkmen dili (Türkmençe)** | `tk` | ~7 mln | 1189 / 30 540 | [`tkbible.xml`](./tkbible.xml) | Mukaddes Kitap (2016) |
| 91 | Ukraina | [Ukrain dili (Українська)](../uk/README.md) | `uk` | ~35 mln | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 92 | Watikan | [Latyn dili (Latina)](../la/README.md) | `la` | dini | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 93 | Wengriýa | [Wenger dili (Magyar)](../hu/README.md) | `hu` | ~13 mln | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 94 | Wýetnam | [Wýetnam dili (Tiếng Việt)](../vi/README.md) | `vi` | ~86 mln | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 95 | Ysraýyl | [Ýewreý dili (עברית)](../heb/README.md) | `heb` | ~9.5 mln | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 96 | Zimbabwe, Mozambik | [Şona dili (chiShona)](../sn/README.md) | `sn` | ~14 mln | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 97 | Çehiýa | [Çeh dili (Čeština)](../cs/README.md) | `cs` | ~10.7 mln | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 98 | Özbegistan, Owganystan | [Özbek dili (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 mln | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 99 | Ýaponiýa | [Ýapon dili (日本語)](../jap/README.md) | `jap` | ~125 mln | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 100 | Şri-Lanka | [Singal dili (සිංහල)](../si/README.md) | `si` | ~17 mln | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 101 | Şwesiýa, Finlýandiýa | [Şwed dili (Svenska)](../sv/README.md) | `sv` | ~10.5 mln | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 102 | Hindistan | [Marathi dili (मराठी)](../mr/README.md) | `mr` | ~95 mln | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Hindistan | [Hindi dili (हिन्दी)](../hin/README.md) | `hin` | ~610 mln | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Hindistan | [Assam dili (অসমীয়া)](../as/README.md) | `as` | ~15 mln | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Hindistan | [Gujarati dili (ગુજરાતી)](../gu/README.md) | `gu` | ~60 mln | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Hindistan | [Oriýa dili (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 mln | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Hindistan, Şri-Lanka, Singapur | [Tamil dili (தமிழ்)](../tam/README.md) | `tam` | ~85 mln | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Hindistan | [Telugu dili (తెలుగు)](../te/README.md) | `te` | ~95 mln | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Hindistan | [Kannada dili (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 mln | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Hindistan | [Malaýalam dili (മലയാളം)](../ml/README.md) | `ml` | ~38 mln | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
