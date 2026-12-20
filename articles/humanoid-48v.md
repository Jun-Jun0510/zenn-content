---
title: "🔋ロボットはなぜ48Vなのか ── 電線と感電と半導体の三つどもえ"
emoji: "🔋"
type: "tech"
topics: ["robotics", "powerelectronics", "battery", "hardware", "python"]
published: true
published_at: 2026-12-22 12:00
---

## はじめに：脚ロボットの電池は、なぜか60 Vの手前で止まる

脚で歩くロボットの電池を、メーカーの仕様表で並べてみます。

- Unitree Go2（4足、小型）: 定格29.6 V、充電の上限33.6 V（[Unitree Go2 Battery](https://www.unitree.com/go2/battery)）
- Unitree G1（人型）: 「13直列」のリチウム電池、9000 mAh（[Unitree G1](https://www.unitree.com/g1)）
- Boston Dynamics Spot（4足）: 最大電圧58.8 V、564 Wh（[Spot Specifications](https://support.bostondynamics.com/articles/Knowledge/Spot-Specifications-49916)）
- Tesla Optimus（2022年の試作機）: 52 V、2.3 kWh（報道。[前回のテスラの記事](https://zenn.dev/ziyun510/articles/c35fd2121dd738)で紹介）
- Unitree H1（人型、大型）: 最大電圧67.2 V、15 Ah（[Unitree H1](https://unitree.com/h1)）

![脚ロボットの電池の満充電電圧](/images/humanoid-48v/robots-voltage.png)
*満充電の電圧。G1は13直列×4.2 Vから、Optimusは14直列と仮定して筆者が計算*

小さい4足は30 V前後。人型と大きい4足は50〜60 V。そして、ほとんどが**60 Vの手前**で止まっています。ひとつだけ、H1が線を越えています。

この「60 Vの手前」が、ロボット業界で言う「48 V系」です。今回は、なぜみんなここに集まるのかを、電線・モータ・感電・半導体・電池の5つの目線で計算します。

前回の[テスラの記事](https://zenn.dev/ziyun510/articles/c35fd2121dd738)では、車の補機を12 Vから48 Vにすると電線の銅が1/16になる話と、直流60 Vが感電の区分の線になっている話をしました。今回はその続きで、**ロボットならではの事情**に踏み込みます。結論を先に書くと、48 Vは「電線の損失がほぼ消える電圧」と「触っても安全とされる電圧」と「安くて性能のいい半導体がそろう電圧」の3つが、ちょうど重なる場所です。

### こんな人におすすめ

- AIやロボットのソフトをやっていて、電源の数字は「なんとなく48 V」で済ませてきた人
- 自作ロボットの電池の直列数やドライバの耐圧を、これから決める人
- ヒューマノイドの部品（電池・半導体・コネクタ・電線）に、商売や技術の機会を探している人
- 「なんで48なの？ 50じゃだめなの？」と、ふと気になった人

読み終わると、次の4つが自分で計算できるようになります。

- 同じ電力を12 V・24 V・48 V・400 Vで送ったとき、どこで何W失うか
- 電池を何直列にすれば60 Vに収まり、ドライバに何Vの半導体が要るか
- 空に近い電池で全力を出したとき、バスが何Vまで下がるか
- 400 Vにしない理由を、数字で説明すること

:::message
数字には出典をつけ、筆者が計算・推測した部分は「筆者の試算」「筆者の仮定」「筆者の見立て」と書き分けています。計算コードは記事の最後に全部載せています。
:::

## AIエンジニアがつまずくところ

### 「高い電圧のモータのほうが強い」と思ってしまう

モータのカタログには「48 V版」「24 V版」が並んでいて、48 V版のほうが速く回り、強そうに見えます。でも、これは**巻線（コイル）の巻き方が違うだけ**です。同じ大きさ・同じ銅の量のモータなら、巻き直せばどの電圧でも同じトルクが出て、同じだけ発熱します。電圧を上げて得をするのは、モータの外側です（後の計算3で確かめます）。

### 「48 V」と書いてあるから48 Vだと思う

「48 V系」の電池は、満充電で58.8 V、空に近いと40 V台前半まで動きます。ドライバの耐圧は満充電と回生で跳ねた電圧で決まり、モータの最高速度は空のときの電圧で決まります。[回生の記事](https://zenn.dev/ziyun510/articles/bf90cc9bef8b3e)で「回生が一番危ないのは、電池が一番元気な朝」と書いたのは、このためです。

:::message
**AIエンジニアがつまずくところ**
シミュレータでは、電源はたいてい「無限に電流が出る一定の電圧」です。実機では、電圧は電池の残りと負荷で数割動き、その幅の両端でモータとドライバの設計が決まります。シミュレーションで学習した全力ジャンプが、電池が減った夕方には出ない、ということが起こりえます（筆者の見立て）。
:::

## 前提：仮定するロボット

この記事では、次のような人型ロボットを仮定して計算します（すべて筆者の仮定）。

| 項目 | 値 |
|---|---|
| ピーク電力（立ち上がり、ジャンプ） | 3 kW |
| ピークを分け合う関節 | 脚と腰の12個（1個あたり250 W） |
| 胴の電池から腰の分配点までの電線 | 往復2 m、4 mm² |
| 分配点から各関節までの電線 | 往復1 m、0.5 mm² |
| ピーク時のモータの巻線の銅損（合計） | 300 W |

歩くときの平均は数百W（Optimusの早歩きは500 Wと報道）ですが、電線とドライバの大きさを決めるのはピークなので、3 kWで計算します。

## 計算1：同じ3 kWを送ると、どこで何W失うか

同じ電線のまま電圧だけを変えて、ピーク3 kWを送ったときの損失を足し上げます。

![電圧ごとの損失の内訳](/images/humanoid-48v/loss-breakdown.png)

| バス電圧 | 幹線の電流 | 幹線 | 枝線 | インバータの導通 | 巻線 | 合計 |
|---|---|---|---|---|---|---|
| 12 V | 250 A | 538 W | 179 W | 10 W | 300 W | 1,026 W |
| 24 V | 125 A | 134 W | 45 W | 2 W | 300 W | 482 W |
| **48 V** | **62.5 A** | **34 W** | **11 W** | **2 W** | **300 W** | **347 W** |
| 96 V | 31 A | 8 W | 3 W | 3 W | 300 W | 314 W |
| 400 V | 7.5 A | 0.5 W | 0.2 W | 8 W | 300 W | 308 W |

（筆者の試算）

この表から言えることは3つです。

1. **電線の損失は電圧の2乗で減る。** 12 Vから48 Vで、電線の損失は717 Wから45 Wになります。12 Vでは、幹線の電圧降下だけで2.2 V、つまり18%です。ジャンプした瞬間に電圧が2割落ちます。
2. **48 Vより上では、ほとんど何も減らない。** 48 Vから400 Vにしても、合計は347 Wから308 Wで、約40 Wしか変わりません。残りの300 Wはモータの巻線で、これは電圧では減りません。
3. **インバータはむしろ増える。** 電圧の高い半導体ほど、同じ大きさのチップでオン抵抗が大きくなるからです（後の「半導体の目線」で説明します）。

電圧を上げるご利益は、**電線とコネクタ**に集中しています。そして48 Vで、そのご利益はほとんど取り切れています。

## 計算2：銅の重さで見る

今度は逆に、電圧降下を2%に収めるために必要な電線の太さを、電圧ごとに出します。

| バス電圧 | 幹線の太さ | 銅の重さ（幹線＋枝線12本） |
|---|---|---|
| 12 V | 35.8 mm² | 803 g |
| 24 V | 9.0 mm² | 201 g |
| **48 V** | **2.2 mm²** | **72 g** |
| 96 V | 0.56 mm² | 42 g |
| 400 V | 0.03 mm² | 33 g |

（筆者の試算。枝線は機械的な強さのため0.3 mm²より細くしないと仮定）

12 Vだと、銅だけで800 g。人型ロボットの体重の数%が電線になります。48 Vなら72 g。ここから先は、電線は電気ではなく**曲げや引っぱりに耐える太さ**で決まるようになり、電圧を上げても軽くなりません。

脚ロボットの電線は、関節をまたいで何百万回も曲げられます。太い電線ほど曲げに弱く、硬く、関節の動きのじゃまをします。「電流を減らす」は、損失だけでなく**機械の問題**でもあります（筆者の見立て）。

## 計算3：モータは巻き直せば、電圧を選ばない

ここが、冒頭の「つまずくところ」の答え合わせです。

同じ大きさのモータで、巻線の巻数を $N$ 倍にすると、次のように変わります。

- 1ターンあたりの銅の断面積は $1/N$、長さは $N$ 倍 → 抵抗は $N^2$ 倍
- 逆起電力定数（とトルク定数）は $N$ 倍 → 同じトルクに必要な電流は $1/N$

$$
P_\text{銅損} = 3 I^2 R \;\propto\; \left(\frac{1}{N}\right)^2 \times N^2 = 1
$$

銅損は変わりません。48 V用の巻線（相抵抗0.10 Ω、20 A、銅損120 W）を基準に巻き直すと、こうなります。

| 巻線 | 巻数 | 相抵抗 | 電流 | 銅損 |
|---|---|---|---|---|
| 12 V用 | 0.25倍 | 6.2 mΩ | 80 A | 120 W |
| 24 V用 | 0.5倍 | 25 mΩ | 40 A | 120 W |
| 48 V用 | 1倍 | 100 mΩ | 20 A | 120 W |
| 400 V用 | 8.3倍 | 6.9 Ω | 2.4 A | 120 W |

（筆者の試算。銅の量と占積率は同じと仮定）

つまり、モータにとって電圧は**巻き方を決めるパラメータ**にすぎません。決めるのは「空に近い電池で、最高速度のときの逆起電力がバス電圧に収まるか」です。

ただし、これは理想の話で、両端では崩れます。12 V用では電線が太すぎて巻けず、ドライバのMOSFETやコネクタに80 Aが流れます。400 V用では1ターンの電線の断面積が1/8.3、直径が約1/2.9になります。細い電線ほど、まわりの絶縁の膜の割合が増えて、溝に入る銅が減ります（筆者の見立て）。モータの都合だけで見ても、真ん中あたりがいちばん楽です。

## 上限を決めるのは、感電

では、なぜ96 Vや100 Vにせず、60 Vの手前で止めるのか。理由は人の体です。

電気の安全の規格では、**直流60 V**がひとつの線になっています。

- 情報機器・家電の安全規格IEC 62368-1では、普通の状態で人が触ってよい「ES1」の上限が直流60 Vです（[IEEE 802.3の規格比較の資料](https://www.ieee802.org/3/ad_hoc/PDCC/public/2021/ES1_LPS_SELV_1_0821.pdf)、[Deltaの解説](https://psu.deltaww.com/uploads_delta/69918fa69bcdcWhatistheDifferenceBetweenSELV,PELVandES1inACDCPowerSupplies.pdf)）。
- 建物の電気設備の規格IEC 60364-4-41でも、乾いた場所では60 V、それ以外の場所ではもっと低い値が、触れても危なくない電圧の目安になっています（同じIEEE 802.3の資料の表）。
- 車でも、国連の電気安全の文書が直流60 V以下を「電圧クラスA」と呼び、高電圧と分けています（[テスラの記事](https://zenn.dev/ziyun510/articles/c35fd2121dd738)で紹介）。

60 Vを越えると、「触れないようにする」ための囲い・絶縁・表示・インターロックなどが必要になります。ロボットは人のそばで動き、転び、ぶつかり、ネジを外して整備されます。この線の内側にいれば、設計も認証も整備もずっと楽になります（筆者の見立て）。

### 14直列が、60 Vの内側の一番上

リチウムイオン電池（NMC系）のセル1本は、空で約3.0 V、満充電で4.2 Vです。直列数ごとの電圧の幅を並べると、こうなります。

![直列数ごとの電圧の幅](/images/humanoid-48v/series-window.png)

| 直列数 | 電圧の幅 | 公称 | 60 Vの線 |
|---|---|---|---|
| 8直列 | 24.0〜33.6 V | 28.8 V | 内側（Go2） |
| 13直列 | 39.0〜54.6 V | 46.8 V | 内側（G1） |
| **14直列** | **42.0〜58.8 V** | **50.4 V** | **内側の一番上（Spot）** |
| 15直列 | 45.0〜63.0 V | 54.0 V | 越える |
| 16直列 | 48.0〜67.2 V | 57.6 V | 越える（H1） |

満充電で60 Vに収まる一番上が14直列、58.8 Vです。Spotの「最大58.8 V」は、14直列とぴったり合います。電池の専門サイトも、Spotの電池を14直列4並列・公称50.4 Vと紹介しています（[Battery Design](https://www.batterydesign.net/humanoid-robot-batteries-requirements-and-cell-choices/)）。Optimusの52 Vも、14直列の公称（3.7 V×14 = 51.8 V）とよく合いますが、テスラはセル構成を公表していないので、これは推測のままです。

「48 V系」という呼び名は、13〜14直列の電池を、だいたい真ん中の数字で呼んだもの、と読むのがわかりやすいと思います（筆者の見立て）。

### H1はなぜ線を越えたのか

H1の最大67.2 Vは、4.2 V×16で、16直列と読めます（筆者の推定）。60 Vを越えても、使ってはいけないわけではありません。越えた分、触れないようにする対策が要る、というだけです。H1は膝で360 N·mを出す大型機なので、電流を少しでも減らしたかったのかもしれません（筆者の推測。理由を書いた公式の資料は見つけられませんでした）。60 Vは法律の壁ではなく、**設計の手間が一段増える線**です。

## 半導体の目線：100 V品という巨大な市場

ドライバの側から見ると、14直列には、もうひとつうれしいことがあります。

ドライバのMOSFETは、満充電の電圧に、回生で跳ねる分と、スイッチングのときの跳ね（サージ）を足しても、耐圧の8割くらいに収めるのが普通です。回生で10%跳ねると仮定すると、こうなります。

| 直列数 | 満充電 | 必要な耐圧（÷0.8） | 選ぶ耐圧 |
|---|---|---|---|
| 8直列 | 33.6 V | 46 V | 60 V品 |
| 13直列 | 54.6 V | 75 V | 80 V品 |
| 14直列 | 58.8 V | 81 V | 100 V品 |
| 16直列 | 67.2 V | 92 V | 100 V品 |

（筆者の試算。8割と10%は筆者の目安）

100 V耐圧のMOSFETとGaNは、48 Vのサーバ電源、電動自転車、電動工具、車の48 V系と、ものすごく大きな市場で使われています。ロボットはその市場に**相乗り**できます。実際、GaNのEPCは2026年9月に、「48 Vの人型ロボットの関節向け」として直径23 mmに収まるGaNインバータの参考設計（相あたり連続11 Arms）を出しています（[EPC](https://epc-co.com/epc/about-epc/events-and-news/news/artmid/1627/articleid/3357/epc-brings-gan-motor-drives-closer-to-the-actuator)）。TIも「48 V/16 Aの小型3相GaNインバータ」の参考設計を出しています（[TI TIDA-010936](https://www.ti.com/tool/TIDA-010936)）。

### 耐圧を上げると、オン抵抗が増える

では、200 V品や650 V品を使って高い電圧にすればいいかというと、そうでもありません。MOSFETは、耐圧を上げるためにチップの中の電圧を受け持つ層を厚く、薄い濃度にします。そのぶんオン抵抗が増えます。「耐圧とオン抵抗は引き換え」です（[Wikipedia: Power MOSFET](https://en.wikipedia.org/wiki/Power_MOSFET)）。シリコンでは、同じチップ面積のオン抵抗が、おおよそ耐圧の2〜2.5乗で増えるとよく言われます（筆者の理解。本記事の計算では2.5乗を仮定）。

電圧を2倍にすると、電流は1/2で損失は1/4。でもオン抵抗が $2^{2.5} \approx 5.7$ 倍になると、導通損は差し引きで約1.4倍に**増えます**。計算1でインバータの損失が400 Vで増えていたのは、このためです。実際の高電圧ではSiCやGaNを使うので、ここまで悪くはなりません。それでも「電圧を上げればドライバも得をする」とは言えません。

## 電池の目線：同じセルなら、落ち方は同じ

空に近い電池（開放電圧3.3 V/セル）で3 kWを出したとき、バスが何Vまで落ちるかを計算します。セル1本の内部抵抗は15 mΩと仮定し、同じ56本のセルを24 V系（7直列8並列）と48 V系（14直列4並列）に組みます。

| 組み方 | 開放電圧 | 電池の端子 | 腰の分配点 |
|---|---|---|---|
| 24 V系 7直列8並列 | 23.1 V | 21.2 V（−8.0%） | 19.8 V（−14.2%） |
| 48 V系 14直列4並列 | 46.2 V | 42.5 V（−8.0%） | 41.8 V（−9.5%） |

（筆者の試算）

おもしろいのは、**電池の中での落ち方は、組み方に関係なく同じ8.0%**なことです。同じセルを同じ本数使えば、直列を増やして電圧を上げても、電池の内部抵抗が増える分と電流が減る分が打ち消し合います。差がつくのは、そのあとの電線です。24 V系は電線でさらに6%落ちます。

モータの巻線は「空の電池で、全力を出しているときの電圧」で最高速度が出るように巻きます。48 V系なら42 V前後、24 V系なら20 V前後です。「48 V」のモータと書いてあっても、実際に設計で頼れるのは40 V台前半、と覚えておくと安全です（筆者の見立て）。

## なぜ24 Vではないのか

24 Vでも、ロボットは作れます。Go2のような15 kg級の4足は、8直列・約30 Vで十分に走ります。小さいロボットはピーク電力も小さく、電線も短いので、24 V系の損失は気になりません。

困るのは、人型の大きさになってからです。計算1の3 kWを24 Vで送ると、幹線の電流は125 A。電線とコネクタの損失は179 Wで、48 Vの4倍です。関節の数が増え、電線が長くなり、ピーク電力が上がるほど、電圧を上げたくなります。人型が48 V系に寄るのは、大きくなったからです（筆者の見立て）。

## なぜ400 Vではないのか

電気自動車は400 Vや800 Vです。ロボットも高くすればいいのでは、と思うかもしれません。計算すると、ロボットには割に合いません。

1. **得るものが小さい。** 計算1のとおり、48 V→400 Vで減る損失は約40 W、銅は約40 gです。
2. **感電の対策が一段重くなる。** 60 Vを越えると、触れないための絶縁・囲い・インターロックが要ります。人のそばで転ぶ機械に、それを全身に施すのは大仕事です（筆者の見立て）。
3. **半導体と巻線が不利になる。** 650 V級の半導体が要り、モータの電線は細くなりすぎます。関節の小さな基板では、高い電圧ほど部品どうしの間隔（沿面距離）を広くとる必要もあります（筆者の見立て）。
4. **電池が並列にできない。** 2.3 kWhの電池を21700型のセル（4.8 Ah、約17 Wh）で作ると、こうなります。

| 電圧 | 組み方 | セルの数 | エネルギー | 電圧を見張るBMSの入力 |
|---|---|---|---|---|
| 24 V系 | 7直列×19並列 | 133本 | 2.30 kWh | 7本分 |
| 48 V系 | 14直列×10並列 | 140本 | 2.42 kWh | 14本分 |
| 400 V系 | 111直列×1並列 | 111本 | 1.92 kWh | 111本分 |

（筆者の試算）

400 Vでは、セルを全部直列にしないと電圧が出ないので、並列にする余地がありません。エネルギーを増やすには、セル自体を大きくするしかありません。BMS（電池の見張り役）は111本分のセルの電圧を見張り、1本でもおかしくなれば電池全体が止まります。車ほど大きな電池なら気にならない話ですが、2 kWh級のロボットでは窮屈です（筆者の見立て）。

## まとめ

48 Vは、3つの条件がちょうど重なる場所でした。

- **電線**: 12 V→48 Vで電線の損失は1/16。48 Vより上では、残りの損失はほぼモータの巻線で、電圧では減らない
- **感電**: 直流60 Vが「触れても安全とされる」線。満充電で収まる一番上が14直列（58.8 V）
- **半導体**: 14直列なら100 V品のMOSFET・GaNで足りる。48 Vのサーバ電源や電動工具と同じ部品が使える

そして、「48 V系」は48 Vではありません。満充電で58.8 V、全力を出した空の電池では42 V前後まで動きます。

:::message
**ロボットを作る人向けの確認リスト**
- 電池の直列数を、満充電の電圧が60 Vに収まるかで決めたか（収まらないなら、触れない対策を設計に入れたか）
- ドライバの耐圧を、満充電＋回生の跳ね＋サージで選んだか（14直列なら100 V品）
- モータの最高速度を、空の電池で全力を出したときの電圧で確かめたか
- 関節の数を増やしたとき、幹線と共有コネクタの電流がどうなるか計算したか
:::

次回も、ロボットの電源と駆動の話をパワエレ目線で書く予定です。

## 計算コード

標準ライブラリだけで動きます。matplotlibが入っていれば、記事の3枚の図も描きます。「仮定」と書いた値を、自分のロボットの値に変えて試してみてください。

```python:humanoid_48v.py
# humanoid_48v.py
# 「ロボットはなぜ48Vか」の計算コード。標準ライブラリだけで計算し、
# matplotlib があれば図も描きます（無ければ図は飛ばします）。
# 数字の多くは筆者の仮定です。コメントに「仮定」と書いた値は、
# 自分のロボットの値に置き換えて使ってください。

import math

RHO_CU = 1.72e-8      # 銅の抵抗率 [Ω·m]（20 °C）
DENS_CU = 8960        # 銅の密度 [kg/m³]
VOLTS = [12, 24, 48, 96, 400]

# ---------------------------------------------------------------
# 仮定したロボット（人型、立ち上がり・ジャンプのピーク）
# ---------------------------------------------------------------
P_PEAK = 3000         # ロボット全体のピーク電力 [W]（仮定）
N_JOINT = 12          # ピークを分け合う脚・腰の関節の数（仮定）
L_TRUNK = 2.0         # 胴の電池→腰の分配点の往復 [m]（仮定）
A_TRUNK = 4e-6        # 幹線の断面積 4 mm²（仮定）
L_BRANCH = 1.0        # 分配点→各関節の往復 [m]（仮定）
A_BRANCH = 0.5e-6     # 枝線の断面積 0.5 mm²（仮定）
P_WINDING = 300       # ピーク時の巻線の銅損 合計 [W]（仮定。電圧に依らない）
R_ON_100V = 3e-3      # 100 V耐圧MOSFET 1個のオン抵抗 [Ω]（仮定）
R_ON_FLOOR = 0.5e-3   # パッケージ等で下がりきらない分 [Ω]（仮定）
K_SI = 2.5            # オン抵抗 ∝ 耐圧^k（同じチップ面積、シリコンの理論的な傾向）


def wire_r(length, area):
    return RHO_CU * length / area


def mosfet_rating(v_bus):
    # 満充電の約1.1倍に跳ねても、耐圧の8割に収まるように選ぶ（筆者の目安）
    return v_bus * 1.25 * 1.1 / 0.8 if v_bus < 100 else v_bus * 1.1 / 0.6


def r_on(v_bus):
    return max(R_ON_100V * (mosfet_rating(v_bus) / 100) ** K_SI, R_ON_FLOOR)


def losses(v):
    i_bus = P_PEAK / v
    trunk = i_bus**2 * wire_r(L_TRUNK, A_TRUNK)
    i_branch = P_PEAK / N_JOINT / v
    branch = N_JOINT * i_branch**2 * wire_r(L_BRANCH, A_BRANCH)
    # 相電流の実効値 ≒ 関節の電力 / (0.9 × バス電圧)（ざっくりの近似、仮定）
    i_ph = P_PEAK / N_JOINT / (0.9 * v)
    inverter = N_JOINT * 3 * i_ph**2 * r_on(v)
    return dict(trunk=trunk, branch=branch, inverter=inverter, winding=P_WINDING)


print("== 1. 同じ3 kWを送ると、電流と損失はどう変わるか ==")
for v in VOLTS:
    L = losses(v)
    total = sum(L.values())
    print(f"{v:>4} V: 幹線 {P_PEAK / v:6.1f} A | 幹線 {L['trunk']:6.1f} W  枝線 {L['branch']:6.1f} W"
          f"  インバータ導通 {L['inverter']:5.1f} W  巻線 {L['winding']:.0f} W"
          f"  → 合計 {total:6.1f} W（{total / P_PEAK * 100:4.1f}%）")

print("\n== 2. 電圧降下を2%に収める銅の太さと重さ（幹線＋枝線） ==")
for v in VOLTS:
    a_t = (P_PEAK / v) * RHO_CU * L_TRUNK / (0.02 * v)
    a_b = (P_PEAK / N_JOINT / v) * RHO_CU * L_BRANCH / (0.02 * v)
    a_b_used = max(a_b, 0.3e-6)  # 機械的な強さで0.3 mm²より細くしない（仮定）
    mass = (a_t * L_TRUNK + N_JOINT * a_b_used * L_BRANCH) * DENS_CU
    print(f"{v:>4} V: 幹線 {a_t * 1e6:6.2f} mm²  枝線 {a_b * 1e6:5.3f} mm²"
          f"（使うのは {a_b_used * 1e6:.2f}）  銅の重さ {mass * 1000:6.0f} g")

print("\n== 3. モータは巻き直せば、電圧で銅損は変わらない ==")
# 同じ銅の量のまま巻数を N 倍 → 逆起電力定数 N 倍、抵抗 N² 倍、同じトルクの電流 1/N
R0, I0 = 0.10, 20.0   # 48 V用の巻線: 相抵抗0.10 Ω、20 A（仮定）
for v in VOLTS:
    n = v / 48
    r, i = R0 * n**2, I0 / n
    print(f"{v:>4} V用の巻線: 巻数 {n:5.2f}倍, 相抵抗 {r * 1000:8.1f} mΩ, 電流 {i:6.1f} A,"
          f" 銅損 {3 * i**2 * r:5.1f} W")

print("\n== 4. 電池の直列数と、60 Vの線・MOSFETの耐圧 ==")
V_CELL_MIN, V_CELL_NOM, V_CELL_MAX = 3.0, 3.6, 4.2  # NMC系の目安
for s in (7, 8, 10, 12, 13, 14, 15, 16):
    vmax = s * V_CELL_MAX
    need = vmax * 1.1 / 0.8   # 回生で10%跳ねても耐圧の8割（筆者の目安）
    cls = next(c for c in (40, 60, 80, 100, 120, 150) if c >= need)
    mark = "60 V以内" if vmax <= 60 else "60 V超え"
    print(f"{s:>2}直列: {s * V_CELL_MIN:5.1f}〜{vmax:5.1f} V（公称 {s * V_CELL_NOM:5.1f} V）"
          f"  {mark:7}  必要な耐圧 {need:5.1f} V → {cls} V品")

print("\n== 5. 空に近い電池でピークを出すと、何Vまで下がるか ==")
R_CELL = 0.015        # セル1本の内部抵抗 15 mΩ（仮定）
V_OCV_EMPTY = 3.3     # 残り少ないときの開放電圧 [V/セル]（仮定）


def sag(s, p, r_extra):
    r = s * R_CELL / p + r_extra
    ocv = s * V_OCV_EMPTY
    # V·(ocv − V)/r = P_PEAK を解く（大きいほうの解）
    v = (ocv + math.sqrt(ocv**2 - 4 * r * P_PEAK)) / 2
    return ocv, v


for name, s, p in (("24 V系 7直列8並列", 7, 8), ("48 V系 14直列4並列", 14, 4)):
    ocv, v_bat = sag(s, p, 0.0)
    _, v = sag(s, p, wire_r(L_TRUNK, A_TRUNK))
    print(f"{name}: 開放 {ocv:5.1f} V → 電池の端子 {v_bat:5.1f} V（{(1 - v_bat / ocv) * 100:4.1f}%）"
          f" → 腰の分配点 {v:5.1f} V（{(1 - v / ocv) * 100:4.1f}%下がる）")

print("\n== 6. 2.3 kWhの電池を作るときのセルの数 ==")
CELL_WH = 4.8 * 3.6   # 21700型 4.8 Ahを仮定 → 17.3 Wh
for v_nom, s in ((24, 7), (48, 14), (400, 111)):
    p = max(1, round(2300 / (s * CELL_WH)))
    print(f"{v_nom:>3} V系: {s:>3}直列 × {p:>2}並列 = {s * p:>3}本, {s * p * CELL_WH / 1000:4.2f} kWh,"
          f" 電圧を見るBMSの入力 {s}本分")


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

    # 図1: 損失の内訳
    fig, ax = plt.subplots(figsize=(8, 4.8))
    keys = [("winding", "モータの巻線（電圧で変わらない）", "#9aa5b1"),
            ("inverter", "インバータの導通", "#f2a33a"),
            ("branch", "関節への枝線", "#5fa8d3"),
            ("trunk", "胴の幹線", "#1d4e89")]
    bottom = [0] * len(VOLTS)
    labels = [f"{v} V" for v in VOLTS]
    for k, lab, col in keys:
        vals = [losses(v)[k] for v in VOLTS]
        ax.bar(labels, vals, bottom=bottom, label=lab, color=col)
        bottom = [b + x for b, x in zip(bottom, vals)]
    for i, b in enumerate(bottom):
        ax.text(i, b + 15, f"{b:.0f} W", ha="center")
    ax.set_ylabel("ピーク3 kW時の損失 [W]")
    ax.set_title("電圧を上げて減るのは「電線」の損失だけ（筆者の仮定値）")
    ax.legend(loc="upper right", fontsize=11)
    ax.set_ylim(0, max(bottom) * 1.15)
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "loss-breakdown.png"), dpi=150)
    plt.close(fig)

    # 図2: 直列数ごとの電圧の幅
    fig, ax = plt.subplots(figsize=(8, 4.8))
    series = [7, 8, 10, 12, 13, 14, 15, 16]
    for i, s in enumerate(series):
        lo, hi = s * V_CELL_MIN, s * V_CELL_MAX
        col = "#1d4e89" if hi <= 60 else "#c0392b"
        ax.plot([i, i], [lo, hi], lw=12, color=col, solid_capstyle="butt")
        ax.text(i, hi + 1.2, f"{hi:.1f}", ha="center", fontsize=11)
    ax.axhline(60, color="#c0392b", ls="--")
    ax.text(-0.4, 61.5, "直流60 V（触っても安全とされる上限）", ha="left", color="#c0392b", fontsize=11)
    ax.axhline(80, color="#555", ls=":")
    ax.text(-0.4, 81, "100 V品MOSFETの耐圧の8割", color="#555", fontsize=11)
    ax.set_xticks(range(len(series)), [f"{s}直列" for s in series])
    ax.set_ylabel("電池の電圧 [V]（空3.0 V〜満充電4.2 V/セル）")
    ax.set_title("満充電で60 Vに収まる一番上が14直列（58.8 V）")
    ax.set_ylim(15, 90)
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "series-window.png"), dpi=150)
    plt.close(fig)

    # 図3: 実在のロボットの電池の最大電圧
    robots = [("Unitree Go2", 33.6, "公式の充電上限"),
              ("Unitree G1", 13 * 4.2, "13直列から計算"),
              ("Tesla Optimus\n(2022試作)", 14 * 4.2, "52 V報道・14直列は推測"),
              ("Boston Dynamics\nSpot", 58.8, "公式"),
              ("Unitree H1", 67.2, "公式")]
    fig, ax = plt.subplots(figsize=(8, 4.8))
    names = [r[0] for r in robots]
    vals = [r[1] for r in robots]
    cols = ["#1d4e89" if v <= 60 else "#c0392b" for v in vals]
    cols[2] = "#9aa5b1"
    ax.barh(names, vals, color=cols)
    for i, (n, v, src) in enumerate(robots):
        ax.text(max(v, 60) + 1.5, i, f"{v:.1f} V（{src}）", va="center", fontsize=10)
    ax.axvline(60, color="#c0392b", ls="--")
    ax.set_xlim(0, 105)
    ax.set_xlabel("満充電の電圧 [V]")
    ax.set_title("脚ロボットの電池は、60 Vの線のまわりに集まる")
    ax.invert_yaxis()
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "robots-voltage.png"), dpi=150)
    plt.close(fig)
    print(f"\n図を {outdir} に保存しました")


if __name__ == "__main__":
    import sys
    plots(sys.argv[1] if len(sys.argv) > 1 else ".")
```

実行結果（抜粋）:

```text
== 1. 同じ3 kWを送ると、電流と損失はどう変わるか ==
  12 V: 幹線  250.0 A | 幹線  537.5 W  枝線  179.2 W  インバータ導通   9.6 W  巻線 300 W  → 合計 1026.3 W（34.2%）
  24 V: 幹線  125.0 A | 幹線  134.4 W  枝線   44.8 W  インバータ導通   2.4 W  巻線 300 W  → 合計  481.6 W（16.1%）
  48 V: 幹線   62.5 A | 幹線   33.6 W  枝線   11.2 W  インバータ導通   2.2 W  巻線 300 W  → 合計  347.0 W（11.6%）
  96 V: 幹線   31.2 A | 幹線    8.4 W  枝線    2.8 W  インバータ導通   3.2 W  巻線 300 W  → 合計  314.4 W（10.5%）
 400 V: 幹線    7.5 A | 幹線    0.5 W  枝線    0.2 W  インバータ導通   7.6 W  巻線 300 W  → 合計  308.2 W（10.3%）

== 4. 電池の直列数と、60 Vの線・MOSFETの耐圧 ==
13直列:  39.0〜 54.6 V（公称  46.8 V）  60 V以内   必要な耐圧  75.1 V → 80 V品
14直列:  42.0〜 58.8 V（公称  50.4 V）  60 V以内   必要な耐圧  80.9 V → 100 V品
15直列:  45.0〜 63.0 V（公称  54.0 V）  60 V超え   必要な耐圧  86.6 V → 100 V品

== 5. 空に近い電池でピークを出すと、何Vまで下がるか ==
24 V系 7直列8並列: 開放  23.1 V → 電池の端子  21.2 V（ 8.0%） → 腰の分配点  19.8 V（14.2%下がる）
48 V系 14直列4並列: 開放  46.2 V → 電池の端子  42.5 V（ 8.0%） → 腰の分配点  41.8 V（ 9.5%下がる）
```

## 参考

- [Unitree, "Go2 Battery"](https://www.unitree.com/go2/battery)
- [Unitree, "G1"](https://www.unitree.com/g1)
- [Unitree, "H1"](https://unitree.com/h1)
- [Boston Dynamics, "Spot Specifications"](https://support.bostondynamics.com/articles/Knowledge/Spot-Specifications-49916)
- [Battery Design, "Humanoid Robot Batteries: Requirements and Cell Choices"](https://www.batterydesign.net/humanoid-robot-batteries-requirements-and-cell-choices/)
- [IEEE 802.3, "ES1, LPS and SELV voltage and source requirements summary"（2021）](https://www.ieee802.org/3/ad_hoc/PDCC/public/2021/ES1_LPS_SELV_1_0821.pdf)
- [Delta Electronics, "What is the Difference Between SELV, PELV and ES1 in AC/DC Power Supplies"](https://psu.deltaww.com/uploads_delta/69918fa69bcdcWhatistheDifferenceBetweenSELV,PELVandES1inACDCPowerSupplies.pdf)
- [EPC, "EPC Brings GaN Motor Drives Closer to the Actuator"（2026年9月4日）](https://epc-co.com/epc/about-epc/events-and-news/news/artmid/1627/articleid/3357/epc-brings-gan-motor-drives-closer-to-the-actuator)
- [Texas Instruments, "TIDA-010936: 48V/16A small form factor three-phase GaN inverter reference design for integrated motor drives"](https://www.ti.com/tool/TIDA-010936)
- [Wikipedia, "Power MOSFET"](https://en.wikipedia.org/wiki/Power_MOSFET)
- 本連載: [テスラを解剖したら、ロボットの電源の教科書だった](https://zenn.dev/ziyun510/articles/c35fd2121dd738)、[止めたら電源が落ちた ── 回生で48Vが跳ねる理由を計算する](https://zenn.dev/ziyun510/articles/bf90cc9bef8b3e)、[ロボットの関節はなぜパンケーキなのか](https://zenn.dev/ziyun510/articles/robot-joint-pancake-motor)
