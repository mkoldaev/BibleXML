# બાઇબલ — ગુજરાતી (`gu`)

- **ભાષા કોડ**: `gu`
- **XML ફાઇલ**: [`gubible.xml`](./gubible.xml) (10.74 MB)
- **દેશો**: ભારત
- **બોલનારા**: ~60 મિલિયન
- **અનુવાદ**: Gujarati OV (BSI)
- **વિગત**: **66 પુસ્તકો**, **1189 પ્રકરણો**, **30 928 કલમો**

## XML ફોર્મેટ (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="gu">બાઇબલ — Gujarati OV (BSI)</version>
	</descripion>
	<chapterviews>
		<chapter name="અધ્યાય"/>
		<psalom name="ગીતશાસ્‍ત્ર"/>
	</chapterviews>
	<booknames>
		<book name="ઉત્પત્તિ" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">આરંભમાં દેવે આકાશ અને પૃથ્વીનું સર્જન કર્યું.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("gubible.xml")  # XML ફાઇલ લોડ કરો
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # પુસ્તક ૧, અધ્યાય ૧, કલમ ૧ દર્શાવો
```

## વિશ્વ વ્યાપ નકશો (110 ભાષાઓ)

![વિશ્વ વ્યાપ નકશો (110 ભાષાઓ)](../world_coverage_110.svg)

## પ્રોજેક્ટની તમામ 110 ભાષાઓ (દેશ મુજબ)

| # | દેશ | ભાષા | ભાષા કોડ | બોલનારા | પ્રકરણો / કલમો | XML | અનુવાદ |
|---:|---|---|---|---:|---:|---|---|
| 1 | અઝરબૈજાન | [અઝરબૈજાની (Azərbaycan)](../az/README.md) | `az` | ~35 મિલિયન | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 2 | અફઘાનિસ્તાન, પાકિસ્તાન | [પશ્તો (پښتو)](../ps/README.md) | `ps` | ~55 મિલિયન | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 3 | અલ્બેનિયા, કોસોવો | [અલ્બેનિયન (Shqip)](../sq/README.md) | `sq` | ~7.5 મિલિયન | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 4 | આંતરરાષ્ટ્રીય | [એસ્પેરાન્ટો (Esperanto)](../eo/README.md) | `eo` | ~2 મિલિયન | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 5 | આઇસલેન્ડ | [આઇસલેન્ડિક (Íslenska)](../is/README.md) | `is` | ~0.38 મિલિયન | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 6 | આયર્લેન્ડ | [આઇરિશ (Gaeilge)](../ga/README.md) | `ga` | ~1.8 મિલિયન | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 7 | આર્મેનિયા | [આર્મેનિયન (Հայերեն)](../hy/README.md) | `hy` | ~6 મિલિયન | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 8 | ઇજિપ્ત, સાઉદી અરેબિયા, ઇરાક, મોરોક્કો | [અરબી (العربية)](../ara/README.md) | `ara` | ~380 મિલિયન | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 9 | ઇઝરાઇલ | [હીબ્રુ (עברית)](../heb/README.md) | `heb` | ~9.5 મિલિયન | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 10 | ઇટાલી, સ્વિટ્ઝર્લૅન્ડ | [ઇટાલિયન (Italiano)](../it/README.md) | `it` | ~68 મિલિયન | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 11 | ઇથિઓપિયા, કેન્યા | [ઓરોમો (Afaan Oromoo)](../om/README.md) | `om` | ~40 મિલિયન | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 12 | ઇથિઓપિયા | [એમ્હારિક (አማርኛ)](../am/README.md) | `am` | ~57 મિલિયન | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 13 | ઇન્ડોનેશિયા | [ઇન્ડોનેશિયન (Bahasa Indonesia)](../id/README.md) | `id` | ~200 મિલિયન | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 14 | ઇન્ડોનેશિયા | [જાવાનીસ (Basa Jawa)](../jv/README.md) | `jv` | ~80 મિલિયન | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 15 | ઇન્ડોનેશિયા | [સંડેનીઝ (Basa Sunda)](../su/README.md) | `su` | ~42 મિલિયન | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 16 | ઈરાન, અફઘાનિસ્તાન | [ફારસી (فارسی)](../fa/README.md) | `fa` | ~110 મિલિયન | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 17 | ઉઝ્બેકિસ્તાન, અફઘાનિસ્તાન | [ઉઝ્બેક (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 મિલિયન | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 18 | ઉત્તર મેસેડોનિયા | [મેસેડોનિયન (Македонски)](../mk/README.md) | `mk` | ~2 મિલિયન | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 19 | એરિટ્રિયા, ઇથિઓપિયા | [ટાઇગ્રિનિયા (ትግርኛ)](../ti/README.md) | `ti` | ~9 મિલિયન | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 20 | એસ્ટોનિયા | [એસ્ટોનિયન (Eesti)](../et/README.md) | `et` | ~1.1 મિલિયન | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 21 | કંબોડિયા | [ખ્મેર (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 મિલિયન | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 22 | કઝાકિસ્તાન | [કઝાખ (Қазақша)](../kk/README.md) | `kk` | ~16 મિલિયન | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 23 | કિર્ગિઝ્સ્તાન | [કિર્ગીઝ (Кыргызча)](../ky/README.md) | `ky` | ~5 મિલિયન | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 24 | કોંગો - કિંશાસા, કોંગો - બ્રાઝાવિલે | [લિંગાલા (Lingála)](../ln/README.md) | `ln` | ~40 મિલિયન | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 25 | ક્રોએશિયા, બોસ્નિયા અને હર્ઝેગોવિના | [ક્રોએશિયન (Hrvatski)](../hr/README.md) | `hr` | ~5.5 મિલિયન | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 26 | ગ્રીસ, સાયપ્રસ | [ગ્રીક (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 મિલિયન | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 27 | ચીન, કઝાકિસ્તાન | [ઉઇગુર (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 મિલિયન | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 28 | ચીન, તાઇવાન, સિંગાપુર | [ચાઇનીઝ (中文)](../zh/README.md) | `zh` | ~1 140 મિલિયન | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 29 | ચેકીયા | [ચેક (Čeština)](../cs/README.md) | `cs` | ~10.7 મિલિયન | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 30 | જર્મની, ઑસ્ટ્રિયા, સ્વિટ્ઝર્લૅન્ડ | [જર્મન (Deutsch)](../de/README.md) | `de` | ~130 મિલિયન | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 31 | જાપાન | [જાપાનીઝ (日本語)](../jap/README.md) | `jap` | ~125 મિલિયન | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 32 | જ્યોર્જિયા | [જ્યોર્જિયન (ქართული)](../ka/README.md) | `ka` | ~4 મિલિયન | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 33 | ઝિમ્બાબ્વે, મોઝામ્બિક | [શોના (chiShona)](../sn/README.md) | `sn` | ~14 મિલિયન | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 34 | ડેનમાર્ક, ગ્રીનલેન્ડ | [ડેનિશ (Dansk)](../da/README.md) | `da` | ~6 મિલિયન | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 35 | તાંઝાનિયા, કેન્યા, યુગાંડા, કોંગો - કિંશાસા | [સ્વાહિલી (Kiswahili)](../sw/README.md) | `sw` | ~100 મિલિયન | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 36 | તાજીકિસ્તાન | [તાજીક (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 મિલિયન | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 37 | તુર્કમેનિસ્તાન | [તુર્કમેન (Türkmençe)](../tk/README.md) | `tk` | ~7 મિલિયન | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 38 | તુર્કી, ઇરાક, ઈરાન, સીરિયા | [કુર્દિશ (Kurdî)](../ku/README.md) | `ku` | ~30 મિલિયન | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 39 | તુર્કી, સાયપ્રસ | [ટર્કિશ (Türkçe)](../tr/README.md) | `tr` | ~88 મિલિયન | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 40 | થાઇલેંડ | [થાઈ (ไทย)](../th/README.md) | `th` | ~61 મિલિયન | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 41 | દક્ષિણ આફ્રિકા, નામિબિયા | [આફ્રિકન્સ (Afrikaans)](../af/README.md) | `af` | ~17 મિલિયન | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 42 | દક્ષિણ આફ્રિકા | [ખોસા (isiXhosa)](../xh/README.md) | `xh` | ~20 મિલિયન | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 43 | દક્ષિણ આફ્રિકા | [ઝુલુ (isiZulu)](../zu/README.md) | `zu` | ~28 મિલિયન | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 44 | દક્ષિણ કોરિયા, ઉત્તર કોરિયા | [કોરિયન (한국어)](../ko/README.md) | `ko` | ~82 મિલિયન | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 45 | નાઇજેરિયા, નાઇજર, ઘાના | [હૌસા (Hausa)](../ha/README.md) | `ha` | ~75 મિલિયન | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 46 | નાઇજેરિયા | [ઇગ્બો (Igbo)](../ig/README.md) | `ig` | ~30 મિલિયન | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 47 | નાઇજેરિયા, બેનિન, ટોગો | [યોરૂબા (Yorùbá)](../yo/README.md) | `yo` | ~45 મિલિયન | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 48 | નેધરલેન્ડ્સ, બેલ્જીયમ, સુરીનામ | [ડચ (Nederlands)](../du/README.md) | `du` | ~25 મિલિયન | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 49 | નેપાળ, ભારત, ભૂટાન | [નેપાળી (नेपाली)](../ne/README.md) | `ne` | ~25 મિલિયન | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 50 | નૉર્વે | [નૉર્વેજીયન (Norsk)](../no/README.md) | `no` | ~5.5 મિલિયન | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 51 | ન્યુઝીલેન્ડ | [માઓરી (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 મિલિયન | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 52 | પાકિસ્તાન, ભારત | [ઉર્દૂ (اردو)](../ur/README.md) | `ur` | ~230 મિલિયન | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 53 | પાકિસ્તાન, ભારત | [સિંધી (سنڌي)](../sd/README.md) | `sd` | ~35 મિલિયન | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 54 | પાકિસ્તાન, ભારત | [પંજાબી (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 મિલિયન | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 55 | પેરાગ્વે, આર્જેન્ટીના | [ગુઆરાની (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 મિલિયન | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 56 | પેરુ, બોલિવિયા, એક્વાડોર | [ક્વેચુઆ (Runasimi)](../qu/README.md) | `qu` | ~8 મિલિયન | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 57 | પોલેંડ | [પોલીશ (Polski)](../pl/README.md) | `pl` | ~40 મિલિયન | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 58 | ફિનલેન્ડ | [ફિનિશ (Suomi)](../fi/README.md) | `fi` | ~5.5 મિલિયન | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 59 | ફિલિપિન્સ | [સિબુઆનો (Cebuano)](../ceb/README.md) | `ceb` | ~25 મિલિયન | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 60 | ફિલિપિન્સ | [ફિલિપિનો (Tagalog)](../tl/README.md) | `tl` | ~83 મિલિયન | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 61 | ફ્રાંસ, બેલ્જીયમ, સ્વિટ્ઝર્લૅન્ડ, કેનેડા | [ફ્રેન્ચ (Français)](../fr/README.md) | `fr` | ~310 મિલિયન | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 62 | બલ્ગેરિયા | [બલ્ગેરિયન (Български)](../bg/README.md) | `bg` | ~8 મિલિયન | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 63 | બાંગ્લાદેશ, ભારત | [બાંગ્લા (বাংলা)](../bn/README.md) | `bn` | ~270 મિલિયન | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 64 | બેલારુસ | [બેલારુશિયન (Беларуская)](../be/README.md) | `be` | ~6 મિલિયન | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 65 | બોસ્નિયા અને હર્ઝેગોવિના | [બોસ્નિયન (Bosanski)](../bs/README.md) | `bs` | ~2.5 મિલિયન | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 66 | બ્રાઝિલ, પોર્ટુગલ, અંગોલા, મોઝામ્બિક | [પોર્ટુગીઝ (Português)](../pt/README.md) | `pt` | ~265 મિલિયન | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 67 | મંગોલિયા, ચીન | [મોંગોલિયન (Монгол)](../mn/README.md) | `mn` | ~6 મિલિયન | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 68 | મલેશિયા, બ્રુનેઇ, સિંગાપુર | [મલય (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 મિલિયન | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 69 | માલ્ટા | [માલ્ટિઝ (Malti)](../mt/README.md) | `mt` | ~0.5 મિલિયન | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 70 | મેડાગાસ્કર | [મલાગસી (Malagasy)](../mg/README.md) | `mg` | ~25 મિલિયન | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 71 | મ્યાંમાર (બર્મા) | [બર્મીઝ (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 મિલિયન | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 72 | યુક્રેન | [યુક્રેનિયન (Українська)](../uk/README.md) | `uk` | ~35 મિલિયન | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 73 | યુનાઇટેડ કિંગડમ | [વેલ્શ (Cymraeg)](../cy/README.md) | `cy` | ~0.9 મિલિયન | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 74 | યુનાઇટેડ કિંગડમ | [સ્કોટીસ ગેલિક (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 મિલિયન | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 75 | યુનાઇટેડ સ્ટેટ્સ, યુનાઇટેડ કિંગડમ, કેનેડા, ઑસ્ટ્રેલિયા | [અંગ્રેજી (English)](../en/README.md) | `en` | ~1 500 મિલિયન | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 76 | રવાંડા, યુગાંડા, કોંગો - કિંશાસા | [કિન્યારવાન્ડા (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 મિલિયન | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 77 | રશિયા | [બશ્કીર (Башҡортса)](../ba/README.md) | `ba` | ~1.2 મિલિયન | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 78 | રશિયા | [ચેચન (Нохчийн)](../ce/README.md) | `ce` | ~1.5 મિલિયન | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 79 | રશિયા, બેલારુસ, કઝાકિસ્તાન | [રશિયન (Русский)](../ru/README.md) | `ru` | ~255 મિલિયન | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 80 | રશિયા, બેલારુસ, યુક્રેન, સર્બિયા | [ચર્ચ સ્લાવિક (Словѣ́ньскъ)](../cu/README.md) | `cu` | ધાર્મિક | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 81 | રશિયા | [તતાર (Татарча)](../tt/README.md) | `tt` | ~5 મિલિયન | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 82 | રશિયા | [ચૂવાશ (Чӑвашла)](../cv/README.md) | `cv` | ~1 મિલિયન | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 83 | રોમાનિયા, મોલડોવા | [રોમાનિયન (Română)](../ro/README.md) | `ro` | ~24 મિલિયન | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 84 | લાઓસ | [લાઓ (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 મિલિયન | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 85 | લાત્વિયા | [લાતવિયન (Latviešu)](../lv/README.md) | `lv` | ~1.8 મિલિયન | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 86 | લિથુઆનિયા | [લિથુઆનિયન (Lietuvių)](../lt/README.md) | `lt` | ~3 મિલિયન | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 87 | વિયેતનામ | [વિયેતનામીસ (Tiếng Việt)](../vi/README.md) | `vi` | ~86 મિલિયન | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 88 | વેટિકન સિટી | [લેટિન (Latina)](../la/README.md) | `la` | ધાર્મિક | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 89 | શ્રીલંકા | [સિંહાલી (සිංහල)](../si/README.md) | `si` | ~17 મિલિયન | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 90 | સર્બિયા, મૉન્ટેનેગ્રો, બોસ્નિયા અને હર્ઝેગોવિના | [સર્બિયન (Српски)](../sr/README.md) | `sr` | ~9 મિલિયન | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 91 | સીરિયા, ઇરાક, લેબનોન | [સિરિએક (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | ધાર્મિક | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 92 | સોમાલિયા, ઇથિઓપિયા, જીબૌટી | [સોમાલી (Soomaali)](../so/README.md) | `so` | ~22 મિલિયન | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 93 | સ્પેન, ઍંડોરા | [કતલાન (Català)](../ca/README.md) | `ca` | ~10 મિલિયન | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 94 | સ્પેન, મેક્સિકો, આર્જેન્ટીના, કોલમ્બિયા | [સ્પેનિશ (Español)](../es/README.md) | `es` | ~560 મિલિયન | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 95 | સ્પેન, ફ્રાંસ | [બાસ્ક (Euskara)](../eu/README.md) | `eu` | ~0.8 મિલિયન | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 96 | સ્પેન | [ગેલિશિયન (Galego)](../gl/README.md) | `gl` | ~2.4 મિલિયન | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 97 | સ્લોવેકિયા | [સ્લોવૅક (Slovenčina)](../sk/README.md) | `sk` | ~5.4 મિલિયન | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 98 | સ્લોવેનિયા | [સ્લોવેનિયન (Slovenščina)](../sl/README.md) | `sl` | ~2.5 મિલિયન | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 99 | સ્વીડન, ફિનલેન્ડ | [સ્વીડિશ (Svenska)](../sv/README.md) | `sv` | ~10.5 મિલિયન | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 100 | હંગેરી | [હંગેરિયન (Magyar)](../hu/README.md) | `hu` | ~13 મિલિયન | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 101 | હૈતિ | [હૈતિઅન ક્રેઓલે (Kreyòl)](../ht/README.md) | `ht` | ~12 મિલિયન | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 102 | ભારત | [મરાઠી (मराठी)](../mr/README.md) | `mr` | ~95 મિલિયન | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | ભારત | [હિન્દી (हिन्दी)](../hin/README.md) | `hin` | ~610 મિલિયન | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | ભારત | [આસામી (অসমীয়া)](../as/README.md) | `as` | ~15 મિલિયન | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | ભારત | **▶ ગુજરાતી** | `gu` | ~60 મિલિયન | 1189 / 30 928 | [`gubible.xml`](./gubible.xml) | Gujarati OV (BSI) |
| 106 | ભારત | [ઉડિયા (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 મિલિયન | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | ભારત, શ્રીલંકા, સિંગાપુર | [તમિલ (தமிழ்)](../tam/README.md) | `tam` | ~85 મિલિયન | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | ભારત | [તેલુગુ (తెలుగు)](../te/README.md) | `te` | ~95 મિલિયન | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | ભારત | [કન્નડ (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 મિલિયન | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | ભારત | [મલયાલમ (മലയാളം)](../ml/README.md) | `ml` | ~38 મિલિયન | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
