# 聖書 — 日本語 (`jap`)

- **言語コード**: `jap`
- **XMLファイル**: [`japbible.xml`](./japbible.xml) (6.06 MB)
- **国・地域**: 日本
- **話者数**: ~125 百万人
- **翻訳**: 口語訳聖書 (Kougo-yaku)
- **内容**: **66 書**, **1189 章**, **31 387 節**

## XML形式（`biblexml`）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="jap">口語訳聖書 (Kougo-yaku)</version>
	</descripion>
	<chapterviews>
		<chapter name="章"/>
		<psalom name="詩篇"/>
	</chapterviews>
	<booknames>
		<book name="創世記" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">はじめに神は天と地とを創造された。</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("japbible.xml")  # XMLファイルを読み込む
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # 第1書・第1章・第1節を表示
```

## 世界カバーマップ（110言語）

![世界カバーマップ（110言語）](../world_coverage_110.svg)

## プロジェクト全110言語一覧（国・地域別）

| # | 国・地域 | 言語 | 言語コード | 話者数 | 章 / 節 | XML | 翻訳 |
|---:|---|---|---|---:|---:|---|---|
| 1 | アイスランド | [アイスランド語 (Íslenska)](../is/README.md) | `is` | ~0.38 百万人 | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 2 | アイルランド | [アイルランド語 (Gaeilge)](../ga/README.md) | `ga` | ~1.8 百万人 | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 3 | アゼルバイジャン | [アゼルバイジャン語 (Azərbaycan)](../az/README.md) | `az` | ~35 百万人 | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 4 | アフガニスタン, パキスタン | [パシュトゥー語 (پښتو)](../ps/README.md) | `ps` | ~55 百万人 | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 5 | アメリカ合衆国, イギリス, カナダ, オーストラリア | [英語 (English)](../en/README.md) | `en` | ~1 500 百万人 | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 6 | アルバニア, コソボ | [アルバニア語 (Shqip)](../sq/README.md) | `sq` | ~7.5 百万人 | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 7 | アルメニア | [アルメニア語 (Հայերեն)](../hy/README.md) | `hy` | ~6 百万人 | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 8 | イギリス | [ウェールズ語 (Cymraeg)](../cy/README.md) | `cy` | ~0.9 百万人 | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 9 | イギリス | [スコットランド・ゲール語 (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 百万人 | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 10 | イスラエル | [ヘブライ語 (עברית)](../heb/README.md) | `heb` | ~9.5 百万人 | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 11 | イタリア, スイス | [イタリア語 (Italiano)](../it/README.md) | `it` | ~68 百万人 | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 12 | イラン, アフガニスタン | [ペルシア語 (فارسی)](../fa/README.md) | `fa` | ~110 百万人 | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 13 | インドネシア | [インドネシア語 (Bahasa Indonesia)](../id/README.md) | `id` | ~200 百万人 | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 14 | インドネシア | [ジャワ語 (Basa Jawa)](../jv/README.md) | `jv` | ~80 百万人 | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 15 | インドネシア | [スンダ語 (Basa Sunda)](../su/README.md) | `su` | ~42 百万人 | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 16 | ウクライナ | [ウクライナ語 (Українська)](../uk/README.md) | `uk` | ~35 百万人 | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 17 | ウズベキスタン, アフガニスタン | [ウズベク語 (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 百万人 | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 18 | エジプト, サウジアラビア, イラク, モロッコ | [アラビア語 (العربية)](../ara/README.md) | `ara` | ~380 百万人 | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 19 | エストニア | [エストニア語 (Eesti)](../et/README.md) | `et` | ~1.1 百万人 | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 20 | エチオピア, ケニア | [オロモ語 (Afaan Oromoo)](../om/README.md) | `om` | ~40 百万人 | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 21 | エチオピア | [アムハラ語 (አማርኛ)](../am/README.md) | `am` | ~57 百万人 | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 22 | エリトリア, エチオピア | [ティグリニア語 (ትግርኛ)](../ti/README.md) | `ti` | ~9 百万人 | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 23 | オランダ, ベルギー, スリナム | [オランダ語 (Nederlands)](../du/README.md) | `du` | ~25 百万人 | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 24 | カザフスタン | [カザフ語 (Қазақша)](../kk/README.md) | `kk` | ~16 百万人 | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 25 | カンボジア | [クメール語 (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 百万人 | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 26 | キルギス | [キルギス語 (Кыргызча)](../ky/README.md) | `ky` | ~5 百万人 | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 27 | ギリシャ, キプロス | [ギリシャ語 (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 百万人 | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 28 | クロアチア, ボスニア・ヘルツェゴビナ | [クロアチア語 (Hrvatski)](../hr/README.md) | `hr` | ~5.5 百万人 | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 29 | コンゴ民主共和国(キンシャサ), コンゴ共和国(ブラザビル) | [リンガラ語 (Lingála)](../ln/README.md) | `ln` | ~40 百万人 | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 30 | シリア, イラク, レバノン | [シリア語 (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | 典礼言語 | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 31 | ジョージア | [ジョージア語 (ქართული)](../ka/README.md) | `ka` | ~4 百万人 | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 32 | ジンバブエ, モザンビーク | [ショナ語 (chiShona)](../sn/README.md) | `sn` | ~14 百万人 | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 33 | スウェーデン, フィンランド | [スウェーデン語 (Svenska)](../sv/README.md) | `sv` | ~10.5 百万人 | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 34 | スペイン, アンドラ | [カタロニア語 (Català)](../ca/README.md) | `ca` | ~10 百万人 | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 35 | スペイン, メキシコ, アルゼンチン, コロンビア | [スペイン語 (Español)](../es/README.md) | `es` | ~560 百万人 | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 36 | スペイン, フランス | [バスク語 (Euskara)](../eu/README.md) | `eu` | ~0.8 百万人 | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 37 | スペイン | [ガリシア語 (Galego)](../gl/README.md) | `gl` | ~2.4 百万人 | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 38 | スリランカ | [シンハラ語 (සිංහල)](../si/README.md) | `si` | ~17 百万人 | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 39 | スロバキア | [スロバキア語 (Slovenčina)](../sk/README.md) | `sk` | ~5.4 百万人 | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 40 | スロベニア | [スロベニア語 (Slovenščina)](../sl/README.md) | `sl` | ~2.5 百万人 | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 41 | セルビア, モンテネグロ, ボスニア・ヘルツェゴビナ | [セルビア語 (Српски)](../sr/README.md) | `sr` | ~9 百万人 | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 42 | ソマリア, エチオピア, ジブチ | [ソマリ語 (Soomaali)](../so/README.md) | `so` | ~22 百万人 | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 43 | タイ | [タイ語 (ไทย)](../th/README.md) | `th` | ~61 百万人 | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 44 | タジキスタン | [タジク語 (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 百万人 | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 45 | タンザニア, ケニア, ウガンダ, コンゴ民主共和国(キンシャサ) | [スワヒリ語 (Kiswahili)](../sw/README.md) | `sw` | ~100 百万人 | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 46 | チェコ | [チェコ語 (Čeština)](../cs/README.md) | `cs` | ~10.7 百万人 | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 47 | デンマーク, グリーンランド | [デンマーク語 (Dansk)](../da/README.md) | `da` | ~6 百万人 | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 48 | トルクメニスタン | [トルクメン語 (Türkmençe)](../tk/README.md) | `tk` | ~7 百万人 | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 49 | トルコ, イラク, イラン, シリア | [クルド語 (Kurdî)](../ku/README.md) | `ku` | ~30 百万人 | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 50 | トルコ, キプロス | [トルコ語 (Türkçe)](../tr/README.md) | `tr` | ~88 百万人 | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 51 | ドイツ, オーストリア, スイス | [ドイツ語 (Deutsch)](../de/README.md) | `de` | ~130 百万人 | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 52 | ナイジェリア, ニジェール, ガーナ | [ハウサ語 (Hausa)](../ha/README.md) | `ha` | ~75 百万人 | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 53 | ナイジェリア | [イボ語 (Igbo)](../ig/README.md) | `ig` | ~30 百万人 | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 54 | ナイジェリア, ベナン, トーゴ | [ヨルバ語 (Yorùbá)](../yo/README.md) | `yo` | ~45 百万人 | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 55 | ニュージーランド | [マオリ語 (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 百万人 | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 56 | ネパール, インド, ブータン | [ネパール語 (नेपाली)](../ne/README.md) | `ne` | ~25 百万人 | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 57 | ノルウェー | [ノルウェー語 (Norsk)](../no/README.md) | `no` | ~5.5 百万人 | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 58 | ハイチ | [ハイチ・クレオール語 (Kreyòl)](../ht/README.md) | `ht` | ~12 百万人 | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 59 | ハンガリー | [ハンガリー語 (Magyar)](../hu/README.md) | `hu` | ~13 百万人 | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 60 | バチカン市国 | [ラテン語 (Latina)](../la/README.md) | `la` | 典礼言語 | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 61 | バングラデシュ, インド | [ベンガル語 (বাংলা)](../bn/README.md) | `bn` | ~270 百万人 | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 62 | パキスタン, インド | [ウルドゥー語 (اردو)](../ur/README.md) | `ur` | ~230 百万人 | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 63 | パキスタン, インド | [シンド語 (سنڌي)](../sd/README.md) | `sd` | ~35 百万人 | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 64 | パキスタン, インド | [パンジャブ語 (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 百万人 | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 65 | パラグアイ, アルゼンチン | [グアラニー語 (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 百万人 | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 66 | フィリピン | [セブアノ語 (Cebuano)](../ceb/README.md) | `ceb` | ~25 百万人 | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 67 | フィリピン | [フィリピノ語 (Tagalog)](../tl/README.md) | `tl` | ~83 百万人 | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 68 | フィンランド | [フィンランド語 (Suomi)](../fi/README.md) | `fi` | ~5.5 百万人 | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 69 | フランス, ベルギー, スイス, カナダ | [フランス語 (Français)](../fr/README.md) | `fr` | ~310 百万人 | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 70 | ブラジル, ポルトガル, アンゴラ, モザンビーク | [ポルトガル語 (Português)](../pt/README.md) | `pt` | ~265 百万人 | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 71 | ブルガリア | [ブルガリア語 (Български)](../bg/README.md) | `bg` | ~8 百万人 | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 72 | ベトナム | [ベトナム語 (Tiếng Việt)](../vi/README.md) | `vi` | ~86 百万人 | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 73 | ベラルーシ | [ベラルーシ語 (Беларуская)](../be/README.md) | `be` | ~6 百万人 | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 74 | ペルー, ボリビア, エクアドル | [ケチュア語 (Runasimi)](../qu/README.md) | `qu` | ~8 百万人 | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 75 | ボスニア・ヘルツェゴビナ | [ボスニア語 (Bosanski)](../bs/README.md) | `bs` | ~2.5 百万人 | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 76 | ポーランド | [ポーランド語 (Polski)](../pl/README.md) | `pl` | ~40 百万人 | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 77 | マダガスカル | [マダガスカル語 (Malagasy)](../mg/README.md) | `mg` | ~25 百万人 | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 78 | マルタ | [マルタ語 (Malti)](../mt/README.md) | `mt` | ~0.5 百万人 | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 79 | マレーシア, ブルネイ, シンガポール | [マレー語 (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 百万人 | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 80 | ミャンマー (ビルマ) | [ミャンマー語 (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 百万人 | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 81 | モンゴル, 中国 | [モンゴル語 (Монгол)](../mn/README.md) | `mn` | ~6 百万人 | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 82 | ラオス | [ラオ語 (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 百万人 | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 83 | ラトビア | [ラトビア語 (Latviešu)](../lv/README.md) | `lv` | ~1.8 百万人 | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 84 | リトアニア | [リトアニア語 (Lietuvių)](../lt/README.md) | `lt` | ~3 百万人 | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 85 | ルワンダ, ウガンダ, コンゴ民主共和国(キンシャサ) | [キニアルワンダ語 (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 百万人 | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 86 | ルーマニア, モルドバ | [ルーマニア語 (Română)](../ro/README.md) | `ro` | ~24 百万人 | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 87 | ロシア | [バシキール語 (Башҡортса)](../ba/README.md) | `ba` | ~1.2 百万人 | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 88 | ロシア | [チェチェン語 (Нохчийн)](../ce/README.md) | `ce` | ~1.5 百万人 | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 89 | ロシア, ベラルーシ, カザフスタン | [ロシア語 (Русский)](../ru/README.md) | `ru` | ~255 百万人 | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 90 | ロシア, ベラルーシ, ウクライナ, セルビア | [教会スラブ語 (Словѣ́ньскъ)](../cu/README.md) | `cu` | 典礼言語 | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 91 | ロシア | [タタール語 (Татарча)](../tt/README.md) | `tt` | ~5 百万人 | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 92 | ロシア | [チュヴァシ語 (Чӑвашла)](../cv/README.md) | `cv` | ~1 百万人 | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 93 | 中国, カザフスタン | [ウイグル語 (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 百万人 | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 94 | 中国, 台湾, シンガポール | [中国語 (中文)](../zh/README.md) | `zh` | ~1 140 百万人 | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 95 | 北マケドニア | [マケドニア語 (Македонски)](../mk/README.md) | `mk` | ~2 百万人 | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 96 | 南アフリカ, ナミビア | [アフリカーンス語 (Afrikaans)](../af/README.md) | `af` | ~17 百万人 | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 97 | 南アフリカ | [コサ語 (isiXhosa)](../xh/README.md) | `xh` | ~20 百万人 | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 98 | 南アフリカ | [ズールー語 (isiZulu)](../zu/README.md) | `zu` | ~28 百万人 | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 99 | 国際 | [エスペラント語 (Esperanto)](../eo/README.md) | `eo` | ~2 百万人 | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 100 | 日本 | **▶ 日本語** | `jap` | ~125 百万人 | 1189 / 31 387 | [`japbible.xml`](./japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 101 | 韓国, 北朝鮮 | [韓国語 (한국어)](../ko/README.md) | `ko` | ~82 百万人 | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 102 | インド | [マラーティー語 (मराठी)](../mr/README.md) | `mr` | ~95 百万人 | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | インド | [ヒンディー語 (हिन्दी)](../hin/README.md) | `hin` | ~610 百万人 | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | インド | [アッサム語 (অসমীয়া)](../as/README.md) | `as` | ~15 百万人 | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | インド | [グジャラート語 (ગુજરાતી)](../gu/README.md) | `gu` | ~60 百万人 | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | インド | [オディア語 (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 百万人 | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | インド, スリランカ, シンガポール | [タミル語 (தமிழ்)](../tam/README.md) | `tam` | ~85 百万人 | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | インド | [テルグ語 (తెలుగు)](../te/README.md) | `te` | ~95 百万人 | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | インド | [カンナダ語 (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 百万人 | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | インド | [マラヤーラム語 (മലയാളം)](../ml/README.md) | `ml` | ~38 百万人 | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
