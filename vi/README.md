# Kinh Thánh — Tiếng Việt (`vi`)

- **Mã ngôn ngữ**: `vi`
- **Tệp XML**: [`vibible.xml`](./vibible.xml) (5.88 MB)
- **Quốc gia**: Việt Nam
- **Người nói**: ~86 triệu
- **Bản dịch**: Bản Truyền Thống (1934)
- **Nội dung**: **66 sách**, **1189 chương**, **31 375 câu**

## Định dạng XML (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="vi">Kinh Thánh — Bản Truyền Thống (1934)</version>
	</descripion>
	<chapterviews>
		<chapter name="Chương"/>
		<psalom name="Thi-thiên"/>
	</chapterviews>
	<booknames>
		<book name="Sáng-thế Ký" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Ban đầu Ðức Chúa Trời dựng nên trời đất.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("vibible.xml")  # Tải tệp XML
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Hiển thị sách 1, chương 1, câu 1
```

## Bản đồ phủ sóng thế giới (110 ngôn ngữ)

![Bản đồ phủ sóng thế giới (110 ngôn ngữ)](../world_coverage_110.svg)

## Tất cả 110 ngôn ngữ của dự án (theo quốc gia)

| # | Quốc gia | Ngôn ngữ | Mã ngôn ngữ | Người nói | Chương / Câu | XML | Bản dịch |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afghanistan, Pakistan | [Tiếng Pashto (پښتو)](../ps/README.md) | `ps` | ~55 triệu | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Ai Cập, Ả Rập Xê-út, Iraq, Ma-rốc | [Tiếng Ả Rập (العربية)](../ara/README.md) | `ara` | ~380 triệu | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 3 | Albania, Kosovo | [Tiếng Albania (Shqip)](../sq/README.md) | `sq` | ~7.5 triệu | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 4 | Armenia | [Tiếng Armenia (Հայերեն)](../hy/README.md) | `hy` | ~6 triệu | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 5 | Azerbaijan | [Tiếng Azerbaijan (Azərbaycan)](../az/README.md) | `az` | ~35 triệu | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 6 | Ba Lan | [Tiếng Ba Lan (Polski)](../pl/README.md) | `pl` | ~40 triệu | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 7 | Bangladesh, Ấn Độ | [Tiếng Bangla (বাংলা)](../bn/README.md) | `bn` | ~270 triệu | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 8 | Belarus | [Tiếng Belarus (Беларуская)](../be/README.md) | `be` | ~6 triệu | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 9 | Bosnia và Herzegovina | [Tiếng Bosnia (Bosanski)](../bs/README.md) | `bs` | ~2.5 triệu | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 10 | Brazil, Bồ Đào Nha, Angola, Mozambique | [Tiếng Bồ Đào Nha (Português)](../pt/README.md) | `pt` | ~265 triệu | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 11 | Bulgaria | [Tiếng Bulgaria (Български)](../bg/README.md) | `bg` | ~8 triệu | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 12 | Bắc Macedonia | [Tiếng Macedonia (Македонски)](../mk/README.md) | `mk` | ~2 triệu | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 13 | Campuchia | [Tiếng Khmer (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 triệu | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 14 | Congo - Kinshasa, Congo - Brazzaville | [Tiếng Lingala (Lingála)](../ln/README.md) | `ln` | ~40 triệu | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 15 | Croatia, Bosnia và Herzegovina | [Tiếng Croatia (Hrvatski)](../hr/README.md) | `hr` | ~5.5 triệu | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 16 | Eritrea, Ethiopia | [Tiếng Tigrinya (ትግርኛ)](../ti/README.md) | `ti` | ~9 triệu | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 17 | Estonia | [Tiếng Estonia (Eesti)](../et/README.md) | `et` | ~1.1 triệu | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 18 | Ethiopia, Kenya | [Tiếng Oromo (Afaan Oromoo)](../om/README.md) | `om` | ~40 triệu | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 19 | Ethiopia | [Tiếng Amharic (አማርኛ)](../am/README.md) | `am` | ~57 triệu | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 20 | Georgia | [Tiếng Georgia (ქართული)](../ka/README.md) | `ka` | ~4 triệu | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 21 | Haiti | [Tiếng Haiti (Kreyòl)](../ht/README.md) | `ht` | ~12 triệu | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 22 | Hoa Kỳ, Vương quốc Anh, Canada, Australia | [Tiếng Anh (English)](../en/README.md) | `en` | ~1 500 triệu | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 23 | Hungary | [Tiếng Hungary (Magyar)](../hu/README.md) | `hu` | ~13 triệu | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 24 | Hy Lạp, Síp | [Tiếng Hy Lạp (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 triệu | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 25 | Hà Lan, Bỉ, Suriname | [Tiếng Hà Lan (Nederlands)](../du/README.md) | `du` | ~25 triệu | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 26 | Hàn Quốc, Triều Tiên | [Tiếng Hàn (한국어)](../ko/README.md) | `ko` | ~82 triệu | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 27 | Iceland | [Tiếng Iceland (Íslenska)](../is/README.md) | `is` | ~0.38 triệu | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 28 | Indonesia | [Tiếng Indonesia (Bahasa Indonesia)](../id/README.md) | `id` | ~200 triệu | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 29 | Indonesia | [Tiếng Java (Basa Jawa)](../jv/README.md) | `jv` | ~80 triệu | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 30 | Indonesia | [Tiếng Sunda (Basa Sunda)](../su/README.md) | `su` | ~42 triệu | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 31 | Iran, Afghanistan | [Tiếng Ba Tư (فارسی)](../fa/README.md) | `fa` | ~110 triệu | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 32 | Ireland | [Tiếng Ireland (Gaeilge)](../ga/README.md) | `ga` | ~1.8 triệu | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 33 | Israel | [Tiếng Do Thái (עברית)](../heb/README.md) | `heb` | ~9.5 triệu | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 34 | Italy, Thụy Sĩ | [Tiếng Italy (Italiano)](../it/README.md) | `it` | ~68 triệu | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 35 | Kazakhstan | [Tiếng Kazakh (Қазақша)](../kk/README.md) | `kk` | ~16 triệu | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 36 | Kyrgyzstan | [Tiếng Kyrgyz (Кыргызча)](../ky/README.md) | `ky` | ~5 triệu | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 37 | Latvia | [Tiếng Latvia (Latviešu)](../lv/README.md) | `lv` | ~1.8 triệu | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 38 | Litva | [Tiếng Litva (Lietuvių)](../lt/README.md) | `lt` | ~3 triệu | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 39 | Lào | [Tiếng Lào (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 triệu | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 40 | Madagascar | [Tiếng Malagasy (Malagasy)](../mg/README.md) | `mg` | ~25 triệu | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 41 | Malaysia, Brunei, Singapore | [Tiếng Mã Lai (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 triệu | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 42 | Malta | [Tiếng Malta (Malti)](../mt/README.md) | `mt` | ~0.5 triệu | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 43 | Myanmar (Miến Điện) | [Tiếng Miến Điện (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 triệu | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 44 | Mông Cổ, Trung Quốc | [Tiếng Mông Cổ (Монгол)](../mn/README.md) | `mn` | ~6 triệu | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 45 | Na Uy | [Tiếng Na Uy (Norsk)](../no/README.md) | `no` | ~5.5 triệu | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 46 | Nam Phi, Namibia | [Tiếng Afrikaans (Afrikaans)](../af/README.md) | `af` | ~17 triệu | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 47 | Nam Phi | [Tiếng Xhosa (isiXhosa)](../xh/README.md) | `xh` | ~20 triệu | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 48 | Nam Phi | [Tiếng Zulu (isiZulu)](../zu/README.md) | `zu` | ~28 triệu | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 49 | Nepal, Ấn Độ, Bhutan | [Tiếng Nepal (नेपाली)](../ne/README.md) | `ne` | ~25 triệu | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 50 | New Zealand | [Tiếng Māori (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 triệu | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 51 | Nga | [Tiếng Bashkir (Башҡортса)](../ba/README.md) | `ba` | ~1.2 triệu | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 52 | Nga | [Tiếng Chechen (Нохчийн)](../ce/README.md) | `ce` | ~1.5 triệu | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 53 | Nga, Belarus, Kazakhstan | [Tiếng Nga (Русский)](../ru/README.md) | `ru` | ~255 triệu | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 54 | Nga, Belarus, Ukraina, Serbia | [Tiếng Slavơ Nhà thờ (Словѣ́ньскъ)](../cu/README.md) | `cu` | phụng vụ | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 55 | Nga | [Tiếng Tatar (Татарча)](../tt/README.md) | `tt` | ~5 triệu | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 56 | Nga | [Tiếng Chuvash (Чӑвашла)](../cv/README.md) | `cv` | ~1 triệu | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 57 | Nhật Bản | [Tiếng Nhật (日本語)](../jap/README.md) | `jap` | ~125 triệu | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 58 | Nigeria, Niger, Ghana | [Tiếng Hausa (Hausa)](../ha/README.md) | `ha` | ~75 triệu | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 59 | Nigeria | [Tiếng Igbo (Igbo)](../ig/README.md) | `ig` | ~30 triệu | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 60 | Nigeria, Benin, Togo | [Tiếng Yoruba (Yorùbá)](../yo/README.md) | `yo` | ~45 triệu | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 61 | Pakistan, Ấn Độ | [Tiếng Urdu (اردو)](../ur/README.md) | `ur` | ~230 triệu | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 62 | Pakistan, Ấn Độ | [Tiếng Sindhi (سنڌي)](../sd/README.md) | `sd` | ~35 triệu | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 63 | Pakistan, Ấn Độ | [Tiếng Punjab (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 triệu | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 64 | Paraguay, Argentina | [Tiếng Guarani (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 triệu | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 65 | Peru, Bolivia, Ecuador | [Tiếng Quechua (Runasimi)](../qu/README.md) | `qu` | ~8 triệu | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 66 | Philippines | [Tiếng Cebuano (Cebuano)](../ceb/README.md) | `ceb` | ~25 triệu | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 67 | Philippines | [Tiếng Philippines (Tagalog)](../tl/README.md) | `tl` | ~83 triệu | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 68 | Pháp, Bỉ, Thụy Sĩ, Canada | [Tiếng Pháp (Français)](../fr/README.md) | `fr` | ~310 triệu | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 69 | Phần Lan | [Tiếng Phần Lan (Suomi)](../fi/README.md) | `fi` | ~5.5 triệu | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 70 | Quốc tế | [Tiếng Quốc Tế Ngữ (Esperanto)](../eo/README.md) | `eo` | ~2 triệu | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 71 | Romania, Moldova | [Tiếng Romania (Română)](../ro/README.md) | `ro` | ~24 triệu | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 72 | Rwanda, Uganda, Congo - Kinshasa | [Tiếng Kinyarwanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 triệu | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 73 | Serbia, Montenegro, Bosnia và Herzegovina | [Tiếng Serbia (Српски)](../sr/README.md) | `sr` | ~9 triệu | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 74 | Slovakia | [Tiếng Slovak (Slovenčina)](../sk/README.md) | `sk` | ~5.4 triệu | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 75 | Slovenia | [Tiếng Slovenia (Slovenščina)](../sl/README.md) | `sl` | ~2.5 triệu | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 76 | Somalia, Ethiopia, Djibouti | [Tiếng Somali (Soomaali)](../so/README.md) | `so` | ~22 triệu | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 77 | Sri Lanka | [Tiếng Sinhala (සිංහල)](../si/README.md) | `si` | ~17 triệu | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 78 | Syria, Iraq, Li-băng | [Tiếng Syriac (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | phụng vụ | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 79 | Séc | [Tiếng Séc (Čeština)](../cs/README.md) | `cs` | ~10.7 triệu | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 80 | Tajikistan | [Tiếng Tajik (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 triệu | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 81 | Tanzania, Kenya, Uganda, Congo - Kinshasa | [Tiếng Swahili (Kiswahili)](../sw/README.md) | `sw` | ~100 triệu | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 82 | Thành Vatican | [Tiếng La-tinh (Latina)](../la/README.md) | `la` | phụng vụ | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 83 | Thái Lan | [Tiếng Thái (ไทย)](../th/README.md) | `th` | ~61 triệu | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 84 | Thổ Nhĩ Kỳ, Iraq, Iran, Syria | [Tiếng Kurd (Kurdî)](../ku/README.md) | `ku` | ~30 triệu | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 85 | Thổ Nhĩ Kỳ, Síp | [Tiếng Thổ Nhĩ Kỳ (Türkçe)](../tr/README.md) | `tr` | ~88 triệu | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 86 | Thụy Điển, Phần Lan | [Tiếng Thụy Điển (Svenska)](../sv/README.md) | `sv` | ~10.5 triệu | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 87 | Trung Quốc, Kazakhstan | [Tiếng Uyghur (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 triệu | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 88 | Trung Quốc, Đài Loan, Singapore | [Tiếng Trung (中文)](../zh/README.md) | `zh` | ~1 140 triệu | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 89 | Turkmenistan | [Tiếng Turkmen (Türkmençe)](../tk/README.md) | `tk` | ~7 triệu | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 90 | Tây Ban Nha, Andorra | [Tiếng Catalan (Català)](../ca/README.md) | `ca` | ~10 triệu | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 91 | Tây Ban Nha, Mexico, Argentina, Colombia | [Tiếng Tây Ban Nha (Español)](../es/README.md) | `es` | ~560 triệu | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 92 | Tây Ban Nha, Pháp | [Tiếng Basque (Euskara)](../eu/README.md) | `eu` | ~0.8 triệu | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 93 | Tây Ban Nha | [Tiếng Galician (Galego)](../gl/README.md) | `gl` | ~2.4 triệu | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 94 | Ukraina | [Tiếng Ukraina (Українська)](../uk/README.md) | `uk` | ~35 triệu | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 95 | Uzbekistan, Afghanistan | [Tiếng Uzbek (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 triệu | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 96 | Việt Nam | **▶ Tiếng Việt** | `vi` | ~86 triệu | 1189 / 31 375 | [`vibible.xml`](./vibible.xml) | Bản Truyền Thống (1934) |
| 97 | Vương quốc Anh | [Tiếng Wales (Cymraeg)](../cy/README.md) | `cy` | ~0.9 triệu | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 98 | Vương quốc Anh | [Tiếng Gael Scotland (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 triệu | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 99 | Zimbabwe, Mozambique | [Tiếng Shona (chiShona)](../sn/README.md) | `sn` | ~14 triệu | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 100 | Đan Mạch, Greenland | [Tiếng Đan Mạch (Dansk)](../da/README.md) | `da` | ~6 triệu | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 101 | Đức, Áo, Thụy Sĩ | [Tiếng Đức (Deutsch)](../de/README.md) | `de` | ~130 triệu | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 102 | Ấn Độ | [Tiếng Marathi (मराठी)](../mr/README.md) | `mr` | ~95 triệu | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Ấn Độ | [Tiếng Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 triệu | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Ấn Độ | [Tiếng Assam (অসমীয়া)](../as/README.md) | `as` | ~15 triệu | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Ấn Độ | [Tiếng Gujarati (ગુજરાતી)](../gu/README.md) | `gu` | ~60 triệu | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Ấn Độ | [Tiếng Odia (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 triệu | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Ấn Độ, Sri Lanka, Singapore | [Tiếng Tamil (தமிழ்)](../tam/README.md) | `tam` | ~85 triệu | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Ấn Độ | [Tiếng Telugu (తెలుగు)](../te/README.md) | `te` | ~95 triệu | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Ấn Độ | [Tiếng Kannada (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 triệu | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Ấn Độ | [Tiếng Malayalam (മലയാളം)](../ml/README.md) | `ml` | ~38 triệu | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
