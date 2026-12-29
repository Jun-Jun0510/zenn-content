---
title: "🏭AIデータセンターは発電所を何基食べるのか ── 国別に数えた電気の取り合い"
emoji: "🏭"
type: "tech"
topics: ["ai", "datacenter", "energy", "パワーエレクトロニクス", "python"]
published: true
published_at: "2026-12-29 12:00"
---

動画でも見られます（7分19秒）。

@[youtube](yj58pQVtcOo)

## はじめに：テキサスに「過去最大の5倍の電気をくれ」という申請が来ている

テキサスの大部分に電気を送る電力網（ERCOT）には、2026年の夏の時点で**約474 GW**ぶんの「大口の需要をつなぎたい」という申請が来ていました。約9割がデータセンターです（州知事の書簡、[Utility Dive](https://www.utilitydive.com/news/texas-hits-pause-data-center-interconnections/827046/)）。2025年末には233 GWだったので、半年あまりで倍になっています（[Utility Dive](https://www.utilitydive.com/news/ercots-large-load-queue-jumped-almost-300-last-year/808820/)）。

ERCOTがこれまでに一番たくさん電気を使った瞬間は、2026年7月22日の91.1 GWです（[米国公営電力協会](https://www.publicpower.org/periodical/article/hourly-peak-load-ercot-reached-record-911-gw-july-22)）。つまり、**この電力網が一番たくさん電気を使った瞬間の5倍の電気を、あとから来た人たちが欲しがっている**ことになります。州知事は8月に、データセンターの接続をいったん止めて調べ直すよう求めました。

「AIは電気を食う」とはよく聞きます。でも、それが「世界の電気の数%」なのか「発電所を何十基も建てる話」なのか、ピンと来ている人は少ないと思います。今回は、AIデータセンターの電力の問題を、**国ごとに、発電所の数に直して**数えてみます。

[前回の電力網の記事](https://zenn.dev/ziyun510/articles/ai-training-power-swing)では、AIの学習が電力を「ゆらす」話をしました。今回はゆれではなく、**量と場所と速さ**の話です。

### こんな人におすすめ

- AIのニュースで「電力が足りない」と聞くけれど、何がどれくらい足りないのか知りたい人
- AIの普及を止めかねない壁を数字でつかみ、そこに商売の機会を探したい人
- データセンターや電力の仕事をしていて、各国の数字を一枚にまとめたものが欲しい人
- 「原発を再稼働すれば済むのでは？」と思っている人

読み終わると、次のことが自分で計算できるようになります。

- 「年に〇〇 TWh増える」というニュースを、「1 GWの火力発電所なら何基」に直すこと
- 米国・中国・日本・欧州・アイルランド・マレーシアで、何がどれだけ足りないか
- 世界全体では3%弱なのに、なぜ一部の地域では大問題になるのか

:::message
数字には出典をつけ、筆者が計算・推測した部分は「筆者の試算」「筆者の仮定」「筆者の見立て」と書き分けています。出典は2026年12月時点で筆者が読んだものです。計算コードは記事の最後に全部載せています。
:::

## AIエンジニアがつまずくところ

### 「世界の3%なら大したことない」と思ってしまう

国際エネルギー機関（IEA）の見通しでは、世界のデータセンターの電力は2024年の約415 TWh（世界の電力の約1.5%）から、2030年に約945 TWh（3%弱）になります（[IEA Energy and AI](https://www.iea.org/reports/energy-and-ai/energy-demand-from-ai)）。2026年の更新でも、2025年の実績が485 TWh（前年比+17%）、2030年が約950 TWhで、ほぼ同じ道筋です（[IEA Key Questions on Energy and AI](https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary)）。IEA自身も、2030年までに世界で増える電力需要のうち、データセンターの分は1割に満たないと書いています。

全体で見れば、エアコンや電気自動車のほうが大きいくらいです。それでも問題になるのは、データセンターの電気が**特定の場所に、短い期間に、ひと塊で**来るからです。世界の平均で1.5%でも、アイルランドでは23%です（後で見ます）。

### 「電気代はクラウドの請求書に乗るだけ」と思ってしまう

電力網は、みんなで一つの池を使っているようなものです。大口の客が急に増えると、池を広げる費用（発電所や送電線を用意する費用）が、**元からいる家庭や工場の電気代**にも乗ってきます。米国の東部ではもう起きていて、後で数字を見ます。

:::message
**AIエンジニアがつまずくところ**
GPUの数はお金を出せば数か月で増やせますが、電気はそうはいきません。発電所や送電線は計画から運転まで何年もかかります（筆者の見立て）。「計算資源が足りない」の正体が、実は「電気をつなぐ順番待ち」であることが増えています。
:::

## なぜ電力の問題になるのか：量・場所・速さ・形

データセンターの電気が厄介な理由を、4つに分けます。

1. **量**：1か所で数百MW〜GW級。原発1基ぶんの電気を1つの敷地で使う計画が出てきています。
2. **場所**：電気が余っている場所ではなく、通信や土地の都合のいい場所に集まります。バージニア州北部、ダブリン、マレーシアのジョホール州、千葉県の印西などです（地名は筆者が例として挙げたもの）。
3. **速さ**：建物とサーバは1〜2年で立ち上がるのに、発電所と送電線は5〜10年かかります（筆者の見立て）。
4. **形**：昼も夜も、ほぼ一定の電気を使い続けます。日本の電力の需要想定から逆算すると、データセンターの負荷率（1年の平均÷最大）は**85%**くらいです（実測ではなく想定からの逆算。後の日本の節）。昼だけ発電する太陽光だけでは、まかないきれません。

このうち「形」には、平らなだけでなく**ゆれる**という面もあります。そちらは[前回の記事](https://zenn.dev/ziyun510/articles/ai-training-power-swing)で扱いました。今回は1〜3を数字で見ます。

## ものさし：TWhを「発電所の数」に直す

「TWh（テラワット時）」は電気の**量**の単位で、1 TWhは10億kWhです。単位そのものに「1年間」という意味はありません。この記事に出てくるTWhは、どれも1年間に使う（作る）量です。発電所の大きさは「GW（ギガワット）」という**勢い**で表します。1年ぶんの量なら、1年の時間8760時間で割ると、平均の勢いに直せます。

```
平均の電力 [GW] = 年間の電力量 [TWh] × 1000 ÷ 8760
必要な発電所の数 = 平均の電力 ÷（1基の出力 × 設備利用率）
```

この記事では、**「1 GW（100万kW）の火力発電所が、1年の80%の力で動く」**を1基と数えます（筆者の仮定）。大型の火力や原発1基がだいたいこの大きさです。

- 1 TWh/年 ＝ 平均 0.114 GW
- 1 GW火力1基 ＝ 年 7.0 TWh

つまり、**「年に7 TWh増える」と聞いたら「火力1基ぶん」**と思えば、だいたい合います。

ただし、GWで出てくる数字（最大需要や足りない量）は、そのまま1 GWで割って「出力で数えて〇基」と書きます。こちらは設備利用率を入れていません。また平均の電力で数えると、真夏の山や故障に備える予備（15〜20%くらい、筆者の見立て）は入っていないので、実際に要る発電所はもう少し多くなります。

## 計算1：世界と地域を、火力の基数に直す

IEAの基本シナリオで、2024年から2030年に増えるデータセンターの電力を地域ごとに並べます。IEAは増分と増加率を出しているので、2024年の値は筆者が逆算しました。

![IEAの地域別の見通し](/images/ai-datacenter-power-countries/iea-regions.png)
*2024年の値は「増分÷増加率」で筆者が逆算。増分はIEAの基本シナリオ*

| 地域 | 2024 → 2030 | 増分 | 火力に直すと（筆者の試算） |
|---|---|---|---|
| 世界 | 415 → 945 TWh | +530 TWh | **76基** |
| 米国 | 約185 → 約425 TWh | +240 TWh | 34基 |
| 中国 | 約103 → 約278 TWh | +175 TWh | 25基 |
| 欧州 | 約64 → 約109 TWh | +45 TWh | 6基 |
| 日本 | 約19 → 約34 TWh | +15 TWh | 2基 |

米国と中国で、増える分の78%を占めます（IEAの表現では「ほぼ8割」）。米国の1人あたりのデータセンターの電力は、2024年の540 kWhから、2030年には1,200 kWhを超えるそうです。IEAは「ほかのどの地域より1桁多い」と書いています。

IEAの「欧州」とこの後の欧州委員会の「EU」は範囲が違うので、64 TWhと70 TWhのように数字が少しずれます。国ごとの資料も使って、もう少し幅を持たせたのがこちらです。

![1 GW火力に直した基数](/images/ai-datacenter-power-countries/plants-needed.png)
*1 GWの火力が設備利用率80%で動くと仮定した筆者の試算。出典の期間がそれぞれ違う点に注意*

世界全体で76基。6年で割ると、**毎年13基ずつ**、データセンターのためだけに大型の発電所を増やす計算です（筆者の試算）。

## 国別に見る

### 🇺🇸 米国：お金はある。足りないのは「つなぐ枠」と「タービン」

**どれくらい増えるか**

米ローレンス・バークレー国立研究所（LBNL）の報告では、米国のデータセンターの電力は2014年の58 TWhから2023年に176 TWh（全体の4.4%）まで増え、2028年には325〜580 TWh（6.7〜12%）になる見通しです（[LBNL](https://newscenter.lbl.gov/2025/01/15/berkeley-lab-report-evaluates-increase-in-electricity-demand-from-data-centers/)）。

2023年からの増分は149〜404 TWhで、**火力21〜58基ぶん**です（筆者の試算）。米国の2025年の総発電量は過去最高の4,430 TWhでした（[EIA, Enerdata経由](https://www.enerdata.net/publications/daily-energy-news/us-electricity-generation-hits-new-record-4430-twh-2025-says-eia.html)）。2028年の上の見通しは、その13%にあたります。

**どう作るか**

IEAによると、米国で2030年までに増える分の最大の供給源は天然ガスで年130 TWh超、次が再エネで110 TWhです（[IEA](https://www.iea.org/reports/energy-and-ai/energy-supply-for-ai)）。主役はガス火力です。

ところが、そのガスタービンが品薄です。最大手の一つGE Vernovaの受注残と予約枠は、2026年7〜9月期の終わりで**122 GW**ありました（[Turbomachinery Magazine](https://www.turbomachinerymag.com/view/ge-vernova-q3-2026-gas-power-backlog-122-gw-trench-acquisition)）。米国のデータセンターの増分を全部ガスで作るとすると21〜58 GWで、**1社の受注残と予約枠（会社全体、米国向けに限らないと筆者は読んでいます）の2〜5割**に相当します（筆者の試算）。122 GWのうち58 GWは、まだ確定した注文ではない予約枠です。

原発の再稼働も始まっています。旧スリーマイル島の1号機（Crane、835 MW）は、マイクロソフトとの20年契約で再稼働をめざしています（[ANS, 2026年4月](https://www.ans.org/news/article-7905/constellation-seeks-ferc-help-with-crane-restart/)）。4月の時点では、電力網への接続が2031年までずれこむというPJMの分析も報じられていました（同じ記事）。運営会社は2026年11月に「2027年後半に向けて予定より早く進んでいる」と説明しています（[ANS, 2026年11月](https://www.ans.org/news/2026-11-12/article-8576/constellation-q3-updates-new-peak-uprates-restart-midterm-elections/)）。IEAの米国の増分を原発で作るなら、**Crane 36基ぶん**です（設備利用率90%と仮定した筆者の試算）。再稼働は話題になりますが、量としてはごく一部です。

**残る問題：つなぐ順番待ちと、家庭の電気代**

テキサスでは冒頭のとおり、申請が過去最大の需要の5倍あります。ERCOTの2026年4月の予備的な見通しでは、2032年の最大需要は368 GWで、いまの記録の4.0倍です。そのうち250 GW超が大口の需要です（[Texas Tribune](https://www.texastribune.org/2026/06/17/texas-ercot-data-center-energy-grid/)）。

![電力網の大きさとデータセンターの需要](/images/ai-datacenter-power-countries/grid-vs-requests.png)
*テキサスは大口の需要の接続申請。マレーシアの6.0 GWはデータセンター向けに用意された供給能力で、実際の使用量ではない（使用量は電力消費の9.28%）。21 GWは半島部か全国かが出典に書かれていない。左右で縦軸の目盛りが違う。出典は本文*

この申請がすべて建つとは筆者は思いません。ERCOTの調査に答えた429施設のうち、実際に使う顧客がいると答えたのは約3分の1です（[Texas Tribune](https://www.texastribune.org/2026/12/23/how-many-data-centers-are-coming-to-texas/)）。この調査には初期段階の計画も含まれます。ERCOTが12月に出した最初の審査では、252施設・166.8 GWのうち、234施設・155.6 GW（9割強）が接続の手続きに進む条件を満たしました（[ERCOT](https://www.ercot.com/news/release/12102026-ercot-publishes-data)）。二つの数字は対象が違うので、そのままは比べられません。電力網の側は、「どれが本物か」を見分けるところから始めなければなりません。

米国東部の大きな電力網（PJM）では、「将来の発電所の枠」を買う入札の値段が、2026年12月の2029〜30年度の分で上限の**1 MWあたり1日337.83ドル**に張りつきました。それでも信頼度の要件に**16.3 GW足りず**、費用は162億ドルです。最大需要の見通しは前回より約6 GW増え、PJMはその主な原因をデータセンターとしています（[PJM](https://www.pjm.com/-/media/DotCom/about-pjm/newsroom/2026-releases/20261222-pjm-capacity-auction-underscores-urgent-need-for-new-electricity-supply.pdf)）。16.3 GWは、出力で数えて火力16基ぶんです。

前回（2026年7月の、2028〜29年度分の入札）も上限の325ドルで、予備率20%の目標に6.8 GW足りませんでした（[Utility Dive](https://www.utilitydive.com/news/pjm-capacity-prices-hit-price-cap-reserve-shortfall/825282/)）。足りない量の基準が違うので単純には比べられませんが、穴は小さくなっていません。同じ記事では、10 MWの産業用の客の容量の費用が、2024年の月6,000ドルから2028年に月7万ドルになるという業者の試算も紹介されています。**データセンターが来たことで、もともといた客の電気代が上がる**。これが米国で政治の話になっている理由です。

### 🇨🇳 中国：量は大きいが、作る力も桁違い

中国のデータセンターの電力は2022年に77 TWh、2024年に約100 TWh（IEA推計）です。2030年には400〜600 TWhという見方もあり、推計の幅が大きいです（[Carbon Brief](https://www.carbonbrief.org/explainer-how-china-is-managing-the-rising-energy-demand-from-data-centres/)）。IEAの基本シナリオでは2030年までに+175 TWhで、**火力25基ぶん**です。

ただ、中国は電気を作る力がけた違いです。2025年の中国全体の消費は10,368 TWh（[国家能源局, S&P経由](https://www.spglobal.com/energy/en/news-research/latest-news/energy-transition/011926-chinas-2025-power-consumption-tops-10-trillion-kwh-for-first-time-nea)）で、2025年の1年だけで風力と太陽光が**430 GW**増えました（[人民網](https://en.people.cn/n3/2026/0212/c90000-20425523.html)）。

太陽光が多いので設備利用率を16%と仮定すると、この430 GWは年に約600 TWhを生みます（筆者の試算）。**2030年までの6年分のデータセンターの増分（175 TWh）は、2025年1年分の風力と太陽光の増設の3割弱**にすぎません。

**対策**：「東数西算」（2022年から）で、急がない計算（データの分析や保管）を、風力と太陽光の多い西部のデータセンターに回しています。大型の施設のPUE（施設全体の電力÷サーバなどIT機器の電力。1に近いほど冷房などのむだが少ない）を2025年までに1.25にする目標もあります（Carbon Brief）。

**残る問題**：データセンターが集まる東部では、電気の約7割が石炭です（Carbon Brief）。IEAも、2030年までに中国のデータセンター向けで増える電気は石炭と再エネがそれぞれ90 TWh近くと見ています。足りないのは量ではなく、**きれいな電気を、遠い西部から東部まで運ぶこと**です。

### 🇯🇵 日本：全体はほぼ横ばいなのに、増える分はほぼデータセンター

日本の電力の需給を見ている電力広域的運営推進機関（OCCTO）の2026年1月の想定では、データセンターで増える最大需要は2030年度に**+328万kW**、2035年度に**+661万kW**です。電力量では+243億kWh、+494億kWhです（[OCCTO 全国の需要想定](https://www.occto.or.jp/assets/news/juyousoutei/260121_juyousoutei_r1.pdf)）。この数字は、申込契約電力をもとに、似た既存の設備の実績を参考にして補正と負荷率を決めて出した想定です。

| | 2030年度 | 2035年度 |
|---|---|---|
| データセンターの最大需要の増分 | 3.28 GW | 6.61 GW |
| データセンターの電力量の増分 | 24.3 TWh | 49.4 TWh |
| 負荷率（筆者の逆算） | 85% | 85% |
| 火力に直すと（電力量で、筆者の試算） | 3〜4基 | **7基** |
| 大型原発（1.3 GWと仮定）に直すと（最大需要で） | 2.5基 | 5基 |

面白いのは全国の合計です。日本全体の需要は2025年度の803 TWhから2035年度の846 TWhへ、**年0.5%**しか増えません（同じ資料）。その10年の増分43 TWhに対して、データセンターの増分は49 TWhです。2026年度の分（48億kWh）を引いて、2026→2035年度の増え方だけで数えても45 TWhで、全国の10年分の増分（43 TWh）を上回ります。**省エネや人口減で減る分を、データセンターがまるごと埋めてさらに上に乗せる**形です（筆者の読み）。

IEAの日本の見通し（2030年までに+15 TWh）より、OCCTOの2030年度の数字（+24 TWh）のほうが大きい点も覚えておくとよいです。

**対策**：国の第7次エネルギー基本計画（2025年2月）とあわせて出された需給の見通しは、2040年度の発電電力量を1.1〜1.2兆kWh、再エネ4〜5割、原子力2割、火力3〜4割と見込み、「データセンターなどの需要が大きく増えると、発電を大きく増やす必要が生じうる」と書いています（[経済産業省](https://www.meti.go.jp/press/2024/02/20250218001/20250218001-3.pdf)）。経済産業省と総務省は「ワット・ビット連携」として、電力と通信のインフラを一緒に整える議論をしています（[経済産業省, 2025年6月](https://www.meti.go.jp/press/2025/06/20250612001/20250612001.html)）。電気を作りやすい地域にデータセンターを誘う狙いだと筆者は理解しています。原発では、柏崎刈羽6号機が2026年4月16日に営業運転を始めました（[資源エネルギー庁](https://www.enecho.meti.go.jp/about/special/johoteikyo/kk_nuclear_power_plant01.html)）。

**残る問題**：数字の大きさより、**場所**です。データセンターは首都圏や関西に集まりたがり、再エネが多いのは北海道や九州です。電気を運ぶ送電線を増やすか、建てる場所を変えるか、どちらかになります（筆者の見立て）。

### 🇮🇪 アイルランド：先に未来が来た国

アイルランドでは2025年、データセンターが国の計量された電力の**23%**（7,663 GWh）を使いました。2015年は5%でした。家庭全体は別の集計で28%なので、**データセンターは国中の家庭の電気に迫る量を使っています**。2020年代の終わりまでには3分の1になると見込まれています（[CSO, Irish Times経由](https://www.irishtimes.com/business/2026/07/07/data-centres-account-for-almost-one-quarter-of-irish-electricity-usage-in-2025/)）。

7,663 GWhは平均0.87 GWで、この記事の数え方でちょうど火力1基ぶん（1.1基）です。たった1基ぶんでも、国が小さいのでこの割合になります。

**対策**：アイルランドでは2021年から、新しいデータセンターを電力網につなぐのが事実上止まっていました（同じ記事）。規制当局（CRU）は2025年12月、全国向けの新しい接続のルールを決めました。新しいデータセンターは、自分の最大の需要に見合う**発電所か蓄電池を敷地か近くに用意し、それを電力の市場に出す**こと。さらに年間の電力の**8割以上を、国内で新しく作る再エネ**でまかなうことです。再エネの発電所ができるまで6年の猶予があります（[CRU](https://www.cru.ie/about-us/news/the-cru-publishes-its-decision-on-new-electricity-connection-policy-for-data-centres/)）。ダブリン周辺は電力網に大きな負担がかかっている地域とされ、つなげるかどうかは送電と配電の会社（EirGridとESB Networks）が場所ごとに最終判断します（[Irish Times](https://www.irishtimes.com/business/2025/12/12/new-data-centres-must-generate-and-supply-electricity-to-wider-market-regulator-rules/)）。

つまり**「電気が欲しければ、自分で発電所を連れてこい」**というルールです。米国や日本もいずれ同じ問いに向き合う、と筆者は見ています。

### 🇲🇾 マレーシア：AIの新しい置き場所

マレーシアの政府の議会答弁によると、半島部のデータセンターの電力需要は2030年に**8,391 MW**になる見通しで、半分以上の4,428 MWがシンガポールの隣のジョホール州です（[The Vibes](https://www.thevibes.com/articles/news/128568/data-centres-to-need-8391mw-of-power-by-2030-johor-accounts-for-over-half)）。

マレーシアのエネルギー委員会は2026年9月、最大需要が21 GW強になったこと、データセンターが電力消費の9.28%を占めていること、2035年には半島部の需要の31%になる見通しであることを話しています（[Eco-Business](https://www.eco-business.com/news/data-centres-and-prolonged-heat-are-pushing-malaysias-power-demand-higher/)）。2030年のデータセンターの8.4 GWは増える分ではなく総量の見通しで、いまの最大需要の**4割**にあたります（筆者の試算。最大需要がどの範囲の数字かは記事に書かれていません）。すでに稼働中の45施設には6,041 MWの供給能力が用意されています（2026年8月、The Vibes）。

**対策**：企業が再エネを直接買える制度（CRESS）や、2029年から電力網に入る見込みの2.5 GWの太陽光+蓄電池の計画（LSS6）があります。大口の需要のつなぎ方そのものも見直し中です（同じ記事）。

**残る問題**：ガスを2040年まで「移行の燃料」と位置づけていて、石炭の最後の発電所は2044年に止まる予定です（同じ記事）。データセンターが増えるほど、脱炭素の時期と競争になります。

### 🇪🇺 EU：量はまだ小さく、まずは「測る」

EUのデータセンターの電力は2024年に約70 TWh、2030年に約115 TWhの見通しです（IEA推計、[欧州委員会](https://energy.ec.europa.eu/news/focus-data-centres-energy-hungry-challenge-2025-11-17_en)）。増分は**火力6基ぶん**です。

EUは、大きなデータセンターにエネルギー効率指令で電力や水の使い方を報告させ、欧州のデータベースに集めています（同じページ）。2026年9月には、500 kWを超える施設に格付けをつける制度を欧州委員会が提案し、最初のラベルは2027年に出る見込みです。電力と水の使い方のほか、廃熱の再利用や、電力網の状態に合わせて電気の使い方を変えられるかも見ます（[欧州委員会](https://commission.europa.eu/news-and-media/news/making-data-centres-energy-efficient-thanks-new-eu-rating-system-2026-09-21_en)）。米国が「どう作るか」に追われているのに対し、EUは**「まず測って、効率で締める」**順番です。

## まとめ：国別の一枚

| 国・地域 | データセンターで増える電気 | 火力に直すと（筆者の試算） | 主な対策 | 残る問題 |
|---|---|---|---|---|
| 米国 | +149〜404 TWh（2023→2028） | 21〜58基 | ガス火力、原発の再稼働、接続の審査 | 接続の順番待ち、タービン不足、家庭の電気代 |
| 中国 | +175 TWh（2024→2030） | 25基 | 再エネの大量増設、東数西算 | 東部の石炭、西から東への送電 |
| 日本 | +49 TWh（→2035年度） | 7基 | エネ基、ワット・ビット連携、原発の再稼働 | データセンターが集まる場所と電気がある場所のずれ |
| アイルランド | 全体の23%（2025） | 約1基（平均0.9 GW） | 発電所を連れてくる条件で接続を再開 | 国の3分の1がデータセンターに |
| マレーシア | 総量8.4 GW（2030） | 最大需要の4割 | 再エネの直接購入、つなぎ方の見直し | ガス・石炭からの移行と競争 |
| EU | +45 TWh（2024→2030） | 6基 | 報告の義務、ラベル | まだ量より測定 |

![データセンターが使う電気の割合](/images/ai-datacenter-power-countries/dc-share.png)
*出典は本文。中国と米国2028年は推計の幅。中国の幅は推計ごとに対象の年がばらばら（2.7%は2020年の数字）*

数字を並べると、問題の形は国によって違います。

- **米国**：量も大きいが、それより**つなぐ速さ**と**誰が払うか**
- **中国**：量は作れる。**どこで作ってどう運ぶか**
- **日本**：全体は小さい。**場所のずれ**
- **アイルランド・マレーシア**：国の大きさに比べて**割合が大きすぎる**

## 太陽光だけでやるとどうなるか

「全部太陽光にすれば」という声もあるので、数えておきます。太陽光の設備利用率を日本並みの15%とすると（筆者の仮定。米国の大規模な太陽光はもっと高く、そのぶん必要な量は減ります）、

- 世界の増分（530 TWh）：太陽光**約400 GW**
- 米国の増分（240 TWh）：約180 GW
- 日本の2035年度の増分（49 TWh）：約38 GW

中国は1年で風力と太陽光を430 GW増やしているので、世界の増分に見合う量は「作れない数字」ではありません。ただし、データセンターは夜も同じだけ電気を使います。昼の電気をためる蓄電池か、夜に動く電源が別に要ります（筆者の見立て）。

そこで出てくるのが、「宇宙なら夜がない」という発想です。宇宙で発電してデータセンターを動かす話には、[宇宙データセンターの熱の記事](https://zenn.dev/ziyun510/articles/83e16eec933053)で見た「冷やせない」問題がついてきます。発電のほうの勝ち目は、また別の回で物理から数えたいと思います。

## AIエンジニアにとっての意味

最後に、筆者の見立てをいくつか書いておきます。

- **「どこで計算するか」が設計の一部になる**：急がない学習やバッチ処理は、電気の余っている場所や時間に動かす。中国の東数西算は、国レベルでそれをやっています。
- **効率の1%が、発電所の数で効いてくる**：2030年の世界のデータセンターの電力（945 TWh）の1%は9.5 TWh、火力の1.3基ぶんです。モデルや推論の効率化は、電力網から見ると「発電所を建てない」のと同じです。
- **商売の機会は「つなぐ」まわりにある**：接続の申請を見分ける、需要を一時的に下げられるデータセンターにする、敷地で発電と蓄電をまとめる。アイルランドのルールは、その需要を国が作った例です。

## 計算コード

この記事の数字と図は、すべて次のPythonで出しています。数字を書き換えれば、別の国や新しい見通しでも試せます。

```python:ai_dc_power.py
"""AIデータセンターの電力問題を「発電所の数」に直す計算

出典の数字（2026年12月時点で筆者が読んだもの）:
  IEA "Energy and AI"（2025）、米ローレンス・バークレー国立研究所（LBNL, 2024）、
  IEA "Key Questions on Energy and AI"（2026）、EIA、PJM、ERCOT、テキサス州知事の書簡、
  電力広域的運営推進機関（OCCTO, 2026年1月）、
  アイルランド中央統計局（CSO）、マレーシア政府の議会答弁・エネルギー委員会、
  Carbon Brief、中国国家能源局、欧州委員会
仮定（筆者）:
  火力1基 = 1 GW（100万kW）、設備利用率 80%
  太陽光の設備利用率 15%（日本並み。米国の大規模太陽光はもっと高い）、
  風力+太陽光をまとめた設備利用率 16%（中国の概算用。太陽光が多いので低め）
"""

H_YEAR = 8760          # 1年の時間 [h]
UNIT_GW = 1.0          # 筆者の仮定: 大型火力1基の出力 [GW]
CF_THERMAL = 0.80      # 筆者の仮定: 火力の設備利用率
CF_SOLAR = 0.15        # 筆者の仮定: 太陽光の設備利用率（日本並み）
CF_WIND_SOLAR = 0.16   # 筆者の仮定: 中国の風力+太陽光をまとめた設備利用率


def avg_gw(twh):
    """年間の電力量 [TWh] → 1年中ずっと流れる平均の電力 [GW]"""
    return twh * 1000 / H_YEAR


def plants(twh, unit=UNIT_GW, cf=CF_THERMAL):
    """その電力量を作るのに要る火力の基数"""
    return avg_gw(twh) / (unit * cf)


# ---------------------------------------------------------------
# 1. IEA: 2024 → 2030 のデータセンター電力（基本シナリオ）
# ---------------------------------------------------------------
WORLD_2024, WORLD_2030 = 415, 945            # TWh（IEA）
REGIONS = {                                    # 増分 TWh, 増加率（IEA）
    "米国": (240, 1.30),
    "中国": (175, 1.70),
    "欧州": (45, 0.70),
    "日本": (15, 0.80),
}

print("== 1. IEA 2024→2030 の増え方 ==")
d_world = WORLD_2030 - WORLD_2024
print(f"世界: {WORLD_2024} → {WORLD_2030} TWh（+{d_world} TWh）"
      f" = 平均 {avg_gw(d_world):.1f} GW = 1 GW火力 {plants(d_world):.0f}基分")
base = {}
for name, (inc, pct) in REGIONS.items():
    b = inc / pct                    # 増分と増加率から2024年の値を逆算（筆者の計算）
    base[name] = b
    print(f"{name}: 2024年 約{b:4.0f} → 2030年 約{b + inc:4.0f} TWh"
          f"（+{inc} TWh = 平均 {avg_gw(inc):4.1f} GW = 火力 {plants(inc):4.1f}基）")
share_usc = (REGIONS["米国"][0] + REGIONS["中国"][0]) / d_world
print(f"米国+中国の取り分: {share_usc * 100:.0f}%（IEAは「ほぼ8割」）")
print("IEAの2026年の更新: 2025年 485 TWh（前年比+17%）→ 2030年 約950 TWh（2025年報告の軌道に近い）")

# ---------------------------------------------------------------
# 2. 米国: LBNL の幅、PJM、ERCOT、ガスタービン、原発再稼働
# ---------------------------------------------------------------
print("\n== 2. 米国 ==")
US_2023 = 176                       # TWh, 4.4%（LBNL）
US_2028 = (325, 580)                # TWh, 6.7〜12%（LBNL）
US_GEN_2025 = 4430                  # TWh（EIA, 2025年の総発電量）
for v in US_2028:
    inc = v - US_2023
    print(f"2028年 {v} TWh: 2023年から +{inc} TWh = 平均 {avg_gw(inc):4.1f} GW"
          f" = 火力 {plants(inc):4.1f}基, 2025年の総発電量の {v / US_GEN_2025 * 100:4.1f}%")

PJM = {  # 年度: (上限で約定した値段 $/MW日, 足りない量 GW, 何に対する不足か)
    "2028/29": (325.00, 6.8, "予備率20%の目標"),
    "2029/30": (337.83, 16.313, "信頼度の要件"),
}
for fy, (cap, short, basis) in PJM.items():
    print(f"PJM {fy}: {cap} $/MW日 = 1 MWあたり年 {cap * 365:,.0f} ドル。"
          f" {basis}に {short} GW 足りない = 出力で数えて1 GW火力 {short / UNIT_GW:.0f}基分")

ERCOT_REQ_2025 = 233                # GW, 大口需要の接続申請（2025年12月, 7割超がデータセンター）
ERCOT_REQ_2026 = 474                # GW, 同じく2026年夏（約9割がデータセンター, 州知事の書簡）
ERCOT_PEAK = 91.1                   # GW, 過去最大の需要（2026年7月22日）
ERCOT_2032 = 367.79                 # GW, 2032年の最大需要の予備的な見通し（2026年4月）
BATCH0_REVIEWED, BATCH0_OK = 166.798, 155.555   # GW, 最初の審査（2026年12月）
for when, req in (("2025年12月", ERCOT_REQ_2025), ("2026年夏", ERCOT_REQ_2026)):
    print(f"ERCOT {when}: 申請 {req} GW ÷ 過去最大 {ERCOT_PEAK} GW = {req / ERCOT_PEAK:.1f}倍")
print(f"2032年の予備的な見通し {ERCOT_2032} GW = 過去最大の {ERCOT_2032 / ERCOT_PEAK:.1f}倍")
print(f"最初の審査: {BATCH0_REVIEWED} GW のうち {BATCH0_OK} GW が条件を満たした"
      f"（{BATCH0_OK / BATCH0_REVIEWED * 100:.0f}%）")

GE_BACKLOG = 122                    # GW, GE Vernovaのガスタービン受注残+予約枠（2026年7〜9月期の終わり, 会社全体, うち58 GWは予約枠）
for v in US_2028:
    need_gw = avg_gw(v - US_2023) / CF_THERMAL
    print(f"米国の増分 {v - US_2023} TWh を全部ガスで作ると {need_gw:4.0f} GW"
          f" = GE Vernova 1社の受注残と予約枠（会社全体）の {need_gw / GE_BACKLOG * 100:3.0f}%")

CRANE_GW = 0.835                    # 旧スリーマイル島1号機（Crane）, 2027年後半に再稼働の予定
need_us = avg_gw(REGIONS["米国"][0]) / 0.9   # 原発の設備利用率90%（筆者の仮定）
print(f"IEAの米国の増分を原発で作ると {need_us:.1f} GW = Crane {need_us / CRANE_GW:.0f}基分")
print(f"米国の1人あたり: 540 kWh(2024) → 1,200 kWh超(2030)（IEA）")

# ---------------------------------------------------------------
# 3. 中国: 量は大きいが、作る力も大きい
# ---------------------------------------------------------------
print("\n== 3. 中国 ==")
CN_TOTAL_2025 = 10368.2             # TWh（国家能源局）
CN_WS_ADD_2025 = 430                # GW, 2025年に増えた風力+太陽光
cn_ws_twh = CN_WS_ADD_2025 * CF_WIND_SOLAR * H_YEAR / 1000
print(f"2025年に増えた風力+太陽光 {CN_WS_ADD_2025} GW ≒ 年 {cn_ws_twh:.0f} TWh（筆者の概算）")
print(f"IEAの中国のデータセンター増分（2030年まで6年分）{REGIONS['中国'][0]} TWh = その {REGIONS['中国'][0] / cn_ws_twh * 100:.0f}%")
print(f"（設備利用率18%なら {CN_WS_ADD_2025 * 0.18 * H_YEAR / 1000:.0f} TWh で4分の1、16%なら3割弱）")
print(f"中国全体の消費 {CN_TOTAL_2025:,} TWh に対し、データセンター増分は {REGIONS['中国'][0] / CN_TOTAL_2025 * 100:.1f}%")

# ---------------------------------------------------------------
# 4. 日本: OCCTO の需要想定
# ---------------------------------------------------------------
print("\n== 4. 日本 ==")
JP_DC_PEAK = {2030: 3.28, 2035: 6.61}     # GW（328万kW, 661万kW）
JP_DC_TWH = {2030: 24.3, 2035: 49.4}      # TWh（243億kWh, 494億kWh）
JP_TOTAL = {2025: 803.37, 2035: 846.13}   # TWh（使用端の合計）
JP_DC_2026 = 4.8                          # TWh（2026年度のデータセンターの個別計上値, 48億kWh）
# OCCTOのデータセンターの数字は、送配電会社への申込契約電力から補正と負荷率を掛けて出した「想定」
for y in (2030, 2035):
    lf = JP_DC_TWH[y] * 1000 / (JP_DC_PEAK[y] * H_YEAR)
    print(f"{y}年: データセンターの最大需要 +{JP_DC_PEAK[y]:.2f} GW, 電力量 +{JP_DC_TWH[y]} TWh"
          f" → 負荷率 {lf * 100:.0f}%, 火力 {plants(JP_DC_TWH[y]):.1f}基（電力量で）,"
          f" 最大需要で数えると {JP_DC_PEAK[y] / UNIT_GW:.1f}基")
jp_inc = JP_TOTAL[2035] - JP_TOTAL[2025]
print(f"全国の需要 2025→2035 は +{jp_inc:.1f} TWh。データセンター分 {JP_DC_TWH[2035]} TWh はその"
      f" {JP_DC_TWH[2035] / jp_inc * 100:.0f}% 相当（ほかの需要が減る分を埋めて余る）")
print(f"2026年度の値（{JP_DC_2026} TWh）を引いて2026→2035年度だけで数えても +{JP_DC_TWH[2035] - JP_DC_2026:.1f} TWh で、全国の10年分の増分を上回る")
NUKE_GW = 1.3                              # 筆者の概算: 大型原発1基
for y in (2030, 2035):
    print(f"{y}年のデータセンター最大需要 {JP_DC_PEAK[y]} GW = 大型原発（{NUKE_GW} GW）{JP_DC_PEAK[y] / NUKE_GW:.1f}基分")

# ---------------------------------------------------------------
# 5. アイルランド、マレーシア、EU
# ---------------------------------------------------------------
print("\n== 5. アイルランド・マレーシア・EU ==")
IE_DC_2025 = 7.663                         # TWh, 全体の23%（CSO）
print(f"アイルランド: データセンター {IE_DC_2025} TWh = 平均 {avg_gw(IE_DC_2025):.2f} GW = 火力 {plants(IE_DC_2025):.1f}基。"
      f"計量された全消費 ≒ {IE_DC_2025 / 0.23:.1f} TWh（逆算）")
MY_DC_2030, MY_PEAK = 8.391, 21.0          # GW（2030年のデータセンターの総量の見通し / 2026年9月の最大需要）
MY_DC_NOW = 6.041                          # GW, 稼働中の45施設への供給能力（2026年8月）
print(f"マレーシア: 2030年のデータセンター需要（総量）{MY_DC_2030} GW ÷ いまの最大需要 約{MY_PEAK:.0f} GW"
      f" = {MY_DC_2030 / MY_PEAK * 100:.0f}%（うちジョホール州 4.428 GW）。"
      f"いまのデータセンターへの供給能力 {MY_DC_NOW} GW = {MY_DC_NOW / MY_PEAK * 100:.0f}%")
EU_2024, EU_2030 = 70, 115                 # TWh（欧州委員会、IEA推計）
print(f"EU: {EU_2024} → {EU_2030} TWh（+{EU_2030 - EU_2024}）= 火力 {plants(EU_2030 - EU_2024):.1f}基")

print(f"効率の1%: 2030年の世界のデータセンター {WORLD_2030} TWh の1% = {WORLD_2030 / 100:.2f} TWh = 火力 {plants(WORLD_2030 / 100):.1f}基")

print("\n== 6. 太陽光だけで作ると ==")
for name, twh in (("世界の増分", d_world), ("米国の増分", 240), ("日本2035年", 49.4)):
    print(f"{name} {twh} TWh: 太陽光 {avg_gw(twh) / CF_SOLAR:5.0f} GW（夜の分の蓄電池は別）")


# ---------------------------------------------------------------
# 図（matplotlib があるときだけ）
# ---------------------------------------------------------------
def plots(outdir="."):
    try:
        import matplotlib
        matplotlib.use("Agg")
        import matplotlib.pyplot as plt
    except ImportError:
        print("\n(matplotlib が無いので図は飛ばします)")
        return
    import os
    import logging
    from matplotlib import font_manager
    logging.getLogger("matplotlib.font_manager").setLevel(logging.ERROR)
    have = {f.name for f in font_manager.fontManager.ttflist}
    jp = [f for f in ("Noto Sans CJK JP", "IPAexGothic", "Hiragino Sans", "Yu Gothic",
                      "WenQuanYi Zen Hei") if f in have]
    plt.rcParams["font.family"] = jp + ["sans-serif"]  # 日本語が出るフォントを探す
    plt.rcParams["font.size"] = 13
    os.makedirs(outdir, exist_ok=True)

    # 図1: 電気のうちデータセンターが使う割合（場所で桁が違う）
    rows = [  # 名前, 下限, 上限, 注
        ("世界（2024）", 1.5, 1.5, "IEA"),
        ("中国（推計、年がばらばら）", 0.9, 2.7, "推計の幅"),
        ("米国（2023）", 4.4, 4.4, "LBNL"),
        ("米国（2028見通し）", 6.7, 12.0, "LBNL"),
        ("マレーシア（2026年途中）", 9.28, 9.28, "エネルギー委員会"),
        ("アイルランド（2025）", 23, 23, "CSO"),
        ("アイルランド（2020年代末の見通し）", 33, 33, "約3分の1"),
    ]
    fig, ax = plt.subplots(figsize=(9, 4.8))
    for i, (n, lo, hi, src) in enumerate(rows):
        col = "#c0392b" if "アイルランド" in n else "#1d4e89"
        if hi > lo:
            ax.barh(i, hi - lo, left=lo, color=col, alpha=0.45, height=0.6)
            ax.barh(i, lo, color=col, height=0.6)
            txt = f"{lo:g}〜{hi:g}%（{src}）"
        else:
            ax.barh(i, hi, color=col, height=0.6)
            txt = f"{hi:g}%（{src}）"
        ax.text(hi + 0.6, i, txt, va="center", fontsize=11)
    ax.set_yticks(range(len(rows)))
    ax.set_yticklabels([r[0] for r in rows])
    ax.invert_yaxis()
    ax.set_xlim(0, 45)
    ax.set_xlabel("その国・地域の電力消費のうち、データセンターの割合 [%]")
    ax.set_title("世界では1.5%、アイルランドでは23%")
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "dc-share.png"), dpi=150)
    plt.close(fig)

    # 図2: IEA 2024→2030 の地域別
    fig, ax = plt.subplots(figsize=(8, 4.6))
    names = list(REGIONS)
    b = [base[n] for n in names]
    inc = [REGIONS[n][0] for n in names]
    ax.bar(names, b, color="#9aa5b1", label="2024年（筆者が逆算）")
    ax.bar(names, inc, bottom=b, color="#f2a33a", label="2030年までの増分（IEA）")
    for i, (x, y) in enumerate(zip(b, inc)):
        ax.text(i, x + y + 6, f"+{y} TWh\n火力{plants(y):.0f}基", ha="center", fontsize=11)
    ax.set_ylabel("データセンターの電力 [TWh/年]")
    ax.set_ylim(0, 520)
    ax.set_title("増える分のほぼ8割は米国と中国")
    ax.legend(loc="upper right", fontsize=11)
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "iea-regions.png"), dpi=150)
    plt.close(fig)

    # 図3: 1 GW火力に直すと何基
    cases = [
        ("世界 2024→2030（IEA）", d_world),
        ("米国 2023→2028 高め（LBNL）", US_2028[1] - US_2023),
        ("米国 2024→2030（IEA）", 240),
        ("中国 2024→2030（IEA）", 175),
        ("米国 2023→2028 低め（LBNL）", US_2028[0] - US_2023),
        ("日本 →2035（OCCTO）", 49.4),
        ("EU 2024→2030（欧州委）", EU_2030 - EU_2024),
    ]
    fig, ax = plt.subplots(figsize=(9, 4.8))
    vals = [plants(t) for _, t in cases]
    cols = ["#9aa5b1", "#1d4e89", "#1d4e89", "#c0392b", "#1d4e89", "#2e8b57", "#7b5ea7"]
    ax.barh(range(len(cases)), vals, color=cols, height=0.6)
    for i, (v, (_, t)) in enumerate(zip(vals, cases)):
        ax.text(v + 1, i, f"{v:.0f}基（+{t:.0f} TWh）", va="center", fontsize=11)
    ax.set_yticks(range(len(cases)))
    ax.set_yticklabels([c[0] for c in cases])
    ax.invert_yaxis()
    ax.set_xlim(0, 95)
    ax.set_xlabel("1 GWの火力発電所（設備利用率80%）に直した基数（筆者の試算）")
    ax.set_title("増える電気を、発電所の数で数える")
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "plants-needed.png"), dpi=150)
    plt.close(fig)

    # 図4: いまの電力網の大きさ と データセンターの需要（縦軸は左右で別）
    fig, axes = plt.subplots(1, 2, figsize=(9.6, 4.8), gridspec_kw={"width_ratios": [1, 1]})
    panels = [
        (axes[0], "テキサス（ERCOT）", [
            (ERCOT_PEAK, "#9aa5b1", "過去最大の需要\n（2026年7月）"),
            (ERCOT_REQ_2025, "#e08a7e", "接続申請\n（2025年12月）"),
            (ERCOT_REQ_2026, "#c0392b", "接続申請\n（2026年夏）")], 560),
        (axes[1], "マレーシア", [
            (MY_PEAK, "#9aa5b1", "最大需要\n（2026年9月、\n範囲不明）"),
            (MY_DC_NOW, "#e08a7e", "データセンター\n向けの供給能力\n（2026年8月）"),
            (MY_DC_2030, "#c0392b", "データセンター\nの需要の総量\n（2030年見通し）")], 26),
    ]
    for ax, title, rows, top in panels:
        for k, (v, c, lab) in enumerate(rows):
            ax.bar(k, v, 0.7, color=c)
            ax.text(k, v + top * 0.015, f"{v:.1f} GW" if v < 30 else f"{v:.0f} GW", ha="center", fontsize=11)
        ax.set_xticks(range(len(rows)))
        ax.set_xticklabels([r[2] for r in rows], fontsize=10)
        ax.set_ylim(0, top)
        ax.set_title(title)
        ax.set_ylabel("電力 [GW]")
    fig.suptitle("テキサスでは、つなぎたい需要が過去最大の需要の5倍（左右で縦軸が違う）", fontsize=13)
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "grid-vs-requests.png"), dpi=150)
    plt.close(fig)
    print(f"\n図を {outdir} に保存しました")


if __name__ == "__main__":
    plots("ai-dc-power-img")
```

## 参考

- IEA, Energy and AI: [Energy demand from AI](https://www.iea.org/reports/energy-and-ai/energy-demand-from-ai), [Energy supply for AI](https://www.iea.org/reports/energy-and-ai/energy-supply-for-ai), [Key Questions on Energy and AI](https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary)
- Lawrence Berkeley National Laboratory: [Berkeley Lab Report Evaluates Increase in Electricity Demand from Data Centers](https://newscenter.lbl.gov/2025/01/15/berkeley-lab-report-evaluates-increase-in-electricity-demand-from-data-centers/)
- Enerdata: [US electricity generation hits new record 4,430 TWh in 2025](https://www.enerdata.net/publications/daily-energy-news/us-electricity-generation-hits-new-record-4430-twh-2025-says-eia.html)
- Utility Dive: [PJM capacity prices hit price cap](https://www.utilitydive.com/news/pjm-capacity-prices-hit-price-cap-reserve-shortfall/825282/), [ERCOT's large load queue](https://www.utilitydive.com/news/ercots-large-load-queue-jumped-almost-300-last-year/808820/)
- Utility Dive: [Texas hits pause on data center interconnections](https://www.utilitydive.com/news/texas-hits-pause-data-center-interconnections/827046/)
- American Public Power Association: [Hourly peak load in ERCOT reached record 91.1 GW](https://www.publicpower.org/periodical/article/hourly-peak-load-ercot-reached-record-911-gw-july-22)
- ERCOT: [ERCOT publishes data](https://www.ercot.com/news/release/12102026-ercot-publishes-data)
- Texas Tribune: [ERCOT and data centers](https://www.texastribune.org/2026/06/17/texas-ercot-data-center-energy-grid/), [How many data centers are coming to Texas](https://www.texastribune.org/2026/12/23/how-many-data-centers-are-coming-to-texas/)
- PJM: [Capacity auction underscores urgent need for new electricity supply (2026-12-22)](https://www.pjm.com/-/media/DotCom/about-pjm/newsroom/2026-releases/20261222-pjm-capacity-auction-underscores-urgent-need-for-new-electricity-supply.pdf)
- Turbomachinery Magazine: [GE Vernova Q3 2026 gas power backlog 122 GW](https://www.turbomachinerymag.com/view/ge-vernova-q3-2026-gas-power-backlog-122-gw-trench-acquisition)
- American Nuclear Society: [Constellation seeks FERC help with Crane restart](https://www.ans.org/news/article-7905/constellation-seeks-ferc-help-with-crane-restart/), [Constellation Q3 updates](https://www.ans.org/news/2026-11-12/article-8576/constellation-q3-updates-new-peak-uprates-restart-midterm-elections/)
- Carbon Brief: [How China is managing the rising energy demand from data centres](https://www.carbonbrief.org/explainer-how-china-is-managing-the-rising-energy-demand-from-data-centres/)
- S&P Global: [China's 2025 power consumption tops 10 trillion kWh](https://www.spglobal.com/energy/en/news-research/latest-news/energy-transition/011926-chinas-2025-power-consumption-tops-10-trillion-kwh-for-first-time-nea)
- People's Daily: [China's newly installed wind, solar power capacity up 22 pct in 2025](https://en.people.cn/n3/2026/0212/c90000-20425523.html)
- 電力広域的運営推進機関: [全国及び供給区域ごとの需要想定（2026年度）](https://www.occto.or.jp/assets/news/juyousoutei/260121_juyousoutei_r1.pdf)
- 経済産業省: [第7次エネルギー基本計画の関連資料](https://www.meti.go.jp/press/2024/02/20250218001/20250218001-3.pdf), [ワット・ビット連携官民懇談会取りまとめ1.0](https://www.meti.go.jp/press/2025/06/20250612001/20250612001.html)
- 資源エネルギー庁: [柏崎刈羽原子力発電所6号機が再稼働](https://www.enecho.meti.go.jp/about/special/johoteikyo/kk_nuclear_power_plant01.html)
- CRU: [The CRU publishes its decision on new electricity connection policy for data centres](https://www.cru.ie/about-us/news/the-cru-publishes-its-decision-on-new-electricity-connection-policy-for-data-centres/)
- The Irish Times: [Data centres account for almost a quarter of Irish electricity usage in 2025](https://www.irishtimes.com/business/2026/07/07/data-centres-account-for-almost-one-quarter-of-irish-electricity-usage-in-2025/), [New data centres must generate and supply electricity](https://www.irishtimes.com/business/2025/12/12/new-data-centres-must-generate-and-supply-electricity-to-wider-market-regulator-rules/)
- The Vibes: [Data centres to need 8,391MW of power by 2030](https://www.thevibes.com/articles/news/128568/data-centres-to-need-8391mw-of-power-by-2030-johor-accounts-for-over-half)
- Eco-Business: [Data centres and prolonged heat are pushing Malaysia's power demand higher](https://www.eco-business.com/news/data-centres-and-prolonged-heat-are-pushing-malaysias-power-demand-higher/)
- European Commission: [Focus: Data centres, an energy-hungry challenge](https://energy.ec.europa.eu/news/focus-data-centres-energy-hungry-challenge-2025-11-17_en), [Making data centres energy efficient thanks to new EU rating system](https://commission.europa.eu/news-and-media/news/making-data-centres-energy-efficient-thanks-new-eu-rating-system-2026-09-21_en)
