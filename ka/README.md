# ბიბლია — ქართული (`ka`)

- **ენის კოდი**: `ka`
- **XML ფაილი**: [`kabible.xml`](./kabible.xml) (9.25 MB)
- **ქვეყნები**: საქართველო
- **მოსაუბრეები**: ~4 მლნ
- **თარგმანი**: Georgian Patriarchate
- **შემადგენლობა**: **66 წიგნი**, **1191 თავი**, **31 319 მუხლი**

## XML ფორმატი (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="ka">ბიბლია — Georgian Patriarchate</version>
	</descripion>
	<chapterviews>
		<chapter name="თავი"/>
		<psalom name="ფსალმუნნი"/>
	</chapterviews>
	<booknames>
		<book name="დაბადება" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">თავდაპირველად ღმერთმა შექმნა ცა და მიწა.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("kabible.xml")  # XML ფაილის ჩატვირთვა
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # წიგნი 1, თავი 1, მუხლი 1
```

## მსოფლიო დაფარვის რუკა (110 ენა)

![მსოფლიო დაფარვის რუკა (110 ენა)](../world_coverage_110.svg)

## პროექტის ყველა 110 ენა (ქვეყნების მიხედვით)

| # | ქვეყანა | ენა | ენის კოდი | მოსაუბრეები | თავები / მუხლები | XML | თარგმანი |
|---:|---|---|---|---:|---:|---|---|
| 1 | ავღანეთი, პაკისტანი | [Პუშტუ (پښتو)](../ps/README.md) | `ps` | ~55 მლნ | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | აზერბაიჯანი | [Აზერბაიჯანული (Azərbaycan)](../az/README.md) | `az` | ~35 მლნ | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 3 | ალბანეთი, კოსოვო | [Ალბანური (Shqip)](../sq/README.md) | `sq` | ~7.5 მლნ | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 4 | ამერიკის შეერთებული შტატები, გაერთიანებული სამეფო, კანადა, ავსტრალია | [Ინგლისური (English)](../en/README.md) | `en` | ~1 500 მლნ | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 5 | ახალი ზელანდია | [Მაორი (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 მლნ | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 6 | ბანგლადეში, ინდოეთი | [Ბენგალური (বাংলা)](../bn/README.md) | `bn` | ~270 მლნ | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 7 | ბელარუსი | [Ბელარუსული (Беларуская)](../be/README.md) | `be` | ~6 მლნ | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 8 | ბოსნია და ჰერცეგოვინა | [Ბოსნიური (Bosanski)](../bs/README.md) | `bs` | ~2.5 მლნ | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 9 | ბრაზილია, პორტუგალია, ანგოლა, მოზამბიკი | [Პორტუგალიური (Português)](../pt/README.md) | `pt` | ~265 მლნ | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 10 | ბულგარეთი | [Ბულგარული (Български)](../bg/README.md) | `bg` | ~8 მლნ | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 11 | გაერთიანებული სამეფო | [Უელსური (Cymraeg)](../cy/README.md) | `cy` | ~0.9 მლნ | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 12 | გაერთიანებული სამეფო | [Შოტლანდიური გელური (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 მლნ | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 13 | გერმანია, ავსტრია, შვეიცარია | [Გერმანული (Deutsch)](../de/README.md) | `de` | ~130 მლნ | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 14 | დანია, გრენლანდია | [Დანიური (Dansk)](../da/README.md) | `da` | ~6 მლნ | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 15 | ეგვიპტე, საუდის არაბეთი, ერაყი, მაროკო | [Არაბული (العربية)](../ara/README.md) | `ara` | ~380 მლნ | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 16 | ეთიოპია, კენია | [Ორომო (Afaan Oromoo)](../om/README.md) | `om` | ~40 მლნ | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 17 | ეთიოპია | [Ამჰარული (አማርኛ)](../am/README.md) | `am` | ~57 მლნ | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 18 | ერიტრეა, ეთიოპია | [Ტიგრინია (ትግርኛ)](../ti/README.md) | `ti` | ~9 მლნ | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 19 | ესპანეთი, ანდორა | [Კატალანური (Català)](../ca/README.md) | `ca` | ~10 მლნ | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 20 | ესპანეთი, მექსიკა, არგენტინა, კოლუმბია | [Ესპანური (Español)](../es/README.md) | `es` | ~560 მლნ | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 21 | ესპანეთი, საფრანგეთი | [Ბასკური (Euskara)](../eu/README.md) | `eu` | ~0.8 მლნ | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 22 | ესპანეთი | [Გალისიური (Galego)](../gl/README.md) | `gl` | ~2.4 მლნ | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 23 | ესტონეთი | [Ესტონური (Eesti)](../et/README.md) | `et` | ~1.1 მლნ | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 24 | ვიეტნამი | [Ვიეტნამური (Tiếng Việt)](../vi/README.md) | `vi` | ~86 მლნ | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 25 | ზიმბაბვე, მოზამბიკი | [Შონა (chiShona)](../sn/README.md) | `sn` | ~14 მლნ | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 26 | თურქეთი, ერაყი, ირანი, სირია | [Ქურთული (Kurdî)](../ku/README.md) | `ku` | ~30 მლნ | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 27 | თურქეთი, კვიპროსი | [Თურქული (Türkçe)](../tr/README.md) | `tr` | ~88 მლნ | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 28 | თურქმენეთი | [Თურქმენული (Türkmençe)](../tk/README.md) | `tk` | ~7 მლნ | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 29 | იაპონია | [Იაპონური (日本語)](../jap/README.md) | `jap` | ~125 მლნ | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 30 | ინდონეზია | [Ინდონეზიური (Bahasa Indonesia)](../id/README.md) | `id` | ~200 მლნ | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 31 | ინდონეზია | [Იავური (Basa Jawa)](../jv/README.md) | `jv` | ~80 მლნ | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 32 | ინდონეზია | [Სუნდური (Basa Sunda)](../su/README.md) | `su` | ~42 მლნ | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 33 | ირანი, ავღანეთი | [Სპარსული (فارسی)](../fa/README.md) | `fa` | ~110 მლნ | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 34 | ირლანდია | [Ირლანდიური (Gaeilge)](../ga/README.md) | `ga` | ~1.8 მლნ | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 35 | ისლანდია | [Ისლანდიური (Íslenska)](../is/README.md) | `is` | ~0.38 მლნ | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 36 | ისრაელი | [Ებრაული (עברית)](../heb/README.md) | `heb` | ~9.5 მლნ | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 37 | იტალია, შვეიცარია | [Იტალიური (Italiano)](../it/README.md) | `it` | ~68 მლნ | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 38 | კამბოჯა | [Ქმერული (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 მლნ | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 39 | კონგო - კინშასა, კონგო - ბრაზავილი | [Ლინგალა (Lingála)](../ln/README.md) | `ln` | ~40 მლნ | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 40 | ლაოსი | [Ლაოსური (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 მლნ | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 41 | ლატვია | [Ლატვიური (Latviešu)](../lv/README.md) | `lv` | ~1.8 მლნ | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 42 | ლიეტუვა | [Ლიეტუვური (Lietuvių)](../lt/README.md) | `lt` | ~3 მლნ | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 43 | მადაგასკარი | [Მალაგასიური (Malagasy)](../mg/README.md) | `mg` | ~25 მლნ | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 44 | მალაიზია, ბრუნეი, სინგაპური | [Მალაიური (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 მლნ | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 45 | მალტა | [Მალტური (Malti)](../mt/README.md) | `mt` | ~0.5 მლნ | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 46 | მიანმარი (ბირმა) | [Ბირმული (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 მლნ | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 47 | მონღოლეთი, ჩინეთი | [Მონღოლური (Монгол)](../mn/README.md) | `mn` | ~6 მლნ | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 48 | ნეპალი, ინდოეთი, ბუტანი | [Ნეპალური (नेपाली)](../ne/README.md) | `ne` | ~25 მლნ | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 49 | ნიგერია, ნიგერი, განა | [Ჰაუსა (Hausa)](../ha/README.md) | `ha` | ~75 მლნ | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 50 | ნიგერია | [Იგბო (Igbo)](../ig/README.md) | `ig` | ~30 მლნ | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 51 | ნიგერია, ბენინი, ტოგო | [Იორუბა (Yorùbá)](../yo/README.md) | `yo` | ~45 მლნ | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 52 | ნიდერლანდები, ბელგია, სურინამი | [Ნიდერლანდური (Nederlands)](../du/README.md) | `du` | ~25 მლნ | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 53 | ნორვეგია | [Ნორვეგიული (Norsk)](../no/README.md) | `no` | ~5.5 მლნ | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 54 | პაკისტანი, ინდოეთი | [Ურდუ (اردو)](../ur/README.md) | `ur` | ~230 მლნ | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 55 | პაკისტანი, ინდოეთი | [Სინდჰური (سنڌي)](../sd/README.md) | `sd` | ~35 მლნ | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 56 | პაკისტანი, ინდოეთი | [Პენჯაბური (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 მლნ | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 57 | პარაგვაი, არგენტინა | [Გუარანი (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 მლნ | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 58 | პერუ, ბოლივია, ეკვადორი | [Კეჩუა (Runasimi)](../qu/README.md) | `qu` | ~8 მლნ | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 59 | პოლონეთი | [Პოლონური (Polski)](../pl/README.md) | `pl` | ~40 მლნ | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 60 | რუანდა, უგანდა, კონგო - კინშასა | [Კინიარუანდა (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 მლნ | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 61 | რუმინეთი, მოლდოვა | [Რუმინული (Română)](../ro/README.md) | `ro` | ~24 მლნ | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 62 | რუსეთი | [Ბაშკირული (Башҡортса)](../ba/README.md) | `ba` | ~1.2 მლნ | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 63 | რუსეთი | [Ჩეჩნური (Нохчийн)](../ce/README.md) | `ce` | ~1.5 მლნ | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 64 | რუსეთი, ბელარუსი, ყაზახეთი | [Რუსული (Русский)](../ru/README.md) | `ru` | ~255 მლნ | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 65 | რუსეთი, ბელარუსი, უკრაინა, სერბეთი | [Საეკლესიო სლავური (Словѣ́ньскъ)](../cu/README.md) | `cu` | საეკლესიო | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 66 | რუსეთი | [Თათრული (Татарча)](../tt/README.md) | `tt` | ~5 მლნ | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 67 | რუსეთი | [Ჩუვაშური (Чӑвашла)](../cv/README.md) | `cv` | ~1 მლნ | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 68 | საბერძნეთი, კვიპროსი | [Ბერძნული (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 მლნ | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 69 | საერთაშორისო | [Ესპერანტო (Esperanto)](../eo/README.md) | `eo` | ~2 მლნ | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 70 | სამხრეთ აფრიკის რესპუბლიკა, ნამიბია | [Აფრიკაანსი (Afrikaans)](../af/README.md) | `af` | ~17 მლნ | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 71 | სამხრეთ აფრიკის რესპუბლიკა | [Ქჰოსა (isiXhosa)](../xh/README.md) | `xh` | ~20 მლნ | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 72 | სამხრეთ აფრიკის რესპუბლიკა | [Ზულუ (isiZulu)](../zu/README.md) | `zu` | ~28 მლნ | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 73 | სამხრეთ კორეა, ჩრდილოეთ კორეა | [Კორეული (한국어)](../ko/README.md) | `ko` | ~82 მლნ | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 74 | საფრანგეთი, ბელგია, შვეიცარია, კანადა | [Ფრანგული (Français)](../fr/README.md) | `fr` | ~310 მლნ | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 75 | საქართველო | **▶ ქართული** | `ka` | ~4 მლნ | 1191 / 31 319 | [`kabible.xml`](./kabible.xml) | Georgian Patriarchate |
| 76 | სერბეთი, მონტენეგრო, ბოსნია და ჰერცეგოვინა | [Სერბული (Српски)](../sr/README.md) | `sr` | ~9 მლნ | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 77 | სირია, ერაყი, ლიბანი | [Სირიული (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | საეკლესიო | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 78 | სლოვაკეთი | [Სლოვაკური (Slovenčina)](../sk/README.md) | `sk` | ~5.4 მლნ | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 79 | სლოვენია | [Სლოვენური (Slovenščina)](../sl/README.md) | `sl` | ~2.5 მლნ | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 80 | სომალი, ეთიოპია, ჯიბუტი | [Სომალიური (Soomaali)](../so/README.md) | `so` | ~22 მლნ | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 81 | სომხეთი | [Სომხური (Հայերեն)](../hy/README.md) | `hy` | ~6 მლნ | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 82 | ტაილანდი | [Ტაი (ไทย)](../th/README.md) | `th` | ~61 მლნ | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 83 | ტანზანია, კენია, უგანდა, კონგო - კინშასა | [Სუაჰილი (Kiswahili)](../sw/README.md) | `sw` | ~100 მლნ | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 84 | ტაჯიკეთი | [Ტაჯიკური (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 მლნ | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 85 | უზბეკეთი, ავღანეთი | [Უზბეკური (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 მლნ | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 86 | უკრაინა | [Უკრაინული (Українська)](../uk/README.md) | `uk` | ~35 მლნ | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 87 | უნგრეთი | [Უნგრული (Magyar)](../hu/README.md) | `hu` | ~13 მლნ | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 88 | ფილიპინები | [Სებუანო (Cebuano)](../ceb/README.md) | `ceb` | ~25 მლნ | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 89 | ფილიპინები | [Ფილიპინური (Tagalog)](../tl/README.md) | `tl` | ~83 მლნ | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 90 | ფინეთი | [Ფინური (Suomi)](../fi/README.md) | `fi` | ~5.5 მლნ | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 91 | ქალაქი ვატიკანი | [Ლათინური (Latina)](../la/README.md) | `la` | საეკლესიო | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 92 | ყაზახეთი | [Ყაზახური (Қазақша)](../kk/README.md) | `kk` | ~16 მლნ | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 93 | ყირგიზეთი | [Ყირგიზული (Кыргызча)](../ky/README.md) | `ky` | ~5 მლნ | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 94 | შვედეთი, ფინეთი | [Შვედური (Svenska)](../sv/README.md) | `sv` | ~10.5 მლნ | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 95 | შრი-ლანკა | [Სინჰალური (සිංහල)](../si/README.md) | `si` | ~17 მლნ | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 96 | ჩეხეთი | [Ჩეხური (Čeština)](../cs/README.md) | `cs` | ~10.7 მლნ | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 97 | ჩინეთი, ყაზახეთი | [Უიღურული (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 მლნ | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 98 | ჩინეთი, ტაივანი, სინგაპური | [Ჩინური (中文)](../zh/README.md) | `zh` | ~1 140 მლნ | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 99 | ჩრდილოეთ მაკედონია | [Მაკედონური (Македонски)](../mk/README.md) | `mk` | ~2 მლნ | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 100 | ხორვატია, ბოსნია და ჰერცეგოვინა | [Ხორვატული (Hrvatski)](../hr/README.md) | `hr` | ~5.5 მლნ | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 101 | ჰაიტი | [Ჰაიტიური კრეოლი (Kreyòl)](../ht/README.md) | `ht` | ~12 მლნ | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 102 | ინდოეთი | [Მარათჰი (मराठी)](../mr/README.md) | `mr` | ~95 მლნ | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | ინდოეთი | [Ჰინდი (हिन्दी)](../hin/README.md) | `hin` | ~610 მლნ | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | ინდოეთი | [Ასამური (অসমীয়া)](../as/README.md) | `as` | ~15 მლნ | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | ინდოეთი | [Გუჯარათი (ગુજરાતી)](../gu/README.md) | `gu` | ~60 მლნ | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | ინდოეთი | [Ორია (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 მლნ | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | ინდოეთი, შრი-ლანკა, სინგაპური | [Ტამილური (தமிழ்)](../tam/README.md) | `tam` | ~85 მლნ | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | ინდოეთი | [Ტელუგუ (తెలుగు)](../te/README.md) | `te` | ~95 მლნ | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | ინდოეთი | [Კანადა (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 მლნ | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | ინდოეთი | [Მალაიალამური (മലയാളം)](../ml/README.md) | `ml` | ~38 მლნ | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
