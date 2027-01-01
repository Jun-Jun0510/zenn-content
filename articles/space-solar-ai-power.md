---
title: "☀️宇宙で発電すれば、AIの電気は安くなるのか ── SpaceXの宇宙太陽光を物理と算数で検算する"
emoji: "☀️"
type: "tech"
topics: ["space", "datacenter", "solar", "ai", "パワーエレクトロニクス"]
published: true
published_at: "2027-01-01 12:00"
---

動画でも見られます（7分48秒）。

@[youtube](nBKd5ytHpuQ)

## はじめに：太陽は、宇宙のほうがよく当たる

「地上では発電所が足りない。だったら、GPUごと宇宙に上げて、太陽で動かせばいい」

2026年、マスク氏はこの話を何度もしました。1月のダボス会議では「AIデータセンターをいちばん安く動かせる場所は宇宙になる。2〜3年以内に」と話し、1月末にはSpaceXが最大100万機の「軌道データセンター」衛星をFCC（米国の電波の役所）に申請しました。FCCは11月25日にこれを承認しています。

一方で、同じSpaceXが4月に出した上場書類には「大きな技術的複雑さと未実証の技術を伴い、商業的に成り立たない可能性がある」と書かれています。強気なのか弱気なのか、どっちなんだという話です。

[1本目の「宇宙は寒いのに、GPUは冷えない」](https://zenn.dev/ziyun510/articles/83e16eec933053)では、宇宙で**熱を捨てる**ほうを計算しました。今回はその反対側、宇宙で**電気を作る**ほうです。太陽電池の物理から始めて、打ち上げ費用、衛星の重さ、寿命まで積み上げて、地上の太陽光・ガス火力・原子力と同じ土俵で比べます。

先に結論の形だけ言うと、こうなります。

- **物理では宇宙が勝つ**。同じ1 kWのパネルが、日本の地上の約8倍の電気を作る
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
| 1月22日 | ダボス会議。「AIデータセンターをいちばん安く動かせる場所は宇宙になる」「2〜3年以内に」 | Business Today |
| 1月24日 | TeslaとSpaceXが別々に、米国で最大年100 GWの太陽電池の生産能力を目指していると、世界経済フォーラムの記事が紹介 | 世界経済フォーラム |
| 1月末 | FCCに最大100万機の衛星を申請。高度500〜2,000 km。**100 kW/トン×100万トン＝100 GW**の計算機という説明。マスク氏「年100 GWの太陽光AI衛星には、年100 GWのAIコンピュータが要る」 | Tom's Hardware |
| 2月5日 | ポッドキャストで「36か月、たぶん30か月で、AIを置く経済的にいちばん魅力的な場所は宇宙になる」。20〜30機のStarshipで年1万回打ち上げる構想 | Fortune |
| 2月 | xAIとの合併を発表（株式交換、合算で1.25兆ドル） | The Next Web |
| 4月20日 | 上場書類（非公開提出）で、軌道データセンターは「商業的に成り立たない可能性がある」とリスクを開示 | Reuters報道、The Next Web |
| 6月 | AI1衛星の仕様を公開。平均120 kW、**70 kW/トン**。テキサス州バストロップの工場で、早ければ2027年後半から量産 | SpaceX公式、Tom's Hardware |
| 9月28日 | Starshipが初めて地球を回る軌道に到達し、Starlink V3を26機放出 | Wikipedia |
| 11月11日 | 太陽電池にヘテロ接合（HJT）セル（シリコンの上下に薄い膜を重ねた、効率の高いセル）を選んだと報道 | Wccftech |
| 11月25日 | FCCが最大100万機を承認。高度500〜1,002 km。最初の1機を2033年11月までに、全機を2040年11月までに打ち上げる条件 | Via Satellite |
| 12月1日 | NVIDIAがSpaceXと共同設計した宇宙用の計算機「Kyber Galaxy」（Rubin GPU 72基）を発表。液体の冷却ループと展開式ラジエータで熱を捨てる | HPCwire |
| 12月21〜22日 | Starshipの16回目の飛行。軌道に届いたのは3回目で、初めてブースターと船体の両方を発射台のアームで回収 | SpacePolicyOnline、Fox Weather |

ここで押さえておきたいのは、SpaceXの構想は「宇宙で発電して、電気を地上に送る」ものではないことです。**宇宙で発電して、その場で計算に使い、計算結果だけをStarlinkの通信網（衛星どうしはレーザー）で送る**、という形です。これがなぜ大事かは、後半で計算します。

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

ただし、パネルの定格は地上の太陽光の色（スペクトル）で測った値なので、宇宙の光ではシリコンの効率が少し下がります。

地上のパネルは、1年を平均すると定格の何割で動いているか（設備利用率）で表すのが普通です。日本で約14%、米国の平均で約24%です（筆者の仮定、一般的な値）。米国の24%は、パワーコンディショナ（パネルの直流を電力網の交流に変える装置）の定格で割った値です。パネルはパワーコンディショナより多めに積むのが普通で、米国の大規模な発電所では平均1.25倍です（米エネルギー情報局、2016年末）。晴れた真昼にパワーコンディショナの定格を超える分は、受け取らずに捨てます（ピークカット。クリッピングとも呼びます）。パネルが定格近くまで出るのは年にわずかな時間だけなので、パワーコンディショナを小さめにして、朝夕や曇りの日もその定格近くで長く働かせるほうが、設備あたりの発電量が増えて得だからです。宇宙と同じくパネルの定格で割ると、米国は約19%になり、宇宙との差は約4.9倍から約6倍に開きます。宇宙でも電力の変換は必要ですが、その損失はこの計算に入れていません（下の目減り0.9にも入っていません。5%と置いても、差は約6倍のままです）。日本の14%がどちらの基準かは、筆者は確かめられていません。宇宙のほうも同じ物差しに直すと、こうなります。

$$
\text{利用率換算} = \frac{1361}{1000}\times(1-\text{日影の割合})\times(\text{パネルの温度などの目減り})
$$

目減りは0.9と置きました（筆者の仮定）。中身は、パネルの温度（宇宙のパネルは冷えにくく、熱くなるほど効率が落ちる）、光の色の違い、向きのずれです。5年間に放射線で少しずつ落ちていく分は入れていないので、そのぶん宇宙に甘い数字です。

日影の割合は、軌道の高さと、太陽と軌道面がなす角（β角）で決まります。

$$
\text{日影の割合} = \frac{1}{\pi}\arccos\left(\frac{\sqrt{h^2+2R_Eh}}{(R_E+h)\cos\beta}\right)
$$

高度600 kmで計算すると、β=0°（太陽が軌道面の真横にある最悪の時期）で**36.7%**、β=60°で19.9%が影です（筆者の試算）。

明け方夕方の太陽同期軌道（傾き97.8°、1周96.5分）では、β角は1年で約59°〜90°の間を動きます。1年を追って計算すると、影があるのは**年に約92日（3か月ほど）**で、そのときも1周のうち最長約21分、年平均では4.3%です（筆者の試算）。

![1 kWのパネルが1年で作る電力量](/images/space-solar-ai/sunlight.png)

| 置き場所 | 利用率換算 | 1 kWが1年で作る電気 | 日本の何倍 |
|---|---|---|---|
| 宇宙・明け方夕方の太陽同期軌道 | 1.17 | 10.3 MWh | **8.4倍** |
| 宇宙・普通の低軌道（β=0°の最悪） | 0.78 | 6.8 MWh | 5.5倍 |
| 地上・米国の砂漠（追尾式） | 0.27 | 2.4 MWh | 1.9倍 |
| 地上・米国の平均 | 0.24 | 2.1 MWh | 1.7倍 |
| 地上・日本の平均 | 0.14 | 1.2 MWh | 1.0倍 |

（筆者の試算）

※米国の平均0.24はパワーコンディショナの定格で割った値で、パネルの定格で割ると約0.19です。米国の砂漠の0.27も筆者の仮定で、どちらの基準かは確かめていません。

宇宙では、利用率が**100%を超えます**。定格は地上の1000 W/m²で決めた値なのに、宇宙では光がそれより強く、夜もないからです。Googleの論文も「軌道によっては、中緯度の地上のパネルの最大8倍の太陽エネルギーが1年で得られる」と書いています（Agüera y Arcasほか、2025年11月）。マスク氏の言う「宇宙は太陽に有利」は、物理としては正しいです。

もう一つ大きいのが、**電池がほとんど要らない**ことです。地上の太陽光でデータセンターを24時間動かすには、夜の分を電池にためる必要があります。明け方夕方の軌道なら、影が出るのは年に3か月ほどで、1周約97分のうち最長約21分です。

:::message
**AIエンジニアがつまずくところ**
FCCの申請には、太陽同期軌道だけでなく、傾き30°の軌道も含まれています。普通の低軌道では1周の3分の1以上が影なので、電池が重くなり、「8倍」は5倍台に落ちます。どの軌道に何機置くかで、宇宙の有利さは大きく変わります。
:::

## 計算2：パネルだけなら、打ち上げ$/kgいくらで地上に並ぶか

宇宙のパネルは日本の地上の約8倍働きますが、打ち上げなければいけません。そこで、いちばん単純な比較をします。

**パネル1 kgを打ち上げる費用を、そのパネルが一生で作る電気で割る。**

$$
\text{電気1 MWhあたりの打ち上げ費} = \frac{\text{打ち上げ費用 [\$/kg]}}{\text{パネルの重さあたり出力 [W/kg]}\times\text{利用率換算}\times 8760\,\text{h}\times\text{寿命}}
$$

寿命は5年と置きました。Googleの論文も、SemiAnalysis（半導体とデータセンターの調査会社）の試算も5年です（SemiAnalysisは2032年以降は10年に延ばしています）。

パネルの重さあたり出力（比出力）は、地上の定格で数えて100〜300 W/kgの幅で振りました。2026年12月には、フランスの研究機関CEA-INESが**1 m²あたり1 kg**のヘテロ接合パネルを発表しています（TaiyangNews）。効率を22%と置くと1 m²で約220 W（地上の定格）なので、パネル単体で200 W/kg超です（筆者の試算）。展開する骨組みや配線を入れると、もっと下がります。

![パネルの打ち上げ費だけで電気1 MWhいくらか](/images/space-solar-ai/panel-launch.png)

| 打ち上げ費用 | 100 W/kg | 200 W/kg | 300 W/kg |
|---|---|---|---|
| $3,600/kg（いまのFalcon 9、Googleの論文の値） | $701/MWh | $351/MWh | $234/MWh |
| $1,500/kg | $292/MWh | $146/MWh | $97/MWh |
| $500/kg | $97/MWh | $49/MWh | $32/MWh |
| $200/kg（Googleの見込み） | $39/MWh | $19/MWh | $13/MWh |

（筆者の試算。打ち上げ費だけで、パネルの製造費は含まない）

地上の太陽光の発電単価（設備費も含めて、電気1 MWhを作るのにかかる費用）は、補助金なしで$40〜98/MWhです（投資銀行Lazardの2026年版、Utility Dive報道）。これは蓄電なしの昼間だけの電気なので、24時間動かすデータセンター向けに比べるなら、地上側はもっと高くなります。

- **いまのFalcon 9（約$3,600/kg）では、まったく勝負になりません**
- **$200/kgになると、パネルの打ち上げ費は地上の太陽光の発電単価を下回ります**

Googleの論文は、SpaceXの打ち上げ実績から「打ち上げ量が2倍になるごとに約20%安くなる」学習曲線を引き、2030年代半ばに約$200/kgになりうると見積もっています。なお、Starshipはまだ商業価格を出していません。

:::message
**ここが面白いところ**
パネルの打ち上げ費は、**W/kgに反比例**します。パネルが2倍軽くなれば、打ち上げ費用が半分になったのと同じです。地上の太陽光では「重さ」はほぼどうでもいい指標ですが、宇宙では最重要の指標になります。地上用のパネルはガラスが重さの大半です。マスク氏は、宇宙用は雨風に耐えるためのガラスや補強がそれほど要らないので安く作れる、と説明しています（Fortuneの記者の要約）。
:::

## 計算3：計算1 kWを置くのに、何kg打ち上げるか

パネルだけなら勝ち目が見えてきました。でも、実際に打ち上げるのはパネルだけではありません。1本目の記事で計算したラジエータ、GPUそのもの、日影の間の電池、骨組みや姿勢制御も一緒です。

SpaceXの公式値は**70 kW/トン**、つまり計算1 kWあたり**14.3 kg**です。FCCの申請では100 kW/トン（10 kg/kW）と書いています。これが現実的か、部品ごとに積み上げてみます。

| 部品 | 控えめ | 楽観 | 考え方（すべて筆者の仮定） |
|---|---|---|---|
| 太陽電池 | 150 W/kg | 300 W/kg | 地上の定格で数えた値。電源効率90%で、宇宙で1.11 kW要る。日影の間に使った電気を日なたで電池に戻す分、さらに29%大きくする |
| ラジエータ | 40°C、5 kg/m² | 60°C、3 kg/m² | 両面から放射。1本目の記事の式 |
| 計算機 | 5 kg/kW | 4 kg/kW | 地上のラックから筐体や冷却ファンを省いた重さ |
| 電池 | 200 Wh/kg、容量の40%だけ使う | 200 Wh/kg、80%使う | 最長約21分の影をしのぐ。何千回も充放電するので、容量の一部しか使わない |
| 構造・姿勢制御・推進 | 上の合計の15% | 10% | 普通の衛星より小さめ（楽観寄り） |

![計算1 kWあたりに打ち上げる重さ](/images/space-solar-ai/mass-budget.png)

| | 合計 | kW/トン |
|---|---|---|
| 控えめ | 27.5 kg/kW | 36 |
| 楽観 | 14.5 kg/kW | 69 |
| SpaceX公式 | 14.3 kg/kW | 70 |
| FCC申請 | 10 kg/kW | 100 |

（筆者の試算）

**70 kW/トンは、筆者の楽観の側でやっと並ぶ数字**です。軽いパネル、熱いラジエータ（60°C）、軽い計算機、深く使える電池が全部そろって、ようやく同じくらいになります。日影の季節だけ計算を絞れば、電池と充電の分は軽くできます。FCC申請の100 kW/トンは、この積み上げではまだ届きません。5年分の劣化を見込んでパネルを大きめに積む分や、空気抵抗に逆らう推進剤を厚めに見ると、さらに重くなります。

控えめの側で重いのは、太陽電池とラジエータと電池です。どれも「計算1 kWあたり何kWの電気を作り、何kWの熱を捨てるか」で決まります。

## パワエレ目線：効率1%は、宇宙では「打ち上げ回数」になる

太陽電池の出力は、GPUのコアに届くまでに何段も電圧を変えます（DC-DCコンバータという、直流の電圧を変える電源回路を使います）。1本目の記事で書いたとおり、ISSは太陽電池の約160 Vを124.5 Vに変えて配っていて、GPUのコアは1 V前後で動きます。

この電源の効率 $\eta$ は、太陽電池とラジエータの**両方**に効きます。

- 太陽電池は $1/\eta$ 倍の出力が要る
- 損失はすべて熱になるので、ラジエータも $1/\eta$ 倍の熱を捨てる
- 日影の間の電池も、骨組みも、それに合わせて大きくなる

控えめの見積もりで計算すると、効率90%が89%に下がるだけで**計算1 kWあたり約0.24 kg**重くなります（筆者の試算）。

1 GWなら**約240トン**、Starship（SpaceXの資料では1回100トン）で約2.4回分です。地上なら効率1%は電気代の話ですが、宇宙では**打ち上げ回数**の話になります。マスク氏の言う年100 GWなら、効率1%で年約240回分です。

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

- 発電単価：ガス火力（コンバインドサイクル。ガスタービンの排熱で蒸気タービンも回す、効率の高い方式）$51〜129/MWh、原子力$175〜255/MWh（Lazard 2026年版。発電所での値で、送電の費用は入っていない）
- PUE（冷却などの上乗せ）：1.2（筆者の仮定。Googleの論文は1.09〜1.4の幅）
- 建屋・電気設備・冷却：$12,500/kW、寿命15年（SemiAnalysisの試算の総額から筆者が割り算）
- 資本回収係数：資金コスト（お金を借りたり出資を受けたりする費用。年率）10%で、15年なら0.131、5年なら0.264。設備費を毎年いくらずつ回収するかの係数です。宇宙も地上も10%で比べます。SemiAnalysisは、宇宙は15%から始まり10年ほどで地上並み（10.3%）に下がると置いています

**宇宙**では、衛星が「発電所＋建屋＋冷却」を全部兼ねます。

$$
\text{宇宙} = \left(\text{全重量}\times\text{打ち上げ費用}+\text{計算機を除いた重量}\times\text{衛星の製造費}\right)\times\text{資本回収係数（5年）}
$$

重さはSpaceX公式の14.3 kg/kWで、そのうち計算機を5 kg/kWと置きました（筆者の仮定）。チップの値段は地上と同じとして外しているので、製造費は計算機を除いた部分にだけかけます。衛星の製造費は、いまの衛星で1 kgあたり約$1,000だと指摘されています（TechCrunchが紹介した、宇宙データセンターの費用計算ツールを作ったAndrew McCalip氏の発言）。

宇宙側には、地上局、通信、保険、運用、使い終わった衛星を落とす費用が入っていません。地上側には送電の費用が入っていません。

![チップ以外の費用と打ち上げ費用](/images/space-solar-ai/breakeven.png)

| | 1 kW・1年あたり |
|---|---|
| 地上・ガス火力＋建屋 | $2,180〜3,000 |
| 地上・原子力＋建屋 | $3,480〜4,320 |
| 宇宙・製造$1,000/kg、打ち上げ$3,600/kg | $16,000 |
| 宇宙・製造$1,000/kg、打ち上げ$200/kg | $3,200 |
| 宇宙・製造$300/kg、打ち上げ$200/kg | **$1,490** |
| 宇宙・製造$300/kg、打ち上げ$100/kg | **$1,110** |

（筆者の試算）

グラフで見えるのは次の2つです。

1. **打ち上げが$200/kgまで下がっても、衛星の製造費が$1,000/kgのままでは、ガス火力の高いほうの端（$3,000）にもわずかに届きません**（$3,200）。打ち上げをタダにしても約$2,450/kW・年が残ります（筆者の試算）
2. **製造費が$300/kgまで下がると、打ち上げ$200/kgでガス火力より安くなります**

勝てる条件を逆算すると、**打ち上げ$200/kgのとき、製造費が1 kgあたり約$580〜920以下**ならガス火力＋建屋と並びます（筆者の試算）。打ち上げを$200まで下げる話はよく出てきますが、勝負を決めるのは**衛星の作り賃**のほうです。SpaceXがテキサス州バストロップに衛星の工場（Gigasat Factory）を建てて何千機も作ると言っているのは、ここを下げるためだと筆者は見ています（筆者の見立て）。

## 隠れた費用：放射線で壊れるチップの予備

ここまでは「チップは同じだから外す」としてきました。でも宇宙では、同じチップが同じようには働きません。

宇宙では放射線でチップが壊れたり、計算を間違えたりします。地上なら壊れたサーバを人が交換しますが、宇宙では交換できません。SemiAnalysisの試算は、宇宙のクラスタに**20%の予備**を置いています（地上は最大5%）。さらに、放射線で一時的に調子を崩す分を差し引いて、使える計算を95%と見ています。

チップとサーバの費用は1 kWあたり約$32,300です（SemiAnalysisの試算の総額から筆者が割り算）。地上との差の15%を5年で回収すると、**1 kW・1年あたり約$1,280**です（筆者の試算）。

予備を入れて地上と並ぶとき、衛星そのものに使える費用は1 kW・1年あたり$900〜1,700です。予備の$1,280はそれと同じくらいの大きさです。

| ガス火力＋建屋に並ぶための製造費 | 打ち上げ$200/kg | 打ち上げ$100/kg |
|---|---|---|
| 予備の上乗せなし | $580〜920/kg以下 | $740〜1,070/kg以下 |
| 予備の上乗せ15% | **$60〜400/kg以下** | $210〜550/kg以下 |

（筆者の試算。SemiAnalysisの初期値に合わせて宇宙側だけ資金コストを15%にし、地上は10%のままにすると、予備なし・打ち上げ$200/kgの条件は$480〜780/kg以下に下がります）

予備を入れると、勝てる条件は一気に厳しくなります。打ち上げ$200/kgなら、製造費をいまの$1,000/kgから$60〜400/kgまで下げる必要があります。**勝ち負けの境目の近くでは、チップの予備が衛星そのものと同じくらいの費用になる**、というのが筆者の計算の結論です。

:::message
**AIエンジニアがつまずくところ**
GPUの値段は、データセンターの費用のなかでいちばん大きい部分です。コンサルティング会社のBCGは、宇宙データセンターの20年間の総費用のおおむね半分がGPUだとしています。だから「電気がタダ」になっても、チップが1割でも余計に要れば、その節約は簡単に消えます。宇宙データセンターの論点は、電気より先にチップの信頼性です。Googleが論文のかなりの紙面をTPUの放射線試験に使っているのは、そのためです。
:::

## 外部の試算と比べる

筆者の計算は粗いので、ほかの試算と並べます。

| 試算 | 日付 | 結論 |
|---|---|---|
| Google（Suncatcher論文） | 2025年11月 | $200/kgなら、打ち上げ分の電力単価$810/kW・年は地上の電気代$570〜3,000/kW・年と同じくらい |
| SemiAnalysis | 2026年6月3日 | 2026年は宇宙が4倍超高い。基本ケースでも2030年代前半には約3割高まで縮み、2040年ごろ並ぶ。マスク氏寄りのケースでは2030年代前半にほぼ並ぶ |
| BCG | 2026年8月 | いまは2.5〜3倍高い。今後10年で約1.5倍まで縮むが、なくならない。冷却と軌道上の保守が主なネックで、冷却が実用になるのは5〜10年後 |
| McCalip氏の計算機（TechCrunch） | 2026年2月11日 | 1 GWの軌道データセンターは約424億ドルで、地上の約3倍 |

どの試算も、**「物理では宇宙が有利、でもいまは数倍高い」**という点でそろっています。分かれているのは、差がいつ、どこまで縮むかです。筆者の計算も同じ形で、「電気と建屋の勝負なら2030年代に勝ち目がある、チップの予備まで入れたデータセンターの勝負はもっと先」となりました。

## それでもSpaceXが急ぐ理由：安さより「待ち時間」

ここまで「1 kWあたりいくらか」で比べてきました。でも、マスク氏の主張をよく読むと、安さだけの話ではありません。2月のポッドキャストでは、電力会社が発電所を十分な速さで建てられないこと、ガスタービンや風車の製造が詰まっていることを理由に挙げています（Fortune）。

地上の状況を数字で見ると、確かに詰まっています。

- コンバインドサイクルのガス火力の建設費は、2023年の$1,500/kW未満から2025年に$2,157/kWへ上がった（BloombergNEF、TechCrunch報道）
- ガスタービンの価格は2019年から2027年末までに195%上がり、$600/kWに達する見込み（Wood Mackenzie、Utility Dive報道）
- タービンの順番待ちは2030年代前半まで延びている（TechCrunch報道）

AIの会社にとっては、1 kWあたりの値段が2倍でも、**3年早く計算機が動く**ほうが価値がある場合があります。宇宙なら、打ち上げの順番さえ取れれば、送電線の接続待ちも、地元の反対もありません。SpaceXの本当の勝ち筋は「安い電気」より「待たなくていい電気」だと筆者は見ています（筆者の見立て）。

## 需要の何割をまかなえるか

ここまでは「1 kWあたりいくらか」の比べ方でした。もう一つの物差しが、データセンターの需要に対して、宇宙がどれだけ埋められるかです。

[前の記事「AIデータセンターは発電所を何基食べるのか」](https://zenn.dev/ziyun510/articles/ai-datacenter-power-countries)では、IEA（国際エネルギー機関）の見通しで、世界のデータセンターの電力が2024年の約415 TWhから2030年に約945 TWhになり、年に530 TWh増えると書きました。1年を通して平らにならすと約60.5 GWです。

これを宇宙で埋めると、どれくらいの打ち上げになるかを数えます。前提はAI1の公式値（1機で平均120 kW、70 kW/トン）、Starshipは1回100トン、衛星の寿命は5年です。70 kW/トンが平均とピーク（150 kW）のどちらで割った値かは公表されていないので、平均の120 kWに当てはめました。ピーク基準なら打ち上げは約25%増え、宇宙にさらに不利になります。

| 場合 | 宇宙に置ける計算 | 増分（約60.5 GW）に対して |
|---|---|---|
| 増分を全部宇宙で | AI1 約50万機、約86万トン、Starship 約8,600回 | 100% |
| 1日1回打ち上げ、1年 | 約2.6 GW（年に約22 TWh、1 GWの火力 約3基ぶん） | 約4% |
| 1日1回をずっと続ける | 約12.8 GWで頭打ち（年に約112 TWh） | 約21% |
| マスク氏の年100 GW | 約7か月で約60.5 GW | 100% |

（筆者の試算。火力は1 GW・設備利用率80%で、前の記事と同じ数え方）

1日1回のペースでは、何年続けても増分の約2割で頭打ちです。衛星は5年で入れ替わるので、5年たつと打ち上げはすべて、寿命が来た衛星の入れ替えに回るからです。増分を埋めるには年100 GW級のペースが要ります。それがどれほどの打ち上げかは、次の節で数えます。

AI1の量産は早ければ2027年後半からです。そこから1日1回で始めても、2030年までの約3年で置けるのは約7.7 GW、増分の約13%です。2030年までの電力不足を宇宙が救うのは難しく、量で効くとしても2030年代の後半以降だと見ています（筆者の見立て）。費用で地上に並びうる時期より、量で効く時期のほうが後になります。

なお、IEAの値は冷却なども含むデータセンター全体の電力で、AI1の120 kWは計算機の電力です。地上の冷却などの上乗せを1.2倍とすると、計算機の分は約50 GWなので、要る衛星は2割弱減ります。IEAの値にはAI以外のサーバや記憶装置、ネットワークも入っています。どちらも結論は変わりません。

## 規模の算数：年100 GWは、どれくらいの打ち上げか

マスク氏の言う「年100 GW」を、打ち上げ回数に直します。

| 前提 | 年に打ち上げる重さ | Starship（1回100トン、Wccftechが載せたSpaceXの資料）の回数 | 何分に1回 |
|---|---|---|---|
| 70 kW/トン（AI1の公式値） | 143万トン | 約14,300回 | 約37分 |
| 100 kW/トン（FCC申請） | 100万トン | 約10,000回 | 約53分 |

（筆者の試算）

FCC申請の100 kW/トンなら、マスク氏の言う「年1万回」とちょうど合います。数字は内部でつじつまが合っているわけです。ただし、2026年9月に初めて軌道に届き、12月までに軌道へ行ったのが3回のロケットを、**1時間に1回**飛ばす計算です。12月には初めて機体を丸ごと回収できたので、繰り返し使う道筋は見えてきました。

さらに寿命が効きます。衛星が5年で入れ替わるなら、500 GWの艦隊を保つだけで、毎年100 GWを打ち上げ続ける必要があります。地上の発電所は一般に数十年動くので、ここは宇宙の大きな不利です。

## 電気を地上に送るのは、なぜ負け筋か

最後に、「宇宙で作った電気を地上に送れば、データセンターごと上げなくていいのでは」という疑問に答えます。

電気をマイクロ波で送ると、ビームは回折（波が広がって進む性質）で広がります。地上で受ける円の直径は、ざっくり次の式です。

$$
D_{\text{受信}} \approx 2.44\,\frac{\lambda\, h}{D_{\text{送信}}}
$$

5.8 GHz（波長5.2 cm）で計算すると、こうなります（筆者の試算）。

| 軌道 | 送信アンテナ100 m | 送信アンテナ1 km |
|---|---|---|
| 低軌道600 km | 受信円 約0.8 km | 約80 m（注） |
| 静止軌道（約36,000 km） | 約45 km | 約4.5 km（注） |

（注）この式は、電波が遠くで広がるときの目安です。送信アンテナが1 kmなら、2×直径²÷波長（約3.9万 km）より手前は「近くの電波の領域」なので、600 kmでも静止軌道でも、送信側が地上の一点に焦点を合わせ続けたときにだけ、この大きさになります。

低軌道なら受信円は小さくて済みますが、衛星は約97分で地球を1周するので、同じ場所の上にいるのは数分だけです。ずっと同じ場所に送るなら静止軌道ですが、それには直径1 kmのアンテナと4.5 kmの受信アンテナが要ります。

しかも、直流→マイクロ波→ビーム集光→大気→整流（受信アンテナ「レクテナ」で電波を直流に戻す）と変換が続きます。すべて楽観的に置いても全体の効率は**約60%**です（筆者の仮定。80%×90%×98%×85%）。宇宙で稼いだ「約8倍」のかなりの部分を、送るだけで失います。

一方、計算結果を送るのは軽いものです。AIの推論が返すのは文字（トークン）なので、1 kWぶんのGPUが出す答えは、1秒あたり数十〜100キロビットです（筆者の粗い試算。SemiAnalysisの宇宙の値「10億トークンあたり約590ドル」「GPU1時間あたり約11ドル」から、GPU1基で毎秒約5,100トークン。SemiAnalysisの例の「GPU16基で30.5 kW」で割ると1 kWで約2,700トークン。1トークンを17〜32ビットとして46〜86キロビット）。**電気を運ぶな、ビットを運べ**。SpaceXが「その場で計算して、Starlinkで結果だけ送る」形を選んだのは、物理的に筋が通っています。

:::message
**AIエンジニアがつまずくところ**
推論は出力が軽いので宇宙向きですが、学習は違います。学習データを大量に送り込み、何千枚ものGPUの間で重みを高速にやり取りする必要があります。衛星どうしのレーザー通信で、地上のデータセンター内の配線並みの帯域を出せるかは、まだ大きな宿題です。BCGも、遅れを気にしない推論が2030年にはAIデータセンター市場の40〜45%を占めると見ていて、宇宙が狙うのはまずそこだと筆者は見ています（筆者の見立て）。
:::

## まとめ

- **物理は宇宙の味方**。明け方夕方の太陽同期軌道なら、同じ1 kWのパネルが日本の地上の約8倍の電気を作り、影も年に3か月ほどしかない
- **パネルだけなら、打ち上げ$200/kgで地上の太陽光に並ぶ**。宇宙ではパネルの「W/kg」が最重要の指標になる
- **SpaceX公式の70 kW/トンは、楽観的な積み上げでやっと並ぶ**（筆者の試算）
- **衛星まるごとで比べると、打ち上げより「衛星の作り賃」が勝負**。打ち上げ$200/kgなら、製造費が1 kgあたり約$580〜920以下でガス火力と並ぶ
- **放射線に備えるチップの予備（地上より15%多め）を入れると、製造費は$60〜400/kgまで下げる必要がある**。境目の近くでは、チップの予備が衛星と同じくらいの費用になる
- SpaceXの本当の勝ち筋は、安さより**発電所の順番待ちがないこと**だと筆者は見ている
- **2030年までの需要の増分（年に530 TWh、平らにならして約60 GW）に対しては、1日1回の打ち上げでも約2割で頭打ち**。量で効くとしても2030年代後半以降（筆者の見立て）
- 電気を地上に送るのは負け筋で、**計算結果（ビット）を送る**のが正解

「宇宙で発電すれば勝てるのか」への答えは、**電気と建屋としては2030年代に勝ち目がある。データセンターとしては、まだ遠い**、です（筆者の見立て）。そして、どちらの勝負でも、効率1%が打ち上げ回数に直結する、パワエレの腕の見せどころがあります。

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
MU = 398600.4418      # 地球の重力定数 [km³/s²]
J2 = 1.08263e-3       # 地球の扁平の係数
HOURS = 8760.0        # 1年の時間 [h]
H_KM = 600.0          # 軌道の高さ [km]（仮定）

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


def dawn_dusk_sso_year(h_km, n_steps=3650):
    """明け方夕方の太陽同期軌道で、1年のβ角を追って日影を数える"""
    r = R_E + h_km
    n = math.sqrt(MU / r**3)                          # 平均角速度 [rad/s]
    node_rate = 2 * math.pi / (365.2422 * 86400)      # 太陽に合わせて軌道面が回る速さ
    inc = math.acos(-node_rate / (1.5 * n * J2 * (R_E / r) ** 2))
    eps = math.radians(23.44)                          # 地軸の傾き
    fr = []
    for k in range(n_steps):
        lam = 2 * math.pi * k / n_steps                # 太陽の黄経
        s = (math.cos(lam), math.cos(eps) * math.sin(lam), math.sin(eps) * math.sin(lam))
        node = math.atan2(s[1], s[0]) + math.pi / 2    # 軌道面は太陽から90°ずれた向き
        nv = (math.sin(inc) * math.sin(node), -math.sin(inc) * math.cos(node), math.cos(inc))
        beta = math.degrees(math.asin(sum(a * b for a, b in zip(nv, s))))
        fr.append(eclipse_fraction(h_km, beta))
    period_min = 2 * math.pi / n / 60
    return dict(inc_deg=math.degrees(inc), period_min=period_min,
                avg=sum(fr) / n_steps,
                days=sum(1 for f in fr if f > 0) / n_steps * 365.24,
                max_min=max(fr) * period_min)


# 温度（宇宙のパネルは熱くなる）、光の色の違い（地上の定格はAM1.5、宇宙はAM0）、
# 向きのずれをまとめた目減り（仮定）。5年間の放射線による劣化は入れていない
SPACE_DERATE = 0.90
SSO = dawn_dusk_sso_year(H_KM)

CASES = {
    # 名前: 1年平均で「定格の何倍の時間」出るか（＝設備利用率）
    "宇宙・明け方夕方の太陽同期軌道": (S_SUN / 1000) * (1 - SSO["avg"]) * SPACE_DERATE,
    "宇宙・普通の低軌道（β=0°の最悪）": (S_SUN / 1000) * (1 - eclipse_fraction(H_KM, 0)) * SPACE_DERATE,
    # 地上は交流出力を基準にした一般的な値（仮定）。パネル定格（直流）基準なら1〜2割下がる
    "地上・米国の砂漠（追尾式）": 0.27,
    "地上・米国の平均": 0.24,
    "地上・日本の平均": 0.14,
}

print("== 1. 1 kWのパネルが1年で作る電力量 ==")
print(f"太陽同期軌道（高度{H_KM:.0f} km）: 傾き{SSO['inc_deg']:.1f}°, 1周{SSO['period_min']:.1f}分, "
      f"日影があるのは年{SSO['days']:.0f}日, 最長{SSO['max_min']:.1f}分, 年平均{SSO['avg']:.1%}")
print(f"高度600 km、β=0°の日影の割合: {eclipse_fraction(H_KM, 0):.1%}")
print(f"高度600 km、β=60°の日影の割合: {eclipse_fraction(H_KM, 60):.1%}")
base = CASES["地上・日本の平均"]
for name, cf in CASES.items():
    print(f"{name:22s} 利用率換算 {cf:5.2f}  {cf * HOURS / 1000:5.2f} MWh/年  日本の{cf / base:4.1f}倍")

# 米国の24%はパワーコンディショナ（交流）の定格で割った値。パネルは平均1.25倍積む（EIA、2016年末）
ILR = 1.25
us_dc = CASES["地上・米国の平均"] / ILR
sso = CASES["宇宙・明け方夕方の太陽同期軌道"]
print(f"米国をパネル定格で割ると {us_dc:.3f} → 宇宙との差 {sso / CASES['地上・米国の平均']:.1f}倍 → {sso / us_dc:.1f}倍"
      f"（宇宙側に変換損失5%を入れても {sso * 0.95 / us_dc:.1f}倍）")

# ---------------------------------------------------------------
# 2. パネルだけの勝負：1 kgのパネルを打ち上げる費用を、
#    そのパネルが一生で作る電気で割る
# ---------------------------------------------------------------
LIFE = 5.0            # 衛星の寿命 [年]（GoogleとSemiAnalysisが置く値）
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
print("（地上の太陽光の発電単価は $40〜98/MWh：Lazard 2026。蓄電なしの昼間だけの値）")

# ---------------------------------------------------------------
# 3. 重さの予算：計算1 kWあたり、何kgを打ち上げるか
#    SpaceX公式は 70 kW/トン ＝ 14.3 kg/kW
# ---------------------------------------------------------------
SIGMA = 5.670374419e-8
EPS = 0.90
Q_EARTH = 0.90 * 0.25 * 237.0   # 縦置き板の片面が受ける地球赤外 [W/m²]（1本目の記事）


def rad_area_per_kw(T_c, heat_kw):
    """両面放射のラジエータで heat_kw を捨てる片面面積 [m²]"""
    T = T_c + 273.15
    return heat_kw * 1000 / (2 * (EPS * SIGMA * T**4 - Q_EARTH))


ETA_POWER = 0.90       # 太陽電池からチップまでの電源効率（仮定）
ECLIPSE_MIN = SSO["max_min"]   # 日影の最長 [分]
BATT_WH_PER_KG = 200   # 電池パックの重さあたりエネルギー（仮定）
BATT_EFF = 0.95        # 電池の充放電の効率（仮定）
# 日影の間に使った電気を、残りの日なたの時間で電池に戻す分だけ、パネルを大きくする
RECHARGE = ECLIPSE_MIN / (SSO["period_min"] - ECLIPSE_MIN) / BATT_EFF


def mass_budget(array_w_per_kg, rad_T_c, rad_kg_per_m2, compute_kg_per_kw,
                dod, overhead, eta=ETA_POWER):
    p_need_kw = 1.0 / eta                         # 計算1 kWに要る、宇宙での太陽電池出力
    rated_kw = p_need_kw * (1 + RECHARGE) / (S_SUN / 1000 * SPACE_DERATE)   # 充電分も含め、地上の定格に直すと何kWぶんか
    heat_kw = p_need_kw                           # 入れた電力はほぼ全部熱になる
    m = {
        "太陽電池": rated_kw * 1000 / array_w_per_kg,
        "ラジエータ": rad_area_per_kw(rad_T_c, heat_kw) * rad_kg_per_m2,
        "計算機": compute_kg_per_kw,
        # 何千回も充放電するので、容量の一部（放電の深さ dod）しか使わない
        "電池（日影用）": p_need_kw * 1000 * ECLIPSE_MIN / 60 / BATT_WH_PER_KG / dod,
    }
    m["構造・姿勢制御・推進"] = sum(m.values()) * overhead
    return m


BUDGETS = {
    # すべて筆者の仮定。構造などの上乗せは普通の衛星より小さめ（楽観寄り）
    "控えめ": dict(array_w_per_kg=150, rad_T_c=40, rad_kg_per_m2=5,
                compute_kg_per_kw=5, dod=0.4, overhead=0.15),
    "楽観": dict(array_w_per_kg=300, rad_T_c=60, rad_kg_per_m2=3,
               compute_kg_per_kw=4, dod=0.8, overhead=0.10),
}

print("\n== 3. 計算1 kWあたりの重さ ==")
for name, kw in BUDGETS.items():
    m = mass_budget(**kw)
    tot = sum(m.values())
    parts = ", ".join(f"{k} {v:.1f}" for k, v in m.items())
    print(f"{name}: 合計 {tot:5.1f} kg/kW（{1000 / tot:4.0f} kW/トン）  内訳 {parts}")
print(f"日影のあとの充電のためにパネルを {RECHARGE:.0%} 大きくしている")
print("SpaceX公式: 14.3 kg/kW（70 kW/トン）、FCC申請: 10 kg/kW（100 kW/トン）")

# 電源効率1%で、重さはどれだけ変わるか（控えめの前提で、構造の上乗せも含む）
d_eta = (sum(mass_budget(**BUDGETS["控えめ"], eta=0.89).values())
         - sum(mass_budget(**BUDGETS["控えめ"], eta=0.90).values()))
print(f"効率90%→89%で +{d_eta:.2f} kg/kW → 1 GWで {d_eta * 1e6 / 1000:.0f} トン")

# ---------------------------------------------------------------
# 4. お金の勝負：チップ以外の「電気＋建物＋冷却」を、1 kW・1年あたりで比べる
#    地上：電気代（発電単価×8.76 MWh×PUE）＋データセンター建屋
#    宇宙：打ち上げ費は衛星の全重量に、製造費は計算機を除いた重量にかけ、寿命5年で回収
#    （チップそのものの値段は、地上でも宇宙でも同じなので外す）
# ---------------------------------------------------------------
RATE = 0.10                     # 資金コスト（WACC）。仮定。地上・宇宙とも同じ値を使う
#                                 SemiAnalysisは地上10.3%、宇宙は15%から始まり下がっていく前提


def crf(rate, years):
    """設備費を毎年いくら回収するか（資本回収係数）"""
    return rate * (1 + rate) ** years / ((1 + rate) ** years - 1)


PUE = 1.2                       # 地上の冷却などの上乗せ（仮定。Googleは1.09〜1.4の幅）
SHELL_USD_PER_KW = 12_500       # 地上の建屋・電気設備・冷却 [$/kW]（SemiAnalysisの総額から筆者が割り算）
SHELL_LIFE = 15                 # 地上の建屋の寿命 [年]（SemiAnalysis）
GPU_USD_PER_KW = 32_300         # チップ・サーバ [$/kW]（同上、筆者の割り算）
SPARE = 0.15                    # 予備チップの上乗せ。宇宙20%から地上の予備5%を引いた分（SemiAnalysisの前提）
KG_PER_KW = 1000 / 70           # SpaceX公式の70 kW/トン
KG_COMPUTE = 5.0                # そのうち計算機の重さ [kg/kW]（仮定）

GROUND_LCOE = {                 # [$/MWh]（Lazard 2026、補助金なし、発電所での値。送電費は含まない）
    "ガス火力（コンバインドサイクル）": (51, 129),
    "原子力": (175, 255),
}


def ground_cost_per_kw_year(lcoe):
    power = lcoe * HOURS / 1000 * PUE
    shell = SHELL_USD_PER_KW * crf(RATE, SHELL_LIFE)
    return power + shell


def space_cost_per_kw_year(launch, build, spare=0.0, rate=RATE):
    sat = (KG_PER_KW * launch + (KG_PER_KW - KG_COMPUTE) * build) * crf(rate, LIFE)
    chips = spare * GPU_USD_PER_KW * crf(rate, LIFE)
    return sat + chips


def max_build(launch, ground, spare=0.0, rate=RATE):
    """地上の費用 ground に並ぶための、製造費の上限 [$/kg]"""
    c = crf(rate, LIFE)
    return (ground - spare * GPU_USD_PER_KW * c - KG_PER_KW * launch * c) / ((KG_PER_KW - KG_COMPUTE) * c)


print("\n== 4. 1 kW・1年あたりのチップ以外の費用 ==")
print(f"資本回収係数 5年 {crf(RATE, 5):.3f} / 15年 {crf(RATE, 15):.3f}")
for name, (lo, hi) in GROUND_LCOE.items():
    print(f"地上 {name:18s}: ${ground_cost_per_kw_year(lo):6.0f}〜${ground_cost_per_kw_year(hi):6.0f}")
for build in (1000, 500, 300):
    for L in (3600, 1500, 500, 200, 100, 0):
        a = space_cost_per_kw_year(L, build)
        b = space_cost_per_kw_year(L, build, spare=SPARE)
        print(f"宇宙 製造${build:4d}/kg 打ち上げ${L:4d}/kg: ${a:6.0f}（予備チップ込み ${b:6.0f}）")
print(f"予備チップ{SPARE:.0%}の費用: ${SPARE * GPU_USD_PER_KW * crf(RATE, LIFE):.0f}/kW・年")

print("\n-- ガス火力＋建屋に並ぶための、製造費の上限 [$/kg] --")
g = [ground_cost_per_kw_year(x) for x in GROUND_LCOE["ガス火力（コンバインドサイクル）"]]
for L in (200, 100):
    for spare in (0.0, SPARE):
        lo, hi = (max(0, max_build(L, x, spare)) for x in g)
        print(f"打ち上げ${L}/kg 予備{spare:.0%}: 製造 ≤ ${lo:4.0f}〜${hi:4.0f}/kg")
lo, hi = (max_build(200, x, 0.0, rate=0.15) for x in g)
print(f"（参考）宇宙側だけ資金コスト15%（地上は10%のまま）、打ち上げ$200/kg、予備なし: 製造 ≤ ${lo:4.0f}〜${hi:4.0f}/kg")

# ---------------------------------------------------------------
# 5. 需要の何割をまかなえるか：2030年までの世界のデータセンターの増分と比べる
#    IEA：2024年 約415 TWh → 2030年 約945 TWh（電力問題の回と同じ値）
#    IEAの値は冷却なども含む全体の電力。衛星の120 kWは計算機の電力なので、範囲は少し違う
# ---------------------------------------------------------------
DEMAND_ADD_TWH = 945 - 415                     # 年に530 TWh増える
demand_gw = DEMAND_ADD_TWH * 1e3 / HOURS       # 平らにならした電力 [GW]
SAT_KW = 120                                   # AI1 1機の平均計算電力（SpaceX公式）
T_PER_FLIGHT = 100                             # Starship 1回の打ち上げ量 [トン]（SpaceXの資料）
KW_PER_T = 70                                  # SpaceX公式
PLANT_TWH = 1.0 * HOURS * 0.80 / 1e3           # 1 GWの火力を設備利用率80%で（電力問題の回と同じ）

print("\n== 5. 需要の増分と比べる ==")
tons = demand_gw * 1e6 / KW_PER_T
print(f"増分 {DEMAND_ADD_TWH} TWh/年 = 平均 {demand_gw:.1f} GW（地上PUE 1.2で割ると計算機の分は {demand_gw / PUE:.1f} GW）")
print(f"全部宇宙で: AI1 {demand_gw * 1e6 / SAT_KW:,.0f} 機, {tons:,.0f} トン, Starship {tons / T_PER_FLIGHT:,.0f} 回")
gw_per_year = 365 * T_PER_FLIGHT * KW_PER_T / 1e6
cap = gw_per_year * LIFE                        # 寿命5年で入れ替わるので、ここで頭打ち
print(f"1日1回: 年 {gw_per_year:.2f} GW = 年に {gw_per_year * HOURS / 1e3:.1f} TWh"
      f"（火力 {gw_per_year * HOURS / 1e3 / PLANT_TWH:.1f} 基ぶん、増分の {gw_per_year / demand_gw:.1%}）")
print(f"1日1回を続けると {cap:.1f} GW で頭打ち = 年に {cap * HOURS / 1e3:.0f} TWh（増分の {cap / demand_gw:.0%}）")
print(f"年100 GWなら {demand_gw / 100 * 12:.1f} か月で増分に届く")
print(f"2027年後半から1日1回で2030年まで（約3年）: {gw_per_year * 3:.1f} GW（増分の {gw_per_year * 3 / demand_gw:.0%}）")

# ---------------------------------------------------------------
# 6. 規模：100 GW/年を打ち上げるには
# ---------------------------------------------------------------
print("\n== 6. 100 GW/年の打ち上げ ==")
for kw_per_t in (70, 100):
    tons = 100e9 / (kw_per_t * 1000)          # [W] ÷ [W/トン]
    flights = tons / 100        # Starship 1回100トン（Wccftechが載せたSpaceXの資料）
    print(f"{kw_per_t} kW/トン: {tons / 1e6:.2f} 百万トン/年 → Starship {flights:,.0f} 回/年"
          f"（{HOURS * 60 / flights:.0f} 分に1回）")
print("寿命5年なら、500 GWの艦隊を保つだけで毎年100 GWの入れ替えが要る")

# ---------------------------------------------------------------
# 7. 電気を地上に送る場合：マイクロ波の広がり
#    受信側の円の直径 ≈ 2.44 λ h / D（遠くで広がるときの回折の目安、筆者の簡易式）
# ---------------------------------------------------------------
print("\n== 7. 電気をマイクロ波で地上に送るとき ==")
lam = 3e8 / 5.8e9
for h_km, label in ((600, "低軌道600 km"), (35786, "静止軌道")):
    for D in (100, 1000):
        spot = 2.44 * lam * h_km * 1000 / D
        far = 2 * D**2 / lam / 1000     # これより近いと「近くの電波の領域」（フラウンホーファー距離 2D²/λ）
        print(f"{label:10s} 送信アンテナ{D:5d} m → 地上の受信円 約{spot / 1000:6.2f} km"
              f"（遠くの領域になる距離の目安 {far:,.0f} km）")
chain = 0.80 * 0.90 * 0.98 * 0.85     # 直流→マイクロ波、ビーム集光、大気、整流（すべて仮定）
print(f"送電の効率（楽観）: {chain:.0%}")

# 計算結果のほうの量：SemiAnalysisの宇宙の値（10億トークンあたり$590、GPU1時間$10.91）から逆算
tok_per_s_gpu = 10.91 / 590 * 1e9 / 3600
tok_per_s_kw = tok_per_s_gpu * 16 / 30.5          # 16 GPUで30.5 kW（SemiAnalysisの例）
for bits in (17, 32):
    print(f"1 kWあたり {tok_per_s_kw:,.0f} トークン/秒 × {bits} bit = {tok_per_s_kw * bits / 1000:.0f} kbit/s")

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
    MB = {k: mass_budget(**v) for k, v in BUDGETS.items()}
    parts = list(MB["控えめ"])
    pcols = [BLUE, ORANGE, AQUA, "#f2a600", GRAY]
    rows = ["控えめ", "楽観"]
    left = [0.0, 0.0]
    for p, c in zip(parts, pcols):
        w = [MB[r][p] for r in rows]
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
    ax.set_title("70 kW/トンは、楽観の側でやっと並ぶ（筆者の試算）", color=TXT, loc="left")
    ax.legend(ncol=5, fontsize=9, frameon=False, loc="upper center",
              bbox_to_anchor=(0.5, -0.18), handlelength=1.2, columnspacing=1.0)
    ax.spines[["top", "right"]].set_visible(False)
    fig.tight_layout()
    fig.savefig(f"{OUT}/mass-budget.png", dpi=160)
    plt.close(fig)

    # 図4：1 kW・1年あたりの費用と打ち上げ費用
    fig, ax = plt.subplots(figsize=(8, 4.8))
    gl = [ground_cost_per_kw_year(x) for x in GROUND_LCOE["ガス火力（コンバインドサイクル）"]]
    nl = [ground_cost_per_kw_year(x) for x in GROUND_LCOE["原子力"]]
    ax.axhspan(*gl, color=GRAY, alpha=0.30, lw=0)
    ax.axhspan(*nl, color=GRAY, alpha=0.15, lw=0)
    ax.text(5500, (gl[0] * gl[1]) ** 0.5, "地上・ガス火力＋建屋", color=TXT, va="center", ha="right", fontsize=10)
    ax.text(5500, (nl[0] * nl[1]) ** 0.5, "地上・原子力＋建屋", color=TXT, va="center", ha="right", fontsize=10)
    Ls = [10 ** (1.7 + i * 0.02) for i in range(100)]
    for build, c in ((1000, ORANGE), (300, BLUE)):
        ys = [space_cost_per_kw_year(L, build) for L in Ls]
        ax.plot(Ls, ys, color=c, lw=2, label=f"宇宙・製造 ${build}/kg")
    ys = [space_cost_per_kw_year(L, 300, spare=SPARE) for L in Ls]
    ax.plot(Ls, ys, color=BLUE, lw=2, ls="--", label="宇宙・製造 $300/kg＋予備チップ15%")
    for L, lab in ((3600, "Falcon 9"), (200, "Google想定")):
        ax.axvline(L, color=GRAY, lw=1, ls=":")
        ax.text(L, 860, lab, color=TXT2, ha="center", va="bottom", fontsize=10,
                bbox=dict(fc="white", ec="none", pad=1))
    ax.legend(loc="upper left", fontsize=10, frameon=False)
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
- [Tom's Hardware, "SpaceX details its AI1 compute satellite," 2026年6月](https://www.tomshardware.com/uk/tech-industry/spacex-details-its-ai1-compute-satellite)
- [Via Satellite, "FCC Approves SpaceX's 1-Million Satellite Orbital Data Center Constellation," 2026年11月25日](https://satellitetoday.com/connectivity/2026/11/25/fcc-approves-spacexs-1-million-satellite-orbital-data-center-constellation)
- [HPCwire, "NVIDIA Launches Vera Rubin NVL72 Space Computing Platform," 2026年12月1日](https://www.hpcwire.com/off-the-wire/nvidia-launches-vera-rubin-nvl72-space-computing-platform/)
- [SpacePolicyOnline, "Starship Flight 16 Lifts Off, Booster Returns for a Catch," 2026年12月21日](https://spacepolicyonline.com/news/starship-flight-16-lifts-off-booster-returns-for-a-catch/)
- [Fox Weather, "SpaceX makes history with first-ever double catch of Starship and Super Heavy booster," 2026年12月](https://www.foxweather.com/earth-space/spacex-makes-history-first-ever-double-catch-starship-super-heavy-booster)
- ["List of Starship launches," Wikipedia](https://en.wikipedia.org/wiki/List_of_Starship_launches)
- [B. Agüera y Arcas et al., "Towards a future space-based, highly scalable AI infrastructure system design," arXiv:2511.19468, 2025](https://arxiv.org/html/2511.19468v1)
- [SemiAnalysis, "To Boldly Go: The Case for Space Datacenters," 2026年6月3日](https://newsletter.semianalysis.com/p/to-boldly-go-the-case-for-space-datacenters)
- [BCG, "Space-Based Data Centers: Cost Outlook," 2026年8月](https://www.bcg.com/publications/2026/space-based-data-centers-cost-outlook)
- [TechCrunch, "Why the economics of orbital AI are so brutal," 2026年2月11日](https://techcrunch.com/2026/02/11/why-the-economics-of-orbital-ai-are-so-brutal)
- [TechCrunch, "Data center demand drives 66% surge in natural gas power plant costs," 2026年4月27日](https://techcrunch.com/2026/04/27/data-center-demand-drives-66-surge-in-natural-gas-power-plant-costs/)
- [Utility Dive, "Renewables remain cheapest, LCOE rising: Lazard," 2026年](https://utilitydive.com/news/renewables-remain-cheapest-lcoe-rising-lazard/825443/)
- [TaiyangNews, "CEA-INES Develops Lightweight HJT Solar Panels For Space," 2026年12月8日](https://taiyangnews.info/technology/cea-ines-develops-lightweight-hjt-solar-panels-for-space)
- [U.S. EIA, "Solar plants typically install more panel capacity relative to their inverter capacity," 2018年3月16日](https://www.eia.gov/todayinenergy/detail.php?id=35372)
- [NASA, "Earth Fact Sheet"](https://nssdc.gsfc.nasa.gov/planetary/factsheet/earthfact.html)
- [1本目：宇宙は寒いのに、GPUは冷えない](https://zenn.dev/ziyun510/articles/83e16eec933053)
