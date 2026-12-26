# Китоби Муқаддас — Тоҷикӣ (`tg`)

- **Рамзи забон**: `tg`
- **Файли XML**: [`tgbible.xml`](./tgbible.xml) (7.57 MB)
- **Кишварҳо**: Тоҷикистон
- **Гӯяндагон**: ~10 млн
- **Тарҷума**: Китоби Муқаддас (1992)
- **Таркиб**: **66 китоб**, **1189 боб**, **31 164 оят**

## Формати XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="tg">Китоби Муқаддас (1992)</version>
	</descripion>
	<chapterviews>
		<chapter name="Боб"/>
		<psalom name="Забур"/>
	</chapterviews>
	<booknames>
		<book name="Ҳастӣ" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Дар ибтидо Худо осмон ва заминро офарид.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("tgbible.xml")  # Боркунии файли XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Намоиши китоби 1, боби 1, ояти 1
```

## Харитаи фарогирии ҷаҳон (110 забон)

![Харитаи фарогирии ҷаҳон (110 забон)](../world_coverage_110.svg)

## Ҳамаи 110 забони лоиҳа (аз рӯи кишварҳо)

| № | Кишвар | Забон | Рамзи забон | Гӯяндагон | Бобҳо / Оятҳо | XML | Тарҷума |
|---:|---|---|---|---:|---:|---|---|
| 1 | South Korea, Кореяи Шимолӣ | [Кореягӣ (한국어)](../ko/README.md) | `ko` | ~82 млн | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 2 | Албания, Косово | [Албанӣ (Shqip)](../sq/README.md) | `sq` | ~7.5 млн | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 3 | Арманистон | [Арманӣ (Հայերեն)](../hy/README.md) | `hy` | ~6 млн | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | Африкаи Ҷанубӣ, Намибия | [Африкаанс (Afrikaans)](../af/README.md) | `af` | ~17 млн | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 5 | Африкаи Ҷанубӣ | [isiXhosa](../xh/README.md) | `xh` | ~20 млн | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 6 | Африкаи Ҷанубӣ | [Зулу (isiZulu)](../zu/README.md) | `zu` | ~28 млн | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 7 | Афғонистон, Покистон | [Пушту (پښتو)](../ps/README.md) | `ps` | ~55 млн | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 8 | Байналмилалӣ | [Эсперанто (Esperanto)](../eo/README.md) | `eo` | ~2 млн | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 9 | Бангладеш, Ҳиндустон | [Бинғолӣ (বাংলা)](../bn/README.md) | `bn` | ~270 млн | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 10 | Белорус | [Белорусӣ (Беларуская)](../be/README.md) | `be` | ~6 млн | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 11 | Босния ва Ҳерсеговина | [Босниягӣ (Bosanski)](../bs/README.md) | `bs` | ~2.5 млн | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 12 | Бразилия, Португалия, Ангола, Мозамбик | [Португалӣ (Português)](../pt/README.md) | `pt` | ~265 млн | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 13 | Булғория | [Булғорӣ (Български)](../bg/README.md) | `bg` | ~8 млн | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 14 | Ветнам | [Ветнамӣ (Tiếng Việt)](../vi/README.md) | `vi` | ~86 млн | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 15 | Гаити | [Гаитии креолӣ (Kreyòl)](../ht/README.md) | `ht` | ~12 млн | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 16 | Германия, Австрия, Швейтсария | [Немисӣ (Deutsch)](../de/README.md) | `de` | ~130 млн | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 17 | Гурҷистон | [Гурҷӣ (ქართული)](../ka/README.md) | `ka` | ~4 млн | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 18 | Дания, Гренландия | [Даниягӣ (Dansk)](../da/README.md) | `da` | ~6 млн | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 19 | Зеландияи Нав | [Маорӣ (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 млн | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 20 | Зимбабве, Мозамбик | [chiShona](../sn/README.md) | `sn` | ~14 млн | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 21 | Индонезия | [Индонезӣ (Bahasa Indonesia)](../id/README.md) | `id` | ~200 млн | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 22 | Индонезия | [Ҷаванизӣ (Basa Jawa)](../jv/README.md) | `jv` | ~80 млн | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 23 | Индонезия | [Basa Sunda](../su/README.md) | `su` | ~42 млн | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 24 | Ирландия | [Ирландӣ (Gaeilge)](../ga/README.md) | `ga` | ~1.8 млн | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 25 | Исландия | [Исландӣ (Íslenska)](../is/README.md) | `is` | ~0.38 млн | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 26 | Испания, Андорра | [Каталонӣ (Català)](../ca/README.md) | `ca` | ~10 млн | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 27 | Испания, Мексика, Аргентина, Колумбия | [Испанӣ (Español)](../es/README.md) | `es` | ~560 млн | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 28 | Испания, Фаронса | [Баскӣ (Euskara)](../eu/README.md) | `eu` | ~0.8 млн | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 29 | Испания | [Галисиягӣ (Galego)](../gl/README.md) | `gl` | ~2.4 млн | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 30 | Исроил | [Ибронӣ (עברית)](../heb/README.md) | `heb` | ~9.5 млн | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 31 | Италия, Швейтсария | [Италиявӣ (Italiano)](../it/README.md) | `it` | ~68 млн | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 32 | Иёлоти Муттаҳида, Шоҳигарии Муттаҳида, Канада, Австралия | [Англисӣ (English)](../en/README.md) | `en` | ~1 500 млн | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 33 | Камбоҷа | [Кхмерӣ (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 млн | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 34 | Конго (ҶДК), Конго | [Lingála](../ln/README.md) | `ln` | ~40 млн | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 35 | Лаос | [Лаосӣ (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 млн | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 36 | Латвия | [Латишӣ (Latviešu)](../lv/README.md) | `lv` | ~1.8 млн | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 37 | Лаҳистон | [Лаҳистонӣ (Polski)](../pl/README.md) | `pl` | ~40 млн | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 38 | Литва | [Литвонӣ (Lietuvių)](../lt/README.md) | `lt` | ~3 млн | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 39 | Мадагаскар | [Малагасӣ (Malagasy)](../mg/README.md) | `mg` | ~25 млн | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 40 | Македонияи Шимолӣ | [Мақдунӣ (Македонски)](../mk/README.md) | `mk` | ~2 млн | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 41 | Малайзия, Бруней, Сингапур | [Малайӣ (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 млн | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 42 | Малта | [Малтӣ (Malti)](../mt/README.md) | `mt` | ~0.5 млн | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 43 | Маҷористон | [Маҷорӣ (Magyar)](../hu/README.md) | `hu` | ~13 млн | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 44 | Миср, Арабистони Саудӣ, Ироқ, Марокаш | [Арабӣ (العربية)](../ara/README.md) | `ara` | ~380 млн | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 45 | Муғулистон, Хитой | [Муғулӣ (Монгол)](../mn/README.md) | `mn` | ~6 млн | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 46 | Мянма | [Бирманӣ (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 млн | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 47 | Непал, Ҳиндустон, Бутон | [Непалӣ (नेपाली)](../ne/README.md) | `ne` | ~25 млн | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 48 | Нигерия, Нигер, Гана | [Ҳауса (Hausa)](../ha/README.md) | `ha` | ~75 млн | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 49 | Нигерия | [Игбо (Igbo)](../ig/README.md) | `ig` | ~30 млн | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 50 | Нигерия, Бенин, Того | [Йоруба (Yorùbá)](../yo/README.md) | `yo` | ~45 млн | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 51 | Нидерландия, Белгия, Суринам | [Голландӣ (Nederlands)](../du/README.md) | `du` | ~25 млн | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 52 | Норвегия | [Норвегӣ (Norsk)](../no/README.md) | `no` | ~5.5 млн | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 53 | Озарбойҷон | [Озарбойҷонӣ (Azərbaycan)](../az/README.md) | `az` | ~35 млн | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 54 | Парагвай, Аргентина | [Гуаранӣ (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 млн | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 55 | Перу, Боливия, Эквадор | [Кечуа (Runasimi)](../qu/README.md) | `qu` | ~8 млн | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 56 | Покистон, Ҳиндустон | [Урду (اردو)](../ur/README.md) | `ur` | ~230 млн | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 57 | Покистон, Ҳиндустон | [Синдӣ (سنڌي)](../sd/README.md) | `sd` | ~35 млн | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 58 | Покистон, Ҳиндустон | [Панҷобӣ (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 млн | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 59 | Руанда, Уганда, Конго (ҶДК) | [Киняруанда (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 млн | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 60 | Руминия, Молдова | [Руминӣ (Română)](../ro/README.md) | `ro` | ~24 млн | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 61 | Русия | [Бошқирдӣ (Башҡортса)](../ba/README.md) | `ba` | ~1.2 млн | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 62 | Русия | [Нохчийн](../ce/README.md) | `ce` | ~1.5 млн | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 63 | Русия, Белорус, Қазоқистон | [Русӣ (Русский)](../ru/README.md) | `ru` | ~255 млн | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 64 | Русия, Белорус, Украина, Сербия | [Словѣ́ньскъ](../cu/README.md) | `cu` | динӣ | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 65 | Русия | [Тоторӣ (Татарча)](../tt/README.md) | `tt` | ~5 млн | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 66 | Русия | [Чӑвашла](../cv/README.md) | `cv` | ~1 млн | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 67 | Сербия, Черногория, Босния ва Ҳерсеговина | [Сербӣ (Српски)](../sr/README.md) | `sr` | ~9 млн | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 68 | Словакия | [Словакӣ (Slovenčina)](../sk/README.md) | `sk` | ~5.4 млн | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 69 | Словения | [Словенӣ (Slovenščina)](../sl/README.md) | `sl` | ~2.5 млн | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 70 | Сомалӣ, Эфиопия, Ҷибути | [Сомалӣ (Soomaali)](../so/README.md) | `so` | ~22 млн | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 71 | Сурия, Ироқ, Лубнон | [Суриёнӣ (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | динӣ | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 72 | Таиланд | [Тайӣ (ไทย)](../th/README.md) | `th` | ~61 млн | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 73 | Танзания, Кения, Уганда, Конго (ҶДК) | [Kiswahili](../sw/README.md) | `sw` | ~100 млн | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 74 | Тоҷикистон | **▶ Тоҷикӣ** | `tg` | ~10 млн | 1189 / 31 164 | [`tgbible.xml`](./tgbible.xml) | Китоби Муқаддас (1992) |
| 75 | Туркия, Ироқ, Эрон, Сурия | [Курдӣ (Kurdî)](../ku/README.md) | `ku` | ~30 млн | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 76 | Туркия, Кипр | [Туркӣ (Türkçe)](../tr/README.md) | `tr` | ~88 млн | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 77 | Туркманистон | [Туркманӣ (Türkmençe)](../tk/README.md) | `tk` | ~7 млн | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 78 | Украина | [Украинӣ (Українська)](../uk/README.md) | `uk` | ~35 млн | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 79 | Фаронса, Белгия, Швейтсария, Канада | [Франсузӣ (Français)](../fr/README.md) | `fr` | ~310 млн | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 80 | Филиппин | [Себуано (Cebuano)](../ceb/README.md) | `ceb` | ~25 млн | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 81 | Филиппин | [Филиппинӣ (Tagalog)](../tl/README.md) | `tl` | ~83 млн | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 82 | Финляндия | [Финӣ (Suomi)](../fi/README.md) | `fi` | ~5.5 млн | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 83 | Хитой, Қазоқистон | [Ӯйғурӣ (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 млн | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 84 | Хитой, Тайван, Сингапур | [Хитоӣ (中文)](../zh/README.md) | `zh` | ~1 140 млн | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 85 | Хорватия, Босния ва Ҳерсеговина | [Хорватӣ (Hrvatski)](../hr/README.md) | `hr` | ~5.5 млн | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 86 | Шаҳри Вотикон | [Лотинӣ (Latina)](../la/README.md) | `la` | динӣ | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 87 | Шветсия, Финляндия | [Шведӣ (Svenska)](../sv/README.md) | `sv` | ~10.5 млн | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 88 | Шоҳигарии Муттаҳида | [Валлӣ (Cymraeg)](../cy/README.md) | `cy` | ~0.9 млн | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 89 | Шоҳигарии Муттаҳида | [Шотландии гэлӣ (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 млн | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 90 | Шри-Ланка | [Сингалӣ (සිංහල)](../si/README.md) | `si` | ~17 млн | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 91 | Эритрея, Эфиопия | [Тигриня (ትግርኛ)](../ti/README.md) | `ti` | ~9 млн | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 92 | Эрон, Афғонистон | [Форсӣ (فارسی)](../fa/README.md) | `fa` | ~110 млн | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 93 | Эстония | [Эстонӣ (Eesti)](../et/README.md) | `et` | ~1.1 млн | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 94 | Эфиопия, Кения | [Оромо (Afaan Oromoo)](../om/README.md) | `om` | ~40 млн | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 95 | Эфиопия | [Амҳарӣ (አማርኛ)](../am/README.md) | `am` | ~57 млн | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 96 | Юнон, Кипр | [Юнонӣ (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 млн | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 97 | Япония | [Японӣ (日本語)](../jap/README.md) | `jap` | ~125 млн | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 98 | Қазоқистон | [Қазоқӣ (Қазақша)](../kk/README.md) | `kk` | ~16 млн | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 99 | Қирғизистон | [Қирғизӣ (Кыргызча)](../ky/README.md) | `ky` | ~5 млн | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 100 | Ҷумҳурии Чех | [Чехӣ (Čeština)](../cs/README.md) | `cs` | ~10.7 млн | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 101 | Ӯзбекистон, Афғонистон | [Ӯзбекӣ (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 млн | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 102 | Ҳиндустон | [Маратҳӣ (मराठी)](../mr/README.md) | `mr` | ~95 млн | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Ҳиндустон | [Ҳиндӣ (हिन्दी)](../hin/README.md) | `hin` | ~610 млн | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Ҳиндустон | [Ассомӣ (অসমীয়া)](../as/README.md) | `as` | ~15 млн | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Ҳиндустон | [Гуҷаротӣ (ગુજરાતી)](../gu/README.md) | `gu` | ~60 млн | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Ҳиндустон | [Одия (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 млн | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Ҳиндустон, Шри-Ланка, Сингапур | [Тамилӣ (தமிழ்)](../tam/README.md) | `tam` | ~85 млн | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Ҳиндустон | [Телугу (తెలుగు)](../te/README.md) | `te` | ~95 млн | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Ҳиндустон | [Каннада (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 млн | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Ҳиндустон | [Малаяламӣ (മലയാളം)](../ml/README.md) | `ml` | ~38 млн | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
