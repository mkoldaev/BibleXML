# 圣经 — 中文 (`zh`)

- **语言代码**: `zh`
- **XML 文件**: [`zhbible.xml`](./zhbible.xml) (4.01 MB)
- **国家/地区**: 中国, 台湾, 新加坡
- **使用人数**: ~1 140 百万
- **译本**: 和合本 (CUV)
- **内容**: **66 卷**, **1189 章**, **31 032 节**

## XML 格式（`biblexml`）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="zh">圣经 — 和合本 (CUV)</version>
	</descripion>
	<chapterviews>
		<chapter name="章"/>
		<psalom name="诗篇"/>
	</chapterviews>
	<booknames>
		<book name="创世记" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">起初神创造天地。</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("zhbible.xml")  # 加载 XML 文件
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # 输出第1卷第1章第1节
```

## 世界语言覆盖地图（110种语言）

![世界语言覆盖地图（110种语言）](../world_coverage_110.svg)

## 项目全部110种语言（按国家/地区分组）

| # | 国家/地区 | 语言 | 语言代码 | 使用人数 | 章 / 节 | XML | 译本 |
|---:|---|---|---|---:|---:|---|---|
| 1 | 中国, 哈萨克斯坦 | [维吾尔语 (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 百万 | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 2 | 中国, 台湾, 新加坡 | **▶ 中文** | `zh` | ~1 140 百万 | 1189 / 31 032 | [`zhbible.xml`](./zhbible.xml) | 和合本 (CUV) |
| 3 | 丹麦, 格陵兰 | [丹麦语 (Dansk)](../da/README.md) | `da` | ~6 百万 | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 4 | 乌克兰 | [乌克兰语 (Українська)](../uk/README.md) | `uk` | ~35 百万 | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 5 | 乌兹别克斯坦, 阿富汗 | [乌兹别克语 (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 百万 | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 6 | 亚美尼亚 | [亚美尼亚语 (Հայերեն)](../hy/README.md) | `hy` | ~6 百万 | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 7 | 以色列 | [希伯来语 (עברית)](../heb/README.md) | `heb` | ~9.5 百万 | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 8 | 伊朗, 阿富汗 | [波斯语 (فارسی)](../fa/README.md) | `fa` | ~110 百万 | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 9 | 俄罗斯 | [巴什基尔语 (Башҡортса)](../ba/README.md) | `ba` | ~1.2 百万 | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 10 | 俄罗斯 | [车臣语 (Нохчийн)](../ce/README.md) | `ce` | ~1.5 百万 | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 11 | 俄罗斯, 白俄罗斯, 哈萨克斯坦 | [俄语 (Русский)](../ru/README.md) | `ru` | ~255 百万 | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 12 | 俄罗斯, 白俄罗斯, 乌克兰, 塞尔维亚 | [教会斯拉夫语 (Словѣ́ньскъ)](../cu/README.md) | `cu` | 礼仪用语 | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 13 | 俄罗斯 | [鞑靼语 (Татарча)](../tt/README.md) | `tt` | ~5 百万 | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 14 | 俄罗斯 | [楚瓦什语 (Чӑвашла)](../cv/README.md) | `cv` | ~1 百万 | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 15 | 保加利亚 | [保加利亚语 (Български)](../bg/README.md) | `bg` | ~8 百万 | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 16 | 克罗地亚, 波斯尼亚和黑塞哥维那 | [克罗地亚语 (Hrvatski)](../hr/README.md) | `hr` | ~5.5 百万 | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 17 | 冰岛 | [冰岛语 (Íslenska)](../is/README.md) | `is` | ~0.38 百万 | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 18 | 刚果（金）, 刚果（布） | [林加拉语 (Lingála)](../ln/README.md) | `ln` | ~40 百万 | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 19 | 匈牙利 | [匈牙利语 (Magyar)](../hu/README.md) | `hu` | ~13 百万 | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 20 | 北马其顿 | [马其顿语 (Македонски)](../mk/README.md) | `mk` | ~2 百万 | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 21 | 南非, 纳米比亚 | [南非荷兰语 (Afrikaans)](../af/README.md) | `af` | ~17 百万 | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 22 | 南非 | [科萨语 (isiXhosa)](../xh/README.md) | `xh` | ~20 百万 | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 23 | 南非 | [祖鲁语 (isiZulu)](../zu/README.md) | `zu` | ~28 百万 | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 24 | 卢旺达, 乌干达, 刚果（金） | [卢旺达语 (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 百万 | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 25 | 印度尼西亚 | [印度尼西亚语 (Bahasa Indonesia)](../id/README.md) | `id` | ~200 百万 | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 26 | 印度尼西亚 | [爪哇语 (Basa Jawa)](../jv/README.md) | `jv` | ~80 百万 | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 27 | 印度尼西亚 | [巽他语 (Basa Sunda)](../su/README.md) | `su` | ~42 百万 | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 28 | 厄立特里亚, 埃塞俄比亚 | [提格利尼亚语 (ትግርኛ)](../ti/README.md) | `ti` | ~9 百万 | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 29 | 叙利亚, 伊拉克, 黎巴嫩 | [叙利亚语 (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | 礼仪用语 | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 30 | 吉尔吉斯斯坦 | [柯尔克孜语 (Кыргызча)](../ky/README.md) | `ky` | ~5 百万 | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 31 | 哈萨克斯坦 | [哈萨克语 (Қазақша)](../kk/README.md) | `kk` | ~16 百万 | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 32 | 国际 | [世界语 (Esperanto)](../eo/README.md) | `eo` | ~2 百万 | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 33 | 土库曼斯坦 | [土库曼语 (Türkmençe)](../tk/README.md) | `tk` | ~7 百万 | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 34 | 土耳其, 伊拉克, 伊朗, 叙利亚 | [库尔德语 (Kurdî)](../ku/README.md) | `ku` | ~30 百万 | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 35 | 土耳其, 塞浦路斯 | [土耳其语 (Türkçe)](../tr/README.md) | `tr` | ~88 百万 | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 36 | 坦桑尼亚, 肯尼亚, 乌干达, 刚果（金） | [斯瓦希里语 (Kiswahili)](../sw/README.md) | `sw` | ~100 百万 | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 37 | 埃及, 沙特阿拉伯, 伊拉克, 摩洛哥 | [阿拉伯语 (العربية)](../ara/README.md) | `ara` | ~380 百万 | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 38 | 埃塞俄比亚, 肯尼亚 | [奥罗莫语 (Afaan Oromoo)](../om/README.md) | `om` | ~40 百万 | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 39 | 埃塞俄比亚 | [阿姆哈拉语 (አማርኛ)](../am/README.md) | `am` | ~57 百万 | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 40 | 塔吉克斯坦 | [塔吉克语 (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 百万 | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 41 | 塞尔维亚, 黑山, 波斯尼亚和黑塞哥维那 | [塞尔维亚语 (Српски)](../sr/README.md) | `sr` | ~9 百万 | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 42 | 孟加拉国, 印度 | [孟加拉语 (বাংলা)](../bn/README.md) | `bn` | ~270 百万 | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 43 | 尼日利亚, 尼日尔, 加纳 | [豪萨语 (Hausa)](../ha/README.md) | `ha` | ~75 百万 | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 44 | 尼日利亚 | [伊博语 (Igbo)](../ig/README.md) | `ig` | ~30 百万 | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 45 | 尼日利亚, 贝宁, 多哥 | [约鲁巴语 (Yorùbá)](../yo/README.md) | `yo` | ~45 百万 | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 46 | 尼泊尔, 印度, 不丹 | [尼泊尔语 (नेपाली)](../ne/README.md) | `ne` | ~25 百万 | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 47 | 巴基斯坦, 印度 | [乌尔都语 (اردو)](../ur/README.md) | `ur` | ~230 百万 | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 48 | 巴基斯坦, 印度 | [信德语 (سنڌي)](../sd/README.md) | `sd` | ~35 百万 | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 49 | 巴基斯坦, 印度 | [旁遮普语 (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 百万 | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 50 | 巴拉圭, 阿根廷 | [瓜拉尼语 (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 百万 | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 51 | 巴西, 葡萄牙, 安哥拉, 莫桑比克 | [葡萄牙语 (Português)](../pt/README.md) | `pt` | ~265 百万 | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 52 | 希腊, 塞浦路斯 | [希腊语 (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 百万 | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 53 | 德国, 奥地利, 瑞士 | [德语 (Deutsch)](../de/README.md) | `de` | ~130 百万 | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 54 | 意大利, 瑞士 | [意大利语 (Italiano)](../it/README.md) | `it` | ~68 百万 | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 55 | 拉脱维亚 | [拉脱维亚语 (Latviešu)](../lv/README.md) | `lv` | ~1.8 百万 | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 56 | 挪威 | [挪威语 (Norsk)](../no/README.md) | `no` | ~5.5 百万 | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 57 | 捷克 | [捷克语 (Čeština)](../cs/README.md) | `cs` | ~10.7 百万 | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 58 | 斯洛伐克 | [斯洛伐克语 (Slovenčina)](../sk/README.md) | `sk` | ~5.4 百万 | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 59 | 斯洛文尼亚 | [斯洛文尼亚语 (Slovenščina)](../sl/README.md) | `sl` | ~2.5 百万 | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 60 | 斯里兰卡 | [僧伽罗语 (සිංහල)](../si/README.md) | `si` | ~17 百万 | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 61 | 新西兰 | [毛利语 (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 百万 | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 62 | 日本 | [日语 (日本語)](../jap/README.md) | `jap` | ~125 百万 | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 63 | 柬埔寨 | [高棉语 (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 百万 | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 64 | 格鲁吉亚 | [格鲁吉亚语 (ქართული)](../ka/README.md) | `ka` | ~4 百万 | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 65 | 梵蒂冈 | [拉丁语 (Latina)](../la/README.md) | `la` | 礼仪用语 | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 66 | 法国, 比利时, 瑞士, 加拿大 | [法语 (Français)](../fr/README.md) | `fr` | ~310 百万 | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 67 | 波兰 | [波兰语 (Polski)](../pl/README.md) | `pl` | ~40 百万 | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 68 | 波斯尼亚和黑塞哥维那 | [波斯尼亚语 (Bosanski)](../bs/README.md) | `bs` | ~2.5 百万 | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 69 | 泰国 | [泰语 (ไทย)](../th/README.md) | `th` | ~61 百万 | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 70 | 津巴布韦, 莫桑比克 | [绍纳语 (chiShona)](../sn/README.md) | `sn` | ~14 百万 | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 71 | 海地 | [海地克里奥尔语 (Kreyòl)](../ht/README.md) | `ht` | ~12 百万 | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 72 | 爱尔兰 | [爱尔兰语 (Gaeilge)](../ga/README.md) | `ga` | ~1.8 百万 | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 73 | 爱沙尼亚 | [爱沙尼亚语 (Eesti)](../et/README.md) | `et` | ~1.1 百万 | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 74 | 瑞典, 芬兰 | [瑞典语 (Svenska)](../sv/README.md) | `sv` | ~10.5 百万 | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 75 | 白俄罗斯 | [白俄罗斯语 (Беларуская)](../be/README.md) | `be` | ~6 百万 | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 76 | 秘鲁, 玻利维亚, 厄瓜多尔 | [克丘亚语 (Runasimi)](../qu/README.md) | `qu` | ~8 百万 | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 77 | 立陶宛 | [立陶宛语 (Lietuvių)](../lt/README.md) | `lt` | ~3 百万 | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 78 | 索马里, 埃塞俄比亚, 吉布提 | [索马里语 (Soomaali)](../so/README.md) | `so` | ~22 百万 | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 79 | 缅甸 | [缅甸语 (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 百万 | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 80 | 罗马尼亚, 摩尔多瓦 | [罗马尼亚语 (Română)](../ro/README.md) | `ro` | ~24 百万 | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 81 | 美国, 英国, 加拿大, 澳大利亚 | [英语 (English)](../en/README.md) | `en` | ~1 500 百万 | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 82 | 老挝 | [老挝语 (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 百万 | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 83 | 芬兰 | [芬兰语 (Suomi)](../fi/README.md) | `fi` | ~5.5 百万 | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 84 | 英国 | [威尔士语 (Cymraeg)](../cy/README.md) | `cy` | ~0.9 百万 | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 85 | 英国 | [苏格兰盖尔语 (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 百万 | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 86 | 荷兰, 比利时, 苏里南 | [荷兰语 (Nederlands)](../du/README.md) | `du` | ~25 百万 | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 87 | 菲律宾 | [宿务语 (Cebuano)](../ceb/README.md) | `ceb` | ~25 百万 | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 88 | 菲律宾 | [菲律宾语 (Tagalog)](../tl/README.md) | `tl` | ~83 百万 | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 89 | 蒙古, 中国 | [蒙古语 (Монгол)](../mn/README.md) | `mn` | ~6 百万 | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 90 | 西班牙, 安道尔 | [加泰罗尼亚语 (Català)](../ca/README.md) | `ca` | ~10 百万 | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 91 | 西班牙, 墨西哥, 阿根廷, 哥伦比亚 | [西班牙语 (Español)](../es/README.md) | `es` | ~560 百万 | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 92 | 西班牙, 法国 | [巴斯克语 (Euskara)](../eu/README.md) | `eu` | ~0.8 百万 | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 93 | 西班牙 | [加利西亚语 (Galego)](../gl/README.md) | `gl` | ~2.4 百万 | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 94 | 越南 | [越南语 (Tiếng Việt)](../vi/README.md) | `vi` | ~86 百万 | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 95 | 阿塞拜疆 | [阿塞拜疆语 (Azərbaycan)](../az/README.md) | `az` | ~35 百万 | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 96 | 阿富汗, 巴基斯坦 | [普什图语 (پښتو)](../ps/README.md) | `ps` | ~55 百万 | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 97 | 阿尔巴尼亚, 科索沃 | [阿尔巴尼亚语 (Shqip)](../sq/README.md) | `sq` | ~7.5 百万 | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 98 | 韩国, 朝鲜 | [韩语 (한국어)](../ko/README.md) | `ko` | ~82 百万 | 1189 / 31 287 | [`kobible.xml`](../ko/kobible.xml) | 개역한글판 (KRV 1961) |
| 99 | 马来西亚, 文莱, 新加坡 | [马来语 (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 百万 | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 100 | 马耳他 | [马耳他语 (Malti)](../mt/README.md) | `mt` | ~0.5 百万 | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 101 | 马达加斯加 | [马拉加斯语 (Malagasy)](../mg/README.md) | `mg` | ~25 百万 | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 102 | 印度 | [马拉地语 (मराठी)](../mr/README.md) | `mr` | ~95 百万 | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | 印度 | [印地语 (हिन्दी)](../hin/README.md) | `hin` | ~610 百万 | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | 印度 | [阿萨姆语 (অসমীয়া)](../as/README.md) | `as` | ~15 百万 | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | 印度 | [古吉拉特语 (ગુજરાતી)](../gu/README.md) | `gu` | ~60 百万 | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | 印度 | [奥里亚语 (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 百万 | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | 印度, 斯里兰卡, 新加坡 | [泰米尔语 (தமிழ்)](../tam/README.md) | `tam` | ~85 百万 | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | 印度 | [泰卢固语 (తెలుగు)](../te/README.md) | `te` | ~95 百万 | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | 印度 | [卡纳达语 (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 百万 | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | 印度 | [马拉雅拉姆语 (മലയാളം)](../ml/README.md) | `ml` | ~38 百万 | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
