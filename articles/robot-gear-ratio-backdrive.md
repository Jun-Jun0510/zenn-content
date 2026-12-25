---
title: "⚙️ギア比を上げると、ロボットは蹴られても逃げられない ── 減速比とバックドライブの算数"
emoji: "⚙️"
type: "tech"
topics: ["robotics", "motor", "hardware", "python", "mujoco"]
published: true
published_at: 2026-12-25 12:00
---

動画でも見られます（6分24秒）。

@[youtube](VNjncqz3nMk)

## はじめに：トルクが足りないなら、ギアを足せばいい？

ロボットの関節のトルクが足りないとき、真っ先に思いつく手はこれです。

「減速比を10倍にすれば、トルクも10倍。モータはそのままでいい」

計算は合っています。産業用ロボットのアームは、実際に減速比100前後の減速機を関節に入れて、小さなモータで重いものを持ち上げています。

ところが、4足ロボットや人型ロボットの脚を開けると、減速比は**6前後**です。MITの4足ロボット「MIT Cheetah」は5.8（[Wensingほか](https://fab.cba.mit.edu/classes/865.18/motion/papers/mit-cheetah-actuator.pdf)）、Unitreeの関節モータGO-M8010-6は6.33です（[Unitree](https://unitree.com/go1/motor)）。わざわざモータを大きくして、ギアを小さくしています。

なぜでしょうか。答えを一言で言うと、**減速比を上げた関節は、外から押されても動かない**からです。人がぶつかっても逃げない。足が地面に当たった衝撃も逃がさない。そして、モータの電流から「いま関節にどれだけ力がかかっているか」が読めなくなります。

[4本目の「関節はなぜパンケーキなのか」](https://zenn.dev/ziyun510/articles/robot-joint-pancake-motor)では、平たいモータで稼げば減速比を6くらいに抑えられる、という話をしました。最後に「ギア比をどこまで上げてよいかは、蹴られたときに逃げられるかという別の大きな話」と書いて終わりました。今回はその続きです。

### こんな人におすすめ

- 強化学習やシミュレーションでロボットを歩かせていて、「なぜこの機体はギア比が小さいのか」が気になっていた人
- シミュレーションで学習した動きが、実機だと重くて鈍い、ぶつけると壊れる、という経験がある人
- 人と同じ場所で働くロボットの「安全」と「コスト」の壁を数字でつかみたい人。減速機やトルクセンサに商売の種を探している人
- 自分で関節を設計していて、遊星歯車1段にするか波動歯車にするか迷っている人

読み終わると、次の4つが自分で計算できるようになります。

- 減速比を上げると、脚先に何kgの「見えないおもり」が乗るか
- 脚先が硬いものに当たったとき、歯車にどれだけのトルクがかかるか
- モータの電流から関節の力を推定すると、どれだけずれるか
- 減速比を下げると、立っているだけでモータが何W発熱するか

:::message
数字には出典をつけ、筆者が計算・推測した部分は「筆者の試算」「筆者の仮定」「筆者の見立て」と書き分けています。計算は傾向をつかむための簡単なモデルで、実際の関節の強度計算の代わりにはなりません。計算コードは記事の最後に全部載せています。
:::

## AIエンジニアがつまずくところ

### 「トルクはモータの強さ」と思ってしまう

URDFの関節には、最大トルク（effort）と最高速度（velocity）が書いてあるだけです。減速比が6でも100でも、30 N·m出る関節は30 N·mの関節として扱われます。でも実機では、同じ30 N·mでも**押したときの重さ**がまるで違います。その差は、URDFのどこにも書いてありません。

### シミュレータは「軽くて摩擦のない関節」を用意してくれる

MuJoCoの関節には、`armature`（モータ側の回転子の慣性をギア比の2乗で効かせた分）、`frictionloss`（乾いた摩擦）、`damping`（粘性）という項目があります（[MuJoCo XML Reference](https://mujoco.readthedocs.io/en/latest/XMLreference.html)）。何も書かなければ、どれも0です。つまり、シミュレータの中の関節は、何もしなければ**減速比1で摩擦ゼロ**の、夢のような関節になっています。

:::message
**AIエンジニアがつまずくところ**
減速比の高い関節を、`armature` と `frictionloss` を0のまま学習させると、方策（ポリシー）は「軽くて素直な脚」を前提に動きを覚えます。実機の脚は、あとで計算するとおり、先端に数kgのおもりをぶら下げたように重く、押しても動き出しません。シミュレーションでは鋭く脚を振り出せたのに、実機では遅れて、転ぶ、ということが起こりえます（筆者の見立て）。
:::

## 前提：減速比 N をかけると、何が何倍になるか

モータと関節の間に、減速比 $N$ の減速機を入れます。モータが $N$ 回転すると、関節が1回転します。このとき、関節から見ると次のように変わります（摩擦と効率はいったん無視）。

| 量 | 関節から見ると |
|---|---|
| トルク | $N$ 倍 |
| 回転の速さ | $1/N$ 倍 |
| モータの回転子の慣性 | **$N^2$ 倍** |
| モータの軸の摩擦 | $N$ 倍 |

トルクが $N$ 倍になるのはうれしい話です。問題は慣性の $N^2$ です。

なぜ2乗なのかは、関節を外から角速度 $\omega$ で回したときを考えるとわかります。モータの回転子は $N\omega$ で回されます。回転子の運動エネルギーは $\frac{1}{2}J(N\omega)^2 = \frac{1}{2}(N^2 J)\omega^2$。関節から見ると、慣性 $N^2 J$ のものを回しているのと同じです。これを**反射慣性**と呼びます。MIT Cheetahの論文も、反射慣性は減速比の2乗で増えると書いています（[Wensingほか](https://fab.cba.mit.edu/classes/865.18/motion/papers/mit-cheetah-actuator.pdf)）。

回転子の慣性はふつう、とても小さい値です。でも、減速比100なら1万倍になります。小さい数に1万をかけると、もう小さくありません。

## 計算1：脚先に乗る「見えないおもり」

反射慣性を、脚先で感じる重さに直してみます。関節から脚先までの長さを $l$ とすると、脚先で感じる重さは $N^2 J / l^2$ です。脚の長さは20 cmと仮定します（筆者の仮定）。

使う数字は次の3つです。

- **MIT Cheetah**（遊星歯車1段、減速比5.8）: 回転子の慣性 $3.03\times10^{-4}$ kg·m²、反射慣性0.0102 kg·m²（[Wensingほか](https://fab.cba.mit.edu/classes/865.18/motion/papers/mit-cheetah-actuator.pdf)）
- **HUBO**（韓国KAISTの人型ロボット、減速比160）: 反射慣性0.0852 kg·m²（同じ論文の比較から）
- **波動歯車の例**（減速比100）: Harmonic Driveの波動歯車CSF-20-100の入力側の慣性 $1.93\times10^{-5}$ kg·m²（[Harmonic Drive CSF/CSG カタログ](https://www.harmonicdrive.net/_hd/content/documents/csf-csg.pdf)）に、小さいサーボモータの回転子 $1.0\times10^{-5}$ kg·m² を足したもの（モータ側は筆者の仮定）

![脚先に乗る見えないおもり](/images/robot-gear-ratio-backdrive/hidden-mass.png)

| 関節 | 減速比 | 反射慣性 | 脚先で感じる重さ |
|---|---|---|---|
| MIT Cheetah | 5.8 | 0.0102 kg·m² | **0.25 kg** |
| HUBO | 160 | 0.0852 kg·m² | **2.1 kg** |
| 波動歯車の例 | 100 | 0.293 kg·m² | **7.3 kg** |

（筆者の試算。脚の長さ20 cm）

波動歯車の例では、脚先に**7 kgのおもり**がぶら下がっているのと同じです。脚そのもの（ここでは0.5 kgと仮定）より、見えないおもりのほうがずっと重い。HUBOはモータがとても小さいので2 kgで済んでいますが、それでもCheetahの8倍以上です。

このおもりは、ふだんは見えません。関節を自分のモータでゆっくり動かしている限り、モータがおもりの分まで加速してくれるからです。顔を出すのは、**外から**力がかかったときです。

## 計算2：蹴られたとき、歯車には何が起きるか

脚先が、1 m/sで硬いものに当たったとします。走っている脚が段差の角に当たる、人が脚を蹴る、アームが机にぶつかる、といった場面です。

当たった瞬間、ぶつかる重さは「脚そのもの＋見えないおもり」です。接触面をばね（ばね定数 $k$）とみなすと、ピークの力はおおよそ次の式で出ます（MIT Cheetahの論文の衝撃の式の、速さで決まる項）。

$$
F_\text{peak} \approx v\sqrt{k\,m_\text{eff}}, \qquad m_\text{eff} = m_\text{脚} + \frac{N^2 J}{l^2}
$$

ばね定数は論文の図と同じ $10^6$ N/m（3 mmのゴムの足裏で、硬い床）にします。

![ぶつかったときの力の波形](/images/robot-gear-ratio-backdrive/impact-force.png)

| 関節 | ぶつかる重さ | 脚先のピークの力 | 歯車の歯が受けるトルク |
|---|---|---|---|
| MIT Cheetah | 0.75 kg | 869 N | 59 N·m |
| HUBO | 2.6 kg | 1,622 N | 263 N·m |
| 波動歯車の例 | 7.8 kg | 2,797 N | **524 N·m** |

（筆者の試算）

「歯車の歯が受けるトルク」は、モータの回転子を急に止めるために、歯車を通って流れるトルクです。回転子は数ミリ秒で止められるので、その間ずっと歯車がブレーキ役をさせられます。

波動歯車の例で使ったCSF-20-100は、カタログの定格トルクが40 N·m、**瞬間的に許される最大トルクが147 N·m**です（[Harmonic Drive CSF/CSG カタログ](https://www.harmonicdrive.net/_hd/content/documents/csf-csg.pdf)）。計算では、1 m/sで当たっただけで、その3.5倍のトルクが歯車にかかります。歯車がつぶれるか、歯が飛ぶかの世界です。

もちろん、実際の関節は柔らかい部品や樹脂のカバーで衝撃がやわらぎ、ここまで単純ではありません（筆者の見立て）。でも傾向ははっきりしています。

- 力は、ぶつかる重さの**平方根**で増える
- そのうち歯車にかかる分は、見えないおもりが重いほど**全部**に近づく

逆に、モータが軽くギアが小さければ、当たった瞬間にモータごと素直に回されて、衝撃が逃げます。これを**バックドライブできる**（逆駆動できる）と言います。

MIT Cheetahの論文は、これを「衝撃をどれだけ逃がせるか」を0〜1で表す指標（IMF）で比べています。同じ機体の関節にばねを入れた場合（SEA、直列弾性アクチュエータ）と比べると、Cheetahは90%、HUBOは52%でした（[Wensingほか](https://fab.cba.mit.edu/classes/865.18/motion/papers/mit-cheetah-actuator.pdf)）。減速比5.8の歯車だけで、ばね入りの関節の9割まで衝撃を逃がせる、ということです。

## 計算3：手で押すと、どれくらい重いか

今度は、止まっている脚先を人が手で押す場面です。押す力は2つに分かれます。

1. **動き出すまでの力**: 歯車とモータの摩擦に打ち勝つ分。メーカーはこれを「逆駆動トルク」と呼びます
2. **動かし続ける力**: 見えないおもりを加速する分

逆駆動トルクには、実測やカタログの値があります。

| 関節 | 逆駆動トルク | 出典 |
|---|---|---|
| 準ダイレクトドライブ（QDD）の実測例 | 0.37 N·m、0.97 N·m | [Zhuほか 2024](https://arxiv.org/pdf/2410.16591) が引用している2例 |
| サイクロイド減速機のQDD（減速比10） | 静止から1.99 N·m、回っているとき1.36 N·m | [Zhuほか 2024](https://arxiv.org/pdf/2410.16591) |
| 波動歯車 CSF-20-100 | 最大4.5 N·m（ふつうはその1/2〜1/3） | [Harmonic Drive CSF/CSG カタログ](https://www.harmonicdrive.net/_hd/content/documents/csf-csg.pdf) |
| 波動歯車 CSF-32-100 | 最大18 N·m | 同上 |

意外なことに、動き出すまでのトルクは、波動歯車でも数N·mです。CSF-20-100なら、脚先20 cmで22 Nほど。5 kgの米袋を持ち上げる力より小さい。

差がつくのは、動かし続けるほうです。脚先を10 m/s²でぐっと押す（0.1秒で1 m/sになるくらい）と仮定すると、こうなります。

| 関節 | 動き出すまで | 動かす分 | 合計 |
|---|---|---|---|
| MIT Cheetah | 2.5 N | 7.5 N | **10 N** |
| HUBO | 25 N | 26 N | **51 N** |
| 波動歯車の例 | 23 N | 78 N | **101 N** |

（筆者の試算。Cheetahの逆駆動トルクは0.5 N·m、HUBOは5 N·mと仮定）

Cheetahの脚は、1 kgのものを持ち上げるくらいの力で押せます。波動歯車の例は、10 kg分の力が要ります。人がよろけてロボットの腕に手をついたとき、腕が「よけてくれる」か「壁になる」かの差です。

:::message
**電源を切れば止まる、とは限らない**
「減速比が高ければ、電源を切っても関節は勝手に回らないはず」と考えたくなります。でもHarmonic Driveのカタログは、逆駆動トルクを**保持のためのトルクとして当てにしてはいけない**、保持にはブレーキを使うこと、と書いています（[Harmonic Drive CSF/CSG カタログ](https://www.harmonicdrive.net/_hd/content/documents/csf-csg.pdf)）。押しにくいことと、止まっていられることは別の話です。電源を切ったときのロボットの止まり方は、連載の次の回で掘り下げます。
:::

## 計算4：電流は、力を語らなくなる

減速比の小さい関節には、もう1つ大きなご利益があります。**モータの電流から、関節にかかっている力がわかる**ことです。

永久磁石モータのトルクは、電流にほぼ比例します（$\tau_m = K_t i$）。減速比が小さければ、関節のトルクは $N K_t i$ でほぼ決まります。足先の力センサがなくても、電流を見れば「足がいま地面をどれだけ押しているか」がわかります。MIT Cheetahはこのやり方で足先の力を制御し、ドライバから足先の力までの帯域は約104 Hzでした（[Wensingほか](https://fab.cba.mit.edu/classes/865.18/motion/papers/mit-cheetah-actuator.pdf)）。こうした関節を、自分の体の感覚（固有受容）になぞらえて**固有受容型アクチュエータ**と呼びます。

減速比を上げると、電流と関節のトルクの間に、2つの邪魔者が割り込みます。

$$
\tau_\text{関節} = N K_t i \;-\; \underbrace{\tau_\text{摩擦}}_{\text{歯車とモータの摩擦}} \;-\; \underbrace{N^2 J\,\alpha}_{\text{見えないおもりの加速}}
$$

関節が50 rad/s²で加速しているとき（脚を振り出すくらい。筆者の仮定）、電流だけで推定したトルクのずれはこうなります。摩擦は、計算3の逆駆動トルクと同じ大きさと仮定しました。

![電流からのトルク推定の誤差](/images/robot-gear-ratio-backdrive/torque-estimate.png)

| 関節 | 摩擦の分 | 見えないおもりの分 | 誤差の合計 |
|---|---|---|---|
| MIT Cheetah | 0.5 N·m | 0.5 N·m | **1.0 N·m** |
| HUBO | 5.0 N·m | 4.3 N·m | **9.3 N·m** |
| 波動歯車の例 | 4.5 N·m | 14.6 N·m | **19.1 N·m** |

（筆者の試算）

波動歯車の例は、定格40 N·mの関節で、誤差が19 N·m。電流からは、力がほとんど読めません。加速度がわかれば慣性の分は引き算できますが、摩擦は温度や向きで変わり、ぶつかった瞬間の加速度はまず正確に測れません（筆者の見立て）。

だから減速比の高い関節で力を扱いたいときは、関節の出口に**トルクセンサ**を付けるか、歯車と出口の間にばねを入れて、ばねのたわみで力を測ります（先ほどのSEAです）。どちらも部品が増え、関節が高く重くなります。ロボットの業界をまとめたサイトでは、トルクセンサが回転型アクチュエータの費用の約30%を占めるという話も紹介されています（[humanoid.guide](https://humanoid.guide/backdrivability-humanoid-robot-joints/)、孫引き）。

減速比を小さくすると、このセンサがまるごと要らなくなります。**モータとドライバが、そのまま力センサになる**わけです。パワエレ目線で言うと、ここが一番おもしろいところです。電流センサの精度とノイズが、そのままロボットの「触覚」の精度になります。MIT Cheetahの力の分解能は、電流だけで0.25 Nとまとめられています（[humanoid.guide](https://humanoid.guide/backdrivability-humanoid-robot-joints/)）。

## 計算5：じゃあ減速比は1がいいのか（パワエレ目線の代償）

ここまで読むと、減速比は小さいほど良さそうです。でも、減速比を下げると、**モータの電流と熱**が跳ね上がります。

同じモータ（Cheetahの回転子の慣性、モータ定数 $K_m = 0.25$ N·m/√W と仮定）に、減速機だけ替えて付けるとします。ロボットが立っているだけで、膝に10 N·mかかり続けるとしましょう（筆者の仮定）。モータの銅損は、モータが出すトルクの2乗で増えます。

$$
P_\text{銅損} = \left(\frac{\tau_\text{関節}/N}{K_m}\right)^2 \;\propto\; \frac{1}{N^2}
$$

![ギア比のシーソー](/images/robot-gear-ratio-backdrive/gear-seesaw.png)

| 減速比 | 立っているだけの銅損 | 脚先の見えないおもり | 48 V系で出せる関節の最高速度 |
|---|---|---|---|
| 3 | 178 W | 0.07 kg | 144 rad/s |
| 6 | 44 W | 0.27 kg | 72 rad/s |
| 10 | 16 W | 0.76 kg | 43 rad/s |
| 15 | 7 W | 1.7 kg | 29 rad/s |
| 30 | 1.8 W | 6.8 kg | 14 rad/s |
| 100 | 0.2 W | 76 kg | 4 rad/s |

（筆者の試算。最高速度は、電池が減った48 V系の9割の電圧で、逆起電力定数0.1 V·s/radと仮定）

銅損は減速比の2乗で**減り**、見えないおもりは減速比の2乗で**増えます**。ちょうどシーソーです。

減速比3では、立っているだけで178 W。関節1つで、60 Wの電球3個分の熱が出続けます。連載1本目の「[ロボット用モータは熱で止まる](https://zenn.dev/ziyun510/articles/d72a7beb06958c)」の世界です。逆に減速比100では0.2 Wで、ほぼ発熱しません。産業用アームが減速比100を選ぶのは、重いものを持って止まっている時間が長く、人に押される前提がない（柵の中にいる）からだ、と読めます（筆者の見立て）。

最高速度の列は、[48 Vの回](https://zenn.dev/ziyun510/articles/humanoid-48v)の話とつながっています。モータの回転は減速比の分だけ速くなるので、逆起電力も減速比の分だけ大きくなります。減速比を上げると、同じ48 Vで回せる関節の速さは下がります。速さを保つには、電圧を上げるか、モータを弱め界磁で回す（電流を余計に流して逆起電力を打ち消す）ことになります。

もう1つ、パワエレ側の小さな話を足しておきます。バックドライブできる関節は、外から押されるとモータが**発電機**になります。押された分のエネルギーは、ドライバを通って電源に戻ります。[回生の回](https://zenn.dev/ziyun510/articles/bf90cc9bef8b3e)で、急ブレーキでバスの電圧が跳ねる話を書きました。バックドライブできるロボットでは、人に押されたり、着地したりするたびに、同じことが小さく起きています（筆者の見立て）。

## 実在のロボットは、どこに座っているか

シーソーのどこに座るかは、ロボットの役目で決まります。

| 減速の方式 | 減速比のめやす | 使われ方 |
|---|---|---|
| 遊星歯車1段（QDD） | 約5〜10 | MIT Cheetah（5.8）、Mini Cheetah（6）、Unitree GO-M8010-6（6.33）。4足の脚 |
| 遊星歯車2段 | 約15〜50 | Unitree G1の腰・膝・肩・ひじは約15（分解記事のまとめから） |
| 波動歯車 | 約50〜160 | 協働ロボットのアーム、人型の手首や腰。トルクセンサやばねと組み合わせることが多い |

（減速比のめやすと G1 の値は [humanoid.guide](https://humanoid.guide/backdrivability-humanoid-robot-joints/) のまとめ、Cheetahは[Wensingほか](https://fab.cba.mit.edu/classes/865.18/motion/papers/mit-cheetah-actuator.pdf)、Mini Cheetahは[Katz 2018](https://dspace.mit.edu/handle/1721.1/118671)、Unitreeは[Unitree](https://unitree.com/go1/motor)）

脚のように**何度も地面にぶつかる**場所は、減速比を下げて衝撃を逃がす。手首のように**小さく精密に動いて、ぶつからない**場所は、減速比を上げて小さいモータで済ませる。人型ロボットは、この2つを1台の体の中で使い分けています（筆者の見立て）。

G1の約15は、ちょうどシーソーの真ん中あたりです。人型は4足より重く、膝にかかるトルクが大きいので、Cheetahの6では熱が厳しくなる。かといって30を超えると脚先が重くなる。その間を取った値に見えます（筆者の見立て）。

## シミュレーションに入れるなら

最後に、AIエンジニア向けの実用的な話です。シミュレーションで学習した方策を実機に持っていくなら、関節にはこの3つを入れておくのが安全です（筆者の見立て）。

- `armature`: 回転子の慣性（データシートの値。減速機の入力側の慣性も足す）× 減速比²
- `frictionloss`: 逆駆動トルクのカタログ値か実測値。カタログの最大値と典型値の間で、ランダムに振るのも手
- `damping`: 回っているときの摩擦。実測がなければ、まず小さい値から

特に減速比の高い関節で `armature` を0にすると、脚先の数kgのおもりが消えます。計算1の表を見れば、方策がだまされる大きさだとわかると思います。

## まとめ

- 減速比 $N$ をかけると、トルクは $N$ 倍、モータの回転子の慣性は $N^2$ 倍で関節に効く
- 減速比100の波動歯車の例では、脚先に約7 kgの「見えないおもり」が乗る（MIT Cheetahは0.25 kg）（筆者の試算）
- そのおもりのせいで、ぶつかったときの衝撃が歯車に集まり、計算では波動歯車の瞬間最大トルクの3.5倍がかかる（筆者の試算）
- 動き出すまでの力（逆駆動トルク）は数N·mで大差ないが、押し続ける力は10倍ちがう
- 減速比が小さいと、モータの電流がそのまま力センサになる。大きいと、トルクセンサやばねが要る
- そのかわり、減速比を下げると立っているだけの銅損が $1/N^2$ で増える。熱と軽さのシーソー

:::message
**関節を選ぶ人向けの確認リスト**
- その関節は、何かにぶつかる前提か（脚・腕）、ぶつからない前提か（手首・首）
- 反射慣性 $N^2 J$ を、脚先・手先の重さに直して見たか
- ぶつかったときに歯車にかかるトルクが、瞬間最大トルクの範囲に収まるか
- 力を電流で推定するつもりなら、摩擦と $N^2 J\alpha$ の誤差がどれくらいか計算したか
- 減速比を下げたとき、立っているだけの銅損でモータが熱で止まらないか
- シミュレーションの `armature` と `frictionloss` に、実機の値を入れたか
:::

次回は、電源を切ったらロボットが倒れる話を、パワエレ目線で書く予定です。

## 計算コード

標準ライブラリだけで動きます。matplotlibが入っていれば、記事の4枚の図も描きます（`python3 gear_backdrive.py 出力先のフォルダ`）。「仮定」と書いた値を、自分のロボットの値に変えて試してみてください。

```python
# gear_backdrive.py
# 「ギア比を上げると、ロボットは蹴られても逃げられない」の計算コード。
# 標準ライブラリだけで計算し、matplotlib があれば図も描きます（無ければ図は飛ばします）。
# 「仮定」と書いた値は筆者の仮定です。自分のロボットの値に置き換えて使ってください。
import math

# ---------------------------------------------------------------
# 0. 関節の例（出典つきの値と、筆者の仮定）
#    J_in : 減速機の入力側（モータ側）で回るものの慣性 [kg·m²]
#    N    : 減速比
# ---------------------------------------------------------------
L_LEG = 0.20   # 関節から脚先までの長さ [m]（仮定）
M_LINK = 0.5   # 脚先側のリンクそのものの、脚先での重さ [kg]（仮定）

JOINTS = {
    # MIT Cheetah: 回転子 3.03e-4 kg·m²、減速比 5.8 → 反射慣性 0.0102 kg·m²（Wensingほか）
    "MIT Cheetah（遊星1段）": dict(N=5.8, J_in=3.03e-4),
    # HUBO: 減速比 160、反射慣性 0.0852 kg·m²（同論文）→ 入力側の慣性は逆算
    "HUBO（減速比160）": dict(N=160, J_in=0.0852 / 160**2),
    # 波動歯車 CSF-20-100: ウェーブジェネレータ 1.93e-5 kg·m²（Harmonic Drive カタログ）
    # ＋ 小さいサーボモータの回転子 1.0e-5 kg·m²（仮定）
    "波動歯車の例（減速比100）": dict(N=100, J_in=1.93e-5 + 1.0e-5),
}


def reflected(N, J_in):
    """関節から見た慣性 N²J と、脚先で感じる重さ N²J / l²"""
    J = N**2 * J_in
    return J, J / L_LEG**2


print("== 1. 反射慣性と、脚先に乗る「見えないおもり」 ==")
for name, p in JOINTS.items():
    J, m = reflected(p["N"], p["J_in"])
    print(f"{name:20s} N={p['N']:6.1f}  N²J={J:.4f} kg·m²  脚先で {m:5.2f} kg")

# ---------------------------------------------------------------
# 2. 脚先がかたいものに 1 m/s でぶつかったとき（蹴られたとき）
#    接触をばね k とみなし、ぶつかる重さ m_eff = リンク + 反射分
#    ピーク力 F ≈ v √(k m_eff)（Wensingほかの式の第1項）
#    歯車の歯が受けるトルク = 回転子を止める分 = F × (m_refl / m_eff) × l
#    k = 1e6 N/m は論文の図の値（3 mm のゴムの足裏で、かたい床）
# ---------------------------------------------------------------
V_HIT = 1.0
K_CONTACT = 1e6


def impact(N, J_in):
    _, m_refl = reflected(N, J_in)
    m_eff = M_LINK + m_refl
    F = V_HIT * math.sqrt(K_CONTACT * m_eff)
    T_gear = F * (m_refl / m_eff) * L_LEG
    t_peak = math.pi / 2 / math.sqrt(K_CONTACT / m_eff)
    return m_eff, F, T_gear, t_peak


print("\n== 2. 1 m/s でかたいものに当たったときのピーク ==")
for name, p in JOINTS.items():
    m_eff, F, Tg, tp = impact(p["N"], p["J_in"])
    print(f"{name:20s} 当たる重さ {m_eff:5.2f} kg  力 {F:6.0f} N  "
          f"歯車のトルク {Tg:5.0f} N·m  ピークまで {tp*1e3:.2f} ms")
print("（参考）CSF-20-100 の瞬間最大許容トルク 147 N·m（カタログ）")

# ---------------------------------------------------------------
# 3. 手で脚先を押して動かすのに要る力
#    F_push = 逆駆動トルク / l + 当たる重さ × 加速度
# ---------------------------------------------------------------
A_PUSH = 10.0  # 脚先を押す加速度 [m/s²]（仮定。ぐっと押すくらい）
BACKDRIVE = {  # 逆駆動トルク [N·m]
    "MIT Cheetah（遊星1段）": 0.5,      # 仮定（QDDの実測例 0.37〜0.97 N·m の間）
    "HUBO（減速比160）": 5.0,           # 仮定（波動歯車のカタログ値の並び）
    "波動歯車の例（減速比100）": 4.5,   # CSF-20-100 の最大値（カタログ、典型はその1/2〜1/3）
}
print("\n== 3. 脚先を 10 m/s² で押すのに要る力 ==")
for name, p in JOINTS.items():
    m_eff, *_ = impact(p["N"], p["J_in"])
    Fs = BACKDRIVE[name] / L_LEG
    Fd = m_eff * A_PUSH
    print(f"{name:20s} 動き出すまで {Fs:5.1f} N + 動かす分 {Fd:5.1f} N = {Fs+Fd:5.1f} N")

# ---------------------------------------------------------------
# 4. 電流から関節トルクを推定したときの誤差
#    推定 τ = N Kt i、本当の出力 = N Kt i − 摩擦 − N²J α
#    誤差 = 摩擦 + N²J α（摩擦は逆駆動トルクと同じ大きさと仮定）
# ---------------------------------------------------------------
ALPHA = 50.0  # 関節の角加速度 [rad/s²]（仮定。脚を振り出すくらい）
print("\n== 4. 電流だけでトルクを推定したときの誤差（α = 50 rad/s²） ==")
for name, p in JOINTS.items():
    J, _ = reflected(p["N"], p["J_in"])
    e_f = BACKDRIVE[name]
    e_i = J * ALPHA
    print(f"{name:20s} 摩擦 {e_f:4.1f} + 慣性 {e_i:5.1f} = {e_f+e_i:5.1f} N·m")

# ---------------------------------------------------------------
# 5. パワエレ目線：同じモータで減速比だけ替えると
#    立っているだけの保持トルク 10 N·m に要る銅損 P = (T_out / N / Km)²
#    Km = 0.25 N·m/√W（モータ定数、仮定）
#    48 V で回せる関節の最高速度 ω_out = V / (Ke N)、Ke = 0.1 V·s/rad（仮定）
# ---------------------------------------------------------------
KM = 0.25
KE = 0.10
V_BUS = 48 * 0.9   # 電池が減ったときを見込んで 9 割（仮定）
T_HOLD = 10.0
J_MOTOR = 3.03e-4  # Cheetah の回転子をそのまま使う（仮定）
RATIOS = [1, 2, 3, 4, 6, 8, 10, 15, 20, 30, 50, 80, 100, 160]


def sweep(N):
    P = (T_HOLD / N / KM) ** 2
    m_refl = N**2 * J_MOTOR / L_LEG**2
    w_max = V_BUS / (KE * N)
    return P, m_refl, w_max


print("\n== 5. 同じモータで減速比を替える（保持 10 N·m） ==")
for N in [3, 6, 10, 15, 30, 100]:
    P, m, w = sweep(N)
    print(f"N={N:4d}  保持の銅損 {P:7.1f} W  脚先のおもり {m:7.2f} kg  関節の最高速度 {w:6.1f} rad/s")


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
    plt.rcParams["font.family"] = jp + ["sans-serif"]
    plt.rcParams["font.size"] = 13
    plt.rcParams["axes.unicode_minus"] = False
    cols = ["#1d4e89", "#f2a33a", "#c0392b"]
    names = list(JOINTS)

    # 図1: 脚先に乗る見えないおもり
    fig, ax = plt.subplots(figsize=(8, 4.6))
    ms = [reflected(**JOINTS[n])[1] for n in names]
    ax.barh(names[::-1], ms[::-1], color=cols[::-1])
    for i, m in enumerate(ms[::-1]):
        ax.text(m + 0.1, i, f"{m:.2f} kg", va="center")
    ax.set_xlabel("脚先（20 cm先）で感じるモータ側の重さ [kg]")
    ax.set_title("減速比を上げると、脚先に「見えないおもり」が乗る")
    ax.set_xlim(0, max(ms) * 1.25)
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "hidden-mass.png"), dpi=150)
    plt.close(fig)

    # 図2: ぶつかったときの力の波形（半周期の正弦波で近似）
    fig, ax = plt.subplots(figsize=(8, 4.6))
    for n, c in zip(names, cols):
        m_eff, F, _, _ = impact(**JOINTS[n])
        wn = math.sqrt(K_CONTACT / m_eff)
        T = math.pi / wn
        ts = [T * i / 200 for i in range(201)]
        ax.plot([t * 1e3 for t in ts], [F * math.sin(wn * t) for t in ts],
                color=c, lw=2.5, label=f"{n}：{F:.0f} N")
    ax.set_xlabel("ぶつかってからの時間 [ms]")
    ax.set_ylabel("脚先の力 [N]")
    ax.set_title("1 m/s でかたいものに当たったとき（筆者の仮定値）")
    ax.legend(fontsize=11)
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "impact-force.png"), dpi=150)
    plt.close(fig)

    # 図3: ギア比のシーソー
    fig, ax1 = plt.subplots(figsize=(8, 4.8))
    Ns = [1 + i * 0.1 for i in range(int((160 - 1) / 0.1) + 1)]
    P = [sweep(N)[0] for N in Ns]
    M = [sweep(N)[1] for N in Ns]
    ax1.loglog(Ns, P, color=cols[0], lw=2.5, label="立っているだけの銅損 [W]")
    ax1.loglog(Ns, M, color=cols[2], lw=2.5, label="脚先の見えないおもり [kg]")
    ax1.axvspan(5, 10, color="#5fa8d3", alpha=0.18)
    ax1.text(5.2, 2000, "QDD\n（5〜10）", fontsize=11)
    ax1.axvspan(50, 160, color="#9aa5b1", alpha=0.25)
    ax1.text(52, 2000, "波動歯車\n（50〜160）", fontsize=11)
    ax1.set_xlabel("減速比 N（同じモータで減速機だけ替える）")
    ax1.set_title("ギア比のシーソー：熱をとるか、軽さをとるか（筆者の仮定値）")
    ax1.set_ylim(0.01, 10000)
    ax1.legend(loc="lower center", fontsize=11)
    ax1.grid(True, which="major", alpha=0.3)
    from matplotlib.ticker import FuncFormatter
    fmt = FuncFormatter(lambda x, _: f"{x:g}")
    ax1.xaxis.set_major_formatter(fmt)
    ax1.yaxis.set_major_formatter(fmt)
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "gear-seesaw.png"), dpi=150)
    plt.close(fig)

    # 図4: 電流からのトルク推定の誤差
    fig, ax = plt.subplots(figsize=(8, 4.6))
    ef = [BACKDRIVE[n] for n in names]
    ei = [reflected(**JOINTS[n])[0] * ALPHA for n in names]
    ax.barh(names[::-1], ef[::-1], color="#9aa5b1", label="摩擦の分")
    ax.barh(names[::-1], ei[::-1], left=ef[::-1], color="#f2a33a", label="モータ側の慣性の分")
    for i, (a, b) in enumerate(zip(ef[::-1], ei[::-1])):
        ax.text(a + b + 0.3, i, f"{a+b:.1f} N·m", va="center")
    ax.set_xlabel("電流から関節トルクを推定したときの誤差 [N·m]（α = 50 rad/s²）")
    ax.set_title("ギア比が高いと、電流は力を語らない（筆者の仮定値）")
    ax.set_xlim(0, max(a + b for a, b in zip(ef, ei)) * 1.25)
    ax.legend(loc="upper right", fontsize=11)
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "torque-estimate.png"), dpi=150)
    plt.close(fig)
    print(f"\n図を {outdir} に保存しました")


if __name__ == "__main__":
    import sys
    plots(sys.argv[1] if len(sys.argv) > 1 else ".")
```

実行結果：

```
== 1. 反射慣性と、脚先に乗る「見えないおもり」 ==
MIT Cheetah（遊星1段）    N=   5.8  N²J=0.0102 kg·m²  脚先で  0.25 kg
HUBO（減速比160）         N= 160.0  N²J=0.0852 kg·m²  脚先で  2.13 kg
波動歯車の例（減速比100）       N= 100.0  N²J=0.2930 kg·m²  脚先で  7.32 kg

== 2. 1 m/s でかたいものに当たったときのピーク ==
MIT Cheetah（遊星1段）    当たる重さ  0.75 kg  力    869 N  歯車のトルク    59 N·m  ピークまで 1.36 ms
HUBO（減速比160）         当たる重さ  2.63 kg  力   1622 N  歯車のトルク   263 N·m  ピークまで 2.55 ms
波動歯車の例（減速比100）       当たる重さ  7.82 kg  力   2797 N  歯車のトルク   524 N·m  ピークまで 4.39 ms
（参考）CSF-20-100 の瞬間最大許容トルク 147 N·m（カタログ）

== 3. 脚先を 10 m/s² で押すのに要る力 ==
MIT Cheetah（遊星1段）    動き出すまで   2.5 N + 動かす分   7.5 N =  10.0 N
HUBO（減速比160）         動き出すまで  25.0 N + 動かす分  26.3 N =  51.3 N
波動歯車の例（減速比100）       動き出すまで  22.5 N + 動かす分  78.2 N = 100.7 N

== 4. 電流だけでトルクを推定したときの誤差（α = 50 rad/s²） ==
MIT Cheetah（遊星1段）    摩擦  0.5 + 慣性   0.5 =   1.0 N·m
HUBO（減速比160）         摩擦  5.0 + 慣性   4.3 =   9.3 N·m
波動歯車の例（減速比100）       摩擦  4.5 + 慣性  14.6 =  19.1 N·m

== 5. 同じモータで減速比を替える（保持 10 N·m） ==
N=   3  保持の銅損   177.8 W  脚先のおもり    0.07 kg  関節の最高速度  144.0 rad/s
N=   6  保持の銅損    44.4 W  脚先のおもり    0.27 kg  関節の最高速度   72.0 rad/s
N=  10  保持の銅損    16.0 W  脚先のおもり    0.76 kg  関節の最高速度   43.2 rad/s
N=  15  保持の銅損     7.1 W  脚先のおもり    1.70 kg  関節の最高速度   28.8 rad/s
N=  30  保持の銅損     1.8 W  脚先のおもり    6.82 kg  関節の最高速度   14.4 rad/s
N= 100  保持の銅損     0.2 W  脚先のおもり   75.75 kg  関節の最高速度    4.3 rad/s
```

## 参考

- [P. M. Wensing ほか, "Proprioceptive Actuator Design in the MIT Cheetah: Impact Mitigation and High-Bandwidth Physical Interaction for Dynamic Legged Robots", IEEE Transactions on Robotics（2017）](https://fab.cba.mit.edu/classes/865.18/motion/papers/mit-cheetah-actuator.pdf)
- [Harmonic Drive LLC, "CSF/CSG Component Sets & Housed Units" カタログ](https://www.harmonicdrive.net/_hd/content/documents/csf-csg.pdf)
- [A. Zhu ほか, "Cycloidal Quasi-Direct Drive Actuator Designs with Learning-based Torque Estimation for Legged Robotics", arXiv:2410.16591（2024）](https://arxiv.org/pdf/2410.16591)
- [humanoid.guide, "Back-Drivability in Humanoid Robot Joints: Why the Best Actuators Can Be Pushed Around"](https://humanoid.guide/backdrivability-humanoid-robot-joints/)
- [B. Katz, "A Low Cost Modular Actuator for Dynamic Robots", MIT（2018）](https://dspace.mit.edu/handle/1721.1/118671)
- [Unitree, "GO-M8010-6 Motor"](https://unitree.com/go1/motor)
- [MuJoCo, "XML Reference"](https://mujoco.readthedocs.io/en/latest/XMLreference.html)
- 本連載: [ロボットの関節はなぜパンケーキなのか](https://zenn.dev/ziyun510/articles/robot-joint-pancake-motor)、[ロボットはなぜ48Vなのか](https://zenn.dev/ziyun510/articles/humanoid-48v)、[止めたら電源が落ちた ── 回生で48Vが跳ねる理由を計算する](https://zenn.dev/ziyun510/articles/bf90cc9bef8b3e)、[ロボット用モータは熱で止まる](https://zenn.dev/ziyun510/articles/d72a7beb06958c)
