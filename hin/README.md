# बाइबिल — हिन्दी (`hin`)

- **भाषा कोड**: `hin`
- **XML फ़ाइल**: [`hinbible.xml`](./hinbible.xml) (9.94 MB)
- **देश**: भारत
- **बोलने वाले**: ~610 मिलियन
- **अनुवाद**: Hindi OV (BSI)
- **विवरण**: **66 पुस्तकें**, **1189 अध्याय**, **31 066 पद**

## XML प्रारूप (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="hin">बाइबिल — Hindi OV (BSI)</version>
	</descripion>
	<chapterviews>
		<chapter name="अध्याय"/>
		<psalom name="भजन संहिता"/>
	</chapterviews>
	<booknames>
		<book name="उत्पत्ति" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">आदि में परमेश्वर ने आकाश और पृथ्वी की सृष्टि की।</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("hinbible.xml")  # XML फ़ाइल लोड करें
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # पुस्तक 1, अध्याय 1, पद 1 प्रदर्शित करें
```

## विश्व कवरेज मानचित्र (110 भाषाएँ)

![विश्व कवरेज मानचित्र (110 भाषाएँ)](../world_coverage_110.svg)

## परियोजना की सभी 110 भाषाएँ (देश के अनुसार)

| # | देश | भाषा | भाषा कोड | बोलने वाले | अध्याय / पद | XML | अनुवाद |
|---:|---|---|---|---:|---:|---|---|
| 1 | अंतर्राष्ट्रीय | [एस्पेरेंतो (Esperanto)](../eo/README.md) | `eo` | ~2 मिलियन | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 2 | अज़रबैजान | [अज़रबैजानी (Azərbaycan)](../az/README.md) | `az` | ~35 मिलियन | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 3 | अफ़गानिस्तान, पाकिस्तान | [पश्तो (پښتو)](../ps/README.md) | `ps` | ~55 मिलियन | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 4 | अल्बानिया, कोसोवो | [अल्बानियाई (Shqip)](../sq/README.md) | `sq` | ~7.5 मिलियन | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 5 | आइसलैंड | [आइसलैंडिक (Íslenska)](../is/README.md) | `is` | ~0.38 मिलियन | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 6 | आयरलैंड | [आयरिश (Gaeilge)](../ga/README.md) | `ga` | ~1.8 मिलियन | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 7 | आर्मेनिया | [आर्मेनियाई (Հայերեն)](../hy/README.md) | `hy` | ~6 मिलियन | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 8 | इंडोनेशिया | [इंडोनेशियाई (Bahasa Indonesia)](../id/README.md) | `id` | ~200 मिलियन | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 9 | इंडोनेशिया | [जावानीज़ (Basa Jawa)](../jv/README.md) | `jv` | ~80 मिलियन | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 10 | इंडोनेशिया | [सुंडानी (Basa Sunda)](../su/README.md) | `su` | ~42 मिलियन | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 11 | इज़राइल | [हिब्रू (עברית)](../heb/README.md) | `heb` | ~9.5 मिलियन | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 12 | इटली, स्विट्ज़रलैंड | [इतालवी (Italiano)](../it/README.md) | `it` | ~68 मिलियन | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 13 | इथियोपिया, केन्या | [ओरोमो (Afaan Oromoo)](../om/README.md) | `om` | ~40 मिलियन | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 14 | इथियोपिया | [अम्हेरी (አማርኛ)](../am/README.md) | `am` | ~57 मिलियन | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 15 | इरिट्रिया, इथियोपिया | [तिग्रीन्या (ትግርኛ)](../ti/README.md) | `ti` | ~9 मिलियन | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 16 | ईरान, अफ़गानिस्तान | [फ़ारसी (فارسی)](../fa/README.md) | `fa` | ~110 मिलियन | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 17 | उज़्बेकिस्तान, अफ़गानिस्तान | [उज़्बेक (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 मिलियन | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 18 | उत्तरी मकदूनिया | [मकदूनियाई (Македонски)](../mk/README.md) | `mk` | ~2 मिलियन | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 19 | एस्टोनिया | [एस्टोनियाई (Eesti)](../et/README.md) | `et` | ~1.1 मिलियन | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 20 | कंबोडिया | [खमेर (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 मिलियन | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 21 | कज़ाखस्तान | [कज़ाख़ (Қазақша)](../kk/README.md) | `kk` | ~16 मिलियन | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 22 | कांगो - किंशासा, कांगो – ब्राज़ाविल | [लिंगाला (Lingála)](../ln/README.md) | `ln` | ~40 मिलियन | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 23 | किर्गिज़स्तान | [किर्गीज़ (Кыргызча)](../ky/README.md) | `ky` | ~5 मिलियन | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 24 | क्रोएशिया, बोस्निया और हर्ज़ेगोविना | [क्रोएशियाई (Hrvatski)](../hr/README.md) | `hr` | ~5.5 मिलियन | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 25 | चीन, कज़ाखस्तान | [उइगर (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 मिलियन | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 26 | चीन, ताइवान, सिंगापुर | [चीनी (中文)](../zh/README.md) | `zh` | ~1 140 मिलियन | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 27 | चेकिया | [चेक (Čeština)](../cs/README.md) | `cs` | ~10.7 मिलियन | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 28 | जर्मनी, ऑस्ट्रिया, स्विट्ज़रलैंड | [जर्मन (Deutsch)](../de/README.md) | `de` | ~130 मिलियन | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 29 | ज़िम्बाब्वे, मोज़ांबिक | [शोणा (chiShona)](../sn/README.md) | `sn` | ~14 मिलियन | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 30 | जापान | [जापानी (日本語)](../jap/README.md) | `jap` | ~125 मिलियन | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 31 | जॉर्जिया | [जॉर्जियाई (ქართული)](../ka/README.md) | `ka` | ~4 मिलियन | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 32 | डेनमार्क, ग्रीनलैंड | [डेनिश (Dansk)](../da/README.md) | `da` | ~6 मिलियन | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 33 | तंज़ानिया, केन्या, युगांडा, कांगो - किंशासा | [स्वाहिली (Kiswahili)](../sw/README.md) | `sw` | ~100 मिलियन | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 34 | ताज़िकिस्तान | [ताजिक (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 मिलियन | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 35 | तुर्कमेनिस्तान | [तुर्कमेन (Türkmençe)](../tk/README.md) | `tk` | ~7 मिलियन | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 36 | तुर्की, इराक, ईरान, सीरिया | [कुर्दिश (Kurdî)](../ku/README.md) | `ku` | ~30 मिलियन | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 37 | तुर्की, साइप्रस | [तुर्की (Türkçe)](../tr/README.md) | `tr` | ~88 मिलियन | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 38 | थाईलैंड | [थाई (ไทย)](../th/README.md) | `th` | ~61 मिलियन | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 39 | दक्षिण अफ़्रीका, नामीबिया | [अफ़्रीकी (Afrikaans)](../af/README.md) | `af` | ~17 मिलियन | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 40 | दक्षिण अफ़्रीका | [ख़ोसा (isiXhosa)](../xh/README.md) | `xh` | ~20 मिलियन | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 41 | दक्षिण अफ़्रीका | [ज़ुलू (isiZulu)](../zu/README.md) | `zu` | ~28 मिलियन | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 42 | दक्षिण कोरिया, उत्तर कोरिया | [कोरियाई (한국어)](../ko/README.md) | `ko` | ~82 मिलियन | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 43 | नाइजीरिया, नाइजर, घाना | [हौसा (Hausa)](../ha/README.md) | `ha` | ~75 मिलियन | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 44 | नाइजीरिया | [ईग्बो (Igbo)](../ig/README.md) | `ig` | ~30 मिलियन | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 45 | नाइजीरिया, बेनिन, टोगो | [योरूबा (Yorùbá)](../yo/README.md) | `yo` | ~45 मिलियन | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 46 | नीदरलैंड, बेल्जियम, सूरीनाम | [डच (Nederlands)](../du/README.md) | `du` | ~25 मिलियन | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 47 | नेपाल, भारत, भूटान | [नेपाली](../ne/README.md) | `ne` | ~25 मिलियन | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 48 | नॉर्वे | [नॉर्वेजियाई (Norsk)](../no/README.md) | `no` | ~5.5 मिलियन | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 49 | न्यूज़ीलैंड | [माओरी (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 मिलियन | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 50 | पराग्वे, अर्जेंटीना | [गुआरानी (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 मिलियन | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 51 | पाकिस्तान, भारत | [उर्दू (اردو)](../ur/README.md) | `ur` | ~230 मिलियन | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 52 | पाकिस्तान, भारत | [सिंधी (سنڌي)](../sd/README.md) | `sd` | ~35 मिलियन | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 53 | पाकिस्तान, भारत | [पंजाबी (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 मिलियन | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 54 | पेरू, बोलीविया, इक्वाडोर | [क्वेचुआ (Runasimi)](../qu/README.md) | `qu` | ~8 मिलियन | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 55 | पोलैंड | [पोलिश (Polski)](../pl/README.md) | `pl` | ~40 मिलियन | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 56 | फ़िनलैंड | [फ़िनिश (Suomi)](../fi/README.md) | `fi` | ~5.5 मिलियन | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 57 | फ़िलिपींस | [सिबुआनो (Cebuano)](../ceb/README.md) | `ceb` | ~25 मिलियन | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 58 | फ़िलिपींस | [फ़िलिपीनो (Tagalog)](../tl/README.md) | `tl` | ~83 मिलियन | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 59 | फ़्रांस, बेल्जियम, स्विट्ज़रलैंड, कनाडा | [फ़्रेंच (Français)](../fr/README.md) | `fr` | ~310 मिलियन | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 60 | बांग्लादेश, भारत | [बंगाली (বাংলা)](../bn/README.md) | `bn` | ~270 मिलियन | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 61 | बुल्गारिया | [बुल्गारियाई (Български)](../bg/README.md) | `bg` | ~8 मिलियन | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 62 | बेलारूस | [बेलारूसी (Беларуская)](../be/README.md) | `be` | ~6 मिलियन | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 63 | बोस्निया और हर्ज़ेगोविना | [बोस्नियाई (Bosanski)](../bs/README.md) | `bs` | ~2.5 मिलियन | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 64 | ब्राज़ील, पुर्तगाल, अंगोला, मोज़ांबिक | [पुर्तगाली (Português)](../pt/README.md) | `pt` | ~265 मिलियन | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 65 | मंगोलिया, चीन | [मंगोलियाई (Монгол)](../mn/README.md) | `mn` | ~6 मिलियन | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 66 | मलेशिया, ब्रूनेई, सिंगापुर | [मलय (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 मिलियन | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 67 | माल्टा | [माल्टीज़ (Malti)](../mt/README.md) | `mt` | ~0.5 मिलियन | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 68 | मिस्र, सऊदी अरब, इराक, मोरक्को | [अरबी (العربية)](../ara/README.md) | `ara` | ~380 मिलियन | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 69 | मेडागास्कर | [मालागासी (Malagasy)](../mg/README.md) | `mg` | ~25 मिलियन | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 70 | म्यांमार (बर्मा) | [बर्मीज़ (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 मिलियन | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 71 | यूक्रेन | [यूक्रेनियाई (Українська)](../uk/README.md) | `uk` | ~35 मिलियन | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 72 | यूनाइटेड किंगडम | [वेल्श (Cymraeg)](../cy/README.md) | `cy` | ~0.9 मिलियन | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 73 | यूनाइटेड किंगडम | [स्कॉटिश गाएलिक (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 मिलियन | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 74 | यूनान, साइप्रस | [यूनानी (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 मिलियन | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 75 | रवांडा, युगांडा, कांगो - किंशासा | [किन्यारवांडा (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 मिलियन | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 76 | रूस | [बशख़िर (Башҡортса)](../ba/README.md) | `ba` | ~1.2 मिलियन | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 77 | रूस | [चेचन (Нохчийн)](../ce/README.md) | `ce` | ~1.5 मिलियन | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 78 | रूस, बेलारूस, कज़ाखस्तान | [रूसी (Русский)](../ru/README.md) | `ru` | ~255 मिलियन | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 79 | रूस, बेलारूस, यूक्रेन, सर्बिया | [चर्च साल्विक (Словѣ́ньскъ)](../cu/README.md) | `cu` | धार्मिक | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 80 | रूस | [तातार (Татарча)](../tt/README.md) | `tt` | ~5 मिलियन | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 81 | रूस | [चूवाश (Чӑвашла)](../cv/README.md) | `cv` | ~1 मिलियन | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 82 | रोमानिया, मॉल्डोवा | [रोमानियाई (Română)](../ro/README.md) | `ro` | ~24 मिलियन | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 83 | लाओस | [लाओ (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 मिलियन | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 84 | लातविया | [लातवियाई (Latviešu)](../lv/README.md) | `lv` | ~1.8 मिलियन | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 85 | लिथुआनिया | [लिथुआनियाई (Lietuvių)](../lt/README.md) | `lt` | ~3 मिलियन | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 86 | वियतनाम | [वियतनामी (Tiếng Việt)](../vi/README.md) | `vi` | ~86 मिलियन | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 87 | वेटिकन सिटी | [लैटिन (Latina)](../la/README.md) | `la` | धार्मिक | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 88 | श्रीलंका | [सिंहली (සිංහල)](../si/README.md) | `si` | ~17 मिलियन | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 89 | संयुक्त राज्य, यूनाइटेड किंगडम, कनाडा, ऑस्ट्रेलिया | [अंग्रेज़ी (English)](../en/README.md) | `en` | ~1 500 मिलियन | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 90 | सर्बिया, मोंटेनेग्रो, बोस्निया और हर्ज़ेगोविना | [सर्बियाई (Српски)](../sr/README.md) | `sr` | ~9 मिलियन | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 91 | सीरिया, इराक, लेबनान | [सिरिएक (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | धार्मिक | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 92 | सोमालिया, इथियोपिया, जिबूती | [सोमाली (Soomaali)](../so/README.md) | `so` | ~22 मिलियन | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 93 | स्पेन, एंडोरा | [कातालान (Català)](../ca/README.md) | `ca` | ~10 मिलियन | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 94 | स्पेन, मैक्सिको, अर्जेंटीना, कोलंबिया | [स्पेनी (Español)](../es/README.md) | `es` | ~560 मिलियन | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 95 | स्पेन, फ़्रांस | [बास्क (Euskara)](../eu/README.md) | `eu` | ~0.8 मिलियन | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 96 | स्पेन | [गैलिशियन (Galego)](../gl/README.md) | `gl` | ~2.4 मिलियन | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 97 | स्लोवाकिया | [स्लोवाक (Slovenčina)](../sk/README.md) | `sk` | ~5.4 मिलियन | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 98 | स्लोवेनिया | [स्लोवेनियाई (Slovenščina)](../sl/README.md) | `sl` | ~2.5 मिलियन | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 99 | स्वीडन, फ़िनलैंड | [स्वीडिश (Svenska)](../sv/README.md) | `sv` | ~10.5 मिलियन | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 100 | हंगरी | [हंगेरियाई (Magyar)](../hu/README.md) | `hu` | ~13 मिलियन | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 101 | हैती | [हैतियाई (Kreyòl)](../ht/README.md) | `ht` | ~12 मिलियन | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 102 | भारत | [मराठी](../mr/README.md) | `mr` | ~95 मिलियन | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | भारत | **▶ हिन्दी** | `hin` | ~610 मिलियन | 1189 / 31 066 | [`hinbible.xml`](./hinbible.xml) | Hindi OV (BSI) |
| 104 | भारत | [असमिया (অসমীয়া)](../as/README.md) | `as` | ~15 मिलियन | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | भारत | [गुजराती (ગુજરાતી)](../gu/README.md) | `gu` | ~60 मिलियन | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | भारत | [उड़िया (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 मिलियन | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | भारत, श्रीलंका, सिंगापुर | [तमिल (தமிழ்)](../tam/README.md) | `tam` | ~85 मिलियन | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | भारत | [तेलुगू (తెలుగు)](../te/README.md) | `te` | ~95 मिलियन | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | भारत | [कन्नड़ (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 मिलियन | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | भारत | [मलयालम (മലയാളം)](../ml/README.md) | `ml` | ~38 मिलियन | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
