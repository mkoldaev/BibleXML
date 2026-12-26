# ബൈബിൾ — മലയാളം (`ml`)

- **ഭാഷാ കോഡ്**: `ml`
- **XML ഫയൽ**: [`mlbible.xml`](./mlbible.xml) (11.39 MB)
- **രാജ്യങ്ങൾ**: ഇന്ത്യ
- **സംസാരിക്കുന്നവർ**: ~38 ദശലക്ഷം
- **വിവർത്തനം**: Satyavedapustakam (1910)
- **ഉള്ളടക്കം**: **66 പുസ്തകങ്ങൾ**, **1189 അധ്യായങ്ങൾ**, **31 098 വാക്യങ്ങൾ**

## XML ഫോർമാറ്റ് (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="ml">ബൈബിൾ — Satyavedapustakam (1910)</version>
	</descripion>
	<chapterviews>
		<chapter name="അദ്ധ്യായം"/>
		<psalom name="സങ്കീർത്തനങ്ങൾ"/>
	</chapterviews>
	<booknames>
		<book name="Genesis" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">ആദിയിൽ ദൈവം ആകാശവും ഭൂമിയും സൃഷ്ടിച്ചു.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("mlbible.xml")  # XML ഫയൽ ലോഡ് ചെയ്യുക
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # പുസ്തകം 1, അദ്ധ്യായം 1, വാക്യം 1 കാണിക്കുക
```

## ലോക ഭൂപടം (110 ഭാഷകൾ)

![ലോക ഭൂപടം (110 ഭാഷകൾ)](../world_coverage_110.svg)

## പദ്ധതിയിലെ എല്ലാ 110 ഭാഷകളും (രാജ്യങ്ങൾ അനുസരിച്ച്)

| # | രാജ്യം | ഭാഷ | ഭാഷാ കോഡ് | സംസാരിക്കുന്നവർ | അധ്യായങ്ങൾ / വാക്യങ്ങൾ | XML | വിവർത്തനം |
|---:|---|---|---|---:|---:|---|---|
| 1 | അന്താരാഷ്ട്ര | [എസ്‌പരാന്റോ (Esperanto)](../eo/README.md) | `eo` | ~2 ദശലക്ഷം | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 2 | അഫ്‌ഗാനിസ്ഥാൻ, പാക്കിസ്ഥാൻ | [പഷ്‌തോ (پښتو)](../ps/README.md) | `ps` | ~55 ദശലക്ഷം | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 3 | അമേരിക്കൻ ഐക്യനാടുകൾ, യുണൈറ്റഡ് കിംഗ്ഡം, കാനഡ, ഓസ്‌ട്രേലിയ | [ഇംഗ്ലീഷ് (English)](../en/README.md) | `en` | ~1 500 ദശലക്ഷം | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 4 | അയർലൻഡ് | [ഐറിഷ് (Gaeilge)](../ga/README.md) | `ga` | ~1.8 ദശലക്ഷം | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 5 | അസർബൈജാൻ | [അസർബൈജാനി (Azərbaycan)](../az/README.md) | `az` | ~35 ദശലക്ഷം | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 6 | അർമേനിയ | [അർമേനിയൻ (Հայերեն)](../hy/README.md) | `hy` | ~6 ദശലക്ഷം | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 7 | അൽബേനിയ, കൊസോവൊ | [അൽബേനിയൻ (Shqip)](../sq/README.md) | `sq` | ~7.5 ദശലക്ഷം | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 8 | ഇന്തോനേഷ്യ | [ഇന്തോനേഷ്യൻ (Bahasa Indonesia)](../id/README.md) | `id` | ~200 ദശലക്ഷം | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 9 | ഇന്തോനേഷ്യ | [ജാവനീസ് (Basa Jawa)](../jv/README.md) | `jv` | ~80 ദശലക്ഷം | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 10 | ഇന്തോനേഷ്യ | [സുണ്ടാനീസ് (Basa Sunda)](../su/README.md) | `su` | ~42 ദശലക്ഷം | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 11 | ഇറാൻ, അഫ്‌ഗാനിസ്ഥാൻ | [പേർഷ്യൻ (فارسی)](../fa/README.md) | `fa` | ~110 ദശലക്ഷം | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 12 | ഇറ്റലി, സ്വിറ്റ്സർലാൻഡ് | [ഇറ്റാലിയൻ (Italiano)](../it/README.md) | `it` | ~68 ദശലക്ഷം | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 13 | ഇസ്രായേൽ | [ഹീബ്രു (עברית)](../heb/README.md) | `heb` | ~9.5 ദശലക്ഷം | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 14 | ഈജിപ്ത്, സൗദി അറേബ്യ, ഇറാഖ്, മൊറോക്കൊ | [അറബിക് (العربية)](../ara/README.md) | `ara` | ~380 ദശലക്ഷം | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 15 | ഉക്രെയ്‌ൻ | [ഉക്രേനിയൻ (Українська)](../uk/README.md) | `uk` | ~35 ദശലക്ഷം | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 16 | ഉസ്‌ബെക്കിസ്ഥാൻ, അഫ്‌ഗാനിസ്ഥാൻ | [ഉസ്‌ബെക്ക് (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 ദശലക്ഷം | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 17 | എത്യോപ്യ, കെനിയ | [ഒറോമോ (Afaan Oromoo)](../om/README.md) | `om` | ~40 ദശലക്ഷം | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 18 | എത്യോപ്യ | [അംഹാരിക് (አማርኛ)](../am/README.md) | `am` | ~57 ദശലക്ഷം | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 19 | എറിത്രിയ, എത്യോപ്യ | [ടൈഗ്രിന്യ (ትግርኛ)](../ti/README.md) | `ti` | ~9 ദശലക്ഷം | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 20 | എസ്റ്റോണിയ‍ | [എസ്റ്റോണിയൻ (Eesti)](../et/README.md) | `et` | ~1.1 ദശലക്ഷം | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 21 | ഐസ്‌ലാന്റ് | [ഐസ്‌ലാൻഡിക് (Íslenska)](../is/README.md) | `is` | ~0.38 ദശലക്ഷം | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 22 | കംബോഡിയ | [ഖമെർ (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 ദശലക്ഷം | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 23 | കസാഖിസ്ഥാൻ | [കസാഖ് (Қазақша)](../kk/README.md) | `kk` | ~16 ദശലക്ഷം | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 24 | കിർഗിസ്ഥാൻ | [കിർഗിസ് (Кыргызча)](../ky/README.md) | `ky` | ~5 ദശലക്ഷം | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 25 | കോംഗോ - കിൻഷാസ, കോംഗോ - ബ്രാസവില്ലി | [ലിംഗാല (Lingála)](../ln/README.md) | `ln` | ~40 ദശലക്ഷം | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 26 | ക്രൊയേഷ്യ, ബോസ്നിയയും ഹെർസഗോവിനയും | [ക്രൊയേഷ്യൻ (Hrvatski)](../hr/README.md) | `hr` | ~5.5 ദശലക്ഷം | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 27 | ഗ്രീസ്, സൈപ്രസ് | [ഗ്രീക്ക് (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 ദശലക്ഷം | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 28 | ചെക്കിയ | [ചെക്ക് (Čeština)](../cs/README.md) | `cs` | ~10.7 ദശലക്ഷം | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 29 | ചൈന, കസാഖിസ്ഥാൻ | [ഉയ്ഘുർ (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 ദശലക്ഷം | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 30 | ചൈന, തായ്‌വാൻ, സിംഗപ്പൂർ | [ചൈനീസ് (中文)](../zh/README.md) | `zh` | ~1 140 ദശലക്ഷം | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 31 | ജപ്പാൻ | [ജാപ്പനീസ് (日本語)](../jap/README.md) | `jap` | ~125 ദശലക്ഷം | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 32 | ജോർജ്ജിയ | [ജോർജിയൻ (ქართული)](../ka/README.md) | `ka` | ~4 ദശലക്ഷം | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 33 | ജർമ്മനി, ഓസ്ട്രിയ, സ്വിറ്റ്സർലാൻഡ് | [ജർമ്മൻ (Deutsch)](../de/README.md) | `de` | ~130 ദശലക്ഷം | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 34 | ടാൻസാനിയ, കെനിയ, ഉഗാണ്ട, കോംഗോ - കിൻഷാസ | [സ്വാഹിലി (Kiswahili)](../sw/README.md) | `sw` | ~100 ദശലക്ഷം | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 35 | ഡെൻമാർക്ക്, ഗ്രീൻലാൻറ് | [ഡാനിഷ് (Dansk)](../da/README.md) | `da` | ~6 ദശലക്ഷം | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 36 | താജിക്കിസ്ഥാൻ | [താജിക് (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 ദശലക്ഷം | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 37 | തായ്‌ലാൻഡ് | [തായ് (ไทย)](../th/README.md) | `th` | ~61 ദശലക്ഷം | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 38 | തുർക്കി, ഇറാഖ്, ഇറാൻ, സിറിയ | [കുർദ്ദിഷ് (Kurdî)](../ku/README.md) | `ku` | ~30 ദശലക്ഷം | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 39 | തുർക്കി, സൈപ്രസ് | [ടർക്കിഷ് (Türkçe)](../tr/README.md) | `tr` | ~88 ദശലക്ഷം | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 40 | തുർക്ക്മെനിസ്ഥാൻ | [തുർക്‌മെൻ (Türkmençe)](../tk/README.md) | `tk` | ~7 ദശലക്ഷം | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 41 | ദക്ഷിണകൊറിയ, ഉത്തരകൊറിയ | [കൊറിയൻ (한국어)](../ko/README.md) | `ko` | ~82 ദശലക്ഷം | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 42 | ദക്ഷിണാഫ്രിക്ക, നമീബിയ | [ആഫ്രിക്കാൻസ് (Afrikaans)](../af/README.md) | `af` | ~17 ദശലക്ഷം | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 43 | ദക്ഷിണാഫ്രിക്ക | [ഖോസ (isiXhosa)](../xh/README.md) | `xh` | ~20 ദശലക്ഷം | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 44 | ദക്ഷിണാഫ്രിക്ക | [സുലു (isiZulu)](../zu/README.md) | `zu` | ~28 ദശലക്ഷം | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 45 | നെതർലാൻഡ്‌സ്, ബെൽജിയം, സുരിനാം | [ഡച്ച് (Nederlands)](../du/README.md) | `du` | ~25 ദശലക്ഷം | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 46 | നേപ്പാൾ, ഇന്ത്യ, ഭൂട്ടാൻ | [നേപ്പാളി (नेपाली)](../ne/README.md) | `ne` | ~25 ദശലക്ഷം | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 47 | നൈജീരിയ, നൈജർ, ഘാന | [ഹൗസ (Hausa)](../ha/README.md) | `ha` | ~75 ദശലക്ഷം | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 48 | നൈജീരിയ | [ഇഗ്ബോ (Igbo)](../ig/README.md) | `ig` | ~30 ദശലക്ഷം | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 49 | നൈജീരിയ, ബെനിൻ, ടോഗോ | [യൊറൂബാ (Yorùbá)](../yo/README.md) | `yo` | ~45 ദശലക്ഷം | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 50 | നോർത്ത് മാസിഡോണിയ | [മാസിഡോണിയൻ (Македонски)](../mk/README.md) | `mk` | ~2 ദശലക്ഷം | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 51 | നോർവെ | [നോർവീജിയൻ (Norsk)](../no/README.md) | `no` | ~5.5 ദശലക്ഷം | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 52 | ന്യൂസിലാൻറ് | [മവോറി (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 ദശലക്ഷം | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 53 | പരാഗ്വേ, അർജന്റീന | [ഗ്വരനീ (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 ദശലക്ഷം | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 54 | പാക്കിസ്ഥാൻ, ഇന്ത്യ | [ഉറുദു (اردو)](../ur/README.md) | `ur` | ~230 ദശലക്ഷം | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 55 | പാക്കിസ്ഥാൻ, ഇന്ത്യ | [സിന്ധി (سنڌي)](../sd/README.md) | `sd` | ~35 ദശലക്ഷം | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 56 | പാക്കിസ്ഥാൻ, ഇന്ത്യ | [പഞ്ചാബി (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 ദശലക്ഷം | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 57 | പെറു, ബൊളീവിയ, ഇക്വഡോർ | [ക്വെച്ചുവ (Runasimi)](../qu/README.md) | `qu` | ~8 ദശലക്ഷം | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 58 | പോളണ്ട് | [പോളിഷ് (Polski)](../pl/README.md) | `pl` | ~40 ദശലക്ഷം | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 59 | ഫിലിപ്പീൻസ് | [സെബുവാനോ (Cebuano)](../ceb/README.md) | `ceb` | ~25 ദശലക്ഷം | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 60 | ഫിലിപ്പീൻസ് | [ഫിലിപ്പിനോ (Tagalog)](../tl/README.md) | `tl` | ~83 ദശലക്ഷം | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 61 | ഫിൻലാൻഡ് | [ഫിന്നിഷ് (Suomi)](../fi/README.md) | `fi` | ~5.5 ദശലക്ഷം | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 62 | ഫ്രാൻസ്, ബെൽജിയം, സ്വിറ്റ്സർലാൻഡ്, കാനഡ | [ഫ്രഞ്ച് (Français)](../fr/README.md) | `fr` | ~310 ദശലക്ഷം | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 63 | ബംഗ്ലാദേശ്, ഇന്ത്യ | [ബംഗ്ലാ (বাংলা)](../bn/README.md) | `bn` | ~270 ദശലക്ഷം | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 64 | ബെലറൂസ് | [ബെലാറുഷ്യൻ (Беларуская)](../be/README.md) | `be` | ~6 ദശലക്ഷം | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 65 | ബോസ്നിയയും ഹെർസഗോവിനയും | [ബോസ്നിയൻ (Bosanski)](../bs/README.md) | `bs` | ~2.5 ദശലക്ഷം | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 66 | ബ്രസീൽ, പോർച്ചുഗൽ, അംഗോള, മൊസാംബിക്ക് | [പോർച്ചുഗീസ് (Português)](../pt/README.md) | `pt` | ~265 ദശലക്ഷം | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 67 | ബൾഗേറിയ | [ബൾഗേറിയൻ (Български)](../bg/README.md) | `bg` | ~8 ദശലക്ഷം | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 68 | മംഗോളിയ, ചൈന | [മംഗോളിയൻ (Монгол)](../mn/README.md) | `mn` | ~6 ദശലക്ഷം | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 69 | മഡഗാസ്കർ | [മലഗാസി (Malagasy)](../mg/README.md) | `mg` | ~25 ദശലക്ഷം | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 70 | മലേഷ്യ, ബ്രൂണൈ, സിംഗപ്പൂർ | [മലെയ് (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 ദശലക്ഷം | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 71 | മാൾട്ട | [മാൾട്ടീസ് (Malti)](../mt/README.md) | `mt` | ~0.5 ദശലക്ഷം | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 72 | മ്യാൻമാർ (ബർമ്മ) | [ബർമീസ് (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 ദശലക്ഷം | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 73 | യുണൈറ്റഡ് കിംഗ്ഡം | [വെൽഷ് (Cymraeg)](../cy/README.md) | `cy` | ~0.9 ദശലക്ഷം | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 74 | യുണൈറ്റഡ് കിംഗ്ഡം | [സ്കോട്ടിഷ് ഗൈലിക് (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 ദശലക്ഷം | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 75 | റഷ്യ | [ബഷ്ഖിർ (Башҡортса)](../ba/README.md) | `ba` | ~1.2 ദശലക്ഷം | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 76 | റഷ്യ | [ചെചൻ (Нохчийн)](../ce/README.md) | `ce` | ~1.5 ദശലക്ഷം | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 77 | റഷ്യ, ബെലറൂസ്, കസാഖിസ്ഥാൻ | [റഷ്യൻ (Русский)](../ru/README.md) | `ru` | ~255 ദശലക്ഷം | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 78 | റഷ്യ, ബെലറൂസ്, ഉക്രെയ്‌ൻ, സെർബിയ | [ചർച്ച് സ്ലാവിക് (Словѣ́ньскъ)](../cu/README.md) | `cu` | ആരാധനാ | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 79 | റഷ്യ | [ടാട്ടർ (Татарча)](../tt/README.md) | `tt` | ~5 ദശലക്ഷം | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 80 | റഷ്യ | [ചുവാഷ് (Чӑвашла)](../cv/README.md) | `cv` | ~1 ദശലക്ഷം | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 81 | റുവാണ്ട, ഉഗാണ്ട, കോംഗോ - കിൻഷാസ | [കിന്യാർവാണ്ട (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 ദശലക്ഷം | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 82 | റൊമാനിയ, മൾഡോവ | [റൊമാനിയൻ (Română)](../ro/README.md) | `ro` | ~24 ദശലക്ഷം | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 83 | ലാറ്റ്വിയ | [ലാറ്റ്വിയൻ (Latviešu)](../lv/README.md) | `lv` | ~1.8 ദശലക്ഷം | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 84 | ലാവോസ് | [ലാവോ (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 ദശലക്ഷം | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 85 | ലിത്വാനിയ | [ലിത്വാനിയൻ (Lietuvių)](../lt/README.md) | `lt` | ~3 ദശലക്ഷം | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 86 | വത്തിക്കാൻ | [ലാറ്റിൻ (Latina)](../la/README.md) | `la` | ആരാധനാ | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 87 | വിയറ്റ്നാം | [വിയറ്റ്നാമീസ് (Tiếng Việt)](../vi/README.md) | `vi` | ~86 ദശലക്ഷം | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 88 | ശ്രീലങ്ക | [സിംഹള (සිංහල)](../si/README.md) | `si` | ~17 ദശലക്ഷം | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 89 | സിംബാബ്‌വേ, മൊസാംബിക്ക് | [ഷോണ (chiShona)](../sn/README.md) | `sn` | ~14 ദശലക്ഷം | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 90 | സിറിയ, ഇറാഖ്, ലെബനൻ | [സുറിയാനി (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | ആരാധനാ | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 91 | സെർബിയ, മോണ്ടെനെഗ്രോ, ബോസ്നിയയും ഹെർസഗോവിനയും | [സെർബിയൻ (Српски)](../sr/README.md) | `sr` | ~9 ദശലക്ഷം | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 92 | സോമാലിയ, എത്യോപ്യ, ജിബൂത്തി | [സോമാലി (Soomaali)](../so/README.md) | `so` | ~22 ദശലക്ഷം | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 93 | സ്ലോവാക്യ | [സ്ലോവാക് (Slovenčina)](../sk/README.md) | `sk` | ~5.4 ദശലക്ഷം | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 94 | സ്ലോവേനിയ | [സ്ലോവേനിയൻ (Slovenščina)](../sl/README.md) | `sl` | ~2.5 ദശലക്ഷം | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 95 | സ്വീഡൻ, ഫിൻലാൻഡ് | [സ്വീഡിഷ് (Svenska)](../sv/README.md) | `sv` | ~10.5 ദശലക്ഷം | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 96 | സ്‌പെയിൻ, അൻഡോറ | [കറ്റാലാൻ (Català)](../ca/README.md) | `ca` | ~10 ദശലക്ഷം | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 97 | സ്‌പെയിൻ, മെക്സിക്കോ, അർജന്റീന, കൊളംബിയ | [സ്‌പാനിഷ് (Español)](../es/README.md) | `es` | ~560 ദശലക്ഷം | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 98 | സ്‌പെയിൻ, ഫ്രാൻസ് | [ബാസ്‌ക് (Euskara)](../eu/README.md) | `eu` | ~0.8 ദശലക്ഷം | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 99 | സ്‌പെയിൻ | [ഗലീഷ്യൻ (Galego)](../gl/README.md) | `gl` | ~2.4 ദശലക്ഷം | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 100 | ഹംഗറി | [ഹംഗേറിയൻ (Magyar)](../hu/README.md) | `hu` | ~13 ദശലക്ഷം | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 101 | ഹെയ്തി | [ഹെയ്‌തിയൻ ക്രിയോൾ (Kreyòl)](../ht/README.md) | `ht` | ~12 ദശലക്ഷം | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 102 | ഇന്ത്യ | [മറാത്തി (मराठी)](../mr/README.md) | `mr` | ~95 ദശലക്ഷം | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | ഇന്ത്യ | [ഹിന്ദി (हिन्दी)](../hin/README.md) | `hin` | ~610 ദശലക്ഷം | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | ഇന്ത്യ | [ആസ്സാമീസ് (অসমীয়া)](../as/README.md) | `as` | ~15 ദശലക്ഷം | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | ഇന്ത്യ | [ഗുജറാത്തി (ગુજરાતી)](../gu/README.md) | `gu` | ~60 ദശലക്ഷം | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | ഇന്ത്യ | [ഒഡിയ (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 ദശലക്ഷം | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | ഇന്ത്യ, ശ്രീലങ്ക, സിംഗപ്പൂർ | [തമിഴ് (தமிழ்)](../tam/README.md) | `tam` | ~85 ദശലക്ഷം | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | ഇന്ത്യ | [തെലുങ്ക് (తెలుగు)](../te/README.md) | `te` | ~95 ദശലക്ഷം | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | ഇന്ത്യ | [കന്നഡ (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 ദശലക്ഷം | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | ഇന്ത്യ | **▶ മലയാളം** | `ml` | ~38 ദശലക്ഷം | 1189 / 31 098 | [`mlbible.xml`](./mlbible.xml) | Satyavedapustakam (1910) |
