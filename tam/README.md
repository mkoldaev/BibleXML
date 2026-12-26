# பரிசுத்த வேதாகமம் — தமிழ் (`tam`)

- **மொழி குறியீடு**: `tam`
- **XML கோப்பு**: [`tambible.xml`](./tambible.xml) (12.88 MB)
- **நாடுகள்**: இந்தியா, இலங்கை, சிங்கப்பூர்
- **பேசுவோர்**: ~85 மில்லியன்
- **மொழிபெயர்ப்பு**: Tamil OV (BSI)
- **உள்ளடக்கம்**: **66 புத்தகங்கள்**, **1189 அதிகாரங்கள்**, **31 303 வசனங்கள்**

## XML வடிவம் (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="tam">பரிசுத்த வேதாகமம் — Tamil OV (BSI)</version>
	</descripion>
	<chapterviews>
		<chapter name="அதிகாரம்"/>
		<psalom name="சங்கீதம்"/>
	</chapterviews>
	<booknames>
		<book name="ஆதியாகமம்" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">ஆதியிலே தேவன் வானத்தையும் பூமியையும் சிருஷ்டித்தார்.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("tambible.xml")  # XML கோப்பை ஏற்றவும்
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # நூல் 1, அதிகாரம் 1, வசனம் 1 காட்டு
```

## உலகளாவிய வரைபடம் (110 மொழிகள்)

![உலகளாவிய வரைபடம் (110 மொழிகள்)](../world_coverage_110.svg)

## திட்டத்தின் அனைத்து 110 மொழிகள் (நாடுகள் வாரியாக)

| # | நாடு | மொழி | மொழி குறியீடு | பேசுவோர் | அதிகாரங்கள் / வசனங்கள் | XML | மொழிபெயர்ப்பு |
|---:|---|---|---|---:|---:|---|---|
| 1 | அசர்பைஜான் | [அசர்பைஜானி (Azərbaycan)](../az/README.md) | `az` | ~35 மில்லியன் | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 2 | அமெரிக்கா, யுனைடெட் கிங்டம், கனடா, ஆஸ்திரேலியா | [ஆங்கிலம் (English)](../en/README.md) | `en` | ~1 500 மில்லியன் | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 3 | அயர்லாந்து | [ஐரிஷ் (Gaeilge)](../ga/README.md) | `ga` | ~1.8 மில்லியன் | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 4 | அர்மேனியா | [ஆர்மேனியன் (Հայերեն)](../hy/README.md) | `hy` | ~6 மில்லியன் | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 5 | அல்பேனியா, கொசோவோ | [அல்பேனியன் (Shqip)](../sq/README.md) | `sq` | ~7.5 மில்லியன் | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 6 | ஆஃப்கானிஸ்தான், பாகிஸ்தான் | [பஷ்தோ (پښتو)](../ps/README.md) | `ps` | ~55 மில்லியன் | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 7 | இத்தாலி, ஸ்விட்சர்லாந்து | [இத்தாலியன் (Italiano)](../it/README.md) | `it` | ~68 மில்லியன் | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 8 | இந்தோனேசியா | [இந்தோனேஷியன் (Bahasa Indonesia)](../id/README.md) | `id` | ~200 மில்லியன் | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 9 | இந்தோனேசியா | [ஜாவனீஸ் (Basa Jawa)](../jv/README.md) | `jv` | ~80 மில்லியன் | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 10 | இந்தோனேசியா | [சுண்டானீஸ் (Basa Sunda)](../su/README.md) | `su` | ~42 மில்லியன் | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 11 | இலங்கை | [சிங்களம் (සිංහල)](../si/README.md) | `si` | ~17 மில்லியன் | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 12 | இஸ்ரேல் | [ஹீப்ரூ (עברית)](../heb/README.md) | `heb` | ~9.5 மில்லியன் | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 13 | ஈரான், ஆஃப்கானிஸ்தான் | [பெர்ஷியன் (فارسی)](../fa/README.md) | `fa` | ~110 மில்லியன் | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 14 | உக்ரைன் | [உக்ரைனியன் (Українська)](../uk/README.md) | `uk` | ~35 மில்லியன் | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 15 | உஸ்பெகிஸ்தான், ஆஃப்கானிஸ்தான் | [உஸ்பெக் (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 மில்லியன் | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 16 | எகிப்து, சவூதி அரேபியா, ஈராக், மொராக்கோ | [அரபிக் (العربية)](../ara/README.md) | `ara` | ~380 மில்லியன் | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 17 | எத்தியோப்பியா, கென்யா | [ஒரோமோ (Afaan Oromoo)](../om/README.md) | `om` | ~40 மில்லியன் | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 18 | எத்தியோப்பியா | [அம்ஹாரிக் (አማርኛ)](../am/README.md) | `am` | ~57 மில்லியன் | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 19 | எரிட்ரியா, எத்தியோப்பியா | [டிக்ரின்யா (ትግርኛ)](../ti/README.md) | `ti` | ~9 மில்லியன் | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 20 | எஸ்டோனியா | [எஸ்டோனியன் (Eesti)](../et/README.md) | `et` | ~1.1 மில்லியன் | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 21 | ஐஸ்லாந்து | [ஐஸ்லேண்டிக் (Íslenska)](../is/README.md) | `is` | ~0.38 மில்லியன் | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 22 | கம்போடியா | [கெமெர் (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 மில்லியன் | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 23 | கஸகஸ்தான் | [கசாக் (Қазақша)](../kk/README.md) | `kk` | ~16 மில்லியன் | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 24 | காங்கோ - கின்ஷாசா, காங்கோ - ப்ராஸாவில்லே | [லிங்காலா (Lingála)](../ln/README.md) | `ln` | ~40 மில்லியன் | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 25 | கிரீஸ், சைப்ரஸ் | [கிரேக்கம் (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 மில்லியன் | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 26 | கிர்கிஸ்தான் | [கிர்கிஸ் (Кыргызча)](../ky/README.md) | `ky` | ~5 மில்லியன் | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 27 | குரோஷியா, போஸ்னியா & ஹெர்ஸகோவினா | [குரோஷியன் (Hrvatski)](../hr/README.md) | `hr` | ~5.5 மில்லியன் | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 28 | சர்வதேச | [எஸ்பரேன்டோ (Esperanto)](../eo/README.md) | `eo` | ~2 மில்லியன் | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 29 | சிரியா, ஈராக், லெபனான் | [சிரியாக் (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | வழிபாட்டு | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 30 | சீனா, கஸகஸ்தான் | [உய்குர் (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 மில்லியன் | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 31 | சீனா, தைவான், சிங்கப்பூர் | [சீனம் (中文)](../zh/README.md) | `zh` | ~1 140 மில்லியன் | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 32 | செசியா | [செக் (Čeština)](../cs/README.md) | `cs` | ~10.7 மில்லியன் | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 33 | செர்பியா, மான்டேனெக்ரோ, போஸ்னியா & ஹெர்ஸகோவினா | [செர்பியன் (Српски)](../sr/README.md) | `sr` | ~9 மில்லியன் | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 34 | சோமாலியா, எத்தியோப்பியா, ஜிபௌட்டி | [சோமாலி (Soomaali)](../so/README.md) | `so` | ~22 மில்லியன் | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 35 | ஜப்பான் | [ஜப்பானியம் (日本語)](../jap/README.md) | `jap` | ~125 மில்லியன் | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 36 | ஜார்ஜியா | [ஜார்ஜியன் (ქართული)](../ka/README.md) | `ka` | ~4 மில்லியன் | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 37 | ஜிம்பாப்வே, மொசாம்பிக் | [ஷோனா (chiShona)](../sn/README.md) | `sn` | ~14 மில்லியன் | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 38 | ஜெர்மனி, ஆஸ்திரியா, ஸ்விட்சர்லாந்து | [ஜெர்மன் (Deutsch)](../de/README.md) | `de` | ~130 மில்லியன் | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 39 | டென்மார்க், கிரீன்லாந்து | [டேனிஷ் (Dansk)](../da/README.md) | `da` | ~6 மில்லியன் | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 40 | தஜிகிஸ்தான் | [தஜிக் (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 மில்லியன் | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 41 | தான்சானியா, கென்யா, உகாண்டா, காங்கோ - கின்ஷாசா | [ஸ்வாஹிலி (Kiswahili)](../sw/README.md) | `sw` | ~100 மில்லியன் | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 42 | தாய்லாந்து | [தாய் (ไทย)](../th/README.md) | `th` | ~61 மில்லியன் | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 43 | துருக்கி, ஈராக், ஈரான், சிரியா | [குர்திஷ் (Kurdî)](../ku/README.md) | `ku` | ~30 மில்லியன் | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 44 | துருக்கி, சைப்ரஸ் | [துருக்கிஷ் (Türkçe)](../tr/README.md) | `tr` | ~88 மில்லியன் | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 45 | துர்க்மெனிஸ்தான் | [துருக்மென் (Türkmençe)](../tk/README.md) | `tk` | ~7 மில்லியன் | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 46 | தென் ஆப்பிரிக்கா, நமீபியா | [ஆஃப்ரிகான்ஸ் (Afrikaans)](../af/README.md) | `af` | ~17 மில்லியன் | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 47 | தென் ஆப்பிரிக்கா | [ஹோசா (isiXhosa)](../xh/README.md) | `xh` | ~20 மில்லியன் | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 48 | தென் ஆப்பிரிக்கா | [ஜுலு (isiZulu)](../zu/README.md) | `zu` | ~28 மில்லியன் | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 49 | தென் கொரியா, வட கொரியா | [கொரியன் (한국어)](../ko/README.md) | `ko` | ~82 மில்லியன் | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 50 | நார்வே | [நார்வேஜியன் (Norsk)](../no/README.md) | `no` | ~5.5 மில்லியன் | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 51 | நியூசிலாந்து | [மௌரி (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 மில்லியன் | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 52 | நெதர்லாந்து, பெல்ஜியம், சுரினாம் | [டச்சு (Nederlands)](../du/README.md) | `du` | ~25 மில்லியன் | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 53 | நேபாளம், இந்தியா, பூடான் | [நேபாளி (नेपाली)](../ne/README.md) | `ne` | ~25 மில்லியன் | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 54 | நைஜீரியா, நைஜர், கானா | [ஹௌஸா (Hausa)](../ha/README.md) | `ha` | ~75 மில்லியன் | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 55 | நைஜீரியா | [இக்போ (Igbo)](../ig/README.md) | `ig` | ~30 மில்லியன் | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 56 | நைஜீரியா, பெனின், டோகோ | [யோருபா (Yorùbá)](../yo/README.md) | `yo` | ~45 மில்லியன் | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 57 | பங்களாதேஷ், இந்தியா | [வங்காளம் (বাংলা)](../bn/README.md) | `bn` | ~270 மில்லியன் | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 58 | பராகுவே, அர்ஜென்டினா | [க்வாரனி (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 மில்லியன் | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 59 | பல்கேரியா | [பல்கேரியன் (Български)](../bg/README.md) | `bg` | ~8 மில்லியன் | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 60 | பாகிஸ்தான், இந்தியா | [உருது (اردو)](../ur/README.md) | `ur` | ~230 மில்லியன் | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 61 | பாகிஸ்தான், இந்தியா | [சிந்தி (سنڌي)](../sd/README.md) | `sd` | ~35 மில்லியன் | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 62 | பாகிஸ்தான், இந்தியா | [பஞ்சாபி (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 மில்லியன் | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 63 | பின்லாந்து | [ஃபின்னிஷ் (Suomi)](../fi/README.md) | `fi` | ~5.5 மில்லியன் | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 64 | பிரான்ஸ், பெல்ஜியம், ஸ்விட்சர்லாந்து, கனடா | [பிரெஞ்சு (Français)](../fr/README.md) | `fr` | ~310 மில்லியன் | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 65 | பிரேசில், போர்ச்சுக்கல், அங்கோலா, மொசாம்பிக் | [போர்ச்சுக்கீஸ் (Português)](../pt/README.md) | `pt` | ~265 மில்லியன் | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 66 | பிலிப்பைன்ஸ் | [செபுவானோ (Cebuano)](../ceb/README.md) | `ceb` | ~25 மில்லியன் | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 67 | பிலிப்பைன்ஸ் | [ஃபிலிபினோ (Tagalog)](../tl/README.md) | `tl` | ~83 மில்லியன் | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 68 | பெரு, பொலிவியா, ஈக்வடார் | [க்வெச்சுவா (Runasimi)](../qu/README.md) | `qu` | ~8 மில்லியன் | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 69 | பெலாரஸ் | [பெலாருஷியன் (Беларуская)](../be/README.md) | `be` | ~6 மில்லியன் | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 70 | போலந்து | [போலிஷ் (Polski)](../pl/README.md) | `pl` | ~40 மில்லியன் | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 71 | போஸ்னியா & ஹெர்ஸகோவினா | [போஸ்னியன் (Bosanski)](../bs/README.md) | `bs` | ~2.5 மில்லியன் | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 72 | மங்கோலியா, சீனா | [மங்கோலியன் (Монгол)](../mn/README.md) | `mn` | ~6 மில்லியன் | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 73 | மடகாஸ்கர் | [மலகாஸி (Malagasy)](../mg/README.md) | `mg` | ~25 மில்லியன் | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 74 | மலேசியா, புருனே, சிங்கப்பூர் | [மலாய் (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 மில்லியன் | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 75 | மால்டா | [மால்டிஸ் (Malti)](../mt/README.md) | `mt` | ~0.5 மில்லியன் | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 76 | மியான்மார் (பர்மா) | [பர்மீஸ் (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 மில்லியன் | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 77 | யுனைடெட் கிங்டம் | [வேல்ஷ் (Cymraeg)](../cy/README.md) | `cy` | ~0.9 மில்லியன் | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 78 | யுனைடெட் கிங்டம் | [ஸ்காட்ஸ் கேலிக் (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 மில்லியன் | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 79 | ரஷ்யா | [பஷ்கிர் (Башҡортса)](../ba/README.md) | `ba` | ~1.2 மில்லியன் | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 80 | ரஷ்யா | [செச்சென் (Нохчийн)](../ce/README.md) | `ce` | ~1.5 மில்லியன் | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 81 | ரஷ்யா, பெலாரஸ், கஸகஸ்தான் | [ரஷியன் (Русский)](../ru/README.md) | `ru` | ~255 மில்லியன் | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 82 | ரஷ்யா, பெலாரஸ், உக்ரைன், செர்பியா | [சர்ச் ஸ்லாவிக் (Словѣ́ньскъ)](../cu/README.md) | `cu` | வழிபாட்டு | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 83 | ரஷ்யா | [டாடர் (Татарча)](../tt/README.md) | `tt` | ~5 மில்லியன் | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 84 | ரஷ்யா | [சுவாஷ் (Чӑвашла)](../cv/README.md) | `cv` | ~1 மில்லியன் | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 85 | ருமேனியா, மால்டோவா | [ரோமேனியன் (Română)](../ro/README.md) | `ro` | ~24 மில்லியன் | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 86 | ருவாண்டா, உகாண்டா, காங்கோ - கின்ஷாசா | [கின்யாருவான்டா (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 மில்லியன் | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 87 | லாட்வியா | [லாட்வியன் (Latviešu)](../lv/README.md) | `lv` | ~1.8 மில்லியன் | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 88 | லாவோஸ் | [லாவோ (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 மில்லியன் | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 89 | லிதுவேனியா | [லிதுவேனியன் (Lietuvių)](../lt/README.md) | `lt` | ~3 மில்லியன் | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 90 | வடக்கு மாசிடோனியா | [மாஸிடோனியன் (Македонски)](../mk/README.md) | `mk` | ~2 மில்லியன் | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 91 | வாடிகன் நகரம் | [லத்தின் (Latina)](../la/README.md) | `la` | வழிபாட்டு | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 92 | வியட்நாம் | [வியட்நாமீஸ் (Tiếng Việt)](../vi/README.md) | `vi` | ~86 மில்லியன் | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 93 | ஸ்பெயின், அன்டோரா | [கேட்டலான் (Català)](../ca/README.md) | `ca` | ~10 மில்லியன் | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 94 | ஸ்பெயின், மெக்சிகோ, அர்ஜென்டினா, கொலம்பியா | [ஸ்பானிஷ் (Español)](../es/README.md) | `es` | ~560 மில்லியன் | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 95 | ஸ்பெயின், பிரான்ஸ் | [பாஸ்க் (Euskara)](../eu/README.md) | `eu` | ~0.8 மில்லியன் | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 96 | ஸ்பெயின் | [காலிஸியன் (Galego)](../gl/README.md) | `gl` | ~2.4 மில்லியன் | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 97 | ஸ்லோவாகியா | [ஸ்லோவாக் (Slovenčina)](../sk/README.md) | `sk` | ~5.4 மில்லியன் | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 98 | ஸ்லோவேனியா | [ஸ்லோவேனியன் (Slovenščina)](../sl/README.md) | `sl` | ~2.5 மில்லியன் | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 99 | ஸ்வீடன், பின்லாந்து | [ஸ்வீடிஷ் (Svenska)](../sv/README.md) | `sv` | ~10.5 மில்லியன் | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 100 | ஹங்கேரி | [ஹங்கேரியன் (Magyar)](../hu/README.md) | `hu` | ~13 மில்லியன் | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 101 | ஹைட்டி | [ஹைத்தியன் க்ரியோலி (Kreyòl)](../ht/README.md) | `ht` | ~12 மில்லியன் | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 102 | இந்தியா | [மராத்தி (मराठी)](../mr/README.md) | `mr` | ~95 மில்லியன் | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | இந்தியா | [இந்தி (हिन्दी)](../hin/README.md) | `hin` | ~610 மில்லியன் | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | இந்தியா | [அஸ்ஸாமீஸ் (অসমীয়া)](../as/README.md) | `as` | ~15 மில்லியன் | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | இந்தியா | [குஜராத்தி (ગુજરાતી)](../gu/README.md) | `gu` | ~60 மில்லியன் | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | இந்தியா | [ஒடியா (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 மில்லியன் | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | இந்தியா, இலங்கை, சிங்கப்பூர் | **▶ தமிழ்** | `tam` | ~85 மில்லியன் | 1189 / 31 303 | [`tambible.xml`](./tambible.xml) | Tamil OV (BSI) |
| 108 | இந்தியா | [தெலுங்கு (తెలుగు)](../te/README.md) | `te` | ~95 மில்லியன் | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | இந்தியா | [கன்னடம் (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 மில்லியன் | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | இந்தியா | [மலையாளம் (മലയാളം)](../ml/README.md) | `ml` | ~38 மில்லியன் | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
