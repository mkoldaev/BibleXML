# ਬਾਈਬਲ — ਪੰਜਾਬੀ (`pa`)

- **ਭਾਸ਼ਾ ਕੋਡ**: `pa`
- **XML ਫ਼ਾਈਲ**: [`pabible.xml`](./pabible.xml) (10.29 MB)
- **ਦੇਸ਼**: ਪਾਕਿਸਤਾਨ, ਭਾਰਤ
- **ਬੋਲਣ ਵਾਲੇ**: ~120 ਮਿਲੀਅਨ
- **ਅਨੁਵਾਦ**: Punjabi IRV
- **ਵੇਰਵਾ**: **66 ਪੁਸਤਕਾਂ**, **1189 ਅਧਿਆਇ**, **31 104 ਆਇਤਾਂ**

## XML ਫਾਰਮੈਟ (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="pa">ਬਾਈਬਲ — Punjabi IRV</version>
	</descripion>
	<chapterviews>
		<chapter name="ਅਧਿਆਇ"/>
		<psalom name="ਜ਼ਬੂਰ"/>
	</chapterviews>
	<booknames>
		<book name="ਉਤਪਤ" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">ਆਦ ਵਿੱਚ ਪਰਮੇਸ਼ੁਰ ਨੇ ਅਕਾਸ਼ ਅਤੇ ਧਰਤੀ ਨੂੰ ਸਿਰਜਿਆ।</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("pabible.xml")  # XML ਫ਼ਾਈਲ ਲੋਡ ਕਰੋ
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # ਪੁਸਤਕ 1, ਅਧਿਆਇ 1, ਆਇਤ 1 ਦਿਖਾਓ
```

## ਵਿਸ਼ਵ ਕਵਰੇਜ ਨਕਸ਼ਾ (110 ਭਾਸ਼ਾਵਾਂ)

![ਵਿਸ਼ਵ ਕਵਰੇਜ ਨਕਸ਼ਾ (110 ਭਾਸ਼ਾਵਾਂ)](../world_coverage_110.svg)

## ਪ੍ਰੋਜੈਕਟ ਦੀਆਂ ਸਾਰੀਆਂ 110 ਭਾਸ਼ਾਵਾਂ (ਦੇਸ਼ ਅਨੁਸਾਰ)

| # | ਦੇਸ਼ | ਭਾਸ਼ਾ | ਭਾਸ਼ਾ ਕੋਡ | ਬੋਲਣ ਵਾਲੇ | ਅਧਿਆਇ / ਆਇਤਾਂ | XML | ਅਨੁਵਾਦ |
|---:|---|---|---|---:|---:|---|---|
| 1 | ਅਜ਼ਰਬਾਈਜਾਨ | [ਅਜ਼ਰਬਾਈਜਾਨੀ (Azərbaycan)](../az/README.md) | `az` | ~35 ਮਿਲੀਅਨ | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 2 | ਅਫ਼ਗਾਨਿਸਤਾਨ, ਪਾਕਿਸਤਾਨ | [ਪਸ਼ਤੋ (پښتو)](../ps/README.md) | `ps` | ~55 ਮਿਲੀਅਨ | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 3 | ਅਰਮੀਨੀਆ | [ਅਰਮੀਨੀਆਈ (Հայերեն)](../hy/README.md) | `hy` | ~6 ਮਿਲੀਅਨ | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | ਅਲਬਾਨੀਆ, ਕੋਸੋਵੋ | [ਅਲਬਾਨੀਆਈ (Shqip)](../sq/README.md) | `sq` | ~7.5 ਮਿਲੀਅਨ | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 5 | ਅੰਤਰਰਾਸ਼ਟਰੀ | [ਇਸਪੇਰਾਂਟੋ (Esperanto)](../eo/README.md) | `eo` | ~2 ਮਿਲੀਅਨ | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 6 | ਆਇਰਲੈਂਡ | [ਆਇਰਸ਼ (Gaeilge)](../ga/README.md) | `ga` | ~1.8 ਮਿਲੀਅਨ | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 7 | ਆਈਸਲੈਂਡ | [ਆਈਸਲੈਂਡਿਕ (Íslenska)](../is/README.md) | `is` | ~0.38 ਮਿਲੀਅਨ | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 8 | ਇਜ਼ਰਾਈਲ | [ਹਿਬਰੂ (עברית)](../heb/README.md) | `heb` | ~9.5 ਮਿਲੀਅਨ | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 9 | ਇਟਲੀ, ਸਵਿਟਜ਼ਰਲੈਂਡ | [ਇਤਾਲਵੀ (Italiano)](../it/README.md) | `it` | ~68 ਮਿਲੀਅਨ | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 10 | ਇਥੋਪੀਆ, ਕੀਨੀਆ | [ਓਰੋਮੋ (Afaan Oromoo)](../om/README.md) | `om` | ~40 ਮਿਲੀਅਨ | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 11 | ਇਥੋਪੀਆ | [ਅਮਹਾਰਿਕ (አማርኛ)](../am/README.md) | `am` | ~57 ਮਿਲੀਅਨ | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 12 | ਇਰੀਟ੍ਰਿਆ, ਇਥੋਪੀਆ | [ਤਿਗ੍ਰੀਨਿਆ (ትግርኛ)](../ti/README.md) | `ti` | ~9 ਮਿਲੀਅਨ | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 13 | ਇਸਟੋਨੀਆ | [ਇਸਟੋਨੀਆਈ (Eesti)](../et/README.md) | `et` | ~1.1 ਮਿਲੀਅਨ | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 14 | ਇੰਡੋਨੇਸ਼ੀਆ | [ਇੰਡੋਨੇਸ਼ੀਆਈ (Bahasa Indonesia)](../id/README.md) | `id` | ~200 ਮਿਲੀਅਨ | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 15 | ਇੰਡੋਨੇਸ਼ੀਆ | [ਜਾਵਾਨੀਜ਼ (Basa Jawa)](../jv/README.md) | `jv` | ~80 ਮਿਲੀਅਨ | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 16 | ਇੰਡੋਨੇਸ਼ੀਆ | [ਸੂੰਡਾਨੀ (Basa Sunda)](../su/README.md) | `su` | ~42 ਮਿਲੀਅਨ | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 17 | ਈਰਾਨ, ਅਫ਼ਗਾਨਿਸਤਾਨ | [ਫ਼ਾਰਸੀ (فارسی)](../fa/README.md) | `fa` | ~110 ਮਿਲੀਅਨ | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 18 | ਉਜ਼ਬੇਕਿਸਤਾਨ, ਅਫ਼ਗਾਨਿਸਤਾਨ | [ਉਜ਼ਬੇਕ (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 ਮਿਲੀਅਨ | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 19 | ਉੱਤਰੀ ਮੈਕਡੋਨੀਆ | [ਮੈਕਡੋਨੀਆਈ (Македонски)](../mk/README.md) | `mk` | ~2 ਮਿਲੀਅਨ | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 20 | ਕਜ਼ਾਖਸਤਾਨ | [ਕਜ਼ਾਖ਼ (Қазақша)](../kk/README.md) | `kk` | ~16 ਮਿਲੀਅਨ | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 21 | ਕਰੋਏਸ਼ੀਆ, ਬੋਸਨੀਆ ਅਤੇ ਹਰਜ਼ੇਗੋਵੀਨਾ | [ਕ੍ਰੋਏਸ਼ਿਆਈ (Hrvatski)](../hr/README.md) | `hr` | ~5.5 ਮਿਲੀਅਨ | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 22 | ਕਾਂਗੋ - ਕਿੰਸ਼ਾਸਾ, ਕਾਂਗੋ - ਬ੍ਰਾਜ਼ਾਵਿਲੇ | [ਲਿੰਗਾਲਾ (Lingála)](../ln/README.md) | `ln` | ~40 ਮਿਲੀਅਨ | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 23 | ਕਿਰਗਿਜ਼ਸਤਾਨ | [ਕਿਰਗੀਜ਼ (Кыргызча)](../ky/README.md) | `ky` | ~5 ਮਿਲੀਅਨ | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 24 | ਕੰਬੋਡੀਆ | [ਖਮੇਰ (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 ਮਿਲੀਅਨ | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 25 | ਗ੍ਰੀਸ, ਸਾਇਪ੍ਰਸ | [ਯੂਨਾਨੀ (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 ਮਿਲੀਅਨ | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 26 | ਚੀਨ, ਕਜ਼ਾਖਸਤਾਨ | [ਉਇਗੁਰ (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 ਮਿਲੀਅਨ | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 27 | ਚੀਨ, ਤਾਇਵਾਨ, ਸਿੰਗਾਪੁਰ | [ਚੀਨੀ (中文)](../zh/README.md) | `zh` | ~1 140 ਮਿਲੀਅਨ | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 28 | ਚੈਕੀਆ | [ਚੈੱਕ (Čeština)](../cs/README.md) | `cs` | ~10.7 ਮਿਲੀਅਨ | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 29 | ਜਪਾਨ | [ਜਪਾਨੀ (日本語)](../jap/README.md) | `jap` | ~125 ਮਿਲੀਅਨ | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 30 | ਜਰਮਨੀ, ਆਸਟਰੀਆ, ਸਵਿਟਜ਼ਰਲੈਂਡ | [ਜਰਮਨ (Deutsch)](../de/README.md) | `de` | ~130 ਮਿਲੀਅਨ | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 31 | ਜ਼ਿੰਬਾਬਵੇ, ਮੋਜ਼ਾਮਬੀਕ | [ਸ਼ੋਨਾ (chiShona)](../sn/README.md) | `sn` | ~14 ਮਿਲੀਅਨ | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 32 | ਜਾਰਜੀਆ | [ਜਾਰਜੀਆਈ (ქართული)](../ka/README.md) | `ka` | ~4 ਮਿਲੀਅਨ | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 33 | ਡੈਨਮਾਰਕ, ਗ੍ਰੀਨਲੈਂਡ | [ਡੈਨਿਸ਼ (Dansk)](../da/README.md) | `da` | ~6 ਮਿਲੀਅਨ | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 34 | ਤਨਜ਼ਾਨੀਆ, ਕੀਨੀਆ, ਯੂਗਾਂਡਾ, ਕਾਂਗੋ - ਕਿੰਸ਼ਾਸਾ | [ਸਵਾਹਿਲੀ (Kiswahili)](../sw/README.md) | `sw` | ~100 ਮਿਲੀਅਨ | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 35 | ਤਾਜਿਕਿਸਤਾਨ | [ਤਾਜਿਕ (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 ਮਿਲੀਅਨ | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 36 | ਤੁਰਕਮੇਨਿਸਤਾਨ | [ਤੁਰਕਮੇਨ (Türkmençe)](../tk/README.md) | `tk` | ~7 ਮਿਲੀਅਨ | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 37 | ਤੁਰਕੀ, ਇਰਾਕ, ਈਰਾਨ, ਸੀਰੀਆ | [ਕੁਰਦਿਸ਼ (Kurdî)](../ku/README.md) | `ku` | ~30 ਮਿਲੀਅਨ | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 38 | ਤੁਰਕੀ, ਸਾਇਪ੍ਰਸ | [ਤੁਰਕੀ (Türkçe)](../tr/README.md) | `tr` | ~88 ਮਿਲੀਅਨ | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 39 | ਥਾਈਲੈਂਡ | [ਥਾਈ (ไทย)](../th/README.md) | `th` | ~61 ਮਿਲੀਅਨ | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 40 | ਦੱਖਣ ਕੋਰੀਆ, ਉੱਤਰ ਕੋਰੀਆ | [ਕੋਰੀਆਈ (한국어)](../ko/README.md) | `ko` | ~82 ਮਿਲੀਅਨ | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 41 | ਦੱਖਣੀ ਅਫਰੀਕਾ, ਨਾਮੀਬੀਆ | [ਅਫ਼ਰੀਕੀ (Afrikaans)](../af/README.md) | `af` | ~17 ਮਿਲੀਅਨ | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 42 | ਦੱਖਣੀ ਅਫਰੀਕਾ | [ਖੋਸਾ (isiXhosa)](../xh/README.md) | `xh` | ~20 ਮਿਲੀਅਨ | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 43 | ਦੱਖਣੀ ਅਫਰੀਕਾ | [ਜ਼ੁਲੂ (isiZulu)](../zu/README.md) | `zu` | ~28 ਮਿਲੀਅਨ | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 44 | ਨਾਈਜੀਰੀਆ, ਨਾਈਜਰ, ਘਾਨਾ | [ਹੌਸਾ (Hausa)](../ha/README.md) | `ha` | ~75 ਮਿਲੀਅਨ | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 45 | ਨਾਈਜੀਰੀਆ | [ਇਗਬੋ (Igbo)](../ig/README.md) | `ig` | ~30 ਮਿਲੀਅਨ | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 46 | ਨਾਈਜੀਰੀਆ, ਬੇਨਿਨ, ਟੋਗੋ | [ਯੋਰੂਬਾ (Yorùbá)](../yo/README.md) | `yo` | ~45 ਮਿਲੀਅਨ | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 47 | ਨਾਰਵੇ | [ਨਾਰਵੇਜਿਆਈ (Norsk)](../no/README.md) | `no` | ~5.5 ਮਿਲੀਅਨ | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 48 | ਨਿਊਜ਼ੀਲੈਂਡ | [ਮਾਉਰੀ (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 ਮਿਲੀਅਨ | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 49 | ਨੀਦਰਲੈਂਡ, ਬੈਲਜੀਅਮ, ਸੂਰੀਨਾਮ | [ਡੱਚ (Nederlands)](../du/README.md) | `du` | ~25 ਮਿਲੀਅਨ | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 50 | ਨੇਪਾਲ, ਭਾਰਤ, ਭੂਟਾਨ | [ਨੇਪਾਲੀ (नेपाली)](../ne/README.md) | `ne` | ~25 ਮਿਲੀਅਨ | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 51 | ਪਾਕਿਸਤਾਨ, ਭਾਰਤ | [ਉਰਦੂ (اردو)](../ur/README.md) | `ur` | ~230 ਮਿਲੀਅਨ | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 52 | ਪਾਕਿਸਤਾਨ, ਭਾਰਤ | [ਸਿੰਧੀ (سنڌي)](../sd/README.md) | `sd` | ~35 ਮਿਲੀਅਨ | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 53 | ਪਾਕਿਸਤਾਨ, ਭਾਰਤ | **▶ ਪੰਜਾਬੀ** | `pa` | ~120 ਮਿਲੀਅਨ | 1189 / 31 104 | [`pabible.xml`](./pabible.xml) | Punjabi IRV |
| 54 | ਪੇਰੂ, ਬੋਲੀਵੀਆ, ਇਕਵੇਡੋਰ | [ਕਕੇਸ਼ੁਆ (Runasimi)](../qu/README.md) | `qu` | ~8 ਮਿਲੀਅਨ | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 55 | ਪੈਰਾਗਵੇ, ਅਰਜਨਟੀਨਾ | [ਗੁਆਰਾਨੀ (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 ਮਿਲੀਅਨ | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 56 | ਪੋਲੈਂਡ | [ਪੋਲੈਂਡੀ (Polski)](../pl/README.md) | `pl` | ~40 ਮਿਲੀਅਨ | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 57 | ਫ਼ਰਾਂਸ, ਬੈਲਜੀਅਮ, ਸਵਿਟਜ਼ਰਲੈਂਡ, ਕੈਨੇਡਾ | [ਫਰਾਂਸੀਸੀ (Français)](../fr/README.md) | `fr` | ~310 ਮਿਲੀਅਨ | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 58 | ਫਿਨਲੈਂਡ | [ਫਿਨਿਸ਼ (Suomi)](../fi/README.md) | `fi` | ~5.5 ਮਿਲੀਅਨ | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 59 | ਫਿਲੀਪੀਨਜ | [ਸੀਬੂਆਨੋ (Cebuano)](../ceb/README.md) | `ceb` | ~25 ਮਿਲੀਅਨ | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 60 | ਫਿਲੀਪੀਨਜ | [ਫਿਲੀਪਿਨੋ (Tagalog)](../tl/README.md) | `tl` | ~83 ਮਿਲੀਅਨ | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 61 | ਬੁਲਗਾਰੀਆ | [ਬੁਲਗਾਰੀਆਈ (Български)](../bg/README.md) | `bg` | ~8 ਮਿਲੀਅਨ | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 62 | ਬੇਲਾਰੂਸ | [ਬੇਲਾਰੂਸੀ (Беларуская)](../be/README.md) | `be` | ~6 ਮਿਲੀਅਨ | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 63 | ਬੋਸਨੀਆ ਅਤੇ ਹਰਜ਼ੇਗੋਵੀਨਾ | [ਬੋਸਨੀਆਈ (Bosanski)](../bs/README.md) | `bs` | ~2.5 ਮਿਲੀਅਨ | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 64 | ਬ੍ਰਾਜ਼ੀਲ, ਪੁਰਤਗਾਲ, ਅੰਗੋਲਾ, ਮੋਜ਼ਾਮਬੀਕ | [ਪੁਰਤਗਾਲੀ (Português)](../pt/README.md) | `pt` | ~265 ਮਿਲੀਅਨ | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 65 | ਬੰਗਲਾਦੇਸ਼, ਭਾਰਤ | [ਬੰਗਾਲੀ (বাংলা)](../bn/README.md) | `bn` | ~270 ਮਿਲੀਅਨ | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 66 | ਮਲੇਸ਼ੀਆ, ਬਰੂਨੇਈ, ਸਿੰਗਾਪੁਰ | [ਮਲਯ (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 ਮਿਲੀਅਨ | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 67 | ਮਾਲਟਾ | [ਮਾਲਟੀਜ਼ (Malti)](../mt/README.md) | `mt` | ~0.5 ਮਿਲੀਅਨ | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 68 | ਮਿਆਂਮਾਰ (ਬਰਮਾ) | [ਬਰਮੀ (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 ਮਿਲੀਅਨ | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 69 | ਮਿਸਰ, ਸਾਊਦੀ ਅਰਬ, ਇਰਾਕ, ਮੋਰੱਕੋ | [ਅਰਬੀ (العربية)](../ara/README.md) | `ara` | ~380 ਮਿਲੀਅਨ | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 70 | ਮੈਡਾਗਾਸਕਰ | [ਮਾਲਾਗੈਸੀ (Malagasy)](../mg/README.md) | `mg` | ~25 ਮਿਲੀਅਨ | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 71 | ਮੰਗੋਲੀਆ, ਚੀਨ | [ਮੰਗੋਲੀ (Монгол)](../mn/README.md) | `mn` | ~6 ਮਿਲੀਅਨ | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 72 | ਯੂਕਰੇਨ | [ਯੂਕਰੇਨੀਆਈ (Українська)](../uk/README.md) | `uk` | ~35 ਮਿਲੀਅਨ | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 73 | ਯੂਨਾਈਟਡ ਕਿੰਗਡਮ | [ਵੈਲਸ਼ (Cymraeg)](../cy/README.md) | `cy` | ~0.9 ਮਿਲੀਅਨ | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 74 | ਯੂਨਾਈਟਡ ਕਿੰਗਡਮ | [ਸਕਾਟਿਸ਼ ਗੇਲਿਕ (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 ਮਿਲੀਅਨ | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 75 | ਰਵਾਂਡਾ, ਯੂਗਾਂਡਾ, ਕਾਂਗੋ - ਕਿੰਸ਼ਾਸਾ | [ਕਿਨਿਆਰਵਾਂਡਾ (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 ਮਿਲੀਅਨ | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 76 | ਰੂਸ | [ਬਸ਼ਕੀਰ (Башҡортса)](../ba/README.md) | `ba` | ~1.2 ਮਿਲੀਅਨ | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 77 | ਰੂਸ | [ਚੇਚਨ (Нохчийн)](../ce/README.md) | `ce` | ~1.5 ਮਿਲੀਅਨ | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 78 | ਰੂਸ, ਬੇਲਾਰੂਸ, ਕਜ਼ਾਖਸਤਾਨ | [ਰੂਸੀ (Русский)](../ru/README.md) | `ru` | ~255 ਮਿਲੀਅਨ | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 79 | ਰੂਸ, ਬੇਲਾਰੂਸ, ਯੂਕਰੇਨ, ਸਰਬੀਆ | [ਚਰਚ ਸਲਾਵੀ (Словѣ́ньскъ)](../cu/README.md) | `cu` | ਧਾਰਮਿਕ | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 80 | ਰੂਸ | [ਤਤਾਰ (Татарча)](../tt/README.md) | `tt` | ~5 ਮਿਲੀਅਨ | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 81 | ਰੂਸ | [ਚੁਵਾਸ਼ (Чӑвашла)](../cv/README.md) | `cv` | ~1 ਮਿਲੀਅਨ | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 82 | ਰੋਮਾਨੀਆ, ਮੋਲਡੋਵਾ | [ਰੋਮਾਨੀਆਈ (Română)](../ro/README.md) | `ro` | ~24 ਮਿਲੀਅਨ | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 83 | ਲਾਓਸ | [ਲਾਓ (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 ਮਿਲੀਅਨ | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 84 | ਲਾਤਵੀਆ | [ਲਾਤੀਵੀ (Latviešu)](../lv/README.md) | `lv` | ~1.8 ਮਿਲੀਅਨ | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 85 | ਲਿਥੁਆਨੀਆ | [ਲਿਥੁਆਨੀਅਨ (Lietuvių)](../lt/README.md) | `lt` | ~3 ਮਿਲੀਅਨ | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 86 | ਵੀਅਤਨਾਮ | [ਵੀਅਤਨਾਮੀ (Tiếng Việt)](../vi/README.md) | `vi` | ~86 ਮਿਲੀਅਨ | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 87 | ਵੈਟੀਕਨ ਸਿਟੀ | [ਲਾਤੀਨੀ (Latina)](../la/README.md) | `la` | ਧਾਰਮਿਕ | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 88 | ਸਪੇਨ, ਅੰਡੋਰਾ | [ਕੈਟਾਲਾਨ (Català)](../ca/README.md) | `ca` | ~10 ਮਿਲੀਅਨ | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 89 | ਸਪੇਨ, ਮੈਕਸੀਕੋ, ਅਰਜਨਟੀਨਾ, ਕੋਲੰਬੀਆ | [ਸਪੇਨੀ (Español)](../es/README.md) | `es` | ~560 ਮਿਲੀਅਨ | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 90 | ਸਪੇਨ, ਫ਼ਰਾਂਸ | [ਬਾਸਕ (Euskara)](../eu/README.md) | `eu` | ~0.8 ਮਿਲੀਅਨ | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 91 | ਸਪੇਨ | [ਗੈਲਿਸ਼ਿਅਨ (Galego)](../gl/README.md) | `gl` | ~2.4 ਮਿਲੀਅਨ | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 92 | ਸਰਬੀਆ, ਮੋਂਟੇਨੇਗਰੋ, ਬੋਸਨੀਆ ਅਤੇ ਹਰਜ਼ੇਗੋਵੀਨਾ | [ਸਰਬੀਆਈ (Српски)](../sr/README.md) | `sr` | ~9 ਮਿਲੀਅਨ | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 93 | ਸਲੋਵਾਕੀਆ | [ਸਲੋਵਾਕ (Slovenčina)](../sk/README.md) | `sk` | ~5.4 ਮਿਲੀਅਨ | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 94 | ਸਲੋਵੇਨੀਆ | [ਸਲੋਵੇਨੀਆਈ (Slovenščina)](../sl/README.md) | `sl` | ~2.5 ਮਿਲੀਅਨ | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 95 | ਸਵੀਡਨ, ਫਿਨਲੈਂਡ | [ਸਵੀਡਿਸ਼ (Svenska)](../sv/README.md) | `sv` | ~10.5 ਮਿਲੀਅਨ | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 96 | ਸੀਰੀਆ, ਇਰਾਕ, ਲੈਬਨਾਨ | [ਸੀਰੀਆਈ (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | ਧਾਰਮਿਕ | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 97 | ਸੋਮਾਲੀਆ, ਇਥੋਪੀਆ, ਜ਼ੀਬੂਤੀ | [ਸੋਮਾਲੀ (Soomaali)](../so/README.md) | `so` | ~22 ਮਿਲੀਅਨ | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 98 | ਸ੍ਰੀ ਲੰਕਾ | [ਸਿੰਹਾਲਾ (සිංහල)](../si/README.md) | `si` | ~17 ਮਿਲੀਅਨ | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 99 | ਸੰਯੁਕਤ ਰਾਜ, ਯੂਨਾਈਟਡ ਕਿੰਗਡਮ, ਕੈਨੇਡਾ, ਆਸਟ੍ਰੇਲੀਆ | [ਅੰਗਰੇਜ਼ੀ (English)](../en/README.md) | `en` | ~1 500 ਮਿਲੀਅਨ | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 100 | ਹੈਤੀ | [ਹੈਤੀਆਈ (Kreyòl)](../ht/README.md) | `ht` | ~12 ਮਿਲੀਅਨ | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 101 | ਹੰਗਰੀ | [ਹੰਗਰੀਆਈ (Magyar)](../hu/README.md) | `hu` | ~13 ਮਿਲੀਅਨ | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 102 | ਭਾਰਤ | [ਮਰਾਠੀ (मराठी)](../mr/README.md) | `mr` | ~95 ਮਿਲੀਅਨ | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | ਭਾਰਤ | [ਹਿੰਦੀ (हिन्दी)](../hin/README.md) | `hin` | ~610 ਮਿਲੀਅਨ | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | ਭਾਰਤ | [ਅਸਾਮੀ (অসমীয়া)](../as/README.md) | `as` | ~15 ਮਿਲੀਅਨ | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | ਭਾਰਤ | [ਗੁਜਰਾਤੀ (ગુજરાતી)](../gu/README.md) | `gu` | ~60 ਮਿਲੀਅਨ | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | ਭਾਰਤ | [ਉੜੀਆ (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 ਮਿਲੀਅਨ | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | ਭਾਰਤ, ਸ੍ਰੀ ਲੰਕਾ, ਸਿੰਗਾਪੁਰ | [ਤਮਿਲ (தமிழ்)](../tam/README.md) | `tam` | ~85 ਮਿਲੀਅਨ | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | ਭਾਰਤ | [ਤੇਲਗੂ (తెలుగు)](../te/README.md) | `te` | ~95 ਮਿਲੀਅਨ | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | ਭਾਰਤ | [ਕੰਨੜ (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 ਮਿਲੀਅਨ | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | ਭਾਰਤ | [ਮਲਿਆਲਮ (മലയാളം)](../ml/README.md) | `ml` | ~38 ਮਿਲੀਅਨ | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
