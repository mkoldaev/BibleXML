# ශුද්ධ බයිබලය — සිංහල (`si`)

- **භාෂා කේතය**: `si`
- **XML ගොනුව**: [`sibible.xml`](./sibible.xml) (10.43 MB)
- **රටවල්**: ශ්‍රී ලංකාව
- **කථිකයන්**: ~17 මිලියන
- **පරිවර්තනය**: Sinhala NRSV
- **අන්තර්ගතය**: **66 පොත්**, **1189 පරිච්ඡේද**, **31 102 පද**

## XML ආකෘතිය (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="si">ශුද්ධ බයිබලය — Sinhala NRSV</version>
	</descripion>
	<chapterviews>
		<chapter name="පරිච්ඡේදය"/>
		<psalom name="ගීතාවලිය"/>
	</chapterviews>
	<booknames>
		<book name="උත්පත්ති" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">ආරම්භයේ දී දෙවියන් වහන්සේ අහසත් පොළොවත් මැවූ සේක.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("sibible.xml")  # XML ගොනුව පූරණය කරන්න
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # පොත 1, පරිච්ඡේදය 1, පදය 1 පෙන්වන්න
```

## ලෝක ආවරණ සිතියම (භාෂා 110)

![ලෝක ආවරණ සිතියම (භාෂා 110)](../world_coverage_110.svg)

## ව්‍යාපෘතියේ සියලුම භාෂා 110 (රට අනුව)

| # | රට | භාෂාව | භාෂා කේතය | කථිකයන් | පරිච්ඡේද / පද | XML | පරිවර්තනය |
|---:|---|---|---|---:|---:|---|---|
| 1 | අයර්ලන්තය | [අයර්ලන්ත (Gaeilge)](../ga/README.md) | `ga` | ~1.8 මිලියන | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 2 | අයිස්ලන්තය | [අයිස්ලන්ත (Íslenska)](../is/README.md) | `is` | ~0.38 මිලියන | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 3 | අසර්බයිජානය | [අසර්බයිජාන් (Azərbaycan)](../az/README.md) | `az` | ~35 මිලියන | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 4 | ආර්මේනියාව | [ආර්මේනියානු (Հայերեն)](../hy/README.md) | `hy` | ~6 මිලියන | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 5 | ඇල්බේනියාව, කොසෝවෝ | [ඇල්බේනියානු (Shqip)](../sq/README.md) | `sq` | ~7.5 මිලියන | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 6 | ඇෆ්ගනිස්ථානය, පාකිස්තානය | [පෂ්ටො (پښتو)](../ps/README.md) | `ps` | ~55 මිලියන | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 7 | ඉතාලිය, ස්විස්ටර්ලන්තය | [ඉතාලි (Italiano)](../it/README.md) | `it` | ~68 මිලියන | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 8 | ඉතියෝපියාව, කෙන්යාව | [ඔරොමෝ (Afaan Oromoo)](../om/README.md) | `om` | ~40 මිලියන | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 9 | ඉතියෝපියාව | [ඇම්හාරික් (አማርኛ)](../am/README.md) | `am` | ~57 මිලියන | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 10 | ඉන්දුනීසියාව | [ඉන්දුනීසියානු (Bahasa Indonesia)](../id/README.md) | `id` | ~200 මිලියන | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 11 | ඉන්දුනීසියාව | [ජාවා (Basa Jawa)](../jv/README.md) | `jv` | ~80 මිලියන | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 12 | ඉන්දුනීසියාව | [සන්ඩනීසියානු (Basa Sunda)](../su/README.md) | `su` | ~42 මිලියන | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 13 | ඉරානය, ඇෆ්ගනිස්ථානය | [පර්සියානු (فارسی)](../fa/README.md) | `fa` | ~110 මිලියන | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 14 | ඊජිප්තුව, සෞදි අරාබිය, ඉරාකය, මොරොක්කෝව | [අරාබි (العربية)](../ara/README.md) | `ara` | ~380 මිලියන | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 15 | ඊශ්‍රායලය | [හීබෲ (עברית)](../heb/README.md) | `heb` | ~9.5 මිලියන | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 16 | උතුරු මැසිඩෝනියාව | [මැසිඩෝනියානු (Македонски)](../mk/README.md) | `mk` | ~2 මිලියන | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 17 | උස්බෙකිස්ථානය, ඇෆ්ගනිස්ථානය | [උස්බෙක් (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 මිලියන | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 18 | එක්සත් ජනපදය, එක්සත් රාජධානිය, කැනඩාව, ඕස්ට්‍රේලියාව | [ඉංග්‍රීසි (English)](../en/README.md) | `en` | ~1 500 මිලියන | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 19 | එක්සත් රාජධානිය | [වෙල්ෂ් (Cymraeg)](../cy/README.md) | `cy` | ~0.9 මිලියන | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 20 | එක්සත් රාජධානිය | [ස්කොට්ටිශ් ගෙලික් (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 මිලියන | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 21 | එරිත්‍රියාව, ඉතියෝපියාව | [ටිග්‍රින්යා (ትግርኛ)](../ti/README.md) | `ti` | ~9 මිලියන | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 22 | එස්තෝනියාව | [එස්තෝනියානු (Eesti)](../et/README.md) | `et` | ~1.1 මිලියන | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 23 | කසකස්තානය | [කසාඛ් (Қазақша)](../kk/README.md) | `kk` | ~16 මිලියන | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 24 | ක්‍රොඒෂියාව, බොස්නියාව සහ හර්සගොවීනාව | [කෝඒෂියානු (Hrvatski)](../hr/README.md) | `hr` | ~5.5 මිලියන | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 25 | කාම්බෝජය | [කමර් (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 මිලියන | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 26 | කිර්ගිස්තානය | [කිර්ගිස් (Кыргызча)](../ky/README.md) | `ky` | ~5 මිලියන | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 27 | කොංගෝව (ඩීආර්සී), කොංගො - බ්‍රසාවිල් | [ලින්ගලා (Lingála)](../ln/README.md) | `ln` | ~40 මිලියන | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 28 | ග්‍රීසිය, සයිප්‍රසය | [ග්‍රීක (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 මිලියන | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 29 | චීනය, කසකස්තානය | [උයිගර් (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 මිලියන | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 30 | චීනය, තායිවානය, සිංගප්පූරුව | [චීන (中文)](../zh/README.md) | `zh` | ~1 140 මිලියන | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 31 | චෙචියාව | [චෙක් (Čeština)](../cs/README.md) | `cs` | ~10.7 මිලියන | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 32 | ජපානය | [ජපන් (日本語)](../jap/README.md) | `jap` | ~125 මිලියන | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 33 | ජර්මනිය, ඔස්ට්‍රියාව, ස්විස්ටර්ලන්තය | [ජර්මන් (Deutsch)](../de/README.md) | `de` | ~130 මිලියන | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 34 | ජාත්‍යන්තර | [එස්පැරන්ටෝ (Esperanto)](../eo/README.md) | `eo` | ~2 මිලියන | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 35 | ජෝර්ජියාව | [ජෝර්ජියානු (ქართული)](../ka/README.md) | `ka` | ~4 මිලියන | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 36 | ටජිකිස්තානය | [ටජික් (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 මිලියන | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 37 | ටර්ක්මෙනිස්ථානය | [ටර්ක්මෙන් (Türkmençe)](../tk/README.md) | `tk` | ~7 මිලියන | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 38 | ටැන්සානියාව, කෙන්යාව, උගන්ඩාව, කොංගෝව (ඩීආර්සී) | [ස්වාහිලි (Kiswahili)](../sw/README.md) | `sw` | ~100 මිලියන | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 39 | ඩෙන්මාර්කය, ග්‍රීන්ලන්තය | [ඩැනිශ් (Dansk)](../da/README.md) | `da` | ~6 මිලියන | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 40 | තායිලන්තය | [තායි (ไทย)](../th/README.md) | `th` | ~61 මිලියන | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 41 | තුර්කිය, ඉරාකය, ඉරානය, සිරියාව | [කුර්දි (Kurdî)](../ku/README.md) | `ku` | ~30 මිලියන | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 42 | තුර්කිය, සයිප්‍රසය | [තුර්කි (Türkçe)](../tr/README.md) | `tr` | ~88 මිලියන | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 43 | දකුණු අප්‍රිකාව, නැමීබියාව | [අෆ්‍රිකාන්ස් (Afrikaans)](../af/README.md) | `af` | ~17 මිලියන | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 44 | දකුණු අප්‍රිකාව | [ශෝසා (isiXhosa)](../xh/README.md) | `xh` | ~20 මිලියන | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 45 | දකුණු අප්‍රිකාව | [සුලු (isiZulu)](../zu/README.md) | `zu` | ~28 මිලියන | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 46 | දකුණු කොරියාව, උතුරු කොරියාව | [කොරියානු (한국어)](../ko/README.md) | `ko` | ~82 මිලියන | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 47 | නයිජීරියාව, නයිජර්, ඝානාව | [හෝසා (Hausa)](../ha/README.md) | `ha` | ~75 මිලියන | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 48 | නයිජීරියාව | [ඉග්බෝ (Igbo)](../ig/README.md) | `ig` | ~30 මිලියන | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 49 | නයිජීරියාව, බෙනින්, ටොගෝ | [යොරූබා (Yorùbá)](../yo/README.md) | `yo` | ~45 මිලියන | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 50 | නවසීලන්තය | [මාවොරි (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 මිලියන | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 51 | නෙදර්ලන්තය, බෙල්ජියම, සුරිනාමය | [ලන්දේසි (Nederlands)](../du/README.md) | `du` | ~25 මිලියන | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 52 | නේපාලය, ඉන්දියාව, භූතානය | [නේපාල (नेपाली)](../ne/README.md) | `ne` | ~25 මිලියන | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 53 | නෝර්වේ | [නෝර්වීජියානු (Norsk)](../no/README.md) | `no` | ~5.5 මිලියන | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 54 | ප්‍රංශය, බෙල්ජියම, ස්විස්ටර්ලන්තය, කැනඩාව | [ප්‍රංශ (Français)](../fr/README.md) | `fr` | ~310 මිලියන | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 55 | පාකිස්තානය, ඉන්දියාව | [උර්දු (اردو)](../ur/README.md) | `ur` | ~230 මිලියන | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 56 | පාකිස්තානය, ඉන්දියාව | [සින්ධි (سنڌي)](../sd/README.md) | `sd` | ~35 මිලියන | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 57 | පාකිස්තානය, ඉන්දියාව | [පන්ජාබි (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 මිලියන | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 58 | පැරගුවේ, ආර්ජෙන්ටිනාව | [ගුවාරනි (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 මිලියන | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 59 | පිලිපීනය | [සෙබුඅනො (Cebuano)](../ceb/README.md) | `ceb` | ~25 මිලියන | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 60 | පිලිපීනය | [පිලිපීන (Tagalog)](../tl/README.md) | `tl` | ~83 මිලියන | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 61 | පේරු, බොලීවියාව, ඉක්වදෝරය | [ක්වීචුවා (Runasimi)](../qu/README.md) | `qu` | ~8 මිලියන | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 62 | පෝලන්තය | [පෝලන්ත (Polski)](../pl/README.md) | `pl` | ~40 මිලියන | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 63 | බංග්ලාදේශය, ඉන්දියාව | [බෙංගාලි (বাংলা)](../bn/README.md) | `bn` | ~270 මිලියන | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 64 | බල්ගේරියාව | [බල්ගේරියානු (Български)](../bg/README.md) | `bg` | ~8 මිලියන | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 65 | බ්‍රසීලය, පෘතුගාලය, ඇන්ගෝලාව, මොසැම්බික් | [පෘතුගීසි (Português)](../pt/README.md) | `pt` | ~265 මිලියන | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 66 | බෙලරුස් | [බෙලරුසියානු (Беларуская)](../be/README.md) | `be` | ~6 මිලියන | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 67 | බොස්නියාව සහ හර්සගොවීනාව | [බොස්නියානු (Bosanski)](../bs/README.md) | `bs` | ~2.5 මිලියන | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 68 | මැඩගස්කරය | [මලගාසි (Malagasy)](../mg/README.md) | `mg` | ~25 මිලියන | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 69 | මැලේසියාව, බෲනායි, සිංගප්පූරුව | [මැලේ (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 මිලියන | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 70 | මියන්මාරය (බුරුමය) | [බුරුම (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 මිලියන | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 71 | මොන්ගෝලියාව, චීනය | [මොංගෝලියානු (Монгол)](../mn/README.md) | `mn` | ~6 මිලියන | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 72 | මෝල්ටාව | [මොල්ටිස් (Malti)](../mt/README.md) | `mt` | ~0.5 මිලියන | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 73 | යුක්රේනය | [යුක්රේනියානු (Українська)](../uk/README.md) | `uk` | ~35 මිලියන | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 74 | රුමේනියාව, මොල්ඩෝවාව | [රොමේනියානු (Română)](../ro/README.md) | `ro` | ~24 මිලියන | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 75 | රුවන්ඩාව, උගන්ඩාව, කොංගෝව (ඩීආර්සී) | [කින්යර්වන්ඩා (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 මිලියන | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 76 | රුසියාව | [බාෂ්කිර් (Башҡортса)](../ba/README.md) | `ba` | ~1.2 මිලියන | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 77 | රුසියාව | [චෙච්නියානු (Нохчийн)](../ce/README.md) | `ce` | ~1.5 මිලියන | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 78 | රුසියාව, බෙලරුස්, කසකස්තානය | [රුසියානු (Русский)](../ru/README.md) | `ru` | ~255 මිලියන | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 79 | රුසියාව, බෙලරුස්, යුක්රේනය, සර්බියාව | [චර්ච් ස්ලැවික් (Словѣ́ньскъ)](../cu/README.md) | `cu` | ආගමික | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 80 | රුසියාව | [ටාටර් (Татарча)](../tt/README.md) | `tt` | ~5 මිලියන | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 81 | රුසියාව | [චවේෂ් (Чӑвашла)](../cv/README.md) | `cv` | ~1 මිලියන | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 82 | ලාඕසය | [ලාඕ (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 මිලියන | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 83 | ලැට්වියාව | [ලැට්වියානු (Latviešu)](../lv/README.md) | `lv` | ~1.8 මිලියන | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 84 | ලිතුවේනියාව | [ලිතුවේනියානු (Lietuvių)](../lt/README.md) | `lt` | ~3 මිලියන | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 85 | වතිකානු නගරය | [ලතින් (Latina)](../la/README.md) | `la` | ආගමික | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 86 | වියට්නාමය | [වියට්නාම් (Tiếng Việt)](../vi/README.md) | `vi` | ~86 මිලියන | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 87 | ශ්‍රී ලංකාව | **▶ සිංහල** | `si` | ~17 මිලියන | 1189 / 31 102 | [`sibible.xml`](./sibible.xml) | Sinhala NRSV |
| 88 | සර්බියාව, මොන්ටෙනීග්‍රෝ, බොස්නියාව සහ හර්සගොවීනාව | [සර්බියානු (Српски)](../sr/README.md) | `sr` | ~9 මිලියන | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 89 | ස්පාඤ්ඤය, ඇන්ඩෝරාව | [කැටලන් (Català)](../ca/README.md) | `ca` | ~10 මිලියන | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 90 | ස්පාඤ්ඤය, මෙක්සිකෝව, ආර්ජෙන්ටිනාව, කොළොම්බියාව | [ස්පාඤ්ඤ (Español)](../es/README.md) | `es` | ~560 මිලියන | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 91 | ස්පාඤ්ඤය, ප්‍රංශය | [බාස්ක් (Euskara)](../eu/README.md) | `eu` | ~0.8 මිලියන | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 92 | ස්පාඤ්ඤය | [ගැලීසියානු (Galego)](../gl/README.md) | `gl` | ~2.4 මිලියන | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 93 | ස්ලෝවැකියාව | [ස්ලෝවැක් (Slovenčina)](../sk/README.md) | `sk` | ~5.4 මිලියන | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 94 | ස්ලෝවේනියාව | [ස්ලෝවේනියානු (Slovenščina)](../sl/README.md) | `sl` | ~2.5 මිලියන | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 95 | ස්වීඩනය, ෆින්ලන්තය | [ස්වීඩන් (Svenska)](../sv/README.md) | `sv` | ~10.5 මිලියන | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 96 | සිම්බාබ්වේ, මොසැම්බික් | [ශෝනා (chiShona)](../sn/README.md) | `sn` | ~14 මිලියන | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 97 | සිරියාව, ඉරාකය, ලෙබනනය | [ස්‍රයෑක් (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | ආගමික | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 98 | සෝමාලියාව, ඉතියෝපියාව, ජිබුටි | [සෝමාලි (Soomaali)](../so/README.md) | `so` | ~22 මිලියන | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 99 | හන්ගේරියාව | [හන්ගේරියානු (Magyar)](../hu/README.md) | `hu` | ~13 මිලියන | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 100 | හයිටි | [හයිටි (Kreyòl)](../ht/README.md) | `ht` | ~12 මිලියන | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 101 | ෆින්ලන්තය | [ෆින්ලන්ත (Suomi)](../fi/README.md) | `fi` | ~5.5 මිලියන | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 102 | ඉන්දියාව | [මරාති (मराठी)](../mr/README.md) | `mr` | ~95 මිලියන | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | ඉන්දියාව | [හින්දි (हिन्दी)](../hin/README.md) | `hin` | ~610 මිලියන | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | ඉන්දියාව | [ඇසෑම් (অসমীয়া)](../as/README.md) | `as` | ~15 මිලියන | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | ඉන්දියාව | [ගුජරාටි (ગુજરાતી)](../gu/README.md) | `gu` | ~60 මිලියන | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | ඉන්දියාව | [ඔඩියා (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 මිලියන | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | ඉන්දියාව, ශ්‍රී ලංකාව, සිංගප්පූරුව | [දෙමළ (தமிழ்)](../tam/README.md) | `tam` | ~85 මිලියන | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | ඉන්දියාව | [තෙළිඟු (తెలుగు)](../te/README.md) | `te` | ~95 මිලියන | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | ඉන්දියාව | [කණ්ණඩ (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 මිලියන | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | ඉන්දියාව | [මලයාලම් (മലയാളം)](../ml/README.md) | `ml` | ~38 මිලියන | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
