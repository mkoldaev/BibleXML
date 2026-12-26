# बाइबल — नेपाली (`ne`)

- **भाषा कोड**: `ne`
- **XML फाइल**: [`nebible.xml`](./nebible.xml) (12.17 MB)
- **देशहरू**: नेपाल, भारत, भुटान
- **वक्ताहरू**: ~25 मिलियन
- **अनुवाद**: Nepali Bible (NBS)
- **विवरण**: **66 पुस्तकहरू**, **1189 अध्यायहरू**, **30 548 पदहरू**

## XML ढाँचा (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="ne">बाइबल — Nepali Bible (NBS)</version>
	</descripion>
	<chapterviews>
		<chapter name="अध्याय"/>
		<psalom name="भजनसंग्रह"/>
	</chapterviews>
	<booknames>
		<book name="उत्‍पत्ति" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">आरम्भमा परमेश्वरले आकाश र पृथ्वी सृष्टि गर्नु भयो।</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("nebible.xml")  # XML फाइल लोड गर्नुहोस्
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # पुस्तक १, अध्याय १, पद १ देखाउनुहोस्
```

## विश्वव्यापी कभरेज नक्सा (११० भाषाहरू)

![विश्वव्यापी कभरेज नक्सा (११० भाषाहरू)](../world_coverage_110.svg)

## परियोजनाका सबै ११० भाषाहरू (देश अनुसार)

| # | देश | भाषा | भाषा कोड | वक्ताहरू | अध्याय / पद | XML | अनुवाद |
|---:|---|---|---|---:|---:|---|---|
| 1 | अजरबैजान | [अजरबैजानी (Azərbaycan)](../az/README.md) | `az` | ~35 मिलियन | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 2 | अन्तर्राष्ट्रिय | [एस्पेरान्तो (Esperanto)](../eo/README.md) | `eo` | ~2 मिलियन | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 3 | अफगानिस्तान, पाकिस्तान | [पास्तो (پښتو)](../ps/README.md) | `ps` | ~55 मिलियन | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 4 | अल्बेनिया, कोसोभो | [अल्बानियाली (Shqip)](../sq/README.md) | `sq` | ~7.5 मिलियन | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 5 | आइस्ल्याण्ड | [आइसल्यान्डियाली (Íslenska)](../is/README.md) | `is` | ~0.38 मिलियन | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 6 | आयरल्याण्ड | [आइरिस (Gaeilge)](../ga/README.md) | `ga` | ~1.8 मिलियन | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 7 | आर्मेनिया | [आर्मेनियाली (Հայերեն)](../hy/README.md) | `hy` | ~6 मिलियन | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 8 | इजरायल | [हिब्रु (עברית)](../heb/README.md) | `heb` | ~9.5 मिलियन | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 9 | इजिप्ट, साउदी अरब, इराक, मोरोक्को | [अरबी (العربية)](../ara/README.md) | `ara` | ~380 मिलियन | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 10 | इटली, स्विजरल्याण्ड | [इटालेली (Italiano)](../it/README.md) | `it` | ~68 मिलियन | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 11 | इथियोपिया, केन्या | [ओरोमो (Afaan Oromoo)](../om/README.md) | `om` | ~40 मिलियन | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 12 | इथियोपिया | [अम्हारिक (አማርኛ)](../am/README.md) | `am` | ~57 मिलियन | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 13 | इन्डोनेशिया | [इन्डोनेसियाली (Bahasa Indonesia)](../id/README.md) | `id` | ~200 मिलियन | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 14 | इन्डोनेशिया | [जाभानी (Basa Jawa)](../jv/README.md) | `jv` | ~80 मिलियन | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 15 | इन्डोनेशिया | [सुडानी (Basa Sunda)](../su/README.md) | `su` | ~42 मिलियन | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 16 | इरान, अफगानिस्तान | [फारसी (فارسی)](../fa/README.md) | `fa` | ~110 मिलियन | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 17 | इस्टोनिया | [इस्टोनियन (Eesti)](../et/README.md) | `et` | ~1.1 मिलियन | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 18 | उज्बेकिस्तान, अफगानिस्तान | [उज्बेकी (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 मिलियन | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 19 | उत्तर म्यासेडोनिया | [म्यासेडोनियन (Македонски)](../mk/README.md) | `mk` | ~2 मिलियन | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 20 | एरिट्रीया, इथियोपिया | [टिग्रिन्या (ትግርኛ)](../ti/README.md) | `ti` | ~9 मिलियन | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 21 | कङ्गो - किन्शासा, कङ्गो ब्राजाभिल | [लिङ्गाला (Lingála)](../ln/README.md) | `ln` | ~40 मिलियन | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 22 | कम्बोडिया | [खमेर (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 मिलियन | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 23 | काजाकस्तान | [काजाख (Қазақша)](../kk/README.md) | `kk` | ~16 मिलियन | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 24 | किर्गिस्तान | [किर्गिज (Кыргызча)](../ky/README.md) | `ky` | ~5 मिलियन | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 25 | क्रोएशिया, बोस्निया एण्ड हर्जगोभिनिया | [क्रोयसियाली (Hrvatski)](../hr/README.md) | `hr` | ~5.5 मिलियन | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 26 | ग्रीस, साइप्रस | [ग्रीक (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 मिलियन | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 27 | चीन, काजाकस्तान | [उइघुर (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 मिलियन | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 28 | चीन, ताइवान, सिङ्गापुर | [चिनियाँ (中文)](../zh/README.md) | `zh` | ~1 140 मिलियन | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 29 | चेकिया | [चेक (Čeština)](../cs/README.md) | `cs` | ~10.7 मिलियन | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 30 | जर्जिया | [जर्जियाली (ქართული)](../ka/README.md) | `ka` | ~4 मिलियन | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 31 | जर्मनी, अष्ट्रिया, स्विजरल्याण्ड | [जर्मन (Deutsch)](../de/README.md) | `de` | ~130 मिलियन | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 32 | जापान | [जापानी (日本語)](../jap/README.md) | `jap` | ~125 मिलियन | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 33 | जिम्बाबवे, मोजाम्बिक | [शोना (chiShona)](../sn/README.md) | `sn` | ~14 मिलियन | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 34 | टर्की, इराक, इरान, सिरिया | [कुर्दी (Kurdî)](../ku/README.md) | `ku` | ~30 मिलियन | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 35 | टर्की, साइप्रस | [टर्किश (Türkçe)](../tr/README.md) | `tr` | ~88 मिलियन | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 36 | डेनमार्क, ग्रिनल्याण्ड | [डेनिस (Dansk)](../da/README.md) | `da` | ~6 मिलियन | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 37 | ताजिकिस्तान | [ताजिक (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 मिलियन | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 38 | तान्जानिया, केन्या, युगाण्डा, कङ्गो - किन्शासा | [स्वाहिली (Kiswahili)](../sw/README.md) | `sw` | ~100 मिलियन | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 39 | तुर्कमेनिस्तान | [टर्कमेन (Türkmençe)](../tk/README.md) | `tk` | ~7 मिलियन | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 40 | थाइल्याण्ड | [थाई (ไทย)](../th/README.md) | `th` | ~61 मिलियन | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 41 | दक्षिण अफ्रिका, नामिबिया | [अफ्रिकान्स (Afrikaans)](../af/README.md) | `af` | ~17 मिलियन | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 42 | दक्षिण अफ्रिका | [खोसा (isiXhosa)](../xh/README.md) | `xh` | ~20 मिलियन | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 43 | दक्षिण अफ्रिका | [जुलु (isiZulu)](../zu/README.md) | `zu` | ~28 मिलियन | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 44 | दक्षिण कोरिया, उत्तर कोरिया | [कोरियाली (한국어)](../ko/README.md) | `ko` | ~82 मिलियन | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 45 | नर्वे | [नर्वेली (Norsk)](../no/README.md) | `no` | ~5.5 मिलियन | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 46 | नाइजेरिया, नाइजर, घाना | [हाउसा (Hausa)](../ha/README.md) | `ha` | ~75 मिलियन | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 47 | नाइजेरिया | [इग्बो (Igbo)](../ig/README.md) | `ig` | ~30 मिलियन | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 48 | नाइजेरिया, बेनिन, टोगो | [योरूवा (Yorùbá)](../yo/README.md) | `yo` | ~45 मिलियन | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 49 | नेदरल्याण्ड, बेल्जियम, सुरिनेम | [डच (Nederlands)](../du/README.md) | `du` | ~25 मिलियन | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 50 | नेपाल, भारत, भुटान | **▶ नेपाली** | `ne` | ~25 मिलियन | 1189 / 30 548 | [`nebible.xml`](./nebible.xml) | Nepali Bible (NBS) |
| 51 | न्युजिल्याण्ड | [माओरी (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 मिलियन | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 52 | पाकिस्तान, भारत | [उर्दु (اردو)](../ur/README.md) | `ur` | ~230 मिलियन | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 53 | पाकिस्तान, भारत | [सिन्धी (سنڌي)](../sd/README.md) | `sd` | ~35 मिलियन | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 54 | पाकिस्तान, भारत | [पंजाबी (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 मिलियन | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 55 | पेरू, बोलिभिया, इक्वेडोर | [क्वेचुवा (Runasimi)](../qu/README.md) | `qu` | ~8 मिलियन | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 56 | पोल्याण्ड | [पोलिस (Polski)](../pl/README.md) | `pl` | ~40 मिलियन | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 57 | प्याराग्वे, अर्जेन्टिना | [गुवारानी (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 मिलियन | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 58 | फिनल्याण्ड | [फिनिस (Suomi)](../fi/README.md) | `fi` | ~5.5 मिलियन | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 59 | फिलिपिन्स | [सेबुआनो (Cebuano)](../ceb/README.md) | `ceb` | ~25 मिलियन | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 60 | फिलिपिन्स | [फिलिपिनी (Tagalog)](../tl/README.md) | `tl` | ~83 मिलियन | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 61 | फ्रान्स, बेल्जियम, स्विजरल्याण्ड, क्यानाडा | [फ्रान्सेली (Français)](../fr/README.md) | `fr` | ~310 मिलियन | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 62 | बङ्गलादेश, भारत | [बंगाली (বাংলা)](../bn/README.md) | `bn` | ~270 मिलियन | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 63 | बुल्गेरिया | [बुल्गेरियाली (Български)](../bg/README.md) | `bg` | ~8 मिलियन | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 64 | बेलारूस | [बेलारुसी (Беларуская)](../be/README.md) | `be` | ~6 मिलियन | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 65 | बोस्निया एण्ड हर्जगोभिनिया | [बोस्नियाली (Bosanski)](../bs/README.md) | `bs` | ~2.5 मिलियन | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 66 | ब्राजिल, पोर्चुगल, अङ्गोला, मोजाम्बिक | [पोर्तुगी (Português)](../pt/README.md) | `pt` | ~265 मिलियन | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 67 | भिएतनाम | [भियतनामी (Tiếng Việt)](../vi/README.md) | `vi` | ~86 मिलियन | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 68 | भेटिकन सिटी | [ल्याटिन (Latina)](../la/README.md) | `la` | धार्मिक | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 69 | मङ्गोलिया, चीन | [मङ्गोलियाली (Монгол)](../mn/README.md) | `mn` | ~6 मिलियन | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 70 | मलेसिया, ब्रुनाइ, सिङ्गापुर | [मलाय (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 मिलियन | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 71 | माडागास्कर | [मलागासी (Malagasy)](../mg/README.md) | `mg` | ~25 मिलियन | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 72 | माल्टा | [माल्टिज (Malti)](../mt/README.md) | `mt` | ~0.5 मिलियन | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 73 | म्यान्मार (बर्मा) | [बर्मेली (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 मिलियन | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 74 | युक्रेन | [युक्रेनी (Українська)](../uk/README.md) | `uk` | ~35 मिलियन | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 75 | रवाण्डा, युगाण्डा, कङ्गो - किन्शासा | [किन्यारवान्डा (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 मिलियन | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 76 | रूस | [बास्किर (Башҡортса)](../ba/README.md) | `ba` | ~1.2 मिलियन | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 77 | रूस | [चेचेन (Нохчийн)](../ce/README.md) | `ce` | ~1.5 मिलियन | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 78 | रूस, बेलारूस, काजाकस्तान | [रसियाली (Русский)](../ru/README.md) | `ru` | ~255 मिलियन | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 79 | रूस, बेलारूस, युक्रेन, सर्बिया | [चर्च स्लाभिक (Словѣ́ньскъ)](../cu/README.md) | `cu` | धार्मिक | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 80 | रूस | [तातार (Татарча)](../tt/README.md) | `tt` | ~5 मिलियन | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 81 | रूस | [चुभास (Чӑвашла)](../cv/README.md) | `cv` | ~1 मिलियन | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 82 | रोमेनिया, माल्डोभा | [रोमानियाली (Română)](../ro/README.md) | `ro` | ~24 मिलियन | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 83 | लाओस | [लाओ (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 मिलियन | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 84 | लाट्भिया | [लात्भियाली (Latviešu)](../lv/README.md) | `lv` | ~1.8 मिलियन | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 85 | लिथुएनिया | [लिथुआनियाली (Lietuvių)](../lt/README.md) | `lt` | ~3 मिलियन | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 86 | श्रीलङ्का | [सिन्हाली (සිංහල)](../si/README.md) | `si` | ~17 मिलियन | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 87 | संयुक्त अधिराज्य | [वेल्श (Cymraeg)](../cy/README.md) | `cy` | ~0.9 मिलियन | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 88 | संयुक्त अधिराज्य | [स्कटिस गाएलिक (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 मिलियन | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 89 | संयुक्त राज्य, संयुक्त अधिराज्य, क्यानाडा, अस्ट्रेलिया | [अङ्ग्रेजी (English)](../en/README.md) | `en` | ~1 500 मिलियन | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 90 | सर्बिया, मोन्टेनिग्रो, बोस्निया एण्ड हर्जगोभिनिया | [सर्बियाली (Српски)](../sr/README.md) | `sr` | ~9 मिलियन | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 91 | सिरिया, इराक, लेबनन | [सिरियाक (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | धार्मिक | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 92 | सोमालिया, इथियोपिया, डिजिबुटी | [सोमाली (Soomaali)](../so/README.md) | `so` | ~22 मिलियन | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 93 | स्पेन, अन्डोर्रा | [क्याटालन (Català)](../ca/README.md) | `ca` | ~10 मिलियन | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 94 | स्पेन, मेक्सिको, अर्जेन्टिना, कोलोम्बिया | [स्पेनी (Español)](../es/README.md) | `es` | ~560 मिलियन | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 95 | स्पेन, फ्रान्स | [बास्क (Euskara)](../eu/README.md) | `eu` | ~0.8 मिलियन | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 96 | स्पेन | [गलिसियाली (Galego)](../gl/README.md) | `gl` | ~2.4 मिलियन | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 97 | स्लोभाकिया | [स्लोभाकियाली (Slovenčina)](../sk/README.md) | `sk` | ~5.4 मिलियन | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 98 | स्लोभेनिया | [स्लोभेनियाली (Slovenščina)](../sl/README.md) | `sl` | ~2.5 मिलियन | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 99 | स्विडेन, फिनल्याण्ड | [स्विडिस (Svenska)](../sv/README.md) | `sv` | ~10.5 मिलियन | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 100 | हङ्गेरी | [हङ्गेरियाली (Magyar)](../hu/README.md) | `hu` | ~13 मिलियन | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 101 | हैटी | [हैटियाली क्रियोल (Kreyòl)](../ht/README.md) | `ht` | ~12 मिलियन | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 102 | भारत | [मराठी](../mr/README.md) | `mr` | ~95 मिलियन | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | भारत | [हिन्दी](../hin/README.md) | `hin` | ~610 मिलियन | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | भारत | [आसामी (অসমীয়া)](../as/README.md) | `as` | ~15 मिलियन | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | भारत | [गुजराती (ગુજરાતી)](../gu/README.md) | `gu` | ~60 मिलियन | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | भारत | [उडिया (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 मिलियन | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | भारत, श्रीलङ्का, सिङ्गापुर | [तामिल (தமிழ்)](../tam/README.md) | `tam` | ~85 मिलियन | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | भारत | [तेलुगु (తెలుగు)](../te/README.md) | `te` | ~95 मिलियन | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | भारत | [कन्नाडा (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 मिलियन | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | भारत | [मलयालम (മലയാളം)](../ml/README.md) | `ml` | ~38 मिलियन | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
