# ព្រះគម្ពីរ — ភាសាខ្មែរ (`km`)

- **កូដភាសា**: `km`
- **ឯកសារ XML**: [`kmbible.xml`](./kmbible.xml) (15.01 MB)
- **ប្រទេស**: កម្ពុជា
- **អ្នកនិយាយ**: ~18 លាន
- **ការបកប្រែ**: Khmer Standard Version (2005)
- **ខ្លឹមសារ**: **66 គម្ពីរ**, **1189 ជំពូក**, **31 102 ខ**

## ទម្រង់ XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="km">ព្រះគម្ពីរ — Khmer Standard Version (2005)</version>
	</descripion>
	<chapterviews>
		<chapter name="ជំពូក"/>
		<psalom name="ទំនុកតម្កើង"/>
	</chapterviews>
	<booknames>
		<book name="លោកុប្បត្តិ" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">កាល​ពី​ដើម​ដំបូង​បង្អស់ ព្រះ‌ជាម្ចាស់​បាន​បង្កើត​ផ្ទៃ​មេឃ និង​ផែនដី ។</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("kmbible.xml")  # ផ្ទុកឯកសារ XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # បង្ហាញគម្ពីរទី ១ ជំពូក ១ ខ ១
```

## ផែនទីគ្របដណ្តប់ពិភពលោក (១១០ ភាសា)

![ផែនទីគ្របដណ្តប់ពិភពលោក (១១០ ភាសា)](../world_coverage_110.svg)

## ភាសាទាំង ១១០ នៃគម្រោង (តាមប្រទេស)

| # | ប្រទេស | ភាសា | កូដភាសា | អ្នកនិយាយ | ជំពូក / ខ | XML | ការបកប្រែ |
|---:|---|---|---|---:|---:|---|---|
| 1 | កម្ពុជា | **▶ ខ្មែរ (ភាសាខ្មែរ)** | `km` | ~18 លាន | 1189 / 31 102 | [`kmbible.xml`](./kmbible.xml) | Khmer Standard Version (2005) |
| 2 | កាហ្សាក់ស្ថាន | [កាហ្សាក់ (Қазақша)](../kk/README.md) | `kk` | ~16 លាន | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 3 | កុងហ្គោ- គីនស្ហាសា, កុងហ្គោ - ប្រាហ្សាវីល | [លីនកាឡា (Lingála)](../ln/README.md) | `ln` | ~40 លាន | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 4 | កូរ៉េ​ខាង​ត្បូង, កូរ៉េ​ខាង​ជើង | [កូរ៉េ (한국어)](../ko/README.md) | `ko` | ~82 លាន | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 5 | កៀហ្ស៊ីស៊ីស្ថាន | [​កៀហ្ស៊ីស (Кыргызча)](../ky/README.md) | `ky` | ~5 លាន | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 6 | ក្រិក, ស៊ីប | [ក្រិក (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 លាន | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 7 | ក្រូអាស៊ី, បូស្ន៊ី និងហឺហ្ស៊ីហ្គូវីណា | [ក្រូអាត (Hrvatski)](../hr/README.md) | `hr` | ~5.5 លាន | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 8 | ចក្រភព​អង់គ្លេស | [វេល (Cymraeg)](../cy/README.md) | `cy` | ~0.9 លាន | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 9 | ចក្រភព​អង់គ្លេស | [ស្កុតហ្កែលិគ (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 លាន | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 10 | ចិន, កាហ្សាក់ស្ថាន | [អ៊ុយហ្គឺរ (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 លាន | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 11 | ចិន, តៃវ៉ាន់, សិង្ហបុរី | [ចិន (中文)](../zh/README.md) | `zh` | ~1 140 លាន | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 12 | ឆែក | [ឆែក (Čeština)](../cs/README.md) | `cs` | ~10.7 លាន | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 13 | ជប៉ុន | [ជប៉ុន (日本語)](../jap/README.md) | `jap` | ~125 លាន | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 14 | ដាណឺម៉ាក, ហ្គ្រោអង់ឡង់ | [ដាណឺម៉ាក (Dansk)](../da/README.md) | `da` | ~6 លាន | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 15 | តង់សានី, កេនយ៉ា, អ៊ូហ្គង់ដា, កុងហ្គោ- គីនស្ហាសា | [ស្វាហ៊ីលី (Kiswahili)](../sw/README.md) | `sw` | ~100 លាន | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 16 | តាហ្ស៊ីគីស្ថាន | [តាហ្ស៊ីគ (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 លាន | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 17 | តួកគី, អ៊ីរ៉ាក់, អ៊ីរ៉ង់, ស៊ីរី | [ឃឺដ (Kurdî)](../ku/README.md) | `ku` | ~30 លាន | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 18 | តួកគី, ស៊ីប | [ទួរគី (Türkçe)](../tr/README.md) | `tr` | ~88 លាន | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 19 | តួកម៉េនីស្ថាន | [តួកម៉េន (Türkmençe)](../tk/README.md) | `tk` | ~7 លាន | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 20 | ថៃ | [ថៃ (ไทย)](../th/README.md) | `th` | ~61 លាន | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 21 | នីហ្សេរីយ៉ា, នីហ្សេ, ហ្គាណា | [ហូសា (Hausa)](../ha/README.md) | `ha` | ~75 លាន | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 22 | នីហ្សេរីយ៉ា | [អ៊ីកបូ (Igbo)](../ig/README.md) | `ig` | ~30 លាន | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 23 | នីហ្សេរីយ៉ា, បេណាំង, តូហ្គោ | [យរូបា (Yorùbá)](../yo/README.md) | `yo` | ~45 លាន | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 24 | នូវែល​សេឡង់ | [ម៉ោរី (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 លាន | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 25 | នេប៉ាល់, ឥណ្ឌា, ប៊ូតង់ | [នេប៉ាល់ (नेपाली)](../ne/README.md) | `ne` | ~25 លាន | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 26 | ន័រវែស | [ន័រវែស (Norsk)](../no/README.md) | `no` | ~5.5 លាន | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 27 | បង់ក្លាដែស, ឥណ្ឌា | [បង់ក្លាដែស (বাংলা)](../bn/README.md) | `bn` | ~270 លាន | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 28 | បារាំង, បែលហ្ស៊ិក, ស្វ៊ីស, កាណាដា | [បារាំង (Français)](../fr/README.md) | `fr` | ~310 លាន | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 29 | បុរី​វ៉ាទីកង់ | [ឡាតំាង (Latina)](../la/README.md) | `la` | សាសនា | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 30 | បូស្ន៊ី និងហឺហ្ស៊ីហ្គូវីណា | [បូស្នី (Bosanski)](../bs/README.md) | `bs` | ~2.5 លាន | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 31 | បេឡារុស | [បេឡារុស (Беларуская)](../be/README.md) | `be` | ~6 លាន | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 32 | ប៉ាគីស្ថាន, ឥណ្ឌា | [អ៊ូរឌូ (اردو)](../ur/README.md) | `ur` | ~230 លាន | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 33 | ប៉ាគីស្ថាន, ឥណ្ឌា | [ស៊ីនឌី (سنڌي)](../sd/README.md) | `sd` | ~35 លាន | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 34 | ប៉ាគីស្ថាន, ឥណ្ឌា | [បឹនជាពិ (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 លាន | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 35 | ប៉ារ៉ាហ្គាយ, អាហ្សង់ទីន | [ហ្គូរ៉ានី (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 លាន | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 36 | ប៉ូឡូញ | [ប៉ូឡូញ (Polski)](../pl/README.md) | `pl` | ~40 លាន | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 37 | ប៉េរូ, បូលីវី, អេក្វាទ័រ | [ហ្គិកឈួ (Runasimi)](../qu/README.md) | `qu` | ~8 លាន | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 38 | ប៊ុលហ្ការី | [ប៊ុលហ្ការី (Български)](../bg/README.md) | `bg` | ~8 លាន | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 39 | ប្រេស៊ីល, ព័រទុយហ្កាល់, អង់ហ្គោឡា, ម៉ូសំប៊ិក | [ព័រទុយហ្គាល់ (Português)](../pt/README.md) | `pt` | ~265 លាន | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 40 | មីយ៉ាន់ម៉ា (ភូមា) | [ភូមា (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 លាន | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 41 | ម៉ាដាហ្គាស្កា | [ម៉ាឡាហ្គាស៊ី (Malagasy)](../mg/README.md) | `mg` | ~25 លាន | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 42 | ម៉ាល់ត៍ | [ម៉ាល់តា (Malti)](../mt/README.md) | `mt` | ~0.5 លាន | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 43 | ម៉ាសេដ្វានខាងជើង | [ម៉ាសេដូនី (Македонски)](../mk/README.md) | `mk` | ~2 លាន | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 44 | ម៉ាឡេស៊ី, ព្រុយណេ, សិង្ហបុរី | [ម៉ាឡេ (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 លាន | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 45 | ម៉ុងហ្គោលី, ចិន | [ម៉ុងហ្គោលី (Монгол)](../mn/README.md) | `mn` | ~6 លាន | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 46 | រវ៉ាន់ដា, អ៊ូហ្គង់ដា, កុងហ្គោ- គីនស្ហាសា | [គិនយ៉ាវ៉ាន់ដា (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 លាន | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 47 | រុស្ស៊ី | [បាស្គៀ (Башҡортса)](../ba/README.md) | `ba` | ~1.2 លាន | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 48 | រុស្ស៊ី | [ឈីឆេន (Нохчийн)](../ce/README.md) | `ce` | ~1.5 លាន | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 49 | រុស្ស៊ី, បេឡារុស, កាហ្សាក់ស្ថាន | [រុស្ស៊ី (Русский)](../ru/README.md) | `ru` | ~255 លាន | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 50 | រុស្ស៊ី, បេឡារុស, អ៊ុយក្រែន, សែប៊ី | [ឈើជស្លាវិក (Словѣ́ньскъ)](../cu/README.md) | `cu` | សាសនា | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 51 | រុស្ស៊ី | [តាតា (Татарча)](../tt/README.md) | `tt` | ~5 លាន | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 52 | រុស្ស៊ី | [ឈូវ៉ាស (Чӑвашла)](../cv/README.md) | `cv` | ~1 លាន | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 53 | រូម៉ានី, ម៉ុលដាវី | [រូម៉ានី (Română)](../ro/README.md) | `ro` | ~24 លាន | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 54 | លីទុយអានី | [លីទុយអានី (Lietuvių)](../lt/README.md) | `lt` | ~3 លាន | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 55 | វៀតណាម | [វៀតណាម (Tiếng Việt)](../vi/README.md) | `vi` | ~86 លាន | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 56 | សហរដ្ឋអាមេរិក, ចក្រភព​អង់គ្លេស, កាណាដា, អូស្ត្រាលី | [អង់គ្លេស (English)](../en/README.md) | `en` | ~1 500 លាន | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 57 | សូម៉ាលី, អេត្យូពី, ជីប៊ូទី | [សូម៉ាលី (Soomaali)](../so/README.md) | `so` | ~22 លាន | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 58 | សែប៊ី, ម៉ុងតេណេហ្គ្រោ, បូស្ន៊ី និងហឺហ្ស៊ីហ្គូវីណា | [ស៊ែប (Српски)](../sr/README.md) | `sr` | ~9 លាន | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 59 | ស៊ីមបាវ៉េ, ម៉ូសំប៊ិក | [សូណា (chiShona)](../sn/README.md) | `sn` | ~14 លាន | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 60 | ស៊ីរី, អ៊ីរ៉ាក់, លីបង់ | [ស៊ីរី (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | សាសនា | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 61 | ស៊ុយអែត, ហ្វាំងឡង់ | [ស៊ុយអែត (Svenska)](../sv/README.md) | `sv` | ~10.5 លាន | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 62 | ស្រីលង្កា | [ស្រីលង្កា (සිංහල)](../si/README.md) | `si` | ~17 លាន | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 63 | ស្លូវេនី | [ស្លូវ៉ានី (Slovenščina)](../sl/README.md) | `sl` | ~2.5 លាន | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 64 | ស្លូវ៉ាគី | [ស្លូវ៉ាគី (Slovenčina)](../sk/README.md) | `sk` | ~5.4 លាន | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 65 | ហុងគ្រី | [ហុងគ្រី (Magyar)](../hu/README.md) | `hu` | ~13 លាន | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 66 | ហូឡង់, បែលហ្ស៊ិក, សូរីណាម | [ហូឡង់ (Nederlands)](../du/README.md) | `du` | ~25 លាន | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 67 | ហៃទី | [ហៃទី (Kreyòl)](../ht/README.md) | `ht` | ~12 លាន | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 68 | ហ្វាំងឡង់ | [ហ្វាំងឡង់ (Suomi)](../fi/README.md) | `fi` | ~5.5 លាន | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 69 | ហ្វ៊ីលីពីន | [ស៊ីប៊ូអាណូ (Cebuano)](../ceb/README.md) | `ceb` | ~25 លាន | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 70 | ហ្វ៊ីលីពីន | [ហ្វ៊ីលីពីន (Tagalog)](../tl/README.md) | `tl` | ~83 លាន | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 71 | ហ្សកហ្ស៊ី | [ហ្សក​ហ្ស៊ី (ქართული)](../ka/README.md) | `ka` | ~4 លាន | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 72 | ឡាវ | [ឡាវ (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 លាន | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 73 | ឡេតូនី | [ឡាតវី (Latviešu)](../lv/README.md) | `lv` | ~1.8 លាន | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 74 | អន្តរជាតិ | [អេស្ពេរ៉ាន់តូ (Esperanto)](../eo/README.md) | `eo` | ~2 លាន | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 75 | អាមេនី | [អាមេនី (Հայերեն)](../hy/README.md) | `hy` | ~6 លាន | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 76 | អាល់បានី, កូសូវ៉ូ | [អាល់បានី (Shqip)](../sq/README.md) | `sq` | ~7.5 លាន | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 77 | អាល្លឺម៉ង់, អូទ្រីស, ស្វ៊ីស | [អាល្លឺម៉ង់ (Deutsch)](../de/README.md) | `de` | ~130 លាន | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 78 | អាស៊ែបៃហ្សង់ | [អាស៊ែបៃហ្សង់ (Azərbaycan)](../az/README.md) | `az` | ~35 លាន | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 79 | អាហ្វហ្កានីស្ថាន, ប៉ាគីស្ថាន | [បាស្តូ (پښتو)](../ps/README.md) | `ps` | ~55 លាន | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 80 | អាហ្វ្រិកខាងត្បូង, ណាមីប៊ី | [អាហ្វ្រិកាន (Afrikaans)](../af/README.md) | `af` | ~17 លាន | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 81 | អាហ្វ្រិកខាងត្បូង | [ឃសា (isiXhosa)](../xh/README.md) | `xh` | ~20 លាន | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 82 | អាហ្វ្រិកខាងត្បូង | [ហ្សូលូ (isiZulu)](../zu/README.md) | `zu` | ~28 លាន | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 83 | អៀរឡង់ | [អៀរឡង់ (Gaeilge)](../ga/README.md) | `ga` | ~1.8 លាន | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 84 | អេត្យូពី, កេនយ៉ា | [អូរ៉ូម៉ូ (Afaan Oromoo)](../om/README.md) | `om` | ~40 លាន | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 85 | អេត្យូពី | [អាំហារិក (አማርኛ)](../am/README.md) | `am` | ~57 លាន | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 86 | អេរីត្រេ, អេត្យូពី | [ទីហ្គ្រីញ៉ា (ትግርኛ)](../ti/README.md) | `ti` | ~9 លាន | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 87 | អេស្តូនី | [អេស្តូនី (Eesti)](../et/README.md) | `et` | ~1.1 លាន | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 88 | អេស្ប៉ាញ, អង់ដូរ៉ា | [កាតាឡាន (Català)](../ca/README.md) | `ca` | ~10 លាន | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 89 | អេស្ប៉ាញ, ម៉ិកស៊ិក, អាហ្សង់ទីន, កូឡុំប៊ី | [អេស្ប៉ាញ (Español)](../es/README.md) | `es` | ~560 លាន | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 90 | អេស្ប៉ាញ, បារាំង | [បាសខ៍ (Euskara)](../eu/README.md) | `eu` | ~0.8 លាន | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 91 | អេស្ប៉ាញ | [ហ្កាលីស្យាន (Galego)](../gl/README.md) | `gl` | ~2.4 លាន | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 92 | អេហ្ស៊ីប, អារ៉ាប៊ីសាអូឌីត, អ៊ីរ៉ាក់, ម៉ារ៉ុក | [អារ៉ាប់ (العربية)](../ara/README.md) | `ara` | ~380 លាន | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 93 | អ៊ីតាលី, ស្វ៊ីស | [អ៊ីតាលី (Italiano)](../it/README.md) | `it` | ~68 លាន | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 94 | អ៊ីរ៉ង់, អាហ្វហ្កានីស្ថាន | [ភឺសៀន (فارسی)](../fa/README.md) | `fa` | ~110 លាន | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 95 | អ៊ីស្រាអែល | [ហេប្រឺ (עברית)](../heb/README.md) | `heb` | ~9.5 លាន | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 96 | អ៊ីស្លង់ | [អ៊ីស្លង់ (Íslenska)](../is/README.md) | `is` | ~0.38 លាន | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 97 | អ៊ុយក្រែន | [អ៊ុយក្រែន (Українська)](../uk/README.md) | `uk` | ~35 លាន | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 98 | អ៊ូសបេគីស្ថាន, អាហ្វហ្កានីស្ថាន | [អ៊ូសបេគ (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 លាន | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 99 | ឥណ្ឌូណេស៊ី | [ឥណ្ឌូណេស៊ី (Bahasa Indonesia)](../id/README.md) | `id` | ~200 លាន | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 100 | ឥណ្ឌូណេស៊ី | [ជ្វា (Basa Jawa)](../jv/README.md) | `jv` | ~80 លាន | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 101 | ឥណ្ឌូណេស៊ី | [ស៊ូដង់ (Basa Sunda)](../su/README.md) | `su` | ~42 លាន | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 102 | ឥណ្ឌា | [ម៉ារ៉ាធី (मराठी)](../mr/README.md) | `mr` | ~95 លាន | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | ឥណ្ឌា | [ហិណ្ឌី (हिन्दी)](../hin/README.md) | `hin` | ~610 លាន | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | ឥណ្ឌា | [អាសាមីស (অসমীয়া)](../as/README.md) | `as` | ~15 លាន | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | ឥណ្ឌា | [ហ្គុយ៉ារ៉ាទី (ગુજરાતી)](../gu/README.md) | `gu` | ~60 លាន | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | ឥណ្ឌា | [អូឌៀ (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 លាន | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | ឥណ្ឌា, ស្រីលង្កា, សិង្ហបុរី | [តាមីល (தமிழ்)](../tam/README.md) | `tam` | ~85 លាន | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | ឥណ្ឌា | [តេលុគុ (తెలుగు)](../te/README.md) | `te` | ~95 លាន | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | ឥណ្ឌា | [ខាណាដា (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 លាន | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | ឥណ្ឌា | [ម៉ាឡាយ៉ាឡាម (മലയാളം)](../ml/README.md) | `ml` | ~38 លាន | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
