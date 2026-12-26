# พระคัมภีร์ — ไทย (`th`)

- **รหัสภาษา**: `th`
- **ไฟล์ XML**: [`thbible.xml`](./thbible.xml) (11.52 MB)
- **ประเทศ**: ไทย
- **ผู้พูด**: ~61 ล้าน
- **ฉบับแปล**: Thai KJV
- **เนื้อหา**: **66 เล่ม**, **1189 บท**, **31 375 ข้อ**

## รูปแบบ XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="th">พระคัมภีร์ — Thai KJV</version>
	</descripion>
	<chapterviews>
		<chapter name="บท"/>
		<psalom name="สดุดี"/>
	</chapterviews>
	<booknames>
		<book name="ปฐมกาล" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">ในเริ่มแรกนั้นพระเจ้าทรงเนรมิตสร้างฟ้าและแผ่นดินโลก</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("thbible.xml")  # โหลดไฟล์ XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # แสดงพระธรรม 1 บท 1 ข้อ 1
```

## แผนที่ครอบคลุมทั่วโลก (110 ภาษา)

![แผนที่ครอบคลุมทั่วโลก (110 ภาษา)](../world_coverage_110.svg)

## ทั้ง 110 ภาษาในโครงการ (จัดกลุ่มตามประเทศ)

| # | ประเทศ | ภาษา | รหัสภาษา | ผู้พูด | บท / ข้อ | XML | ฉบับแปล |
|---:|---|---|---|---:|---:|---|---|
| 1 | กรีซ, ไซปรัส | [กรีก (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 ล้าน | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 2 | กัมพูชา | [เขมร (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 ล้าน | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 3 | คองโก - กินชาซา, คองโก - บราซซาวิล | [ลิงกาลา (Lingála)](../ln/README.md) | `ln` | ~40 ล้าน | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 4 | คาซัคสถาน | [คาซัค (Қазақша)](../kk/README.md) | `kk` | ~16 ล้าน | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 5 | คีร์กีซสถาน | [คีร์กีซ (Кыргызча)](../ky/README.md) | `ky` | ~5 ล้าน | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 6 | จอร์เจีย | [จอร์เจีย (ქართული)](../ka/README.md) | `ka` | ~4 ล้าน | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 7 | จีน, คาซัคสถาน | [อุยกูร์ (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 ล้าน | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 8 | จีน, ไต้หวัน, สิงคโปร์ | [จีน (中文)](../zh/README.md) | `zh` | ~1 140 ล้าน | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 9 | ซิมบับเว, โมซัมบิก | [โชนา (chiShona)](../sn/README.md) | `sn` | ~14 ล้าน | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 10 | ซีเรีย, อิรัก, เลบานอน | [ซีเรีย (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | พิธีกรรม | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 11 | ญี่ปุ่น | [ญี่ปุ่น (日本語)](../jap/README.md) | `jap` | ~125 ล้าน | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 12 | ตุรกี, อิรัก, อิหร่าน, ซีเรีย | [เคิร์ด (Kurdî)](../ku/README.md) | `ku` | ~30 ล้าน | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 13 | ตุรกี, ไซปรัส | [ตุรกี (Türkçe)](../tr/README.md) | `tr` | ~88 ล้าน | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 14 | ทาจิกิสถาน | [ทาจิก (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 ล้าน | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 15 | นครวาติกัน | [ละติน (Latina)](../la/README.md) | `la` | พิธีกรรม | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 16 | นอร์เวย์ | [นอร์เวย์ (Norsk)](../no/README.md) | `no` | ~5.5 ล้าน | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 17 | นานาชาติ | [เอสเปรันโต (Esperanto)](../eo/README.md) | `eo` | ~2 ล้าน | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 18 | นิวซีแลนด์ | [เมารี (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 ล้าน | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 19 | บราซิล, โปรตุเกส, แองโกลา, โมซัมบิก | [โปรตุเกส (Português)](../pt/README.md) | `pt` | ~265 ล้าน | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 20 | บอสเนียและเฮอร์เซโกวีนา | [บอสเนีย (Bosanski)](../bs/README.md) | `bs` | ~2.5 ล้าน | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 21 | บังกลาเทศ, อินเดีย | [บังกลา (বাংলা)](../bn/README.md) | `bn` | ~270 ล้าน | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 22 | บัลแกเรีย | [บัลแกเรีย (Български)](../bg/README.md) | `bg` | ~8 ล้าน | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 23 | ปากีสถาน, อินเดีย | [อูรดู (اردو)](../ur/README.md) | `ur` | ~230 ล้าน | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 24 | ปากีสถาน, อินเดีย | [สินธิ (سنڌي)](../sd/README.md) | `sd` | ~35 ล้าน | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 25 | ปากีสถาน, อินเดีย | [ปัญจาบ (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 ล้าน | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 26 | ปารากวัย, อาร์เจนตินา | [กัวรานี (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 ล้าน | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 27 | ฝรั่งเศส, เบลเยียม, สวิตเซอร์แลนด์, แคนาดา | [ฝรั่งเศส (Français)](../fr/README.md) | `fr` | ~310 ล้าน | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 28 | ฟินแลนด์ | [ฟินแลนด์ (Suomi)](../fi/README.md) | `fi` | ~5.5 ล้าน | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 29 | ฟิลิปปินส์ | [เซบู (Cebuano)](../ceb/README.md) | `ceb` | ~25 ล้าน | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 30 | ฟิลิปปินส์ | [ฟิลิปปินส์ (Tagalog)](../tl/README.md) | `tl` | ~83 ล้าน | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 31 | มองโกเลีย, จีน | [มองโกเลีย (Монгол)](../mn/README.md) | `mn` | ~6 ล้าน | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 32 | มอลตา | [มอลตา (Malti)](../mt/README.md) | `mt` | ~0.5 ล้าน | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 33 | มาซิโดเนียเหนือ | [มาซิโดเนีย (Македонски)](../mk/README.md) | `mk` | ~2 ล้าน | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 34 | มาดากัสการ์ | [มาลากาซี (Malagasy)](../mg/README.md) | `mg` | ~25 ล้าน | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 35 | มาเลเซีย, บรูไน, สิงคโปร์ | [มาเลย์ (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 ล้าน | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 36 | ยูเครน | [ยูเครน (Українська)](../uk/README.md) | `uk` | ~35 ล้าน | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 37 | รวันดา, ยูกันดา, คองโก - กินชาซา | [รวันดา (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 ล้าน | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 38 | รัสเซีย | [บัชคีร์ (Башҡортса)](../ba/README.md) | `ba` | ~1.2 ล้าน | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 39 | รัสเซีย | [เชเชน (Нохчийн)](../ce/README.md) | `ce` | ~1.5 ล้าน | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 40 | รัสเซีย, เบลารุส, คาซัคสถาน | [รัสเซีย (Русский)](../ru/README.md) | `ru` | ~255 ล้าน | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 41 | รัสเซีย, เบลารุส, ยูเครน, เซอร์เบีย | [เชอร์ชสลาวิก (Словѣ́ньскъ)](../cu/README.md) | `cu` | พิธีกรรม | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 42 | รัสเซีย | [ตาตาร์ (Татарча)](../tt/README.md) | `tt` | ~5 ล้าน | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 43 | รัสเซีย | [ชูวัช (Чӑвашла)](../cv/README.md) | `cv` | ~1 ล้าน | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 44 | ลัตเวีย | [ลัตเวีย (Latviešu)](../lv/README.md) | `lv` | ~1.8 ล้าน | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 45 | ลาว | [ลาว (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 ล้าน | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 46 | ลิทัวเนีย | [ลิทัวเนีย (Lietuvių)](../lt/README.md) | `lt` | ~3 ล้าน | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 47 | ศรีลังกา | [สิงหล (සිංහල)](../si/README.md) | `si` | ~17 ล้าน | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 48 | สวีเดน, ฟินแลนด์ | [สวีเดน (Svenska)](../sv/README.md) | `sv` | ~10.5 ล้าน | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 49 | สหรัฐอเมริกา, สหราชอาณาจักร, แคนาดา, ออสเตรเลีย | [อังกฤษ (English)](../en/README.md) | `en` | ~1 500 ล้าน | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 50 | สหราชอาณาจักร | [เวลส์ (Cymraeg)](../cy/README.md) | `cy` | ~0.9 ล้าน | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 51 | สหราชอาณาจักร | [เกลิกสกอต (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 ล้าน | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 52 | สเปน, อันดอร์รา | [คาตาลัน (Català)](../ca/README.md) | `ca` | ~10 ล้าน | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 53 | สเปน, เม็กซิโก, อาร์เจนตินา, โคลอมเบีย | [สเปน (Español)](../es/README.md) | `es` | ~560 ล้าน | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 54 | สเปน, ฝรั่งเศส | [บาสก์ (Euskara)](../eu/README.md) | `eu` | ~0.8 ล้าน | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 55 | สเปน | [กาลิเซีย (Galego)](../gl/README.md) | `gl` | ~2.4 ล้าน | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 56 | สโลวะเกีย | [สโลวัก (Slovenčina)](../sk/README.md) | `sk` | ~5.4 ล้าน | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 57 | สโลวีเนีย | [สโลวีเนีย (Slovenščina)](../sl/README.md) | `sl` | ~2.5 ล้าน | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 58 | อัฟกานิสถาน, ปากีสถาน | [พัชโต (پښتو)](../ps/README.md) | `ps` | ~55 ล้าน | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 59 | อาร์เมเนีย | [อาร์เมเนีย (Հայերեն)](../hy/README.md) | `hy` | ~6 ล้าน | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 60 | อาเซอร์ไบจาน | [อาเซอร์ไบจาน (Azərbaycan)](../az/README.md) | `az` | ~35 ล้าน | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 61 | อิตาลี, สวิตเซอร์แลนด์ | [อิตาลี (Italiano)](../it/README.md) | `it` | ~68 ล้าน | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 62 | อินโดนีเซีย | [อินโดนีเซีย (Bahasa Indonesia)](../id/README.md) | `id` | ~200 ล้าน | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 63 | อินโดนีเซีย | [ชวา (Basa Jawa)](../jv/README.md) | `jv` | ~80 ล้าน | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 64 | อินโดนีเซีย | [ซุนดา (Basa Sunda)](../su/README.md) | `su` | ~42 ล้าน | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 65 | อิสราเอล | [ฮิบรู (עברית)](../heb/README.md) | `heb` | ~9.5 ล้าน | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 66 | อิหร่าน, อัฟกานิสถาน | [เปอร์เซีย (فارسی)](../fa/README.md) | `fa` | ~110 ล้าน | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 67 | อียิปต์, ซาอุดีอาระเบีย, อิรัก, โมร็อกโก | [อาหรับ (العربية)](../ara/README.md) | `ara` | ~380 ล้าน | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 68 | อุซเบกิสถาน, อัฟกานิสถาน | [อุซเบก (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 ล้าน | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 69 | ฮังการี | [ฮังการี (Magyar)](../hu/README.md) | `hu` | ~13 ล้าน | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 70 | เกาหลีใต้, เกาหลีเหนือ | [เกาหลี (한국어)](../ko/README.md) | `ko` | ~82 ล้าน | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 71 | เช็ก | [เช็ก (Čeština)](../cs/README.md) | `cs` | ~10.7 ล้าน | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 72 | เซอร์เบีย, มอนเตเนโกร, บอสเนียและเฮอร์เซโกวีนา | [เซอร์เบีย (Српски)](../sr/README.md) | `sr` | ~9 ล้าน | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 73 | เดนมาร์ก, กรีนแลนด์ | [เดนมาร์ก (Dansk)](../da/README.md) | `da` | ~6 ล้าน | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 74 | เติร์กเมนิสถาน | [เติร์กเมน (Türkmençe)](../tk/README.md) | `tk` | ~7 ล้าน | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 75 | เนปาล, อินเดีย, ภูฏาน | [เนปาล (नेपाली)](../ne/README.md) | `ne` | ~25 ล้าน | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 76 | เนเธอร์แลนด์, เบลเยียม, ซูรินาเม | [ดัตช์ (Nederlands)](../du/README.md) | `du` | ~25 ล้าน | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 77 | เบลารุส | [เบลารุส (Беларуская)](../be/README.md) | `be` | ~6 ล้าน | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 78 | เปรู, โบลิเวีย, เอกวาดอร์ | [เคชวา (Runasimi)](../qu/README.md) | `qu` | ~8 ล้าน | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 79 | เมียนมา (พม่า) | [พม่า (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 ล้าน | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 80 | เยอรมนี, ออสเตรีย, สวิตเซอร์แลนด์ | [เยอรมัน (Deutsch)](../de/README.md) | `de` | ~130 ล้าน | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 81 | เวียดนาม | [เวียดนาม (Tiếng Việt)](../vi/README.md) | `vi` | ~86 ล้าน | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 82 | เอธิโอเปีย, เคนยา | [โอโรโม (Afaan Oromoo)](../om/README.md) | `om` | ~40 ล้าน | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 83 | เอธิโอเปีย | [อัมฮารา (አማርኛ)](../am/README.md) | `am` | ~57 ล้าน | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 84 | เอริเทรีย, เอธิโอเปีย | [ติกริญญา (ትግርኛ)](../ti/README.md) | `ti` | ~9 ล้าน | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 85 | เอสโตเนีย | [เอสโตเนีย (Eesti)](../et/README.md) | `et` | ~1.1 ล้าน | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 86 | เฮติ | [เฮติครีโอล (Kreyòl)](../ht/README.md) | `ht` | ~12 ล้าน | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 87 | แทนซาเนีย, เคนยา, ยูกันดา, คองโก - กินชาซา | [สวาฮีลี (Kiswahili)](../sw/README.md) | `sw` | ~100 ล้าน | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 88 | แอฟริกาใต้, นามิเบีย | [แอฟริกานส์ (Afrikaans)](../af/README.md) | `af` | ~17 ล้าน | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 89 | แอฟริกาใต้ | [คะห์โอซา (isiXhosa)](../xh/README.md) | `xh` | ~20 ล้าน | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 90 | แอฟริกาใต้ | [ซูลู (isiZulu)](../zu/README.md) | `zu` | ~28 ล้าน | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 91 | แอลเบเนีย, โคโซโว | [แอลเบเนีย (Shqip)](../sq/README.md) | `sq` | ~7.5 ล้าน | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 92 | โครเอเชีย, บอสเนียและเฮอร์เซโกวีนา | [โครเอเชีย (Hrvatski)](../hr/README.md) | `hr` | ~5.5 ล้าน | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 93 | โซมาเลีย, เอธิโอเปีย, จิบูตี | [โซมาลี (Soomaali)](../so/README.md) | `so` | ~22 ล้าน | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 94 | โปแลนด์ | [โปแลนด์ (Polski)](../pl/README.md) | `pl` | ~40 ล้าน | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 95 | โรมาเนีย, มอลโดวา | [โรมาเนีย (Română)](../ro/README.md) | `ro` | ~24 ล้าน | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 96 | ไทย | **▶ ไทย** | `th` | ~61 ล้าน | 1189 / 31 375 | [`thbible.xml`](./thbible.xml) | Thai KJV |
| 97 | ไนจีเรีย, ไนเจอร์, กานา | [เฮาซา (Hausa)](../ha/README.md) | `ha` | ~75 ล้าน | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 98 | ไนจีเรีย | [อิกโบ (Igbo)](../ig/README.md) | `ig` | ~30 ล้าน | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 99 | ไนจีเรีย, เบนิน, โตโก | [โยรูบา (Yorùbá)](../yo/README.md) | `yo` | ~45 ล้าน | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 100 | ไอซ์แลนด์ | [ไอซ์แลนด์ (Íslenska)](../is/README.md) | `is` | ~0.38 ล้าน | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 101 | ไอร์แลนด์ | [ไอริช (Gaeilge)](../ga/README.md) | `ga` | ~1.8 ล้าน | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 102 | อินเดีย | [มราฐี (मराठी)](../mr/README.md) | `mr` | ~95 ล้าน | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | อินเดีย | [ฮินดี (हिन्दी)](../hin/README.md) | `hin` | ~610 ล้าน | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | อินเดีย | [อัสสัม (অসমীয়া)](../as/README.md) | `as` | ~15 ล้าน | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | อินเดีย | [คุชราต (ગુજરાતી)](../gu/README.md) | `gu` | ~60 ล้าน | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | อินเดีย | [โอดิยา (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 ล้าน | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | อินเดีย, ศรีลังกา, สิงคโปร์ | [ทมิฬ (தமிழ்)](../tam/README.md) | `tam` | ~85 ล้าน | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | อินเดีย | [เตลูกู (తెలుగు)](../te/README.md) | `te` | ~95 ล้าน | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | อินเดีย | [กันนาดา (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 ล้าน | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | อินเดีย | [มาลายาลัม (മലയാളം)](../ml/README.md) | `ml` | ~38 ล้าน | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
