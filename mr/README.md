# बायबल — मराठी (`mr`)

- **भाषा कोड**: `mr`
- **XML फाइल**: [`mrbible.xml`](./mrbible.xml) (11.41 MB)
- **देश**: भारत
- **भाषिक**: ~95 दशलक्ष
- **भाषांतर**: Marathi OV (BSI)
- **तपशील**: **66 पुस्तके**, **1189 अध्याय**, **30 441 वचने**

## XML स्वरूप (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="mr">बायबल — Marathi OV (BSI)</version>
	</descripion>
	<chapterviews>
		<chapter name="अध्याय"/>
		<psalom name="स्तोत्रसंहिता"/>
	</chapterviews>
	<booknames>
		<book name="उत्पत्ति" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">देवाने आकाश व पृथ्वी निर्माण केली.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("mrbible.xml")  # XML फाइल लोड करा
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # पुस्तक १, अध्याय १, वचन १ दाखवा
```

## जागतिक व्याप्ती नकाशा (110 भाषा)

![जागतिक व्याप्ती नकाशा (110 भाषा)](../world_coverage_110.svg)

## प्रकल्पातील सर्व 110 भाषा (देशानुसार)

| # | देश | भाषा | भाषा कोड | भाषिक | अध्याय / वचने | XML | भाषांतर |
|---:|---|---|---|---:|---:|---|---|
| 1 | अझरबैजान | [अझरबैजानी (Azərbaycan)](../az/README.md) | `az` | ~35 दशलक्ष | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 2 | अफगाणिस्तान, पाकिस्तान | [पश्तो (پښتو)](../ps/README.md) | `ps` | ~55 दशलक्ष | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 3 | अर्मेनिया | [आर्मेनियन (Հայերեն)](../hy/README.md) | `hy` | ~6 दशलक्ष | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 4 | अल्बानिया, कोसोव्हो | [अल्बानियन (Shqip)](../sq/README.md) | `sq` | ~7.5 दशलक्ष | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 5 | आंतरराष्ट्रीय | [एस्परान्टो (Esperanto)](../eo/README.md) | `eo` | ~2 दशलक्ष | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 6 | आइसलँड | [आईसलँडिक (Íslenska)](../is/README.md) | `is` | ~0.38 दशलक्ष | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 7 | आयर्लंड | [आयरिश (Gaeilge)](../ga/README.md) | `ga` | ~1.8 दशलक्ष | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 8 | इंडोनेशिया | [इंडोनेशियन (Bahasa Indonesia)](../id/README.md) | `id` | ~200 दशलक्ष | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 9 | इंडोनेशिया | [जावानीज (Basa Jawa)](../jv/README.md) | `jv` | ~80 दशलक्ष | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 10 | इंडोनेशिया | [सुंदानीज (Basa Sunda)](../su/README.md) | `su` | ~42 दशलक्ष | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 11 | इजिप्त, सौदी अरब, इराक, मोरोक्को | [अरबी (العربية)](../ara/README.md) | `ara` | ~380 दशलक्ष | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 12 | इटली, स्वित्झर्लंड | [इटालियन (Italiano)](../it/README.md) | `it` | ~68 दशलक्ष | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 13 | इथिओपिया, केनिया | [ओरोमो (Afaan Oromoo)](../om/README.md) | `om` | ~40 दशलक्ष | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 14 | इथिओपिया | [अम्हारिक (አማርኛ)](../am/README.md) | `am` | ~57 दशलक्ष | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 15 | इराण, अफगाणिस्तान | [फारसी (فارسی)](../fa/README.md) | `fa` | ~110 दशलक्ष | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 16 | इस्त्राइल | [हिब्रू (עברית)](../heb/README.md) | `heb` | ~9.5 दशलक्ष | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 17 | उझबेकिस्तान, अफगाणिस्तान | [उझ्बेक (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 दशलक्ष | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 18 | उत्तर मॅसेडोनिया | [मॅसेडोनियन (Македонски)](../mk/README.md) | `mk` | ~2 दशलक्ष | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 19 | एरिट्रिया, इथिओपिया | [तिग्रिन्या (ትግርኛ)](../ti/README.md) | `ti` | ~9 दशलक्ष | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 20 | एस्टोनिया | [इस्टोनियन (Eesti)](../et/README.md) | `et` | ~1.1 दशलक्ष | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 21 | कंबोडिया | [ख्मेर (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 दशलक्ष | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 22 | कझाकस्तान | [कझाक (Қазақша)](../kk/README.md) | `kk` | ~16 दशलक्ष | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 23 | काँगो - किंशासा, काँगो - ब्राझाविले | [लिंगाला (Lingála)](../ln/README.md) | `ln` | ~40 दशलक्ष | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 24 | किरगिझस्तान | [किरगीझ (Кыргызча)](../ky/README.md) | `ky` | ~5 दशलक्ष | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 25 | क्रोएशिया, बोस्निया अणि हर्जेगोविना | [क्रोएशियन (Hrvatski)](../hr/README.md) | `hr` | ~5.5 दशलक्ष | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 26 | ग्रीस, सायप्रस | [ग्रीक (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 दशलक्ष | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 27 | चीन, कझाकस्तान | [उइगुर (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 दशलक्ष | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 28 | चीन, तैवान, सिंगापूर | [चीनी (中文)](../zh/README.md) | `zh` | ~1 140 दशलक्ष | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 29 | जपान | [जपानी (日本語)](../jap/README.md) | `jap` | ~125 दशलक्ष | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 30 | जर्मनी, ऑस्ट्रिया, स्वित्झर्लंड | [जर्मन (Deutsch)](../de/README.md) | `de` | ~130 दशलक्ष | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 31 | जॉर्जिया | [जॉर्जियन (ქართული)](../ka/README.md) | `ka` | ~4 दशलक्ष | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 32 | झिम्बाब्वे, मोझाम्बिक | [शोना (chiShona)](../sn/README.md) | `sn` | ~14 दशलक्ष | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 33 | झेकिया | [झेक (Čeština)](../cs/README.md) | `cs` | ~10.7 दशलक्ष | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 34 | टांझानिया, केनिया, युगांडा, काँगो - किंशासा | [स्वाहिली (Kiswahili)](../sw/README.md) | `sw` | ~100 दशलक्ष | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 35 | डेन्मार्क, ग्रीनलंड | [डॅनिश (Dansk)](../da/README.md) | `da` | ~6 दशलक्ष | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 36 | ताजिकिस्तान | [ताजिक (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 दशलक्ष | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 37 | तुर्कमेनिस्तान | [तुर्कमेन (Türkmençe)](../tk/README.md) | `tk` | ~7 दशलक्ष | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 38 | तुर्की, इराक, इराण, सीरिया | [कुर्दिश (Kurdî)](../ku/README.md) | `ku` | ~30 दशलक्ष | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 39 | तुर्की, सायप्रस | [तुर्की (Türkçe)](../tr/README.md) | `tr` | ~88 दशलक्ष | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 40 | थायलंड | [थाई (ไทย)](../th/README.md) | `th` | ~61 दशलक्ष | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 41 | दक्षिण आफ्रिका, नामिबिया | [अफ्रिकान्स (Afrikaans)](../af/README.md) | `af` | ~17 दशलक्ष | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 42 | दक्षिण आफ्रिका | [खोसा (isiXhosa)](../xh/README.md) | `xh` | ~20 दशलक्ष | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 43 | दक्षिण आफ्रिका | [झुलू (isiZulu)](../zu/README.md) | `zu` | ~28 दशलक्ष | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 44 | दक्षिण कोरिया, उत्तर कोरिया | [कोरियन (한국어)](../ko/README.md) | `ko` | ~82 दशलक्ष | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 45 | नायजेरिया, नाइजर, घाना | [हौसा (Hausa)](../ha/README.md) | `ha` | ~75 दशलक्ष | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 46 | नायजेरिया | [ईग्बो (Igbo)](../ig/README.md) | `ig` | ~30 दशलक्ष | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 47 | नायजेरिया, बेनिन, टोगो | [योरुबा (Yorùbá)](../yo/README.md) | `yo` | ~45 दशलक्ष | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 48 | नेदरलँड, बेल्जियम, सुरिनाम | [डच (Nederlands)](../du/README.md) | `du` | ~25 दशलक्ष | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 49 | नेपाळ, भारत, भूतान | [नेपाळी (नेपाली)](../ne/README.md) | `ne` | ~25 दशलक्ष | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 50 | नॉर्वे | [नोर्वेजियन (Norsk)](../no/README.md) | `no` | ~5.5 दशलक्ष | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 51 | न्यूझीलंड | [माओरी (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 दशलक्ष | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 52 | पराग्वे, अर्जेंटिना | [गुआरनी (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 दशलक्ष | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 53 | पाकिस्तान, भारत | [उर्दू (اردو)](../ur/README.md) | `ur` | ~230 दशलक्ष | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 54 | पाकिस्तान, भारत | [सिंधी (سنڌي)](../sd/README.md) | `sd` | ~35 दशलक्ष | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 55 | पाकिस्तान, भारत | [पंजाबी (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 दशलक्ष | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 56 | पेरू, बोलिव्हिया, इक्वाडोर | [क्वेचुआ (Runasimi)](../qu/README.md) | `qu` | ~8 दशलक्ष | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 57 | पोलंड | [पोलिश (Polski)](../pl/README.md) | `pl` | ~40 दशलक्ष | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 58 | फिनलंड | [फिन्निश (Suomi)](../fi/README.md) | `fi` | ~5.5 दशलक्ष | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 59 | फिलिपिन्स | [सिबुआनो (Cebuano)](../ceb/README.md) | `ceb` | ~25 दशलक्ष | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 60 | फिलिपिन्स | [फिलिपिनो (Tagalog)](../tl/README.md) | `tl` | ~83 दशलक्ष | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 61 | फ्रान्स, बेल्जियम, स्वित्झर्लंड, कॅनडा | [फ्रेंच (Français)](../fr/README.md) | `fr` | ~310 दशलक्ष | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 62 | बल्गेरिया | [बल्गेरियन (Български)](../bg/README.md) | `bg` | ~8 दशलक्ष | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 63 | बांगलादेश, भारत | [बंगाली (বাংলা)](../bn/README.md) | `bn` | ~270 दशलक्ष | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 64 | बेलारूस | [बेलारुशियन (Беларуская)](../be/README.md) | `be` | ~6 दशलक्ष | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 65 | बोस्निया अणि हर्जेगोविना | [बोस्नियन (Bosanski)](../bs/README.md) | `bs` | ~2.5 दशलक्ष | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 66 | ब्राझिल, पोर्तुगाल, अंगोला, मोझाम्बिक | [पोर्तुगीज (Português)](../pt/README.md) | `pt` | ~265 दशलक्ष | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 67 | मंगोलिया, चीन | [मंगोलियन (Монгол)](../mn/README.md) | `mn` | ~6 दशलक्ष | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 68 | मलेशिया, ब्रुनेई, सिंगापूर | [मलय (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 दशलक्ष | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 69 | मादागास्कर | [मलागसी (Malagasy)](../mg/README.md) | `mg` | ~25 दशलक्ष | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 70 | माल्टा | [माल्टिज् (Malti)](../mt/README.md) | `mt` | ~0.5 दशलक्ष | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 71 | म्यानमार (बर्मा) | [बर्मी (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 दशलक्ष | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 72 | युक्रेन | [युक्रेनियन (Українська)](../uk/README.md) | `uk` | ~35 दशलक्ष | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 73 | युनायटेड किंगडम | [वेल्श (Cymraeg)](../cy/README.md) | `cy` | ~0.9 दशलक्ष | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 74 | युनायटेड किंगडम | [स्कॉटिश गेलिक (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 दशलक्ष | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 75 | युनायटेड स्टेट्स, युनायटेड किंगडम, कॅनडा, ऑस्ट्रेलिया | [इंग्रजी (English)](../en/README.md) | `en` | ~1 500 दशलक्ष | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 76 | रवांडा, युगांडा, काँगो - किंशासा | [किन्यार्वान्डा (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 दशलक्ष | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 77 | रशिया | [बष्किर (Башҡортса)](../ba/README.md) | `ba` | ~1.2 दशलक्ष | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 78 | रशिया | [चेचेन (Нохчийн)](../ce/README.md) | `ce` | ~1.5 दशलक्ष | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 79 | रशिया, बेलारूस, कझाकस्तान | [रशियन (Русский)](../ru/README.md) | `ru` | ~255 दशलक्ष | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 80 | रशिया, बेलारूस, युक्रेन, सर्बिया | [चर्च स्लाव्हिक (Словѣ́ньскъ)](../cu/README.md) | `cu` | धार्मिक | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 81 | रशिया | [तातर (Татарча)](../tt/README.md) | `tt` | ~5 दशलक्ष | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 82 | रशिया | [चूवाश (Чӑвашла)](../cv/README.md) | `cv` | ~1 दशलक्ष | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 83 | रोमानिया, मोल्डोव्हा | [रोमानियन (Română)](../ro/README.md) | `ro` | ~24 दशलक्ष | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 84 | लाओस | [लाओ (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 दशलक्ष | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 85 | लाटव्हिया | [लात्व्हियन (Latviešu)](../lv/README.md) | `lv` | ~1.8 दशलक्ष | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 86 | लिथुआनिया | [लिथुआनियन (Lietuvių)](../lt/README.md) | `lt` | ~3 दशलक्ष | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 87 | व्हिएतनाम | [व्हिएतनामी (Tiếng Việt)](../vi/README.md) | `vi` | ~86 दशलक्ष | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 88 | व्हॅटिकन सिटी | [लॅटिन (Latina)](../la/README.md) | `la` | धार्मिक | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 89 | श्रीलंका | [सिंहला (සිංහල)](../si/README.md) | `si` | ~17 दशलक्ष | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 90 | सर्बिया, मोंटेनेग्रो, बोस्निया अणि हर्जेगोविना | [सर्बियन (Српски)](../sr/README.md) | `sr` | ~9 दशलक्ष | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 91 | सीरिया, इराक, लेबनॉन | [सिरियाक (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | धार्मिक | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 92 | सोमालिया, इथिओपिया, जिबौटी | [सोमाली (Soomaali)](../so/README.md) | `so` | ~22 दशलक्ष | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 93 | स्पेन, अँडोरा | [कातालान (Català)](../ca/README.md) | `ca` | ~10 दशलक्ष | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 94 | स्पेन, मेक्सिको, अर्जेंटिना, कोलम्बिया | [स्पॅनिश (Español)](../es/README.md) | `es` | ~560 दशलक्ष | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 95 | स्पेन, फ्रान्स | [बास्क (Euskara)](../eu/README.md) | `eu` | ~0.8 दशलक्ष | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 96 | स्पेन | [गॅलिशियन (Galego)](../gl/README.md) | `gl` | ~2.4 दशलक्ष | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 97 | स्लोव्हाकिया | [स्लोव्हाक (Slovenčina)](../sk/README.md) | `sk` | ~5.4 दशलक्ष | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 98 | स्लोव्हेनिया | [स्लोव्हेनियन (Slovenščina)](../sl/README.md) | `sl` | ~2.5 दशलक्ष | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 99 | स्वीडन, फिनलंड | [स्वीडिश (Svenska)](../sv/README.md) | `sv` | ~10.5 दशलक्ष | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 100 | हंगेरी | [हंगेरियन (Magyar)](../hu/README.md) | `hu` | ~13 दशलक्ष | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 101 | हैती | [हैतीयन क्रेओल (Kreyòl)](../ht/README.md) | `ht` | ~12 दशलक्ष | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 102 | भारत | **▶ मराठी** | `mr` | ~95 दशलक्ष | 1189 / 30 441 | [`mrbible.xml`](./mrbible.xml) | Marathi OV (BSI) |
| 103 | भारत | [हिंदी (हिन्दी)](../hin/README.md) | `hin` | ~610 दशलक्ष | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | भारत | [आसामी (অসমীয়া)](../as/README.md) | `as` | ~15 दशलक्ष | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | भारत | [गुजराती (ગુજરાતી)](../gu/README.md) | `gu` | ~60 दशलक्ष | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | भारत | [उडिया (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 दशलक्ष | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | भारत, श्रीलंका, सिंगापूर | [तामिळ (தமிழ்)](../tam/README.md) | `tam` | ~85 दशलक्ष | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | भारत | [तेलगू (తెలుగు)](../te/README.md) | `te` | ~95 दशलक्ष | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | भारत | [कन्नड (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 दशलक्ष | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | भारत | [मल्याळम (മലയാളം)](../ml/README.md) | `ml` | ~38 दशलक्ष | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
