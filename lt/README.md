# Biblija — Lietuvių (`lt`)

- **Kalbos kodas**: `lt`
- **XML failas**: [`ltbible.xml`](./ltbible.xml) (4.29 MB)
- **Šalys**: Lietuva
- **Kalbėtojai**: ~3 mln.
- **Vertimas**: Lietuviška Biblija
- **Turinys**: **66 knygų**, **1189 skyrių**, **31 374 eilučių**

## XML formatas (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="lt">Lietuviška Biblija</version>
	</descripion>
	<chapterviews>
		<chapter name="Skyrius"/>
		<psalom name="Psalmynas"/>
	</chapterviews>
	<booknames>
		<book name="Pradžios knyga" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Pradžioje Dievas sutvėrė dangų ir žemę.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("ltbible.xml")  # Įkelti XML failą
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Išvesti 1 knygą, 1 skyrių, 1 eilutę
```

## Pasaulio aprėpties žemėlapis (110 kalbų)

![Pasaulio aprėpties žemėlapis (110 kalbų)](../world_coverage_110.svg)

## Visos 110 projekto kalbų (sugrupuotos pagal šalis)

| # | Šalis | Kalba | Kalbos kodas | Kalbėtojai | Skyriai / Eilutės | XML | Vertimas |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afganistanas, Pakistanas | [Puštūnų (پښتو)](../ps/README.md) | `ps` | ~55 mln. | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Airija | [Airių (Gaeilge)](../ga/README.md) | `ga` | ~1.8 mln. | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 3 | Albanija, Kosovas | [Albanų (Shqip)](../sq/README.md) | `sq` | ~7.5 mln. | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 4 | Armėnija | [Armėnų (Հայերեն)](../hy/README.md) | `hy` | ~6 mln. | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 5 | Azerbaidžanas | [Azerbaidžaniečių (Azərbaycan)](../az/README.md) | `az` | ~35 mln. | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 6 | Baltarusija | [Baltarusių (Беларуская)](../be/README.md) | `be` | ~6 mln. | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 7 | Bangladešas, Indija | [Bengalų (বাংলা)](../bn/README.md) | `bn` | ~270 mln. | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 8 | Bosnija ir Hercegovina | [Bosnių (Bosanski)](../bs/README.md) | `bs` | ~2.5 mln. | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 9 | Brazilija, Portugalija, Angola, Mozambikas | [Portugalų (Português)](../pt/README.md) | `pt` | ~265 mln. | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 10 | Bulgarija | [Bulgarų (Български)](../bg/README.md) | `bg` | ~8 mln. | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 11 | Danija, Grenlandija | [Danų (Dansk)](../da/README.md) | `da` | ~6 mln. | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 12 | Egiptas, Saudo Arabija, Irakas, Marokas | [Arabų (العربية)](../ara/README.md) | `ara` | ~380 mln. | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 13 | Eritrėja, Etiopija | [Tigrajų (ትግርኛ)](../ti/README.md) | `ti` | ~9 mln. | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 14 | Estija | [Estų (Eesti)](../et/README.md) | `et` | ~1.1 mln. | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 15 | Etiopija, Kenija | [Oromų (Afaan Oromoo)](../om/README.md) | `om` | ~40 mln. | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 16 | Etiopija | [Amharų (አማርኛ)](../am/README.md) | `am` | ~57 mln. | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 17 | Filipinai | [Sebuanų (Cebuano)](../ceb/README.md) | `ceb` | ~25 mln. | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 18 | Filipinai | [Filipiniečių (Tagalog)](../tl/README.md) | `tl` | ~83 mln. | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 19 | Graikija, Kipras | [Graikų (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 mln. | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 20 | Gruzija | [Gruzinų (ქართული)](../ka/README.md) | `ka` | ~4 mln. | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 21 | Haitis | [Haičio (Kreyòl)](../ht/README.md) | `ht` | ~12 mln. | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 22 | Indonezija | [Indoneziečių (Bahasa Indonesia)](../id/README.md) | `id` | ~200 mln. | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 23 | Indonezija | [Javiečių (Basa Jawa)](../jv/README.md) | `jv` | ~80 mln. | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 24 | Indonezija | [Sundų (Basa Sunda)](../su/README.md) | `su` | ~42 mln. | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 25 | Iranas, Afganistanas | [Persų (فارسی)](../fa/README.md) | `fa` | ~110 mln. | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 26 | Islandija | [Islandų (Íslenska)](../is/README.md) | `is` | ~0.38 mln. | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 27 | Ispanija, Andora | [Katalonų (Català)](../ca/README.md) | `ca` | ~10 mln. | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 28 | Ispanija, Meksika, Argentina, Kolumbija | [Ispanų (Español)](../es/README.md) | `es` | ~560 mln. | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 29 | Ispanija, Prancūzija | [Baskų (Euskara)](../eu/README.md) | `eu` | ~0.8 mln. | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 30 | Ispanija | [Galisų (Galego)](../gl/README.md) | `gl` | ~2.4 mln. | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 31 | Italija, Šveicarija | [Italų (Italiano)](../it/README.md) | `it` | ~68 mln. | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 32 | Izraelis | [Hebrajų (עברית)](../heb/README.md) | `heb` | ~9.5 mln. | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 33 | Japonija | [Japonų (日本語)](../jap/README.md) | `jap` | ~125 mln. | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 34 | Jungtinė Karalystė | [Valų (Cymraeg)](../cy/README.md) | `cy` | ~0.9 mln. | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 35 | Jungtinė Karalystė | [Škotų (gėlų) (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 mln. | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 36 | Jungtinės Valstijos, Jungtinė Karalystė, Kanada, Australija | [Anglų (English)](../en/README.md) | `en` | ~1 500 mln. | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 37 | Kambodža | [Khmerų (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 mln. | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 38 | Kazachstanas | [Kazachų (Қазақша)](../kk/README.md) | `kk` | ~16 mln. | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 39 | Kinija, Kazachstanas | [Uigūrų (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 mln. | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 40 | Kinija, Taivanas, Singapūras | [Kinų (中文)](../zh/README.md) | `zh` | ~1 140 mln. | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 41 | Kirgizija | [Kirgizų (Кыргызча)](../ky/README.md) | `ky` | ~5 mln. | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 42 | Kongas-Kinšasa, Kongas-Brazavilis | [Ngalų (Lingála)](../ln/README.md) | `ln` | ~40 mln. | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 43 | Kroatija, Bosnija ir Hercegovina | [Kroatų (Hrvatski)](../hr/README.md) | `hr` | ~5.5 mln. | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 44 | Laosas | [Laosiečių (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 mln. | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 45 | Latvija | [Latvių (Latviešu)](../lv/README.md) | `lv` | ~1.8 mln. | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 46 | Lenkija | [Lenkų (Polski)](../pl/README.md) | `pl` | ~40 mln. | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 47 | Lietuva | **▶ Lietuvių** | `lt` | ~3 mln. | 1189 / 31 374 | [`ltbible.xml`](./ltbible.xml) | Lietuviška Biblija |
| 48 | Madagaskaras | [Malagasų (Malagasy)](../mg/README.md) | `mg` | ~25 mln. | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 49 | Malaizija, Brunėjus, Singapūras | [Malajiečių (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 mln. | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 50 | Malta | [Maltiečių (Malti)](../mt/README.md) | `mt` | ~0.5 mln. | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 51 | Mianmaras (Birma) | [Birmiečių (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 mln. | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 52 | Mongolija, Kinija | [Mongolų (Монгол)](../mn/README.md) | `mn` | ~6 mln. | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 53 | Naujoji Zelandija | [Maorių (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 mln. | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 54 | Nepalas, Indija, Butanas | [Nepaliečių (नेपाली)](../ne/README.md) | `ne` | ~25 mln. | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 55 | Nigerija, Nigeris, Gana | [Hausų (Hausa)](../ha/README.md) | `ha` | ~75 mln. | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 56 | Nigerija | [Igbų (Igbo)](../ig/README.md) | `ig` | ~30 mln. | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 57 | Nigerija, Beninas, Togas | [Jorubų (Yorùbá)](../yo/README.md) | `yo` | ~45 mln. | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 58 | Norvegija | [Norvegų (Norsk)](../no/README.md) | `no` | ~5.5 mln. | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 59 | Nyderlandai, Belgija, Surinamas | [Olandų (Nederlands)](../du/README.md) | `du` | ~25 mln. | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 60 | Pakistanas, Indija | [Urdų (اردو)](../ur/README.md) | `ur` | ~230 mln. | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 61 | Pakistanas, Indija | [Sindų (سنڌي)](../sd/README.md) | `sd` | ~35 mln. | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 62 | Pakistanas, Indija | [Pendžabų (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 mln. | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 63 | Paragvajus, Argentina | [Gvaranių (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 mln. | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 64 | Peru, Bolivija, Ekvadoras | [Kečujų (Runasimi)](../qu/README.md) | `qu` | ~8 mln. | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 65 | Pietų Afrika, Namibija | [Afrikanų (Afrikaans)](../af/README.md) | `af` | ~17 mln. | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 66 | Pietų Afrika | [Kosų (isiXhosa)](../xh/README.md) | `xh` | ~20 mln. | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 67 | Pietų Afrika | [Zulų (isiZulu)](../zu/README.md) | `zu` | ~28 mln. | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 68 | Pietų Korėja, Šiaurės Korėja | [Korėjiečių (한국어)](../ko/README.md) | `ko` | ~82 mln. | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 69 | Prancūzija, Belgija, Šveicarija, Kanada | [Prancūzų (Français)](../fr/README.md) | `fr` | ~310 mln. | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 70 | Ruanda, Uganda, Kongas-Kinšasa | [Kinjaruandų (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 mln. | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 71 | Rumunija, Moldova | [Rumunų (Română)](../ro/README.md) | `ro` | ~24 mln. | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 72 | Rusija | [Baškirų (Башҡортса)](../ba/README.md) | `ba` | ~1.2 mln. | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 73 | Rusija | [Čečėnų (Нохчийн)](../ce/README.md) | `ce` | ~1.5 mln. | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 74 | Rusija, Baltarusija, Kazachstanas | [Rusų (Русский)](../ru/README.md) | `ru` | ~255 mln. | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 75 | Rusija, Baltarusija, Ukraina, Serbija | [Bažnytinė slavų (Словѣ́ньскъ)](../cu/README.md) | `cu` | liturginė | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 76 | Rusija | [Totorių (Татарча)](../tt/README.md) | `tt` | ~5 mln. | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 77 | Rusija | [Čiuvašų (Чӑвашла)](../cv/README.md) | `cv` | ~1 mln. | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 78 | Serbija, Juodkalnija, Bosnija ir Hercegovina | [Serbų (Српски)](../sr/README.md) | `sr` | ~9 mln. | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 79 | Sirija, Irakas, Libanas | [Sirų (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | liturginė | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 80 | Slovakija | [Slovakų (Slovenčina)](../sk/README.md) | `sk` | ~5.4 mln. | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 81 | Slovėnija | [Slovėnų (Slovenščina)](../sl/README.md) | `sl` | ~2.5 mln. | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 82 | Somalis, Etiopija, Džibutis | [Somaliečių (Soomaali)](../so/README.md) | `so` | ~22 mln. | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 83 | Suomija | [Suomių (Suomi)](../fi/README.md) | `fi` | ~5.5 mln. | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 84 | Tadžikija | [Tadžikų (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 mln. | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 85 | Tailandas | [Tajų (ไทย)](../th/README.md) | `th` | ~61 mln. | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 86 | Tanzanija, Kenija, Uganda, Kongas-Kinšasa | [Suahilių (Kiswahili)](../sw/README.md) | `sw` | ~100 mln. | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 87 | Tarptautinė | [Esperanto](../eo/README.md) | `eo` | ~2 mln. | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 88 | Turkija, Irakas, Iranas, Sirija | [Kurdų (Kurdî)](../ku/README.md) | `ku` | ~30 mln. | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 89 | Turkija, Kipras | [Turkų (Türkçe)](../tr/README.md) | `tr` | ~88 mln. | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 90 | Turkmėnistanas | [Turkmėnų (Türkmençe)](../tk/README.md) | `tk` | ~7 mln. | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 91 | Ukraina | [Ukrainiečių (Українська)](../uk/README.md) | `uk` | ~35 mln. | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 92 | Uzbekistanas, Afganistanas | [Uzbekų (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 mln. | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 93 | Vatikano Miesto Valstybė | [Lotynų (Latina)](../la/README.md) | `la` | liturginė | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 94 | Vengrija | [Vengrų (Magyar)](../hu/README.md) | `hu` | ~13 mln. | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 95 | Vietnamas | [Vietnamiečių (Tiếng Việt)](../vi/README.md) | `vi` | ~86 mln. | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 96 | Vokietija, Austrija, Šveicarija | [Vokiečių (Deutsch)](../de/README.md) | `de` | ~130 mln. | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 97 | Zimbabvė, Mozambikas | [Šonų (chiShona)](../sn/README.md) | `sn` | ~14 mln. | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 98 | Čekija | [Čekų (Čeština)](../cs/README.md) | `cs` | ~10.7 mln. | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 99 | Šiaurės Makedonija | [Makedonų (Македонски)](../mk/README.md) | `mk` | ~2 mln. | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 100 | Šri Lanka | [Sinhalų (සිංහල)](../si/README.md) | `si` | ~17 mln. | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 101 | Švedija, Suomija | [Švedų (Svenska)](../sv/README.md) | `sv` | ~10.5 mln. | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 102 | Indija | [Maratų (मराठी)](../mr/README.md) | `mr` | ~95 mln. | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Indija | [Hindi (हिन्दी)](../hin/README.md) | `hin` | ~610 mln. | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Indija | [Asamų (অসমীয়া)](../as/README.md) | `as` | ~15 mln. | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Indija | [Gudžaratų (ગુજરાતી)](../gu/README.md) | `gu` | ~60 mln. | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Indija | [Odijų (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 mln. | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Indija, Šri Lanka, Singapūras | [Tamilų (தமிழ்)](../tam/README.md) | `tam` | ~85 mln. | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Indija | [Telugų (తెలుగు)](../te/README.md) | `te` | ~95 mln. | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Indija | [Kanadų (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 mln. | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Indija | [Malajalių (മലയാളം)](../ml/README.md) | `ml` | ~38 mln. | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
