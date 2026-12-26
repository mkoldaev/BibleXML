# 성경 — 한국어 (`ko`)

- **언어 코드**: `ko`
- **XML 파일**: [`kobible.xml`](./kobible.xml) (5.27 MB)
- **국가**: 대한민국, 북한
- **화자 수**: ~82 백만
- **번역본**: 개역한글판 (KRV 1961)
- **구성**: **66 권**, **1189 장**, **31 287 절**

## XML 형식 (`biblexml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<biblexml>
	<descripion>
		<version language="ko">성경 — 개역한글판 (KRV 1961)</version>
	</descripion>
	<chapterviews>
		<chapter name="장"/>
		<psalom name="시편"/>
	</chapterviews>
	<booknames>
		<book name="창세기" idbook="book1" chapters="50"/>
		...
	</booknames>
	<booktext id="book1">
		<chapter id="book1.1">
			<verse id="1.1.1">태초에 하나님이 천지를 창조하시니라 !</verse>
			...
		</chapter>
	</booktext>
</biblexml>
```

```python
import xml.etree.ElementTree as ET

tree = ET.parse("kobible.xml")  # XML 파일 불러오기
v = tree.find(".//verse[@id='1.1.1']")
print(v.text)  # 제1권 1장 1절 출력
```

## 전 세계 언어 분포 지도 (110개 언어)

![전 세계 언어 분포 지도 (110개 언어)](../world_coverage_110.svg)

## 프로젝트 전체 110개 언어 (국가별 정렬)

| # | 국가 | 언어 | 언어 코드 | 화자 수 | 장 / 절 | XML | 번역본 |
|---:|---|---|---|---:|---:|---|---|
| 1 | 국제 | [에스페란토어 (Esperanto)](../eo/README.md) | `eo` | ~2 백만 | 1189 / 31 102 | [`eobible.xml`](../eo/eobible.xml) | Londona Biblio (1926) |
| 2 | 그리스, 키프로스 | [그리스어 (Ελληνικά)](../gr/README.md) | `gr` | ~13.5 백만 | 1189 / 31 102 | [`grbible.xml`](../gr/grbible.xml) | Vamvas |
| 3 | 나이지리아, 니제르, 가나 | [하우사어 (Hausa)](../ha/README.md) | `ha` | ~75 백만 | 1189 / 31 087 | [`habible.xml`](../ha/habible.xml) | Littafi Mai-tsarki (2013) |
| 4 | 나이지리아 | [이그보어 (Igbo)](../ig/README.md) | `ig` | ~30 백만 | 1189 / 31 103 | [`igbible.xml`](../ig/igbible.xml) | Baịbụl Nsọ (2006) |
| 5 | 나이지리아, 베냉, 토고 | [요루바어 (Yorùbá)](../yo/README.md) | `yo` | ~45 백만 | 1189 / 31 101 | [`yobible.xml`](../yo/yobible.xml) | Bíbélì Mímọ́ (2010) |
| 6 | 남아프리카, 나미비아 | [아프리칸스어 (Afrikaans)](../af/README.md) | `af` | ~17 백만 | 1189 / 31 203 | [`afbible.xml`](../af/afbible.xml) | Afrikaans 1933/1953 |
| 7 | 남아프리카 | [코사어 (isiXhosa)](../xh/README.md) | `xh` | ~20 백만 | 1189 / 30 698 | [`xhbible.xml`](../xh/xhbible.xml) | IBhayibhile (1996) |
| 8 | 남아프리카 | [줄루어 (isiZulu)](../zu/README.md) | `zu` | ~28 백만 | 1189 / 31 103 | [`zubible.xml`](../zu/zubible.xml) | IBhayibheli Elingcwele (2020) |
| 9 | 네덜란드, 벨기에, 수리남 | [네덜란드어 (Nederlands)](../du/README.md) | `du` | ~25 백만 | 1189 / 31 352 | [`dubible.xml`](../du/dubible.xml) | Statenvertaling |
| 10 | 네팔, 인도, 부탄 | [네팔어 (नेपाली)](../ne/README.md) | `ne` | ~25 백만 | 1189 / 30 548 | [`nebible.xml`](../ne/nebible.xml) | Nepali Bible (NBS) |
| 11 | 노르웨이 | [노르웨이어 (Norsk)](../no/README.md) | `no` | ~5.5 백만 | 1189 / 31 836 | [`nobible.xml`](../no/nobible.xml) | Det Norsk Bibelselskap (1930) |
| 12 | 뉴질랜드 | [마오리어 (Te Reo Māori)](../mi/README.md) | `mi` | ~0.2 백만 | 1189 / 31 102 | [`mibible.xml`](../mi/mibible.xml) | Te Paipera Tapu |
| 13 | 대한민국, 북한 | **▶ 한국어** | `ko` | ~82 백만 | 1189 / 31 287 | [`kobible.xml`](./kobible.xml) | 개역한글판 (KRV 1961) |
| 14 | 덴마크, 그린란드 | [덴마크어 (Dansk)](../da/README.md) | `da` | ~6 백만 | 1189 / 31 375 | [`dabible.xml`](../da/dabible.xml) | Dansk Bibel (1931/1933) |
| 15 | 독일, 오스트리아, 스위스 | [독일어 (Deutsch)](../de/README.md) | `de` | ~130 백만 | 1189 / 31 077 | [`debible.xml`](../de/debible.xml) | Lutherbibel |
| 16 | 라오스 | [라오어 (ພາສາລາວ)](../lo/README.md) | `lo` | ~7 백만 | 1189 / 30 468 | [`lobible.xml`](../lo/lobible.xml) | Lao Revised Version (2012) |
| 17 | 라트비아 | [라트비아어 (Latviešu)](../lv/README.md) | `lv` | ~1.8 백만 | 1188 / 31 146 | [`lvbible.xml`](../lv/lvbible.xml) | Latviešu Bībele (1965) |
| 18 | 러시아 | [바슈키르어 (Башҡортса)](../ba/README.md) | `ba` | ~1.2 백만 | 1189 / 30 909 | [`babible.xml`](../ba/babible.xml) | Изге Яҙма (2023) |
| 19 | 러시아 | [체첸어 (Нохчийн)](../ce/README.md) | `ce` | ~1.5 백만 | 1189 / 31 160 | [`cebible.xml`](../ce/cebible.xml) | Делан Йозанаш |
| 20 | 러시아, 벨라루스, 카자흐스탄 | [러시아어 (Русский)](../ru/README.md) | `ru` | ~255 백만 | 1191 / 31 274 | [`rubible.xml`](../ru/rubible.xml) | Синодальный перевод |
| 21 | 러시아, 벨라루스, 우크라이나, 세르비아 | [교회 슬라브어 (Словѣ́ньскъ)](../cu/README.md) | `cu` | 전례용 | 1192 / 31 307 | [`cubible.xml`](../cu/cubible.xml) | Елизаветинская Библия (1757) |
| 22 | 러시아 | [타타르어 (Татарча)](../tt/README.md) | `tt` | ~5 백만 | 1189 / 31 078 | [`ttbible.xml`](../tt/ttbible.xml) | Изге Язма (2015) |
| 23 | 러시아 | [추바시어 (Чӑвашла)](../cv/README.md) | `cv` | ~1 백만 | 1189 / 31 054 | [`cvbible.xml`](../cv/cvbible.xml) | Сӑваплӑ Ҫыру |
| 24 | 루마니아, 몰도바 | [루마니아어 (Română)](../ro/README.md) | `ro` | ~24 백만 | 1189 / 31 375 | [`robible.xml`](../ro/robible.xml) | Dumitru Cornilescu |
| 25 | 르완다, 우간다, 콩고-킨샤사 | [르완다어 (Ikinyarwanda)](../rw/README.md) | `rw` | ~15 백만 | 1189 / 31 145 | [`rwbible.xml`](../rw/rwbible.xml) | Bibiliya Yera (2001) |
| 26 | 리투아니아 | [리투아니아어 (Lietuvių)](../lt/README.md) | `lt` | ~3 백만 | 1189 / 31 374 | [`ltbible.xml`](../lt/ltbible.xml) | Lietuviška Biblija |
| 27 | 마다가스카르 | [말라가시어 (Malagasy)](../mg/README.md) | `mg` | ~25 백만 | 1188 / 30 951 | [`mgbible.xml`](../mg/mgbible.xml) | Ny Baiboly (1865) |
| 28 | 말레이시아, 브루나이, 싱가포르 | [말레이어 (Bahasa Melayu)](../ms/README.md) | `ms` | ~30 백만 | 1189 / 31 074 | [`msbible.xml`](../ms/msbible.xml) | Alkitab Berita Baik (1996) |
| 29 | 몰타 | [몰타어 (Malti)](../mt/README.md) | `mt` | ~0.5 백만 | 1191 / 31 416 | [`mtbible.xml`](../mt/mtbible.xml) | Il-Bibbja (GBM) |
| 30 | 몽골, 중국 | [몽골어 (Монгол)](../mn/README.md) | `mn` | ~6 백만 | 1189 / 31 104 | [`mnbible.xml`](../mn/mnbible.xml) | Ариун Библи (2013) |
| 31 | 미국, 영국, 캐나다, 오스트레일리아 | [영어 (English)](../en/README.md) | `en` | ~1 500 백만 | 1189 / 31 094 | [`enbible.xml`](../en/enbible.xml) | King James Version (KJV) |
| 32 | 미얀마 | [버마어 (မြန်မာဘာသာ)](../my/README.md) | `my` | ~43 백만 | 1189 / 29 046 | [`mybible.xml`](../my/mybible.xml) | Judson Bible (1928) |
| 33 | 바티칸 시국 | [라틴어 (Latina)](../la/README.md) | `la` | 전례용 | 1191 / 31 320 | [`labible.xml`](../la/labible.xml) | Vulgata |
| 34 | 방글라데시, 인도 | [벵골어 (বাংলা)](../bn/README.md) | `bn` | ~270 백만 | 1189 / 30 491 | [`bnbible.xml`](../bn/bnbible.xml) | Bengali ERV |
| 35 | 베트남 | [베트남어 (Tiếng Việt)](../vi/README.md) | `vi` | ~86 백만 | 1189 / 31 375 | [`vibible.xml`](../vi/vibible.xml) | Bản Truyền Thống (1934) |
| 36 | 벨라루스 | [벨라루스어 (Беларуская)](../be/README.md) | `be` | ~6 백만 | 1190 / 31 151 | [`bebible.xml`](../be/bebible.xml) | Пераклад Васіля Сёмухі |
| 37 | 보스니아 헤르체고비나 | [보스니아어 (Bosanski)](../bs/README.md) | `bs` | ~2.5 백만 | 1189 / 31 103 | [`bsbible.xml`](../bs/bsbible.xml) | Biblija (Bosanski) |
| 38 | 북마케도니아 | [마케도니아어 (Македонски)](../mk/README.md) | `mk` | ~2 백만 | 1189 / 31 373 | [`mkbible.xml`](../mk/mkbible.xml) | Македонска Библија |
| 39 | 불가리아 | [불가리아어 (Български)](../bg/README.md) | `bg` | ~8 백만 | 1189 / 31 101 | [`bgbible.xml`](../bg/bgbible.xml) | Българска Библия (1940) |
| 40 | 브라질, 포르투갈, 앙골라, 모잠비크 | [포르투갈어 (Português)](../pt/README.md) | `pt` | ~265 백만 | 1189 / 31 100 | [`ptbible.xml`](../pt/ptbible.xml) | João Ferreira de Almeida |
| 41 | 세르비아, 몬테네그로, 보스니아 헤르체고비나 | [세르비아어 (Српски)](../sr/README.md) | `sr` | ~9 백만 | 1189 / 31 375 | [`srbible.xml`](../sr/srbible.xml) | Даничић–Караџић |
| 42 | 소말리아, 에티오피아, 지부티 | [소말리아어 (Soomaali)](../so/README.md) | `so` | ~22 백만 | 1189 / 31 103 | [`sobible.xml`](../so/sobible.xml) | Kitaabka Quduuska ah (2018) |
| 43 | 스리랑카 | [싱할라어 (සිංහල)](../si/README.md) | `si` | ~17 백만 | 1189 / 31 102 | [`sibible.xml`](../si/sibible.xml) | Sinhala NRSV |
| 44 | 스웨덴, 핀란드 | [스웨덴어 (Svenska)](../sv/README.md) | `sv` | ~10.5 백만 | 1189 / 31 424 | [`svbible.xml`](../sv/svbible.xml) | Svenska 1917 |
| 45 | 스페인, 안도라 | [카탈로니아어 (Català)](../ca/README.md) | `ca` | ~10 백만 | 1189 / 31 012 | [`cabible.xml`](../ca/cabible.xml) | Bíblia Catalana Interconfessional |
| 46 | 스페인, 멕시코, 아르헨티나, 콜롬비아 | [스페인어 (Español)](../es/README.md) | `es` | ~560 백만 | 1189 / 31 056 | [`esbible.xml`](../es/esbible.xml) | Reina-Valera |
| 47 | 스페인, 프랑스 | [바스크어 (Euskara)](../eu/README.md) | `eu` | ~0.8 백만 | 1189 / 30 846 | [`eubible.xml`](../eu/eubible.xml) | Elizen Arteko Biblia (2008) |
| 48 | 스페인 | [갈리시아어 (Galego)](../gl/README.md) | `gl` | ~2.4 백만 | 1188 / 31 280 | [`glbible.xml`](../gl/glbible.xml) | A Biblia Galega (SEPT) |
| 49 | 슬로바키아 | [슬로바키아어 (Slovenčina)](../sk/README.md) | `sk` | ~5.4 백만 | 1197 / 31 711 | [`skbible.xml`](../sk/skbible.xml) | Katolícky preklad SSV |
| 50 | 슬로베니아 | [슬로베니아어 (Slovenščina)](../sl/README.md) | `sl` | ~2.5 백만 | 1189 / 31 102 | [`slbible.xml`](../sl/slbible.xml) | Slovenski standardni prevod |
| 51 | 시리아, 이라크, 레바논 | [시리아어 (ܣܘܪܝܝܐ)](../syr/README.md) | `syr` | 전례용 | 1199 / 33 546 | [`syrbible.xml`](../syr/syrbible.xml) | Peshitta |
| 52 | 아르메니아 | [아르메니아어 (Հայերեն)](../hy/README.md) | `hy` | ~6 백만 | 1195 / 31 544 | [`hybible.xml`](../hy/hybible.xml) | Etchmiadzin (1994) |
| 53 | 아이슬란드 | [아이슬란드어 (Íslenska)](../is/README.md) | `is` | ~0.38 백만 | 1189 / 31 383 | [`isbible.xml`](../is/isbible.xml) | Íslenska Biblían (1981) |
| 54 | 아이티 | [아이티어 (Kreyòl)](../ht/README.md) | `ht` | ~12 백만 | 1189 / 31 103 | [`htbible.xml`](../ht/htbible.xml) | Bib La (BSA) |
| 55 | 아일랜드 | [아일랜드어 (Gaeilge)](../ga/README.md) | `ga` | ~1.8 백만 | 1189 / 31 102 | [`gabible.xml`](../ga/gabible.xml) | An Bíobla Naofa (1817) |
| 56 | 아제르바이잔 | [아제르바이잔어 (Azərbaycan)](../az/README.md) | `az` | ~35 백만 | 1189 / 31 057 | [`azbible.xml`](../az/azbible.xml) | Müqəddəs Kitab |
| 57 | 아프가니스탄, 파키스탄 | [파슈토어 (پښتو)](../ps/README.md) | `ps` | ~55 백만 | 1189 / 30 280 | [`psbible.xml`](../ps/psbible.xml) | Pashto Bible (2019) |
| 58 | 알바니아, 코소보 | [알바니아어 (Shqip)](../sq/README.md) | `sq` | ~7.5 백만 | 1189 / 31 375 | [`sqbible.xml`](../sq/sqbible.xml) | Bibla Shqip |
| 59 | 에리트리아, 에티오피아 | [티그리냐어 (ትግርኛ)](../ti/README.md) | `ti` | ~9 백만 | 1189 / 30 740 | [`tibible.xml`](../ti/tibible.xml) | መጽሓፍ ቅዱስ (Tigrinya) |
| 60 | 에스토니아 | [에스토니아어 (Eesti)](../et/README.md) | `et` | ~1.1 백만 | 1189 / 31 458 | [`etbible.xml`](../et/etbible.xml) | Eesti Piibel (1997) |
| 61 | 에티오피아, 케냐 | [오로모어 (Afaan Oromoo)](../om/README.md) | `om` | ~40 백만 | 1189 / 31 068 | [`ombible.xml`](../om/ombible.xml) | Macaafa Qulqulluu |
| 62 | 에티오피아 | [암하라어 (አማርኛ)](../am/README.md) | `am` | ~57 백만 | 1189 / 30 356 | [`ambible.xml`](../am/ambible.xml) | Haile Selassie 1962 |
| 63 | 영국 | [웨일스어 (Cymraeg)](../cy/README.md) | `cy` | ~0.9 백만 | 1189 / 30 764 | [`cybible.xml`](../cy/cybible.xml) | Beibl Cymraeg (2015) |
| 64 | 영국 | [스코틀랜드 게일어 (Gàidhlig)](../gd/README.md) | `gd` | ~0.1 백만 | 1189 / 31 104 | [`gdbible.xml`](../gd/gdbible.xml) | Am Bìoball Gàidhlig |
| 65 | 우즈베키스탄, 아프가니스탄 | [우즈베크어 (Oʻzbekcha)](../uz/README.md) | `uz` | ~45 백만 | 1189 / 31 161 | [`uzbible.xml`](../uz/uzbible.xml) | Muqaddas Kitob (UZB) |
| 66 | 우크라이나 | [우크라이나어 (Українська)](../uk/README.md) | `uk` | ~35 백만 | 1190 / 31 171 | [`ukbible.xml`](../uk/ukbible.xml) | Переклад Івана Огієнка |
| 67 | 이란, 아프가니스탄 | [페르시아어 (فارسی)](../fa/README.md) | `fa` | ~110 백만 | 1189 / 31 052 | [`fabible.xml`](../fa/fabible.xml) | Tarjumeh-ye Qadim |
| 68 | 이스라엘 | [히브리어 (עברית)](../heb/README.md) | `heb` | ~9.5 백만 | 1189 / 31 102 | [`hebbible.xml`](../heb/hebbible.xml) | Masoretic OT + NT |
| 69 | 이집트, 사우디아라비아, 이라크, 모로코 | [아랍어 (العربية)](../ara/README.md) | `ara` | ~380 백만 | 1189 / 31 102 | [`arabible.xml`](../ara/arabible.xml) | Smith & Van Dyke |
| 70 | 이탈리아, 스위스 | [이탈리아어 (Italiano)](../it/README.md) | `it` | ~68 백만 | 1189 / 31 102 | [`itbible.xml`](../it/itbible.xml) | Riveduta / Diodati |
| 71 | 인도네시아 | [인도네시아어 (Bahasa Indonesia)](../id/README.md) | `id` | ~200 백만 | 1189 / 31 172 | [`idbible.xml`](../id/idbible.xml) | Alkitab Indonesia (TL) |
| 72 | 인도네시아 | [자바어 (Basa Jawa)](../jv/README.md) | `jv` | ~80 백만 | 1189 / 31 172 | [`jvbible.xml`](../jv/jvbible.xml) | Kitab Suci (LAI) |
| 73 | 인도네시아 | [순다어 (Basa Sunda)](../su/README.md) | `su` | ~42 백만 | 1189 / 30 247 | [`subible.xml`](../su/subible.xml) | Kitab Suci (LAI) |
| 74 | 일본 | [일본어 (日本語)](../jap/README.md) | `jap` | ~125 백만 | 1189 / 31 387 | [`japbible.xml`](../jap/japbible.xml) | 口語訳聖書 (Kougo-yaku) |
| 75 | 조지아 | [조지아어 (ქართული)](../ka/README.md) | `ka` | ~4 백만 | 1191 / 31 319 | [`kabible.xml`](../ka/kabible.xml) | Georgian Patriarchate |
| 76 | 중국, 카자흐스탄 | [위구르어 (ئۇيغۇرچە)](../ug/README.md) | `ug` | ~13 백만 | 1189 / 30 779 | [`ugbible.xml`](../ug/ugbible.xml) | Муқәддәс Китап |
| 77 | 중국, 대만, 싱가포르 | [중국어 (中文)](../zh/README.md) | `zh` | ~1 140 백만 | 1189 / 31 032 | [`zhbible.xml`](../zh/zhbible.xml) | 和合本 (CUV) |
| 78 | 짐바브웨, 모잠비크 | [쇼나어 (chiShona)](../sn/README.md) | `sn` | ~14 백만 | 1189 / 31 104 | [`snbible.xml`](../sn/snbible.xml) | Bhaibheri Dzvene (1949) |
| 79 | 체코 | [체코어 (Čeština)](../cs/README.md) | `cs` | ~10.7 백만 | 1189 / 31 353 | [`csbible.xml`](../cs/csbible.xml) | Bible kralická (BKR) |
| 80 | 카자흐스탄 | [카자흐어 (Қазақша)](../kk/README.md) | `kk` | ~16 백만 | 1189 / 31 062 | [`kkbible.xml`](../kk/kkbible.xml) | Киелі Кітап |
| 81 | 캄보디아 | [크메르어 (ភាសាខ្មែរ)](../km/README.md) | `km` | ~18 백만 | 1189 / 31 102 | [`kmbible.xml`](../km/kmbible.xml) | Khmer Standard Version (2005) |
| 82 | 콩고-킨샤사, 콩고-브라자빌 | [링갈라어 (Lingála)](../ln/README.md) | `ln` | ~40 백만 | 1188 / 31 148 | [`lnbible.xml`](../ln/lnbible.xml) | Biblia Lingala (2020) |
| 83 | 크로아티아, 보스니아 헤르체고비나 | [크로아티아어 (Hrvatski)](../hr/README.md) | `hr` | ~5.5 백만 | 1191 / 31 607 | [`hrbible.xml`](../hr/hrbible.xml) | Biblija (Hrvatski) |
| 84 | 키르기스스탄 | [키르기스어 (Кыргызча)](../ky/README.md) | `ky` | ~5 백만 | 1189 / 31 129 | [`kybible.xml`](../ky/kybible.xml) | Ыйык Китеп (2004) |
| 85 | 타지키스탄 | [타지크어 (Тоҷикӣ)](../tg/README.md) | `tg` | ~10 백만 | 1189 / 31 164 | [`tgbible.xml`](../tg/tgbible.xml) | Китоби Муқаддас (1992) |
| 86 | 탄자니아, 케냐, 우간다, 콩고-킨샤사 | [스와힐리어 (Kiswahili)](../sw/README.md) | `sw` | ~100 백만 | 1189 / 31 052 | [`swbible.xml`](../sw/swbible.xml) | Swahili Union Version (SUV) |
| 87 | 태국 | [태국어 (ไทย)](../th/README.md) | `th` | ~61 백만 | 1189 / 31 375 | [`thbible.xml`](../th/thbible.xml) | Thai KJV |
| 88 | 터키, 이라크, 이란, 시리아 | [쿠르드어 (Kurdî)](../ku/README.md) | `ku` | ~30 백만 | 1189 / 31 103 | [`kubible.xml`](../ku/kubible.xml) | Kitêba Pîroz |
| 89 | 터키, 키프로스 | [터키어 (Türkçe)](../tr/README.md) | `tr` | ~88 백만 | 1189 / 29 688 | [`trbible.xml`](../tr/trbible.xml) | Kutsal Kitap (Yeni Çeviri) |
| 90 | 투르크메니스탄 | [투르크멘어 (Türkmençe)](../tk/README.md) | `tk` | ~7 백만 | 1189 / 30 540 | [`tkbible.xml`](../tk/tkbible.xml) | Mukaddes Kitap (2016) |
| 91 | 파라과이, 아르헨티나 | [과라니어 (Avañe'ẽ)](../gn/README.md) | `gn` | ~6.5 백만 | 1189 / 31 101 | [`gnbible.xml`](../gn/gnbible.xml) | Ñandejára Ñe'ẽ |
| 92 | 파키스탄, 인도 | [우르두어 (اردو)](../ur/README.md) | `ur` | ~230 백만 | 1189 / 30 679 | [`urbible.xml`](../ur/urbible.xml) | Urdu Revised Version (OV) |
| 93 | 파키스탄, 인도 | [신디어 (سنڌي)](../sd/README.md) | `sd` | ~35 백만 | 1189 / 31 103 | [`sdbible.xml`](../sd/sdbible.xml) | Sindhi Bible |
| 94 | 파키스탄, 인도 | [펀잡어 (ਪੰਜਾਬੀ)](../pa/README.md) | `pa` | ~120 백만 | 1189 / 31 104 | [`pabible.xml`](../pa/pabible.xml) | Punjabi IRV |
| 95 | 페루, 볼리비아, 에콰도르 | [케추아어 (Runasimi)](../qu/README.md) | `qu` | ~8 백만 | 1189 / 30 871 | [`qubible.xml`](../qu/qubible.xml) | Diospa Simin Qellqa (2010) |
| 96 | 폴란드 | [폴란드어 (Polski)](../pl/README.md) | `pl` | ~40 백만 | 1189 / 62 419 | [`plbible.xml`](../pl/plbible.xml) | Biblia Gdańska (1881) |
| 97 | 프랑스, 벨기에, 스위스, 캐나다 | [프랑스어 (Français)](../fr/README.md) | `fr` | ~310 백만 | 1189 / 31 102 | [`frbible.xml`](../fr/frbible.xml) | Louis Segond (1910) |
| 98 | 핀란드 | [핀란드어 (Suomi)](../fi/README.md) | `fi` | ~5.5 백만 | 1189 / 31 360 | [`fibible.xml`](../fi/fibible.xml) | Pyhä Raamattu (1933/1938) |
| 99 | 필리핀 | [세부아노어 (Cebuano)](../ceb/README.md) | `ceb` | ~25 백만 | 1189 / 31 102 | [`cebbible.xml`](../ceb/cebbible.xml) | Ang Biblia (PBS) |
| 100 | 필리핀 | [필리핀어 (Tagalog)](../tl/README.md) | `tl` | ~83 백만 | 1189 / 31 102 | [`tlbible.xml`](../tl/tlbible.xml) | Ang Dating Biblia (1905) |
| 101 | 헝가리 | [헝가리어 (Magyar)](../hu/README.md) | `hu` | ~13 백만 | 1189 / 31 340 | [`hubible.xml`](../hu/hubible.xml) | Károli Gáspár |
| 102 | 인도 | [마라티어 (मराठी)](../mr/README.md) | `mr` | ~95 백만 | 1189 / 30 441 | [`mrbible.xml`](../mr/mrbible.xml) | Marathi OV (BSI) |
| 103 | 인도 | [힌디어 (हिन्दी)](../hin/README.md) | `hin` | ~610 백만 | 1189 / 31 066 | [`hinbible.xml`](../hin/hinbible.xml) | Hindi OV (BSI) |
| 104 | 인도 | [아삼어 (অসমীয়া)](../as/README.md) | `as` | ~15 백만 | 1189 / 31 093 | [`asbible.xml`](../as/asbible.xml) | Assamese OV (BSI) |
| 105 | 인도 | [구자라트어 (ગુજરાતી)](../gu/README.md) | `gu` | ~60 백만 | 1189 / 30 928 | [`gubible.xml`](../gu/gubible.xml) | Gujarati OV (BSI) |
| 106 | 인도 | [오리야어 (ଓଡ଼ିଆ)](../or/README.md) | `or` | ~35 백만 | 1189 / 31 102 | [`orbible.xml`](../or/orbible.xml) | Odia OV (BSI) |
| 107 | 인도, 스리랑카, 싱가포르 | [타밀어 (தமிழ்)](../tam/README.md) | `tam` | ~85 백만 | 1189 / 31 303 | [`tambible.xml`](../tam/tambible.xml) | Tamil OV (BSI) |
| 108 | 인도 | [텔루구어 (తెలుగు)](../te/README.md) | `te` | ~95 백만 | 1189 / 31 100 | [`tebible.xml`](../te/tebible.xml) | Telugu OV (BSI) |
| 109 | 인도 | [칸나다어 (ಕನ್ನಡ)](../kn/README.md) | `kn` | ~55 백만 | 1189 / 31 103 | [`knbible.xml`](../kn/knbible.xml) | Kannada BSI |
| 110 | 인도 | [말라얄람어 (മലയാളം)](../ml/README.md) | `ml` | ~38 백만 | 1189 / 31 098 | [`mlbible.xml`](../ml/mlbible.xml) | Satyavedapustakam (1910) |
