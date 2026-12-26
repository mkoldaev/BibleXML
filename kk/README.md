# Киелі Кітап — Қазақша (`kk`)

- **Тіл коды**: `kk`
- **XML файлы**: [`kkbible.xml`](./kkbible.xml) (8.41 MB)
- **Елдер**: Қазақстан
- **Сөйлеушілер**: ~16 млн
- **Аударма**: Киелі Кітап
- **Құрамы**: **66 кітап**, **1189 тарау**, **31 062 аят**

## XML форматы (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="kk">Киелі Кітап</version>
	</descripion>
	<chapterviews>
		<chapter name="Тарау"/>
		<psalom name="Забур жырлары"/>
	</chapterviews>
	<booknames>
		<book name="Жаратылыстың басталуы" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Әуел баста Құдай аспан мен жерді жаратты.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("kkbible.xml")  # XML файлын жүктеу
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # 1-кітап, 1-тарау, 1-аятты шығару
```

## Әлемдік қамту картасы (110 тіл)

![Әлемдік қамту картасы (110 тіл)](../world_coverage_110.svg)

## Жобаның барлық 110 тілі (елдер бойынша)

| № | Ел | Тіл | Тіл коды | Сөйлеушілер | Тараулар / Аяттар | XML | Аударма |
|---:|---|---|---|---:|---:|---|---|
| 1 | Албания, Косово | [Албан тілі (Shqip)](../sq/README.md) | `sq` | ~7.5 млн | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 2 | Америка Құрама Штаттары, Ұлыбритания, Канада, Австралия | [Ағылшын тілі (English)](../en/README.md) | `en` | ~1 500 млн | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 3 | Армения | [Армян тілі (Հայերեն)](../hy/README.md) | `hy` | ~6 млн | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | Ауғанстан, Пәкістан | [Пушту тілі (پښتو)](../ps/README.md) | `ps` | ~55 млн | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 5 | Бангладеш, Үндістан | [Бенгал тілі (বাংলা)](../bn/README.md) | `bn` | ~270 млн | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 6 | Беларусь | [Беларусь тілі (Беларуская)](../be/README.md) | `be` | ~6 млн | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 7 | Болгария | [Болгар тілі (Български)](../bg/README.md) | `bg` | ~8 млн | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 8 | Босния және Герцеговина | [Босния тілі (Bosanski)](../bs/README.md) | `bs` | ~2.5 млн | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 9 | Бразилия, Португалия, Ангола, Мозамбик | [Португал тілі (Português)](../pt/README.md) | `pt` | ~265 млн | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 10 | Ватикан | [Латын тілі (Latina)](../la/README.md) | `la` | діни | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 11 | Венгрия | [Венгр тілі (Magyar)](../hu/README.md) | `hu` | ~13 млн | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 12 | Вьетнам | [Вьетнам тілі (Tiếng Việt)](../vi/README.md) | `vi` | ~86 млн | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 13 | Гаити | [Гаити тілі (Kreyòl)](../ht/README.md) | `ht` | ~12 млн | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 14 | Германия, Австрия, Швейцария | [Неміс тілі (Deutsch)](../de/README.md) | `de` | ~130 млн | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 15 | Грекия, Кипр | [Грек тілі (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 млн | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 16 | Грузия | [Грузин тілі (ქართული)](../ka/README.md) | `ka` | ~4 млн | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 17 | Дания, Гренландия | [Дат тілі (Dansk)](../da/README.md) | `da` | ~6 млн | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 18 | Жапония | [Жапон тілі (日本語)](../jap/README.md) | `jap` | ~125 млн | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 19 | Жаңа Зеландия | [Маори тілі (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 млн | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 20 | Зимбабве, Мозамбик | [Шона тілі (chiShona)](../sn/README.md) | `sn` | ~14 млн | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 21 | Израиль | [Иврит тілі (עברית)](../heb/README.md) | `heb` | ~9.5 млн | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 22 | Индонезия | [Индонезия тілі (Bahasa Indonesia)](../id/README.md) | `id` | ~200 млн | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 23 | Индонезия | [Ява тілі (Basa Jawa)](../jv/README.md) | `jv` | ~80 млн | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 24 | Индонезия | [Сундан тілі (Basa Sunda)](../su/README.md) | `su` | ~42 млн | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 25 | Иран, Ауғанстан | [Парсы тілі (فارسی)](../fa/README.md) | `fa` | ~110 млн | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 26 | Ирландия | [Ирланд тілі (Gaeilge)](../ga/README.md) | `ga` | ~1.8 млн | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 27 | Исландия | [Исланд тілі (Íslenska)](../is/README.md) | `is` | ~0.38 млн | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 28 | Испания, Андорра | [Каталан тілі (Català)](../ca/README.md) | `ca` | ~10 млн | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 29 | Испания, Мексика, Аргентина, Колумбия | [Испан тілі (Español)](../es/README.md) | `es` | ~560 млн | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 30 | Испания, Франция | [Баск тілі (Euskara)](../eu/README.md) | `eu` | ~0.8 млн | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 31 | Испания | [Галисия тілі (Galego)](../gl/README.md) | `gl` | ~2.4 млн | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 32 | Италия, Швейцария | [Итальян тілі (Italiano)](../it/README.md) | `it` | ~68 млн | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 33 | Камбоджа | [Кхмер тілі (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 млн | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 34 | Конго, Конго-Браззавиль Республикасы | [Лингала тілі (Lingála)](../ln/README.md) | `ln` | ~40 млн | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 35 | Лаос | [Лаос тілі (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 млн | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 36 | Латвия | [Латыш тілі (Latviešu)](../lv/README.md) | `lv` | ~1.8 млн | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 37 | Литва | [Литва тілі (Lietuvių)](../lt/README.md) | `lt` | ~3 млн | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 38 | Мадагаскар | [Малагаси тілі (Malagasy)](../mg/README.md) | `mg` | ~25 млн | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 39 | Малайзия, Бруней, Сингапур | [Малай тілі (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 млн | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 40 | Мальта | [Мальта тілі (Malti)](../mt/README.md) | `mt` | ~0.5 млн | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 41 | Моңғолия, Қытай | [Моңғол тілі (Монгол)](../mn/README.md) | `mn` | ~6 млн | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 42 | Мысыр, Сауд Арабиясы, Ирак, Марокко | [Араб тілі (العربية)](../ara/README.md) | `ara` | ~380 млн | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 43 | Мьянма (Бирма) | [Бирма тілі (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 млн | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 44 | Непал, Үндістан, Бутан | [Непал тілі (नेपाली)](../ne/README.md) | `ne` | ~25 млн | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 45 | Нигерия, Нигер, Гана | [Хауса тілі (Hausa)](../ha/README.md) | `ha` | ~75 млн | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 46 | Нигерия | [Игбо тілі (Igbo)](../ig/README.md) | `ig` | ~30 млн | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 47 | Нигерия, Бенин, Того | [Йоруба тілі (Yorùbá)](../yo/README.md) | `yo` | ~45 млн | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 48 | Нидерланд, Бельгия, Суринам | [Нидерланд тілі (Nederlands)](../du/README.md) | `du` | ~25 млн | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 49 | Норвегия | [Норвег тілі (Norsk)](../no/README.md) | `no` | ~5.5 млн | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 50 | Оңтүстік Африка Республикасы, Намибия | [Африкаанс тілі (Afrikaans)](../af/README.md) | `af` | ~17 млн | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 51 | Оңтүстік Африка Республикасы | [Кхоса тілі (isiXhosa)](../xh/README.md) | `xh` | ~20 млн | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 52 | Оңтүстік Африка Республикасы | [Зулу тілі (isiZulu)](../zu/README.md) | `zu` | ~28 млн | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 53 | Оңтүстік Корея, Солтүстік Корея | [Корей тілі (한국어)](../ko/README.md) | `ko` | ~82 млн | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 54 | Парагвай, Аргентина | [Гуарани тілі (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 млн | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 55 | Перу, Боливия, Эквадор | [Кечуа тілі (Runasimi)](../qu/README.md) | `qu` | ~8 млн | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 56 | Польша | [Поляк тілі (Polski)](../pl/README.md) | `pl` | ~40 млн | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 57 | Пәкістан, Үндістан | [Урду тілі (اردو)](../ur/README.md) | `ur` | ~230 млн | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 58 | Пәкістан, Үндістан | [Синдхи тілі (سنڌي)](../sd/README.md) | `sd` | ~35 млн | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 59 | Пәкістан, Үндістан | [Пенджаб тілі (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 млн | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 60 | Ресей | [Башқұрт тілі (Башҡортса)](../ba/README.md) | `ba` | ~1.2 млн | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 61 | Ресей | [Шешен тілі (Нохчийн)](../ce/README.md) | `ce` | ~1.5 млн | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 62 | Ресей, Беларусь, Қазақстан | [Орыс тілі (Русский)](../ru/README.md) | `ru` | ~255 млн | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 63 | Ресей, Беларусь, Украина, Сербия | [Шіркеулік славян тілі (Словѣ́ньскъ)](../cu/README.md) | `cu` | діни | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 64 | Ресей | [Татар тілі (Татарча)](../tt/README.md) | `tt` | ~5 млн | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 65 | Ресей | [Чуваш тілі (Чӑвашла)](../cv/README.md) | `cv` | ~1 млн | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 66 | Руанда, Уганда, Конго | [Киньяруанда тілі (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 млн | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 67 | Румыния, Молдова | [Румын тілі (Română)](../ro/README.md) | `ro` | ~24 млн | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 68 | Сербия, Черногория, Босния және Герцеговина | [Серб тілі (Српски)](../sr/README.md) | `sr` | ~9 млн | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 69 | Сирия, Ирак, Ливан | [Сирия тілі (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | діни | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 70 | Словакия | [Словак тілі (Slovenčina)](../sk/README.md) | `sk` | ~5.4 млн | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 71 | Словения | [Словен тілі (Slovenščina)](../sl/README.md) | `sl` | ~2.5 млн | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 72 | Солтүстік Македония | [Македон тілі (Македонски)](../mk/README.md) | `mk` | ~2 млн | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 73 | Сомали, Эфиопия, Джибути | [Сомали тілі (Soomaali)](../so/README.md) | `so` | ~22 млн | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 74 | Таиланд | [Тай тілі (ไทย)](../th/README.md) | `th` | ~61 млн | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 75 | Танзания, Кения, Уганда, Конго | [Суахили тілі (Kiswahili)](../sw/README.md) | `sw` | ~100 млн | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 76 | Түркия, Ирак, Иран, Сирия | [Күрд тілі (Kurdî)](../ku/README.md) | `ku` | ~30 млн | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 77 | Түркия, Кипр | [Түрік тілі (Türkçe)](../tr/README.md) | `tr` | ~88 млн | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 78 | Түрікменстан | [Түрікмен тілі (Türkmençe)](../tk/README.md) | `tk` | ~7 млн | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 79 | Тәжікстан | [Тәжік тілі (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 млн | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 80 | Украина | [Украин тілі (Українська)](../uk/README.md) | `uk` | ~35 млн | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 81 | Филиппин аралдары | [Себуано тілі (Cebuano)](../ceb/README.md) | `ceb` | ~25 млн | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 82 | Филиппин аралдары | [Филиппин тілі (Tagalog)](../tl/README.md) | `tl` | ~83 млн | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 83 | Финляндия | [Фин тілі (Suomi)](../fi/README.md) | `fi` | ~5.5 млн | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 84 | Франция, Бельгия, Швейцария, Канада | [Француз тілі (Français)](../fr/README.md) | `fr` | ~310 млн | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 85 | Халықаралық | [Эсперанто тілі (Esperanto)](../eo/README.md) | `eo` | ~2 млн | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 86 | Хорватия, Босния және Герцеговина | [Хорват тілі (Hrvatski)](../hr/README.md) | `hr` | ~5.5 млн | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 87 | Чехия | [Чех тілі (Čeština)](../cs/README.md) | `cs` | ~10.7 млн | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 88 | Швеция, Финляндия | [Швед тілі (Svenska)](../sv/README.md) | `sv` | ~10.5 млн | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 89 | Шри-Ланка | [Сингал тілі (සිංහල)](../si/README.md) | `si` | ~17 млн | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 90 | Эритрея, Эфиопия | [Тигринья тілі (ትግርኛ)](../ti/README.md) | `ti` | ~9 млн | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 91 | Эстония | [Эстон тілі (Eesti)](../et/README.md) | `et` | ~1.1 млн | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 92 | Эфиопия, Кения | [Оромо тілі (Afaan Oromoo)](../om/README.md) | `om` | ~40 млн | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 93 | Эфиопия | [Амхар тілі (አማርኛ)](../am/README.md) | `am` | ~57 млн | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 94 | Қазақстан | **▶ Қазақ тілі (Қазақша)** | `kk` | ~16 млн | 1189 / 31 062 | [`kkbible.xml`](./kkbible.xml) | Киелі Кітап |
| 95 | Қырғызстан | [Қырғыз тілі (Кыргызча)](../ky/README.md) | `ky` | ~5 млн | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 96 | Қытай, Қазақстан | [Ұйғыр тілі (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 млн | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 97 | Қытай, Тайвань, Сингапур | [Қытай тілі (中文)](../zh/README.md) | `zh` | ~1 140 млн | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 98 | Ұлыбритания | [Валлий тілі (Cymraeg)](../cy/README.md) | `cy` | ~0.9 млн | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 99 | Ұлыбритания | [Шотландиялық гэль тілі (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 млн | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 100 | Әзірбайжан | [Әзірбайжан тілі (Azərbaycan)](../az/README.md) | `az` | ~35 млн | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 101 | Өзбекстан, Ауғанстан | [Өзбек тілі (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 млн | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 102 | Үндістан | [Маратхи тілі (मराठी)](../mr/README.md) | `mr` | ~95 млн | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Үндістан | [Хинди тілі (हिन्दी)](../hin/README.md) | `hin` | ~610 млн | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Үндістан | [Ассам тілі (অসমীয়া)](../as/README.md) | `as` | ~15 млн | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Үндістан | [Гуджарати тілі (ગુજરાતી)](../gu/README.md) | `gu` | ~60 млн | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Үндістан | [Ория тілі (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 млн | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Үндістан, Шри-Ланка, Сингапур | [Тамил тілі (தமிழ்)](../tam/README.md) | `tam` | ~85 млн | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Үндістан | [Телугу тілі (తెలుగు)](../te/README.md) | `te` | ~95 млн | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Үндістан | [Каннада тілі (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 млн | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Үндістан | [Малаялам тілі (മലയാളം)](../ml/README.md) | `ml` | ~38 млн | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
