# ಬೈಬಲ್ — ಕನ್ನಡ (`kn`)

- **ಭಾಷಾ ಕೋಡ್**: `kn`
- **XML ಕಡತ**: [`knbible.xml`](./knbible.xml) (11.19 MB)
- **ದೇಶಗಳು**: ಭಾರತ
- **ಮಾತನಾಡುವವರು**: ~55 ಮಿಲಿಯನ್
- **ಅನುವಾದ**: Kannada BSI
- **ವಿಷಯ**: **66 ಪುಸ್ತಕಗಳು**, **1189 ಅಧ್ಯಾಯಗಳು**, **31 103 ವಚನಗಳು**

## XML ಸ್ವರೂಪ (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="kn">ಬೈಬಲ್ — Kannada BSI</version>
	</descripion>
	<chapterviews>
		<chapter name="ಅಧ್ಯಾಯ"/>
		<psalom name="ಕೀರ್ತನೆಗಳು"/>
	</chapterviews>
	<booknames>
		<book name="ಆದಿಕಾಂಡ" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">ದಿಯಲ್ಲಿ ದೇವರು ಆಕಾಶವನ್ನೂ ಭೂಮಿಯನ್ನೂ ಸೃಷ್ಟಿಸಿದನು.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("knbible.xml")  # XML ಕಡತವನ್ನು ಲೋಡ್ ಮಾಡಿ
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # ಪುಸ್ತಕ 1, ಅಧ್ಯಾಯ 1, ವಚನ 1 ತೋರಿಸಿ
```

## ವಿಶ್ವ ವ್ಯಾಪ್ತಿ ನಕ್ಷೆ (110 ಭಾಷೆಗಳು)

![ವಿಶ್ವ ವ್ಯಾಪ್ತಿ ನಕ್ಷೆ (110 ಭಾಷೆಗಳು)](../world_coverage_110.svg)

## ಯೋಜನೆಯ ಎಲ್ಲಾ 110 ಭಾಷೆಗಳು (ದೇಶವಾರು)

| # | ದೇಶ | ಭಾಷೆ | ಭಾಷಾ ಕೋಡ್ | ಮಾತನಾಡುವವರು | ಅಧ್ಯಾಯಗಳು / ವಚನಗಳು | XML | ಅನುವಾದ |
|---:|---|---|---|---:|---:|---|---|
| 1 | ಅಂತರರಾಷ್ಟ್ರೀಯ | [ಎಸ್ಪೆರಾಂಟೊ (Esperanto)](../eo/README.md) | `eo` | ~2 ಮಿಲಿಯನ್ | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 2 | ಅಜರ್ಬೈಜಾನ್ | [ಅಜೆರ್ಬೈಜಾನಿ (Azərbaycan)](../az/README.md) | `az` | ~35 ಮಿಲಿಯನ್ | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 3 | ಅಫಘಾನಿಸ್ಥಾನ, ಪಾಕಿಸ್ತಾನ | [ಪಾಷ್ಟೋ (پښتو)](../ps/README.md) | `ps` | ~55 ಮಿಲಿಯನ್ | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 4 | ಅಲ್ಬೇನಿಯಾ, ಕೊಸೊವೊ | [ಅಲ್ಬೇನಿಯನ್ (Shqip)](../sq/README.md) | `sq` | ~7.5 ಮಿಲಿಯನ್ | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 5 | ಆರ್ಮೇನಿಯ | [ಅರ್ಮೇನಿಯನ್ (Հայերեն)](../hy/README.md) | `hy` | ~6 ಮಿಲಿಯನ್ | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 6 | ಇಂಡೋನೇಶಿಯಾ | [ಇಂಡೋನೇಶಿಯನ್ (Bahasa Indonesia)](../id/README.md) | `id` | ~200 ಮಿಲಿಯನ್ | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 7 | ಇಂಡೋನೇಶಿಯಾ | [ಜಾವಾನೀಸ್ (Basa Jawa)](../jv/README.md) | `jv` | ~80 ಮಿಲಿಯನ್ | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 8 | ಇಂಡೋನೇಶಿಯಾ | [ಸುಂಡಾನೀಸ್ (Basa Sunda)](../su/README.md) | `su` | ~42 ಮಿಲಿಯನ್ | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 9 | ಇಟಲಿ, ಸ್ವಿಟ್ಜರ್ಲ್ಯಾಂಡ್ | [ಇಟಾಲಿಯನ್ (Italiano)](../it/README.md) | `it` | ~68 ಮಿಲಿಯನ್ | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 10 | ಇಥಿಯೋಪಿಯಾ, ಕೀನ್ಯಾ | [ಒರೊಮೊ (Afaan Oromoo)](../om/README.md) | `om` | ~40 ಮಿಲಿಯನ್ | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 11 | ಇಥಿಯೋಪಿಯಾ | [ಅಂಹರಿಕ್ (አማርኛ)](../am/README.md) | `am` | ~57 ಮಿಲಿಯನ್ | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 12 | ಇರಾನ್, ಅಫಘಾನಿಸ್ಥಾನ | [ಪರ್ಶಿಯನ್ (فارسی)](../fa/README.md) | `fa` | ~110 ಮಿಲಿಯನ್ | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 13 | ಇಸ್ರೇಲ್ | [ಹೀಬ್ರೂ (עברית)](../heb/README.md) | `heb` | ~9.5 ಮಿಲಿಯನ್ | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 14 | ಈಜಿಪ್ಟ್, ಸೌದಿ ಅರೇಬಿಯಾ, ಇರಾಕ್, ಮೊರಾಕ್ಕೊ | [ಅರೇಬಿಕ್ (العربية)](../ara/README.md) | `ara` | ~380 ಮಿಲಿಯನ್ | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 15 | ಉಕ್ರೈನ್ | [ಉಕ್ರೇನಿಯನ್ (Українська)](../uk/README.md) | `uk` | ~35 ಮಿಲಿಯನ್ | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 16 | ಉಜ್ಬೇಕಿಸ್ಥಾನ್, ಅಫಘಾನಿಸ್ಥಾನ | [ಉಜ್ಬೇಕ್ (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 ಮಿಲಿಯನ್ | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 17 | ಉತ್ತರ ಮ್ಯಾಸಿಡೋನಿಯಾ | [ಮೆಸಿಡೋನಿಯನ್ (Македонски)](../mk/README.md) | `mk` | ~2 ಮಿಲಿಯನ್ | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 18 | ಎರಿಟ್ರಿಯಾ, ಇಥಿಯೋಪಿಯಾ | [ಟಿಗ್ರಿನ್ಯಾ (ትግርኛ)](../ti/README.md) | `ti` | ~9 ಮಿಲಿಯನ್ | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 19 | ಎಸ್ಟೋನಿಯಾ | [ಎಸ್ಟೊನಿಯನ್ (Eesti)](../et/README.md) | `et` | ~1.1 ಮಿಲಿಯನ್ | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 20 | ಐರ್ಲೆಂಡ್ | [ಐರಿಷ್ (Gaeilge)](../ga/README.md) | `ga` | ~1.8 ಮಿಲಿಯನ್ | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 21 | ಐಸ್‌ಲ್ಯಾಂಡ್ | [ಐಸ್‌ಲ್ಯಾಂಡಿಕ್ (Íslenska)](../is/README.md) | `is` | ~0.38 ಮಿಲಿಯನ್ | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 22 | ಕಝಾಕಿಸ್ಥಾನ್ | [ಕಝಕ್ (Қазақша)](../kk/README.md) | `kk` | ~16 ಮಿಲಿಯನ್ | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 23 | ಕಾಂಗೋ - ಕಿನ್ಶಾಸಾ, ಕಾಂಗೋ - ಬ್ರಾಜಾವಿಲ್ಲೇ | [ಲಿಂಗಾಲ (Lingála)](../ln/README.md) | `ln` | ~40 ಮಿಲಿಯನ್ | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 24 | ಕಾಂಬೋಡಿಯಾ | [ಖಮೇರ್ (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 ಮಿಲಿಯನ್ | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 25 | ಕಿರ್ಗಿಸ್ಥಾನ್ | [ಕಿರ್ಗಿಜ್ (Кыргызча)](../ky/README.md) | `ky` | ~5 ಮಿಲಿಯನ್ | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 26 | ಕ್ರೊಯೇಷಿಯಾ, ಬೋಸ್ನಿಯಾ ಮತ್ತು ಹರ್ಜೆಗೋವಿನಾ | [ಕ್ರೊಯೇಶಿಯನ್ (Hrvatski)](../hr/README.md) | `hr` | ~5.5 ಮಿಲಿಯನ್ | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 27 | ಗ್ರೀಸ್, ಸೈಪ್ರಸ್ | [ಗ್ರೀಕ್ (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 ಮಿಲಿಯನ್ | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 28 | ಚೀನಾ, ಕಝಾಕಿಸ್ಥಾನ್ | [ಉಯಿಘರ್ (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 ಮಿಲಿಯನ್ | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 29 | ಚೀನಾ, ತೈವಾನ್, ಸಿಂಗಪುರ್ | [ಚೈನೀಸ್ (中文)](../zh/README.md) | `zh` | ~1 140 ಮಿಲಿಯನ್ | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 30 | ಜಪಾನ್ | [ಜಾಪನೀಸ್ (日本語)](../jap/README.md) | `jap` | ~125 ಮಿಲಿಯನ್ | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 31 | ಜರ್ಮನಿ, ಆಸ್ಟ್ರಿಯಾ, ಸ್ವಿಟ್ಜರ್ಲ್ಯಾಂಡ್ | [ಜರ್ಮನ್ (Deutsch)](../de/README.md) | `de` | ~130 ಮಿಲಿಯನ್ | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 32 | ಜಾರ್ಜಿಯಾ | [ಜಾರ್ಜಿಯನ್ (ქართული)](../ka/README.md) | `ka` | ~4 ಮಿಲಿಯನ್ | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 33 | ಜಿಂಬಾಬ್ವೆ, ಮೊಜಾಂಬಿಕ್ | [ಶೋನಾ (chiShona)](../sn/README.md) | `sn` | ~14 ಮಿಲಿಯನ್ | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 34 | ಝೆಕಿಯಾ | [ಜೆಕ್ (Čeština)](../cs/README.md) | `cs` | ~10.7 ಮಿಲಿಯನ್ | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 35 | ಟರ್ಕಿ, ಇರಾಕ್, ಇರಾನ್, ಸಿರಿಯಾ | [ಕುರ್ದಿಷ್ (Kurdî)](../ku/README.md) | `ku` | ~30 ಮಿಲಿಯನ್ | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 36 | ಟರ್ಕಿ, ಸೈಪ್ರಸ್ | [ಟರ್ಕಿಶ್ (Türkçe)](../tr/README.md) | `tr` | ~88 ಮಿಲಿಯನ್ | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 37 | ಡೆನ್ಮಾರ್ಕ್, ಗ್ರೀನ್‌ಲ್ಯಾಂಡ್ | [ಡ್ಯಾನಿಶ್ (Dansk)](../da/README.md) | `da` | ~6 ಮಿಲಿಯನ್ | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 38 | ತಜಿಕಿಸ್ತಾನ್ | [ತಾಜಿಕ್ (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 ಮಿಲಿಯನ್ | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 39 | ತಾಂಜೇನಿಯಾ, ಕೀನ್ಯಾ, ಉಗಾಂಡಾ, ಕಾಂಗೋ - ಕಿನ್ಶಾಸಾ | [ಸ್ವಹಿಲಿ (Kiswahili)](../sw/README.md) | `sw` | ~100 ಮಿಲಿಯನ್ | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 40 | ತುರ್ಕಮೆನಿಸ್ತಾನ್ | [ಟರ್ಕ್‌ಮೆನ್ (Türkmençe)](../tk/README.md) | `tk` | ~7 ಮಿಲಿಯನ್ | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 41 | ಥೈಲ್ಯಾಂಡ್ | [ಥಾಯ್ (ไทย)](../th/README.md) | `th` | ~61 ಮಿಲಿಯನ್ | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 42 | ದಕ್ಷಿಣ ಆಫ್ರಿಕಾ, ನಮೀಬಿಯಾ | [ಆಫ್ರಿಕಾನ್ಸ್ (Afrikaans)](../af/README.md) | `af` | ~17 ಮಿಲಿಯನ್ | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 43 | ದಕ್ಷಿಣ ಆಫ್ರಿಕಾ | [ಕ್ಸೋಸ (isiXhosa)](../xh/README.md) | `xh` | ~20 ಮಿಲಿಯನ್ | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 44 | ದಕ್ಷಿಣ ಆಫ್ರಿಕಾ | [ಜುಲು (isiZulu)](../zu/README.md) | `zu` | ~28 ಮಿಲಿಯನ್ | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 45 | ದಕ್ಷಿಣ ಕೊರಿಯಾ, ಉತ್ತರ ಕೊರಿಯಾ | [ಕೊರಿಯನ್ (한국어)](../ko/README.md) | `ko` | ~82 ಮಿಲಿಯನ್ | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 46 | ನಾರ್ವೆ | [ನಾರ್ವೇಜಿಯನ್ (Norsk)](../no/README.md) | `no` | ~5.5 ಮಿಲಿಯನ್ | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 47 | ನೆದರ್‌ಲ್ಯಾಂಡ್ಸ್, ಬೆಲ್ಜಿಯಮ್, ಸುರಿನಾಮ್ | [ಡಚ್ (Nederlands)](../du/README.md) | `du` | ~25 ಮಿಲಿಯನ್ | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 48 | ನೇಪಾಳ, ಭಾರತ, ಭೂತಾನ್ | [ನೇಪಾಳಿ (नेपाली)](../ne/README.md) | `ne` | ~25 ಮಿಲಿಯನ್ | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 49 | ನೈಜೀರಿಯಾ, ನೈಜರ್, ಘಾನಾ | [ಹೌಸಾ (Hausa)](../ha/README.md) | `ha` | ~75 ಮಿಲಿಯನ್ | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 50 | ನೈಜೀರಿಯಾ | [ಇಗ್ಬೊ (Igbo)](../ig/README.md) | `ig` | ~30 ಮಿಲಿಯನ್ | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 51 | ನೈಜೀರಿಯಾ, ಬೆನಿನ್, ಟೋಗೋ | [ಯೊರುಬಾ (Yorùbá)](../yo/README.md) | `yo` | ~45 ಮಿಲಿಯನ್ | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 52 | ನ್ಯೂಜಿಲೆಂಡ್ | [ಮಾವೋರಿ (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 ಮಿಲಿಯನ್ | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 53 | ಪರಾಗ್ವೇ, ಅರ್ಜೆಂಟಿನಾ | [ಗೌರಾನಿ (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 ಮಿಲಿಯನ್ | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 54 | ಪಾಕಿಸ್ತಾನ, ಭಾರತ | [ಉರ್ದು (اردو)](../ur/README.md) | `ur` | ~230 ಮಿಲಿಯನ್ | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 55 | ಪಾಕಿಸ್ತಾನ, ಭಾರತ | [ಸಿಂಧಿ (سنڌي)](../sd/README.md) | `sd` | ~35 ಮಿಲಿಯನ್ | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 56 | ಪಾಕಿಸ್ತಾನ, ಭಾರತ | [ಪಂಜಾಬಿ (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 ಮಿಲಿಯನ್ | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 57 | ಪೆರು, ಬೊಲಿವಿಯಾ, ಈಕ್ವೆಡಾರ್ | [ಕ್ವೆಚುವಾ (Runasimi)](../qu/README.md) | `qu` | ~8 ಮಿಲಿಯನ್ | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 58 | ಪೋಲ್ಯಾಂಡ್ | [ಪೊಲಿಶ್ (Polski)](../pl/README.md) | `pl` | ~40 ಮಿಲಿಯನ್ | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 59 | ಫಿನ್‌ಲ್ಯಾಂಡ್ | [ಫಿನ್ನಿಶ್ (Suomi)](../fi/README.md) | `fi` | ~5.5 ಮಿಲಿಯನ್ | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 60 | ಫಿಲಿಫೈನ್ಸ್ | [ಸೆಬುವಾನೊ (Cebuano)](../ceb/README.md) | `ceb` | ~25 ಮಿಲಿಯನ್ | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 61 | ಫಿಲಿಫೈನ್ಸ್ | [ಫಿಲಿಪಿನೊ (Tagalog)](../tl/README.md) | `tl` | ~83 ಮಿಲಿಯನ್ | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 62 | ಫ್ರಾನ್ಸ್, ಬೆಲ್ಜಿಯಮ್, ಸ್ವಿಟ್ಜರ್ಲ್ಯಾಂಡ್, ಕೆನಡಾ | [ಫ್ರೆಂಚ್ (Français)](../fr/README.md) | `fr` | ~310 ಮಿಲಿಯನ್ | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 63 | ಬಲ್ಗೇರಿಯಾ | [ಬಲ್ಗೇರಿಯನ್ (Български)](../bg/README.md) | `bg` | ~8 ಮಿಲಿಯನ್ | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 64 | ಬಾಂಗ್ಲಾದೇಶ, ಭಾರತ | [ಬಾಂಗ್ಲಾ (বাংলা)](../bn/README.md) | `bn` | ~270 ಮಿಲಿಯನ್ | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 65 | ಬೆಲಾರಸ್ | [ಬೆಲರೂಸಿಯನ್ (Беларуская)](../be/README.md) | `be` | ~6 ಮಿಲಿಯನ್ | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 66 | ಬೋಸ್ನಿಯಾ ಮತ್ತು ಹರ್ಜೆಗೋವಿನಾ | [ಬೋಸ್ನಿಯನ್ (Bosanski)](../bs/README.md) | `bs` | ~2.5 ಮಿಲಿಯನ್ | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 67 | ಬ್ರೆಜಿಲ್, ಪೋರ್ಚುಗಲ್, ಅಂಗೋಲಾ, ಮೊಜಾಂಬಿಕ್ | [ಪೋರ್ಚುಗೀಸ್ (Português)](../pt/README.md) | `pt` | ~265 ಮಿಲಿಯನ್ | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 68 | ಮಂಗೋಲಿಯಾ, ಚೀನಾ | [ಮಂಗೋಲಿಯನ್ (Монгол)](../mn/README.md) | `mn` | ~6 ಮಿಲಿಯನ್ | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 69 | ಮಡಗಾಸ್ಕರ್ | [ಮಲಗಾಸಿ (Malagasy)](../mg/README.md) | `mg` | ~25 ಮಿಲಿಯನ್ | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 70 | ಮಯನ್ಮಾರ್ (ಬರ್ಮಾ) | [ಬರ್ಮೀಸ್ (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 ಮಿಲಿಯನ್ | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 71 | ಮಲೇಶಿಯಾ, ಬ್ರೂನಿ, ಸಿಂಗಪುರ್ | [ಮಲಯ್ (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 ಮಿಲಿಯನ್ | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 72 | ಮಾಲ್ಟಾ | [ಮಾಲ್ಟೀಸ್ (Malti)](../mt/README.md) | `mt` | ~0.5 ಮಿಲಿಯನ್ | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 73 | ಯುನೈಟೆಡ್ ಕಿಂಗ್‌ಡಮ್ | [ವೆಲ್ಶ್ (Cymraeg)](../cy/README.md) | `cy` | ~0.9 ಮಿಲಿಯನ್ | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 74 | ಯುನೈಟೆಡ್ ಕಿಂಗ್‌ಡಮ್ | [ಸ್ಕಾಟಿಶ್ ಗೆಲಿಕ್ (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 ಮಿಲಿಯನ್ | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 75 | ಯುನೈಟೆಡ್ ಸ್ಟೇಟ್ಸ್, ಯುನೈಟೆಡ್ ಕಿಂಗ್‌ಡಮ್, ಕೆನಡಾ, ಆಸ್ಟ್ರೇಲಿಯಾ | [ಇಂಗ್ಲಿಷ್ (English)](../en/README.md) | `en` | ~1 500 ಮಿಲಿಯನ್ | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 76 | ರಷ್ಯಾ | [ಬಶ್ಕಿರ್ (Башҡортса)](../ba/README.md) | `ba` | ~1.2 ಮಿಲಿಯನ್ | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 77 | ರಷ್ಯಾ | [ಚಚೆನ್ (Нохчийн)](../ce/README.md) | `ce` | ~1.5 ಮಿಲಿಯನ್ | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 78 | ರಷ್ಯಾ, ಬೆಲಾರಸ್, ಕಝಾಕಿಸ್ಥಾನ್ | [ರಷ್ಯನ್ (Русский)](../ru/README.md) | `ru` | ~255 ಮಿಲಿಯನ್ | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 79 | ರಷ್ಯಾ, ಬೆಲಾರಸ್, ಉಕ್ರೈನ್, ಸೆರ್ಬಿಯಾ | [ಚರ್ಚ್ ಸ್ಲಾವಿಕ್ (Словѣ́ньскъ)](../cu/README.md) | `cu` | ಧಾರ್ಮಿಕ | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 80 | ರಷ್ಯಾ | [ಟಾಟರ್ (Татарча)](../tt/README.md) | `tt` | ~5 ಮಿಲಿಯನ್ | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 81 | ರಷ್ಯಾ | [ಚುವಾಶ್ (Чӑвашла)](../cv/README.md) | `cv` | ~1 ಮಿಲಿಯನ್ | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 82 | ರುವಾಂಡಾ, ಉಗಾಂಡಾ, ಕಾಂಗೋ - ಕಿನ್ಶಾಸಾ | [ಕಿನ್ಯಾರ್‌ವಾಂಡಾ (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 ಮಿಲಿಯನ್ | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 83 | ರೊಮೇನಿಯಾ, ಮೊಲ್ಡೋವಾ | [ರೊಮೇನಿಯನ್ (Română)](../ro/README.md) | `ro` | ~24 ಮಿಲಿಯನ್ | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 84 | ಲಾಟ್ವಿಯಾ | [ಲಾಟ್ವಿಯನ್ (Latviešu)](../lv/README.md) | `lv` | ~1.8 ಮಿಲಿಯನ್ | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 85 | ಲಾವೋಸ್ | [ಲಾವೋ (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 ಮಿಲಿಯನ್ | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 86 | ಲಿಥುವೇನಿಯಾ | [ಲಿಥುವೇನಿಯನ್ (Lietuvių)](../lt/README.md) | `lt` | ~3 ಮಿಲಿಯನ್ | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 87 | ವಿಯೆಟ್ನಾಮ್ | [ವಿಯೆಟ್ನಾಮೀಸ್ (Tiếng Việt)](../vi/README.md) | `vi` | ~86 ಮಿಲಿಯನ್ | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 88 | ವ್ಯಾಟಿಕನ್ ಸಿಟಿ | [ಲ್ಯಾಟಿನ್ (Latina)](../la/README.md) | `la` | ಧಾರ್ಮಿಕ | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 89 | ಶ್ರೀಲಂಕಾ | [ಸಿಂಹಳ (සිංහල)](../si/README.md) | `si` | ~17 ಮಿಲಿಯನ್ | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 90 | ಸಿರಿಯಾ, ಇರಾಕ್, ಲೆಬನಾನ್ | [ಸಿರಿಯಾಕ್ (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | ಧಾರ್ಮಿಕ | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 91 | ಸೆರ್ಬಿಯಾ, ಮೊಂಟೆನೆಗ್ರೋ, ಬೋಸ್ನಿಯಾ ಮತ್ತು ಹರ್ಜೆಗೋವಿನಾ | [ಸೆರ್ಬಿಯನ್ (Српски)](../sr/README.md) | `sr` | ~9 ಮಿಲಿಯನ್ | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 92 | ಸೊಮಾಲಿಯಾ, ಇಥಿಯೋಪಿಯಾ, ಜಿಬೂಟಿ | [ಸೊಮಾಲಿ (Soomaali)](../so/README.md) | `so` | ~22 ಮಿಲಿಯನ್ | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 93 | ಸ್ಪೇನ್, ಅಂಡೋರಾ | [ಕೆಟಲಾನ್ (Català)](../ca/README.md) | `ca` | ~10 ಮಿಲಿಯನ್ | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 94 | ಸ್ಪೇನ್, ಮೆಕ್ಸಿಕೊ, ಅರ್ಜೆಂಟಿನಾ, ಕೊಲಂಬಿಯಾ | [ಸ್ಪ್ಯಾನಿಷ್ (Español)](../es/README.md) | `es` | ~560 ಮಿಲಿಯನ್ | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 95 | ಸ್ಪೇನ್, ಫ್ರಾನ್ಸ್ | [ಬಾಸ್ಕ್ (Euskara)](../eu/README.md) | `eu` | ~0.8 ಮಿಲಿಯನ್ | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 96 | ಸ್ಪೇನ್ | [ಗ್ಯಾಲಿಶಿಯನ್ (Galego)](../gl/README.md) | `gl` | ~2.4 ಮಿಲಿಯನ್ | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 97 | ಸ್ಲೊವಾಕಿಯಾ | [ಸ್ಲೋವಾಕ್ (Slovenčina)](../sk/README.md) | `sk` | ~5.4 ಮಿಲಿಯನ್ | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 98 | ಸ್ಲೋವೇನಿಯಾ | [ಸ್ಲೋವೇನಿಯನ್ (Slovenščina)](../sl/README.md) | `sl` | ~2.5 ಮಿಲಿಯನ್ | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 99 | ಸ್ವೀಡನ್, ಫಿನ್‌ಲ್ಯಾಂಡ್ | [ಸ್ವೀಡಿಷ್ (Svenska)](../sv/README.md) | `sv` | ~10.5 ಮಿಲಿಯನ್ | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 100 | ಹಂಗೇರಿ | [ಹಂಗೇರಿಯನ್ (Magyar)](../hu/README.md) | `hu` | ~13 ಮಿಲಿಯನ್ | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 101 | ಹೈಟಿ | [ಹೈಟಿಯನ್ ಕ್ರಿಯೋಲಿ (Kreyòl)](../ht/README.md) | `ht` | ~12 ಮಿಲಿಯನ್ | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 102 | ಭಾರತ | [ಮರಾಠಿ (मराठी)](../mr/README.md) | `mr` | ~95 ಮಿಲಿಯನ್ | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | ಭಾರತ | [ಹಿಂದಿ (हिन्दी)](../hin/README.md) | `hin` | ~610 ಮಿಲಿಯನ್ | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | ಭಾರತ | [ಅಸ್ಸಾಮೀಸ್ (অসমীয়া)](../as/README.md) | `as` | ~15 ಮಿಲಿಯನ್ | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | ಭಾರತ | [ಗುಜರಾತಿ (ગુજરાતી)](../gu/README.md) | `gu` | ~60 ಮಿಲಿಯನ್ | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | ಭಾರತ | [ಒಡಿಯ (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 ಮಿಲಿಯನ್ | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | ಭಾರತ, ಶ್ರೀಲಂಕಾ, ಸಿಂಗಪುರ್ | [ತಮಿಳು (தமிழ்)](../tam/README.md) | `tam` | ~85 ಮಿಲಿಯನ್ | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | ಭಾರತ | [ತೆಲುಗು (తెలుగు)](../te/README.md) | `te` | ~95 ಮಿಲಿಯನ್ | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | ಭಾರತ | **▶ ಕನ್ನಡ** | `kn` | ~55 ಮಿಲಿಯನ್ | 1189 / 31 103 | [`knbible.xml`](./knbible.xml) | Kannada BSI |
| 110 | ಭಾರತ | [ಮಲಯಾಳಂ (മലയാളം)](../ml/README.md) | `ml` | ~38 ಮಿಲಿಯನ್ | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
