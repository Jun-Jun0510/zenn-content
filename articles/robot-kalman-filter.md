---
title: "🧭ロボットは自分の速さを知らない ── カルマンフィルタで見る、電流ループからAIまでの制御の全体像"
emoji: "🧭"
type: "tech"
topics: ["robotics", "kalmanfilter", "制御工学", "python", "強化学習"]
published: true
published_at: "2027-01-05 12:00"
---

## はじめに：シミュレータのロボットは、自分の速さを知っている

最近のAIロボットは、歩き方を**強化学習**で覚えます。シミュレータの中でロボットを何度も何度も歩かせ、うまく歩けたら点数を上げる。これをくり返して、歩き方を覚えたニューラルネットを作ります。このニューラルネットを**方策（ポリシー）**と呼びます。

方策は、ロボットの「いまの様子」を受け取って、「次に各関節をどれだけ動かすか」を返す関数です。受け取る「いまの様子」は、たとえば次のようなものです。

- 胴体がどの向きに、どれくらいの速さで進んでいるか
- 胴体がどれくらい傾いて、どれくらいの速さで回っているか
- 各関節の角度と、その動く速さ
- ひとつ前に自分が出した指令

例を1つ挙げます。スイスのチューリッヒ工科大学（ETH Zurich）のグループが、4本脚のロボット「ANYmal C」の歩き方を、シミュレータの中でたくさんのロボットを同時に動かして短時間で学習させた論文があります（[Rudinほか](https://ar5iv.labs.arxiv.org/html/2109.11978)）。この方策は1秒に50回、関節への指令を出します。そして、受け取る情報のリストの先頭に並んでいるのが**胴体の速さ**です。

シミュレータの中では、胴体の速さは「正解の値」をそのまま読み出せます。シミュレータは物理を計算している張本人なので、誤差ゼロの値を知っているからです。

では本物のロボット（以下、実機）ではどうでしょう。ふつうの脚ロボットには、胴体の速さを**直接測れるセンサは載っていません**。胴体に付いている**IMU**（加速度と回転の速さを測るセンサ）が測るのは加速度です。関節に付いている**エンコーダ**（回転の角度を測るセンサ）が測るのは関節の角度です。GPSは屋内では使えず、屋外でも1秒に何百回という速さで更新するのは苦手です。カメラの映像から速さを出す方法もありますが、それも結局は推定です。

実機のロボットは、自分の速さを知りません。だから**推定**します。そのいちばん有名な道具が、カルマンフィルタです。

この記事では、カルマンフィルタを式から組み立て直しながら、それがロボット制御の全体のどこに座っているかを一枚の絵で見ていきます。カルマンフィルタは、モータ制御の世界では昔からなじみの道具でもあるので、その目線も混ぜます。

### こんな人におすすめ

- シミュレーションで学習した方策を実機に載せたら、うまく歩けなかった人。「シミュレータでは正解が読めた胴体の速さを、実機では誰が出しているの？」と思ったことがある人
- AIロボットの制御が、上の大きなモデルから下の電流制御まで何層あって、それぞれ何Hzで動いているかを一枚でつかみたい人。導入の壁や商売の種を探している人
- カルマンフィルタを、雰囲気ではなく式と計算でちゃんと勉強し直したい人

読み終わると、次のことが自分で説明・計算できるようになります。

- ロボット制御の層の全体像と、状態推定がどこにいるか
- カルマンフィルタの「予測して、測って、まぜる」が、式のどこに当たるか
- いちばん簡単な場合、カルマンゲインが「自動で決まるローパスの時定数」になること
- IMUと脚の情報をまぜて胴体の速度を出す、いちばん簡単なフィルタ
- 足がすべったとき、フィルタがどうだまされるか。どう防ぐか
- モータの速度推定で、電流（トルク）を知っていることがどれだけ効くか

:::message
数字には出典をつけ、筆者が計算・推測した部分は「筆者の試算」「筆者の仮定」「筆者の見立て」と書き分けています。シミュレーションは考え方をつかむための簡単なモデルで、実機の推定器の性能を示すものではありません。計算コードは記事の最後に全部載せています。
:::

## AIエンジニアがつまずくところ

### 「観測」は、センサの値だと思ってしまう

方策の入力を「観測（observation）」と呼ぶので、センサの生の値が入っていると思いがちです。でも胴体の速度は、上で書いたとおりどのセンサも測っていません。実機では、**推定器が出した値**が入っています。

推定器の値には、3つのくせがあります。

1. **雑音がある**。シミュレータの値ほどきれいではない
2. **遅れる**。雑音を消そうとフィルタをかけるほど遅れる
3. **前提がくずれると大きく外れる**。たとえば「地面に着いた足は止まっている」という前提が、足がすべった瞬間にくずれる

:::message
**AIエンジニアがつまずくところ**
シミュレーションで真の速度を入力して学習した方策は、「速度はいつも正しい」という前提で動きを覚えます。実機で推定値に入れ替えると、雑音や遅れ、すべったときの大外れに方策が反応して、ふらついたり転んだりします（筆者の見立て）。Rudinほかの論文も、実機で頑丈に動かすうえでの課題として、状態推定のずれ（ドリフト）を挙げています。
:::

## ロボット制御の全体像：上はゆっくり、下は速い

カルマンフィルタに入る前に、全体の地図を描きます。

![ロボット制御の層と周期](/images/robot-kalman-filter/control-layers.png)

上から順に見ていきます。周期はロボットによって違うので、公開されている例の値です。

| 層 | 何をしているか | 周期の例 | 出典 |
|---|---|---|---|
| 言葉と画像で考える | カメラの画像と指示を見て「何をするか」を決める | 7〜9 Hz | Figure Helix の System 2（[Figure](https://figure.ai/news/helix)） |
| 動きを出す方策 | 手先・胴体の目標を出す | 200 Hz | Helix の System 1 |
| 〃（歩く方策） | 関節の目標角を出す | 50 Hz | ANYmal C（[Rudinほか](https://ar5iv.labs.arxiv.org/html/2109.11978)） |
| 〃（モデル予測制御 MPC） | 足で地面を押す力の計画 | 30 Hz | Mini Cheetah（[Kimほか](https://ar5iv.labs.arxiv.org/html/1909.06586)。著者らの以前の実装は40 Hz） |
| 全身制御（WBC） | 力の計画を、各関節のトルクに配る | 500 Hz | Mini Cheetah |
| 関節の制御 | 関節の角度とトルクを合わせる | 40 kHz | Mini Cheetah の関節PD |
| 電流の制御 | モータの電流をトルク指令どおりに流す | 40 kHz | Mini Cheetah のモータドライバ（[Katz](https://dspace.mit.edu/bitstream/handle/1721.1/118671/1057343368-MIT.pdf)） |

下の2つは、Mini Cheetahでは同じ40 kHzのループの中で一緒に回っています。モータドライバのマイコンが、電流の制御（ベクトル制御）と関節のPDを、同じ周期で続けて計算しているからです。出典は、Mini Cheetahの関節モータを作ったKatzの修士論文です（[Katz](https://dspace.mit.edu/bitstream/handle/1721.1/118671/1057343368-MIT.pdf)）。この論文の中では、ロボットはまだ名前のない「12自由度の小型4足ロボット」と呼ばれています。それより前の大型の機体 MIT Cheetah 2 では、電流の制御は20 kHzでした（[Wensingほか](https://fab.cba.mit.edu/classes/865.18/motion/papers/mit-cheetah-actuator.pdf)）。

FigureのHelixは、70億パラメータの視覚言語モデル（System 2）が7〜9 Hzで考え、8000万パラメータの小さなモデル（System 1）が200 Hzで手首や指の目標を出します（[Figure](https://figure.ai/news/helix)）。一番上の層だけでも、ゆっくり考える頭と、速く動かす頭に分かれています。

### パワエレの人には見慣れた形

モータ制御をやっている人なら、この図は見覚えがあるはずです。ベクトル制御の**カスケード制御**（電流ループの外に速度ループ、その外に位置ループ）を、上に何段も積み上げたものです。

ルールは同じで、**内側の層ほど速く回し、外側の層は内側が「言ったとおりに動く」と信じて指令を出す**。電流ループが速度ループより十分速いから、速度ループは電流を「トルクを出す理想の箱」とみなせます。同じように、全身制御が十分速いから、MPCは関節を「言ったとおりの力を出す箱」とみなせます。Mini Cheetahの論文も、関節のPDは全身制御の80倍速い、と書いています（[Kimほか](https://ar5iv.labs.arxiv.org/html/1909.06586)）。電流の制御は、ふつう外側より遅い周期にはしません。Mini Cheetahのように関節のPDと同じ周期で回すこともありますが、そのときも、指令についていく速さ（応答の速さ）は電流のループのほうがずっと速く作られています。「内側ほど速い」は、本来この応答の速さの話です。

### どの層も「いまの状態」を欲しがる

図の右側が今回の主役です。どの層も、指令を出すには**いまの状態**が要ります。

- 上の層：自分はどこにいて、どっちを向いているか
- 方策・MPC：胴体の速度、傾き、どの足が着いているか
- 関節・電流の層：関節の角度と速度、モータの電気角

センサが直接くれるのは、加速度、角速度、関節の角度、電流、カメラの画像です。これらを**まぜて「いまの状態」を作り、各層に配る**のが状態推定です。Mini Cheetahでも、胴体の位置と速度は、関節の角度とIMUの加速度をまぜるカルマンフィルタで出しています（[Kimほか](https://ar5iv.labs.arxiv.org/html/1909.06586)）。

AIの話題はどうしても一番上の層に集まりますが、その下で毎秒何百回も「いまどこ？どれくらいの速さ？」に答え続けている係がいる、というのがこの記事の出発点です。

## カルマンフィルタを組み立てる

### 3行でいうと

カルマンフィルタがやっていることは、次の3つのくり返しです。

1. **予測する**：前の推定と、物理のモデルから「次はこうなるはず」を出す
2. **測る**：センサの値を読む
3. **まぜる**：予測と測定のずれを、「どっちをどれだけ信じるか」の割合で足し戻す

ポイントは、推定値と一緒に**「どれくらい自信がないか」（分散）も持ち歩く**ことです。予測するたびに自信は減り（分散が増え）、測るたびに自信が戻ります（分散が減ります）。

1960年にKalmanが線形の場合の解き方を発表し（[Kalman](https://www.cs.unc.edu/~welch/kalman/kalmanPaper.html)）、NASAのエイムズ研究センターのSchmidtが非線形に広げて、アポロ計画の月への航法に使われました（[NASA](https://www.nasa.gov/feature/ames/math-invented-for-moon-landing-helps-your-flight-arrive-on-time)）。月へ行った道具が、いまは4足ロボットの胴体の速度を出しています。

### まず1次元で

一番簡単な場合を考えます。ある量 $x$ を推定したい。$x$ は少しずつ勝手に変わり（1ステップで分散 $q$ だけ迷いが増える）、センサは $y = x + \text{雑音}$（雑音の分散 $r$）を返します。

先に記号をそろえます。

- $\hat{x}$（エックスハット）：いまの推定値。ハット（^）は「推定した値」の印
- $P$：その推定値がどれくらい怪しいか（推定の誤差の分散）。大きいほど自信がない
- $\hat{x}^-$、$P^-$：上付きのマイナスは「予測した直後で、まだ測定で直していない」という印。マイナスの累乗ではありません
- $q$：1ステップの間に $x$ が勝手に動く大きさ（分散）。モデルの迷い
- $r$：センサの雑音の大きさ（分散）。センサの迷い
- $\Delta t$：1ステップの時間（この記事の計算1では2 ms）

1ステップごとに、予測とまぜるを1回ずつ行い、まぜた後の $\hat{x}$ と $P$ が次のステップの出発点になります。

**予測**：

$$
\hat{x}^- = \hat{x}, \qquad P^- = P + q
$$

**まぜる**：

$$
K = \frac{P^-}{P^- + r}, \qquad \hat{x} = \hat{x}^- + K\,(y - \hat{x}^-), \qquad P = (1 - K)\,P^-
$$

$K$ がカルマンゲインです。この $K$ はどこから来たのでしょうか。まぜた結果は $\hat{x} = (1-K)\,\hat{x}^- + K\,y$ と書けます。予測の誤差（分散 $P^-$）と測定の雑音（分散 $r$）が無関係なら、この誤差の分散は

$$
P(K) = (1-K)^2\,P^- + K^2\,r
$$

です。ここでの誤差は「推定値 − 本当の値」です。推定の誤差は $(1-K)\times$（予測の誤差）$+ K\times$（測定の雑音）になり、2つが無関係なら、それぞれの分散に係数の2乗をかけて足したものになります。これを $K$ で微分して0とおくと、$-2(1-K)P^- + 2Kr = 0$ から $K = P^-/(P^- + r)$ が出ます。**誤差の分散がいちばん小さくなるまぜ方**が、カルマンゲインです。これを $P(K)$ に戻すと $P = (1-K)\,P^-$ になります。

式を見ると意味がはっきりします。

- 予測に自信がない（$P^-$ が大きい）と、$K$ は1に近づく → 測定を信じる
- 測定がうるさい（$r$ が大きい）と、$K$ は0に近づく → 予測を信じる

$y - \hat{x}^-$（測定と予測のずれ）は**イノベーション**と呼ばれます。あとで、足のすべりを見つけるのに使います。

### カルマンゲインは「自動で決まるローパス」

しばらく回すと、$P$ と $K$ は一定の値に落ち着きます。そのときの更新式は

$$
\hat{x} \leftarrow \hat{x} + K\,(y - \hat{x})
$$

で、これは**1次のローパスフィルタ（指数移動平均）と同じ形**です。つまり、この1次元のいちばん素朴なカルマンフィルタは、「$q$ と $r$ から時定数を自動で決めてくれるローパス」です。

定常の値は、次のように出します。落ち着いたときは、毎ステップの $P^-$ が同じ値になります。$P^- = P + q$ と $P = (1-K)P^- = \dfrac{P^- r}{P^- + r}$ から $P$ を消すと

$$
(P^-)^2 - q\,P^- - q\,r = 0, \qquad P^- = \frac{q + \sqrt{q^2 + 4qr}}{2}
$$

です。時定数 $\tau$ は、前の推定値の重みが1ステップごとに $(1-K)$ 倍になることから、$(1-K) = e^{-\Delta t/\tau}$、つまり $\tau = -\Delta t/\ln(1-K)$ で出します（$\ln$ は自然対数。$K$ が小さいときは $\tau \approx \Delta t/K$）。2 msごとに回すとして、$q/r$ と、同じ働きをするローパスの時定数を並べると次のとおりです（筆者の試算）。

| $q/r$ | 定常のゲイン $K$ | ローパスの時定数 |
|---|---|---|
| 0.0001 | 0.010 | 200 ms |
| 0.01 | 0.095 | 20 ms |
| 1 | 0.618 | 2.1 ms |

![カルマンゲインと時定数](/images/robot-kalman-filter/kalman-gain.png)

モータ制御の人向けに言いかえると、定常のカルマンフィルタは**オブザーバのゲインを、雑音の大きさから決めたもの**です。極を手で置くかわりに、「モデルの迷い $q$」と「センサの迷い $r$」を書けば、ゲインが決まります。

### 行列にしても、同じ3行

状態がいくつもあるときは、同じことを行列で書きます。状態 $\mathbf{x}$（推定したい量を縦に並べたもの）、入力 $\mathbf{u}$（こちらが知っている指令など）、測定 $\mathbf{y}$（センサの値）として、モデルを

$$
\mathbf{x}_{k+1} = F\,\mathbf{x}_k + B\,\mathbf{u}_k + \text{（迷い、分散 } Q\text{）}, \qquad
\mathbf{y}_k = H\,\mathbf{x}_k + \text{（雑音、分散 } R\text{）}
$$

と書きます。添字の $k$ は何ステップ目かを表します。行列の意味は次のとおりです。

- $F$：状態が1ステップでどう進むか
- $B$：入力が状態にどう効くか
- $H$：状態のどれを、どう測っているか
- $Q$、$R$：モデルの迷いとセンサの雑音の大きさ。1次元の $q$、$r$ を行列にしたもの（共分散行列）
- $^\top$：転置（行列の縦と横を入れかえる）
- $I$：単位行列（1次元の「1」にあたる）
- $S$：イノベーションがどれくらいばらつくはずかの見込み。$S^{-1}$ はその逆行列（1次元の「割り算」にあたる）

すると、

**予測**：

$$
\hat{\mathbf{x}}^- = F\hat{\mathbf{x}} + B\mathbf{u}, \qquad P^- = F P F^\top + Q
$$

**まぜる**：

$$
S = H P^- H^\top + R, \qquad K = P^- H^\top S^{-1}
$$

$$
\hat{\mathbf{x}} = \hat{\mathbf{x}}^- + K\,(\mathbf{y} - H\hat{\mathbf{x}}^-), \qquad P = (I - K H)\,P^-
$$

1次元の式の割り算が、$S^{-1}$ に変わっただけです。$S$ は「イノベーションがどれくらいばらつくはずか」を表していて、これも足のすべりの話で使います。

モデルが非線形（回転が入る、ロボットの姿勢など）のときは、その場で線形に近似して同じ式を使います。これが**拡張カルマンフィルタ（EKF）**です。

## 計算1：胴体の速度を、IMUと脚でまぜて出す

いよいよロボットです。4足ロボットが前に歩くときの、胴体の前向きの速度を推定します。1次元だけの、いちばん簡単な版です。

使えるセンサは2つです。

- **IMUの加速度**：積分すれば速度になる。速い動きにすぐついてくる。ただし**バイアス**（ゼロのずれ）があると、積分でずれがたまっていく
- **脚から出した速度**：地面に着いている足は止まっている、と仮定すれば、関節の角度と角速度から胴体の速度が出せる。ずれはたまらない。ただし**雑音が大きい**（足が転がる、関節の角度の誤差、着地の衝撃）

ちょうど得意と不得意が反対です。そこで、状態を「速度 $v$」と「IMUのバイアス $b$」の2つにします。

$$
\text{予測：}\quad v \leftarrow v + (a_\text{IMU} - b)\,\Delta t, \qquad b \leftarrow b
$$

$$
\text{まぜる：}\quad \text{脚から出した速度で } v \text{ を直す}
$$

IMUで先読みして、脚の速度で引き戻す。引き戻しのずれの傾向から、バイアス $b$ も勝手に推定されていきます。

条件は次のとおりです（すべて筆者の仮定）。500 Hzで回し、1.5秒かけて1.5 m/sまで加速、歩くたびに±0.15 m/s揺れ、4.5秒から減速。IMUのバイアス0.08 m/s²、雑音0.3 m/s²。脚の速度の雑音0.15 m/s。

![胴体の速度の推定](/images/robot-kalman-filter/base-velocity.png)

結果です（0.5〜6秒の誤差のRMS、筆者の試算）。

| 方法 | 誤差 | 遅れ |
|---|---|---|
| IMUを積分しただけ | 0.26 m/s（6秒で0.42 m/sずれる） | なし |
| 脚の速度そのまま | 0.15 m/s | なし |
| 脚の速度を5 Hzでローパス | 0.049 m/s | 30 ms |
| カルマンフィルタ | 0.010 m/s | ほぼなし |

赤い線（IMUだけ）は、止まったあともずっと0.4 m/sで走っていることになっています。主に、バイアス0.08 m/s²が6秒で効いた分です（残りは加速度の雑音を積分した分）。灰色（脚だけ）はガタガタです。

オレンジ（ローパス）は一見よさそうですが、下の拡大図を見ると**30 ms遅れて**います。50 Hzの方策から見ると、1.5ステップ前の速度を見ていることになります。ローパスの周波数を1〜20 Hzで振ってみても、いちばん良い8 Hzで0.042 m/sで、カルマンには届きませんでした（筆者の試算）。

青（カルマン）は、IMUで先読みしているので遅れず、脚の速度で引き戻しているのでずれもたまりません。バイアスも0.068 m/s²と推定できました（真値0.08）。**ローパスは「雑音を消すかわりに遅れる」しかできませんが、カルマンフィルタは別のセンサの予測を使って、遅れずに雑音を消せます**。

このフィルタも、しばらく回すとゲインが一定になります。そのときの形は、「脚の速度には時定数およそ0.5秒（約0.3 Hz）のローパス、IMUを積分した速度にはその残りのハイパス」をかけて足したものです（筆者の試算）。正確には、バイアスの推定の分だけ、もう1つ時定数13秒ほどのゆっくりした成分も入っています。これは昔からある**相補フィルタ**（遅いセンサの低い周波数と、速いセンサの高い周波数をつなぐフィルタ）と同じ形です。カルマンフィルタは、そのつなぎ目の周波数を雑音の大きさから決めてくれる、とも言えます。

:::message
**この数字は出来すぎです**
シミュレーションでは、フィルタのモデルと「真の世界」が完全に一致しているので、誤差0.010 m/sと出来すぎの値になっています。とくに効いているのは2つの仮定です。1つは、脚の速度の雑音が毎回ばらばら（前の雑音と無関係）という仮定。実機の雑音は歩くリズムに合わせて波打ちます。もう1つは、IMUが本当の前向きの加速度だけを測るという仮定。実機では、姿勢の推定が少しずれるだけで重力が加速度に漏れます。ほかにも、足が転がる、関節がたわむ、といったモデルに入っていないずれがあります。なお、フィルタに教える雑音の分散（QかRの片方）を4倍や1/4倍にしても、この計算の誤差は0.010〜0.011 m/sでほとんど変わりませんでした（筆者の試算）。モデルが完全に合っているからで、実機ではここの合わせ方が効いてきます。Mini Cheetahの実機で線形カルマンフィルタの速度推定を測った例では、平らな床で前向きの誤差が約0.08 m/sでした（[Jiほか](https://arxiv.org/pdf/2202.05481v2.pdf)）。
:::

実際の脚ロボットの推定器は、この1次元の版を3次元に広げ、姿勢（回転）と、着いている足の位置も状態に入れた拡張カルマンフィルタが基本形です。ETH Zurichの[Bloeschほか（2012）](https://roboticsproceedings.org/rss08/p03.html)は、胴体の姿勢と位置、すべての足の着いた位置を状態に入れ、脚の運動学とIMUをまぜるEKFを示しました。

## 計算2：足がすべると、フィルタはだまされる

脚から速度を出すときの前提は「地面に着いた足は止まっている」でした。凍った床で足が後ろへすべると、この前提がくずれます。

足が後ろへすべると、胴体は**実際より速く進んでいるように見えます**。足が止まっている前提で計算しているので、足が下がった分が、胴体が進んだ分に見えてしまうからです。

3.0〜3.4秒の0.4秒間、足が後ろへ0.6 m/sですべったとします。話を簡単にするため、すべっている間も胴体の本当の速さは変えていません（どちらも筆者の仮定）。

![足がすべったとき](/images/robot-kalman-filter/foot-slip.png)

オレンジのふつうのカルマンフィルタは、すべりの間、脚の速度に引っぱられて0.4 m/sまでずれました（筆者の試算）。すべりが終わってからも、バイアスの推定がくるったせいで、しばらく戻りません。

方策から見ると、「急に速く走っている」と言われたことになります。速すぎると思った方策はブレーキをかけようとして、すべっている床でさらに踏ん張る。転ぶ流れです（筆者の見立て）。

### イノベーションで、外れた測定を見つける

ここで、さっきのイノベーション（測定と予測のずれ）と、そのばらつきの見込み $S$ が役に立ちます。

$$
d^2 = \frac{(y - H\hat{x}^-)^2}{S}
$$

$d^2$ は「このずれは、ふだんのばらつきの何倍か」を表します（マハラノビス距離の2乗）。$d^2 > 9$、つまり3σより外れた測定は、**センサがおかしい**とみなして使わないことにします。

青の線がそれです。すべりの間の測定の74%を捨て、残りはIMUの予測でつなぎました。誤差は最大0.14 m/sまで小さくなりました（筆者の試算）。乱数の種を変えて5回試すと、最大誤差は0.12〜0.21 m/s、捨てた割合は66〜77%でした。

それでも、青い線はすべりの間ずっと少しずつずれていきます。理由はゲートの幅です。ゲートの幅（3σ）はおよそ0.45 m/sで、すべりのずれ0.6 m/sとあまり離れていません。そのため、雑音がたまたまマイナスに出た測定は、ゲートの内側に入って使われてしまいます。こうして通った測定は、その時点の推定値から見て、平均で0.35 m/s上にずれていました（筆者の試算）。この上に偏った測定が、速度の推定を押し上げます。同時にフィルタは「IMUのゼロのずれ（バイアス）は思ったより小さい」と考えて、バイアスの推定を実際より小さくしていきます。そのぶんIMUの加速度を大きめに読むようになり、速度はさらに押し上げられます（すべりの始めの0.075 m/s²から、終わりには0.029 m/s²まで下がりました。真値は0.08）。推定が上にずれるほど、すべっている測定とのずれが小さく見えてゲートを通りやすくなるので、ずれはさらに進みます。すべりが終わってもバイアスのずれが残るので、しばらくは元に戻りません。

実際の推定器では、足の力から「本当に着いているか」の確率を出したり、すべりを見つける専用の仕組みを足したりします。「[Legged Robot State Estimation in Slippery Environments Using Invariant Extended Kalman Filter with Velocity Update](https://arxiv.org/pdf/2104.04238)」という論文があるように、すべりやすい場所向けの推定器そのものが研究の題材になっています。

Mini Cheetahの実機の例でも、線形カルマンフィルタの前向きの速度の誤差は、平らな床の約0.08 m/sから、すべりやすい板（摩擦係数0.22）では約0.16 m/sに増えていて、著者は「足のすべりに弱い」と書いています（[Jiほか](https://arxiv.org/pdf/2202.05481v2.pdf)）。

## 計算3（パワエレ目線）：モータの速度も、カルマンで見る

ここからはモータの話です。ロボットの一番下の層でも、同じ問題があります。**モータの速度も、直接は測っていない**のです。

エンコーダが測るのは角度です。速度は、角度の差を時間で割って出します。エンコーダには刻み（分解能）があるので、遅く回っているほど差分は階段状になります。

1回転4096カウントのエンコーダを1 kHzで読むと、速度の刻みは $2\pi/4096 \div 0.001 = 1.53$ rad/sです。止まりかけのモータの速度は、1.53の整数倍（0、1.53、3.06…）のどれかにしか見えません（筆者の試算）。

ここでパワエレ側の強みが出ます。**モータのトルクは、電流から分かる**のです。減速比が小さい関節なら、そのトルクがほぼそのまま関節の力になる、という話は[ギア比の回](https://zenn.dev/ziyun510/articles/robot-gear-ratio-backdrive)で書きました。モータの電流を「トルクを出す向きの成分」と「それ以外」に分けて制御するのがベクトル制御で、トルクを出す向きの成分を $q$ 軸電流と呼びます（この $q$ は、前の節のモデルの迷い $q$ とは別物です）。永久磁石を回転子の表面に貼ったモータなら、トルクは $q$ 軸電流にほぼ比例します。だから電流指令を「入力 $u$」としてモデルに入れられます。分からないのは負荷のトルクだけなので、それも状態に入れます。

$$
\mathbf{x} = [\theta,\ \omega,\ \tau_\text{負荷}], \qquad
J\dot\omega = \tau_\text{モータ}(\text{電流から}) + \tau_\text{負荷}
$$

$\theta$ は回転子の角度、$\omega$ は回転の速さ、$J$ は回転子の慣性です。ここの $\tau$ はトルクで、前の節の時定数 $\tau$ とは別物です。負荷のトルクは、モータのトルクと同じ向きを正として足しています。

コードでは、この式を1 msごとの式に直して使っています。角度は速度を積分したもの、速度は（モータのトルク＋負荷のトルク）÷ $J$ を積分したもの、負荷のトルクは一定、と考えると、1ステップの間トルクが一定として

$$
F = \begin{bmatrix} 1 & \Delta t & \dfrac{\Delta t^2}{2J} \\ 0 & 1 & \dfrac{\Delta t}{J} \\ 0 & 0 & 1 \end{bmatrix}, \qquad
B = \begin{bmatrix} \dfrac{\Delta t^2}{2J} \\ \dfrac{\Delta t}{J} \\ 0 \end{bmatrix}, \qquad
H = \begin{bmatrix} 1 & 0 & 0 \end{bmatrix}
$$

になります。入力 $u$ は電流から出したモータのトルク、測定はエンコーダの角度です。

4つの方法を比べました。回転子の慣性 $1\times10^{-4}$ kg·m²、モータのトルクは一定分と3 Hzの正弦波、負荷のトルクは一定（−0.01 N·m。回転を止める向き）で未知、という条件です（すべて筆者の仮定）。モータのトルクの一定分と負荷がちょうど打ち消し合うので、速度は0から53 rad/sの間を行き来し、ときどき止まりかけます。

![モータの速度推定](/images/robot-kalman-filter/motor-speed.png)

| 方法 | 誤差（RMS） |
|---|---|
| 角度の差分 | 0.65 rad/s |
| 差分を50 Hzでローパス | 1.29 rad/s |
| カルマン（トルクを知らない） | 0.44 rad/s |
| カルマン（電流からトルクを入れる） | **0.019 rad/s** |

（筆者の試算）

50 Hzのローパスは、ここでも遅れで負けます。加速中は、遅れた分がそのまま誤差になり、差分のままより悪くなりました。周波数を上げれば差分よりは良くなりますが、いちばん良い300 Hzでも0.50 rad/sでした（筆者の試算）。トルクを知らないカルマンは差分よりましですが、加速度が読めないので限界があります。**電流を入力に入れたカルマンは、誤差がトルクを知らないカルマンの1/20以下**です。

これはモータ制御では昔からある考え方で、「外乱オブザーバつきの速度オブザーバ」と同じ構造です。さらに進むと、エンコーダを使わずに電圧と電流だけから回転子の角度と速度を推定する**センサレス制御**になります。1994年には、拡張カルマンフィルタで永久磁石同期モータ（PMSM。ロボットの関節によく使われる、回転子に磁石が入ったモータ）の回転子の位置と速度を推定し、制御用の計算チップ（DSP）で動かした例が発表されています（[Bolognaniほか](https://www.research.unipd.it/handle/11577/171331)）。

AIロボットの話に戻すと、ここにも教訓があります。**「何を入力として知っているか」をモデルに入れると、推定は大きく良くなりうる**。ただしこの計算では、トルクも慣性も正確に分かっていて、摩擦もない、という甘い条件です。トルクの定数や慣性、摩擦がよく分かっているほど効く、と読んでください。脚ロボットでも、モータの電流（＝関節トルク）や、方策が出した指令を推定器に入れる工夫が効く余地がある、というのが筆者の見立てです。

## AIロボットとカルマンフィルタ

ここまでの話を、AIロボットの開発につなげます。

### 1. 方策は、推定器の出力を食べている

学習した方策の入力のうち、胴体の速度や傾きは、実機では推定器の出力です。つまり**方策と推定器はセットで1つの制御器**です。シミュレーションで学習するときは、

- 真の値に雑音とバイアスを足して入れる
- いっそ推定器ごとシミュレーションの中で回し、その出力を方策に入れる

のどちらかをしないと、実機で「初めて見る観測」になります（筆者の見立て）。

### 2. 推定器ごと学習する、という流れ

逆に、推定器もニューラルネットにしてしまう流れがあります。[Jiほか（2022）](https://arxiv.org/pdf/2202.05481v2.pdf)は、Mini Cheetahで方策と状態推定のネットワークを同時に学習させ、どちらも100 Hzで動かしました。推定ネットワークは胴体の速度、足の高さ、足の接地確率などを出します。1回の計算は7 µsで、Mini Cheetahの線形カルマンフィルタ（34 µs）より速かったそうです（デスクトップ向けのCPU、Ryzen 9 5950X の1コアでの比較と読めます）。実機では、平らな床で3.75 m/s、摩擦係数0.22のすべる板の上でも3.54 m/sで走りました（[Jiほか](https://arxiv.org/abs/2202.05481)）。

それでもカルマンフィルタがなくならない理由は、筆者の見立てでは次の3つです。

- **中身が読める**：何を何%信じているかが $K$ と $P$ で見える。おかしいときに理由が追える
- **データが要らない**：モデルとセンサの雑音の大きさが分かれば、学習なしで動く
- **自信も出す**：推定値と一緒に「どれくらい怪しいか」（$P$）が出るので、上の層が「いまは慎重に動こう」と判断に使える

### 3. 大きなモデルの時代でも、下の層は残る

Helixのような視覚言語行動モデルは、7〜9 Hzで考えて200 Hzで動きを出します。その下では、全身制御、関節の制御、電流の制御が、それぞれもっと速い周期で回っています。どの層にも「いまの状態」が要るので、**上がAIになっても、状態推定の係は仕事がなくなりません**。

むしろ、上の層が賢くなるほど、下の層の推定が雑だと足を引っぱります。導入の壁という目線で見ると、「AIは賢いのに実機でふらつく」の原因が、実は推定器にあることは少なくないはずです（筆者の見立て）。

### 4. Q と R のチューニングは、ハイパーパラメータ探し

カルマンフィルタの実務で一番時間がかかるのは、$Q$（モデルの迷い）と $R$（センサの迷い）を決める作業です。$R$ はセンサの値のばらつきを測ればだいたい分かります（ただし脚の速度の雑音は、着地の衝撃や足の転がりから来るので、モーションキャプチャのように本当の速さが分かる場所で歩かせて比べる必要があります）。一方、$Q$ は「モデルがどれくらい外れるか」なので、データを見て調整することになります。

AIエンジニアから見ると、これは**ハイパーパラメータ探し**とほぼ同じです。記録したログで推定器を回し直して、イノベーションが「平均ゼロ」「ばらつきが $S$ どおり（$d^2$ の平均がだいたい1）」「前後の値と無関係（白色）」の3つを満たしているかを見るのが、地味ですが確実な確認方法です。

## 勉強の道筋

「普通に勉強したい」人向けに、この記事のあとに進む順番を置いておきます。

1. **1次元のカルマンフィルタ**：この記事の式を、自分で紙に書いて導く。$K = P^-/(P^-+r)$ の意味が腹に落ちるまで
2. **行列のカルマンフィルタ**：計算1のコードの $F, B, H, Q, R$ を自分のロボットの値に変えてみる
3. **拡張カルマンフィルタ（EKF）**：姿勢（回転）を状態に入れる。回転の扱いでつまずくので、クォータニオンか回転行列の基礎を先に
4. **脚ロボットの推定器**：[Bloeschほか](https://roboticsproceedings.org/rss08/p03.html)の、足の位置を状態に入れるEKF。そこから、すべりに強い推定器（[すべりやすい場所向けの不変EKFの論文](https://arxiv.org/pdf/2104.04238)）へ
5. **学習との組み合わせ**：[Jiほか](https://arxiv.org/abs/2202.05481)の、方策と推定器の同時学習

モータ制御の人は、3のあとに**センサレス制御のEKF**（[Bolognaniほか](https://www.research.unipd.it/handle/11577/171331)）を読むと、「ロボットの胴体」と「モータの回転子」が同じ問題だと分かって面白いはずです。

## まとめ

- ロボットの制御は、7〜9 Hzで考える大きなモデルから、数十kHzの電流制御まで、何層にも重なっている。内側ほど速い、カスケード制御の形
- どの層も「いまの状態」を欲しがるが、胴体の速度もモータの速度も、どのセンサも直接は測っていない。推定して配る係が要る
- カルマンフィルタは「予測して、測って、まぜる」のくり返し。カルマンゲインは、誤差の分散をいちばん小さくするまぜ方。1次元の定常では「雑音の大きさから自動で決まるローパスの時定数」、2つのセンサをまぜるときは相補フィルタと同じ形になる
- IMUで先読みし、脚の速度で引き戻すと、ローパスのような遅れなしに雑音が消せる（簡単なモデルで誤差0.049 m/s → 0.010 m/s、筆者の試算）
- 足がすべると、脚の速度にだまされる。イノベーションの大きさで外れた測定を捨てると、ずれは0.40 m/s → 0.14 m/sに減った。ただし捨て損ねた測定でじわじわずれる（筆者の試算）
- モータの速度推定では、電流からトルクを入れるだけで誤差が1/20以下になった（筆者の試算）。知っている入力をモデルに入れると、推定は大きく良くなりうる（モデルが正確なほど）
- 方策と推定器はセットで1つの制御器。シミュレーションでは推定器の雑音・遅れ・大外れも一緒に入れて学習する

:::message
**実機に載せる前の確認リスト**
- 方策の入力のうち、実機では推定値になるものはどれか、一覧にしたか
- その推定値の雑音・遅れ・バイアスを測ったか。シミュレーションに入れたか
- 推定器のローパスの遅れが、方策の1ステップに対してどれくらいか計算したか
- 足がすべったとき、推定器がどれだけ外れるかを、ログで見たか
- イノベーションが偏っていないか（$Q$ と $R$ が合っているか）を確認したか
- モータの電流や方策の指令のように、「知っている入力」を推定器に入れられないか考えたか
:::

モータ側の話では、エンコーダの雑音そのものと、電流ループのゲインの決め方も、今後この連載で書く予定です。

## 計算コード

numpyで計算し、matplotlibが入っていれば記事の5枚の図も描きます（`python3 kalman_robot.py 出力先のフォルダ`）。「仮定」と書いた値を、自分のロボットの値に変えて試してみてください。乱数の種を変えると、細かい数字は少し変わります。

```python
# kalman_robot.py
# 「ロボットは自分の速さを知らない」の計算コード。
# numpy で計算し、matplotlib があれば図も描きます（無ければ図は飛ばします）。
# 「仮定」と書いた値は筆者の仮定です。自分のロボットの値に置き換えて使ってください。
import numpy as np

RNG = np.random.default_rng(0)  # 乱数の種。変えると細かい数字が少し変わります


def rms(e):
    return float(np.sqrt(np.mean(np.square(e))))


# ---------------------------------------------------------------
# 1. カルマンゲインの直感：1次元で「予測の迷い」と「測定の迷い」を比べる
#    状態 x はランダムウォーク（1ステップで分散 q だけ迷いが増える）
#    測定 y = x + 雑音（分散 r）
#    定常状態では、予測後の分散 P⁻ は (P⁻)² − q P⁻ − q r = 0 の正の解
#    （P⁻ = P + q と P = P⁻ r / (P⁻ + r) から P を消すと出る）
#    K = P⁻ / (P⁻ + r)。K が小さいほど「測定を少しずつしか信じない」
#    定常のカルマンフィルタは x̂ ← x̂ + K (y − x̂) で、これは1次のローパスと同じ形
#    前の推定値の重みが1ステップごとに (1 − K) 倍になるので、(1 − K) = exp(−dt/τ) から τ = −dt / ln(1 − K)
#    （K が小さいときは τ ≈ dt / K）。ln は自然対数
# ---------------------------------------------------------------
def steady_gain(q, r):
    Pm = (q + np.sqrt(q * q + 4 * q * r)) / 2
    return Pm / (Pm + r)


print("== 1. 定常カルマンゲインと、同じ働きのローパスの時定数（dt = 2 ms） ==")
DT_GAIN = 0.002
for ratio in [1e-4, 1e-3, 1e-2, 1e-1, 1, 10]:
    K = steady_gain(ratio, 1.0)
    tau = -DT_GAIN / np.log(1 - K) if K < 1 else 0.0
    print(f"q/r = {ratio:7.0e}  K = {K:.3f}  ローパスの時定数 {tau*1000:7.1f} ms")


# ---------------------------------------------------------------
# 2. 胴体の前後の速度を推定する（IMU ＋ 脚の運動学）
#    500 Hz で回す。真の速度：1.5 s で 0→1.5 m/s、歩くたびに ±0.15 m/s 揺れ、
#    4.5 s から減速（筆者の仮定の動き）
#    IMU の加速度：真値 ＋ バイアス 0.08 m/s² ＋ 雑音 σ 0.3 m/s²（仮定）
#    脚から出す速度（足が止まっている前提で関節角度から計算）：真値 ＋ 雑音 σ 0.15 m/s（仮定）
#    カルマンフィルタの状態は [速度 v, 加速度バイアス b]
#      予測： v ← v + (a_imu − b) dt,  b ← b
#      更新： 脚の速度で v を直す
# ---------------------------------------------------------------
DT = 0.002
T_END = 6.0
t = np.arange(0, T_END, DT)
n = len(t)

ACC_BIAS = 0.08      # IMU の加速度バイアス [m/s²]（仮定）
ACC_SIG = 0.3        # IMU の加速度の雑音 [m/s²]（仮定、足が着くときの振動を含む）
LEG_SIG = 0.15       # 脚から出した速度の雑音 [m/s]（仮定）
STEP_HZ = 2.0        # 歩くリズム [Hz]（仮定）


def true_velocity(t):
    v = np.where(t < 1.5, t / 1.5 * 1.5, 1.5)
    v = np.where(t > 4.5, np.clip(1.5 - (t - 4.5) / 1.0 * 1.5, 0, None), v)
    sway = 0.15 * np.sin(2 * np.pi * STEP_HZ * t) * np.clip(v / 1.5, 0, 1)
    return v + sway


v_true = true_velocity(t)
a_true = np.gradient(v_true, DT)
a_imu = a_true + ACC_BIAS + RNG.normal(0, ACC_SIG, n)
v_leg_clean = v_true + RNG.normal(0, LEG_SIG, n)

# 3章で使う「足がすべる」区間：3.0〜3.4 s、足が後ろへ 0.6 m/s ですべる（仮定）
SLIP_T0, SLIP_T1, SLIP_V = 3.0, 3.4, 0.6
slip = (t >= SLIP_T0) & (t < SLIP_T1)


def imu_only(a):
    return np.cumsum(a) * DT


def lowpass(y, fc):
    alpha = DT / (DT + 1 / (2 * np.pi * fc))
    out = np.zeros_like(y)
    for k in range(1, len(y)):
        out[k] = out[k - 1] + alpha * (y[k] - out[k - 1])
    return out


def kalman_velocity(a, y, gate=None, qs=1.0, rs=1.0):
    """状態 [v, b]。gate を与えると、測定の外れ具合（マハラノビス距離²）が
    gate を超えた測定は使わない（＝すべった足を信じない）"""
    x = np.zeros(2)
    P = np.diag([1.0, 0.1])
    F = np.array([[1.0, -DT], [0.0, 1.0]])
    B = np.array([DT, 0.0])
    Q = qs * np.diag([(ACC_SIG * DT) ** 2, (1e-3) ** 2 * DT])  # バイアスはゆっくり動くだけ（仮定）
    H = np.array([[1.0, 0.0]])
    R = rs * LEG_SIG ** 2
    vs, bs, used = np.zeros(len(a)), np.zeros(len(a)), np.ones(len(a), bool)
    for k in range(len(a)):
        x = F @ x + B * a[k]
        P = F @ P @ F.T + Q
        nu = y[k] - x[0]
        S = (H @ P @ H.T)[0, 0] + R
        if gate is not None and nu * nu / S > gate:
            used[k] = False
        else:
            Kg = (P @ H.T)[:, 0] / S
            x = x + Kg * nu
            P = (np.eye(2) - np.outer(Kg, H)) @ P
        vs[k], bs[k] = x
    return vs, bs, used


v_imu = imu_only(a_imu)
v_lpf = lowpass(v_leg_clean, 5.0)
v_kf, b_kf, _ = kalman_velocity(a_imu, v_leg_clean)
after = t > 0.5  # 最初の 0.5 s は立ち上がりなので除く


def lag_ms(est):
    """推定がどれだけ遅れているか：真値とずらして相関が最大になる遅れ"""
    best, arg = -1, 0
    for d in range(0, 100):
        c = np.corrcoef(v_true[after][: len(v_true[after]) - d], est[after][d:])[0, 1]
        if c > best:
            best, arg = c, d
    return arg * DT * 1000


print("\n== 2. 胴体の速度の推定誤差（0.5〜6 s の RMS） ==")
print(f"IMU を積分しただけ      {rms(v_imu[after]-v_true[after]):.3f} m/s  "
      f"（6 s 後のずれ {v_imu[-1]-v_true[-1]:+.2f} m/s）")
print(f"脚の速度そのまま        {rms(v_leg_clean[after]-v_true[after]):.3f} m/s")
print(f"脚の速度を 5 Hz ローパス {rms(v_lpf[after]-v_true[after]):.3f} m/s  遅れ {lag_ms(v_lpf):.0f} ms")
best = min((rms(lowpass(v_leg_clean, fc)[after] - v_true[after]), fc) for fc in [1, 2, 3, 5, 8, 10, 15, 20])
print(f"（ローパスの周波数を 1〜20 Hz で振ったときの最良：{best[1]} Hz で {best[0]:.3f} m/s）")
print(f"カルマンフィルタ        {rms(v_kf[after]-v_true[after]):.3f} m/s  遅れ {lag_ms(v_kf):.0f} ms")
print(f"推定したバイアス        {b_kf[-1]:.3f} m/s²（真値 {ACC_BIAS}）")
# フィルタに教える雑音の大きさ（分散）を変えてみる
for qs, rs in [(1, 4), (1, 0.25), (4, 1), (0.25, 1)]:
    v_, _, _ = kalman_velocity(a_imu, v_leg_clean, qs=qs, rs=rs)
    print(f"  Q×{qs:<4} R×{rs:<4} → {rms(v_[after]-v_true[after]):.4f} m/s")

# 定常のゲインと、相補フィルタとしての時定数
Fv = np.array([[1.0, -DT], [0.0, 1.0]])
Qv = np.diag([(ACC_SIG * DT) ** 2, (1e-3) ** 2 * DT])
Hv = np.array([[1.0, 0.0]])
Pv = np.diag([1.0, 0.1])
for _ in range(300000):
    Pv = Fv @ Pv @ Fv.T + Qv
    Kv = (Pv @ Hv.T)[:, 0] / ((Hv @ Pv @ Hv.T)[0, 0] + LEG_SIG ** 2)
    Pv = (np.eye(2) - np.outer(Kv, Hv)) @ Pv
poles = np.log(np.abs(np.linalg.eigvals((np.eye(2) - np.outer(Kv, Hv)) @ Fv))) / DT
print(f"定常ゲイン K = [{Kv[0]:.5f}, {Kv[1]:.5f}]、"
      f"ゆっくり成分の時定数 {sorted(-1/poles)[0]:.2f} s と {sorted(-1/poles)[1]:.1f} s")


# ---------------------------------------------------------------
# 3. 足がすべると：脚から出した速度が、すべった分だけ大きく出る
#    （足が止まっている前提で計算しているので、足が後ろへすべると胴体が速く見える）
#    ふつうのカルマンフィルタ と、外れた測定を捨てるカルマンフィルタ（ゲート 3σ ⇔ 9）を比べる
# ---------------------------------------------------------------
v_leg_slip = v_leg_clean + np.where(slip, SLIP_V, 0.0)
v_kf_s, _, _ = kalman_velocity(a_imu, v_leg_slip)
v_kf_g, _, used = kalman_velocity(a_imu, v_leg_slip, gate=9.0)
win = (t >= SLIP_T0) & (t < SLIP_T1 + 0.3)
print("\n== 3. 足が 0.4 s すべったとき（3.0〜3.7 s の最大誤差） ==")
print(f"ふつうのカルマンフィルタ  最大 {np.max(np.abs(v_kf_s-v_true)[win]):.2f} m/s")
print(f"外れを捨てるカルマン      最大 {np.max(np.abs(v_kf_g-v_true)[win]):.2f} m/s  "
      f"（すべり中に捨てた測定 {100*np.mean(~used[slip]):.0f} %）")
# 捨て損ねた測定は、雑音がたまたまマイナスに出て 3σ の内側に入ったもの。ずれは上に偏っている
passed = slip & used
print(f"すべり中に通ってしまった測定のずれの平均 {np.mean((v_leg_slip - v_kf_g)[passed]):+.2f} m/s"
      f"（推定値から見たずれ。ゲートの幅 3√R ≈ {3*LEG_SIG:.2f} m/s、すべりのずれ {SLIP_V} m/s）")
# 乱数の種を変えると、どれくらい変わるか
res = []
for seed in range(1, 6):
    r = np.random.default_rng(seed)
    a_s = a_true + ACC_BIAS + r.normal(0, ACC_SIG, n)
    y_s = v_true + r.normal(0, LEG_SIG, n) + np.where(slip, SLIP_V, 0.0)
    vg, _, ug = kalman_velocity(a_s, y_s, gate=9.0)
    res.append((np.max(np.abs(vg - v_true)[win]), 100 * np.mean(~ug[slip])))
print(f"乱数の種 1〜5：外れを捨てるカルマンの最大誤差 {min(x[0] for x in res):.2f}〜{max(x[0] for x in res):.2f} m/s、"
      f"捨てた割合 {min(x[1] for x in res):.0f}〜{max(x[1] for x in res):.0f} %")
print(f"（参考）すべりの間、脚の速度は {SLIP_V} m/s 多く出ている")


# ---------------------------------------------------------------
# 4. パワエレ目線：モータの速度もカルマンで見る
#    回転子の慣性 J = 1e-4 kg·m²（仮定）、エンコーダ 4096 カウント/回転、1 kHz で読む（仮定）
#    モータのトルクは 0.01 N·m ＋ 0.05 N·m の正弦波、負荷のトルク −0.01 N·m（仮定）。
#    モータのトルクは電流指令から分かるが、負荷のトルクは分からない前提
#    比べるもの：①角度の差分 ②差分を 50 Hz ローパス
#               ③カルマン（トルクを知らない：速度はランダムウォーク）
#               ④カルマン（電流から出したトルクを入力に使う：分からない負荷トルクも状態に入れる）
#    負荷トルクは、モータのトルクと同じ向きを正とする（ここでは −0.01 N·m で、回転を止める向き）
# ---------------------------------------------------------------
J = 1e-4
CPR = 4096
DTM = 0.001
TM_END = 1.0
SUB = 20  # 真の運動は 20 倍細かく積分
tm = np.arange(0, TM_END, DTM)
m = len(tm)
TQ_OFS, TQ_AMP, TQ_LOAD = 0.01, 0.05, -0.01
th, om = 0.0, 0.0
theta_true, omega_true, tq_cmd = np.zeros(m), np.zeros(m), np.zeros(m)
for k in range(m):
    tau = TQ_OFS + TQ_AMP * np.sin(2 * np.pi * 3 * tm[k])
    tq_cmd[k] = tau
    for _ in range(SUB):
        om += (tau + TQ_LOAD) / J * DTM / SUB
        th += om * DTM / SUB
    theta_true[k], omega_true[k] = th, om
q = 2 * np.pi / CPR
theta_meas = np.floor(theta_true / q) * q
w_diff = np.diff(theta_meas, prepend=0.0) / DTM
alpha_m = DTM / (DTM + 1 / (2 * np.pi * 50))
w_lpf = np.zeros(m)
for k in range(1, m):
    w_lpf[k] = w_lpf[k - 1] + alpha_m * (w_diff[k] - w_lpf[k - 1])


def kalman_motor(use_torque):
    R = q * q / 12  # 量子化の雑音の分散
    if use_torque:
        # 状態 [θ, ω, 負荷トルク τ_負荷]。J dω/dt = τ_モータ + τ_負荷 を 1 ms ごとに離散化
        x = np.zeros(3)
        P = np.diag([R, 1.0, 1e-4])
        F = np.array([[1, DTM, DTM**2 / (2 * J)], [0, 1, DTM / J], [0, 0, 1]])
        B = np.array([DTM**2 / (2 * J), DTM / J, 0])
        Q = np.diag([1e-12, 1e-6, (1e-3) ** 2 * DTM])
        H = np.array([1.0, 0, 0])
    else:
        # 状態 [θ, ω]。加速度が分からないので ω の迷いを大きく見積もる
        x = np.zeros(2)
        P = np.diag([R, 1.0])
        F = np.array([[1, DTM], [0, 1]])
        B = np.zeros(2)
        Q = np.diag([1e-12, (TQ_AMP / J * DTM) ** 2])
        H = np.array([1.0, 0])
    w = np.zeros(m)
    for k in range(m):
        x = F @ x + B * tq_cmd[k]  # この1 msに流すトルク
        P = F @ P @ F.T + Q
        S = H @ P @ H + R
        Kg = P @ H / S
        x = x + Kg * (theta_meas[k] - H @ x)
        P = P - np.outer(Kg, H @ P)
        w[k] = x[1]
    return w


w_kf0 = kalman_motor(False)
w_kf1 = kalman_motor(True)
aft = tm > 0.1
print(f"\n== 4. モータの速度推定（{CPR} カウント/回転、1 kHz、0.1〜1 s の RMS） ==")
print(f"速度の量子化の刻み {q/DTM:.2f} rad/s")
def lpf_m(fc):
    a = DTM / (DTM + 1 / (2 * np.pi * fc))
    o = np.zeros(m)
    for k in range(1, m):
        o[k] = o[k - 1] + a * (w_diff[k] - o[k - 1])
    return o


bestm = min((rms(lpf_m(fc)[aft] - omega_true[aft]), fc) for fc in [20, 50, 100, 150, 200, 300, 500])
for name, w in [("角度の差分", w_diff), ("差分を 50 Hz ローパス", w_lpf),
                ("カルマン（トルクを知らない）", w_kf0), ("カルマン（電流からトルクを入れる）", w_kf1)]:
    print(f"{name:20s} {rms(w[aft]-omega_true[aft]):.3f} rad/s")
print(f"（差分のローパスを 20〜500 Hz で振ったときの最良：{bestm[1]} Hz で {bestm[0]:.3f} rad/s）")


# ---------------------------------------------------------------
# 図（matplotlib があるときだけ）
# ---------------------------------------------------------------
def plots(outdir="."):
    try:
        import matplotlib
        matplotlib.use("Agg")
        import matplotlib.pyplot as plt
        from matplotlib.patches import FancyBboxPatch
    except ImportError:
        print("\n(matplotlib が無いので図は飛ばします)")
        return
    import os
    import logging
    from matplotlib import font_manager
    logging.getLogger("matplotlib.font_manager").setLevel(logging.ERROR)
    have = {f.name for f in font_manager.fontManager.ttflist}
    jp = [f for f in ("Noto Sans CJK JP", "IPAexGothic", "IPAGothic", "Hiragino Sans",
                      "Yu Gothic", "WenQuanYi Zen Hei") if f in have]
    plt.rcParams["font.family"] = jp + ["sans-serif"]
    plt.rcParams["font.size"] = 13
    plt.rcParams["axes.unicode_minus"] = False
    C = dict(blue="#1d4e89", orange="#f2a33a", red="#c0392b", gray="#8a8a8a",
             green="#2e8b57", purple="#6c3fa0")

    # 図1: 制御の全体像（層と周期）
    layers = [
        ("言葉と画像で考える", "大きな視覚言語モデル", "7〜9 Hz", "何をするか"),
        ("動きを出す方策", "学習した方策 / MPC", "30〜200 Hz", "手先・胴体の目標"),
        ("全身制御", "WBC（力の配分）", "500 Hz", "各関節のトルク指令"),
        ("関節の制御", "関節の PD・トルク制御", "40 kHz", "電流指令"),
        ("電流の制御", "ベクトル制御・PWM", "40 kHz", "インバータのスイッチ"),
    ]
    fig, ax = plt.subplots(figsize=(11, 6.6))
    ax.set_xlim(0, 11)
    ax.set_ylim(0, 6.6)
    ax.axis("off")
    cols = [C["purple"], C["blue"], C["green"], C["orange"], C["red"]]
    for i, (name, what, hz, out) in enumerate(layers):
        y = 5.6 - i * 1.15
        ax.add_patch(FancyBboxPatch((0.2, y - 0.42), 7.3, 0.84,
                                    boxstyle="round,pad=0.02,rounding_size=0.12",
                                    fc=cols[i], ec="none", alpha=0.9))
        ax.text(0.45, y + 0.12, name, color="white", fontsize=15, weight="bold", va="center")
        ax.text(0.45, y - 0.22, what, color="white", fontsize=11.5, va="center")
        ax.text(3.75, y, hz, color="white", fontsize=16, weight="bold", va="center")
        ax.text(5.15, y, "→ " + out, color="white", fontsize=10.5, va="center", wrap=True)
        ax.annotate("", xy=(7.55, y), xytext=(8.25, y),
                    arrowprops=dict(arrowstyle="-|>", color="#444", lw=1.8))
    ax.add_patch(FancyBboxPatch((8.3, 0.75), 2.5, 5.3,
                                boxstyle="round,pad=0.02,rounding_size=0.15",
                                fc="#f4f4f4", ec="#444", lw=2))
    ax.text(9.55, 5.55, "状態推定", ha="center", fontsize=16, weight="bold")
    ax.text(9.55, 5.1, "カルマンフィルタ", ha="center", fontsize=13, color=C["red"], weight="bold")
    ax.text(9.55, 3.4, "IMU\nエンコーダ\n電流\n足の接地\nカメラ", ha="center",
            fontsize=12, linespacing=1.6)
    ax.text(9.55, 1.3, "↓ 全部まぜて\n「いまの状態」\nを各層に配る", ha="center", fontsize=11.5)
    ax.text(0.2, 6.35, "上の層ほどゆっくり、下の層ほど速い", fontsize=13, color="#333")
    ax.text(0.2, 0.25, "周期は例。7〜9 Hz・200 Hz は Figure Helix、30 Hz・500 Hz・40 kHz は Mini Cheetah"
            "（関節のPDと電流制御は同じ 40 kHz のループ）", fontsize=9.5, color="#555")
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "control-layers.png"), dpi=150)
    plt.close(fig)

    # 図2: カルマンゲインと時定数
    ratios = np.logspace(-5, 1, 200)
    Ks = steady_gain(ratios, 1.0)
    taus = -DT_GAIN / np.log(1 - np.minimum(Ks, 0.9999)) * 1000
    fig, ax1 = plt.subplots(figsize=(9, 4.8))
    ax1.semilogx(ratios, Ks, color=C["blue"], lw=2.5)
    ax1.set_xlabel("予測の迷い q ÷ 測定の迷い r")
    ax1.set_ylabel("カルマンゲイン K", color=C["blue"])
    ax1.set_ylim(0, 1)
    ax2 = ax1.twinx()
    ax2.loglog(ratios, taus, color=C["orange"], lw=2.5, ls="--")
    ax2.set_ylabel("同じ働きのローパスの時定数 [ms]（2 ms 周期）", color=C["orange"])
    ax1.annotate("測定を疑う → 予測に頼る\n（ゆっくり、なめらか）", xy=(1e-4, 0.012),
                 xytext=(1.5e-5, 0.32), fontsize=12,
                 arrowprops=dict(arrowstyle="->", color="#333"))
    ax1.annotate("測定を信じる → すぐ追う\n（雑音も通す）", xy=(3, 0.79),
                 xytext=(2e-3, 0.72), fontsize=12,
                 arrowprops=dict(arrowstyle="->", color="#333"))
    ax1.grid(True, which="both", alpha=0.3)
    ax1.set_title("カルマンゲインは「どっちを信じるか」のつまみ")
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "kalman-gain.png"), dpi=150)
    plt.close(fig)

    # 図3: 胴体の速度推定
    fig, axs = plt.subplots(2, 1, figsize=(10, 7.2), gridspec_kw=dict(height_ratios=[3, 2]))
    ax = axs[0]
    ax.plot(t, v_leg_clean, color=C["gray"], lw=0.6, alpha=0.6, label="脚の速度そのまま")
    ax.plot(t, v_imu, color=C["red"], lw=2, label="IMU を積分しただけ")
    ax.plot(t, v_lpf, color=C["orange"], lw=2, label="脚の速度を 5 Hz ローパス")
    ax.plot(t, v_kf, color=C["blue"], lw=2, label="カルマンフィルタ")
    ax.plot(t, v_true, color="black", lw=1.5, ls="--", label="真の速度")
    ax.set_ylabel("前向きの速度 [m/s]")
    ax.set_ylim(-0.6, 2.4)
    ax.legend(loc="upper right", fontsize=10.5, ncol=2)
    ax.grid(alpha=0.3)
    ax.set_title("胴体の速さは、どのセンサも直接は測れない")
    ax = axs[1]
    z = (t > 2.0) & (t < 3.0)
    ax.plot(t[z], v_true[z], color="black", lw=1.5, ls="--", label="真の速度")
    ax.plot(t[z], v_lpf[z], color=C["orange"], lw=2, label="5 Hz ローパス（遅れる）")
    ax.plot(t[z], v_kf[z], color=C["blue"], lw=2, label="カルマン（IMUで先読み）")
    ax.set_xlabel("時間 [s]")
    ax.set_ylabel("拡大 [m/s]")
    ax.legend(loc="lower right", fontsize=10.5)
    ax.grid(alpha=0.3)
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "base-velocity.png"), dpi=150)
    plt.close(fig)

    # 図4: 足がすべったとき
    fig, ax = plt.subplots(figsize=(10, 5))
    z = (t > 2.5) & (t < 4.2)
    ax.axvspan(SLIP_T0, SLIP_T1, color=C["red"], alpha=0.12)
    ax.text(SLIP_T0 + 0.02, 2.25, "足がすべっている", color=C["red"], fontsize=12)
    ax.plot(t[z], v_leg_slip[z], color=C["gray"], lw=0.6, alpha=0.6, label="脚の速度（すべり分だけ多い）")
    ax.plot(t[z], v_kf_s[z], color=C["orange"], lw=2.2, label="ふつうのカルマン（だまされる）")
    ax.plot(t[z], v_kf_g[z], color=C["blue"], lw=2.2, label="外れを捨てるカルマン")
    ax.plot(t[z], v_true[z], color="black", lw=1.5, ls="--", label="真の速度")
    ax.set_xlabel("時間 [s]")
    ax.set_ylabel("前向きの速度 [m/s]")
    ax.set_ylim(0.6, 2.4)
    ax.legend(loc="lower right", fontsize=10.5)
    ax.grid(alpha=0.3)
    ax.set_title("「足は止まっている」という前提がくずれると")
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "foot-slip.png"), dpi=150)
    plt.close(fig)

    # 図5: モータの速度推定（上：全体、下：止まりかけを拡大）
    fig, axs = plt.subplots(2, 1, figsize=(10, 7.2), gridspec_kw=dict(height_ratios=[3, 2]))
    for ax, (t0, t1) in zip(axs, [(0.30, 0.55), (0.315, 0.355)]):
        z = (tm > t0) & (tm < t1)
        ax.plot(tm[z], w_diff[z], color=C["gray"], lw=1.0, label="角度の差分（階段状）")
        ax.plot(tm[z], w_lpf[z], color=C["orange"], lw=2, label="差分を 50 Hz ローパス")
        ax.plot(tm[z], w_kf0[z], color=C["green"], lw=2, label="カルマン（トルクを知らない）")
        ax.plot(tm[z], w_kf1[z], color=C["blue"], lw=2.2, label="カルマン（電流からトルクを入れる）")
        ax.plot(tm[z], omega_true[z], color="black", lw=1.5, ls="--", label="真の速度")
        ax.grid(alpha=0.3)
        ax.set_ylabel("モータの速度 [rad/s]")
    axs[0].legend(loc="upper left", fontsize=10, ncol=2)
    axs[0].set_title(f"エンコーダ {CPR} カウント/回転を 1 kHz で読むと")
    axs[1].set_ylabel("拡大 [rad/s]")
    axs[1].set_xlabel("時間 [s]")
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "motor-speed.png"), dpi=150)
    plt.close(fig)
    print(f"\n図を {os.path.abspath(outdir)} に保存しました")


if __name__ == "__main__":
    import sys
    plots(sys.argv[1] if len(sys.argv) > 1 else ".")
```

実行すると、次のように出ます。

```text
== 1. 定常カルマンゲインと、同じ働きのローパスの時定数（dt = 2 ms） ==
q/r =   1e-04  K = 0.010  ローパスの時定数   200.0 ms
q/r =   1e-03  K = 0.031  ローパスの時定数    63.2 ms
q/r =   1e-02  K = 0.095  ローパスの時定数    20.0 ms
q/r =   1e-01  K = 0.270  ローパスの時定数     6.4 ms
q/r =   1e+00  K = 0.618  ローパスの時定数     2.1 ms
q/r =   1e+01  K = 0.916  ローパスの時定数     0.8 ms

== 2. 胴体の速度の推定誤差（0.5〜6 s の RMS） ==
IMU を積分しただけ      0.260 m/s  （6 s 後のずれ +0.42 m/s）
脚の速度そのまま        0.149 m/s
脚の速度を 5 Hz ローパス 0.049 m/s  遅れ 30 ms
（ローパスの周波数を 1〜20 Hz で振ったときの最良：8 Hz で 0.042 m/s）
カルマンフィルタ        0.010 m/s  遅れ 0 ms
推定したバイアス        0.068 m/s²（真値 0.08）
  Q×1    R×4    → 0.0099 m/s
  Q×1    R×0.25 → 0.0109 m/s
  Q×4    R×1    → 0.0109 m/s
  Q×0.25 R×1    → 0.0099 m/s
定常ゲイン K = [0.00414, -0.00030]、ゆっくり成分の時定数 0.50 s と 13.4 s

== 3. 足が 0.4 s すべったとき（3.0〜3.7 s の最大誤差） ==
ふつうのカルマンフィルタ  最大 0.40 m/s
外れを捨てるカルマン      最大 0.14 m/s  （すべり中に捨てた測定 74 %）
すべり中に通ってしまった測定のずれの平均 +0.35 m/s（推定値から見たずれ。ゲートの幅 3√R ≈ 0.45 m/s、すべりのずれ 0.6 m/s）
乱数の種 1〜5：外れを捨てるカルマンの最大誤差 0.12〜0.21 m/s、捨てた割合 66〜77 %
（参考）すべりの間、脚の速度は 0.6 m/s 多く出ている

== 4. モータの速度推定（4096 カウント/回転、1 kHz、0.1〜1 s の RMS） ==
速度の量子化の刻み 1.53 rad/s
角度の差分                0.645 rad/s
差分を 50 Hz ローパス       1.287 rad/s
カルマン（トルクを知らない）       0.441 rad/s
カルマン（電流からトルクを入れる）    0.019 rad/s
（差分のローパスを 20〜500 Hz で振ったときの最良：300 Hz で 0.498 rad/s）

図を （出力先のフォルダ） に保存しました
```

## 参考

- [N. Rudin ほか, "Learning to Walk in Minutes Using Massively Parallel Deep Reinforcement Learning", CoRL（2021）](https://ar5iv.labs.arxiv.org/html/2109.11978)
- [Figure, "Helix: A Vision-Language-Action Model for Generalist Humanoid Control"](https://figure.ai/news/helix)
- [D. Kim ほか, "Highly Dynamic Quadruped Locomotion via Whole-Body Impulse Control and Model Predictive Control", arXiv:1909.06586（2019）](https://ar5iv.labs.arxiv.org/html/1909.06586)
- [P. M. Wensing ほか, "Proprioceptive Actuator Design in the MIT Cheetah", IEEE Transactions on Robotics（2017）](https://fab.cba.mit.edu/classes/865.18/motion/papers/mit-cheetah-actuator.pdf)
- [M. Bloesch ほか, "State Estimation for Legged Robots: Consistent Fusion of Leg Kinematics and IMU", RSS（2012）](https://roboticsproceedings.org/rss08/p03.html)
- [G. Ji ほか, "Concurrent Training of a Control Policy and a State Estimator for Dynamic and Robust Legged Locomotion", arXiv:2202.05481（2022）](https://arxiv.org/abs/2202.05481)
- [S. Teng, M. W. Mueller, K. Sreenath, "Legged Robot State Estimation in Slippery Environments Using Invariant Extended Kalman Filter with Velocity Update", arXiv:2104.04238](https://arxiv.org/pdf/2104.04238)
- [S. Bolognani, R. Oboe, M. Zigliotto, "DSP-based Extended Kalman Filter estimation of speed and rotor position of a PM Synchronous motor", IECON（1994）](https://www.research.unipd.it/handle/11577/171331)
- [R. E. Kalman, "A New Approach to Linear Filtering and Prediction Problems", Transactions of the ASME, Journal of Basic Engineering, 82, 35–45（1960）](https://www.cs.unc.edu/~welch/kalman/kalmanPaper.html)
- [B. Katz, "A Low Cost Modular Actuator for Dynamic Robots", MIT 修士論文（2018）](https://dspace.mit.edu/bitstream/handle/1721.1/118671/1057343368-MIT.pdf)
- [NASA, "Math Invented for Moon Landing Helps Your Flight Arrive on Time"](https://www.nasa.gov/feature/ames/math-invented-for-moon-landing-helps-your-flight-arrive-on-time)
- 本連載: [ギア比を上げると、ロボットは蹴られても逃げられない](https://zenn.dev/ziyun510/articles/robot-gear-ratio-backdrive)、[ロボットの関節はなぜパンケーキなのか](https://zenn.dev/ziyun510/articles/robot-joint-pancake-motor)、[ロボットはなぜ48Vなのか](https://zenn.dev/ziyun510/articles/humanoid-48v)
