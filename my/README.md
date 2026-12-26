# သမ္မာကျမ်းစာ — မြန်မာဘာသာ (`my`)

- **ဘာသာစကားကုဒ်**: `my`
- **XML ဖိုင်**: [`mybible.xml`](./mybible.xml) (12.03 MB)
- **နိုင်ငံများ**: မြန်မာ
- **ပြောဆိုသူများ**: ~43 သန်း
- **ဘာသာပြန်**: Judson Bible (1928)
- **ပါဝင်မှု**: **66 ကျမ်း**, **1189 အခန်း**, **29 046 အငယ်**

## XML ဖော်မတ် (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="my">သမ္မာကျမ်းစာ — Judson Bible (1928)</version>
	</descripion>
	<chapterviews>
		<chapter name="အခန်းကြီး"/>
		<psalom name="ဆာလံ"/>
	</chapterviews>
	<booknames>
		<book name="ကမ္ဘာဦး" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">အ စ အ ဦး ၌ ဘု ရား သ ခင် သည် မိုး မြေ ကို ဖန် ဆင်း တော် မူ ၏။</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("mybible.xml")  # XML ဖိုင်ကို ဖွင့်ပါ
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # ကျမ်း ၁၊ အခန်းကြီး ၁၊ အငယ် ၁ ကို ပြပါ
```

## ကမ္ဘာ့လွှမ်းခြုံမှုမြေပုံ (ဘာသာစကား ၁၁၀)

![ကမ္ဘာ့လွှမ်းခြုံမှုမြေပုံ (ဘာသာစကား ၁၁၀)](../world_coverage_110.svg)

## ပရောဂျက်၏ ဘာသာစကား ၁၁၀ လုံး (နိုင်ငံအလိုက်)

| # | နိုင်ငံ | ဘာသာစကား | ဘာသာစကားကုဒ် | ပြောဆိုသူများ | အခန်း / အငယ် | XML | ဘာသာပြန် |
|---:|---|---|---|---:|---:|---|---|
| 1 | ကမ္ဘောဒီးယား | [ခမာ (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 သန်း | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 2 | ကာဂျစ္စတန် | [ကာဂျစ် (Кыргызча)](../ky/README.md) | `ky` | ~5 သန်း | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 3 | ကာဇက်စတန် | [ကာဇာချ (Қазақша)](../kk/README.md) | `kk` | ~16 သန်း | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 4 | ကွန်ဂို, ကွန်ဂို-ဘရာဇာဗီးလ် | [လင်ဂါလာ (Lingála)](../ln/README.md) | `ln` | ~40 သန်း | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 5 | ခရိုအေးရှား, ဘော့စနီးယားနှင့် ဟာဇီဂိုဗီနား | [ခရိုအေးရှား (Hrvatski)](../hr/README.md) | `hr` | ~5.5 သန်း | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 6 | ချက်ကီယား | [ချက် (Čeština)](../cs/README.md) | `cs` | ~10.7 သန်း | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 7 | ဂရိ, ဆိုက်ပရပ်စ် | [ဂရိ (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 သန်း | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 8 | ဂျပန် | [ဂျပန် (日本語)](../jap/README.md) | `jap` | ~125 သန်း | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 9 | ဂျာမနီ, ဩစတြီးယား, ဆွစ်ဇာလန် | [ဂျာမန် (Deutsch)](../de/README.md) | `de` | ~130 သန်း | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 10 | ဂျော်ဂျီယာ | [ဂျော်ဂျီယာ (ქართული)](../ka/README.md) | `ka` | ~4 သန်း | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 11 | စပိန်, အန်ဒိုရာ | [ကတ်တလန် (Català)](../ca/README.md) | `ca` | ~10 သန်း | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 12 | စပိန်, မက်ကဆီကို, အာဂျင်တီးနား, ကိုလံဘီယာ | [စပိန် (Español)](../es/README.md) | `es` | ~560 သန်း | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 13 | စပိန်, ပြင်သစ် | [ဘာစ်ခ် (Euskara)](../eu/README.md) | `eu` | ~0.8 သန်း | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 14 | စပိန် | [ဂါလီစီယာ (Galego)](../gl/README.md) | `gl` | ~2.4 သန်း | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 15 | ဆလိုဗက်ကီးယား | [ဆလိုဗက် (Slovenčina)](../sk/README.md) | `sk` | ~5.4 သန်း | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 16 | ဆလိုဗေးနီးယား | [ဆလိုဗေးနီးယား (Slovenščina)](../sl/README.md) | `sl` | ~2.5 သန်း | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 17 | ဆားဘီးယား, မွန်တီနိဂရိုး, ဘော့စနီးယားနှင့် ဟာဇီဂိုဗီနား | [ဆားဘီးယား (Српски)](../sr/README.md) | `sr` | ~9 သန်း | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 18 | ဆိုမာလီယာ, အီသီယိုးပီးယား, ဂျီဘူတီ | [ဆိုမာလီ (Soomaali)](../so/README.md) | `so` | ~22 သန်း | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 19 | ဆီးရီးယား, အီရတ်, လက်ဘနွန် | [ဆီးရီးယား (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | ဘာသာရေး | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 20 | ဆွီဒင်, ဖင်လန် | [ဆွီဒင် (Svenska)](../sv/README.md) | `sv` | ~10.5 သန်း | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 21 | ဇင်ဘာဘွေ, မိုဇမ်ဘစ် | [ရှိုနာ (chiShona)](../sn/README.md) | `sn` | ~14 သန်း | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 22 | တန်ဇန်းနီးယား, ကင်ညာ, ယူဂန်းဒါး, ကွန်ဂို | [ဆွာဟီလီ (Kiswahili)](../sw/README.md) | `sw` | ~100 သန်း | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 23 | တရုတ်, ကာဇက်စတန် | [ဝီဂါ (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 သန်း | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 24 | တရုတ်, ထိုင်ဝမ်, စင်္ကာပူ | [တရုတ် (中文)](../zh/README.md) | `zh` | ~1 140 သန်း | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 25 | တာဂျီကစ္စတန် | [တာဂျစ် (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 သန်း | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 26 | တာ့ခ်မင်နစ္စတန် | [တာ့ခ်မင်နစ္စတန် (Türkmençe)](../tk/README.md) | `tk` | ~7 သန်း | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 27 | တူရကီ, အီရတ်, အီရန်, ဆီးရီးယား | [ကဒ် (Kurdî)](../ku/README.md) | `ku` | ~30 သန်း | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 28 | တူရကီ, ဆိုက်ပရပ်စ် | [တူရကီ (Türkçe)](../tr/README.md) | `tr` | ~88 သန်း | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 29 | တောင်ကိုရီးယား, မြောက်ကိုရီးယား | [ကိုရီးယား (한국어)](../ko/README.md) | `ko` | ~82 သန်း | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 30 | တောင်အာဖရိက, နမီးဘီးယား | [တောင်အာဖရိက (Afrikaans)](../af/README.md) | `af` | ~17 သန်း | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 31 | တောင်အာဖရိက | [ဇိုစာ (isiXhosa)](../xh/README.md) | `xh` | ~20 သန်း | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 32 | တောင်အာဖရိက | [ဇူးလူး (isiZulu)](../zu/README.md) | `zu` | ~28 သန်း | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 33 | ထိုင်း | [ထိုင်း (ไทย)](../th/README.md) | `th` | ~61 သန်း | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 34 | ဒိန်းမတ်, ဂရင်းလန်း | [ဒိန်းမတ် (Dansk)](../da/README.md) | `da` | ~6 သန်း | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 35 | နယူးဇီလန် | [မာအိုရီ (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 သန်း | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 36 | နယ်သာလန်, ဘယ်လ်ဂျီယမ်, ဆူရာနမ် | [ဒတ်ခ်ျ (Nederlands)](../du/README.md) | `du` | ~25 သန်း | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 37 | နိုင်ဂျီးရီးယား, နိုင်ဂျာ, ဂါနာ | [ဟာဥစာ (Hausa)](../ha/README.md) | `ha` | ~75 သန်း | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 38 | နိုင်ဂျီးရီးယား | [အစ္ဂဘို (Igbo)](../ig/README.md) | `ig` | ~30 သန်း | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 39 | နိုင်ဂျီးရီးယား, ဘီနင်, တိုဂို | [ယိုရူဘာ (Yorùbá)](../yo/README.md) | `yo` | ~45 သန်း | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 40 | နိုင်ငံတကာ | [အက်စ်ပရန်တို (Esperanto)](../eo/README.md) | `eo` | ~2 သန်း | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 41 | နီပေါ, အိန္ဒိယ, ဘူတန် | [နီပေါ (नेपाली)](../ne/README.md) | `ne` | ~25 သန်း | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 42 | နော်ဝေ | [နော်ဝေး (Norsk)](../no/README.md) | `no` | ~5.5 သန်း | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 43 | ပါကစ္စတန်, အိန္ဒိယ | [အူရ်ဒူ (اردو)](../ur/README.md) | `ur` | ~230 သန်း | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 44 | ပါကစ္စတန်, အိန္ဒိယ | [စင်ဒီ (سنڌي)](../sd/README.md) | `sd` | ~35 သန်း | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 45 | ပါကစ္စတန်, အိန္ဒိယ | [ပန်ချာပီ (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 သန်း | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 46 | ပါရာဂွေး, အာဂျင်တီးနား | [ဂူအာရာနီ (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 သန်း | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 47 | ပိုလန် | [ပိုလန် (Polski)](../pl/README.md) | `pl` | ~40 သန်း | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 48 | ပီရူး, ဘိုလီးဗီးယား, အီကွေဒေါ | [ခီချူဝါအိုဝါ (Runasimi)](../qu/README.md) | `qu` | ~8 သန်း | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 49 | ပြင်သစ်, ဘယ်လ်ဂျီယမ်, ဆွစ်ဇာလန်, ကနေဒါ | [ပြင်သစ် (Français)](../fr/README.md) | `fr` | ~310 သန်း | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 50 | ဖင်လန် | [ဖင်လန် (Suomi)](../fi/README.md) | `fi` | ~5.5 သန်း | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 51 | ဖိလစ်ပိုင် | [စီဗူအာနို (Cebuano)](../ceb/README.md) | `ceb` | ~25 သန်း | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 52 | ဖိလစ်ပိုင် | [ဖိလစ်ပိုင် (Tagalog)](../tl/README.md) | `tl` | ~83 သန်း | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 53 | ဗာတီကန်စီးတီး | [လက်တင် (Latina)](../la/README.md) | `la` | ဘာသာရေး | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 54 | ဗီယက်နမ် | [ဗီယက်နမ် (Tiếng Việt)](../vi/README.md) | `vi` | ~86 သန်း | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 55 | ဘင်္ဂလားဒေ့ရှ်, အိန္ဒိယ | [ဘင်္ဂါလီ (বাংলা)](../bn/README.md) | `bn` | ~270 သန်း | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 56 | ဘရာဇီး, ပေါ်တူဂီ, အန်ဂိုလာ, မိုဇမ်ဘစ် | [ပေါ်တူဂီ (Português)](../pt/README.md) | `pt` | ~265 သန်း | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 57 | ဘီလာရုစ် | [ဘီလာရုစ် (Беларуская)](../be/README.md) | `be` | ~6 သန်း | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 58 | ဘူလ်ဂေးရီးယား | [ဘူလ်ဂေးရီးယား (Български)](../bg/README.md) | `bg` | ~8 သန်း | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 59 | ဘော့စနီးယားနှင့် ဟာဇီဂိုဗီနား | [ဘော့စ်နီးယား (Bosanski)](../bs/README.md) | `bs` | ~2.5 သန်း | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 60 | မဒါဂတ်စကား | [မာလဂက်စီ (Malagasy)](../mg/README.md) | `mg` | ~25 သန်း | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 61 | မလေးရှား, ဘရူနိုင်း, စင်္ကာပူ | [မလေး (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 သန်း | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 62 | မောလ်တာ | [မော်လ်တာ (Malti)](../mt/README.md) | `mt` | ~0.5 သန်း | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 63 | မြန်မာ | **▶ မြန်မာ (မြန်မာဘာသာ)** | `my` | ~43 သန်း | 1189 / 29 046 | [`mybible.xml`](./mybible.xml) | Judson Bible (1928) |
| 64 | မြောက် မက်ဆီဒိုးနီးယား | [မက်ဆီဒိုးနီးယား (Македонски)](../mk/README.md) | `mk` | ~2 သန်း | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 65 | မွန်ဂိုးလီးယား, တရုတ် | [မွန်ဂိုလီးယား (Монгол)](../mn/README.md) | `mn` | ~6 သန်း | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 66 | ယူကရိန်း | [ယူကရိန်း (Українська)](../uk/README.md) | `uk` | ~35 သန်း | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 67 | ယူနိုက်တက်ကင်းဒမ်း | [ဝေလ (Cymraeg)](../cy/README.md) | `cy` | ~0.9 သန်း | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 68 | ယူနိုက်တက်ကင်းဒမ်း | [စကော့တစ်ရှ် ဂေးလစ်ခ် (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 သန်း | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 69 | ရဝန်ဒါ, ယူဂန်းဒါး, ကွန်ဂို | [ကင်ရာဝန်ဒါ (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 သန်း | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 70 | ရိုမေးနီးယား, မောလ်ဒိုဗာ | [ရိုမေနီယား (Română)](../ro/README.md) | `ro` | ~24 သန်း | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 71 | ရုရှား | [ဘက်ရှ်ကာ (Башҡортса)](../ba/README.md) | `ba` | ~1.2 သန်း | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 72 | ရုရှား | [ချက်ချန်း (Нохчийн)](../ce/README.md) | `ce` | ~1.5 သန်း | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 73 | ရုရှား, ဘီလာရုစ်, ကာဇက်စတန် | [ရုရှ (Русский)](../ru/README.md) | `ru` | ~255 သန်း | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 74 | ရုရှား, ဘီလာရုစ်, ယူကရိန်း, ဆားဘီးယား | [ချပ်ချ် စလာဗစ် (Словѣ́ньскъ)](../cu/README.md) | `cu` | ဘာသာရေး | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 75 | ရုရှား | [တာတာ (Татарча)](../tt/README.md) | `tt` | ~5 သန်း | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 76 | ရုရှား | [ချူဗက်ရှ် (Чӑвашла)](../cv/README.md) | `cv` | ~1 သန်း | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 77 | လစ်သူဝေးနီးယား | [လစ်သူဝေးနီးယား (Lietuvių)](../lt/README.md) | `lt` | ~3 သန်း | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 78 | လတ်ဗီးယား | [လတ်ဗီးယား (Latviešu)](../lv/README.md) | `lv` | ~1.8 သန်း | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 79 | လာအို | [လာအို (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 သန်း | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 80 | သီရိလင်္ကာ | [စင်ဟာလာ (සිංහල)](../si/README.md) | `si` | ~17 သန်း | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 81 | ဟန်ဂေရီ | [ဟန်ဂေရီ (Magyar)](../hu/README.md) | `hu` | ~13 သန်း | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 82 | ဟေတီ | [ဟေတီ (Kreyòl)](../ht/README.md) | `ht` | ~12 သန်း | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 83 | အက်စတိုးနီးယား | [အက်စ်တိုးနီးယား (Eesti)](../et/README.md) | `et` | ~1.1 သန်း | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 84 | အင်ဒိုနီးရှား | [အင်ဒိုနီးရှား (Bahasa Indonesia)](../id/README.md) | `id` | ~200 သန်း | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 85 | အင်ဒိုနီးရှား | [ဂျာဗား (Basa Jawa)](../jv/README.md) | `jv` | ~80 သန်း | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 86 | အင်ဒိုနီးရှား | [ဆူဒန် (Basa Sunda)](../su/README.md) | `su` | ~42 သန်း | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 87 | အစ္စရေး | [ဟီးဘရူး (עברית)](../heb/README.md) | `heb` | ~9.5 သန်း | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 88 | အဇာဘိုင်ဂျန် | [အဇာဘိုင်ဂျန် (Azərbaycan)](../az/README.md) | `az` | ~35 သန်း | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 89 | အမေရိကန် ပြည်ထောင်စု, ယူနိုက်တက်ကင်းဒမ်း, ကနေဒါ, ဩစတြေးလျ | [အင်္ဂလိပ် (English)](../en/README.md) | `en` | ~1 500 သန်း | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 90 | အယ်လ်ဘေးနီးယား, ကိုဆိုဗို | [အယ်လ်ဘေးနီးယား (Shqip)](../sq/README.md) | `sq` | ~7.5 သန်း | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 91 | အာဖဂန်နစ္စတန်, ပါကစ္စတန် | [ပက်ရှ်တွန်း (پښتو)](../ps/README.md) | `ps` | ~55 သန်း | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 92 | အာမေးနီးယား | [အာမေးနီးယား (Հայերեն)](../hy/README.md) | `hy` | ~6 သန်း | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 93 | အိုက်စလန် | [အိုက်စ်လန် (Íslenska)](../is/README.md) | `is` | ~0.38 သန်း | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 94 | အိုင်ယာလန် | [အိုင်းရစ်ရှ် (Gaeilge)](../ga/README.md) | `ga` | ~1.8 သန်း | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 95 | အီဂျစ်, ဆော်ဒီအာရေးဘီးယား, အီရတ်, မော်ရိုကို | [အာရဗီ (العربية)](../ara/README.md) | `ara` | ~380 သန်း | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 96 | အီတလီ, ဆွစ်ဇာလန် | [အီတလီ (Italiano)](../it/README.md) | `it` | ~68 သန်း | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 97 | အီရန်, အာဖဂန်နစ္စတန် | [ပါရှန် (فارسی)](../fa/README.md) | `fa` | ~110 သန်း | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 98 | အီရီထရီးယား, အီသီယိုးပီးယား | [တီဂ်ရင်ယာ (ትግርኛ)](../ti/README.md) | `ti` | ~9 သန်း | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 99 | အီသီယိုးပီးယား, ကင်ညာ | [အိုရိုမို (Afaan Oromoo)](../om/README.md) | `om` | ~40 သန်း | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 100 | အီသီယိုးပီးယား | [အမ်ဟာရစ်ခ် (አማርኛ)](../am/README.md) | `am` | ~57 သန်း | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 101 | ဥဇဘက်ကစ္စတန်, အာဖဂန်နစ္စတန် | [ဥဇဘတ် (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 သန်း | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 102 | အိန္ဒိယ | [မာရသီ (मराठी)](../mr/README.md) | `mr` | ~95 သန်း | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | အိန္ဒိယ | [ဟိန်ဒူ (हिन्दी)](../hin/README.md) | `hin` | ~610 သန်း | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | အိန္ဒိယ | [အာသံ (অসমীয়া)](../as/README.md) | `as` | ~15 သန်း | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | အိန္ဒိယ | [ဂူဂျာရသီ (ગુજરાતી)](../gu/README.md) | `gu` | ~60 သန်း | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | အိန္ဒိယ | [အိုရီရာ (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 သန်း | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | အိန္ဒိယ, သီရိလင်္ကာ, စင်္ကာပူ | [တမီးလ် (தமிழ்)](../tam/README.md) | `tam` | ~85 သန်း | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | အိန္ဒိယ | [တီလီဂူ (తెలుగు)](../te/README.md) | `te` | ~95 သန်း | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | အိန္ဒိယ | [ကန်နာဒါ (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 သန်း | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | အိန္ဒိယ | [မလေယာလမ် (മലയാളം)](../ml/README.md) | `ml` | ~38 သန်း | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
