# ພຣະຄຳພີ — ພາສາລາວ (`lo`)

- **ລະຫັດພາສາ**: `lo`
- **ໄຟລ໌ XML**: [`lobible.xml`](./lobible.xml) (13.85 MB)
- **ປະເທດ**: ລາວ
- **ຜູ້ເວົ້າ**: ~7 ລ້ານ
- **ການແປ**: Lao Revised Version (2012)
- **ເນື້ອໃນ**: **66 ພຣະທຳ**, **1189 ບົດ**, **30 468 ຂໍ້**

## ຮູບແບບ XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="lo">ພຣະຄຳພີ — Lao Revised Version (2012)</version>
	</descripion>
	<chapterviews>
		<chapter name="ບົດ"/>
		<psalom name="ເພງ^ສັນລະເສີນ"/>
	</chapterviews>
	<booknames>
		<book name="ປະຖົມມະການ" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">ເມື່ອ​ພຣະເຈົ້າ​ຕັ້ງຕົ້ນ​ນິຣະມິດ​ສ້າງ​ຈັກກະວານ</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("lobible.xml")  # ໂຫຼດໄຟລ໌ XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # ສະແດງພຣະທຳ 1, ບົດ 1, ຂໍ້ 1
```

## ແຜນທີ່ຄອບຄຸມທົ່ວໂລກ (110 ພາສາ)

![ແຜນທີ່ຄອບຄຸມທົ່ວໂລກ (110 ພາສາ)](../world_coverage_110.svg)

## ທັງໝົດ 110 ພາສາຂອງໂຄງການ (ຕາມປະເທດ)

| # | ປະເທດ | ພາສາ | ລະຫັດພາສາ | ຜູ້ເວົ້າ | ບົດ / ຂໍ້ | XML | ການແປ |
|---:|---|---|---|---:|---:|---|---|
| 1 | ກຣີຊ, ໄຊປຣັສ | [ກຣີກ (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 ລ້ານ | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 2 | ກຳປູເຈຍ | [ຂະເໝນ (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 ລ້ານ | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 3 | ຄອງໂກ - ຄິນຊາຊາ, ຄອງໂກ - ບຣາຊາວິວ | [ລິງກາລາ (Lingála)](../ln/README.md) | `ln` | ~40 ລ້ານ | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 4 | ຄາຊັກສະຖານ | [ຄາຊັກ (Қазақша)](../kk/README.md) | `kk` | ~16 ລ້ານ | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 5 | ຄຽກກິດສະຖານ | [ເກຍກີສ (Кыргызча)](../ky/README.md) | `ky` | ~5 ລ້ານ | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 6 | ຈີນ, ຄາຊັກສະຖານ | [ອຸຍເຄີ (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 ລ້ານ | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 7 | ຈີນ, ໄຕ້ຫວັນ, ສິງກະໂປ | [ຈີນ (中文)](../zh/README.md) | `zh` | ~1 140 ລ້ານ | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 8 | ຈໍເຈຍ | [ຈໍຈຽນ (ქართული)](../ka/README.md) | `ka` | ~4 ລ້ານ | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 9 | ຊິມບັບເວ, ໂມແຊມບິກ | [ໂຊນາ (chiShona)](../sn/README.md) | `sn` | ~14 ລ້ານ | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 10 | ຊີເຣຍ, ອີຣັກ, ເລບານອນ | [ຊີເລຍ (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | ສາສະໜາ | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 11 | ຍີ່ປຸ່ນ | [ຍີ່ປຸ່ນ (日本語)](../jap/README.md) | `jap` | ~125 ລ້ານ | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 12 | ທາຈິກິດສະຖານ | [ທາຈິກ (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 ລ້ານ | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 13 | ທານຊາເນຍ, ເຄນຢາ, ອູການດາ, ຄອງໂກ - ຄິນຊາຊາ | [ຊວາຮີລິ (Kiswahili)](../sw/README.md) | `sw` | ~100 ລ້ານ | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 14 | ນະຄອນ ວາຕິກັນ | [ລາຕິນ (Latina)](../la/README.md) | `la` | ສາສະໜາ | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 15 | ນິວຊີແລນ | [ມາວຣິ (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 ລ້ານ | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 16 | ນໍເວ | [ນໍເວຍ (Norsk)](../no/README.md) | `no` | ~5.5 ລ້ານ | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 17 | ບຣາຊິວ, ພອລທູໂກ, ແອງໂກລາ, ໂມແຊມບິກ | [ປອກຕຸຍກິສ (Português)](../pt/README.md) | `pt` | ~265 ລ້ານ | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 18 | ບອດສະເນຍ ແລະ ແຮສໂກວີນາ | [ບອສນຽນ (Bosanski)](../bs/README.md) | `bs` | ~2.5 ລ້ານ | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 19 | ບັງກະລາເທດ, ອິນເດຍ | [ເບັງກາລີ (বাংলা)](../bn/README.md) | `bn` | ~270 ລ້ານ | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 20 | ບັງກາເຣຍ | [ບັງກາຣຽນ (Български)](../bg/README.md) | `bg` | ~8 ລ້ານ | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 21 | ປາກິດສະຖານ, ອິນເດຍ | [ອູຣດູ (اردو)](../ur/README.md) | `ur` | ~230 ລ້ານ | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 22 | ປາກິດສະຖານ, ອິນເດຍ | [ສິນທິ (سنڌي)](../sd/README.md) | `sd` | ~35 ລ້ານ | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 23 | ປາກິດສະຖານ, ອິນເດຍ | [ປັນຈາບີ (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 ລ້ານ | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 24 | ຝຣັ່ງ, ເບວຢຽມ, ສະວິດເຊີແລນ, ແຄນາດາ | [ຝຣັ່ງ (Français)](../fr/README.md) | `fr` | ~310 ລ້ານ | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 25 | ພາຣາກວຍ, ອາເຈນທິນາ | [ກົວຣານີ (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 ລ້ານ | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 26 | ຟິນແລນ | [ຟິນນິຊ (Suomi)](../fi/README.md) | `fi` | ~5.5 ລ້ານ | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 27 | ຟິລິບປິນ | [ຊີບູໂນ (Cebuano)](../ceb/README.md) | `ceb` | ~25 ລ້ານ | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 28 | ຟິລິບປິນ | [ຟີລິປີໂນ (Tagalog)](../tl/README.md) | `tl` | ~83 ລ້ານ | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 29 | ມອງໂກເລຍ, ຈີນ | [ມອງໂກເລຍ (Монгол)](../mn/README.md) | `mn` | ~6 ລ້ານ | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 30 | ມອນທາ | [ມອລທີສ (Malti)](../mt/README.md) | `mt` | ~0.5 ລ້ານ | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 31 | ມາດາກາສະກາ | [ມາລາກາສຊີ (Malagasy)](../mg/README.md) | `mg` | ~25 ລ້ານ | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 32 | ມາເລເຊຍ, ບຣູໄນ, ສິງກະໂປ | [ມາເລ (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 ລ້ານ | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 33 | ມຽນມາ (ເບີມາ) | [ມຽນມາ (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 ລ້ານ | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 34 | ຢູເຄຣນ | [ຢູເຄຣນຽນ (Українська)](../uk/README.md) | `uk` | ~35 ລ້ານ | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 35 | ຣວັນດາ, ອູການດາ, ຄອງໂກ - ຄິນຊາຊາ | [ຄິນຢາວານດາ (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 ລ້ານ | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 36 | ຣັດເຊຍ | [ບາຣກີ (Башҡортса)](../ba/README.md) | `ba` | ~1.2 ລ້ານ | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 37 | ຣັດເຊຍ | [ຊີເຄນ (Нохчийн)](../ce/README.md) | `ce` | ~1.5 ລ້ານ | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 38 | ຣັດເຊຍ, ເບລາຣຸສ, ຄາຊັກສະຖານ | [ລັດເຊຍ (Русский)](../ru/README.md) | `ru` | ~255 ລ້ານ | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 39 | ຣັດເຊຍ, ເບລາຣຸສ, ຢູເຄຣນ, ເຊີເບຍ | [ໂບດສລາວິກ (Словѣ́ньскъ)](../cu/README.md) | `cu` | ສາສະໜາ | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 40 | ຣັດເຊຍ | [ທາທາ (Татарча)](../tt/README.md) | `tt` | ~5 ລ້ານ | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 41 | ຣັດເຊຍ | [ຊູວາຊ (Чӑвашла)](../cv/README.md) | `cv` | ~1 ລ້ານ | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 42 | ລັດເວຍ | [ລັດວຽນ (Latviešu)](../lv/README.md) | `lv` | ~1.8 ລ້ານ | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 43 | ລາວ | **▶ ລາວ (ພາສາລາວ)** | `lo` | ~7 ລ້ານ | 1189 / 30 468 | [`lobible.xml`](./lobible.xml) | Lao Revised Version (2012) |
| 44 | ລິທົວເນຍ | [ລິທົວນຽນ (Lietuvių)](../lt/README.md) | `lt` | ~3 ລ້ານ | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 45 | ສະວີເດັນ, ຟິນແລນ | [ສະວີດິຊ (Svenska)](../sv/README.md) | `sv` | ~10.5 ລ້ານ | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 46 | ສະຫະລັດ, ສະຫະລາດຊະອະນາຈັກ, ແຄນາດາ, ອອສເຕຣເລຍ | [ອັງກິດ (English)](../en/README.md) | `en` | ~1 500 ລ້ານ | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 47 | ສະຫະລາດຊະອະນາຈັກ | [ເວວ (Cymraeg)](../cy/README.md) | `cy` | ~0.9 ລ້ານ | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 48 | ສະຫະລາດຊະອະນາຈັກ | [ສະກັອດເກລິກ (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 ລ້ານ | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 49 | ສະເປນ, ອັນດໍຣາ | [ຄາຕາລານ (Català)](../ca/README.md) | `ca` | ~10 ລ້ານ | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 50 | ສະເປນ, ເມັກຊິໂກ, ອາເຈນທິນາ, ໂຄລົມເບຍ | [ສະແປນນິຊ (Español)](../es/README.md) | `es` | ~560 ລ້ານ | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 51 | ສະເປນ, ຝຣັ່ງ | [ບັສກີ (Euskara)](../eu/README.md) | `eu` | ~0.8 ລ້ານ | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 52 | ສະເປນ | [ກາລິຊຽນ (Galego)](../gl/README.md) | `gl` | ~2.4 ລ້ານ | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 53 | ສະໂລວາເກຍ | [ສະໂລແວັກ (Slovenčina)](../sk/README.md) | `sk` | ~5.4 ລ້ານ | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 54 | ສະໂລເວເນຍ | [ສະໂລເວນຽນ (Slovenščina)](../sl/README.md) | `sl` | ~2.5 ລ້ານ | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 55 | ສາກົນ | [ເອສປາຍ (Esperanto)](../eo/README.md) | `eo` | ~2 ລ້ານ | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 56 | ສີລັງກາ | [ສິນຫາລາ (සිංහල)](../si/README.md) | `si` | ~17 ລ້ານ | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 57 | ຫວຽດນາມ | [ຫວຽດນາມ (Tiếng Việt)](../vi/README.md) | `vi` | ~86 ລ້ານ | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 58 | ອາຟການິດສະຖານ, ປາກິດສະຖານ | [ປາສໂຕ (پښتو)](../ps/README.md) | `ps` | ~55 ລ້ານ | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 59 | ອາຟຣິກາໃຕ້, ນາມີເບຍ | [ອາຟຣິການ (Afrikaans)](../af/README.md) | `af` | ~17 ລ້ານ | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 60 | ອາຟຣິກາໃຕ້ | [ໂຮຊາ (isiXhosa)](../xh/README.md) | `xh` | ~20 ລ້ານ | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 61 | ອາຟຣິກາໃຕ້ | [ຊູລູ (isiZulu)](../zu/README.md) | `zu` | ~28 ລ້ານ | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 62 | ອາເຊີໄບຈານ | [ອາເຊີໄບຈານິ (Azərbaycan)](../az/README.md) | `az` | ~35 ລ້ານ | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 63 | ອາເມເນຍ | [ອາເມນຽນ (Հայերեն)](../hy/README.md) | `hy` | ~6 ລ້ານ | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 64 | ອິຕາລີ, ສະວິດເຊີແລນ | [ອິຕາລຽນ (Italiano)](../it/README.md) | `it` | ~68 ລ້ານ | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 65 | ອິນໂດເນເຊຍ | [ອິນໂດເນຊຽນ (Bahasa Indonesia)](../id/README.md) | `id` | ~200 ລ້ານ | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 66 | ອິນໂດເນເຊຍ | [ຈາແວນີສ (Basa Jawa)](../jv/README.md) | `jv` | ~80 ລ້ານ | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 67 | ອິນໂດເນເຊຍ | [ຊຸນແດນນີສ (Basa Sunda)](../su/README.md) | `su` | ~42 ລ້ານ | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 68 | ອິສຣາເອວ | [ຮີບຣິວ (עברית)](../heb/README.md) | `heb` | ~9.5 ລ້ານ | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 69 | ອີທິໂອເປຍ, ເຄນຢາ | [ໂອໂຣໂມ (Afaan Oromoo)](../om/README.md) | `om` | ~40 ລ້ານ | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 70 | ອີທິໂອເປຍ | [ອຳຮາຣິກ (አማርኛ)](../am/README.md) | `am` | ~57 ລ້ານ | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 71 | ອີຢິບ, ຊາອຸດິ ອາຣາເບຍ, ອີຣັກ, ໂມຣັອກໂຄ | [ອາຣັບ (العربية)](../ara/README.md) | `ara` | ~380 ລ້ານ | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 72 | ອີຣານ, ອາຟການິດສະຖານ | [ເປີຊຽນ (فارسی)](../fa/README.md) | `fa` | ~110 ລ້ານ | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 73 | ອຸສເບກິສະຖານ, ອາຟການິດສະຖານ | [ອຸສເບກ (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 ລ້ານ | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 74 | ຮັງກາຣີ | [ຮັງກາຣຽນ (Magyar)](../hu/README.md) | `hu` | ~13 ລ້ານ | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 75 | ເກົາຫລີໃຕ້, ເກົາຫລີເໜືອ | [ເກົາຫລີ (한국어)](../ko/README.md) | `ko` | ~82 ລ້ານ | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 76 | ເຊັກເຊຍ | [ເຊກ (Čeština)](../cs/README.md) | `cs` | ~10.7 ລ້ານ | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 77 | ເຊີເບຍ, ມອນເຕເນໂກຣ, ບອດສະເນຍ ແລະ ແຮສໂກວີນາ | [ເຊີບຽນ (Српски)](../sr/README.md) | `sr` | ~9 ລ້ານ | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 78 | ເດນມາກ, ກຣີນແລນ | [ແດນິຊ (Dansk)](../da/README.md) | `da` | ~6 ລ້ານ | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 79 | ເທີກເມນິສະຖານ | [ເທີກເມັນ (Türkmençe)](../tk/README.md) | `tk` | ~7 ລ້ານ | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 80 | ເທີຄີ, ອີຣັກ, ອີຣານ, ຊີເຣຍ | [ເຄີດິສ (Kurdî)](../ku/README.md) | `ku` | ~30 ລ້ານ | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 81 | ເທີຄີ, ໄຊປຣັສ | [ເທີຄິຊ (Türkçe)](../tr/README.md) | `tr` | ~88 ລ້ານ | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 82 | ເນປານ, ອິນເດຍ, ພູຖານ | [ເນປາລີ (नेपाली)](../ne/README.md) | `ne` | ~25 ລ້ານ | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 83 | ເນເທີແລນ, ເບວຢຽມ, ຊູຣິນາມ | [ດັຊ (Nederlands)](../du/README.md) | `du` | ~25 ລ້ານ | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 84 | ເບລາຣຸສ | [ເບລາຣັສຊຽນ (Беларуская)](../be/README.md) | `be` | ~6 ລ້ານ | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 85 | ເປຣູ, ໂບລິເວຍ, ເອກວາດໍ | [ຄີຊົວ (Runasimi)](../qu/README.md) | `qu` | ~8 ລ້ານ | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 86 | ເຢຍລະມັນ, ອອສເທຣຍ, ສະວິດເຊີແລນ | [ເຢຍລະມັນ (Deutsch)](../de/README.md) | `de` | ~130 ລ້ານ | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 87 | ເອຣິເທຣຍ, ອີທິໂອເປຍ | [ຕິກຣິນຢາ (ትግርኛ)](../ti/README.md) | `ti` | ~9 ລ້ານ | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 88 | ເອສໂຕເນຍ | [ເອສໂຕນຽນ (Eesti)](../et/README.md) | `et` | ~1.1 ລ້ານ | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 89 | ແມຊິໂດເນຍເໜືອ | [ແມຊິໂດນຽນ (Македонски)](../mk/README.md) | `mk` | ~2 ລ້ານ | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 90 | ແອວເບເນຍ, ໂຄໂຊໂວ | [ອານບານຽນ (Shqip)](../sq/README.md) | `sq` | ~7.5 ລ້ານ | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 91 | ໂຄຣເອເທຍ, ບອດສະເນຍ ແລະ ແຮສໂກວີນາ | [ໂຄຣເອທຽນ (Hrvatski)](../hr/README.md) | `hr` | ~5.5 ລ້ານ | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 92 | ໂຊມາເລຍ, ອີທິໂອເປຍ, ຈິບູຕິ | [ໂຊມາລີ (Soomaali)](../so/README.md) | `so` | ~22 ລ້ານ | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 93 | ໂປແລນ | [ໂປລິຊ (Polski)](../pl/README.md) | `pl` | ~40 ລ້ານ | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 94 | ໂຣແມເນຍ, ໂມນໂດວາ | [ໂຣແມນຽນ (Română)](../ro/README.md) | `ro` | ~24 ລ້ານ | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 95 | ໄທ | [ໄທ (ไทย)](../th/README.md) | `th` | ~61 ລ້ານ | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 96 | ໄນຈີເຣຍ, ນິເຈີ, ການາ | [ເຮົາຊາ (Hausa)](../ha/README.md) | `ha` | ~75 ລ້ານ | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 97 | ໄນຈີເຣຍ | [ອິກໂບ (Igbo)](../ig/README.md) | `ig` | ~30 ລ້ານ | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 98 | ໄນຈີເຣຍ, ເບນິນ, ໂຕໂກ | [ໂຢຣູບາ (Yorùbá)](../yo/README.md) | `yo` | ~45 ລ້ານ | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 99 | ໄອສແລນ | [ໄອສແລນດິກ (Íslenska)](../is/README.md) | `is` | ~0.38 ລ້ານ | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 100 | ໄອແລນ | [ໄອຣິສ (Gaeilge)](../ga/README.md) | `ga` | ~1.8 ລ້ານ | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 101 | ໄຮຕິ | [ໄຮຕຽນ (Kreyòl)](../ht/README.md) | `ht` | ~12 ລ້ານ | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 102 | ອິນເດຍ | [ມາຣາທີ (मराठी)](../mr/README.md) | `mr` | ~95 ລ້ານ | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | ອິນເດຍ | [ຮິນດິ (हिन्दी)](../hin/README.md) | `hin` | ~610 ລ້ານ | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | ອິນເດຍ | [ອັສຊາມີສ (অসমীয়া)](../as/README.md) | `as` | ~15 ລ້ານ | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | ອິນເດຍ | [ກູຈາຣາຕິ (ગુજરાતી)](../gu/README.md) | `gu` | ~60 ລ້ານ | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | ອິນເດຍ | [ໂອຣິຢາ (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 ລ້ານ | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | ອິນເດຍ, ສີລັງກາ, ສິງກະໂປ | [ທາມິລ (தமிழ்)](../tam/README.md) | `tam` | ~85 ລ້ານ | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | ອິນເດຍ | [ເຕລູກູ (తెలుగు)](../te/README.md) | `te` | ~95 ລ້ານ | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | ອິນເດຍ | [ຄັນນາດາ (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 ລ້ານ | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | ອິນເດຍ | [ມາເລອາລຳ (മലയാളം)](../ml/README.md) | `ml` | ~38 ລ້ານ | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
