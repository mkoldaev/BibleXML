# Müqəddəs Kitab — Azərbaycan (`az`)

- **Dil kodu**: `az`
- **XML faylı**: [`azbible.xml`](./azbible.xml) (4.89 MB)
- **Ölkələr**: Azərbaycan
- **Danışanların sayı**: ~35 mln
- **Tərcümə**: Müqəddəs Kitab
- **Tərkib**: **66 kitab**, **1189 fəsil**, **31 057 ayə**

## XML formatı (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="az">Müqəddəs Kitab</version>
	</descripion>
	<chapterviews>
		<chapter name="Fəsil"/>
		<psalom name="Zəbur"/>
	</chapterviews>
	<booknames>
		<book name="Yaradılış" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Başlanğıcda Allah göyləri və yeri yaratdı.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("azbible.xml")  # XML faylını yükləyin
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Kitab 1, fəsil 1, ayə 1 çap edin
```

## Dünya əhatə xəritəsi (110 dil)

![Dünya əhatə xəritəsi (110 dil)](../world_coverage_110.svg)

## Layihənin bütün 110 dili (ölkələr üzrə qruplaşdırılmış)

| # | Ölkə | Dil | Dil kodu | Danışanların sayı | Fəsillər / Ayələr | XML | Tərcümə |
|---:|---|---|---|---:|---:|---|---|
| 1 | Albaniya, Kosovo | [Alban (Shqip)](../sq/README.md) | `sq` | ~7.5 mln | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 2 | Almaniya, Avstriya, İsveçrə | [Alman (Deutsch)](../de/README.md) | `de` | ~130 mln | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 3 | Amerika Birləşmiş Ştatları, Birləşmiş Krallıq, Kanada, Avstraliya | [Ingilis (English)](../en/README.md) | `en` | ~1 500 mln | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 4 | Azərbaycan | **▶ Azərbaycan** | `az` | ~35 mln | 1189 / 31 057 | [`azbible.xml`](./azbible.xml) | Müqəddəs Kitab |
| 5 | Banqladeş, Hindistan | [Benqal (বাংলা)](../bn/README.md) | `bn` | ~270 mln | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 6 | Belarus | [Belarus (Беларуская)](../be/README.md) | `be` | ~6 mln | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 7 | Beynəlxalq | [Esperanto](../eo/README.md) | `eo` | ~2 mln | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 8 | Birləşmiş Krallıq | [Uels (Cymraeg)](../cy/README.md) | `cy` | ~0.9 mln | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 9 | Birləşmiş Krallıq | [Şotlandiya keltcəsi (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 mln | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 10 | Bolqarıstan | [Bolqar (Български)](../bg/README.md) | `bg` | ~8 mln | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 11 | Bosniya və Herseqovina | [Bosniya (Bosanski)](../bs/README.md) | `bs` | ~2.5 mln | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 12 | Braziliya, Portuqaliya, Anqola, Mozambik | [Portuqal (Português)](../pt/README.md) | `pt` | ~265 mln | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 13 | Cənub Afrika, Namibiya | [Afrikaans](../af/README.md) | `af` | ~17 mln | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 14 | Cənub Afrika | [Xosa (isiXhosa)](../xh/README.md) | `xh` | ~20 mln | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 15 | Cənub Afrika | [Zulu (isiZulu)](../zu/README.md) | `zu` | ~28 mln | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 16 | Cənubi Koreya, Şimali Koreya | [Koreya (한국어)](../ko/README.md) | `ko` | ~82 mln | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 17 | Danimarka, Qrenlandiya | [Danimarka (Dansk)](../da/README.md) | `da` | ~6 mln | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 18 | Efiopiya, Keniya | [Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 mln | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 19 | Efiopiya | [Amhar (አማርኛ)](../am/README.md) | `am` | ~57 mln | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 20 | Eritreya, Efiopiya | [Tiqrin (ትግርኛ)](../ti/README.md) | `ti` | ~9 mln | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 21 | Ermənistan | [Erməni (Հայերեն)](../hy/README.md) | `hy` | ~6 mln | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 22 | Estoniya | [Eston (Eesti)](../et/README.md) | `et` | ~1.1 mln | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 23 | Filippin | [Sebuan (Cebuano)](../ceb/README.md) | `ceb` | ~25 mln | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 24 | Filippin | [Filippin (Tagalog)](../tl/README.md) | `tl` | ~83 mln | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 25 | Finlandiya | [Fin (Suomi)](../fi/README.md) | `fi` | ~5.5 mln | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 26 | Fransa, Belçika, İsveçrə, Kanada | [Fransız (Français)](../fr/README.md) | `fr` | ~310 mln | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 27 | Gürcüstan | [Gürcü (ქართული)](../ka/README.md) | `ka` | ~4 mln | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 28 | Haiti | [Haiti kreol (Kreyòl)](../ht/README.md) | `ht` | ~12 mln | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 29 | İndoneziya | [Indoneziya (Bahasa Indonesia)](../id/README.md) | `id` | ~200 mln | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 30 | İndoneziya | [Yava (Basa Jawa)](../jv/README.md) | `jv` | ~80 mln | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 31 | İndoneziya | [Sundan (Basa Sunda)](../su/README.md) | `su` | ~42 mln | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 32 | İran, Əfqanıstan | [Fars (فارسی)](../fa/README.md) | `fa` | ~110 mln | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 33 | İrlandiya | [Irland (Gaeilge)](../ga/README.md) | `ga` | ~1.8 mln | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 34 | İslandiya | [Island (Íslenska)](../is/README.md) | `is` | ~0.38 mln | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 35 | İspaniya, Andorra | [Katalan (Català)](../ca/README.md) | `ca` | ~10 mln | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 36 | İspaniya, Meksika, Argentina, Kolumbiya | [Ispan (Español)](../es/README.md) | `es` | ~560 mln | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 37 | İspaniya, Fransa | [Bask (Euskara)](../eu/README.md) | `eu` | ~0.8 mln | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 38 | İspaniya | [Qalisiya (Galego)](../gl/README.md) | `gl` | ~2.4 mln | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 39 | İsrail | [Ivrit (עברית)](../heb/README.md) | `heb` | ~9.5 mln | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 40 | İsveç, Finlandiya | [Isveç (Svenska)](../sv/README.md) | `sv` | ~10.5 mln | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 41 | İtaliya, İsveçrə | [Italyan (Italiano)](../it/README.md) | `it` | ~68 mln | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 42 | Kamboca | [Kxmer (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 mln | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 43 | Konqo - Kinşasa, Konqo - Brazzavil | [Linqala (Lingála)](../ln/README.md) | `ln` | ~40 mln | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 44 | Laos | [Laos (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 mln | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 45 | Latviya | [Latış (Latviešu)](../lv/README.md) | `lv` | ~1.8 mln | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 46 | Litva | [Litva (Lietuvių)](../lt/README.md) | `lt` | ~3 mln | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 47 | Macarıstan | [Macar (Magyar)](../hu/README.md) | `hu` | ~13 mln | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 48 | Madaqaskar | [Malaqas (Malagasy)](../mg/README.md) | `mg` | ~25 mln | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 49 | Malayziya, Bruney, Sinqapur | [Malay (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 mln | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 50 | Malta | [Malta (Malti)](../mt/README.md) | `mt` | ~0.5 mln | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 51 | Misir, Səudiyyə Ərəbistanı, İraq, Mərakeş | [Ərəb (العربية)](../ara/README.md) | `ara` | ~380 mln | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 52 | Monqolustan, Çin | [Monqol (Монгол)](../mn/README.md) | `mn` | ~6 mln | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 53 | Myanma | [Birman (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 mln | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 54 | Nepal, Hindistan, Butan | [Nepal (नेपाली)](../ne/README.md) | `ne` | ~25 mln | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 55 | Niderland, Belçika, Surinam | [Holland (Nederlands)](../du/README.md) | `du` | ~25 mln | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 56 | Nigeriya, Niger, Qana | [Hausa](../ha/README.md) | `ha` | ~75 mln | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 57 | Nigeriya | [Iqbo (Igbo)](../ig/README.md) | `ig` | ~30 mln | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 58 | Nigeriya, Benin, Toqo | [Yoruba (Yorùbá)](../yo/README.md) | `yo` | ~45 mln | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 59 | Norveç | [Norveç (Norsk)](../no/README.md) | `no` | ~5.5 mln | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 60 | Pakistan, Hindistan | [Urdu (اردو)](../ur/README.md) | `ur` | ~230 mln | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 61 | Pakistan, Hindistan | [Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 mln | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 62 | Pakistan, Hindistan | [Pəncab (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 mln | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 63 | Paraqvay, Argentina | [Quarani (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 mln | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 64 | Peru, Boliviya, Ekvador | [Keçua (Runasimi)](../qu/README.md) | `qu` | ~8 mln | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 65 | Polşa | [Polyak (Polski)](../pl/README.md) | `pl` | ~40 mln | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 66 | Qazaxıstan | [Qazax (Қазақша)](../kk/README.md) | `kk` | ~16 mln | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 67 | Qırğızıstan | [Qırğız (Кыргызча)](../ky/README.md) | `ky` | ~5 mln | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 68 | Ruanda, Uqanda, Konqo - Kinşasa | [Kinyarvanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 mln | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 69 | Rumıniya, Moldova | [Rumın (Română)](../ro/README.md) | `ro` | ~24 mln | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 70 | Rusiya | [Başqırd (Башҡортса)](../ba/README.md) | `ba` | ~1.2 mln | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 71 | Rusiya | [Çeçen (Нохчийн)](../ce/README.md) | `ce` | ~1.5 mln | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 72 | Rusiya, Belarus, Qazaxıstan | [Rus (Русский)](../ru/README.md) | `ru` | ~255 mln | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 73 | Rusiya, Belarus, Ukrayna, Serbiya | [Slavyan (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturgik | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 74 | Rusiya | [Tatar (Татарча)](../tt/README.md) | `tt` | ~5 mln | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 75 | Rusiya | [Çuvaş (Чӑвашла)](../cv/README.md) | `cv` | ~1 mln | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 76 | Serbiya, Monteneqro, Bosniya və Herseqovina | [Serb (Српски)](../sr/README.md) | `sr` | ~9 mln | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 77 | Slovakiya | [Slovak (Slovenčina)](../sk/README.md) | `sk` | ~5.4 mln | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 78 | Sloveniya | [Sloven (Slovenščina)](../sl/README.md) | `sl` | ~2.5 mln | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 79 | Somali, Efiopiya, Cibuti | [Somali (Soomaali)](../so/README.md) | `so` | ~22 mln | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 80 | Suriya, İraq, Livan | [Suriya (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturgik | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 81 | Tacikistan | [Tacik (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 mln | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 82 | Tailand | [Tay (ไทย)](../th/README.md) | `th` | ~61 mln | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 83 | Tanzaniya, Keniya, Uqanda, Konqo - Kinşasa | [Suahili (Kiswahili)](../sw/README.md) | `sw` | ~100 mln | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 84 | Türkiyə, İraq, İran, Suriya | [Kürd (Kurdî)](../ku/README.md) | `ku` | ~30 mln | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 85 | Türkiyə, Kipr | [Türk (Türkçe)](../tr/README.md) | `tr` | ~88 mln | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 86 | Türkmənistan | [Türkmən (Türkmençe)](../tk/README.md) | `tk` | ~7 mln | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 87 | Ukrayna | [Ukrayna (Українська)](../uk/README.md) | `uk` | ~35 mln | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 88 | Vatikan | [Latın (Latina)](../la/README.md) | `la` | liturgik | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 89 | Vyetnam | [Vyetnam (Tiếng Việt)](../vi/README.md) | `vi` | ~86 mln | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 90 | Xorvatiya, Bosniya və Herseqovina | [Xorvat (Hrvatski)](../hr/README.md) | `hr` | ~5.5 mln | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 91 | Yaponiya | [Yapon (日本語)](../jap/README.md) | `jap` | ~125 mln | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 92 | Yeni Zelandiya | [Māori (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 mln | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 93 | Yunanıstan, Kipr | [Yunan (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 mln | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 94 | Zimbabve, Mozambik | [Şona (chiShona)](../sn/README.md) | `sn` | ~14 mln | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 95 | Çexiya | [Çex (Čeština)](../cs/README.md) | `cs` | ~10.7 mln | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 96 | Çin, Qazaxıstan | [Uyğur (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 mln | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 97 | Çin, Tayvan, Sinqapur | [Çin (中文)](../zh/README.md) | `zh` | ~1 140 mln | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 98 | Özbəkistan, Əfqanıstan | [Özbək (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 mln | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 99 | Şimali Makedoniya | [Makedon (Македонски)](../mk/README.md) | `mk` | ~2 mln | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 100 | Şri-Lanka | [Sinhala (සිංහල)](../si/README.md) | `si` | ~17 mln | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 101 | Əfqanıstan, Pakistan | [Puştu (پښتو)](../ps/README.md) | `ps` | ~55 mln | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 102 | Hindistan | [Marathi (मराठी)](../mr/README.md) | `mr` | ~95 mln | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Hindistan | [Hind (हिन्दी)](../hin/README.md) | `hin` | ~610 mln | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Hindistan | [Assam (অসমীয়া)](../as/README.md) | `as` | ~15 mln | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Hindistan | [Qucarat (ગુજરાતી)](../gu/README.md) | `gu` | ~60 mln | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Hindistan | [Odiya (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 mln | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Hindistan, Şri-Lanka, Sinqapur | [Tamil (தமிழ்)](../tam/README.md) | `tam` | ~85 mln | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Hindistan | [Teluqu (తెలుగు)](../te/README.md) | `te` | ~95 mln | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Hindistan | [Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 mln | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Hindistan | [Malayalam (മലയാളം)](../ml/README.md) | `ml` | ~38 mln | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
