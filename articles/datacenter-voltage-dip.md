---
title: "🔌電圧が下がると、AIデータセンターはなぜ消えるのか ── 逃げても、しがみついても落ちる試験"
emoji: "🔌"
type: "tech"
topics: ["gpu", "datacenter", "energy", "パワーエレクトロニクス", "python"]
published: true
published_at: "2027-01-12 12:00"
---

## はじめに：一瞬の電圧低下のあと、3,800 MWが消えた

2026年7月22日の朝7時56分、米国バージニア州の北部で、送電線の電線が1本、金具から抜けました。

電力網の保護装置は、設計どおりに働きました。事故が起きるたびに、交流の波が2〜3回ゆれるあいだ、時間にして**0.03〜0.05秒**で切り離しています。切れた送電線に電気を流し直す試みが何度か続き、そのたびに近くの電圧が一瞬だけ下がりました。電力網では、めずらしくない光景です。

ところが、始まりから1分半ほどのあいだに、周辺のデータセンターが**約3,800 MW**、電力網から消えました。100万kW級の発電所なら4基分に近い電気の使い手が、いなくなったのです（[PJMの報告資料](https://www.pjm.com/-/media/DotCom/committees-groups/committees/oc/2026/20260806/20260806-item-05---dominion-july-loss-of-load-event---presentation.pdf)）。PJMは、バージニアを含む米国東部の電力網を運用している組織です。

停電ではありません。データセンターが**自分から**電力網を離れて、自前の電源に切り替えたのです。

もっと面白いのは、その逃げ方です。

![逃げた群れが、次の群れを逃がす](/images/datacenter-voltage-dip/second-wave.png)

最初に2,970 MWが離れました。大きな使い手が急にいなくなると、今度は電圧が**上がりすぎ**ます。その高すぎる電圧を嫌って、約1分後にさらに1,099 MWが離れました（[PJM](https://insidelines.pjm.com/pjm-dominion-review-large-load-transfer-event/)）。逃げた群れが、次の群れを逃がしたわけです（2つを足すと3,800 MWを超えます。3,800は電力網全体の負荷の差し引きに近い数字で、2つの合計と合わない理由は資料に書かれていません）。

PJMの会議で議長を務めるBernabeu氏は、こう言っています。

> They should not disconnect from the grid.（電力網から離れるべきではない）

では、なぜ離れるのでしょうか。離れなければ、それでよいのでしょうか。

実は、**離れずにしがみつくと、別の問題が起きます**。電圧が下がるほど、AIデータセンターは大きな電流を引こうとするからです。この記事では、電源の中で0.1秒のあいだに起きることを追いかけて、最後に小さな模型を作り、テキサスで2026年8月に始まった規則に「受かる設定」と「落ちる設定」を探します。

電力がゆれる話と、2024年に1,500 MWが消えた話は、[以前の「電力ゆれ」の回](https://zenn.dev/ziyun510/articles/ai-training-power-swing)に書きました。今回は、その**一瞬の中身**です。

### こんな人におすすめ

- GPUをたくさん使っているけれど、その手前の電源で何が起きているかは考えたことがない人
- 「データセンターが電力網の負担になる」というニュースの、量ではないほうの理由を知りたい人
- AIが広がるときの壁を見つけて、次の技術や事業のタネを探したい人
- 着地した瞬間にロボットの電源が落ちて、困ったことがある人

読み終わると、次のことが自分で計算できるようになります。

- 電圧が70%に下がると、サーバーの電流は何倍になろうとするか
- 停電対策の電源が、電圧何%で「逃げる」と決めるか
- 逃げる境目、戻る速さ、数え方。この3つをどう変えると、テキサスの規則に受かるか

:::message
出典のある数字には、リンクをつけています。計算と推測には「筆者の試算」「筆者の仮定」「筆者の読み」と書きました。

- 模型は、設定の違いがどちら向きに効くかを見るための簡単なものです。**規則の試験そのものではなく、実在の設備の合否は判定できません**
- テキサスの規則は、最終版の文書を筆者の環境で開けませんでした。理事会が「この修正を入れて承認する」と決議した[2026年5月11日の修正案](https://www.enr.com/ext/resources/2026/05/15/282NOGRR-30-ERCOT-Comments-051126.pdf)を読み、数値の表は[別の解説](https://keentelengineering.com/ercot-batch-zero-ride-through)とも突き合わせています

情報は2026年12月31日時点です。計算コードは最後に全部載せています。公開資料と教科書の計算だけで書いた、勉強のための記事です。実際の設備の設計や設定には使わないでください。
:::

## AIデータセンターは、どんな負荷なのか

電気を使うもののことを、電力の世界では「負荷」と呼びます。まず、AIデータセンターがどんな負荷なのかを、場面ごとに並べます。

| 場面 | 電力の動き方 | 時間の目安 |
|---|---|---|
| **学習中** | 全員で計算し、全員で待つ。2秒以内に、設備の容量の最大37.5%も動く | 1秒前後〜数十秒ごと |
| **推論中** | 頼まれごとがばらばらに来るので、ならされる。2秒以内の動きは最大9% | こまかく、いつも |
| **電圧が下がった瞬間** | 同じ電力を取ろうとして、電流を増やす | 0.01〜0.1秒 |
| **電池への切り替わり** | 電力網から見ると、全部消える | 一瞬〜数時間 |

（学習と推論の数字は、マイクロソフトの研究者らが自社のGPUクラスターを測った[POLCA論文](https://arxiv.org/pdf/2308.12908.pdf)。2023年の論文なので、いまのGPUでは違う可能性があります。学習の周期は[arXiv 2508.14318](https://arxiv.org/pdf/2508.14318)）

上の2行は、**計算の都合**で動く電力です。[前に書いた「ゆれ」](https://zenn.dev/ziyun510/articles/ai-training-power-swing)の話でした。

下の2行は、**電力網の都合**で動く電力です。きっかけは雷や送電線の事故。計算が何をしていようと関係なく、電源の設計と設定で決まります。今回の主役はこちらです。

## 電流が増える：電気ストーブとGPUは、逆に動く

### 同じ電力を取り続けたい、という性格

電圧が下がったとき、昔ながらの電気製品はおとなしいものです。電気ストーブはただの抵抗なので、電圧が70%になれば電流も70%に減ります。部屋が少し寒くなるだけです。電力網が弱っているときに、自分から引く量を減らしてくれる、行儀のよい客です。

サーバーは違います。

![電圧が下がったとき、電流はどうなる？](/images/datacenter-voltage-dip/heater-vs-gpu.png)

GPUは、手元の電圧が少しでも狂うと計算を間違えます。だから電源は、入り口の電圧が下がっても、出口の電圧と電力を変えないように働きます。電力は「電圧×電流」です。電圧が下がっても同じ電力がほしいなら、**電流を増やすしかありません**。

| 残っている電圧 | 同じ電力を取るための電流 |
|---|---|
| 90% | 1.11倍 |
| 80% | 1.25倍 |
| 70% | 1.43倍 |
| 50% | 2.00倍 |

（筆者の試算。単純な割り算です）

こういう性格を**定電力負荷**と呼びます。電力網が弱ったときほど、たくさんの電流を引く。困ったときに限って大声になる客です。

机の上の話ではありません。2025年6月24日、テキサスで送電線の事故が起きたとき、暗号資産の採掘施設2か所の電流は、事故の前の**150〜160%**に増えました（北米の電力網の信頼性を見る組織NERCの[報告書](https://www.nerc.com/globalassets/our-work/reports/event-reports/incident_review_considering_voltage-sensitive_crypto_load_reductions.pdf)と、作業部会の[報告書案](https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/llwg/draft_llwg_white_paper_large_load_disturbance_performance_tosubmit.pdf)）。

:::message
**AIエンジニアがつまずくところ：安定化は、消えたのではなく押しつけただけ**
電源が優秀で出口の電圧がぴたりと一定なら、入り口のゆれは「なかったこと」になったように見えます。でも実際は、ゆれが**電流のゆれに姿を変えて、電力網の側へ出ていった**だけです。リトライが優秀なクライアントほど、サーバーが弱ったときに負荷を増やしてしまうのと似ています（筆者の見立て）。
:::

### 0.1秒の中身：実は、最初に減る

もう少し細かく見ます。サーバーの電源の入り口には、**PFC**（力率改善）という回路があります。交流のコンセントから、電圧の波と同じ形のきれいな電流を取るための回路です。取り込んだ電気は、いったんコンデンサ（小さなため池）に入り、そこから後ろの回路へ送られます。

PFCの中では、2つの制御が重なって動いています。

- **内側（速い）**: 電流を、指令どおりの形と大きさに合わせる。1秒に数千回の速さで直せる
- **外側（遅い）**: ため池の水位を見て、「もっと取れ」「減らせ」と内側に指令を出す。1秒に10〜30回くらいの速さでしか直せない

（速さの例は[TIの設計ガイド](https://ti.com/lit/SLUU885)と[Infineonの3 kW評価基板](https://www.infineon.com/assets/row/public/documents/24/42/infineon-applicationnote-eval-3kw-db-pfc-c7-2-applicationnotes-en.pdf)）

ロボットの関節で、速い電流ループの外に、遅い位置ループを重ねるのと同じ形です。

外側がわざと遅くしてあるのは、交流の波そのものに反応させないためです。交流から取れる電力は、波に合わせて1秒に100〜120回、脈を打ちます。外側が速すぎると、その脈を消そうとして電流の形をくずしてしまいます。

この遅さのせいで、電圧が下がった瞬間、電流はすぐには増えません。小さな模型で計算すると、こうなります。

![電流は、いったん減ってから増える](/images/datacenter-voltage-dip/psu-current.png)

（筆者の試算。3 kWの電源、ため池は1170 µFのコンデンサで400 V、330 Vを切ると停止、電流の上限は1.7倍、外側の速さは10 Hz、入力の電圧を測る遅れは交流の1周期ぶんと仮定）

最初の一瞬、電流はむしろ**減ります**。内側が従う指令は「いまの電圧の波 × 外側からの指令」で作られています。外側の指令はまだ変わっていないので、電圧が70%になれば電流も70%。一瞬だけ、電気ストーブと同じ動きをするのです。そのあとの増え方は、作り方で分かれます。

- **入力の電圧も見る型**: 電圧が下がったと気づき、約0.016秒でほぼ1.4倍まで電流を増やす。水位はあまり下がらず、耐える（図で1.6倍まで上がるのは、減った水位を戻す分です）
- **ため池の水位だけを見る型**: 水位が下がってから、ようやく増やし始める。この模型では0.044秒で水が足りなくなり、止まる（外側をもっと速く、1秒に20回以上直せるようにすると、0.2秒の低下なら止まらずに耐える）

入力の電圧を見て先回りするしくみを、**フィードフォワード**と呼びます。TIの設計例では、電流の指令を「入力電圧の2乗で割る」形で入っています（[TI SLUA708](https://ti.com/lit/pdf/slua708)）。

つまり、「電圧が下がると電流が増える」は正しいけれど、「瞬間に」ではありません。この模型では、**交流の1周期から数周期かけて増えます**。

### 電流には天井がある

電流は、いくらでも増やせるわけではありません。半導体が焼けてしまうので、必ず上限があります。

さきほどのInfineonの基板は、230 V用の電源に130 V（57%）を0.5秒だけ入れる試験で、電流の山が約32 Aで頭打ちになりました。全力のときの山の約1.7倍です（筆者の試算。試験のときの負荷の大きさは書かれていません）。足りない分はため池が出し、水位が下がっていきます（[Infineon](https://www.infineon.com/assets/row/public/documents/24/42/infineon-applicationnote-eval-3kw-db-pfc-c7-2-applicationnotes-en.pdf)）。

ため池は小さい。筆者の模型では30 Jで、入り口が完全に0になると**0.01秒**で空になります。サーバー用の電源が停電に耐える時間は、公表されている製品でも10〜20ミリ秒ほどです（例: [Advanced Energy](https://www.advancedenergy.com/getmedia/a0b372ed-7676-4d99-ae69-810fe673007f/eng-orv3-hpr-psu-datasheet.pdf)）。

電源だけでは、長い電圧低下はしのげません。そこで、手前にもっと大きな守り役が立っています。

ここから先は、その守り役の話です。守り役がいると、電力網から見えるのは**守り役の入り口の電流**になります。いま見たサーバーの電源の動きが電力網にそのまま出るのは、守り役を置かない施設（[NERCの報告](https://www.nerc.com/globalassets/our-work/reports/event-reports/incident_review_considering_voltage-sensitive_crypto_load_reductions.pdf)に出てくる暗号資産の採掘施設など）です。ただ、性格はよく似ています。

## 消える：守り役のUPSが、電力網から手を放す

### UPSは、電圧85%で「もう無理」と言う

データセンターでは、電力網とサーバーのあいだに**UPS**（無停電電源装置）が入っていることがよくあります。大きな電池を持った電源です。よくある型は、いつも交流を直流に直し、また交流に戻してサーバーへ送っています。電圧が下がると、電力網から取るのをやめて電池に切り替えます。

では、どこまで下がったら切り替えるのか。

UPSの入り口も電力を一定に保とうとするので、電圧が下がると電流が増えます。そして、やはり天井があります。Schneider Electricの1,000 kWのUPSは、ふだんの入力電流が1,291 A、上限が1,520 Aです（[仕様書](https://www.productinfo.schneider-electric.com/galaxyvx_ul/5968bd3b46e0fb0001f24e08/990-5451E%20Technical%20Specifications%20480%20V/English/990-5451K_EN.pdf)）。

$$
\frac{1520}{1291} = 1.18 \text{ 倍}, \qquad \frac{1}{1.18} = 0.85
$$

電流を1.18倍までしか増やせないなら、同じ電力を取り続けられるのは**電圧85%まで**です（筆者の試算）。

NERCの会合での発表が、これとぴったり合います。Schneiderは「整流器（交流を直流に直す入り口の部分）が電流の上限に当たるところまで電圧が下がったら、電池へ移る」と説明し、その値を全力で動いているときに約85%としています。Eatonも、全力なら約85%で上限に当たる、と書いています（[NERC 発表資料 2026年1月](https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/lmwg/20260127_lmwg_presentations.pdf)）。

ここで、2つの話がつながります。**電流が増えるから、上限に当たる。上限に当たるから、逃げる**。この作りのUPSでは、「電流を増やす」と「消える」は、同じ1つの性格の前半と後半です（筆者の読み）。

ただし、逃げ方はこれだけではありません。同じ資料でEatonは、上限に当たっても頭打ちのまま70%まで残り、そこから電池へ移る値を代表例に挙げています。それに、バージニアの脱落のいちばんの原因は、あとで出てくる「回数を数えるしくみ」だと、NERCの作業部会の[報告書案](https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/llwg/draft_llwg_white_paper_large_load_disturbance_performance_tosubmit.pdf)は書いています。

### 同じ電圧低下でも、計算の山か谷かで変わる

上限に当たる電圧は、そのとき何をしていたかで変わります。

| 電圧が下がった瞬間の負荷 | 上限に当たる電圧 |
|---|---|
| 全力で計算中 | 85% |
| 8割 | 68% |
| 半分（同期待ちが多い、など） | 42% |

（筆者の試算。Schneiderの発表では、負荷が半分のときの実際の設定は50%）

この作りなら、同じUPS、同じ電圧低下でも、**GPUが計算の山にいたか、待ち合わせの谷にいたか**で、残るか消えるかが変わりうる。学習中のAIは1秒前後で山と谷を行き来するので、結果は運に左右されます（筆者の読み）。

実際、同じ施設が違うふるまいをした記録があります。NERCの作業部会の報告書案によると、バージニアのある施設は、2025年5月の事故で電圧が72%まで下がったとき（最長0.067秒）、負荷の約2割しか離れませんでした。ところが翌月、もっと浅い75%の低下（最長0.075秒）では**全部**離れています（[NERC 報告書案 2026年12月](https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/llwg/draft_llwg_white_paper_large_load_disturbance_performance_tosubmit.pdf)）。報告書案は、事故ごとの起き方の違いで負荷の反応は変わりうる、と書くだけで、この施設の理由は示していません。山か谷かは候補の1つで、事故の形や、UPSが電圧をどう測るかの違いかもしれません（筆者の読み）。

### 消えるのは一瞬、戻るのはゆっくり

電圧は、事故が切り離されれば0.1秒もせずに戻ります。でも、UPSはすぐには帰ってきません。

従来のSchneiderの標準の動きは、**1秒ようすを見て、10秒かけて**戻す、です。理由も書いてあります。非常用のディーゼル発電機に合わせるためです。発電機は、急に重い負荷をかけられると回転が落ちてしまう。だから、そっと乗せる（[NERC 発表資料](https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/lmwg/20260127_lmwg_presentations.pdf)）。

停電から発電機で立ち上がる場面なら、これが正解です。ところが、相手が0.05秒で元気になった電力網でも、同じ手順で戻ってしまう。

さらに、**回数を数えるしくみ**もあります。「1分間に3回電圧が下がったら、電力網は調子が悪いとみなして自前の電源に移り、人が戻すまで帰らない」という設定です。2024年に消えた約1,500 MWのうち、約1,260 MWは3回目の電圧低下で離れ、数時間戻りませんでした（[NERC 事故報告](https://nerc.com/pa/rrm/ea/Documents/Incident_Review_Large_Load_Loss.pdf)）。

どれも、サーバーを守るためには筋の通った設計です。**「電力網に迷惑をかけない」という目的が、設計のときに入っていなかった**だけなのです（筆者の読み）。

## テキサスの試験：深さごとに、決まった秒数だけ踏ん張れ

### 規則の中身

テキサスの大部分に電気を送るERCOTは、2026年8月1日から、大きな計算用の負荷に「この範囲の電圧低下なら、離れるな」と求めています（[ERCOT NOGRR282](https://www.ercot.com/mktrules/issues/NOGRR282)）。対象は、1か所で75 MW以上、その半分以上が計算用の設備という施設です（[解説](https://datacenterdata.com/insights/policy/a/tx-ercot-nprr1308-lcl-definition/)）。2025年11月14日までに動いていたものなどは、外されています。

中心は、この表です。

| 残っている電圧 | 最低これだけは踏ん張る |
|---|---|
| 110〜120%（上がりすぎ） | 1秒 |
| 90〜110% | ずっと |
| 80〜90% | 2秒 |
| 50〜80% | 0.5秒 |
| 35〜50% | 0.25秒 |
| 35%未満（0%も含む） | 0.15秒 |

（2027年末までは例外があり、108%を超える電圧が5秒以上続くときは、機器を守るために離れてもよいことになっています）

加えて、中身の条件があります（どれも[規則の修正案](https://www.enr.com/ext/resources/2026/05/15/282NOGRR-30-ERCOT-Comments-051126.pdf)の2.15節。筆者の要約）。

1. **戻る**: 電圧が90%を超えたら、2秒以内に、事故前の電力の90%以上に戻る
2. **取り続ける**: 80〜90%のあいだは、電力網から電力を取り続ける。電圧が下がった割合までなら減らしてよい
3. **もっと深くても**: 2028年1月1日より後に接続の契約などの条件を満たす施設は、50〜80%でも同じ（それより前の施設は、機器ができるなら）
4. **逃げるなら、すぐ戻る**: 80%を下回る低下では、電池などに切り替える方式も使える。ただし、電圧が戻ってから0.25秒以内に戻り始め、0.5秒以内に90%へ
5. **取りすぎない**: ふだんの最大を超える電流は、1.5倍まで。それも0.5秒まで
6. **数えて逃げない**: 回数だけを理由に離れない。機器の都合でどうしても要る場合も、90秒に6回までは耐える

2番の「電圧が下がった割合まで減らしてよい」を、電流で言いかえてみます。電圧80%で電力も80%なら、電流は**ふだんと同じ**です。つまりこの規則は、定電力でもなく、ゼロでもなく、**「電流をだいたい一定にしていなさい」**と言っているのです（筆者の読み）。

![逃げても、しがみついても落ちる](/images/datacenter-voltage-dip/current-map.png)

下の青い線まで落ちれば「消えた」。緑の帯の上にはみ出せば「取りすぎ」。逃げても、しがみついても落ちます。緑の帯の中にいてよいのも0.5秒までで、そのあとは、ふだんの電流まで絞る必要があります。

### なぜ、しがみついてもだめなのか

電力網の側から見てみます。送電線はコイルのようなもので、大きな電流を流すほど、行き着いた先の電圧が下がります。弱い電力網（細くて長い道の先）ほど、よく下がります。

事故で元の電圧が80%に下がったとき、データセンターの入り口の電圧はどうなるか。

| 電力網の強さ | しがみつく（電力一定） | 電流を一定に | 消える |
|---|---|---|---|
| 強い（10） | 79% | 79% | 80% |
| 中くらい（5） | 75% | 77% | 80% |
| 弱い（3） | **答えなし** | 73% | 80% |

（筆者の試算。「強さ」は、電線どうしが触れたとき（短絡）に電力網が流せる電力が、負荷の何倍かという比。電圧を支える設備は無いと仮定）

いちばん下の「答えなし」は、計算のミスではありません。電流を増やす → 電圧がもっと下がる → もっと電流を増やす、がくり返されて、**つり合う点が存在しない**のです。電流に上限がなければ、電圧はくずれ落ちます。

逆に、消えるのも困ります。電圧が元に戻ったのに負荷だけいないと、弱い電力網では電圧がふだんの107%まで上がります（筆者の試算）。冒頭のバージニアの「第2波」は、この向きの現象でした。

しがみつけば電圧を引きずり落とし、消えれば電圧が跳ね上がる。だから、真ん中にいてほしい。規則の数字には、筋が通っています。

## 模型で試す：受かる設定、落ちる設定

いよいよ、模型を試験にかけます。

### 3つのつまみ

全力で動くデータセンターを1つ考えます。サーバーは電池に守られて、いつも100%で動き続けます。変えるのは、UPSの3つの設定だけです。

| つまみ | 昔ながら（従来品の例） | 直したあと |
|---|---|---|
| **① 逃げる境目** | 電流の上限に当たったら（85%）、全部電池へ | 50%までは、上限の電流のまま電力網からも取り、足りない分だけ電池で補う。0.4秒たったら電流を1.0倍まで絞る |
| **② 戻る速さ** | 1秒ようすを見て、10秒かけて戻す | 0.1秒ようすを見て、0.2秒で戻す |
| **③ 数え方** | 1分に3回で、人が戻すまで帰らない | 回数では逃げない |

値の多くは、筆者が勝手に作ったものではありません。①と②の「昔ながら」はSchneiderの従来品の値、③はNERCが挙げる典型例です。「直したあと」の50%、0.1秒、0.2秒は、Schneiderが新しいUPSの動きとして発表しているものに合わせました。Eatonも、0.2秒待って0.05秒で全力に戻す設定を示しています（[NERC 発表資料](https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/lmwg/20260127_lmwg_presentations.pdf)。どちらもメーカー自身の説明です。Schneiderの速い戻し方は短い電圧低下のときだけで、長引いたら従来のゆっくりした戻し方になります）。

「0.4秒で1.0倍まで絞る」だけは、発表に見当たらず、**筆者が足しました**。理由はあとで書きます。

試験は5つ。規則の表の、それぞれいちばん厳しい端と、「82秒のあいだに6回」の連発です。連発は、2024年の事故の回数と長さを参考に、筆者が時刻を決めました。電圧が上がりすぎる側は試していません。

### 結果：8通りのうち、受かるのは1つだけ

![8通りの成績表](/images/datacenter-voltage-dip/scorecard.png)

（筆者の試算。規則の読み方に幅があるところは、厳しいほうで判定）

昔ながらの設定は、**5つとも不合格**でした。Eatonの従来の値（70%で電池へ、5秒待って5秒で戻す）に替えても、5つとも不合格です。80%の浅い低下では残れるのに、1.18倍の電流が2秒続いて「取りすぎ」になります。そして、つまみを1つか2つ直しただけでは、必ずどこかで落ちます。

- **②だけ直す**: 戻りは速くなった。でも80%の浅い低下で、途中で消えてしまう。80〜90%では「取り続ける」ことが条件なので、いくら速く戻っても不合格
- **①だけ直す**: 浅い低下は平気になった。でも深い低下では電池に逃げるしかなく、そこから戻るのに10秒かかる
- **①と②を直す**: 1回ずつなら全部合格。ところが連発の3回目で、数えるしくみが働いて帰ってこなくなる
- **3つとも直す**: 全部合格

いちばん怖いのは、3番目だと思います。**1回ずつの試験を全部通ったのに、本番の連発で落ちる**。単体テストは全部緑なのに、結合テストで落ちるのと同じです。

![6連発](/images/datacenter-voltage-dip/six-dips.png)

### しがみつく側の落とし穴：1.18倍でも、2秒は長すぎる

さきほど筆者が足した「0.4秒で1.0倍まで絞る」を外すと、どうなるか。**80%の試験で不合格**になります。電流は1.18倍で、上限の1.5倍よりずっと小さい。でも、それが2秒続くからです。規則が取りすぎを許すのは、0.5秒までです。

つまり、合格への道はかなり細い。残る、でも取りすぎない、しかも0.5秒で行儀よく絞る。ここまでやって、ようやく合格です（規則の「取りすぎ」を、ふだんの最大を少しでも超えた電流と読んだ場合。筆者の読み）。

電池もUPSもなしで、電流の上限も決めずにしがみついたら、もっと単純に落ちます。50%の低下で電流は2.0倍、35%で2.9倍になります（筆者の試算）。

### 必要なのは、電池の量ではなかった

合格した設定で、電池がどれだけ電気を出したかも数えました。100 MWの施設で、1回の電圧低下あたり**6〜12 kWh**です（筆者の試算）。いちばん多い12 kWhでも、家庭用の蓄電池1台分くらい（筆者の見立て）。

UPSの電池は、停電のときに発電機が立ち上がるまでの数分をつなぐために、もともと入っています。電圧低下をしのぐ量は、とっくに足りているのです。足りなかったのは**動かし方**でした。

[電力ゆれの回](https://zenn.dev/ziyun510/articles/ai-training-power-swing)でも、ゆれを消すのに必要なのは量（kWh）ではなく出力（MW）と回数だ、という結論になりました。今回も同じところに着きました。

### 提出された計算モデルでも、7割近くが落ちた

筆者の小さな模型だけでは心もとないので、ERCOTの試験の結果を見ます。

ERCOTは2026年の秋、これからつなぐ予定の大きな負荷**約260件**について、提出された計算モデルを規則の電圧低下にかけました。11月に出た途中の結果は、こうです（[ERCOT 2026年11月](https://www.ercot.com/files/docs/2026/11/18/4.-BZ-VRT-Review-and-Next-Steps_Nov2026-LLWG.pdf)）。

- 耐えた: **31%**
- 耐えられなかった: **69%**
- 見つかった不備の内訳: 負荷が全部か一部消えたが68%、**戻りが遅い**が24%

「消える」と「戻りが遅い」。筆者の模型の①と②と、同じ場所でつまずいているように見えます（筆者の読み）。

ただし、落ちたのは**モデル**で、実物ではありません。実際の機器の設定がモデルに入っていなかっただけ、という施設もありそうです（筆者の読み）。施設の側は、改善したモデルを2027年の初めに出し直せます。規則に耐えると示せないと、電気をつなぐ手続きの先へ進めません。設定ひとつが、**巨大な施設がいつ動き出すか**を左右するようになりました。

## 正直なところ：この模型で言えないこと

- **3本の電線の違い**: 送電線の事故は、3本のうち1本だけ電圧が大きく下がることが多いです。模型は3本を同じとみなしました。実物は、1本だけ深く下がったときのほうが難しいかもしれません
- **UPS以外の道**: 冷却のポンプやファン、保護リレー（異常を見つけて電気を切る見張り役）、電磁スイッチ（電磁石の力で接点を閉じておく部品）も、電圧低下で止まったり切れたりします。UPSだけ直しても、冷却が止まれば施設は止まります
- **テキサスで実際に起きたこと**: ERCOTで記録された100 MW以上の脱落は、暗号資産の施設が中心です。NERCの報告書案は、UPSの切り替えによるデータセンターの脱落は、テキサスではまだ見つかっていないとしています（[報告書案](https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/llwg/draft_llwg_white_paper_large_load_disturbance_performance_tosubmit.pdf)）。UPSで消える話の実例は、主にバージニアです
- **AIサーバーの電源の実測**: 今のAIサーバー用電源に電圧低下を与えて、電流の波形まで公開した第三者の試験は、見つけられませんでした。電流が増える実例は、暗号資産の施設と、メーカーの評価基板のものです
- **電源1台の模型は、厳しめかもしれない**: 筆者の模型は、全力なら57%・0.5秒の低下で止まります。Infineonの基板は同じ低下でも動き続けました。試験の負荷が書かれていないので単純には比べられませんが、止まるまでの時間は目安と考えてください
- **新しい設定の弱点**: 速く戻す設定が、発電機で動いているときにも同じように働くと困ります。電力網と発電機のどちらにつながっているかで、動きを変える必要があるはずです（筆者の読み）

## ロボットに持ち帰る：着地の瞬間、電池が「弱い電力網」になる

この話は、そのままロボットの中で起きます。

電池には内部抵抗があります。モーターの制御器は、サーバーの電源と同じ定電力負荷です（同じ動きをさせるなら、電圧が下がっても同じ電力がほしい）。着地の瞬間に3 kWを引くと仮定すると、こうなります。

| 電池の内部抵抗 | 電圧（もとは48 V） | 電流 |
|---|---|---|
| 50 mΩ | 44.6 V | 67 A |
| 100 mΩ | 40.6 V | 74 A |
| 150 mΩ（冷えた、古い） | 35.2 V | 85 A |
| 200 mΩ | **答えなし** | |

（筆者の試算。電池の電圧は48 V、抵抗だけの簡単な模型）

さっきの表と同じ「答えなし」が出ました。冬の朝だけロボットが着地で落ちるなら、弱い電力網で起きる電圧のくずれと、同じ形かもしれません（筆者の見立て）。

3つのつまみも、そのまま使えます。

1. **境目**: 電圧が下がったら、電源を切るのではなく、まず電流の上限を絞って粘る
2. **戻り**: 電圧が戻ったら、何秒で力を戻すかを決めておく。遅すぎると転ぶ
3. **数え方**: 「低電圧を3回検出したら停止」という保護が、歩くたびに数を増やしていないか確かめる

48 Vの電源まわりの話は、[48 Vの回](https://zenn.dev/ziyun510/articles/humanoid-48v)と[回生の回](https://zenn.dev/ziyun510/articles/bf90cc9bef8b3e)にも書いています。

## 昔の技術が、形を変えて生きる

「電圧が下がっても離れるな」という要求には、先輩がいます。太陽光や風力の発電所です。数が少ないうちは、電圧が下がったら電力網から離れるのがふつうでした。数が増えて、一斉に離れると危なくなり、踏ん張ることを求める規則が広がりました（よく知られた流れを、筆者がまとめたもの）。電流を絞ってつながり続け、電圧が戻ったら素早く戻す。そのための制御は、もう世の中に大量にあります。

UPSの入り口も、太陽光のインバータ（直流を交流に直す箱）も、中身は同じ「交流と直流をつなぐ変換器」です。向きが逆なだけ。だから、発電所で育った技が、そのまま使う側で生きます（筆者の読み）。

新しいのは技術ではなく、**役割**です。「守られる客」だったデータセンターが、「電力網を一緒に支える仲間」になることを求められています。

日本にも、いずれ来る話です。日本エネルギー経済研究所の2026年10月の資料は、大規模な需要に特化した電力網の安定化対策は日本ではまだ未整備で、調査中だとまとめています（[IEEJ](https://eneken.ieej.or.jp/data/13610.pdf)）。

## まとめ

- AIデータセンターは**定電力負荷**。電圧が下がると、同じ電力を取ろうとして電流を増やす。70%なら1.43倍
- ただし瞬間には増えない。**いったん減ってから、交流の1周期から数周期で増える**（筆者の模型）
- 電流には上限がある。あるUPSの例では1.18倍なので、全力なら**電圧85%で限界**が来て、電池へ逃げる。ほかに「1分に3回」と数えて逃げるしくみもある
- テキサスの規則は、消えっぱなしも、しがみつきすぎも許さない。求めているのは「**電流をだいたい一定にして、すぐ戻る**」こと（筆者の読み）
- 模型では、**逃げる境目、戻る速さ、数え方の3つを全部直した設定だけ**が受かった。しかも、残っているあいだの電流を0.5秒以内に絞ることが条件
- 足りないのは電池の量ではなく、動かし方

電力網とAIのあいだにある壁は、発電所の数だけではありません。0.1秒の行儀のよさも、壁の1つです。そしてこちらは、発電所を建てるよりずっと早く直せます（筆者の見立て）。

## 計算コード

標準ライブラリだけで動きます（matplotlib があればグラフも描きます）。つまみの値を変えて、自分の設定が受かるか試してみてください。

:::details voltage_dip.py（全文）
```python
# voltage_dip.py
# 「電圧が下がると、AIデータセンターはなぜ電流を増やし、なぜ消えるのか」の計算コード。
# 標準ライブラリだけで計算し、matplotlib があればグラフも描きます（無ければ飛ばします）。
# 電圧・電流・電力は「ふだんを1とした割合」で数えます（電源1台の計算だけ、W と V を使います）。
# 規則の試験そのものではありません。設定の違いが効く向きを見るための、小さな模型です。
import math

# ---------------------------------------------------------------
# 1. 同じ電力を取り続けると、電流は何倍になるか
# ---------------------------------------------------------------
print("== 1. 電力が一定なら、電流は 1/電圧 ==")
for v in (0.9, 0.85, 0.8, 0.7, 2 / 3, 0.5):
    print(f"電圧 {v*100:.0f}% → 電流 {1/v:.2f} 倍")

# ---------------------------------------------------------------
# 2. サーバー電源1台の中身
#    外側のループ（遅い）がコンデンサの電圧を見て、取り込む電力を決める。
#    電流のループはずっと速いので、指令どおりに流れるとみなす。
#    mode="ff": 入力の電圧を見て、すぐ電流を増やす（約1周期の遅れ）
#    mode="slow": 入力の電圧を見ない。コンデンサの電圧が下がってから増やす
# ---------------------------------------------------------------
P0, VIN, C, VB0 = 3000.0, 230.0, 1170e-6, 400.0  # 出力[W], 入力[V], コンデンサ[F], その電圧[V]
VB_MIN = 330.0       # これより下がると、後ろの回路が止まる（仮定）
I_MAX = 1.7          # 電流の上限。ふだんの1.7倍（仮定）
F_LOOP = 10.0        # 外側のループの速さ [Hz]（仮定）
T_FF = 1 / 60        # 入力の電圧を測る遅れ [s]。60 Hz の1周期（仮定）


def psu(depth, dur, mode, f_loop=F_LOOP, t_end=0.6, t0=0.1, dt=1e-5, load=1.0):
    """電圧が depth（割合）まで dur 秒下がったときの、電流とコンデンサの電圧"""
    w = 2 * math.pi * f_loop
    kp = C * VB0 * w / P0            # 比例ゲイン（電力の割合 / V）
    ki = kp * w / 4                  # 積分ゲイン
    vb, integ, vm = VB0, load, 1.0
    out, stopped = [], None
    for n in range(int(t_end / dt)):
        t = n * dt
        v = depth if t0 <= t < t0 + dur else 1.0
        e = VB0 - vb
        u = min(max(kp * e + integ, 0.0), 2.0)
        if 0.0 < u < 2.0:
            integ += ki * e * dt
        vm += (v - vm) / T_FF * dt
        seen = vm if mode == "ff" else 1.0
        i = min(u * v / seen**2, I_MAX)       # 電流（ふだん=1）
        if vb < VB_MIN and stopped is None:
            stopped = t - t0
        if stopped is not None:
            i = 0.0
        else:
            vb += (i * v * P0 - load * P0) / (C * vb) * dt
        out.append((t - t0, v, i, vb))
    return out, stopped


print("\n== 2. サーバー電源1台（3 kW、コンデンサ 1170 µF） ==")
hold = 0.5 * C * (VB0**2 - VB_MIN**2)
print(f"コンデンサの蓄え {hold:.0f} J → 入力が0でも {hold/P0*1e3:.0f} ミリ秒もつ")
for mode, name in (("ff", "入力の電圧を見る型"), ("slow", "見ない型")):
    for depth, dur in ((0.8, 0.2), (0.7, 0.2), (0.5, 0.05), (0.5, 0.2)):
        o, st = psu(depth, dur, mode)
        dip = [x for x in o if 0 <= x[0] < dur]
        first = dip[200][2]                    # 2ミリ秒後
        peak = max(x[2] for x in dip)
        tup = next((x[0] for x in dip if x[2] >= 1.0 + 0.9 * (min(1 / depth, I_MAX) - 1)), None)
        s = f"{st*1e3:.0f} ミリ秒で停止" if st is not None else f"止まらない（コンデンサは最低 {min(x[3] for x in o):.0f} V）"
        tu = f"{tup*1e3:.0f} ミリ秒でほぼ増えきる" if tup is not None else "増えきらない"
        print(f"{name}: {depth*100:.0f}% が {dur*1e3:.0f} ミリ秒 → 2ミリ秒後 {first:.2f} 倍、最大 {peak:.2f} 倍（{tu}）、{s}")

for f in (15, 20, 30):
    _, st = psu(0.7, 0.2, "slow", f_loop=f)
    print(f"見ない型で、外側のループを {f} Hz にすると: 70% が 200 ミリ秒 → "
          + (f"{st*1e3:.0f} ミリ秒で停止" if st is not None else "止まらない"))

# ---------------------------------------------------------------
# 3. 停電対策の電源（UPS）は、電圧がどこまで下がると電流の上限に当たるか
# ---------------------------------------------------------------
I_UPS = 1520 / 1291      # 電流の上限 / 定格の入力電流（Schneider Galaxy VX 1000 kW の仕様値）
print(f"\n== 3. 電流の上限（ふだんの {I_UPS:.2f} 倍）に当たる電圧 ==")
for load, name in ((1.0, "全力"), (0.8, "8割"), (0.5, "半分"), (0.25, "4分の1")):
    print(f"{name}で動いているとき: 電圧 {load/I_UPS*100:.0f}%")

# ---------------------------------------------------------------
# 4. 施設まるごとの模型。UPS の3つのつまみを変えて、規則の表に当てる
# ---------------------------------------------------------------
DT = 0.002


class Setting:
    """v_batt: この電圧を下回ったら電池へ逃げる。None なら、電流の上限に当たったら逃げる
    wait, ramp: 戻る前の確認 [s] と、0→全力の時間 [s]
    count: 1分にこの回数を数えたら、人が戻すまで帰らない。None なら数えない
    limit: 電流の上限。None なら上限なし
    trim: 取りすぎがこの秒数続いたら、電流をふだんの1.0倍まで絞る。None なら絞らない"""
    def __init__(self, v_batt=None, wait=1.0, ramp=10.0, count=3, limit=I_UPS, trim=None):
        self.v_batt, self.wait, self.ramp = v_batt, wait, ramp
        self.count, self.limit, self.trim = count, limit, trim


def knobs(mix, fast, nocount):
    """3つのつまみ。何も直さないと、Schneider の従来品の値（数えるのは NERC の典型例）"""
    k = {}
    if mix:
        k.update(v_batt=0.50, trim=0.4)      # trim は筆者が足した
    if fast:
        k.update(wait=0.1, ramp=0.2)
    if nocount:
        k.update(count=None)
    return Setting(**k)


def run(s, volt, t_end, load=1.0):
    """電力網から取る電力と電流の時間変化。サーバーは電池に守られて動き続ける"""
    on, ready, scale, locked, dips, was_low, over = True, 0.0, 1.0, False, [], False, 0.0
    out = []
    for n in range(int(t_end / DT)):
        t = n * DT
        v = volt(t)
        low = v < 0.85
        if low and not was_low:
            dips = [d for d in dips if t - d < 60] + [t]
            if s.count and len(dips) >= s.count:
                locked = True
        was_low = low
        cap = s.limit * v if s.limit else 9.9
        if s.v_batt is None:
            leave = cap < load               # 全力を取れなくなったら、電力網から離れる
        else:
            leave = v < s.v_batt
        if s.trim is not None and over >= s.trim and v <= 0.9:
            cap = v                          # 電流をふだんの1.0倍まで絞る
        if leave or locked:
            on, ready, scale = False, 0.0, 0.0
        elif not on:
            ready = ready + DT if v > 0.9 else 0.0
            if ready >= s.wait:
                on = True
        if on and scale < 1.0:
            scale = min(1.0, scale + DT / s.ramp)
        p = min(load * scale, cap) if on and v > 0.01 else 0.0
        i = p / v if v > 0.01 else 0.0
        if v > 0.9:
            over = 0.0
        elif i > 1.0 + 1e-6:
            over += DT
        out.append((t, v, p, i))
    return out


# 規則の表（2.15 の表A）の、いちばん厳しい端
CASES = [("80%まで 2秒", 0.80, 2.0), ("50%まで 0.5秒", 0.50, 0.5),
         ("35%まで 0.25秒", 0.35, 0.25), ("0%まで 0.15秒", 0.0, 0.15)]
SIX = [0, 1, 16, 32, 48, 82]          # 6連発の時刻 [s]（仮定）。深さ30%、60ミリ秒


def judge(s, load=1.0):
    """各試験で、だめだった理由を集める（空なら合格）"""
    res = {}
    for name, d, dur in CASES + [("6連発", 0.30, 0.06)]:
        starts = SIX if name == "6連発" else [0]
        end = starts[-1] + dur
        volt = lambda t: d if any(1 + a <= t < 1 + a + dur - 1e-9 for a in starts) else 1.0
        o = run(s, volt, 1 + end + 15, load)
        bad = []
        # (1) 電圧が戻って2秒以内に、事故前の90%へ戻り、そのまま続くか
        after = [x for x in o if x[0] >= 1 + end - 1e-9]
        low = [x[0] for x in after if x[2] < 0.9 * load]
        back = (low[-1] + DT - 1 - end) if low else 0.0
        if back > 14.9:
            back = math.inf
        if back > 2.0:
            bad.append("戻らない" if back == math.inf else f"戻りが遅い（{back:.1f}秒）")
        # (2) 途中で、電圧に比例した分まで取り続けているか
        #     80〜90%: 取り続けないと不合格
        #     80%未満: 電池へ逃げてもよいが、0.25秒以内に戻り始め、0.5秒以内に90%
        #     （50%未満は2秒でよいという読み方もできる。ここでは厳しいほうで見る）
        inside = [x[2] for x in o if 1 + min(0.05, dur / 2) <= x[0] < 1 + dur - 1e-9]
        if min(inside) < d * load - 1e-6 or (d < 0.5 and min(inside) == 0):
            begin = next((x[0] - 1 - end for x in after if x[2] > 0), math.inf)
            if d >= 0.8:
                bad.append("途中で消える")
            elif back <= 2.0 and (back > 0.5 or begin > 0.25):
                bad.append("電池から0.5秒で戻れない")
        # (3) 電流は、ふだんの最大の1.5倍まで。ふだんの最大を超えてよいのは0.5秒まで
        ipk = max(x[3] for x in o)
        longest = cur = 0
        for x in o:
            cur = cur + 1 if x[3] > 1.0 + 1e-6 else 0
            longest = max(longest, cur)
        if ipk > 1.5 + 1e-6:
            bad.append(f"電流が{ipk:.1f}倍")
        if longest * DT > 0.5 + 1e-6:
            bad.append(f"取りすぎが{longest*DT:.1f}秒続く")
        res[name] = (bad, back, ipk)
    return res


print("\n== 4. 3つのつまみの8通り（全力で動いているとき） ==")
RESULTS = {}
for mix in (False, True):
    for fast in (False, True):
        for nocount in (False, True):
            r = judge(knobs(mix, fast, nocount))
            RESULTS[(mix, fast, nocount)] = r
            ng = [f"{k}: {'、'.join(b)}" for k, (b, _, _) in r.items() if b]
            tag = f"混ぜる{'○' if mix else '×'} 速く戻る{'○' if fast else '×'} 数えない{'○' if nocount else '×'}"
            print(f"{tag} → {'合格' if not ng else f'不合格 {len(ng)}/5'}")
            for x in ng:
                print(f"    {x}")
OTHERS = [("3つとも直すが、途中で電流を絞らない", Setting(v_batt=0.5, wait=0.1, ramp=0.2, count=None)),
          ("Eaton の従来の値（70%で電池へ、5秒待って5秒で戻す。数えるのは同じ）", Setting(v_batt=0.7, wait=5, ramp=5)),
          ("電池なし・電流の上限なしで、しがみつく", Setting(v_batt=0.0, limit=None, count=None))]
for title, st in OTHERS:
    print(title)
    for k, (b, back, ipk) in judge(st).items():
        print(f"    {k}: {'、'.join(b) if b else '合格'}（最大の電流 {ipk:.2f} 倍）")

print("\n同じ「昔ながら」の設定で、負荷の大きさだけ変えると")
for load in (1.0, 0.8, 0.5):
    r = judge(knobs(False, False, False), load)
    print(f"  負荷 {load*100:.0f}%: " + "、".join(f"{k} {'×' if b else '○'}" for k, (b, _, _) in r.items()))

# 合格した設定で、電池が出す電気の量（100 MW の施設）
print("\n合格した設定で電池が補う量（100 MW の施設）")
for name, d, dur in CASES:
    volt = lambda t: d if 1 <= t < 1 + dur - 1e-9 else 1.0
    o = run(knobs(True, True, True), volt, 1 + dur + 3)
    e = sum(1.0 - x[2] for x in o) * DT * 100e6
    print(f"  {name}: {e/3.6e6:.1f} kWh")

# ---------------------------------------------------------------
# 5. 弱い電力網では、しがみつくほど電圧が下がる
#    電力網を「電圧源＋コイル」とみなす。scr は電力網の強さ（短絡容量 / 負荷）
# ---------------------------------------------------------------
def grid_v(e, scr, kind):
    x = 1 / scr
    if kind == "power":                       # 電力が一定
        q = e**4 - 4 * x * x
        return math.sqrt((e * e + math.sqrt(q)) / 2) if q >= 0 else None
    if kind == "current":                     # 電流が一定
        q = e * e - x * x
        return math.sqrt(q) if q > 0 else None
    return e                                  # 消えた


print("\n== 5. 電力網の元の電圧が80%に下がったとき、受電点の電圧 ==")
for scr in (10, 5, 3):
    row = []
    for kind, name in (("power", "電力が一定"), ("current", "電流が一定"), ("gone", "消えた")):
        v = grid_v(0.8, scr, kind)
        row.append(f"{name} " + (f"{v*100:.0f}%" if v else "答えなし（電圧がくずれる）"))
    print(f"強さ {scr}: " + "、".join(row))
print("事故が終わって元の電圧が100%に戻ったのに、負荷だけ消えていると")
for scr in (10, 5, 3):
    tap = 1 / grid_v(1.0, scr, "power")
    print(f"  強さ {scr}: ふだんを100%として {tap*100:.0f}%")

# ---------------------------------------------------------------
# 6. ロボットに持ち帰る: 電池の内部抵抗が増えると、同じ電力でも電圧が下がる
#    V = E - R I,  P = V I  →  V = (E + sqrt(E^2 - 4RP)) / 2
# ---------------------------------------------------------------
E_BAT, P_ROBOT = 48.0, 3000.0          # 電池の電圧 [V]、着地の瞬間の電力 [W]（仮定）
print(f"\n== 6. ロボットの電池（{E_BAT:.0f} V）から {P_ROBOT/1e3:.0f} kW を引く ==")
for r in (0.05, 0.10, 0.15, 0.20):
    q = E_BAT**2 - 4 * r * P_ROBOT
    pmax = E_BAT**2 / (4 * r)
    if q >= 0:
        v = (E_BAT + math.sqrt(q)) / 2
        print(f"内部抵抗 {r*1e3:.0f} mΩ: 電圧 {v:.1f} V、電流 {P_ROBOT/v:.0f} A（引ける上限 {pmax/1e3:.1f} kW）")
    else:
        print(f"内部抵抗 {r*1e3:.0f} mΩ: 答えなし（引ける上限 {pmax/1e3:.1f} kW）")


# ---------------------------------------------------------------
# グラフ（matplotlib があるときだけ）
# ---------------------------------------------------------------
def plots(outdir="."):
    try:
        import matplotlib
        matplotlib.use("Agg")
        import matplotlib.pyplot as plt
    except ImportError:
        print("\n(matplotlib が無いのでグラフは飛ばします)")
        return
    import logging
    import os
    from matplotlib import font_manager
    logging.getLogger("matplotlib.font_manager").setLevel(logging.ERROR)
    have = {f.name for f in font_manager.fontManager.ttflist}
    jp = [f for f in ("IPAPGothic", "IPAexGothic", "Noto Sans CJK JP",
                      "Hiragino Sans", "Yu Gothic") if f in have]
    paper, ink, orange, blue, red, green = "#FBF6EA", "#2E2A26", "#E07A1F", "#2F6DB5", "#C0392B", "#4C8A39"
    plt.rcParams.update({
        "font.family": jp + ["sans-serif"], "font.size": 22, "axes.unicode_minus": False,
        "figure.facecolor": paper, "axes.facecolor": paper, "savefig.facecolor": paper,
        "text.color": ink, "axes.labelcolor": ink, "axes.edgecolor": ink,
        "xtick.color": ink, "ytick.color": ink, "path.sketch": (0.9, 90, 2)})

    def finish(fig, axes, name):
        for ax in axes:
            for sp in ("top", "right"):
                ax.spines[sp].set_visible(False)
        fig.tight_layout()
        fig.savefig(os.path.join(outdir, name), dpi=100)
        plt.close(fig)

    def new(*a, **k):
        fig, ax = plt.subplots(*a, figsize=(12.8, 7.2), **k)
        fig.patch.set_sketch_params(None)
        return fig, ax

    # 図: 電源1台の電流
    fig, ax = new()
    for mode, col in (("ff", red), ("slow", blue)):
        o, st = psu(0.7, 0.2, mode)
        o = [x for x in o if -0.02 <= x[0] <= 0.1][::20]
        ax.plot([x[0] * 1e3 for x in o], [x[2] for x in o], color=col, lw=4.5, sketch_params=None)
    ax.axhline(1, color=ink, lw=1.5, ls="--", sketch_params=None)
    ax.axvspan(0, 100, color="#CFE0F3", alpha=.45, lw=0)
    ax.text(72, 0.1, "電圧が70%に下がっている", fontsize=23, ha="center")
    ax.text(18, 1.7, "入力の電圧を見る型：約16ミリ秒で、ほぼ1.4倍", fontsize=25, color=red)
    ax.annotate("見ない型：ゆっくり増えて、\n44ミリ秒で力つきて停止", (43.5, 0.9), (52, 0.62), fontsize=25, color=blue, va="center",
                arrowprops=dict(arrowstyle="->", color=blue, lw=3, sketch_params=None))
    ax.annotate("最初の一瞬は、\nむしろ減る", (1.2, 0.72), (5, 0.36), fontsize=23, va="center",
                arrowprops=dict(arrowstyle="->", color=ink, lw=2.5, sketch_params=None))
    ax.set_xlim(-20, 100)
    ax.set_ylim(0, 1.85)
    ax.set_yticks([0, 0.5, 1, 1.5])
    ax.set_yticklabels(["0", "0.5倍", "ふだん", "1.5倍"])
    ax.set_xlabel("電圧が下がってからの時間 [ミリ秒]")
    ax.set_ylabel("電流")
    ax.set_title("電流は、いったん減ってから増える（筆者の試算）", fontsize=31, pad=16)
    finish(fig, [ax], "psu-current.png")

    # 図: 電圧と電流の地図
    fig, ax = new()
    vs = [0.35 + 0.65 * k / 300 for k in range(301)]
    ax.fill_between([50, 90], [1, 1], [1.5, 1.5], color="#CDE5C0", lw=0, zorder=1)
    ax.plot([v * 100 for v in vs], [1 / v for v in vs], color=red, lw=5, sketch_params=None, zorder=5)
    ax.plot([35, 100], [1.5, 1.5], color=ink, lw=3, ls="--", sketch_params=None, zorder=4)
    ax.plot([v * 100 for v in vs if v >= 0.5], [min(1 / v, I_UPS) for v in vs if v >= 0.5], color=green, lw=6, sketch_params=None, zorder=6)
    ax.plot([100, 85, 85, 35], [1, I_UPS, 0, 0], color=blue, lw=5, sketch_params=None, zorder=3, clip_on=False)
    ax.text(98, 2.2, "しがみつく：同じ電力を取り続ける", fontsize=25, color=red)
    ax.text(99, 1.56, "規則の上限 1.5倍", fontsize=23)
    ax.plot([90, 50], [1, 1], color=green, lw=6, ls=(0, (2, 1)), sketch_params=None, zorder=6)
    ax.text(68, 0.68, "合格した設定：頭打ちで残り、\n0.5秒以内に1.0倍（点線）へ絞る", fontsize=24, color=green, ha="center", va="center", linespacing=1.2)
    ax.annotate("緑の帯に\nいてよいのは\n0.5秒まで", (51, 1.4), (42, 0.95), fontsize=22, ha="center", va="center",
                arrowprops=dict(arrowstyle="->", color=ink, lw=2.5, sketch_params=None))
    ax.text(60, 0.12, "逃げる：電力網からは消えて見える", fontsize=25, color=blue, ha="center")
    ax.set_xlim(100, 35)
    ax.set_ylim(0, 2.9)
    ax.set_xticks([100, 90, 80, 70, 60, 50, 40])
    ax.set_yticks([0, 1, 1.5, 2])
    ax.set_yticklabels(["0", "ふだん", "1.5倍", "2倍"])
    ax.set_xlabel("残っている電圧 [%]　（右へ行くほど深い低下）")
    ax.set_ylabel("電力網から取る電流")
    ax.set_title("逃げても、しがみついても落ちる（筆者の試算）", fontsize=30, pad=16)
    finish(fig, [ax], "current-map.png")

    # 図: 6連発で、電力網から見た電力
    def six(t):
        return 0.30 if any(1 + a <= t < 1.06 + a for a in SIX) else 1.0
    fig, axes = new(2, 1, sharex=True)
    for ax, st, col, name in ((axes[0], knobs(False, False, False), blue, "昔ながらの設定：3回目で、帰ってこなくなる"),
                              (axes[1], knobs(True, True, True), green, "3つとも直した設定：6回とも、すぐ戻る")):
        o = run(st, six, 100)[::5]
        ax.fill_between([x[0] for x in o], [x[2] * 100 for x in o], color=col, alpha=.25, lw=0)
        ax.plot([x[0] for x in o], [x[2] * 100 for x in o], color=col, lw=3.5, sketch_params=None)
        for a in SIX:
            ax.plot([1 + a], [124], marker="v", ms=13, color=red, mec=ink, sketch_params=None, clip_on=False)
        ax.set_ylim(0, 128)
        ax.set_yticks([0, 50, 100])
        ax.set_yticklabels(["0", "50%", "100%"])
        ax.set_title(name, fontsize=26, color=col, pad=14)
        ax.set_xlim(0, 100)
    axes[1].set_xlabel("時間 [秒]　（▼＝一瞬の電圧低下、0.06秒ずつ）")
    fig.supylabel("電力網から取る電力", fontsize=22)
    finish(fig, axes, "six-dips.png")

    # 図: 8通りの成績表
    fig, ax = new()
    names = [c[0] for c in CASES] + ["6連発"]
    keys = sorted(RESULTS, key=lambda k: (sum(k), k[::-1]))
    for r, k in enumerate(keys):
        y = len(keys) - 1 - r
        ok = not any(RESULTS[k][n][0] for n in names)
        if ok:
            ax.axhspan(y - .5, y + .5, color="#CDE5C0", lw=0)
        for x, on in enumerate(k):
            ax.text(x, y, "直した" if on else "昔のまま", fontsize=19, ha="center", va="center", color=ink if on else "#A39B8E")
        for x, n in enumerate(names):
            bad = bool(RESULTS[k][n][0])
            ax.text(3.35 + x * 1.12, y, "×" if bad else "○", fontsize=34, ha="center", va="center", color=red if bad else green)
    for x, n in enumerate(("①境目", "②戻り", "③数え方")):
        ax.text(x, 7.95, n, fontsize=23, ha="center", va="center", color=blue)
    for x, n in enumerate(names):
        ax.text(3.35 + x * 1.12, 7.95, n.replace("まで ", "\n"), fontsize=20, ha="center", va="center", linespacing=1.1)
    ax.plot([2.68, 2.68], [-.5, 8.4], color=ink, lw=2.5)
    ax.plot([-.5, 8.5], [7.45, 7.45], color=ink, lw=2.5)
    ax.set_xlim(-.55, 8.55)
    ax.set_ylim(-.55, 8.5)
    ax.axis("off")
    ax.set_title("8通りのうち、全部受かるのは1つだけ（筆者の試算）", fontsize=30, pad=10)
    finish(fig, [ax], "scorecard.png")
    print(f"\nグラフを {outdir} に保存しました")


if __name__ == "__main__":
    import sys
    plots(sys.argv[1] if len(sys.argv) > 1 else ".")
```
:::

:::details 実行結果
```
== 1. 電力が一定なら、電流は 1/電圧 ==
電圧 90% → 電流 1.11 倍
電圧 85% → 電流 1.18 倍
電圧 80% → 電流 1.25 倍
電圧 70% → 電流 1.43 倍
電圧 67% → 電流 1.50 倍
電圧 50% → 電流 2.00 倍

== 2. サーバー電源1台（3 kW、コンデンサ 1170 µF） ==
コンデンサの蓄え 30 J → 入力が0でも 10 ミリ秒もつ
入力の電圧を見る型: 80% が 200 ミリ秒 → 2ミリ秒後 0.87 倍、最大 1.36 倍（15 ミリ秒でほぼ増えきる）、止まらない（コンデンサは最低 383 V）
入力の電圧を見る型: 70% が 200 ミリ秒 → 2ミリ秒後 0.80 倍、最大 1.63 倍（16 ミリ秒でほぼ増えきる）、止まらない（コンデンサは最低 373 V）
入力の電圧を見る型: 50% が 50 ミリ秒 → 2ミリ秒後 0.61 倍、最大 1.70 倍（16 ミリ秒でほぼ増えきる）、32 ミリ秒で停止
入力の電圧を見る型: 50% が 200 ミリ秒 → 2ミリ秒後 0.61 倍、最大 1.70 倍（16 ミリ秒でほぼ増えきる）、32 ミリ秒で停止
見ない型: 80% が 200 ミリ秒 → 2ミリ秒後 0.84 倍、最大 1.33 倍（36 ミリ秒でほぼ増えきる）、止まらない（コンデンサは最低 360 V）
見ない型: 70% が 200 ミリ秒 → 2ミリ秒後 0.74 倍、最大 1.40 倍（42 ミリ秒でほぼ増えきる）、44 ミリ秒で停止
見ない型: 50% が 50 ミリ秒 → 2ミリ秒後 0.55 倍、最大 0.88 倍（増えきらない）、15 ミリ秒で停止
見ない型: 50% が 200 ミリ秒 → 2ミリ秒後 0.55 倍、最大 0.88 倍（増えきらない）、15 ミリ秒で停止
見ない型で、外側のループを 15 Hz にすると: 70% が 200 ミリ秒 → 189 ミリ秒で停止
見ない型で、外側のループを 20 Hz にすると: 70% が 200 ミリ秒 → 止まらない
見ない型で、外側のループを 30 Hz にすると: 70% が 200 ミリ秒 → 止まらない

== 3. 電流の上限（ふだんの 1.18 倍）に当たる電圧 ==
全力で動いているとき: 電圧 85%
8割で動いているとき: 電圧 68%
半分で動いているとき: 電圧 42%
4分の1で動いているとき: 電圧 21%

== 4. 3つのつまみの8通り（全力で動いているとき） ==
混ぜる× 速く戻る× 数えない× → 不合格 5/5
    80%まで 2秒: 戻りが遅い（10.0秒）、途中で消える
    50%まで 0.5秒: 戻りが遅い（10.0秒）
    35%まで 0.25秒: 戻りが遅い（10.0秒）
    0%まで 0.15秒: 戻りが遅い（10.0秒）
    6連発: 戻らない
混ぜる× 速く戻る× 数えない○ → 不合格 5/5
    80%まで 2秒: 戻りが遅い（10.0秒）、途中で消える
    50%まで 0.5秒: 戻りが遅い（10.0秒）
    35%まで 0.25秒: 戻りが遅い（10.0秒）
    0%まで 0.15秒: 戻りが遅い（10.0秒）
    6連発: 戻りが遅い（10.0秒）
混ぜる× 速く戻る○ 数えない× → 不合格 2/5
    80%まで 2秒: 途中で消える
    6連発: 戻らない
混ぜる× 速く戻る○ 数えない○ → 不合格 1/5
    80%まで 2秒: 途中で消える
混ぜる○ 速く戻る× 数えない× → 不合格 3/5
    35%まで 0.25秒: 戻りが遅い（10.0秒）
    0%まで 0.15秒: 戻りが遅い（10.0秒）
    6連発: 戻らない
混ぜる○ 速く戻る× 数えない○ → 不合格 3/5
    35%まで 0.25秒: 戻りが遅い（10.0秒）
    0%まで 0.15秒: 戻りが遅い（10.0秒）
    6連発: 戻りが遅い（10.0秒）
混ぜる○ 速く戻る○ 数えない× → 不合格 1/5
    6連発: 戻らない
混ぜる○ 速く戻る○ 数えない○ → 合格
3つとも直すが、途中で電流を絞らない
    80%まで 2秒: 取りすぎが2.0秒続く（最大の電流 1.18 倍）
    50%まで 0.5秒: 合格（最大の電流 1.18 倍）
    35%まで 0.25秒: 合格（最大の電流 1.00 倍）
    0%まで 0.15秒: 合格（最大の電流 1.00 倍）
    6連発: 合格（最大の電流 1.00 倍）
Eaton の従来の値（70%で電池へ、5秒待って5秒で戻す。数えるのは同じ）
    80%まで 2秒: 取りすぎが2.0秒続く（最大の電流 1.18 倍）
    50%まで 0.5秒: 戻りが遅い（9.5秒）（最大の電流 1.00 倍）
    35%まで 0.25秒: 戻りが遅い（9.5秒）（最大の電流 1.00 倍）
    0%まで 0.15秒: 戻りが遅い（9.5秒）（最大の電流 1.00 倍）
    6連発: 戻らない（最大の電流 1.00 倍）
電池なし・電流の上限なしで、しがみつく
    80%まで 2秒: 取りすぎが2.0秒続く（最大の電流 1.25 倍）
    50%まで 0.5秒: 電流が2.0倍（最大の電流 2.00 倍）
    35%まで 0.25秒: 電流が2.9倍（最大の電流 2.86 倍）
    0%まで 0.15秒: 合格（最大の電流 1.00 倍）
    6連発: 電流が3.3倍（最大の電流 3.33 倍）

同じ「昔ながら」の設定で、負荷の大きさだけ変えると
  負荷 100%: 80%まで 2秒 ×、50%まで 0.5秒 ×、35%まで 0.25秒 ×、0%まで 0.15秒 ×、6連発 ×
  負荷 80%: 80%まで 2秒 ○、50%まで 0.5秒 ×、35%まで 0.25秒 ×、0%まで 0.15秒 ×、6連発 ×
  負荷 50%: 80%まで 2秒 ○、50%まで 0.5秒 ○、35%まで 0.25秒 ×、0%まで 0.15秒 ×、6連発 ×

合格した設定で電池が補う量（100 MW の施設）
  80%まで 2秒: 9.5 kWh
  50%まで 0.5秒: 6.0 kWh
  35%まで 0.25秒: 12.4 kWh
  0%まで 0.15秒: 9.6 kWh

== 5. 電力網の元の電圧が80%に下がったとき、受電点の電圧 ==
強さ 10: 電力が一定 79%、電流が一定 79%、消えた 80%
強さ 5: 電力が一定 75%、電流が一定 77%、消えた 80%
強さ 3: 電力が一定 答えなし（電圧がくずれる）、電流が一定 73%、消えた 80%
事故が終わって元の電圧が100%に戻ったのに、負荷だけ消えていると
  強さ 10: ふだんを100%として 101%
  強さ 5: ふだんを100%として 102%
  強さ 3: ふだんを100%として 107%

== 6. ロボットの電池（48 V）から 3 kW を引く ==
内部抵抗 50 mΩ: 電圧 44.6 V、電流 67 A（引ける上限 11.5 kW）
内部抵抗 100 mΩ: 電圧 40.6 V、電流 74 A（引ける上限 5.8 kW）
内部抵抗 150 mΩ: 電圧 35.2 V、電流 85 A（引ける上限 3.8 kW）
内部抵抗 200 mΩ: 答えなし（引ける上限 2.9 kW）
```
:::

## 参考

**事故と規則**
- [PJM: July 22, 2026 Dominion Load Transfer Event（2026年8月6日の会議資料）](https://www.pjm.com/-/media/DotCom/committees-groups/committees/oc/2026/20260806/20260806-item-05---dominion-july-loss-of-load-event---presentation.pdf)
- [PJM Inside Lines: 同じ事故の解説](https://insidelines.pjm.com/pjm-dominion-review-large-load-transfer-event/)
- [ERCOT: NOGRR282 のページ](https://www.ercot.com/mktrules/issues/NOGRR282)
- [ERCOT: NOGRR282 修正案（2026年5月11日）](https://www.enr.com/ext/resources/2026/05/15/282NOGRR-30-ERCOT-Comments-051126.pdf)
- [ERCOT: 電圧低下の試験の途中結果（2026年11月）](https://www.ercot.com/files/docs/2026/11/18/4.-BZ-VRT-Review-and-Next-Steps_Nov2026-LLWG.pdf)
- [NERC: 2024年7月の負荷脱落の報告](https://nerc.com/pa/rrm/ea/Documents/Incident_Review_Large_Load_Loss.pdf)
- [NERC: 暗号資産の施設の負荷脱落の報告（2026年1月）](https://www.nerc.com/globalassets/our-work/reports/event-reports/incident_review_considering_voltage-sensitive_crypto_load_reductions.pdf)
- [NERC 作業部会の報告書案（2026年12月）](https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/llwg/draft_llwg_white_paper_large_load_disturbance_performance_tosubmit.pdf)
- [IEEJ アウトルックの報告資料（2026年10月）](https://eneken.ieej.or.jp/data/13610.pdf)

**電源とUPS**
- [NERC 負荷モデル作業部会の発表資料（Schneider、Eaton、Vertiv ほか、2026年1月）](https://www.nerc.com/globalassets/who-we-are/standing-committees/rstc/lmwg/20260127_lmwg_presentations.pdf)
- [Schneider Electric: Galaxy VX の仕様書](https://www.productinfo.schneider-electric.com/galaxyvx_ul/5968bd3b46e0fb0001f24e08/990-5451E%20Technical%20Specifications%20480%20V/English/990-5451K_EN.pdf)
- [Infineon: 3 kW PFC 評価基板](https://www.infineon.com/assets/row/public/documents/24/42/infineon-applicationnote-eval-3kw-db-pfc-c7-2-applicationnotes-en.pdf)
- [TI: UCD3138 による PFC の設計](https://ti.com/lit/pdf/slua708)、[評価基板のガイド](https://ti.com/lit/SLUU885)
- [Advanced Energy: ORV3 用サーバー電源](https://www.advancedenergy.com/getmedia/a0b372ed-7676-4d99-ae69-810fe673007f/eng-orv3-hpr-psu-datasheet.pdf)

**AIの電力の動き**
- [POLCA: Power Oversubscription in LLM Cloud Providers](https://arxiv.org/pdf/2308.12908.pdf)
- [Power Stabilization for AI Training Datacenters（arXiv 2508.14318）](https://arxiv.org/pdf/2508.14318)
