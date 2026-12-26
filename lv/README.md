# Bībele — Latviešu (`lv`)

- **Valodas kods**: `lv`
- **XML fails**: [`lvbible.xml`](./lvbible.xml) (4.92 MB)
- **Valstis**: Latvija
- **Runātāji**: ~1.8 milj.
- **Tulkojums**: Latviešu Bībele (1965)
- **Saturs**: **66 grāmatas**, **1188 nodaļas**, **31 146 panti**

## XML formāts (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="lv">Latviešu Bībele (1965)</version>
	</descripion>
	<chapterviews>
		<chapter name="Nodaļa"/>
		<psalom name="Psalmi"/>
	</chapterviews>
	<booknames>
		<book name="1. Mozus grāmata" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Iesākumā Dievs radīja debesis un zemi.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("lvbible.xml")  # Ielādēt XML failu
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Izvadīt 1. grāmatu, 1. nodaļu, 1. pantu
```

## Pasaules pārklājuma karte (110 valodas)

![Pasaules pārklājuma karte (110 valodas)](../world_coverage_110.svg)

## Visas 110 projekta valodas (grupētas pa valstīm)

| # | Valsts | Valoda | Valodas kods | Runātāji | Nodaļas / Panti | XML | Tulkojums |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afganistāna, Pakistāna | [Puštu (پښتو)](../ps/README.md) | `ps` | ~55 milj. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Albānija, Kosova | [Albāņu (Shqip)](../sq/README.md) | `sq` | ~7.5 milj. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Amerikas Savienotās Valstis, Apvienotā Karaliste, Kanāda, Austrālija | [Angļu (English)](../en/README.md) | `en` | ~1 500 milj. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 4 | Apvienotā Karaliste | [Velsiešu (Cymraeg)](../cy/README.md) | `cy` | ~0.9 milj. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 5 | Apvienotā Karaliste | [Skotu gēlu (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 milj. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 6 | Armēnija | [Armēņu (Հայերեն)](../hy/README.md) | `hy` | ~6 milj. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 7 | Azerbaidžāna | [Azerbaidžāņu (Azərbaycan)](../az/README.md) | `az` | ~35 milj. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 8 | Baltkrievija | [Baltkrievu (Беларуская)](../be/README.md) | `be` | ~6 milj. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 9 | Bangladeša, Indija | [Bengāļu (বাংলা)](../bn/README.md) | `bn` | ~270 milj. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 10 | Bosnija un Hercegovina | [Bosniešu (Bosanski)](../bs/README.md) | `bs` | ~2.5 milj. | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 11 | Brazīlija, Portugāle, Angola, Mozambika | [Portugāļu (Português)](../pt/README.md) | `pt` | ~265 milj. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 12 | Bulgārija | [Bulgāru (Български)](../bg/README.md) | `bg` | ~8 milj. | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 13 | Dienvidkoreja, Ziemeļkoreja | [Korejiešu (한국어)](../ko/README.md) | `ko` | ~82 milj. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 14 | Dienvidāfrikas Republika, Namībija | [Afrikandu (Afrikaans)](../af/README.md) | `af` | ~17 milj. | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 15 | Dienvidāfrikas Republika | [Khosu (isiXhosa)](../xh/README.md) | `xh` | ~20 milj. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 16 | Dienvidāfrikas Republika | [Zulu (isiZulu)](../zu/README.md) | `zu` | ~28 milj. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 17 | Dānija, Grenlande | [Dāņu (Dansk)](../da/README.md) | `da` | ~6 milj. | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 18 | Eritreja, Etiopija | [Tigrinja (ትግርኛ)](../ti/README.md) | `ti` | ~9 milj. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 19 | Etiopija, Kenija | [Oromu (Afaan Oromoo)](../om/README.md) | `om` | ~40 milj. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 20 | Etiopija | [Amharu (አማርኛ)](../am/README.md) | `am` | ~57 milj. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 21 | Filipīnas | [Sebuāņu (Cebuano)](../ceb/README.md) | `ceb` | ~25 milj. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 22 | Filipīnas | [Filipīniešu (Tagalog)](../tl/README.md) | `tl` | ~83 milj. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 23 | Francija, Beļģija, Šveice, Kanāda | [Franču (Français)](../fr/README.md) | `fr` | ~310 milj. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 24 | Grieķija, Kipra | [Grieķu (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 milj. | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 25 | Gruzija | [Gruzīnu (ქართული)](../ka/README.md) | `ka` | ~4 milj. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 26 | Haiti | [Haitiešu (Kreyòl)](../ht/README.md) | `ht` | ~12 milj. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 27 | Horvātija, Bosnija un Hercegovina | [Horvātu (Hrvatski)](../hr/README.md) | `hr` | ~5.5 milj. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 28 | Igaunija | [Igauņu (Eesti)](../et/README.md) | `et` | ~1.1 milj. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 29 | Indonēzija | [Indonēziešu (Bahasa Indonesia)](../id/README.md) | `id` | ~200 milj. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 30 | Indonēzija | [Javiešu (Basa Jawa)](../jv/README.md) | `jv` | ~80 milj. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 31 | Indonēzija | [Zundu (Basa Sunda)](../su/README.md) | `su` | ~42 milj. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 32 | Irāna, Afganistāna | [Persiešu (فارسی)](../fa/README.md) | `fa` | ~110 milj. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 33 | Islande | [Islandiešu (Íslenska)](../is/README.md) | `is` | ~0.38 milj. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 34 | Itālija, Šveice | [Itāļu (Italiano)](../it/README.md) | `it` | ~68 milj. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 35 | Izraēla | [Ivrits (עברית)](../heb/README.md) | `heb` | ~9.5 milj. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 36 | Japāna | [Japāņu (日本語)](../jap/README.md) | `jap` | ~125 milj. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 37 | Jaunzēlande | [Maoru (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 milj. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 38 | Kambodža | [Khmeru (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 milj. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 39 | Kazahstāna | [Kazahu (Қазақша)](../kk/README.md) | `kk` | ~16 milj. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 40 | Kirgizstāna | [Kirgīzu (Кыргызча)](../ky/README.md) | `ky` | ~5 milj. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 41 | Kongo (Kinšasa), Kongo (Brazavila) | [Lingala (Lingála)](../ln/README.md) | `ln` | ~40 milj. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 42 | Krievija | [Baškīru (Башҡортса)](../ba/README.md) | `ba` | ~1.2 milj. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 43 | Krievija | [Čečenu (Нохчийн)](../ce/README.md) | `ce` | ~1.5 milj. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 44 | Krievija, Baltkrievija, Kazahstāna | [Krievu (Русский)](../ru/README.md) | `ru` | ~255 milj. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 45 | Krievija, Baltkrievija, Ukraina, Serbija | [Baznīcslāvu (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturģiska | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 46 | Krievija | [Tatāru (Татарча)](../tt/README.md) | `tt` | ~5 milj. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 47 | Krievija | [Čuvašu (Чӑвашла)](../cv/README.md) | `cv` | ~1 milj. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 48 | Laosa | [Laosiešu (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 milj. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 49 | Latvija | **▶ Latviešu** | `lv` | ~1.8 milj. | 1188 / 31 146 | [`lvbible.xml`](./lvbible.xml) | Latviešu Bībele (1965) |
| 50 | Lietuva | [Lietuviešu (Lietuvių)](../lt/README.md) | `lt` | ~3 milj. | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 51 | Madagaskara | [Malagasu (Malagasy)](../mg/README.md) | `mg` | ~25 milj. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 52 | Malaizija, Bruneja, Singapūra | [Malajiešu (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 milj. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 53 | Malta | [Maltiešu (Malti)](../mt/README.md) | `mt` | ~0.5 milj. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 54 | Mjanma (Birma) | [Birmiešu (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 milj. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 55 | Mongolija, Ķīna | [Mongoļu (Монгол)](../mn/README.md) | `mn` | ~6 milj. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 56 | Nepāla, Indija, Butāna | [Nepāliešu (नेपाली)](../ne/README.md) | `ne` | ~25 milj. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 57 | Nigērija, Nigēra, Gana | [Hausu (Hausa)](../ha/README.md) | `ha` | ~75 milj. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 58 | Nigērija | [Igbo](../ig/README.md) | `ig` | ~30 milj. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 59 | Nigērija, Benina, Togo | [Jorubu (Yorùbá)](../yo/README.md) | `yo` | ~45 milj. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 60 | Norvēģija | [Norvēģu (Norsk)](../no/README.md) | `no` | ~5.5 milj. | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 61 | Nīderlande, Beļģija, Surinama | [Holandiešu (Nederlands)](../du/README.md) | `du` | ~25 milj. | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 62 | Pakistāna, Indija | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 milj. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 63 | Pakistāna, Indija | [Sindhu (سنڌي)](../sd/README.md) | `sd` | ~35 milj. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 64 | Pakistāna, Indija | [Pandžabu (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 milj. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 65 | Paragvaja, Argentīna | [Gvaranu (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 milj. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 66 | Peru, Bolīvija, Ekvadora | [Kečvu (Runasimi)](../qu/README.md) | `qu` | ~8 milj. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 67 | Polija | [Poļu (Polski)](../pl/README.md) | `pl` | ~40 milj. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 68 | Ruanda, Uganda, Kongo (Kinšasa) | [Kiņaruanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 milj. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 69 | Rumānija, Moldova | [Rumāņu (Română)](../ro/README.md) | `ro` | ~24 milj. | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 70 | Serbija, Melnkalne, Bosnija un Hercegovina | [Serbu (Српски)](../sr/README.md) | `sr` | ~9 milj. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 71 | Slovākija | [Slovāku (Slovenčina)](../sk/README.md) | `sk` | ~5.4 milj. | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 72 | Slovēnija | [Slovēņu (Slovenščina)](../sl/README.md) | `sl` | ~2.5 milj. | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 73 | Somija | [Somu (Suomi)](../fi/README.md) | `fi` | ~5.5 milj. | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 74 | Somālija, Etiopija, Džibutija | [Somāļu (Soomaali)](../so/README.md) | `so` | ~22 milj. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 75 | Spānija, Andora | [Katalāņu (Català)](../ca/README.md) | `ca` | ~10 milj. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 76 | Spānija, Meksika, Argentīna, Kolumbija | [Spāņu (Español)](../es/README.md) | `es` | ~560 milj. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 77 | Spānija, Francija | [Basku (Euskara)](../eu/README.md) | `eu` | ~0.8 milj. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 78 | Spānija | [Galisiešu (Galego)](../gl/README.md) | `gl` | ~2.4 milj. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 79 | Starptautiska | [Esperanto](../eo/README.md) | `eo` | ~2 milj. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 80 | Sīrija, Irāka, Libāna | [Sīriešu (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturģiska | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 81 | Tadžikistāna | [Tadžiku (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 milj. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 82 | Taizeme | [Taju (ไทย)](../th/README.md) | `th` | ~61 milj. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 83 | Tanzānija, Kenija, Uganda, Kongo (Kinšasa) | [Svahili (Kiswahili)](../sw/README.md) | `sw` | ~100 milj. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 84 | Turcija, Irāka, Irāna, Sīrija | [Kurdu (Kurdî)](../ku/README.md) | `ku` | ~30 milj. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 85 | Turcija, Kipra | [Turku (Türkçe)](../tr/README.md) | `tr` | ~88 milj. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 86 | Turkmenistāna | [Turkmēņu (Türkmençe)](../tk/README.md) | `tk` | ~7 milj. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 87 | Ukraina | [Ukraiņu (Українська)](../uk/README.md) | `uk` | ~35 milj. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 88 | Ungārija | [Ungāru (Magyar)](../hu/README.md) | `hu` | ~13 milj. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 89 | Uzbekistāna, Afganistāna | [Uzbeku (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 milj. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 90 | Vatikāns | [Latīņu (Latina)](../la/README.md) | `la` | liturģiska | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 91 | Vjetnama | [Vjetnamiešu (Tiếng Việt)](../vi/README.md) | `vi` | ~86 milj. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 92 | Vācija, Austrija, Šveice | [Vācu (Deutsch)](../de/README.md) | `de` | ~130 milj. | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 93 | Ziemeļmaķedonija | [Maķedoniešu (Македонски)](../mk/README.md) | `mk` | ~2 milj. | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 94 | Zimbabve, Mozambika | [Šonu (chiShona)](../sn/README.md) | `sn` | ~14 milj. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 95 | Zviedrija, Somija | [Zviedru (Svenska)](../sv/README.md) | `sv` | ~10.5 milj. | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 96 | Čehija | [Čehu (Čeština)](../cs/README.md) | `cs` | ~10.7 milj. | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 97 | Ēģipte, Saūda Arābija, Irāka, Maroka | [Arābu (العربية)](../ara/README.md) | `ara` | ~380 milj. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 98 | Īrija | [Īru (Gaeilge)](../ga/README.md) | `ga` | ~1.8 milj. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 99 | Ķīna, Kazahstāna | [Uiguru (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 milj. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 100 | Ķīna, Taivāna, Singapūra | [Ķīniešu (中文)](../zh/README.md) | `zh` | ~1 140 milj. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 101 | Šrilanka | [Singāļu (සිංහල)](../si/README.md) | `si` | ~17 milj. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 102 | Indija | [Marathu (मराठी)](../mr/README.md) | `mr` | ~95 milj. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Indija | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 milj. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Indija | [Asamiešu (অসমীয়া)](../as/README.md) | `as` | ~15 milj. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Indija | [Gudžaratu (ગુજરાતી)](../gu/README.md) | `gu` | ~60 milj. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Indija | [Oriju (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 milj. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Indija, Šrilanka, Singapūra | [Tamilu (தமிழ்)](../tam/README.md) | `tam` | ~85 milj. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Indija | [Telugu (తెలుగు)](../te/README.md) | `te` | ~95 milj. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Indija | [Kannadu (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 milj. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Indija | [Malajalu (മലയാളം)](../ml/README.md) | `ml` | ~38 milj. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
