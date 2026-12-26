# বাইবেল — বাংলা (`bn`)

- **ভাষার কোড**: `bn`
- **XML ফাইল**: [`bnbible.xml`](./bnbible.xml) (11.52 MB)
- **দেশসমূহ**: বাংলাদেশ, ভারত
- **ভাষাভাষী**: ~270 মিলিয়ন
- **অনুবাদ**: Bengali ERV
- **বিষয়বস্তু**: **66 টি পুস্তক**, **1189 টি অধ্যায়**, **30 491 টি পদ**

## XML ফরম্যাট (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="bn">বাইবেল — Bengali ERV</version>
	</descripion>
	<chapterviews>
		<chapter name="অধ্যায়"/>
		<psalom name="গীতসংহিতা"/>
	</chapterviews>
	<booknames>
		<book name="আদিপুস্তক" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">শুরুতে, ঈশ্বর আকাশ ও পৃথিবী সৃষ্টি করলেন| প্রথমে পৃথিবী সম্পূর্ণ শূন্য ছিল; পৃথিবীতে কিছুই ছিল না|</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("bnbible.xml")  # XML ফাইল লোড করুন
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # বই ১, অধ্যায় ১, পদ ১ দেখুন
```

## বিশ্বব্যাপী বিস্তৃতির মানচিত্র (১১০টি ভাষা)

![বিশ্বব্যাপী বিস্তৃতির মানচিত্র (১১০টি ভাষা)](../world_coverage_110.svg)

## প্রকল্পের সকল ১১০টি ভাষা (দেশ অনুযায়ী সাজানো)

| # | দেশ | ভাষা | ভাষার কোড | ভাষাভাষী | অধ্যায় / পদ | XML | অনুবাদ |
|---:|---|---|---|---:|---:|---|---|
| 1 | আইসল্যান্ড | [আইসল্যান্ডীয় (Íslenska)](../is/README.md) | `is` | ~0.38 মিলিয়ন | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 2 | আজারবাইজান | [আজারবাইজানী (Azərbaycan)](../az/README.md) | `az` | ~35 মিলিয়ন | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 3 | আন্তর্জাতিক | [এস্পেরান্তো (Esperanto)](../eo/README.md) | `eo` | ~2 মিলিয়ন | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 4 | আফগানিস্তান, পাকিস্তান | [পুশতু (پښتو)](../ps/README.md) | `ps` | ~55 মিলিয়ন | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 5 | আয়ারল্যান্ড | [আইরিশ (Gaeilge)](../ga/README.md) | `ga` | ~1.8 মিলিয়ন | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 6 | আর্মেনিয়া | [আর্মেনিয় (Հայերեն)](../hy/README.md) | `hy` | ~6 মিলিয়ন | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 7 | আলবেনিয়া, কসোভো | [আলবেনীয় (Shqip)](../sq/README.md) | `sq` | ~7.5 মিলিয়ন | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 8 | ইউক্রেন | [ইউক্রেনীয় (Українська)](../uk/README.md) | `uk` | ~35 মিলিয়ন | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 9 | ইজরায়েল | [হিব্রু (עברית)](../heb/README.md) | `heb` | ~9.5 মিলিয়ন | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 10 | ইতালি, সুইজারল্যান্ড | [ইতালিয় (Italiano)](../it/README.md) | `it` | ~68 মিলিয়ন | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 11 | ইথিওপিয়া, কেনিয়া | [অরোমো (Afaan Oromoo)](../om/README.md) | `om` | ~40 মিলিয়ন | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 12 | ইথিওপিয়া | [আমহারিক (አማርኛ)](../am/README.md) | `am` | ~57 মিলিয়ন | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 13 | ইন্দোনেশিয়া | [ইন্দোনেশীয় (Bahasa Indonesia)](../id/README.md) | `id` | ~200 মিলিয়ন | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 14 | ইন্দোনেশিয়া | [জাভানিজ (Basa Jawa)](../jv/README.md) | `jv` | ~80 মিলিয়ন | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 15 | ইন্দোনেশিয়া | [সুদানী (Basa Sunda)](../su/README.md) | `su` | ~42 মিলিয়ন | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 16 | ইরান, আফগানিস্তান | [ফার্সি (فارسی)](../fa/README.md) | `fa` | ~110 মিলিয়ন | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 17 | ইরিত্রিয়া, ইথিওপিয়া | [তিগরিনিয়া (ትግርኛ)](../ti/README.md) | `ti` | ~9 মিলিয়ন | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 18 | উজবেকিস্তান, আফগানিস্তান | [উজবেকীয় (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 মিলিয়ন | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 19 | উত্তর ম্যাসেডোনিয়া | [ম্যাসিডোনীয় (Македонски)](../mk/README.md) | `mk` | ~2 মিলিয়ন | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 20 | এস্তোনিয়া | [এস্তোনীয় (Eesti)](../et/README.md) | `et` | ~1.1 মিলিয়ন | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 21 | কঙ্গো-কিনশাসা, কঙ্গো - ব্রাজাভিল | [লিঙ্গালা (Lingála)](../ln/README.md) | `ln` | ~40 মিলিয়ন | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 22 | কম্বোডিয়া | [খমের (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 মিলিয়ন | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 23 | কাজাখস্তান | [কাজাখ (Қазақша)](../kk/README.md) | `kk` | ~16 মিলিয়ন | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 24 | কিরগিজিস্তান | [কির্গিজ (Кыргызча)](../ky/README.md) | `ky` | ~5 মিলিয়ন | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 25 | ক্রোয়েশিয়া, বসনিয়া ও হার্জেগোভিনা | [ক্রোয়েশীয় (Hrvatski)](../hr/README.md) | `hr` | ~5.5 মিলিয়ন | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 26 | গ্রীস, সাইপ্রাস | [গ্রিক (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 মিলিয়ন | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 27 | চীন, কাজাখস্তান | [উইঘুর (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 মিলিয়ন | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 28 | চীন, তাইওয়ান, সিঙ্গাপুর | [চীনা (中文)](../zh/README.md) | `zh` | ~1 140 মিলিয়ন | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 29 | চেচিয়া | [চেক (Čeština)](../cs/README.md) | `cs` | ~10.7 মিলিয়ন | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 30 | জর্জিয়া | [জর্জিয়ান (ქართული)](../ka/README.md) | `ka` | ~4 মিলিয়ন | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 31 | জাপান | [জাপানি (日本語)](../jap/README.md) | `jap` | ~125 মিলিয়ন | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 32 | জার্মানি, অস্ট্রিয়া, সুইজারল্যান্ড | [জার্মান (Deutsch)](../de/README.md) | `de` | ~130 মিলিয়ন | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 33 | জিম্বাবোয়ে, মোজাম্বিক | [শোনা (chiShona)](../sn/README.md) | `sn` | ~14 মিলিয়ন | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 34 | ডেনমার্ক, গ্রীনল্যান্ড | [ডেনিশ (Dansk)](../da/README.md) | `da` | ~6 মিলিয়ন | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 35 | তাজিকিস্তান | [তাজিক (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 মিলিয়ন | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 36 | তাঞ্জানিয়া, কেনিয়া, উগান্ডা, কঙ্গো-কিনশাসা | [সোয়াহিলি (Kiswahili)](../sw/README.md) | `sw` | ~100 মিলিয়ন | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 37 | তুরস্ক, ইরাক, ইরান, সিরিয়া | [কুর্দিশ (Kurdî)](../ku/README.md) | `ku` | ~30 মিলিয়ন | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 38 | তুরস্ক, সাইপ্রাস | [তুর্কী (Türkçe)](../tr/README.md) | `tr` | ~88 মিলিয়ন | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 39 | তুর্কমেনিস্তান | [তুর্কমেনী (Türkmençe)](../tk/README.md) | `tk` | ~7 মিলিয়ন | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 40 | থাইল্যান্ড | [থাই (ไทย)](../th/README.md) | `th` | ~61 মিলিয়ন | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 41 | দক্ষিণ আফ্রিকা, নামিবিয়া | [আফ্রিকান (Afrikaans)](../af/README.md) | `af` | ~17 মিলিয়ন | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 42 | দক্ষিণ আফ্রিকা | [জোসা (isiXhosa)](../xh/README.md) | `xh` | ~20 মিলিয়ন | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 43 | দক্ষিণ আফ্রিকা | [জুলু (isiZulu)](../zu/README.md) | `zu` | ~28 মিলিয়ন | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 44 | দক্ষিণ কোরিয়া, উত্তর কোরিয়া | [কোরিয়ান (한국어)](../ko/README.md) | `ko` | ~82 মিলিয়ন | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 45 | নরওয়ে | [নরওয়েজীয় (Norsk)](../no/README.md) | `no` | ~5.5 মিলিয়ন | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 46 | নাইজেরিয়া, নাইজার, ঘানা | [হাউসা (Hausa)](../ha/README.md) | `ha` | ~75 মিলিয়ন | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 47 | নাইজেরিয়া | [ইগ্‌বো (Igbo)](../ig/README.md) | `ig` | ~30 মিলিয়ন | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 48 | নাইজেরিয়া, বেনিন, টোগো | [ইওরুবা (Yorùbá)](../yo/README.md) | `yo` | ~45 মিলিয়ন | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 49 | নিউজিল্যান্ড | [মাওরি (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 মিলিয়ন | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 50 | নেদারল্যান্ডস, বেলজিয়াম, সুরিনাম | [ওলন্দাজ (Nederlands)](../du/README.md) | `du` | ~25 মিলিয়ন | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 51 | নেপাল, ভারত, ভুটান | [নেপালী (नेपाली)](../ne/README.md) | `ne` | ~25 মিলিয়ন | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 52 | পাকিস্তান, ভারত | [উর্দু (اردو)](../ur/README.md) | `ur` | ~230 মিলিয়ন | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 53 | পাকিস্তান, ভারত | [সিন্ধি (سنڌي)](../sd/README.md) | `sd` | ~35 মিলিয়ন | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 54 | পাকিস্তান, ভারত | [পাঞ্জাবী (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 মিলিয়ন | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 55 | পেরু, বলিভিয়া, ইকুয়েডর | [কেচুয়া (Runasimi)](../qu/README.md) | `qu` | ~8 মিলিয়ন | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 56 | পোল্যান্ড | [পোলিশ (Polski)](../pl/README.md) | `pl` | ~40 মিলিয়ন | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 57 | প্যারাগুয়ে, আর্জেন্টিনা | [গুয়ারানি (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 মিলিয়ন | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 58 | ফিনল্যান্ড | [ফিনিশ (Suomi)](../fi/README.md) | `fi` | ~5.5 মিলিয়ন | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 59 | ফিলিপাইন | [চেবুয়ানো (Cebuano)](../ceb/README.md) | `ceb` | ~25 মিলিয়ন | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 60 | ফিলিপাইন | [ফিলিপিনো (Tagalog)](../tl/README.md) | `tl` | ~83 মিলিয়ন | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 61 | ফ্রান্স, বেলজিয়াম, সুইজারল্যান্ড, কানাডা | [ফরাসি (Français)](../fr/README.md) | `fr` | ~310 মিলিয়ন | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 62 | বসনিয়া ও হার্জেগোভিনা | [বসনীয়ান (Bosanski)](../bs/README.md) | `bs` | ~2.5 মিলিয়ন | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 63 | বাংলাদেশ, ভারত | **▶ বাংলা** | `bn` | ~270 মিলিয়ন | 1189 / 30 491 | [`bnbible.xml`](./bnbible.xml) | Bengali ERV |
| 64 | বুলগেরিয়া | [বুলগেরিয় (Български)](../bg/README.md) | `bg` | ~8 মিলিয়ন | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 65 | বেলারুশ | [বেলারুশিয় (Беларуская)](../be/README.md) | `be` | ~6 মিলিয়ন | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 66 | ব্রাজিল, পর্তুগাল, অ্যাঙ্গোলা, মোজাম্বিক | [পর্তুগীজ (Português)](../pt/README.md) | `pt` | ~265 মিলিয়ন | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 67 | ভিয়েতনাম | [ভিয়েতনামী (Tiếng Việt)](../vi/README.md) | `vi` | ~86 মিলিয়ন | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 68 | ভ্যাটিকান সিটি | [লাতিন (Latina)](../la/README.md) | `la` | ধর্মীয় | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 69 | মঙ্গোলিয়া, চীন | [মঙ্গোলিয় (Монгол)](../mn/README.md) | `mn` | ~6 মিলিয়ন | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 70 | মাদাগাস্কার | [মালাগাসি (Malagasy)](../mg/README.md) | `mg` | ~25 মিলিয়ন | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 71 | মায়ানমার (বার্মা) | [বর্মি (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 মিলিয়ন | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 72 | মার্কিন যুক্তরাষ্ট্র, যুক্তরাজ্য, কানাডা, অস্ট্রেলিয়া | [ইংরেজি (English)](../en/README.md) | `en` | ~1 500 মিলিয়ন | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 73 | মালয়েশিয়া, ব্রুনেই, সিঙ্গাপুর | [মালয় (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 মিলিয়ন | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 74 | মাল্টা | [মল্টিয় (Malti)](../mt/README.md) | `mt` | ~0.5 মিলিয়ন | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 75 | মিশর, সৌদি আরব, ইরাক, মোরক্কো | [আরবী (العربية)](../ara/README.md) | `ara` | ~380 মিলিয়ন | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 76 | যুক্তরাজ্য | [ওয়েলশ (Cymraeg)](../cy/README.md) | `cy` | ~0.9 মিলিয়ন | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 77 | যুক্তরাজ্য | [স্কটস-গ্যেলিক (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 মিলিয়ন | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 78 | রাশিয়া | [বাশকির (Башҡортса)](../ba/README.md) | `ba` | ~1.2 মিলিয়ন | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 79 | রাশিয়া | [চেচেন (Нохчийн)](../ce/README.md) | `ce` | ~1.5 মিলিয়ন | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 80 | রাশিয়া, বেলারুশ, কাজাখস্তান | [রুশ (Русский)](../ru/README.md) | `ru` | ~255 মিলিয়ন | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 81 | রাশিয়া, বেলারুশ, ইউক্রেন, সার্বিয়া | [চার্চ স্লাভিক (Словѣ́ньскъ)](../cu/README.md) | `cu` | ধর্মীয় | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 82 | রাশিয়া | [তাতার (Татарча)](../tt/README.md) | `tt` | ~5 মিলিয়ন | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 83 | রাশিয়া | [চুবাস (Чӑвашла)](../cv/README.md) | `cv` | ~1 মিলিয়ন | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 84 | রুয়ান্ডা, উগান্ডা, কঙ্গো-কিনশাসা | [কিনয়ারোয়ান্ডা (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 মিলিয়ন | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 85 | রোমানিয়া, মলডোভা | [রোমানীয় (Română)](../ro/README.md) | `ro` | ~24 মিলিয়ন | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 86 | লাওস | [লাও (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 মিলিয়ন | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 87 | লাত্ভিয়া | [লাত্‌ভীয় (Latviešu)](../lv/README.md) | `lv` | ~1.8 মিলিয়ন | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 88 | লিথুয়ানিয়া | [লিথুয়েনীয় (Lietuvių)](../lt/README.md) | `lt` | ~3 মিলিয়ন | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 89 | শ্রীলঙ্কা | [সিংহলী (සිංහල)](../si/README.md) | `si` | ~17 মিলিয়ন | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 90 | সার্বিয়া, মন্টিনিগ্রো, বসনিয়া ও হার্জেগোভিনা | [সার্বীয় (Српски)](../sr/README.md) | `sr` | ~9 মিলিয়ন | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 91 | সিরিয়া, ইরাক, লেবানন | [সিরিয়াক (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | ধর্মীয় | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 92 | সুইডেন, ফিনল্যান্ড | [সুইডিশ (Svenska)](../sv/README.md) | `sv` | ~10.5 মিলিয়ন | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 93 | সোমালিয়া, ইথিওপিয়া, জিবুতি | [সোমালি (Soomaali)](../so/README.md) | `so` | ~22 মিলিয়ন | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 94 | স্পেন, আন্ডোরা | [কাতালান (Català)](../ca/README.md) | `ca` | ~10 মিলিয়ন | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 95 | স্পেন, মেক্সিকো, আর্জেন্টিনা, কলম্বিয়া | [স্প্যানিশ (Español)](../es/README.md) | `es` | ~560 মিলিয়ন | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 96 | স্পেন, ফ্রান্স | [বাস্ক (Euskara)](../eu/README.md) | `eu` | ~0.8 মিলিয়ন | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 97 | স্পেন | [গ্যালিশিয় (Galego)](../gl/README.md) | `gl` | ~2.4 মিলিয়ন | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 98 | স্লোভাকিয়া | [স্লোভাক (Slovenčina)](../sk/README.md) | `sk` | ~5.4 মিলিয়ন | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 99 | স্লোভানিয়া | [স্লোভেনীয় (Slovenščina)](../sl/README.md) | `sl` | ~2.5 মিলিয়ন | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 100 | হাইতি | [হাইতিয়ান ক্রেওল (Kreyòl)](../ht/README.md) | `ht` | ~12 মিলিয়ন | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 101 | হাঙ্গেরি | [হাঙ্গেরীয় (Magyar)](../hu/README.md) | `hu` | ~13 মিলিয়ন | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 102 | ভারত | [মারাঠি (मराठी)](../mr/README.md) | `mr` | ~95 মিলিয়ন | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | ভারত | [হিন্দি (हिन्दी)](../hin/README.md) | `hin` | ~610 মিলিয়ন | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | ভারত | [অসমীয়া](../as/README.md) | `as` | ~15 মিলিয়ন | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | ভারত | [গুজরাটি (ગુજરાતી)](../gu/README.md) | `gu` | ~60 মিলিয়ন | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | ভারত | [ওড়িয়া (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 মিলিয়ন | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | ভারত, শ্রীলঙ্কা, সিঙ্গাপুর | [তামিল (தமிழ்)](../tam/README.md) | `tam` | ~85 মিলিয়ন | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | ভারত | [তেলুগু (తెలుగు)](../te/README.md) | `te` | ~95 মিলিয়ন | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | ভারত | [কন্নড় (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 মিলিয়ন | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | ভারত | [মালায়ালাম (മലയാളം)](../ml/README.md) | `ml` | ~38 মিলিয়ন | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
