# ବାଇବଲ — ଓଡ଼ିଆ (`or`)

- **ଭାଷା କୋଡ୍**: `or`
- **XML ଫାଇଲ୍**: [`orbible.xml`](./orbible.xml) (12.17 MB)
- **ଦେଶସମୂହ**: ଭାରତ
- **ଭାଷାଭାଷୀ**: ~35 ନିୟୁତ
- **ଅନୁବାଦ**: Odia OV (BSI)
- **ବିଷୟବସ୍ତୁ**: **66 ପୁସ୍ତକ**, **1189 ଅଧ୍ୟାୟ**, **31 102 ପଦ**

## XML ଫର୍ମାଟ୍ (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="or">ବାଇବଲ — Odia OV (BSI)</version>
	</descripion>
	<chapterviews>
		<chapter name="ଅଧ୍ୟାୟ"/>
		<psalom name="ଗୀତସଂହିତା"/>
	</chapterviews>
	<booknames>
		<book name="ଆଦି ପୁସ୍ତକ" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">"ଆରମ୍ଭରେ ପରମେଶ୍ବର ଆକାଶ ଓ ପୃଥିବୀକୁ ସୃଷ୍ଟି କଲେ।"</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("orbible.xml")  # XML ଫାଇଲ୍ ଲୋଡ୍ କରନ୍ତୁ
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # ପୁସ୍ତକ ୧, ଅଧ୍ୟାୟ ୧, ପଦ ୧ ଦେଖାନ୍ତୁ
```

## ବିଶ୍ୱ ମାନଚିତ୍ର (୧୧୦ ଭାଷା)

![ବିଶ୍ୱ ମାନଚିତ୍ର (୧୧୦ ଭାଷା)](../world_coverage_110.svg)

## ପ୍ରକଳ୍ପର ସମସ୍ତ ୧୧୦ ଭାଷା (ଦେଶ ଅନୁଯାୟୀ)

| # | ଦେଶ | ଭାଷା | ଭାଷା କୋଡ୍ | ଭାଷାଭାଷୀ | ଅଧ୍ୟାୟ / ପଦ | XML | ଅନୁବାଦ |
|---:|---|---|---|---:|---:|---|---|
| 1 | ଆଇସଲ୍ୟାଣ୍ଡ | [ଆଇସଲାଣ୍ଡିକ୍ (Íslenska)](../is/README.md) | `is` | ~0.38 ନିୟୁତ | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 2 | ଆଜେରବାଇଜାନ୍ | [ଆଜେରବାଇଜାନି (Azərbaycan)](../az/README.md) | `az` | ~35 ନିୟୁତ | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 3 | ଆନ୍ତର୍ଜାତୀୟ | [ଏସ୍ପାରେଣ୍ଟୋ (Esperanto)](../eo/README.md) | `eo` | ~2 ନିୟୁତ | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 4 | ଆଫଗାନିସ୍ତାନ୍, ପାକିସ୍ତାନ | [ପାସ୍ତୋ (پښتو)](../ps/README.md) | `ps` | ~55 ନିୟୁତ | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 5 | ଆର୍ମେନିଆ | [ଆର୍ମେନିଆନ୍ (Հայերեն)](../hy/README.md) | `hy` | ~6 ନିୟୁତ | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 6 | ଆଲବାନିଆ, କୋସୋଭୋ | [ଆଲବାନିଆନ୍ (Shqip)](../sq/README.md) | `sq` | ~7.5 ନିୟୁତ | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 7 | ଆୟରଲ୍ୟାଣ୍ଡ | [ଇରିସ୍ (Gaeilge)](../ga/README.md) | `ga` | ~1.8 ନିୟୁତ | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 8 | ଇଜିପ୍ଟ, ସାଉଦି ଆରବିଆ, ଇରାକ୍, ମୋରୋକ୍କୋ | [ଆରବିକ୍ (العربية)](../ara/README.md) | `ara` | ~380 ନିୟୁତ | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 9 | ଇଟାଲୀ, ସ୍ୱିଜରଲ୍ୟାଣ୍ଡ | [ଇଟାଲୀୟ (Italiano)](../it/README.md) | `it` | ~68 ନିୟୁତ | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 10 | ଇଣ୍ଡୋନେସିଆ | [ଇଣ୍ଡୋନେସୀୟ (Bahasa Indonesia)](../id/README.md) | `id` | ~200 ନିୟୁତ | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 11 | ଇଣ୍ଡୋନେସିଆ | [ଜାଭାନୀଜ୍ (Basa Jawa)](../jv/README.md) | `jv` | ~80 ନିୟୁତ | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 12 | ଇଣ୍ଡୋନେସିଆ | [ସୁଦାନୀଜ୍ (Basa Sunda)](../su/README.md) | `su` | ~42 ନିୟୁତ | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 13 | ଇଥିଓପିଆ, କେନିୟା | [ଓରୋମୋ (Afaan Oromoo)](../om/README.md) | `om` | ~40 ନିୟୁତ | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 14 | ଇଥିଓପିଆ | [ଆମହାରକି (አማርኛ)](../am/README.md) | `am` | ~57 ନିୟୁତ | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 15 | ଇରାନ, ଆଫଗାନିସ୍ତାନ୍ | [ପର୍ସିଆନ୍ (فارسی)](../fa/README.md) | `fa` | ~110 ନିୟୁତ | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 16 | ଇରିଟ୍ରିୟା, ଇଥିଓପିଆ | [ଟ୍ରିଗିନିଆ (ትግርኛ)](../ti/README.md) | `ti` | ~9 ନିୟୁତ | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 17 | ଇସ୍ରାଏଲ୍ | [ହେବ୍ର୍ୟୁ (עברית)](../heb/README.md) | `heb` | ~9.5 ନିୟୁତ | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 18 | ଉଜବେକିସ୍ତାନ, ଆଫଗାନିସ୍ତାନ୍ | [ଉଜବେକ୍ (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 ନିୟୁତ | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 19 | ଉତ୍ତର ମାସେଡୋନିଆ | [ମାସେଡୋନିଆନ୍ (Македонски)](../mk/README.md) | `mk` | ~2 ନିୟୁତ | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 20 | ଏସ୍ତୋନିଆ | [ଏସ୍ତୋନିଆନ୍ (Eesti)](../et/README.md) | `et` | ~1.1 ନିୟୁତ | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 21 | କଙ୍ଗୋ (ଡିଆରସି), କଙ୍ଗୋ-ବ୍ରାଜିଭିଲ୍ଲେ | [ଲିଙ୍ଗାଲା (Lingála)](../ln/README.md) | `ln` | ~40 ନିୟୁତ | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 22 | କାଜାକାସ୍ତାନ | [କାଜାକ୍ (Қазақша)](../kk/README.md) | `kk` | ~16 ନିୟୁତ | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 23 | କାମ୍ବୋଡିଆ | [ଖାମେର୍ (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 ନିୟୁତ | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 24 | କିର୍ଗିଜିସ୍ତାନ | [କୀରଗୀଜ୍ (Кыргызча)](../ky/README.md) | `ky` | ~5 ନିୟୁତ | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 25 | କ୍ରୋଏସିଆ, ବୋସନିଆ ଏବଂ ହର୍ଜଗୋଭିନା | [କ୍ରୋଆଟିଆନ୍ (Hrvatski)](../hr/README.md) | `hr` | ~5.5 ନିୟୁତ | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 26 | ଗ୍ରୀସ୍, ସାଇପ୍ରସ୍ | [ଗ୍ରୀକ୍ (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 ନିୟୁତ | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 27 | ଚିନ୍, କାଜାକାସ୍ତାନ | [ୟୁଘୁର୍ (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 ନିୟୁତ | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 28 | ଚିନ୍, ତାଇୱାନ, ସିଙ୍ଗାପୁର୍ | [ଚାଇନିଜ୍‌ (中文)](../zh/README.md) | `zh` | ~1 140 ନିୟୁତ | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 29 | ଚେଚିଆ | [ଚେକ୍ (Čeština)](../cs/README.md) | `cs` | ~10.7 ନିୟୁତ | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 30 | ଜର୍ଜିଆ | [ଜର୍ଜିୟ (ქართული)](../ka/README.md) | `ka` | ~4 ନିୟୁତ | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 31 | ଜର୍ମାନୀ, ଅଷ୍ଟ୍ରିଆ, ସ୍ୱିଜରଲ୍ୟାଣ୍ଡ | [ଜର୍ମାନ (Deutsch)](../de/README.md) | `de` | ~130 ନିୟୁତ | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 32 | ଜାପାନ | [ଜାପାନୀ (日本語)](../jap/README.md) | `jap` | ~125 ନିୟୁତ | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 33 | ଜିମ୍ବାୱେ, ମୋଜାମ୍ବିକ୍‌ | [ଶୋନା (chiShona)](../sn/README.md) | `sn` | ~14 ନିୟୁତ | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 34 | ଡେନମାର୍କ, ଗ୍ରୀନଲ୍ୟାଣ୍ଡ | [ଡାନ୍ନିସ୍ (Dansk)](../da/README.md) | `da` | ~6 ନିୟୁତ | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 35 | ତାଜିକିସ୍ଥାନ୍ | [ତାଜିକ୍ (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 ନିୟୁତ | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 36 | ତାଞ୍ଜାନିଆ, କେନିୟା, ଉଗାଣ୍ଡା, କଙ୍ଗୋ (ଡିଆରସି) | [ସ୍ୱାହିଲ୍ (Kiswahili)](../sw/README.md) | `sw` | ~100 ନିୟୁତ | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 37 | ତୁର୍କମେନିସ୍ତାନ | [ତୁର୍କମେନ୍ (Türkmençe)](../tk/README.md) | `tk` | ~7 ନିୟୁତ | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 38 | ତୁର୍କୀ, ଇରାକ୍, ଇରାନ, ସିରିଆ | [କୁର୍ଦ୍ଦିଶ୍ (Kurdî)](../ku/README.md) | `ku` | ~30 ନିୟୁତ | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 39 | ତୁର୍କୀ, ସାଇପ୍ରସ୍ | [ତୁର୍କିସ୍ (Türkçe)](../tr/README.md) | `tr` | ~88 ନିୟୁତ | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 40 | ଥାଇଲ୍ୟାଣ୍ଡ | [ଥାଇ (ไทย)](../th/README.md) | `th` | ~61 ନିୟୁତ | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 41 | ଦକ୍ଷିଣ ଆଫ୍ରିକା, ନାମିବିଆ | [ଆଫ୍ରିକୀୟ (Afrikaans)](../af/README.md) | `af` | ~17 ନିୟୁତ | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 42 | ଦକ୍ଷିଣ ଆଫ୍ରିକା | [ଖୋସା (isiXhosa)](../xh/README.md) | `xh` | ~20 ନିୟୁତ | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 43 | ଦକ୍ଷିଣ ଆଫ୍ରିକା | [ଜୁଲୁ (isiZulu)](../zu/README.md) | `zu` | ~28 ନିୟୁତ | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 44 | ଦକ୍ଷିଣ କୋରିଆ, ଉତ୍ତର କୋରିଆ | [କୋରିଆନ୍ (한국어)](../ko/README.md) | `ko` | ~82 ନିୟୁତ | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 45 | ନରୱେ | [ନରୱେଜିଆନ୍ (Norsk)](../no/README.md) | `no` | ~5.5 ନିୟୁତ | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 46 | ନାଇଜେରିଆ, ନାଇଜର, ଘାନା | [ହୌସା (Hausa)](../ha/README.md) | `ha` | ~75 ନିୟୁତ | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 47 | ନାଇଜେରିଆ | [ଇଗବୋ (Igbo)](../ig/README.md) | `ig` | ~30 ନିୟୁତ | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 48 | ନାଇଜେରିଆ, ବେନିନ୍, ଟୋଗୋ | [ୟୋରୁବା (Yorùbá)](../yo/README.md) | `yo` | ~45 ନିୟୁତ | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 49 | ନେଦରଲ୍ୟାଣ୍ଡ, ବେଲଜିୟମ୍, ସୁରିନାମ | [ଡଚ୍ (Nederlands)](../du/README.md) | `du` | ~25 ନିୟୁତ | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 50 | ନେପାଳ, ଭାରତ, ଭୁଟାନ | [ନେପାଳୀ (नेपाली)](../ne/README.md) | `ne` | ~25 ନିୟୁତ | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 51 | ନ୍ୟୁଜିଲାଣ୍ଡ | [ମାଓରୀ (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 ନିୟୁତ | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 52 | ପାକିସ୍ତାନ, ଭାରତ | [ଉର୍ଦ୍ଦୁ (اردو)](../ur/README.md) | `ur` | ~230 ନିୟୁତ | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 53 | ପାକିସ୍ତାନ, ଭାରତ | [ସିନ୍ଧୀ (سنڌي)](../sd/README.md) | `sd` | ~35 ନିୟୁତ | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 54 | ପାକିସ୍ତାନ, ଭାରତ | [ପଞ୍ଜାବୀ (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 ନିୟୁତ | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 55 | ପାରାଗୁଏ, ଆର୍ଜେଣ୍ଟିନା | [ଗୁଆରାନୀ (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 ନିୟୁତ | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 56 | ପେରୁ, ବୋଲଭିଆ, ଇକ୍ୱାଡୋର୍ | [କ୍ୱେଚୁଆ (Runasimi)](../qu/README.md) | `qu` | ~8 ନିୟୁତ | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 57 | ପୋଲାଣ୍ଡ | [ପୋଲିଶ୍ (Polski)](../pl/README.md) | `pl` | ~40 ନିୟୁତ | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 58 | ଫିନଲ୍ୟାଣ୍ଡ | [ଫିନ୍ନିସ୍ (Suomi)](../fi/README.md) | `fi` | ~5.5 ନିୟୁତ | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 59 | ଫିଲିପାଇନସ୍ | [ସୀବୁଆନୋ (Cebuano)](../ceb/README.md) | `ceb` | ~25 ନିୟୁତ | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 60 | ଫିଲିପାଇନସ୍ | [ଫିଲିପିନୋ (Tagalog)](../tl/README.md) | `tl` | ~83 ନିୟୁତ | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 61 | ଫ୍ରାନ୍ସ, ବେଲଜିୟମ୍, ସ୍ୱିଜରଲ୍ୟାଣ୍ଡ, କାନାଡା | [ଫରାସୀ (Français)](../fr/README.md) | `fr` | ~310 ନିୟୁତ | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 62 | ବାଂଲାଦେଶ, ଭାରତ | [ବଙ୍ଗଳା (বাংলা)](../bn/README.md) | `bn` | ~270 ନିୟୁତ | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 63 | ବୁଲଗେରିଆ | [ବୁଲଗେରିଆନ୍ (Български)](../bg/README.md) | `bg` | ~8 ନିୟୁତ | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 64 | ବେଲାରୁଷ୍ | [ବେଲାରୁଷିଆନ୍ (Беларуская)](../be/README.md) | `be` | ~6 ନିୟୁତ | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 65 | ବୋସନିଆ ଏବଂ ହର୍ଜଗୋଭିନା | [ବୋସନିଆନ୍ (Bosanski)](../bs/README.md) | `bs` | ~2.5 ନିୟୁତ | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 66 | ବ୍ରାଜିଲ୍, ପର୍ତ୍ତୁଗାଲ୍, ଆଙ୍ଗୋଲା, ମୋଜାମ୍ବିକ୍‌ | [ପର୍ତ୍ତୁଗୀଜ୍‌ (Português)](../pt/README.md) | `pt` | ~265 ନିୟୁତ | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 67 | ଭାଟିକାନ୍ ସିଟି | [ଲାଟିନ୍ (Latina)](../la/README.md) | `la` | ଧାର୍ମିକ | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 68 | ଭିଏତନାମ୍ | [ଭିଏତନାମିଜ୍ (Tiếng Việt)](../vi/README.md) | `vi` | ~86 ନିୟୁତ | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 69 | ମଙ୍ଗୋଲିଆ, ଚିନ୍ | [ମଙ୍ଗୋଳିୟ (Монгол)](../mn/README.md) | `mn` | ~6 ନିୟୁତ | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 70 | ମାଡାଗାସ୍କର୍ | [ମାଲାଗାସୀ (Malagasy)](../mg/README.md) | `mg` | ~25 ନିୟୁତ | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 71 | ମାଲେସିଆ, ବ୍ରୁନେଇ, ସିଙ୍ଗାପୁର୍ | [ମାଲୟ (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 ନିୟୁତ | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 72 | ମାଲ୍ଟା | [ମାଲଟୀଜ୍ (Malti)](../mt/README.md) | `mt` | ~0.5 ନିୟୁତ | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 73 | ମିଆଁମାର | [ବର୍ମୀଜ୍ (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 ନିୟୁତ | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 74 | ଯୁକ୍ତ ରାଷ୍ଟ୍ର, ଯୁକ୍ତରାଜ୍ୟ, କାନାଡା, ଅଷ୍ଟ୍ରେଲିଆ | [ଇଂରାଜୀ (English)](../en/README.md) | `en` | ~1 500 ନିୟୁତ | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 75 | ଯୁକ୍ତରାଜ୍ୟ | [ୱେଲ୍ସ (Cymraeg)](../cy/README.md) | `cy` | ~0.9 ନିୟୁତ | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 76 | ଯୁକ୍ତରାଜ୍ୟ | [ସ୍କଟିସ୍ ଗାଏଲିକ୍ (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 ନିୟୁତ | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 77 | ରାୱାଣ୍ଡା, ଉଗାଣ୍ଡା, କଙ୍ଗୋ (ଡିଆରସି) | [କିନ୍ୟାରୱାଣ୍ଡା (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 ନିୟୁତ | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 78 | ରୁଷିଆ | [ବାଶକିର୍ (Башҡортса)](../ba/README.md) | `ba` | ~1.2 ନିୟୁତ | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 79 | ରୁଷିଆ | [ଚେଚନ୍ (Нохчийн)](../ce/README.md) | `ce` | ~1.5 ନିୟୁତ | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 80 | ରୁଷିଆ, ବେଲାରୁଷ୍, କାଜାକାସ୍ତାନ | [ରୁଷିୟ (Русский)](../ru/README.md) | `ru` | ~255 ନିୟୁତ | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 81 | ରୁଷିଆ, ବେଲାରୁଷ୍, ୟୁକ୍ରେନ୍, ସର୍ବିଆ | [ଚର୍ଚ୍ଚ ସ୍ଲାଭିକ୍ (Словѣ́ньскъ)](../cu/README.md) | `cu` | ଧାର୍ମିକ | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 82 | ରୁଷିଆ | [ତାତାର୍ (Татарча)](../tt/README.md) | `tt` | ~5 ନିୟୁତ | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 83 | ରୁଷିଆ | [ଚୁଭାଶ୍ (Чӑвашла)](../cv/README.md) | `cv` | ~1 ନିୟୁତ | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 84 | ରୋମାନିଆ, ମୋଲଡୋଭା | [ରୋମାନିଆନ୍ (Română)](../ro/README.md) | `ro` | ~24 ନିୟୁତ | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 85 | ଲାଓସ୍ | [ଲାଓ (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 ନିୟୁତ | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 86 | ଲାଟଭିଆ | [ଲାଟଭିଆନ୍ (Latviešu)](../lv/README.md) | `lv` | ~1.8 ନିୟୁତ | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 87 | ଲିଥୁଆନିଆ | [ଲିଥୁଆନିଆନ୍ (Lietuvių)](../lt/README.md) | `lt` | ~3 ନିୟୁତ | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 88 | ଶ୍ରୀଲଙ୍କା | [ସିଂହଳ (සිංහල)](../si/README.md) | `si` | ~17 ନିୟୁତ | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 89 | ସର୍ବିଆ, ମଣ୍ଟେନିଗ୍ରୋ, ବୋସନିଆ ଏବଂ ହର୍ଜଗୋଭିନା | [ସର୍ବିୟ (Српски)](../sr/README.md) | `sr` | ~9 ନିୟୁତ | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 90 | ସିରିଆ, ଇରାକ୍, ଲେବାନନ୍ | [ସିରିକ୍ (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | ଧାର୍ମିକ | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 91 | ସୋମାଲିଆ, ଇଥିଓପିଆ, ଜିବୋଟି | [ସୋମାଲିଆ (Soomaali)](../so/README.md) | `so` | ~22 ନିୟୁତ | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 92 | ସ୍ପେନ୍, ଆଣ୍ଡୋରା | [କାଟାଲାନ୍ (Català)](../ca/README.md) | `ca` | ~10 ନିୟୁତ | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 93 | ସ୍ପେନ୍, ମେକ୍ସିକୋ, ଆର୍ଜେଣ୍ଟିନା, କୋଲମ୍ବିଆ | [ସ୍ପେନିୟ (Español)](../es/README.md) | `es` | ~560 ନିୟୁତ | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 94 | ସ୍ପେନ୍, ଫ୍ରାନ୍ସ | [ବାସ୍କ୍ୱି (Euskara)](../eu/README.md) | `eu` | ~0.8 ନିୟୁତ | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 95 | ସ୍ପେନ୍ | [ଗାଲସିଆନ୍ (Galego)](../gl/README.md) | `gl` | ~2.4 ନିୟୁତ | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 96 | ସ୍ଲୋଭାକିଆ | [ସ୍ଲୋଭାକ୍ (Slovenčina)](../sk/README.md) | `sk` | ~5.4 ନିୟୁତ | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 97 | ସ୍ଲୋଭେନିଆ | [ସ୍ଲୋଭେନିଆନ୍ (Slovenščina)](../sl/README.md) | `sl` | ~2.5 ନିୟୁତ | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 98 | ସ୍ୱେଡେନ୍, ଫିନଲ୍ୟାଣ୍ଡ | [ସ୍ୱେଡିସ୍ (Svenska)](../sv/README.md) | `sv` | ~10.5 ନିୟୁତ | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 99 | ହଙ୍ଗେରୀ | [ହଙ୍ଗେରୀୟ (Magyar)](../hu/README.md) | `hu` | ~13 ନିୟୁତ | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 100 | ହାଇତି | [ହୈତାୟିନ୍ (Kreyòl)](../ht/README.md) | `ht` | ~12 ନିୟୁତ | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 101 | ୟୁକ୍ରେନ୍ | [ୟୁକ୍ରାନିଆନ୍ (Українська)](../uk/README.md) | `uk` | ~35 ନିୟୁତ | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 102 | ଭାରତ | [ମରାଠୀ (मराठी)](../mr/README.md) | `mr` | ~95 ନିୟୁତ | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | ଭାରତ | [ହିନ୍ଦୀ (हिन्दी)](../hin/README.md) | `hin` | ~610 ନିୟୁତ | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | ଭାରତ | [ଆସାମୀୟ (অসমীয়া)](../as/README.md) | `as` | ~15 ନିୟୁତ | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | ଭାରତ | [ଗୁଜୁରାଟୀ (ગુજરાતી)](../gu/README.md) | `gu` | ~60 ନିୟୁତ | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | ଭାରତ | **▶ ଓଡ଼ିଆ** | `or` | ~35 ନିୟୁତ | 1189 / 31 102 | [`orbible.xml`](./orbible.xml) | Odia OV (BSI) |
| 107 | ଭାରତ, ଶ୍ରୀଲଙ୍କା, ସିଙ୍ଗାପୁର୍ | [ତାମିଲ୍ (தமிழ்)](../tam/README.md) | `tam` | ~85 ନିୟୁତ | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | ଭାରତ | [ତେଲୁଗୁ (తెలుగు)](../te/README.md) | `te` | ~95 ନିୟୁତ | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | ଭାରତ | [କନ୍ନଡ (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 ନିୟୁତ | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | ଭାରତ | [ମାଲାୟଲମ୍ (മലയാളം)](../ml/README.md) | `ml` | ~38 ନିୟୁତ | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
