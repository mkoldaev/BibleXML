# Kutsal Kitap — Türkçe (`tr`)

- **Dil kodu**: `tr`
- **XML dosyası**: [`trbible.xml`](./trbible.xml) (4.54 MB)
- **Ülkeler**: Türkiye, Kıbrıs
- **Konuşanlar**: ~88 milyon
- **Çeviri**: Kutsal Kitap (Yeni Çeviri)
- **İçerik**: **66 kitap**, **1189 bölüm**, **29 688 ayet**

## XML formatı (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="tr">Kutsal Kitap (Yeni Çeviri)</version>
	</descripion>
	<chapterviews>
		<chapter name="Bölüm"/>
		<psalom name="Mezmurlar"/>
	</chapterviews>
	<booknames>
		<book name="Yaratılış" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">Başlangıçta Tanrı göğü ve yeri yarattı.</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("trbible.xml")  # XML dosyasını yükle
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # Kitap 1, bölüm 1, ayet 1 yazdır
```

## Dünya kapsama haritası (110 dil)

![Dünya kapsama haritası (110 dil)](../world_coverage_110.svg)

## Projenin tüm 110 dili (ülkelere göre gruplanmış)

| # | Ülke | Dil | Dil kodu | Konuşanlar | Bölümler / Ayetler | XML | Çeviri |
|---:|---|---|---|---:|---:|---|---|
| 1 | Afganistan, Pakistan | [Peştuca (پښتو)](../ps/README.md) | `ps` | ~55 milyon | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 2 | Almanya, Avusturya, İsviçre | [Almanca (Deutsch)](../de/README.md) | `de` | ~130 milyon | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 3 | Amerika Birleşik Devletleri, Birleşik Krallık, Kanada, Avustralya | [İngilizce (English)](../en/README.md) | `en` | ~1 500 milyon | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 4 | Arnavutluk, Kosova | [Arnavutça (Shqip)](../sq/README.md) | `sq` | ~7.5 milyon | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 5 | Azerbaycan | [Azerbaycan dili (Azərbaycan)](../az/README.md) | `az` | ~35 milyon | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 6 | Bangladeş, Hindistan | [Bengalce (বাংলা)](../bn/README.md) | `bn` | ~270 milyon | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 7 | Belarus | [Belarusça (Беларуская)](../be/README.md) | `be` | ~6 milyon | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 8 | Birleşik Krallık | [Galce (Cymraeg)](../cy/README.md) | `cy` | ~0.9 milyon | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 9 | Birleşik Krallık | [İskoç Gaelcesi (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 milyon | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 10 | Bosna-Hersek | [Boşnakça (Bosanski)](../bs/README.md) | `bs` | ~2.5 milyon | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 11 | Brezilya, Portekiz, Angola, Mozambik | [Portekizce (Português)](../pt/README.md) | `pt` | ~265 milyon | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 12 | Bulgaristan | [Bulgarca (Български)](../bg/README.md) | `bg` | ~8 milyon | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 13 | Danimarka, Grönland | [Danca (Dansk)](../da/README.md) | `da` | ~6 milyon | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 14 | Endonezya | [Endonezce (Bahasa Indonesia)](../id/README.md) | `id` | ~200 milyon | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 15 | Endonezya | [Cava dili (Basa Jawa)](../jv/README.md) | `jv` | ~80 milyon | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 16 | Endonezya | [Sunda dili (Basa Sunda)](../su/README.md) | `su` | ~42 milyon | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 17 | Eritre, Etiyopya | [Tigrinya dili (ትግርኛ)](../ti/README.md) | `ti` | ~9 milyon | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 18 | Ermenistan | [Ermenice (Հայերեն)](../hy/README.md) | `hy` | ~6 milyon | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 19 | Estonya | [Estonca (Eesti)](../et/README.md) | `et` | ~1.1 milyon | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 20 | Etiyopya, Kenya | [Oromo dili (Afaan Oromoo)](../om/README.md) | `om` | ~40 milyon | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 21 | Etiyopya | [Amharca (አማርኛ)](../am/README.md) | `am` | ~57 milyon | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 22 | Filipinler | [Sebuano dili (Cebuano)](../ceb/README.md) | `ceb` | ~25 milyon | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 23 | Filipinler | [Filipince (Tagalog)](../tl/README.md) | `tl` | ~83 milyon | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 24 | Finlandiya | [Fince (Suomi)](../fi/README.md) | `fi` | ~5.5 milyon | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 25 | Fransa, Belçika, İsviçre, Kanada | [Fransızca (Français)](../fr/README.md) | `fr` | ~310 milyon | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 26 | Güney Afrika, Namibya | [Afrikaanca (Afrikaans)](../af/README.md) | `af` | ~17 milyon | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 27 | Güney Afrika | [Zosa dili (isiXhosa)](../xh/README.md) | `xh` | ~20 milyon | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 28 | Güney Afrika | [Zuluca (isiZulu)](../zu/README.md) | `zu` | ~28 milyon | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 29 | Güney Kore, Kuzey Kore | [Korece (한국어)](../ko/README.md) | `ko` | ~82 milyon | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 30 | Gürcistan | [Gürcüce (ქართული)](../ka/README.md) | `ka` | ~4 milyon | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 31 | Haiti | [Haiti Kreyolu (Kreyòl)](../ht/README.md) | `ht` | ~12 milyon | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 32 | Hollanda, Belçika, Surinam | [Felemenkçe (Nederlands)](../du/README.md) | `du` | ~25 milyon | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 33 | Hırvatistan, Bosna-Hersek | [Hırvatça (Hrvatski)](../hr/README.md) | `hr` | ~5.5 milyon | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 34 | İran, Afganistan | [Farsça (فارسی)](../fa/README.md) | `fa` | ~110 milyon | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 35 | İrlanda | [İrlandaca (Gaeilge)](../ga/README.md) | `ga` | ~1.8 milyon | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 36 | İspanya, Andorra | [Katalanca (Català)](../ca/README.md) | `ca` | ~10 milyon | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 37 | İspanya, Meksika, Arjantin, Kolombiya | [İspanyolca (Español)](../es/README.md) | `es` | ~560 milyon | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 38 | İspanya, Fransa | [Baskça (Euskara)](../eu/README.md) | `eu` | ~0.8 milyon | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 39 | İspanya | [Galiçyaca (Galego)](../gl/README.md) | `gl` | ~2.4 milyon | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 40 | İsrail | [İbranice (עברית)](../heb/README.md) | `heb` | ~9.5 milyon | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 41 | İsveç, Finlandiya | [İsveççe (Svenska)](../sv/README.md) | `sv` | ~10.5 milyon | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 42 | İtalya, İsviçre | [İtalyanca (Italiano)](../it/README.md) | `it` | ~68 milyon | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 43 | İzlanda | [İzlandaca (Íslenska)](../is/README.md) | `is` | ~0.38 milyon | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 44 | Japonya | [Japonca (日本語)](../jap/README.md) | `jap` | ~125 milyon | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 45 | Kamboçya | [Khmer dili (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 milyon | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 46 | Kazakistan | [Kazakça (Қазақша)](../kk/README.md) | `kk` | ~16 milyon | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 47 | Kongo - Kinşasa, Kongo - Brazavil | [Lingala (Lingála)](../ln/README.md) | `ln` | ~40 milyon | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 48 | Kuzey Makedonya | [Makedonca (Македонски)](../mk/README.md) | `mk` | ~2 milyon | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 49 | Kırgızistan | [Kırgızca (Кыргызча)](../ky/README.md) | `ky` | ~5 milyon | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 50 | Laos | [Lao dili (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 milyon | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 51 | Letonya | [Letonca (Latviešu)](../lv/README.md) | `lv` | ~1.8 milyon | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 52 | Litvanya | [Litvanca (Lietuvių)](../lt/README.md) | `lt` | ~3 milyon | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 53 | Macaristan | [Macarca (Magyar)](../hu/README.md) | `hu` | ~13 milyon | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 54 | Madagaskar | [Malgaşça (Malagasy)](../mg/README.md) | `mg` | ~25 milyon | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 55 | Malezya, Brunei, Singapur | [Malayca (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 milyon | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 56 | Malta | [Maltaca (Malti)](../mt/README.md) | `mt` | ~0.5 milyon | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 57 | Moğolistan, Çin | [Moğolca (Монгол)](../mn/README.md) | `mn` | ~6 milyon | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 58 | Myanmar (Burma) | [Birman dili (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 milyon | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 59 | Mısır, Suudi Arabistan, Irak, Fas | [Arapça (العربية)](../ara/README.md) | `ara` | ~380 milyon | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 60 | Nepal, Hindistan, Butan | [Nepalce (नेपाली)](../ne/README.md) | `ne` | ~25 milyon | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 61 | Nijerya, Nijer, Gana | [Hausa dili (Hausa)](../ha/README.md) | `ha` | ~75 milyon | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 62 | Nijerya | [İbo dili (Igbo)](../ig/README.md) | `ig` | ~30 milyon | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 63 | Nijerya, Benin, Togo | [Yorubaca (Yorùbá)](../yo/README.md) | `yo` | ~45 milyon | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 64 | Norveç | [Norveççe (Norsk)](../no/README.md) | `no` | ~5.5 milyon | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 65 | Pakistan, Hindistan | [Urduca (اردو)](../ur/README.md) | `ur` | ~230 milyon | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 66 | Pakistan, Hindistan | [Sindhi dili (سنڌي)](../sd/README.md) | `sd` | ~35 milyon | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 67 | Pakistan, Hindistan | [Pencapça (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 milyon | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 68 | Paraguay, Arjantin | [Guarani dili (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 milyon | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 69 | Peru, Bolivya, Ekvador | [Keçuva dili (Runasimi)](../qu/README.md) | `qu` | ~8 milyon | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 70 | Polonya | [Lehçe (Polski)](../pl/README.md) | `pl` | ~40 milyon | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 71 | Romanya, Moldova | [Rumence (Română)](../ro/README.md) | `ro` | ~24 milyon | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 72 | Ruanda, Uganda, Kongo - Kinşasa | [Kinyarwanda (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 milyon | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 73 | Rusya | [Başkırtça (Башҡортса)](../ba/README.md) | `ba` | ~1.2 milyon | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 74 | Rusya | [Çeçence (Нохчийн)](../ce/README.md) | `ce` | ~1.5 milyon | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 75 | Rusya, Belarus, Kazakistan | [Rusça (Русский)](../ru/README.md) | `ru` | ~255 milyon | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 76 | Rusya, Belarus, Ukrayna, Sırbistan | [Kilise Slavcası (Словѣ́ньскъ)](../cu/README.md) | `cu` | litürjik | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 77 | Rusya | [Tatarca (Татарча)](../tt/README.md) | `tt` | ~5 milyon | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 78 | Rusya | [Çuvaşça (Чӑвашла)](../cv/README.md) | `cv` | ~1 milyon | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 79 | Slovakya | [Slovakça (Slovenčina)](../sk/README.md) | `sk` | ~5.4 milyon | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 80 | Slovenya | [Slovence (Slovenščina)](../sl/README.md) | `sl` | ~2.5 milyon | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 81 | Somali, Etiyopya, Cibuti | [Somalice (Soomaali)](../so/README.md) | `so` | ~22 milyon | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 82 | Sri Lanka | [Sinhali dili (සිංහල)](../si/README.md) | `si` | ~17 milyon | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 83 | Suriye, Irak, Lübnan | [Süryanice (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | litürjik | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 84 | Sırbistan, Karadağ, Bosna-Hersek | [Sırpça (Српски)](../sr/README.md) | `sr` | ~9 milyon | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 85 | Tacikistan | [Tacikçe (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 milyon | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 86 | Tanzanya, Kenya, Uganda, Kongo - Kinşasa | [Svahili dili (Kiswahili)](../sw/README.md) | `sw` | ~100 milyon | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 87 | Tayland | [Tayca (ไทย)](../th/README.md) | `th` | ~61 milyon | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 88 | Türkiye, Irak, İran, Suriye | [Kürtçe (Kurdî)](../ku/README.md) | `ku` | ~30 milyon | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 89 | Türkiye, Kıbrıs | **▶ Türkçe** | `tr` | ~88 milyon | 1189 / 29 688 | [`trbible.xml`](./trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 90 | Türkmenistan | [Türkmence (Türkmençe)](../tk/README.md) | `tk` | ~7 milyon | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 91 | Ukrayna | [Ukraynaca (Українська)](../uk/README.md) | `uk` | ~35 milyon | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 92 | Uluslararası | [Esperanto](../eo/README.md) | `eo` | ~2 milyon | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 93 | Vatikan | [Latince (Latina)](../la/README.md) | `la` | litürjik | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 94 | Vietnam | [Vietnamca (Tiếng Việt)](../vi/README.md) | `vi` | ~86 milyon | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 95 | Yeni Zelanda | [Maori dili (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 milyon | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 96 | Yunanistan, Kıbrıs | [Yunanca (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 milyon | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 97 | Zimbabve, Mozambik | [Şona dili (chiShona)](../sn/README.md) | `sn` | ~14 milyon | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 98 | Çekya | [Çekçe (Čeština)](../cs/README.md) | `cs` | ~10.7 milyon | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 99 | Çin, Kazakistan | [Uygurca (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 milyon | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 100 | Çin, Tayvan, Singapur | [Çince (中文)](../zh/README.md) | `zh` | ~1 140 milyon | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 101 | Özbekistan, Afganistan | [Özbekçe (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 milyon | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 102 | Hindistan | [Marathi dili (मराठी)](../mr/README.md) | `mr` | ~95 milyon | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | Hindistan | [Hintçe (हिन्दी)](../hin/README.md) | `hin` | ~610 milyon | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | Hindistan | [Assamca (অসমীয়া)](../as/README.md) | `as` | ~15 milyon | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | Hindistan | [Güceratça (ગુજરાતી)](../gu/README.md) | `gu` | ~60 milyon | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | Hindistan | [Oriya dili (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 milyon | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | Hindistan, Sri Lanka, Singapur | [Tamilce (தமிழ்)](../tam/README.md) | `tam` | ~85 milyon | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | Hindistan | [Telugu dili (తెలుగు)](../te/README.md) | `te` | ~95 milyon | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | Hindistan | [Kannada dili (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 milyon | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | Hindistan | [Malayalam dili (മലയാളം)](../ml/README.md) | `ml` | ~38 milyon | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
