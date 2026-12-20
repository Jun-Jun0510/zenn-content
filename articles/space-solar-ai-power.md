---
title: "☀️宇宙で発電すれば、AIの電気は安くなるのか ── SpaceXの宇宙太陽光を物理と算数で検算する"
emoji: "☀️"
type: "tech"
topics: ["space", "datacenter", "solar", "ai", "パワーエレクトロニクス"]
published: false
---

## はじめに：太陽は、宇宙のほうがよく当たる

「地上では発電所が足りない。だったら、GPUごと宇宙に上げて、太陽で動かせばいい」

2026年、マスク氏はこの話を何度もしました。1月のダボス会議では「AIを動かすいちばん安い場所は宇宙になる。2年、遅くとも3年で」と言い、1月末にはSpaceXが最大100万機の「軌道データセンター」衛星をFCC（米国の電波の役所）に申請しました。

一方で、同じSpaceXが4月に出した上場書類には「大きな技術的複雑さと未実証の技術を伴い、商業的に成り立たない可能性がある」と書かれています。強気なのか弱気なのか、どっちなんだという話です。

[1本目の「宇宙は寒いのに、GPUは冷えない」](https://zenn.dev/ziyun510/articles/83e16eec933053)では、宇宙で**熱を捨てる**ほうを計算しました。今回はその反対側、宇宙で**電気を作る**ほうです。太陽電池の物理から始めて、打ち上げ費用、衛星の重さ、寿命まで積み上げて、地上の太陽光・ガス火力・原子力と同じ土俵で比べます。

先に結論の形だけ言うと、こうなります。

- **物理では宇宙が勝つ**。同じ1 kWのパネルが、日本の地上の約9倍の電気を作る
- **パネルだけなら、打ち上げ$200/kgで地上の太陽光に並ぶ**
- でも衛星まるごとで比べると、勝負を決めるのは打ち上げより**衛星を1 kgいくらで作れるか**と、**放射線で壊れるチップの予備**

### こんな人におすすめ

- 「宇宙データセンター」のニュースを見て、本当に安くなるのか気になっていた人
- AIを広げるときの壁（電力・発電所・冷却）を数字でつかみたい人。宇宙の電源・放熱・打ち上げの周りに商売の種を探している人
- 電源や熱を設計していて、「効率1%」が宇宙でどれくらい効くかを知りたい人

読み終わると、次の4つが自分で計算できるようになります。

- 宇宙のパネルが、地上の何倍の電気を作るか
- 打ち上げ費用が$/kgいくらになれば、宇宙の電気が地上に並ぶか
- 計算1 kWを宇宙に置くのに、何kgを打ち上げるか
- 「宇宙の電気」と「宇宙のデータセンター」で、勝ち負けがどう変わるか

:::message
数字には出典をつけ、筆者が計算・推測した部分は「筆者の試算」「筆者の仮定」と書き分けています。費用の比較は、筆者の置いた仮定で大きく動きます。記事の最後のPythonで、自分の仮定に置き換えて試せます。
:::

## SpaceXは何を言ってきたか（2026年）

まず、SpaceXとマスク氏の発言を時系列で並べます。

| 日付 | 何があったか | 出典 |
|---|---|---|
| 1月22日 | ダボス会議。「AIを動かすいちばん安い場所は宇宙になる。2年、遅くとも3年で」。TeslaとSpaceXがそれぞれ最大年100 GWの太陽電池生産を目指していると報道 | Business Today、世界経済フォーラム |
| 1月31日 | FCCに最大100万機の衛星を申請。高度500〜2,000 km。**100 kW/トン×100万トン＝100 GW**の計算機という説明。マスク氏「年100 GWの太陽光AI衛星には、年100 GWのAIコンピュータが要る」 | Tom's Hardware |
| 2月5日 | ポッドキャストで「36か月、たぶん30か月で、AIを置く経済的にいちばん魅力的な場所は宇宙になる」。20〜30機のStarshipで年1万回打ち上げる構想 | Fortune |
| 2月 | xAIとの合併を発表（株式交換、合算で1.25兆ドル） | The Next Web |
| 4月20日 | 上場書類（非公開提出）で、軌道データセンターは「商業的に成り立たない可能性がある」とリスクを開示 | Reuters報道、The Next Web |
| 6月 | AI1衛星の仕様を公開。平均120 kW、**70 kW/トン**、2027年後半から量産 | SpaceX公式 |
| 9月28日 | Starshipが初めて地球を回る軌道に到達し、Starlink V3を26機放出 | Wikipedia |
| 11月 | 太陽電池にヘテロ接合（HJT）セルを選んだと報道 | Wccftech |

ここで押さえておきたいのは、SpaceXの構想は「宇宙で発電して、電気を地上に送る」ものではないことです。**宇宙で発電して、その場で計算に使い、計算結果だけをレーザー通信で送る**、という形です。これがなぜ大事かは、後半で計算します。

:::message
**AIエンジニアがつまずくところ**
「宇宙太陽光発電」と聞くと、宇宙で作った電気をマイクロ波で地上に送る構想（日本でも昔から研究されています）を思い浮かべがちです。SpaceXの話はそれとは別物です。電気は運ばず、計算を運びます。
:::

## 計算1：同じパネルが、宇宙では何倍働くか

太陽電池の「1 kW」は、地上の標準条件、つまり**1 m²あたり1000 Wの光が当たったとき**の出力で決まっています。地上でこれだけ明るいのは、晴れた日の昼のほんの一時です。

宇宙では事情が3つ変わります。

1. **光が強い**。大気で吸われる前なので、1 m²あたり1,361 Wです（NASA）。定格の1.36倍出ます
2. **夜がない**。明け方と夕方の境目を回る太陽同期軌道（dawn-dusk SSO）なら、ほぼずっと日が当たります
3. **天気がない**。雲も雨も雪もありません

地上のパネルは、1年を平均すると定格の何割で動いているか（設備利用率）で表すのが普通です。日本で約14%、米国の平均で約24%です（筆者の仮定、一般的な値）。宇宙のほうも同じ物差しに直すと、こうなります。

$$
\text{利用率換算} = \frac{1361}{1000}\times(1-\text{日影の割合})\times(\text{パネルの温度などの目減り})
$$

目減りは0.9と置きました（筆者の仮定。宇宙のパネルは冷えにくく、熱くなるほど効率が落ちます）。

日影の割合は、軌道の高さと、太陽と軌道面がなす角（β角）で決まります。

$$
\text{日影の割合} = \frac{1}{\pi}\arccos\left(\frac{\sqrt{h^2+2R_Eh}}{(R_E+h)\cos\beta}\right)
$$

高度600 kmで計算すると、β=0°（太陽が軌道面の真横にある最悪の時期）で**36.7%**、β=60°で19.9%が影です（筆者の試算）。明け方夕方の軌道はβが大きいので、ほとんどの季節で影がありません。

![1 kWのパネルが1年で作る電力量](/images/space-solar-ai/sunlight.png)

| 置き場所 | 利用率換算 | 1 kWが1年で作る電気 | 日本の何倍 |
|---|---|---|---|
| 宇宙・明け方夕方の太陽同期軌道 | 1.22 | 10.7 MWh | **8.7倍** |
| 宇宙・普通の低軌道（β=0°の最悪） | 0.78 | 6.8 MWh | 5.5倍 |
| 地上・米国の砂漠（追尾式） | 0.27 | 2.4 MWh | 1.9倍 |
| 地上・米国の平均 | 0.24 | 2.1 MWh | 1.7倍 |
| 地上・日本の平均 | 0.14 | 1.2 MWh | 1.0倍 |

（筆者の試算）

宇宙では、利用率が**100%を超えます**。光が定格より強いうえに、夜がないからです。Googleの論文も「太陽同期軌道では、中緯度の地上の最大8倍の太陽エネルギーが得られる」と書いています（Agüera y Arcasほか、2025年11月）。マスク氏の言う「宇宙は太陽に有利」は、物理としては正しいです。

もう一つ大きいのが、**電池がほとんど要らない**ことです。地上の太陽光でデータセンターを24時間動かすには、夜の分を電池にためる必要があります。明け方夕方の軌道なら、影は季節によって1周約97分のうち最長20分ほどで、それも短い期間だけです（1本目の記事の試算）。

:::message
**AIエンジニアがつまずくところ**
FCCの申請には、太陽同期軌道だけでなく、傾き30°の軌道も含まれています。普通の低軌道では1周の3分の1以上が影なので、電池が重くなり、「8倍」は5倍台に落ちます。どの軌道に何機置くかで、宇宙の有利さは大きく変わります。
:::

## 計算2：パネルだけなら、打ち上げ$/kgいくらで地上に並ぶか

宇宙のパネルは地上の約9倍働きますが、打ち上げなければいけません。そこで、いちばん単純な比較をします。

**パネル1 kgを打ち上げる費用を、そのパネルが一生で作る電気で割る。**

$$
\text{電気1 MWhあたりの打ち上げ費} = \frac{\text{打ち上げ費用 [\$/kg]}}{\text{パネルの重さあたり出力 [W/kg]}\times\text{利用率換算}\times 8760\,\text{h}\times\text{寿命}}
$$

寿命は5年と置きました。GoogleもStarcloudも5年前後で計算しています。

パネルの重さあたり出力（比出力）は、地上の定格で数えて100〜300 W/kgの幅で振りました。2026年12月には、フランスの研究機関CEA-INESが**1 m²あたり1 kg**のヘテロ接合パネルを発表しています（TaiyangNews）。効率を22%と置くと1 m²で約220 W（地上の定格）なので、パネル単体で200 W/kg超です（筆者の試算）。展開する骨組みや配線を入れると、もっと下がります。

![パネルの打ち上げ費だけで電気1 MWhいくらか](/images/space-solar-ai/panel-launch.png)

| 打ち上げ費用 | 100 W/kg | 200 W/kg | 300 W/kg |
|---|---|---|---|
| $3,600/kg（いまのFalcon 9） | $671/MWh | $336/MWh | $224/MWh |
| $1,500/kg | $280/MWh | $140/MWh | $93/MWh |
| $500/kg | $93/MWh | $47/MWh | $31/MWh |
| $200/kg（Googleの見込み） | $37/MWh | $19/MWh | $12/MWh |

（筆者の試算。打ち上げ費だけで、パネルの製造費は含まない）

地上の太陽光の発電単価は、補助金なしで$40〜98/MWhです（Lazard 2026年版、Utility Dive報道）。

- **いまのFalcon 9（約$3,600/kg）では、まったく勝負になりません**
- **$200/kgになると、パネルの打ち上げ費は地上の太陽光の発電単価を下回ります**

Googleの論文は、SpaceXの打ち上げ実績から「打ち上げ量が2倍になるごとに約20%安くなる」学習曲線を引き、2030年代半ばに約$200/kgになりうると見積もっています。なお、Starshipはまだ商業価格を出していません。

:::message
**ここが面白いところ**
パネルの打ち上げ費は、**W/kgに反比例**します。パネルが2倍軽くなれば、打ち上げ費用が半分になったのと同じです。地上の太陽光では「重さ」はほぼどうでもいい指標ですが、宇宙では最重要の指標になります。地上用のパネルはガラスが重さの大半なので、SpaceXが「宇宙用はガラスが要らないから安く作れる」と言っているのは、この点です（Fortune）。
:::

## 計算3：計算1 kWを置くのに、何kg打ち上げるか

パネルだけなら勝ち目が見えてきました。でも、実際に打ち上げるのはパネルだけではありません。1本目の記事で計算したラジエータ、GPUそのもの、日影の間の電池、骨組みや姿勢制御も一緒です。

SpaceXの公式値は**70 kW/トン**、つまり計算1 kWあたり**14.3 kg**です。FCCの申請では100 kW/トン（10 kg/kW）と書いています。これが現実的か、部品ごとに積み上げてみます。

| 部品 | 控えめ | 楽観 | 考え方（すべて筆者の仮定） |
|---|---|---|---|
| 太陽電池 | 150 W/kg | 300 W/kg | 電源効率90%で、計算1 kWに1.11 kW要る |
| ラジエータ | 40°C、5 kg/m² | 60°C、3 kg/m² | 両面から放射。1本目の記事の式 |
| 計算機 | 5 kg/kW | 4 kg/kW | 地上のラックから筐体や冷却ファンを省いた重さ |
| 電池 | 200 Wh/kg | 200 Wh/kg | 最長19分の影をしのぐ |
| 構造・姿勢制御・推進 | 上の合計の15% | 10% | |

![計算1 kWあたりに打ち上げる重さ](/images/space-solar-ai/mass-budget.png)

| | 合計 | kW/トン |
|---|---|---|
| 控えめ | 23.6 kg/kW | 42 |
| 楽観 | 13.6 kg/kW | 74 |
| SpaceX公式 | 14.3 kg/kW | 70 |
| FCC申請 | 10 kg/kW | 100 |

（筆者の試算）

**70 kW/トンは、筆者の楽観の側でやっと届く数字**です。軽いパネル、熱いラジエータ（60°C）、軽い計算機が全部そろって初めて届きます。FCC申請の100 kW/トンは、この積み上げではまだ届きません。

控えめの側で重いのは、太陽電池とラジエータです。どちらも「計算1 kWあたり何kWの電気を作り、何kWの熱を捨てるか」で決まります。

## パワエレ目線：効率1%は、宇宙では「打ち上げ回数」になる

太陽電池の出力は、GPUのコアに届くまでに何段も電圧を変えます。1本目の記事で書いたとおり、ISSは太陽電池の約160 Vを124.5 Vに変えて配っていて、GPUのコアは1 V前後で動きます。

この電源の効率 $\eta$ は、太陽電池とラジエータの**両方**に効きます。

- 太陽電池は $1/\eta$ 倍の出力が要る
- 損失はすべて熱になるので、ラジエータも $1/\eta$ 倍の熱を捨てる

控えめの見積もりで、太陽電池とラジエータは合わせて約13.8 kg/kWです。これが $1/\eta$ に比例するので、効率90%のあたりで**効率1%あたり約0.15 kg/kW**変わります（筆者の試算）。

1 GWなら**約150トン**、Starship（1回100トンと報道）で約1.5回分です。地上なら効率1%は電気代の話ですが、宇宙では**打ち上げ回数**の話になります。マスク氏の言う年100 GWなら、効率1%で年150回分です。

:::message
**ロボットエンジニアがつまずくところ**
同じ構図は、電池で動くロボットにもあります。モータドライバとDC-DCの効率が1%違うと、電池の重さと、関節にこもる熱の両方が変わります。宇宙ほど極端ではありませんが、「効率は重さ」という見方はそのまま使えます。
:::

## 計算4：お金の勝負。地上の発電所＋建屋と比べる

ここからが本題です。**チップ以外**の費用を、計算1 kW・1年あたりで比べます。チップは宇宙でも地上でも同じものを買うので、まず外して比べます。

**地上**で払うのは、電気代とデータセンターの建屋です。

$$
\text{地上} = \underbrace{\text{発電単価}\times 8.76\,\text{MWh}\times\text{PUE}}_{\text{電気代}} + \underbrace{\text{建屋の費用}\times\text{資本回収係数}}_{\text{建屋・電気設備・冷却}}
$$

- 発電単価：ガス火力（コンバインドサイクル）$51〜129/MWh、原子力$175〜255/MWh（Lazard 2026年版）
- PUE（冷却などの上乗せ）：1.2（筆者の仮定。Googleの論文は1.09〜1.4の幅）
- 建屋・電気設備・冷却：$12,500/kW、寿命15年（SemiAnalysisの試算の総額から筆者が割り算）
- 資本回収係数：金利10%で、15年なら0.131、5年なら0.264。設備費を毎年いくらずつ回収するかの係数です

**宇宙**では、衛星が「発電所＋建屋＋冷却」を全部兼ねます。

$$
\text{宇宙} = \text{計算1 kWあたりの重さ}\times(\text{打ち上げ費用}+\text{衛星の製造費})\times\text{資本回収係数（5年）}
$$

重さはSpaceX公式の14.3 kg/kWを使いました。衛星の製造費は、いまの衛星で1 kgあたり約$1,000だと指摘されています（TechCrunchが紹介したAndrew McCalip氏の発言）。

![チップ以外の費用と打ち上げ費用](/images/space-solar-ai/breakeven.png)

| | 1 kW・1年あたり |
|---|---|
| 地上・ガス火力＋建屋 | $2,180〜3,000 |
| 地上・原子力＋建屋 | $3,480〜4,320 |
| 宇宙・製造$1,000/kg、打ち上げ$3,600/kg | $17,300 |
| 宇宙・製造$1,000/kg、打ち上げ$200/kg | $4,520 |
| 宇宙・製造$300/kg、打ち上げ$200/kg | **$1,880** |
| 宇宙・製造$300/kg、打ち上げ$100/kg | **$1,510** |

（筆者の試算）

グラフで見えるのは次の2つです。

1. **打ち上げが$200/kgまで下がっても、衛星の製造費が$1,000/kgのままでは、ガス火力に勝てません**。打ち上げをタダにしても約$3,800/kW・年が残ります（筆者の試算）
2. **製造費が$300/kgまで下がると、打ち上げ$200/kgでガス火力より安くなります**

勝てる条件を逆算すると、**打ち上げ費と製造費の合計が1 kgあたり約$580〜800以下**ならガス火力＋建屋と並びます（筆者の試算）。打ち上げを$200まで下げる話はよく出てきますが、勝負を決めるのは**衛星の作り賃**のほうです。SpaceXがテキサス州バストロップに衛星の工場（Gigasat Factory）を建てて何千機も作ると言っているのは、ここを下げるためだと筆者は見ています（筆者の見立て）。

## 隠れた費用：放射線で壊れるチップの予備

ここまでは「チップは同じだから外す」としてきました。でも宇宙では、同じチップが同じようには働きません。

宇宙では放射線でチップが壊れたり、計算を間違えたりします。地上なら壊れたサーバを人が交換しますが、宇宙では交換できません。SemiAnalysisの試算は、宇宙のクラスタに**20%の予備**と、**95%の稼働率**を置いています。

チップとサーバの費用は1 kWあたり約$33,000です（SemiAnalysisの試算の総額から筆者が割り算）。その20%を5年で回収すると、**1 kW・1年あたり約$1,740**です（筆者の試算）。

これは、地上の電気代と建屋を合わせた額に近い大きさです。

| | 勝てる条件（打ち上げ＋製造） |
|---|---|
| 予備なしで、ガス火力に勝つ | $580〜800/kg以下 |
| 予備20%で、ガス火力に勝つ | **$120〜330/kg以下** |
| 予備20%で、原子力に勝つ | $460〜690/kg以下 |

（筆者の試算）

予備を入れると、勝てる条件は一気に厳しくなります。打ち上げ$200/kgでも、製造費がほぼゼロでないとガス火力に並びません。**宇宙の電気そのものより、宇宙でチップを守るほうが高くつく**、というのが筆者の計算の結論です。

:::message
**AIエンジニアがつまずくところ**
GPUの値段は、データセンターの費用のなかでいちばん大きい部分です（BCGはおおむね半分と書いています）。だから「電気がタダ」になっても、チップが1割でも余計に要れば、その節約は簡単に消えます。宇宙データセンターの論点は、電気より先にチップの信頼性です。Googleが論文のかなりの紙面をTPUの放射線試験に使っているのは、そのためです。
:::

## 外部の試算と比べる

筆者の計算は粗いので、ほかの試算と並べます。

| 試算 | 日付 | 結論 |
|---|---|---|
| Google（Suncatcher論文） | 2025年11月 | $200/kgなら、打ち上げ分の電力単価$810/kW・年は地上の電気代$570〜3,000/kW・年と同じくらい |
| SemiAnalysis | 2026年6月3日 | 2026年は宇宙が4倍超高い。基本ケースで並ぶのは2040年ごろ。マスク氏寄りのケースでも2030年代前半に約3割高 |
| BCG | 2026年8月 | いまは2.5〜3倍高い。今後10年で約1.5倍まで縮むが、なくならない。冷却が5〜10年は最大のネック |
| McCalip氏の計算機（TechCrunch） | 2026年2月11日 | 1 GWの軌道データセンターは約424億ドルで、地上の約3倍 |

どの試算も、**「物理では宇宙が有利、でもいまは2.5〜4倍高い」**という点でそろっています。分かれているのは、差がいつ、どこまで縮むかです。筆者の計算も同じ形で、「電気代の勝負なら2030年代に勝ち目がある、データセンターの勝負はもっと先」となりました。

## それでもSpaceXが急ぐ理由：安さより「待ち時間」

ここまで「1 kWあたりいくらか」で比べてきました。でも、マスク氏の主張をよく読むと、安さだけの話ではありません。2月のポッドキャストでは、電力会社が発電所を十分な速さで建てられないこと、ガスタービンや風車の製造が詰まっていることを理由に挙げています（Fortune）。

地上の状況を数字で見ると、確かに詰まっています。

- コンバインドサイクルのガス火力の建設費は、2023年の$1,500/kW未満から2025年に$2,157/kWへ上がった（BloombergNEF、TechCrunch報道）
- ガスタービンの価格は2019年から2027年末までに195%上がり、$600/kWに達する見込み（Wood Mackenzie、Utility Dive報道）
- タービンの順番待ちは2030年代前半まで延びている（TechCrunch報道）

AIの会社にとっては、1 kWあたりの値段が2倍でも、**3年早く計算機が動く**ほうが価値がある場合があります。宇宙なら、打ち上げの順番さえ取れれば、送電線の接続待ちも、地元の反対もありません。SpaceXの本当の勝ち筋は「安い電気」より「待たなくていい電気」だと筆者は見ています（筆者の見立て）。

## 規模の算数：年100 GWは、どれくらいの打ち上げか

マスク氏の言う「年100 GW」を、打ち上げ回数に直します。

| 前提 | 年に打ち上げる重さ | Starship（100トン）の回数 | 何分に1回 |
|---|---|---|---|
| 70 kW/トン（AI1の公式値） | 143万トン | 約14,300回 | 約37分 |
| 100 kW/トン（FCC申請） | 100万トン | 約10,000回 | 約53分 |

（筆者の試算）

FCC申請の100 kW/トンなら、マスク氏の言う「年1万回」とちょうど合います。数字は内部でつじつまが合っているわけです。ただし、2026年9月にやっと初めて軌道に届いたロケットを、**1時間に1回**飛ばす計算です。

さらに寿命が効きます。衛星が5年で入れ替わるなら、500 GWの艦隊を保つだけで、毎年100 GWを打ち上げ続ける必要があります。地上の発電所は一般に数十年動くので、ここは宇宙の大きな不利です。

## 電気を地上に送るのは、なぜ負け筋か

最後に、「宇宙で作った電気を地上に送れば、データセンターごと上げなくていいのでは」という疑問に答えます。

電気をマイクロ波で送ると、ビームは回折で広がります。地上で受ける円の直径は、ざっくり次の式です。

$$
D_{\text{受信}} \approx 2.44\,\frac{\lambda\, h}{D_{\text{送信}}}
$$

5.8 GHz（波長5.2 cm）で計算すると、こうなります（筆者の試算）。

| 軌道 | 送信アンテナ100 m | 送信アンテナ1 km |
|---|---|---|
| 低軌道600 km | 受信円 約0.8 km | 約80 m |
| 静止軌道（約36,000 km） | 約45 km | 約4.5 km |

低軌道なら受信円は小さくて済みますが、衛星は約97分で地球を1周するので、同じ場所の上にいるのは数分だけです。ずっと同じ場所に送るなら静止軌道ですが、それには直径1 kmのアンテナと4.5 kmの受信アンテナが要ります。

しかも、直流→マイクロ波→ビーム集光→大気→整流と変換が続きます。すべて楽観的に置いても全体の効率は**約60%**です（筆者の仮定。80%×90%×98%×85%）。宇宙で稼いだ「約9倍」のかなりの部分を、送るだけで失います。

一方、計算結果を送るのは軽いものです。AIの推論が返すのは文字（トークン）なので、1 kWぶんのGPUが出す答えは、1秒あたり100キロビット前後です（筆者の粗い試算。SemiAnalysisの「10億トークンあたり約590ドル」とGPU時間単価から逆算）。**電気を運ぶな、ビットを運べ**。SpaceXが「その場で計算して、Starlinkで結果だけ送る」形を選んだのは、物理的に筋が通っています。

:::message
**AIエンジニアがつまずくところ**
推論は出力が軽いので宇宙向きですが、学習は違います。学習データを大量に送り込み、何千枚ものGPUの間で重みを高速にやり取りする必要があります。衛星どうしのレーザー通信で、地上のデータセンター内の配線並みの帯域を出せるかは、まだ大きな宿題です。BCGも、遅れを気にしない推論が2030年にはAIデータセンター市場の40〜45%を占めると見ていて、宇宙が狙うのはまずそこだと筆者は見ています（筆者の見立て）。
:::

## まとめ

- **物理は宇宙の味方**。明け方夕方の太陽同期軌道なら、同じ1 kWのパネルが日本の地上の約9倍の電気を作り、電池もほとんど要らない
- **パネルだけなら、打ち上げ$200/kgで地上の太陽光に並ぶ**。宇宙ではパネルの「W/kg」が最重要の指標になる
- **SpaceX公式の70 kW/トンは、楽観的な積み上げでやっと届く**（筆者の試算）
- **衛星まるごとで比べると、打ち上げより「衛星の作り賃」が勝負**。打ち上げ＋製造が1 kgあたり約$580〜800以下でガス火力と並ぶ
- **放射線に備えるチップの予備20%を入れると、条件は$120〜330/kgまで厳しくなる**。宇宙の電気より、宇宙でチップを守るほうが高い
- SpaceXの本当の勝ち筋は、安さより**発電所の順番待ちがないこと**だと筆者は見ている
- 電気を地上に送るのは負け筋で、**計算結果（ビット）を送る**のが正解

「宇宙で発電すれば勝てるのか」への答えは、**電気としては2030年代に勝ち目がある。データセンターとしては、まだ遠い**、です。そして、どちらの勝負でも、効率1%が打ち上げ回数に直結する、パワエレの腕の見せどころがあります。

## 計算コード

記事中の数字と図は、次のPythonで再現できます。計算は標準ライブラリだけで動き、matplotlibがあれば図も描きます。「仮定」と書いた値を自分の前提に置き換えて試してください。

```python
# space_solar_ai.py
# 「宇宙で発電すれば勝てるのか」の計算コード。
# 標準ライブラリだけで計算し、matplotlib があれば図も描きます（無ければ図は飛ばします）。
# 「仮定」と書いた値は筆者の仮定です。自分の前提に置き換えて使ってください。
import math

S_SUN = 1361.0        # 太陽放射照度 [W/m²]（NASA）
R_E = 6371.0          # 地球半径 [km]
HOURS = 8760.0        # 1年の時間 [h]

# ---------------------------------------------------------------
# 1. 日射：同じ1 kWのパネルは、1年で何MWh作るか
#    パネルの定格は地上の標準条件（1000 W/m²）で決まる。
#    宇宙では1361 W/m²が当たるので、そのぶん定格より多く出る。
# ---------------------------------------------------------------


def eclipse_fraction(h_km, beta_deg):
    """円軌道で、地球の影に入る時間の割合（β角＝太陽と軌道面のなす角）"""
    r = R_E + h_km
    beta_star = math.asin(R_E / r)
    b = math.radians(beta_deg)
    if abs(b) >= beta_star:
        return 0.0
    return math.acos(math.sqrt(h_km**2 + 2 * R_E * h_km) / (r * math.cos(b))) / math.pi


SPACE_DERATE = 0.90   # 宇宙のパネルは熱くなり効率が落ちる、向きのずれ等（仮定）

CASES = {
    # 名前: 1年平均で「定格の何倍の時間」出るか（＝設備利用率）
    "宇宙・明け方夕方の太陽同期軌道": (S_SUN / 1000) * (1 - eclipse_fraction(600, 75)) * SPACE_DERATE,
    "宇宙・普通の低軌道（β=0°の最悪）": (S_SUN / 1000) * (1 - eclipse_fraction(600, 0)) * SPACE_DERATE,
    "地上・米国の砂漠（追尾式）": 0.27,   # 仮定（一般的な値）
    "地上・米国の平均": 0.24,              # 仮定（一般的な値）
    "地上・日本の平均": 0.14,              # 仮定（一般的な値）
}

print("== 1. 1 kWのパネルが1年で作る電力量 ==")
print(f"高度600 km、β=0°の日影の割合: {eclipse_fraction(600, 0):.1%}")
print(f"高度600 km、β=60°の日影の割合: {eclipse_fraction(600, 60):.1%}")
base = CASES["地上・日本の平均"]
for name, cf in CASES.items():
    print(f"{name:22s} 利用率換算 {cf:5.2f}  {cf * HOURS / 1000:5.2f} MWh/年  日本の{cf / base:4.1f}倍")

# ---------------------------------------------------------------
# 2. パネルだけの勝負：1 kgのパネルを打ち上げる費用を、
#    そのパネルが一生で作る電気で割る
# ---------------------------------------------------------------
LIFE = 5.0            # 衛星の寿命 [年]（Google・Starcloudが置く値）
CF_SSO = CASES["宇宙・明け方夕方の太陽同期軌道"]


def launch_cost_per_mwh(launch_usd_per_kg, array_w_per_kg):
    """パネル1 kgの打ち上げ費を、5年で作る電力量で割る [$/MWh]"""
    # W/kg は地上の定格（1000 W/m²）で数えた値。宇宙ではそれに利用率換算を掛ける
    e_mwh = array_w_per_kg * CF_SSO * HOURS * LIFE / 1e6
    return launch_usd_per_kg / e_mwh


print("\n== 2. パネルの打ち上げ費だけで、電気1 MWhいくらになるか ==")
for L in (3600, 1500, 500, 200, 100):
    row = "  ".join(f"{w}W/kg→${launch_cost_per_mwh(L, w):6.0f}" for w in (100, 200, 300))
    print(f"打ち上げ ${L:5d}/kg: {row}")
print("（地上の太陽光の発電単価は $40〜98/MWh：Lazard 2026）")

# ---------------------------------------------------------------
# 3. 重さの予算：計算1 kWあたり、何kgを打ち上げるか
#    SpaceX公式は 70 kW/トン ＝ 14.3 kg/kW
# ---------------------------------------------------------------
SIGMA = 5.670374419e-8
EPS = 0.90
Q_EARTH = 0.90 * 0.25 * 237.0   # 縦置き板の片面が受ける地球赤外 [W/m²]（前回記事）


def rad_area_per_kw(T_c, heat_kw):
    """両面放射のラジエータで heat_kw を捨てる片面面積 [m²]"""
    T = T_c + 273.15
    return heat_kw * 1000 / (2 * (EPS * SIGMA * T**4 - Q_EARTH))


ETA_POWER = 0.90       # 太陽電池からチップまでの電源効率（仮定）
ECLIPSE_MIN = 19.0     # 日影の最長 [分]（前回記事の試算、β=60°）
BATT_WH_PER_KG = 200   # 電池パックの重さあたりエネルギー（仮定）


def mass_budget(array_w_per_kg, rad_T_c, rad_kg_per_m2, compute_kg_per_kw, overhead):
    p_solar_kw = 1.0 / ETA_POWER                 # 計算1 kWに要る太陽電池出力
    heat_kw = p_solar_kw                          # 入れた電力はほぼ全部熱になる
    m = {
        "太陽電池": p_solar_kw * 1000 / array_w_per_kg,
        "ラジエータ": rad_area_per_kw(rad_T_c, heat_kw) * rad_kg_per_m2,
        "計算機": compute_kg_per_kw,
        "電池（日影用）": p_solar_kw * 1000 * ECLIPSE_MIN / 60 / BATT_WH_PER_KG,
    }
    m["構造・姿勢制御・推進"] = sum(m.values()) * overhead
    return m


BUDGETS = {
    # すべて筆者の仮定
    "控えめ": mass_budget(array_w_per_kg=150, rad_T_c=40, rad_kg_per_m2=5,
                         compute_kg_per_kw=5, overhead=0.15),
    "楽観": mass_budget(array_w_per_kg=300, rad_T_c=60, rad_kg_per_m2=3,
                       compute_kg_per_kw=4, overhead=0.10),
}

print("\n== 3. 計算1 kWあたりの重さ ==")
for name, m in BUDGETS.items():
    tot = sum(m.values())
    parts = ", ".join(f"{k} {v:.1f}" for k, v in m.items())
    print(f"{name}: 合計 {tot:5.1f} kg/kW（{1000 / tot:4.0f} kW/トン）  内訳 {parts}")
print("SpaceX公式: 14.3 kg/kW（70 kW/トン）、FCC申請: 10 kg/kW（100 kW/トン）")

# ---------------------------------------------------------------
# 4. お金の勝負：チップ以外の「電気＋建物＋冷却」を、1 kW・1年あたりで比べる
#    地上：電気代（発電単価×8.76 MWh×PUE）＋データセンター建屋
#    宇宙：衛星の重さ×（打ち上げ＋製造）を寿命5年で回収
# ---------------------------------------------------------------
RATE = 0.10                     # 資金の金利（仮定、SemiAnalysisの地上の値に近い）


def crf(rate, years):
    """設備費を毎年いくら回収するか（資本回収係数）"""
    return rate * (1 + rate) ** years / ((1 + rate) ** years - 1)


PUE = 1.2                       # 地上の冷却などの上乗せ（仮定。Googleは1.09〜1.4の幅）
SHELL_USD_PER_KW = 12_500       # 地上の建屋・電気設備・冷却 [$/kW]（SemiAnalysisの総額から筆者が割り算）
SHELL_LIFE = 15                 # 地上の建屋の寿命 [年]（SemiAnalysis）
GPU_USD_PER_KW = 33_000         # チップ・サーバ [$/kW]（同上、筆者の割り算）
SPARE = 0.20                    # 放射線で壊れる分の予備チップ（SemiAnalysisの前提）

GROUND_LCOE = {                 # [$/MWh]（Lazard 2026、補助金なし）
    "ガス火力（コンバインド）": (51, 129),
    "原子力": (175, 255),
}


def ground_cost_per_kw_year(lcoe):
    power = lcoe * HOURS / 1000 * PUE
    shell = SHELL_USD_PER_KW * crf(RATE, SHELL_LIFE)
    return power + shell


def space_cost_per_kw_year(launch, build, kg_per_kw=1000 / 70, spare=0.0):
    sat = kg_per_kw * (launch + build) * crf(RATE, LIFE)
    chips = spare * GPU_USD_PER_KW * crf(RATE, LIFE)
    return sat + chips


print("\n== 4. 1 kW・1年あたりのチップ以外の費用 ==")
print(f"資本回収係数 5年 {crf(RATE, 5):.3f} / 15年 {crf(RATE, 15):.3f}")
for name, (lo, hi) in GROUND_LCOE.items():
    print(f"地上 {name:12s}: ${ground_cost_per_kw_year(lo):6.0f}〜${ground_cost_per_kw_year(hi):6.0f}")
for build in (1000, 500, 300):
    for L in (3600, 1500, 500, 200, 100):
        a = space_cost_per_kw_year(L, build)
        b = space_cost_per_kw_year(L, build, spare=SPARE)
        print(f"宇宙 製造${build:4d}/kg 打ち上げ${L:4d}/kg: ${a:6.0f}（予備チップ込み ${b:6.0f}）")

# 勝てる条件：打ち上げ＋製造の合計が1 kgあたりいくら以下か
for name, (lo, hi) in GROUND_LCOE.items():
    for spare in (0.0, SPARE):
        lim = [(ground_cost_per_kw_year(x) - spare * GPU_USD_PER_KW * crf(RATE, LIFE))
               / ((1000 / 70) * crf(RATE, LIFE)) for x in (lo, hi)]
        print(f"{name}に勝つには 打ち上げ＋製造 ≤ ${lim[0]:4.0f}〜${lim[1]:4.0f}/kg（予備チップ{spare:.0%}）")

# ---------------------------------------------------------------
# 5. 規模：100 GW/年を打ち上げるには
# ---------------------------------------------------------------
print("\n== 5. 100 GW/年の打ち上げ ==")
for wpkg in (70, 100):
    tons = 100e9 / wpkg / 1000
    flights = tons / 100        # Starship 1回100トン（報道）
    print(f"{wpkg} W/kg: {tons / 1e6:.2f} 百万トン/年 → Starship {flights:,.0f} 回/年"
          f"（{HOURS * 60 / flights:.0f} 分に1回）")
print("寿命5年なら、500 GWの艦隊を保つだけで毎年100 GWの入れ替えが要る")

# ---------------------------------------------------------------
# 6. 電気を地上に送る場合：マイクロ波の広がり
#    受信側の円の直径 ≈ 2.44 λ h / D（回折の限界、筆者の簡易式）
# ---------------------------------------------------------------
print("\n== 6. 電気をマイクロ波で地上に送るとき ==")
lam = 3e8 / 5.8e9
for h_km, label in ((600, "低軌道600 km"), (35786, "静止軌道")):
    for D in (100, 1000):
        spot = 2.44 * lam * h_km * 1000 / D
        print(f"{label:10s} 送信アンテナ{D:5d} m → 地上の受信円 約{spot / 1000:6.2f} km")
chain = 0.80 * 0.90 * 0.98 * 0.85     # 直流→マイクロ波、ビーム集光、大気、整流（すべて仮定）
print(f"送電の効率（楽観）: {chain:.0%}")

# ---------------------------------------------------------------
# 図（matplotlib があれば）
# ---------------------------------------------------------------
try:
    import matplotlib
    matplotlib.use("Agg")
    import matplotlib.pyplot as plt
    from matplotlib import font_manager
except ImportError:
    plt = None

if plt is not None:
    import os
    for f in ("/usr/share/fonts/opentype/ipafont-gothic/ipag.ttf",):
        if os.path.exists(f):
            font_manager.fontManager.addfont(f)
            plt.rcParams["font.family"] = font_manager.FontProperties(fname=f).get_name()
    BLUE, ORANGE, AQUA, GRAY = "#257de0", "#f47230", "#00b894", "#9c9c9c"
    TXT, TXT2 = "#191919", "#666666"
    plt.rcParams.update({"axes.edgecolor": "#cccccc", "axes.labelcolor": TXT,
                         "xtick.color": TXT2, "ytick.color": TXT2, "font.size": 12})
    OUT = os.environ.get("FIG_DIR", "space-solar-ai-img")
    os.makedirs(OUT, exist_ok=True)

    # 図1：同じ1 kWのパネルが1年で作る電力量
    fig, ax = plt.subplots(figsize=(8, 4.2))
    names = list(CASES)[::-1]
    vals = [CASES[n] * HOURS / 1000 for n in names]
    cols = [GRAY if n.startswith("地上") else BLUE for n in names]
    ax.barh(names, vals, color=cols, height=0.55)
    for y, v, n in zip(range(len(names)), vals, names):
        ax.text(v + 0.15, y, f"{v:.1f} MWh（日本の{CASES[n] / base:.1f}倍）",
                va="center", color=TXT, fontsize=11)
    ax.set_xlim(0, max(vals) * 1.65)
    ax.set_xlabel("1 kWのパネルが1年で作る電力量 [MWh]")
    ax.set_title("宇宙のパネルは、日本の地上の約8倍働く", color=TXT, loc="left")
    ax.spines[["top", "right"]].set_visible(False)
    fig.tight_layout()
    fig.savefig(f"{OUT}/sunlight.png", dpi=160)
    plt.close(fig)

    # 図2：パネルの打ち上げ費だけで電気1 MWhいくらか
    fig, ax = plt.subplots(figsize=(8, 4.6))
    Ls = [10 ** (1.7 + i * 0.02) for i in range(100)]
    ax.axhspan(40, 98, color=GRAY, alpha=0.25, lw=0)
    ax.text(62, 70, "地上の太陽光の発電単価 $40〜98/MWh", color=TXT, va="center", fontsize=11)
    for w, c in ((100, ORANGE), (200, AQUA), (300, BLUE)):
        ys = [launch_cost_per_mwh(L, w) for L in Ls]
        ax.plot(Ls, ys, color=c, lw=2)
        ax.text(Ls[-1] * 1.03, ys[-1], f"{w} W/kg", color=TXT, va="center", fontsize=11)
    for L, lab in ((3600, "Falcon 9\n$3,600"), (200, "Google想定\n$200")):
        ax.axvline(L, color=GRAY, lw=1, ls="--")
        ax.text(L, 1500, lab, color=TXT2, ha="center", va="top", fontsize=10,
                bbox=dict(fc="white", ec="none", pad=1))
    ax.set_xscale("log"); ax.set_yscale("log")
    ax.set_xlim(50, 6000); ax.set_ylim(5, 2000)
    ax.set_xlabel("打ち上げ費用 [$/kg]")
    ax.set_ylabel("パネルの打ち上げ費だけで [$/MWh]")
    ax.set_title("パネルだけなら、$200/kgで地上の太陽光に並ぶ", color=TXT, loc="left")
    ax.spines[["top", "right"]].set_visible(False)
    fig.tight_layout()
    fig.savefig(f"{OUT}/panel-launch.png", dpi=160)
    plt.close(fig)

    # 図3：重さの予算
    fig, ax = plt.subplots(figsize=(8, 4.6))
    parts = list(BUDGETS["控えめ"])
    pcols = [BLUE, ORANGE, AQUA, "#f2a600", GRAY]
    rows = ["控えめ", "楽観"]
    left = [0.0, 0.0]
    for p, c in zip(parts, pcols):
        w = [BUDGETS[r][p] for r in rows]
        ax.barh(rows, w, left=left, color=c, height=0.5, label=p, edgecolor="white", linewidth=2)
        left = [a + b for a, b in zip(left, w)]
    for y, t in enumerate(left):
        ax.text(max(t, 1000 / 70) + 0.4, y, f"{t:.1f} kg/kW（{1000 / t:.0f} kW/トン）",
                va="center", color=TXT, fontsize=11)
    ax.axvline(1000 / 70, color=TXT, lw=1.5, ls="--")
    ax.text(1000 / 70, -0.45, "SpaceX公式 70 kW/トン", color=TXT, ha="center", fontsize=10,
            bbox=dict(fc="white", ec="none", pad=1))
    ax.set_ylim(-0.6, 1.4)
    ax.set_xlim(0, 32)
    ax.invert_yaxis()
    ax.set_xlabel("計算1 kWあたりに打ち上げる重さ [kg]")
    ax.set_title("70 kW/トンは、楽観の側でやっと届く（筆者の試算）", color=TXT, loc="left")
    ax.legend(ncol=5, fontsize=9, frameon=False, loc="upper center",
              bbox_to_anchor=(0.5, -0.18), handlelength=1.2, columnspacing=1.0)
    ax.spines[["top", "right"]].set_visible(False)
    fig.tight_layout()
    fig.savefig(f"{OUT}/mass-budget.png", dpi=160)
    plt.close(fig)

    # 図4：1 kW・1年あたりの費用と打ち上げ費用
    fig, ax = plt.subplots(figsize=(8, 4.8))
    gl = [ground_cost_per_kw_year(x) for x in GROUND_LCOE["ガス火力（コンバインド）"]]
    nl = [ground_cost_per_kw_year(x) for x in GROUND_LCOE["原子力"]]
    ax.axhspan(*gl, color=GRAY, alpha=0.30, lw=0)
    ax.axhspan(*nl, color=GRAY, alpha=0.15, lw=0)
    ax.text(5500, (gl[0] * gl[1]) ** 0.5, "地上・ガス火力＋建屋", color=TXT, va="center", ha="right", fontsize=10)
    ax.text(5500, (nl[0] * nl[1]) ** 0.5, "地上・原子力＋建屋", color=TXT, va="center", ha="right", fontsize=10)
    Ls = [10 ** (1.7 + i * 0.02) for i in range(100)]
    for build, c in ((1000, ORANGE), (300, BLUE)):
        ys = [space_cost_per_kw_year(L, build) for L in Ls]
        ax.plot(Ls, ys, color=c, lw=2)
        ax.text(55, ys[0] * 1.06, f"製造 ${build}/kg", color=TXT, va="bottom", fontsize=10)
    ys = [space_cost_per_kw_year(L, 300, spare=SPARE) for L in Ls]
    ax.plot(Ls, ys, color=BLUE, lw=2, ls="--")
    ax.text(55, ys[0] * 0.94, "製造 $300/kg＋予備チップ20%", color=TXT, va="top", fontsize=10)
    for L, lab in ((3600, "Falcon 9"), (200, "Google想定")):
        ax.axvline(L, color=GRAY, lw=1, ls=":")
        ax.text(L, 21000, lab, color=TXT2, ha="center", va="top", fontsize=10,
                bbox=dict(fc="white", ec="none", pad=1))
    ax.set_xscale("log"); ax.set_yscale("log")
    ax.set_xlim(50, 6000); ax.set_ylim(800, 25000)
    ax.set_xlabel("打ち上げ費用 [$/kg]")
    ax.set_ylabel("チップ以外の費用 [$/kW・年]")
    ax.set_title("勝負を決めるのは、打ち上げより「衛星の作り賃」", color=TXT, loc="left")
    ax.spines[["top", "right"]].set_visible(False)
    fig.tight_layout()
    fig.savefig(f"{OUT}/breakeven.png", dpi=160)
    plt.close(fig)
    print(f"\n図を {OUT}/ に保存しました")
```

## 参考

- [SpaceX, "Starmind"（AI1の公式仕様）](https://new.spacex.com/spacexai/starmind)
- [Business Today, "Davos 2026: 'The lowest-cost place to run AI data centres will be in space,' says Elon Musk," 2026年1月22日](https://www.businesstoday.in/wef-2026/story/wef-summit-davos-2026-elon-musk-ai-data-centres-space-512507-2026-01-22)
- [World Economic Forum, "Elon Musk on technology and an abundant future," 2026年1月24日](https://www.weforum.org/stories/2026/01/elon-musk-technology-abundant-future-davos-2026)
- [Tom's Hardware, "SpaceX formalizes plan to build 1 million satellite orbital data center system," 2026年2月1日](https://www.tomshardware.com/tech-industry/spacex-formalizes-plan-to-build-1-million-satellite-orbital-data-center-system-fcc-filing-sketches-out-plans-but-over-packed-orbits-could-be-limiting-factor)
- [Fortune, "Elon Musk on space-based AI data centers," 2026年2月6日](https://fortune.com/2026/02/06/elon-musk-space-based-ai-data-centers-spacex-hyperscaler-starship/)
- [The Next Web, "SpaceX orbital data centres IPO risk disclosure," 2026年4月22日](https://thenextweb.com/news/spacex-orbital-data-centres-ipo-risk-disclosure)
- [Wccftech, "SpaceX's AI satellite plan picks pricey solar panels," 2026年11月11日](https://wccftech.com/spacexs-ai-satellite-plan-picks-pricey-solar-panels-for-100gw-compute-megaplan-that-elon-musk-believes-will-build-a-sentient-sun/)
- ["List of Starship launches," Wikipedia](https://en.wikipedia.org/wiki/List_of_Starship_launches)
- [B. Agüera y Arcas et al., "Towards a future space-based, highly scalable AI infrastructure system design," arXiv:2511.19468, 2025](https://arxiv.org/html/2511.19468v1)
- [SemiAnalysis, "To Boldly Go: The Case for Space Datacenters," 2026年6月3日](https://newsletter.semianalysis.com/p/to-boldly-go-the-case-for-space-datacenters)
- [BCG, "Space-Based Data Centers: Cost Outlook," 2026年8月](https://www.bcg.com/publications/2026/space-based-data-centers-cost-outlook)
- [TechCrunch, "Why the economics of orbital AI are so brutal," 2026年2月11日](https://techcrunch.com/2026/02/11/why-the-economics-of-orbital-ai-are-so-brutal)
- [TechCrunch, "Data center demand drives 66% surge in natural gas power plant costs," 2026年4月27日](https://techcrunch.com/2026/04/27/data-center-demand-drives-66-surge-in-natural-gas-power-plant-costs/)
- [Utility Dive, "Renewables remain cheapest, LCOE rising: Lazard," 2026年](https://utilitydive.com/news/renewables-remain-cheapest-lcoe-rising-lazard/825443/)
- [TaiyangNews, "CEA-INES Develops Lightweight HJT Solar Panels For Space," 2026年12月8日](https://taiyangnews.info/technology/cea-ines-develops-lightweight-hjt-solar-panels-for-space)
- [NASA, "Earth Fact Sheet"](https://nssdc.gsfc.nasa.gov/planetary/factsheet/earthfact.html)
- [1本目：宇宙は寒いのに、GPUは冷えない](https://zenn.dev/ziyun510/articles/83e16eec933053)
