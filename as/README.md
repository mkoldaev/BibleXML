# বাইবেল — অসমীয়া (`as`)

- **ভাষাৰ ক'ড**: `as`
- **XML ফাইল**: [`asbible.xml`](./asbible.xml) (10.92 MB)
- **দেশসমূহ**: ভাৰত
- **ভাষী লোক**: ~15 নিযুত
- **অনুবাদ**: Assamese OV (BSI)
- **বিষয়বস্তু**: **66 খন কিতাপ**, **1189 অধ্যায়**, **31 093 পদ**

## XML ফৰ্মেট (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="as">বাইবেল — Assamese OV (BSI)</version>
	</descripion>
	<chapterviews>
		<chapter name="অধ্যায়"/>
		<psalom name="গীত"/>
	</chapterviews>
	<booknames>
		<book name="আদি" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">আদিতে ঈশ্বৰে আকাশ-মণ্ডল আৰু পৃথিৱী সৃষ্টি কৰিলে।</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("asbible.xml")  # XML ফাইল লোড কৰক
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # পুথি ১, অধ্যায় ১, পদ ১ প্ৰদৰ্শন কৰক
```

## বিশ্বব্যাপী বিস্তৃতিৰ মানচিত্ৰ (১১০ টা ভাষা)

![বিশ্বব্যাপী বিস্তৃতিৰ মানচিত্ৰ (১১০ টা ভাষা)](../world_coverage_110.svg)

## প্ৰকল্পৰ সকলো ১১০ টা ভাষা (দেশ অনুসৰি)

| # | দেশ | ভাষা | ভাষাৰ ক'ড | ভাষী লোক | অধ্যায় / পদ | XML | অনুবাদ |
|---:|---|---|---|---:|---:|---|---|
| 1 | আইচলেণ্ড | [আইচলেণ্ডিক (Íslenska)](../is/README.md) | `is` | ~0.38 নিযুত | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 2 | আজাৰবেইজান | [আজেৰবাইজানী (Azərbaycan)](../az/README.md) | `az` | ~35 নিযুত | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 3 | আন্তৰ্জাতিক | [এস্পেৰান্তো (Esperanto)](../eo/README.md) | `eo` | ~2 নিযুত | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 4 | আফগানিস্তান, পাকিস্তান | [পুস্ত (پښتو)](../ps/README.md) | `ps` | ~55 নিযুত | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 5 | আয়াৰলেণ্ড | [আইৰিচ (Gaeilge)](../ga/README.md) | `ga` | ~1.8 নিযুত | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 6 | আলবেনিয়া, কচ’ভ’ | [আলবেনীয় (Shqip)](../sq/README.md) | `sq` | ~7.5 নিযুত | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 7 | আৰ্মেনিয়া | [আৰ্মেনীয় (Հայերեն)](../hy/README.md) | `hy` | ~6 নিযুত | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 8 | ইউক্ৰেইন | [ইউক্ৰেইনীয় (Українська)](../uk/README.md) | `uk` | ~35 নিযুত | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 9 | ইজিপ্ত, চৌডি আৰবিয়া, ইৰাক, মৰক্কো | [আৰবী (العربية)](../ara/README.md) | `ara` | ~380 নিযুত | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 10 | ইজৰাইল | [হিব্ৰু (עברית)](../heb/README.md) | `heb` | ~9.5 নিযুত | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 11 | ইটালি, চুইজাৰলেণ্ড | [ইটালিয়ান (Italiano)](../it/README.md) | `it` | ~68 নিযুত | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 12 | ইণ্ডোনেচিয়া | [ইণ্ডোনেচিয় (Bahasa Indonesia)](../id/README.md) | `id` | ~200 নিযুত | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 13 | ইণ্ডোনেচিয়া | [জাভানী (Basa Jawa)](../jv/README.md) | `jv` | ~80 নিযুত | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 14 | ইণ্ডোনেচিয়া | [ছুণ্ডানীজ (Basa Sunda)](../su/README.md) | `su` | ~42 নিযুত | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 15 | ইথিঅ’পিয়া, কেনিয়া | [ওৰোমো (Afaan Oromoo)](../om/README.md) | `om` | ~40 নিযুত | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 16 | ইথিঅ’পিয়া | [আমহাৰিক (አማርኛ)](../am/README.md) | `am` | ~57 নিযুত | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 17 | ইষ্টোনিয়া | [এষ্টোনিয় (Eesti)](../et/README.md) | `et` | ~1.1 নিযুত | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 18 | ইৰান, আফগানিস্তান | [ফাৰ্ছী (فارسی)](../fa/README.md) | `fa` | ~110 নিযুত | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 19 | উজবেকিস্তান, আফগানিস্তান | [উজবেক (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 নিযুত | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 20 | উত্তৰ মেচিডোনীয়া | [মেচিডোনীয় (Македонски)](../mk/README.md) | `mk` | ~2 নিযুত | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 21 | এৰিত্ৰিয়া, ইথিঅ’পিয়া | [টিগৰিনিয়া (ትግርኛ)](../ti/README.md) | `ti` | ~9 নিযুত | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 22 | কঙ্গো - কিনচাছা, কঙ্গো - ব্রাজাভিল | [লিংগালা (Lingála)](../ln/README.md) | `ln` | ~40 নিযুত | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 23 | কম্বোডিয়া | [খমেৰ (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 নিযুত | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 24 | কাজাখাস্তান | [কাজাখ (Қазақша)](../kk/README.md) | `kk` | ~16 নিযুত | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 25 | কিৰ্গিজস্তান | [কিৰ্গিজ (Кыргызча)](../ky/README.md) | `ky` | ~5 নিযুত | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 26 | ক্ৰোৱেছিয়া, ব’ছনিয়া আৰু হাৰ্জেগ’ভিনা | [ক্ৰোৱেচিয়ান (Hrvatski)](../hr/README.md) | `hr` | ~5.5 নিযুত | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 27 | গ্ৰীচ, চাইপ্ৰাছ | [গ্ৰীক (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 নিযুত | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 28 | চিজেচিয়া | [চেক (Čeština)](../cs/README.md) | `cs` | ~10.7 নিযুত | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 29 | চিৰিয়া, ইৰাক, লেবানন | [চিৰিয়াক (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | ধৰ্মীয় | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 30 | চীন, কাজাখাস্তান | [উইঘুৰ (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 নিযুত | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 31 | চীন, টাইৱান, ছিংগাপুৰ | [চীনা (中文)](../zh/README.md) | `zh` | ~1 140 নিযুত | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 32 | চুইডেন, ফিনলেণ্ড | [ছুইডিচ (Svenska)](../sv/README.md) | `sv` | ~10.5 নিযুত | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 33 | চোমালিয়া, ইথিঅ’পিয়া, জিবুটি | [ছোমালি (Soomaali)](../so/README.md) | `so` | ~22 নিযুত | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 34 | ছাৰ্বিয়া, মণ্টেনেগ্ৰু, ব’ছনিয়া আৰু হাৰ্জেগ’ভিনা | [ছাৰ্বিয়ান (Српски)](../sr/README.md) | `sr` | ~9 নিযুত | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 35 | জাপান | [জাপানী (日本語)](../jap/README.md) | `jap` | ~125 নিযুত | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 36 | জাৰ্মানী, অষ্ট্ৰিয়া, চুইজাৰলেণ্ড | [জাৰ্মান (Deutsch)](../de/README.md) | `de` | ~130 নিযুত | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 37 | জিম্বাবৱে, ম’জামবিক | [চোনা (chiShona)](../sn/README.md) | `sn` | ~14 নিযুত | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 38 | জৰ্জিয়া | [জৰ্জিয়ান (ქართული)](../ka/README.md) | `ka` | ~4 নিযুত | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 39 | ডেনমাৰ্ক, গ্ৰীণলেণ্ড | [ডেনিচ (Dansk)](../da/README.md) | `da` | ~6 নিযুত | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 40 | তাজিকিস্তান | [তাজিক (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 নিযুত | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 41 | তাঞ্জানিয়া, কেনিয়া, উগাণ্ডা, কঙ্গো - কিনচাছা | [স্বাহিলি (Kiswahili)](../sw/README.md) | `sw` | ~100 নিযুত | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 42 | তুৰ্কমেনিস্তান | [তুৰ্কমেন (Türkmençe)](../tk/README.md) | `tk` | ~7 নিযুত | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 43 | তুৰ্কি, ইৰাক, ইৰান, চিৰিয়া | [কুৰ্ডিচ (Kurdî)](../ku/README.md) | `ku` | ~30 নিযুত | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 44 | তুৰ্কি, চাইপ্ৰাছ | [তুৰ্কী (Türkçe)](../tr/README.md) | `tr` | ~88 নিযুত | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 45 | থাইলেণ্ড | [থাই (ไทย)](../th/README.md) | `th` | ~61 নিযুত | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 46 | দক্ষিণ আফ্রিকা, নামিবিয়া | [আফ্ৰিকানছ্ (Afrikaans)](../af/README.md) | `af` | ~17 নিযুত | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 47 | দক্ষিণ আফ্রিকা | [হোছা (isiXhosa)](../xh/README.md) | `xh` | ~20 নিযুত | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 48 | দক্ষিণ আফ্রিকা | [ঝুলু (isiZulu)](../zu/README.md) | `zu` | ~28 নিযুত | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 49 | দক্ষিণ কোৰিয়া, উত্তৰ কোৰিয়া | [কোৰিয়ান (한국어)](../ko/README.md) | `ko` | ~82 নিযুত | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 50 | নাইজেৰিয়া, নাইজাৰ, ঘানা | [হাউছা (Hausa)](../ha/README.md) | `ha` | ~75 নিযুত | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 51 | নাইজেৰিয়া | [ইগ্বো (Igbo)](../ig/README.md) | `ig` | ~30 নিযুত | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 52 | নাইজেৰিয়া, বেনিন, টোগো | [ইউৰুবা (Yorùbá)](../yo/README.md) | `yo` | ~45 নিযুত | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 53 | নিউজিলেণ্ড | [মাওৰি (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 নিযুত | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 54 | নেডাৰলেণ্ড, বেলজিয়াম, ছুৰিনাম | [ডাচ (Nederlands)](../du/README.md) | `du` | ~25 নিযুত | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 55 | নেপাল, ভাৰত, ভুটান | [নেপালী (नेपाली)](../ne/README.md) | `ne` | ~25 নিযুত | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 56 | নৰৱে | [নৰৱেজিয়ান (Norsk)](../no/README.md) | `no` | ~5.5 নিযুত | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 57 | পাকিস্তান, ভাৰত | [উৰ্দু (اردو)](../ur/README.md) | `ur` | ~230 নিযুত | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 58 | পাকিস্তান, ভাৰত | [সিন্ধী (سنڌي)](../sd/README.md) | `sd` | ~35 নিযুত | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 59 | পাকিস্তান, ভাৰত | [পাঞ্জাবী (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 নিযুত | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 60 | পাৰাগুৱে, আৰ্জেণ্টিনা | [গুৱাৰাণী (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 নিযুত | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 61 | পেৰু, বলিভিয়া, ইকুৱেডৰ | [কুৱেচুৱা (Runasimi)](../qu/README.md) | `qu` | ~8 নিযুত | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 62 | পোলেণ্ড | [প’লিচ (Polski)](../pl/README.md) | `pl` | ~40 নিযুত | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 63 | ফিনলেণ্ড | [ফিনিচ (Suomi)](../fi/README.md) | `fi` | ~5.5 নিযুত | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 64 | ফিলিপাইনছ | [চিবুৱানো (Cebuano)](../ceb/README.md) | `ceb` | ~25 নিযুত | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 65 | ফিলিপাইনছ | [ফিলিপিনো (Tagalog)](../tl/README.md) | `tl` | ~83 নিযুত | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 66 | ফ্ৰান্স, বেলজিয়াম, চুইজাৰলেণ্ড, কানাডা | [ফ্ৰেন্স (Français)](../fr/README.md) | `fr` | ~310 নিযুত | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 67 | বাংলাদেশ, ভাৰত | [বাংলা](../bn/README.md) | `bn` | ~270 নিযুত | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 68 | বুলগেৰিয়া | [বুলগেৰীয় (Български)](../bg/README.md) | `bg` | ~8 নিযুত | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 69 | বেলাৰুছ | [বেলাৰুছীয় (Беларуская)](../be/README.md) | `be` | ~6 নিযুত | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 70 | ব্ৰাজিল, পৰ্তুগাল, এংগোলা, ম’জামবিক | [পৰ্তুগীজ (Português)](../pt/README.md) | `pt` | ~265 নিযুত | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 71 | ব’ছনিয়া আৰু হাৰ্জেগ’ভিনা | [বছনীয় (Bosanski)](../bs/README.md) | `bs` | ~2.5 নিযুত | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 72 | ভিয়েটনাম | [ভিয়েটনামী (Tiếng Việt)](../vi/README.md) | `vi` | ~86 নিযুত | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 73 | ভেটিকান চিটি | [লেটিন (Latina)](../la/README.md) | `la` | ধৰ্মীয় | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 74 | মঙ্গোলিয়া, চীন | [মংগোলীয় (Монгол)](../mn/README.md) | `mn` | ~6 নিযুত | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 75 | মাদাগাস্কাৰ | [মালাগাছী (Malagasy)](../mg/README.md) | `mg` | ~25 নিযুত | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 76 | মালয়েচিয়া, ব্ৰুনেই, ছিংগাপুৰ | [মালয় (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 নিযুত | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 77 | মাল্টা | [মাল্টিজ (Malti)](../mt/README.md) | `mt` | ~0.5 নিযুত | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 78 | মাৰ্কিন যুক্তৰাষ্ট্ৰ, সংযুক্ত ৰাজ্য, কানাডা, অষ্ট্ৰেলিয়া | [ইংৰাজী (English)](../en/README.md) | `en` | ~1 500 নিযুত | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 79 | ম্যানমাৰ (বাৰ্মা) | [বাৰ্মীজ (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 নিযুত | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 80 | লাওচ | [লাও (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 নিযুত | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 81 | লাটভিয়া | [লাটভিয়ান (Latviešu)](../lv/README.md) | `lv` | ~1.8 নিযুত | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 82 | লিথুৱানিয়া | [লিথুৱানিয়ান (Lietuvių)](../lt/README.md) | `lt` | ~3 নিযুত | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 83 | শ্রীলংকা | [সিংহলা (සිංහල)](../si/README.md) | `si` | ~17 নিযুত | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 84 | শ্লোভাকিয়া | [শ্লোভাক (Slovenčina)](../sk/README.md) | `sk` | ~5.4 নিযুত | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 85 | শ্লোভেনিয়া | [শ্লোভেনিয়ান (Slovenščina)](../sl/README.md) | `sl` | ~2.5 নিযুত | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 86 | সংযুক্ত ৰাজ্য | [ৱেলচ (Cymraeg)](../cy/README.md) | `cy` | ~0.9 নিযুত | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 87 | সংযুক্ত ৰাজ্য | [স্কটিচ গেইলিক (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 নিযুত | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 88 | স্পেইন, আন্দোৰা | [কাতালান (Català)](../ca/README.md) | `ca` | ~10 নিযুত | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 89 | স্পেইন, মেক্সিকো, আৰ্জেণ্টিনা, কলম্বিয়া | [স্পেনিচ (Español)](../es/README.md) | `es` | ~560 নিযুত | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 90 | স্পেইন, ফ্ৰান্স | [বাস্ক (Euskara)](../eu/README.md) | `eu` | ~0.8 নিযুত | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 91 | স্পেইন | [গেলিচিয়ান (Galego)](../gl/README.md) | `gl` | ~2.4 নিযুত | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 92 | হাংগেৰী | [হাঙ্গেৰিয়ান (Magyar)](../hu/README.md) | `hu` | ~13 নিযুত | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 93 | হাইটি | [হেইটিয়ান ক্ৰিয়ল (Kreyòl)](../ht/README.md) | `ht` | ~12 নিযুত | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 94 | ৰাছিয়া | [বাছখিৰ (Башҡортса)](../ba/README.md) | `ba` | ~1.2 নিযুত | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 95 | ৰাছিয়া | [চেচেন (Нохчийн)](../ce/README.md) | `ce` | ~1.5 নিযুত | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 96 | ৰাছিয়া, বেলাৰুছ, কাজাখাস্তান | [ৰাছিয়ান (Русский)](../ru/README.md) | `ru` | ~255 নিযুত | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 97 | ৰাছিয়া, বেলাৰুছ, ইউক্ৰেইন, ছাৰ্বিয়া | [চাৰ্চ শ্লেভিক (Словѣ́ньскъ)](../cu/README.md) | `cu` | ধৰ্মীয় | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 98 | ৰাছিয়া | [তাতাৰ (Татарча)](../tt/README.md) | `tt` | ~5 নিযুত | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 99 | ৰাছিয়া | [চুভাচ (Чӑвашла)](../cv/README.md) | `cv` | ~1 নিযুত | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 100 | ৰোমানিয়া, মোলডোভা | [ৰোমানীয় (Română)](../ro/README.md) | `ro` | ~24 নিযুত | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 101 | ৰোৱাণ্ডা, উগাণ্ডা, কঙ্গো - কিনচাছা | [কিনয়াৰোৱাণ্ডা (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 নিযুত | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 102 | ভাৰত | [মাৰাঠী (मराठी)](../mr/README.md) | `mr` | ~95 নিযুত | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | ভাৰত | [হিন্দী (हिन्दी)](../hin/README.md) | `hin` | ~610 নিযুত | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | ভাৰত | **▶ অসমীয়া** | `as` | ~15 নিযুত | 1189 / 31 093 | [`asbible.xml`](./asbible.xml) | Assamese OV (BSI) |
| 105 | ভাৰত | [গুজৰাটী (ગુજરાતી)](../gu/README.md) | `gu` | ~60 নিযুত | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | ভাৰত | [ওড়িয়া (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 নিযুত | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | ভাৰত, শ্রীলংকা, ছিংগাপুৰ | [তামিল (தமிழ்)](../tam/README.md) | `tam` | ~85 নিযুত | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | ভাৰত | [তেলুগু (తెలుగు)](../te/README.md) | `te` | ~95 নিযুত | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | ভাৰত | [কানাড়া (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 নিযুত | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | ভাৰত | [মালায়ালম (മലയാളം)](../ml/README.md) | `ml` | ~38 নিযুত | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
