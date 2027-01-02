---
title: "🕵️テスラの新しい変圧器の中身を推理する ── 変換は本当に減ったのか"
emoji: "🕵️"
type: "tech"
topics: ["tesla", "datacenter", "energy", "パワーエレクトロニクス", "python"]
published: false
---

## はじめに：3つの箱が、1つになった

2026年11月17日、テスラが「Powercore」という箱を発表しました。電力網の高い電圧と、電池やサーバーの低い電圧のあいだに置く装置です。

いままで、この場所には役目の違う装置が3つ並んでいました。

- **変圧器**: 電圧を上げ下げする。鉄心にコイルを巻いて、油に漬けたタンクが多い
- **インバータ**: 直流（電池の電気）を、交流（電力網の電気）に直す
- **遮断器**: 事故が起きたら電気を切る。家のブレーカーの親玉

Powercoreは、この3つの働きを1つの箱にまとめたと言います（[テスラの発表](https://x.com/Tesla_Megapack/status/2122738271256211706)）。初号機が動くのは2027年の予定です。

![箱は3つから1つに](/images/tesla-powercore-inside/three-boxes.png)

テスラの発表によると、電池につなぐ場合に2回だった変換が1回になり、前の方式は損失が2倍あったそうです（[テスラの発表](https://x.com/Tesla_Megapack/status/2122738271256211706)）。すごい話です。でも、ここで引っかかりました。

**変換は、本当に減ったのでしょうか。**

箱の数が減ったことと、箱の中でやっていることが減ったことは、別の話です。鍋と炊飯器とトースターを1台にまとめても、調理の手間が3分の1になるとは限りません。

困ったことに、中の回路は公表されていません。そこで今回は、公表されている数字だけを手がかりに、**箱の中身を順番に推理**してみます。

以前の[電力問題の回](https://zenn.dev/ziyun510/articles/ai-datacenter-power-countries)では、AIの計算資源が足りない理由が、実は「電気をつなぐ順番待ち」になっている、という話をしました。電気をつなぐのに要る変圧器も足りません。2026年3月の米国エネルギー省の説明会では、変電所や発電所に置く大型のもので納期が3年から最長4年に延び、街なかで使う小さめの配電用でも、2024年には1〜2年かそれ以上だったと報告されました（[米エネルギー省](https://www.energy.gov/sites/default/files/2026-03/Distribution-Transformer-Convening-Webinar-Transcript.pdf)）。Powercoreが置き換えようとしているのは、大型のほうではなく、その1つ下、34.5 kVまでの変圧器です。

### こんな人におすすめ

- 「テスラが変圧器を作った」というニュースを見て、何がすごいのか気になった人
- AIデータセンターの電気の入り口で何が起きているのか、そこにどんな商売の機会があるのかを知りたい人
- メーカーの発表を、数字で確かめながら読む練習をしたい人
- パワエレを勉強していて、半導体の変圧器（SST）の中身をざっとつかみたい人

読み終わると、次のことが自分で計算できるようになります。

- 「損失が半分」が、何と比べた話なのか
- 34.5 kVに届くには、半導体の小さな箱を何段積めばよいか
- 0.0001秒で電気を切ると、事故の電流はどこまで小さくなるか
- その遮断器が、ふだん何kWの熱を出すか

後半では、「なぜテスラが、なぜ今、変圧器を自分で作るのか」も考えます。

:::message
**この記事は推理です。** Powercoreの回路、半導体の種類と仕入れ先、中に並ぶ小さな変換器（セル）の数は、筆者が探した範囲では公表されていません。

- 公表された数字には出典をつけています。ほとんどが**メーカー自身の発表値**で、第三者の測定はまだ見つかりません
- 計算と推測には「筆者の試算」「筆者の仮定」「筆者の読み」と書いています

出典は2027年1月2日時点で読んだものです。計算コードは最後に全部載せています。

公開されている資料と、教科書にある計算だけで書いた、勉強のための記事です。実際の設備の設計や運転、点検の判断には使わないでください。
:::

## 手がかり：公表されていること、いないこと

まず、証拠品を机に並べます。

| 項目 | 公表値 |
|---|---|
| 電力網の側 | 交流10〜34.5 kV |
| 設備の側 | 直流800〜2,000 V |
| 連続の出力 | 34.5 kVのとき 9 MVA / 7.4 MW |
| 短時間の出力 | 10 MVA |
| 効率 | ピークで98.86% |
| 遮断器 | 半導体式を内蔵。故障を切るのが、ふつうの遮断器より最大1,000倍速い |
| 整備 | 部品ごとに現地で交換できる |
| 油 | 燃える油を使わない |

（[テスラの発表](https://x.com/Tesla_Megapack/status/2122738271256211706)）

これとは別に、故障を**100マイクロ秒**で切るという数字を、業界メディアが伝えています（[Data Center Dynamics](https://www.datacenterdynamics.com/en/news/tesla-unveils-powercore-solid-state-transformer-platform-aimed-at-data-centers/)、[ESS News](https://www.ess-news.com/2026/11/19/tesla-unveils-powercore-medium-voltage-power-electronics-platform/)）。発表文には載っていない数字です。

MWは実際に運ぶ電力、MVAは「電圧×電流」の大きさです。電力網を支えるときは、仕事をしない電流も流すので、MVAのほうが大きくなります。

ここから、すぐにわかることが2つあります。

1つ目。**つなぐ先の電力網は、交流のまま**です。直流なのは、箱の反対側だけ。電池も太陽光パネルもGPUも中身は直流なので、敷地の中は直流でまとめ、電力網との境目で1回だけ交流に直す、という考え方が読み取れます（筆者の読み）。

2つ目。34.5 kVで9 MVAなら、電流は**約151 A**です（筆者の試算）。7.4 MWという大きな電力なのに、電流は家庭のブレーカー数軒分しかありません。電圧が高いと電流は小さくて済む。これは[48 Vの回](https://zenn.dev/ziyun510/articles/humanoid-48v)でロボットの電圧を決めたときと同じ理屈です。

反対側の直流はどうでしょう。800 Vで7.4 MWを流すと、**9,250 A**になります（筆者の試算）。2,000 Vなら3,700 A。Powercoreが800 Vのときも7.4 MWを出せるのかは、公表値からは読み取れません。

:::message
**AIエンジニアがつまずくところ：いちばん良い数字は、いちばん良い条件の数字**
「9 MVA」は34.5 kVのときの値です。もっと低い13.8 kVの電力網につなぎ、電流の上限が同じだとすると、出せるのは**約3.6 MVA**。10 kVなら約2.6 MVAです（筆者の試算）。実際、SMAの大型インバータには、電流の上限が同じ3,850 Aで、つなぐ電圧の高さだけで出力が4,000〜4,600 kVAに分かれる4機種があります（[SMA](https://files.sma.de/downloads/SC4xxxUP-DS-en_us-35.pdf)）。中のつなぎ方を変えて電流を増やす作りなら話は別ですが、そこは公表されていません。ベンチマークの最高スコアが、どの設定で出たのかを見るのと同じです。
:::

## 推理1：変換は、本当に減ったのか

### 箱を数えると、減っている

いまのテスラの大型蓄電池（Megapack）は、中に入っているインバータが電池の直流を480 Vの交流に直し、そのあと外の変圧器で電圧を上げます。Powercoreは、電池の直流から高い電圧の交流を「1段で」作る、というのがテスラの説明です（[テスラの発表](https://x.com/Tesla_Megapack/status/2122738271256211706)）。

インバータで1回、変圧器で1回。合わせて2回が、1回になった。箱を数えれば、そのとおりです。

### 半導体の「橋」を数えると、増えているかもしれない

でも、変圧器はただの鉄と銅です。半導体のスイッチは1つも入っていません。

そこで、箱ではなく**半導体のスイッチの組**を数えてみます。直流と交流を入れかえるスイッチの組は、形が橋に似ているので「ブリッジ」と呼ばれます。電気が、この橋を何本渡るかを数えるわけです。

![半導体の橋を数える](/images/tesla-powercore-inside/bridges.png)

まず、**電池を電力網につなぐ場合**です。

**今までの方式**は、橋が1本。インバータだけです。あとは変圧器を通るだけです（電池にインバータを直結する、一般的な形で数えています。いまのMegapackの中の回路も公表されていません）。

**半導体の変圧器**（SST、Solid-State Transformer）では、事情が変わります。変圧器は、流す交流の周波数を上げると小さくできます。だから、まず直流を電力網よりずっと速い交流に直し、小さな変圧器を通し、また直流に戻してから、最後に電力網の60 Hzの交流を作る。これがよくある形です。半導体メーカーのテキサス・インスツルメンツ（TI）が公開している設計例も、この2段の形をしています（[TI TIDUFJ2A](https://www.ti.com/lit/ug/tidufj2a/tidufj2a.pdf)）。

- 前半: 直流 → 橋 → 小さな変圧器 → 橋 → 直流
- 後半: 直流 → 橋 → 電力網の交流

橋は**3本**です。今までより2本多い。

中には、途中の直流をはさまない「1段」の方式もあります。米国のEnphaseは、開発中のSSTを1段の変換だと説明しています（[Enphase](https://www.nasdaq.com/press-release/enphase-energy-announces-development-iq-solid-state-transformer-ai-data-centers-2026)）。この場合でも、変圧器の両側に橋が要るので2本。今までの1本より多くなります（筆者の読み）。

つまり電池につなぐ場合は、どちらの形でも、**減ったのは箱の数で、半導体の仕事はむしろ増えている**可能性が高い。

Powercoreがどちらの形なのかは公表されていません。「1段」という言葉だけでは決められないのです。箱の外から見た回数なのか、箱の中の半導体の回数なのかが書かれていないからです。競合のHeron Powerも、中の回路は明かさないまま、自社の装置を「1段の変換」と呼んでいます（[Heron Power 技術資料](https://files.heronpower.com/heron-800vdc-blueprint.pdf)）。

### データセンターでは、箱はもっと減る。でも橋は

つなぐ相手がGPUだと、減る箱はもっと多くなります。

今までのデータセンターでは、変圧器のあとに、停電に備える電源（UPS。交流を直流に直し、また交流に戻す箱）と、サーバーの電源が続きます。Heron Powerは、変圧器も1段と数えて、この流れを4段から2段に減らせると説明しています（[Heron Power 技術資料](https://files.heronpower.com/heron-800vdc-blueprint.pdf)）。残る2段は、SSTと、800 Vをさらに低い電圧に下げる、ラック（サーバーの棚）の中の電源です。

では、橋の数はどうでしょう。

| 電力網から、ラックの中で数十Vに下げる所まで | 橋の数 |
|---|---|
| 今まで: UPSで2本、サーバーの電源で3本ほど | 約5本 |
| SST: 箱の中で2〜3本、ラックの中の電源で2本ほど | 4〜5本 |

（筆者の数え方。UPSは、いつも直流に直してから交流に戻す型と仮定。SSTのほうは、停電に備える電池を800 Vの側につなぐ前提。GPUが実際に使う1 V前後に下げる最後の変換は、どちらにも残るので数えていません）

**減るとしても1本ほど**です。箱ほどには減りません。

それでもHeronは、流れ全体の効率が93.6%から97.0%に上がり、損失は半分ほどになると計算しています。効いているのは橋の本数より、1本あたりの損失の小ささと、大きな変圧器やUPSを省けることなのでしょう（筆者の読み）。

### 「損失は半分」は、比べる相手しだい

では、「前の方式は損失が2倍だった」というテスラの説明（[テスラの発表](https://x.com/Tesla_Megapack/status/2122738271256211706)）は、うそなのでしょうか。計算してみます。

ピーク効率98.86%なら、損失は1.14%。これと、今までの「インバータ×変圧器」を比べます。

| 今までの2台の組み合わせ | 合わせた損失 | Powercoreの何倍か |
|---|---|---|
| ふつうのインバータ98.5% × 変圧器を全力で使う99.0% | 2.49% | **2.2倍** |
| ふつうのインバータ98.5% × 変圧器の効率がよい所99.53% | 1.96% | **1.7倍** |
| 最新のSiCインバータ99.2% × 変圧器を全力で使う99.0% | 1.79% | **1.6倍** |
| 最新のSiCインバータ99.2% × 変圧器の効率がよい所99.53% | 1.27% | **1.1倍** |

（筆者の試算。SiCは損失の小さい新しい半導体で、あとで説明します。インバータは[SMAの従来機](https://files.sma.de/downloads/SC4xxxUP-DS-en_us-35.pdf)の、いろいろな出力での効率をならした値（冷却などの電気を含む）と、[SiCを使う新型](https://sma-america.com/newsroom/news-details/large-scale-battery-inverter-sunny-central-storage-up-s)のピーク値（含まない）。変圧器は[米国の最低効率の規則](https://www.law.cornell.edu/cfr/text/10/431.196)にある、能力の半分で使ったときの値と、[Sungrowの34.5 kV機](https://info-support.sungrowpower.com/application/pdf/2025/01/14/DS_20250107_MVS3200-US_Datasheet_V19_EN%28NA%29.pdf)の、全力で使ったときの値。測る条件はばらばらなので、目安です）

「2倍」になる組み合わせは、たしかにあります。でも、最新のインバータと、変圧器の効率がよい所を組めば、**差は1割ほどまで縮みます**。

テスラが比べた相手は、480 Vのインバータと別置きの変圧器を使う、今の自社の蓄電池のようです。ただ、その効率が何%で、どの出力で比べたのかは書かれていません。しかも、今のMegapackのインバータも、すでにSiCを使っています（[Electrek](https://electrek.co/2026/11/17/tesla-powercore-solid-state-transformer-heron-link/)）。表のSiCの行に近いなら、2倍には届きにくい計算です（筆者の読み）。

それでも、技術としては見事だと思います。もし2段の形なら、合計98.86%を出すには、1段あたり**99.43%**が要ります（筆者の試算。遮断器や冷却の分は無視）。橋を増やしながら損失を減らすのですから、橋1本あたりの損失をかなり削らないと成り立ちません。

:::message
**推理1の答え**
箱は、確かに減った。でも半導体が働く回数は、電池をつなぐ場合はむしろ増えていそうで、データセンターでもあまり変わらない。それでも損失が減ったのなら、すごいのは「変換を省いたこと」ではなく「**たくさんの変換を、ほとんど損なしでこなしていること**」のほうです（筆者の読み）。
:::

## 推理2：中には、同じ小さな箱が何十個も並んでいる

### 半導体1つでは、まるで届かない

電力網の電線は3本で1組です（1本ぶんを「1相」と呼びます）。34.5 kVは、そのうち2本のあいだの電圧です。電線1本と地面のあいだで見ると、交流の山の高さは**約28 kV**になります（筆者の試算）。

一方、いま買える大電力用のSiC（炭化ケイ素。[テスラを解剖した回](https://zenn.dev/ziyun510/articles/c35fd2121dd738)で出てきた、損失の小さい半導体です）は、耐えられる電圧が3.3 kVあたりまでの品がよく使われます。TIの設計例も3.3 kV品です。しかも、ぎりぎりまでは使いません。TIの例では、3.3 kV品にかける電圧は2.2 kVです（[TI TIDUFJ2A](https://www.ti.com/lit/ug/tidufj2a/tidufj2a.pdf)）。

2 kVほどの踏み台で、28 kVの棚に手を伸ばす。届かないなら、**積む**しかありません。

![小さな箱を積む](/images/tesla-powercore-inside/cell-stack.png)

橋と小さな変圧器をひと組にした箱を「セル」と呼びます。電力網の側ではセルを縦に積んで電圧を足し合わせ、反対側では横に並べて電流を足し合わせます。

電力網の電圧が1割高い日も届くように、素子（半導体の部品1つ）は定格（耐えられる電圧の上限）の65%までで使う、と仮定すると、必要な段数はこうなります。

| 使う素子 | 1相の段数 | 3相の合計 | 1個あたりの出力 |
|---|---|---|---|
| 1.2 kV品 | 40段 | 120個 | 62 kW |
| 1.7 kV品 | 29段 | 87個 | 85 kW |
| **3.3 kV品** | **15段** | **45個** | **164 kW** |
| 10 kV品 | 5段 | 15個 | 493 kW |

（筆者の試算。予備は数えていません）

筆者の読みは、3.3 kV品で1相15段前後です。1個あたり約160 kWは、電気自動車1台のモータを動かすインバータと同じくらいの大きさです（筆者の見立て）。テスラが長年、大量に作ってきたサイズの電力変換器を積み木にしている、と考えると筋が通ります。

競合の答え合わせもできます。Heron Powerは、140 kWのセルを30個、1相に10段だと公表しています（[Heron Power 技術資料](https://files.heronpower.com/heron-800vdc-blueprint.pdf)）。筆者の計算の15段より少ないので、Heronはもっと高い電圧に耐える素子か、1セルで高い電圧を作れる回路を使っているのでしょう。Powercoreも同じ工夫をしていれば、15段より少なくなります。逆に、TIの設計例と同じ作り（1セルで交流1,000 V）なら20段です。15は前後に動く数字ですが、**「1つや2つではなく、3相で十数個以上を積む」は、まず動かない**と見ています。

### 直列は、1つ壊れると全部止まる

積むと、別の問題が出ます。クリスマスの豆電球と同じで、直列は1個切れると全部消えます。

1個のセルが1年に故障する確率を1%と仮定してみます。

| 1相あたりの予備 | 1年のうちに止まる確率 |
|---|---|
| なし | 36% |
| 1個 | 3.2% |
| 2個 | 0.18% |

（筆者の試算。故障はばらばらに起き、1年間直さないと仮定）

壊れたセルだけを素通りさせて、予備で動き続ける。ストレージのRAIDと同じ考え方です。Heronは1相につき2個まで壊れても動くと公表しています。Powercoreも、予備を内蔵して装置1台で最大99.7%の稼働率だと説明しています（[テスラの発表](https://x.com/Tesla_Megapack/status/2122738271256211706)）。「部品ごとに現地で交換できる」という公表値も、中身が同じ箱の繰り返しなら納得できます（筆者の読み）。

ただし、予備のセルで守れるのは、箱の中の故障だけです。電力網そのものが一瞬途切れたら、予備が何個あっても電気は来ません。そちらは**800 Vの側につないだ電池**の役目です。テスラも、データセンターではMegapackを直流の側に直接つなぎ、停電への備えや負荷のゆれをならすのに使うと書いています（[テスラの発表](https://x.com/Tesla_Megapack/status/2122738271256211706)）。中の故障は予備のセルで、外の停電は電池で。2段構えです（筆者の整理）。

### いちばん難しいのは、たぶん絶縁

セルの担当は2 kVほど。なら、中の小さな変圧器も2 kVに耐えればよさそうです。

ところが、そうはいきません。積み木のいちばん上のセルは、地面から見ると28 kVの高さに浮いています。反対側は、800〜2,000 Vの設備につながっている。その境目に立っているのが、小さな変圧器です。TIの設計例も、各セルの変圧器は**電力網の電圧まるごと**に耐えなければならない、と書いています（[TI TIDUFJ2A](https://www.ti.com/lit/ug/tidufj2a/tidufj2a.pdf)）。

雷のことも考えなければいけません。35 kV級のふつうの変圧器は、標準で150 kVの雷を模した電圧に耐えるように作られます（[Eatonの設計ガイド](https://eaton.com/content/dam/eaton/products/design-guides---consultant-audience/canada/cag/eaton-pad-mounted-transformers-consulting-application-guide-tb01909001e-tab-17-ca08104001e-ca.pdf)）。同じ水準を求められるなら、できるだけ小さくしたい変圧器に、分厚い絶縁が要ります。

周波数を上げれば、変圧器は軽くできます。ABBが鉄道用にまとめた表では、1 kgあたりの出力が50 Hzで450〜530 VA、10 kHzで3,500 VAと、約7倍です（[ABB](https://library.e.abb.com/public/aa540228f875a641c1257ab8003ae5e7/37-40%20sr108_72dpi.pdf)）。周波数は200倍なのに、7倍で止まる。同じ記事は、周波数を上げていくと、大きさを決めるのは鉄心やコイルではなく**絶縁の距離**になる、と説明しています。

## 寄り道：ねらいは「小さい」より「早く手に入る」こと？

### 変圧器は縮む。でも、全体はあまり縮まない

中の変圧器が軽くなるなら、装置も小さくなりそうです。でも大事なのは、部品の大きさではなく**全部合わせた大きさ**です。

Microchipの技術記事によると、1 m³あたりで扱える電力はこうなっています（[Microchip](https://www.microchip.com/content/dam/mchp/documents/sic/ProductDocuments/SupportingCollateral/How-SSTs-are-Reshaping-Data-Center-Infrastructure.pdf)）。

| 装置 | 1 m³あたりの電力 |
|---|---|
| 油入り変圧器だけ | 約450 kW |
| いまの13.8 kVのSST | 約100 kW |
| 今までのひとそろい（13.8 kVの変圧器＋整流器など） | 約109 kW |
| 今までのひとそろい（その手前の34.5 kVの変圧器も足す） | 約88 kW |

（整流器は、交流を直流に直す箱）

変圧器だけと比べれば、SSTのほうがずっと場所を取ります。周りの箱まで足して、**ようやく同じくらい**です。

重さでも似た話があります。ABBが電車用に作ったSSTの試作機は、冷却まで入れて4,500 kgで1.2 MW。1 kgあたり約0.27 kWです（筆者の計算）。ABBが書いている当時の「変圧器＋整流器」は1 kgあたり0.2〜0.35 kVAなので、その範囲の中に収まってしまいます（[ABB](https://library.e.abb.com/public/fc192d38056fa3b3c12579f20055483b/11-17%201m211_EN_72dpi.pdf)。こちらの数字に冷却が入っているかは不明）。ABBは、次の世代なら0.5〜0.75に届くと見込んでいました。

筆者はXで、「全体の体積はそこまで減らない気がする。一番のねらいは、大型の変圧器の供給不足と納期の解消なのか」と質問しました。答えてくださったのは、パワーエレクトロニクス研究者の山本真義先生です。体積については「仰る通り」で、電力装置の体積は**熱と絶縁で決まる**ので、設備の体積はそこまで減らない、とのことでした（[山本先生の投稿](https://x.com/YamamotoPENU/status/2139275467723247753)）。

今のところ、小ささは、まだはっきりした勝ち目ではありません。ただ、これから変わるかもしれません。Microchipの記事は、業界の目標として1 m³あたり1,000 kW、今の約10倍を挙げています。床の面積で測れば、3割減るというHeronや、3分の1から5分の1で済むというSungrowの主張もあります（[Energy-Storage.news](https://www.energy-storage.news/teslas-solid-state-transformer-got-everybodys-attention-how-does-it-compare-to-other-ssts/)）。どれもメーカー側の数字です。

### 一番のねらいは、納期らしい

では、何がうれしいのか。同じ返事で、山本先生は**納期**が一番のポイントだと答えています。変圧器を油なし（オイルレス）にできるので、**5年かかるものが6か月になりうる**、という見方です（[山本先生の投稿](https://x.com/YamamotoPENU/status/2139275467723247753)）。どの大きさの変圧器の話かは、書かれていません。

高周波にすると変圧器を小さく、油なしにもでき、量産のハードルがとても低くなる、とも書いています（[山本先生の投稿](https://x.com/YamamotoPENU/status/2139258369840140712)）。ただし、周波数を上げれば必ず油が消えるわけではありません。さっきのABBのSSTは、9個の変圧器を1つの油のタンクに入れていました（[ABB](https://library.e.abb.com/public/fc192d38056fa3b3c12579f20055483b/11-17%201m211_EN_72dpi.pdf)）。

テスラの発表にも、近い話が出てきます。今の中くらいの電圧の変圧器は「注文を受けてから作る品」で、変圧器の供給不足が新しい太陽光発電所の足を引っぱっている。Powercoreは1つの標準品を量産で増やす、と書いています（[テスラの発表](https://x.com/Tesla_Megapack/status/2122738271256211706)）。ただ、納期が何か月になるとは書いていません。

そして、何年が何か月になるのかは、**どの変圧器と比べるか**で大きく変わります。

| 誰の話か | 今までの装置 | SST |
|---|---|---|
| 山本先生（X。大型の変圧器についての質問への返事） | 5年 | 6か月が可能 |
| Heron Power（データセンターの一式。一番長く待つ箱で） | 46週（約11か月） | 24週（約5か月半。自社の説明） |
| 米エネルギー省（変電所などの大型） | 3年〜最長4年 | （比べていない） |
| 米エネルギー省（配電用、2024年の値） | 1〜2年か、それ以上。2019年は3〜6か月 | （比べていない） |

（[山本先生の投稿](https://x.com/YamamotoPENU/status/2139275467723247753)、[Heron Power 技術資料](https://files.heronpower.com/heron-800vdc-blueprint.pdf)、[米エネルギー省](https://www.energy.gov/sites/default/files/2026-03/Distribution-Transformer-Convening-Webinar-Transcript.pdf)）

SSTの側は、どちらも**半年くらい**です。ただし、これは実績ではありません。山本先生のは「可能」という見方で、Heronのは、量産を始める前のメーカーが自分で示した数字です。

しかも、Heronの資料をよく見ると、ふつうの変圧器だけなら16〜20週で、SSTの24週より**早い**のです。一番長く待つのは、開閉器盤（スイッチと遮断器をまとめた箱）の46〜48週。つまりHeronの言う「早い」は、変圧器が早く来るという話ではなく、**別々に待っていた箱が1つで済む**という話です（筆者の読み）。配電用の変圧器の納期も、2026年3月の時点で、ここ数か月で落ち着いてきたとメーカーが話していました（[米エネルギー省](https://www.energy.gov/sites/default/files/2026-03/Distribution-Transformer-Convening-Webinar-Transcript.pdf)）。

もう1つ。送電線のもっと高い電圧を34.5 kVに下ろす、変電所の大きな変圧器は、Powercoreを置いても残ります。エネルギー省が3年から最長4年と言ったのは、この仲間です。代わりに、34.5 kVを13.8 kVに下げる変圧器なら1段なくせます。行列の全部ではなく、一部が消えるわけです（筆者の読み）。

### もう1つの利点は、銅

山本先生は、**銅**もメリットに挙げています。銅の値段が上がっているので、高周波の変圧器で銅の量を減らせるのも効く、という話です（[山本先生の投稿](https://x.com/YamamotoPENU/status/2139275467723247753)）。周波数を上げるほど変圧器が軽くなる、さっきのABBの表とも合います。Powercoreで銅が何kg減るのかは、公表が見つかりませんでした。

## 推理3：0.0001秒で切る遮断器

筆者がいちばん「すごい」と思ったのは、ここです。

### 電流が育つ前に切る

遮断器のすぐ内側で絶縁が壊れて、短絡（ショート）したとします。電力網から、ものすごい電流が流れ込もうとします（遮断器より手前の事故は、この箱では切れません。変電所側の遮断器の仕事です）。

ただし、電流は一瞬では増えません。電線や変電所の変圧器がコイルとして働き、電流の増え方にブレーキをかけるからです。短絡すると約8,400 Aを流せる強さの電力網を仮定すると（短絡容量500 MVA）、増え方は**1マイクロ秒に約4.5 A**（筆者の試算）。放っておくと、約4ミリ秒で12 kA、ふだんの57倍まで育ちます。

![電流が育つ前に切る](/images/tesla-powercore-inside/fault-current.png)

| | 切り終わるまで | 電流の山 |
|---|---|---|
| 機械式の遮断器 | 約75ミリ秒 | 約12 kA |
| 半導体の遮断器 | 0.1ミリ秒 | 約0.27 kA |

（筆者の試算。機械式の時間は[Siemensの36 kV級の真空遮断器](https://assets.new.siemens.com/siemens/assets/api/uuid:24d17ae6-b745-40be-8799-9c79b36edd4e/HG-11-04-3AH4-Catalog-EN_original.pdf)の上限値で、事故を見つける時間は入っていません。短絡した瞬間しだいで、機械式の最初の山は2倍近くになることもあります）

機械式は、金属の接点をばねで引き離します。物が動くので、どうしても数十ミリ秒かかります。その間、12 kAが何往復もします。

半導体は、物が動きません。12 kAに育つ前の、ふだんの山（約0.21 kA）に毛が生えたくらいの電流で切れます。部品を熱で壊す力の目安は「電流の2乗×時間」です。これを比べると、**100万倍以上**の差になります（筆者の試算）。テスラも「故障のエネルギーを大きく減らせる」と書いています。「最大1,000倍速い」という説明（[テスラの発表](https://x.com/Tesla_Megapack/status/2122738271256211706)）も、75ミリ秒と100マイクロ秒を比べれば750倍なので、桁として無理はありません。

### 100マイクロ秒のほとんどは、「待ち」の時間

計算していて、おもしろいことに気づきました。

スイッチを開けても、電流はすぐゼロになりません。コイルは電流を流し続けようとします。無理に止めると電圧が跳ね上がるので、[回生の回](https://zenn.dev/ziyun510/articles/bf90cc9bef8b3e)で出てきたのと同じように、余ったエネルギーを食べる部品（避雷器）が要ります。避雷器が電圧を約48 kV（ふだんの山の1.7倍。筆者の仮定）に抑えながらエネルギーを食べ終わるまで、電流はじわじわ減っていきます。

全部で100マイクロ秒に収めるには、事故に気づいてスイッチを開けるまでが**約13マイクロ秒**。残りの約87マイクロ秒は、電流が消えるのを待つ時間です（筆者の試算）。速さの勝負は、スイッチそのものより、「事故だと見抜く速さ」と「逃げ場を失ったエネルギーの始末」にあるわけです。

しかも、この時間は電力網の強さで変わります。電力網が半分の強さだと、電流が消えるだけで136マイクロ秒かかる計算になり、100マイクロ秒には収まりません。「100マイクロ秒」が、どの条件で、何から何までの時間なのかは公表されていません。

:::message
**100マイクロ秒でも、間に合わない相手がいる**
SiCの半導体は、自分自身がショートすると、もっと短い時間で壊れます。3.3 kVのSiCモジュールの例では、耐えられるのは**3マイクロ秒**です（[Infineon データシート](https://www.infineon.com/assets/row/public/documents/60/49/infineon-ff2000uxtr33t2m1-datasheet-en.pdf)）。だから、各セルの中には、もっと速い見張り役が別に要ります。100マイクロ秒の遮断器は、セルが壊れたあと、箱ごと電力網から切り離す最後の砦です（筆者の読み）。
:::

### 遮断器は、変換器とは別にいるはず

では、その遮断器はどんな形をしているのか。候補は3つあります。

| 候補 | 良いところ | 引っかかるところ |
|---|---|---|
| A. 変換器の橋を全部止めて、遮断器を兼ねる | 部品も損失も増えない | 変換器の壊れ方によっては、切る人がいなくなる |
| B. ふだんは機械の接点に流し、事故のときだけ半導体に移す | ふだんの損失が小さい | 接点が開くのを待つ。ABBの直流送電用の例では2ミリ秒（[ABB](https://library.e.abb.com/public/3b6db5ddd75590bfc1257ba50027f74d/06-13%202m309_EN_72dpi.pdf)）。電圧が低ければもっと速くできても、金属を動かす以上、100マイクロ秒は厳しい（筆者の読み） |
| C. いつも半導体に流し、半導体だけで切る | 100マイクロ秒に間に合う | 通すだけで損をする |

Aは、原理としてはちゃんと成り立ちます（あとで1968年の特許が出てきます）。しかもテスラの発表には、「変圧器、遮断器、インバータの**働きを**1つの箱にまとめた」という、兼用とも読める一文があります。その一方で、「中電圧の半導体の遮断器を**内蔵**している」とも書いています（[テスラの発表](https://x.com/Tesla_Megapack/status/2122738271256211706)）。わざわざ内蔵と書くなら、専用の部品がいるほうに傾きます（筆者の読み）。それに、遮断器にいちばん働いてほしいのは、変換器が壊れたときです。壊れた本人に、自分を切り離してもらうのは心もとない。

筆者の読みは**C**です。変換器とは別に、半導体だけの遮断器がいる。加えて、点検のときに確実に切り離すための機械式の断路器（目に見えるすき間を空けるスイッチ）が付いているはずです。半導体は、オフにしてもわずかに電気が漏れるので、人が触る前の「絶対に切れている」には使えないからです。

反対の材料もあります。セルが1つ壊れても、残りのセルで電流を止められるなら、Aにヒューズを足した形でも成り立ちます。それなら部品も損失も少なくて済む。だから、この読みの自信は中くらいです。

### 代償は、流すだけで出る熱

Cの弱点を計算します。

避雷器が抑える約48 kVに耐えるには、1個に2 kVまで持たせるとして24個の直列。交流は両方の向きを止めないといけないので、逆向きにもう24個。1相で48個、3相で**144個**です。変換器の電力網側の橋が、さっきの45セルなら180個なので、**遮断器だけで、それに迫る数の半導体が要る**ことになります（筆者の試算）。

しかもこの144個には、事故がなくても、いつも151 Aが流れています。1個の抵抗を10 mΩと仮定すると、発熱は約**33 kW**（筆者の試算。7.4 MWだけを運ぶなら電流は124 Aで、約22 kWに下がります）。10 mΩは仮の値です。大きな部品なら数mΩで済み、小さな部品なら20 mΩを超えます。

![遮断器の損失](/images/tesla-powercore-inside/breaker-loss.png)

98.86%が7.4 MWのときにも出るとすれば、箱全体の損失は約85 kWです。その4割近くを、ただ電気を通すだけの遮断器が使ってしまう。残りの約53 kW、運ぶ電力の0.7%で、変換も変圧器も冷却もまかなうことになり、かなり苦しくなります。

逃げ道は、並列です。4並列なら約8 kW、15並列なら約2 kWに下がります。ただし半導体の数は576個、2,160個と増えていきます。米国のエネルギー省の研究プログラムは、直流用の遮断器の目標を効率99.97%以上に置いていました（[ARPA-E](https://www.energy.gov/sites/default/files/2024-06/ARPA-E%20Past%20Grid%20Hardware%20Projects%20and%20Vision%20for%20the%20Future%20by%20Dr.%20Isik%20Kizilyalli%20and%20Dr.%20Johan%20Enslin_v6.pdf)）。この0.03%という目標は、ちょうど15並列のあたりです（筆者の試算）。

つまり、この遮断器のすごさは「速く切れること」だけではありません。**速く切れるのに、ふだんは邪魔をしない**こと。そして、それだけの数の半導体を、値段の合う形で積めることです。競合のHeronは、高い電圧の側をヒューズと断路器で守り、半導体の遮断器は低い電圧の出口にだけ付けています（[Heron Power 技術資料](https://files.heronpower.com/heron-800vdc-blueprint.pdf)）。どちらが得かは、まだ決着がついていません。

## 推理4：なぜテスラが、なぜ今、自分で作るのか

中身がだいたい見えたところで、もっと手前の疑問です。車と電池の会社が、なぜ変圧器まで自分で作るのでしょう。

### 腑に落ちたのは、納期だった

テスラのエネルギー部門の責任者は、こう説明しています。電力変換器は全部社内で作っているので、その力を使いたかった。業界にとって新しい技術を、お客さんが安心して採用できる道を作りたかった（[ESS News](https://www.ess-news.com/2026/11/19/tesla-unveils-powercore-medium-voltage-power-electronics-platform/)）。

もっともな説明です。でも筆者が腑に落ちたのは、さっきの**納期**の話でした。

テスラの大型蓄電池Megapackは、ふつう、外の変圧器を通して電力網につなぎます。電池をいくら量産しても、変圧器が来なければ動かせない。自分の看板商品の前に、よその会社の行列があるわけです。それなら変圧器ごと自分で作ってしまおう、という発想は自然に見えます。

実際テスラは2025年9月、大型蓄電池の新製品「Megablock」などを発表したときに、変圧器も自分で作ると言っていました（[Electrek](https://electrek.co/2025/09/10/tesla-new-transformer-business-started-wrong-foot-many-top-engineers-leaving/)）。Powercoreは、その次の一手に見えます。

今回の発表にも、Powercoreは「計画をよく足止めする装置」を置き換え、早く動かせる、とあります（[テスラの発表](https://x.com/Tesla_Megapack/status/2122738271256211706)）。ただし、**「納期を縮めるために自分で作る」とはっきり書いた文は、探した範囲では見つかりませんでした**。納期を一番の理由と見るのは、筆者の読みです。

### SiCは、部品を小さくする主役になるか

変圧器を、鉄と油の大きな注文品から、量産できる小さな部品に変える。そのためには周波数を上げます。ここで効いてくるのが半導体です。

スイッチは、切り替えるたびに少し熱を出します。1秒に切り替える回数を増やせば、熱も増える。高い電圧に耐えるシリコンの半導体（IGBT）は、この熱が大きく、速く切り替えるのが苦手です。

3.3 kVの部品どうしで比べると、SiCは切り替えの損失が**80〜90%少ない**と、SiCを売るメーカーと大学の技術者らが2018年に報告しています。電力網につなぐ変換器の例では、**5〜9倍速く**切り替えられるという計算です（[EE Power](https://eepower.com/technical-articles/33kv-full-sic-mosfets-toward-high-performance-traction-inverters/)）。

実際の設計も、同じ向きに動いています。

| | 半導体 | 中の変圧器の周波数 |
|---|---|---|
| ABBの電車用SST（2012年） | シリコンのIGBT | 1.75 kHz |
| TIの設計例 | SiC | 100 kHz |

（[ABB](https://library.e.abb.com/public/fc192d38056fa3b3c12579f20055483b/11-17%201m211_EN_72dpi.pdf)、[TI TIDUFJ2A](https://www.ti.com/lit/ug/tidufj2a/tidufj2a.pdf)。ABBは1セル約150 kW、TIは50 kWで、回路の形も違います。差の全部が半導体のおかげではありません）

だから筆者は、SSTの電力網の側では、**SiCが主流になる**と見ています。ただし、2つ断りが要ります。

1つ目。**周波数を上げても、小さくならない部品があります**。60 Hzの交流を1相だけで見ると、電力は1秒に120回、強くなったり弱くなったりします。セルは1相ぶんずつ受け持つので、この波を、中のコンデンサ（電気を一時的にためる部品）で受け止めます。

その量は、9 MVAをめいっぱい流すとき、1セルで約530 J（ジュール。エネルギーの単位）。中の変圧器が100 kHzの1周期で運ぶのは約1.6 Jなので、300倍以上です（筆者の試算）。この530 Jは、半導体をどれだけ速くしても減りません。電力網の周波数で決まるからです。TIの設計例も、この波を変圧器の側へ流さないために、コンデンサをその大きさにした、と書いています（[TI TIDUFJ2A](https://www.ti.com/lit/ug/tidufj2a/tidufj2a.pdf)）。

2つ目。**全部がSiCになるわけでもありません**。ラックの中で800 Vを数十V以下に下げる所では、もう1つの新しい半導体、GaN（窒化ガリウム）が有力です。電力網の側はSiC、ラックの中はGaN、というすみ分けを予想する記事もあります（[Materials Dispatch](https://www.materialsdispatch.com/en/blog/tech-deep-dive-gallium-nitride-vs-silicon-carbide)）。

### だから、今だった

SSTという考えは、昔からあります。それがなぜ今なのか。筆者には、3つが同時にそろったからに見えます。

- **納期**: 変圧器が足りず、待つこと自体が損になった
- **SiC**: 高い電圧を速く切り替えられる半導体が、買える値段に近づいた
- **行き先**: AIデータセンターが、800 Vの直流を欲しがりはじめた

値段の話には続きがあります。中国の大手TanKeBlueのSiC基板（チップを作る元になる、薄い円盤）は、2023年から2025年で、8インチが79%、6インチが約65%下がりました。作りすぎで、2025年には原価を割っています。

ところが2026年は、部品のほうが値上がりに転じました。高い電圧のモジュール（チップを組み込んだ部品）などで、15%を超える値上げが伝えられています。組み立て工場の取り合いや、AIデータセンターの需要が背景だそうです。基板そのものは、5月末の時点では、まだはっきり上がっていません（[eefocus](https://global.eefocus.com/article/sic-industry-rebounds-price-hikes-chinese-players-breakthroughs-and-ai-data-center-demand.html)）。

変圧器の行列から抜け出しても、今度は**半導体の行列**に並び直すことになるかもしれません（筆者の読み）。

では、その半導体を誰が作るのか。**わかりませんでした**。SSTはふつうSiCを使います（[Electrek](https://electrek.co/2026/11/17/tesla-powercore-solid-state-transformer-heron-link/)）が、Powercoreに何を使い、どこから買うのかは、公表が見つかりません。Heronは、SiCを使うことまではわかっていますが、仕入れ先は明かしていません（[Power Electronics News](https://www.powerelectronicsnews.com/real-world-solid-state-transformers-overcome-barriers-to-meet-adoption-needs-of-ac-and-dc-networks/)）。名前が出ているのは、Infineonと組むSolarEdge（[SolarEdge](https://www.nasdaq.com/press-release/solaredge-and-infineon-collaborate-advance-high-efficiency-power-infrastructure-ai)）やDG Matrix（[DG Matrix](https://finance.yahoo.com/sectors/technology/articles/dg-matrix-selects-infineon-key-110000334.html)）などです。

[テスラを解剖した回](https://zenn.dev/ziyun510/articles/c35fd2121dd738)では、テスラが車のSiCを75%減らすと宣言した話をしました。車で半導体を削る腕を磨いた会社が、今度は半導体を山ほど積む箱を作る。商売の種を探すなら、ここと、絶縁の材料と、避雷器のあたりがおもしろそうです。

## 昔の技術が、形を変えて生きる

ここまで推理してきた仕掛けは、実は1つも新しくありません。

- **1968年**: 米ゼネラル・エレクトリックのマクマレーが、高い周波数を間にはさむ電力変換の特許を出願しました。小さな変圧器で済むこと、スイッチを全部開けば電流を切れて**遮断器としても働く**ことが、もう書いてあります（[US3517300](https://patents.google.com/patent/US3517300)）。変圧、変換、遮断の3役です
- **1994年**: ハモンドが、低い電圧のセルを積んで高い電圧を作るモータ用の駆動装置の特許を出願しました（[US5625545](https://patents.google.com/patent/US5625545)）。壊れたセルを素通りさせて動き続ける工夫も、本人があとで語っています（[Control Design](https://www.controldesign.com/articles/2016/peter-hammond-recalls-the-birth-of-the-medium-voltage-drive)）
- **2012年**: ABBが、15 kVの電車の線から電気を取る半導体の変圧器を機関車に載せて、スイスで走らせました。セルは9段で、うち1段は**予備**でした（[ABB](https://library.e.abb.com/public/fc192d38056fa3b3c12579f20055483b/11-17%201m211_EN_72dpi.pdf)）

いちばんおもしろいのは、さっきの「小さくならないコンデンサ」の逃げ道です。電力網の交流を、いったん直流にためず、そのまま高い周波数に刻む回路があります。**マトリックスコンバータ**と呼ばれ、昔から研究されてきました。1968年の特許の回路も、交流をそのまま刻む、この仲間に見えます（筆者の読み）。

これなら、セルの中に大きなコンデンサが要りません。波は消えるのではなく、変圧器の向こう側へ流れます。そこで3相ぶんを足し合わせると、山と谷が打ち消し合って、ほぼ平らになります。その代わり、両方の向きの電圧を止められるスイッチが要ります。半導体を2個ずつ組にして作るので、手間は増えます。Microchipは、SiCの進歩のおかげで、この方式が大電力のSSTに使えるようになってきたと書いています（[Microchip](https://www.microchip.com/content/dam/mchp/documents/sic/ProductDocuments/SupportingCollateral/How-SSTs-are-Reshaping-Data-Center-Infrastructure.pdf)）。Powercoreがこの方式かどうかは、もちろんわかりません。

60年近く前に、箱の設計図の骨組みはありました。足りなかったのは、高い電圧に耐えて、速く切れて、損の少ない半導体です。新しいアイデアというより、**古いアイデアに、やっと材料が追いついた**のだと思います。

## まとめ：筆者が描いた、箱の中身

:::message
**公表されていないので、これは筆者の推理です**
:::

| 場所 | 筆者の読み | 自信 |
|---|---|---|
| 電力網との境目 | 点検用の機械式の断路器 | 高い |
| その内側 | 変換器とは別の、半導体だけの遮断器。並列をたくさん取る | 中くらい |
| 本体 | 小さな変換器（セル）を積む。3.3 kV品なら1相15段前後、予備つき | 積むことは高い、段数は低い |
| セルの中 | 小さな変圧器をはさんで橋が3本（2段）か、2本（1段） | どちらかは決められない |
| 設備の側 | セルを横に並べて、直流800〜2,000 V | 高い |

最初の問いに戻ります。**変換は、本当に減ったのか。**

- 電池をつなぐなら、減ったのは箱の数。半導体の橋は1本から2〜3本に増えている可能性が高い
- データセンターなら、UPSなどの箱が減る。ただし半導体の橋は約5本から4〜5本で、あまり変わらない（筆者の数え方）
- 「損失は半分」は比べる相手しだいで、筆者の試算では1.1〜2.2倍
- 一番のねらいは、小ささよりも納期らしい。ただし、どの変圧器と比べるかで答えが変わり、変圧器だけならふつうの品のほうが早いという数字もある。銅を減らせるのも利点
- テスラが今、自分で作るのは、変圧器の納期、SiC、800 Vの需要が同時にそろったから（筆者の読み。テスラは「早く動かせる」と言っているが、自分で作る理由が納期だとは書いていない）
- SSTの電力網の側では、SiCが主流になりそう（筆者の読み）。ただし、コンデンサのように、速くしても小さくならない部品は残る
- 何本もの橋を合計98.86%でこなし、0.0001秒で切る遮断器まで同じ箱に入れたのなら、すごいのはそちら
- ただし、性能の数字はどれもメーカーの発表値。答え合わせは、2027年に初号機が動いてから

:::message
**SST（半導体の変圧器）のニュースを読むときの確認リスト**
- 「1段」は、箱の数か、半導体の変換の数か
- 効率はピークか、平均か。遮断器や冷却の電気は入っているか
- 「損失が半分」の比較相手は、どの世代のインバータか
- 出力は、何kVにつないだときの値か
- 遮断の時間は、どの強さの電力網で、何から何までか
- セルがいくつ壊れても動くのか
- 半導体の仕入れ先は決まっているのか
- 「小さい」は、変圧器だけの話か、装置全体の話か
- 「納期が短い」は、どの大きさの変圧器と比べているか
:::

答えの一部でも公表されたら、この推理のどこが外れたかを書き足します。

## 計算コード

標準ライブラリだけで動きます。matplotlibが入っていれば、記事のグラフ2枚も描きます（`python3 powercore.py 出力先のフォルダ`）。「仮定」と書いた値を変えると、段数も損失もすぐ変わります。自分の推理で試してみてください。

```python
# powercore.py
# 「テスラの新しい変圧器の中身を推理する」の計算コード。
# 標準ライブラリだけで計算し、matplotlib があればグラフも描きます（無ければ飛ばします）。
# 「公表値」はテスラの発表として報じられた値、「仮定」は筆者が置いた値です。
# 回路は公表されていません。仮定を変えると答えも変わります。
import math

# ---------------------------------------------------------------
# 0. 公表値
# ---------------------------------------------------------------
V_LL = 34.5e3      # 系統の電圧（線と線の間、実効値）[V]
S_MAX = 9.0e6      # 連続の皮相電力 [VA]
P_MAX = 7.4e6      # 連続の有効電力 [W]
EFF = 0.9886       # ピーク効率
T_CLEAR = 100e-6   # 故障を切るまでの時間 [s]
F = 60.0           # 米国の系統の周波数 [Hz]

V_PH = V_LL / math.sqrt(3)       # 1相の電圧（実効値）
V_PK = V_PH * math.sqrt(2)       # その山の高さ
I_RMS = S_MAX / (math.sqrt(3) * V_LL)
I_PK = I_RMS * math.sqrt(2)
LOSS = P_MAX * (1 / EFF - 1)     # ピーク効率が 7.4 MW でも出るとしたときの損失

print("== 0. 公表値から決まる数字 ==")
print(f"1相の電圧 {V_PH/1e3:.1f} kV（実効値）、山の高さ {V_PK/1e3:.1f} kV")
print(f"電流 {I_RMS:.0f} A（実効値）、山の高さ {I_PK:.0f} A")
print(f"損失 {LOSS/1e3:.0f} kW")
for vdc in (800, 1500, 2000):
    print(f"直流 {vdc} V で {P_MAX/1e6:.1f} MW を流すと {P_MAX/vdc:.0f} A")

# ---------------------------------------------------------------
# 1. 「損失が半分」は、何と比べるかで変わる
#    インバータの効率 × 変圧器の効率
# ---------------------------------------------------------------
CHAINS = [
    ("ふつうのインバータ × 全負荷の変圧器", 0.985, 0.990),
    ("ふつうのインバータ × 効率のよい所の変圧器", 0.985, 0.9953),
    ("最新のSiCインバータ × 全負荷の変圧器", 0.992, 0.990),
    ("最新のSiCインバータ × 効率のよい所の変圧器", 0.992, 0.9953),
]
print("\n== 1. 今までの2台の損失は、Powercoreの何倍か ==")
for name, a, b in CHAINS:
    loss = 1 - a * b
    print(f"{name}: 効率 {a*b*100:.2f} %、損失 {loss*100:.2f} %、{loss/(1-EFF):.1f} 倍")

# ---------------------------------------------------------------
# 2. 2段だとしたら、1段あたりの効率はいくつ要るか
# ---------------------------------------------------------------
print("\n== 2. 2段で 98.86 % を出すには ==")
print(f"1段あたり {math.sqrt(EFF)*100:.2f} %（損失 {(1-math.sqrt(EFF))*100:.2f} %）")

# ---------------------------------------------------------------
# 3. 積み重ねるセルの数
#    系統が1割高くなっても、1つのセルの電圧の合計で届くこと。
#    素子は定格の 65 % までで使う（仮定）
# ---------------------------------------------------------------
MARGIN = 1.10
DERATE = 0.65


def cells(v_device, v_ll=V_LL):
    need = v_ll * math.sqrt(2 / 3) * MARGIN
    return math.ceil(need / (v_device * DERATE))


print("\n== 3. 1相に積むセルの数 ==")
print(f"届かせたい高さ {V_PK*MARGIN/1e3:.1f} kV")
for vd in (1200, 1700, 3300, 10000):
    n = cells(vd)
    print(f"{vd/1000:.1f} kV の素子: 1セル {vd*DERATE/1e3:.2f} kV → 1相 {n} 段、"
          f"3相 {3*n} 個、1個 {P_MAX/(3*n)/1e3:.0f} kW")
N_CELL = cells(3300)
print(f"（参考）1セルで交流 1,000 V（実効値）を作るなら 1相 {math.ceil(V_PH/1000)} 段")

# ---------------------------------------------------------------
# 4. 予備のセル
#    1個のセルが1年に故障する確率を 1 %、互いに無関係、直さない（すべて仮定）
# ---------------------------------------------------------------
P_FAIL = 0.01


def stop_prob(spare):
    n = N_CELL + spare
    ok = sum(math.comb(n, k) * P_FAIL**k * (1 - P_FAIL)**(n - k) for k in range(spare + 1))
    return 1 - ok**3


print("\n== 4. 1年のうちに止まる確率（1セルの故障 年1 %） ==")
for s in (0, 1, 2):
    print(f"1相に予備 {s} 個: {stop_prob(s)*100:.2f} %")

# ---------------------------------------------------------------
# 5. 系統の電圧が低い場所では、出力も下がる（電流の上限が同じなら）
# ---------------------------------------------------------------
print("\n== 5. 同じ電流のまま、電圧だけ下がると ==")
for v in (34.5e3, 13.8e3, 10e3):
    print(f"{v/1e3:.1f} kV: {math.sqrt(3)*v*I_RMS/1e6:.1f} MVA")

# ---------------------------------------------------------------
# 6. 故障したときの電流
#    遮断器のすぐ内側で短絡。系統を「電圧源＋コイル」とみなす。
#    系統の強さ（短絡容量）は 500 MVA と仮定。電圧の山で短絡し、
#    そのとき電流も山だったとする（いちばん速く増える場合）。
# ---------------------------------------------------------------
W = 2 * math.pi * F
CLAMP = 1.7        # 切るときの電圧を、山の高さの 1.7 倍で抑える（仮定）


def grid_L(s_sc):
    return V_LL**2 / s_sc / W


def fault_current(t, s_sc=500e6):
    """切らなかったときの電流 [A]"""
    return I_PK + V_PK / (W * grid_L(s_sc)) * math.sin(W * t)


def clearing(s_sc, t_all=T_CLEAR):
    """全部で t_all で切り終えるには、短絡から何秒でスイッチを開ければよいか。
    開けるまでは a の速さで増え、開けたあとは b の速さで減る。"""
    a = V_PK / grid_L(s_sc)
    b = (CLAMP - 1) * a
    t1 = (t_all - I_PK / b) / (1 + a / b)
    return a, b, t1, I_PK + a * t1


print("\n== 6. 故障の電流 ==")
S_SC = 500e6
a, b, t1, i_top = clearing(S_SC)
L = grid_L(S_SC)
peak = fault_current(0.25 / F)
T_MECH = 75e-3
i2t_mech = sum(fault_current((k + .5) * 1e-5) ** 2 * 1e-5 for k in range(int(T_MECH / 1e-5)))
t2 = i_top / b
i2t_semi = ((I_PK**2 + I_PK * i_top + i_top**2) / 3) * t1 + i_top**2 / 3 * t2
print(f"系統のコイル {L*1e3:.1f} mH、電流の増え方 1 µs に {a/1e6:.1f} A")
print(f"短絡したときに流れる電流（実効値） {S_SC/math.sqrt(3)/V_LL/1e3:.1f} kA")
print(f"切らないときの山 {peak/1e3:.1f} kA（ふだんの山の {peak/I_PK:.0f} 倍）")
print(f"抑える電圧 {CLAMP*V_PK/1e3:.0f} kV、減り方 1 µs に {b/1e6:.1f} A")
print(f"100 µs で終えるには {t1*1e6:.0f} µs でスイッチを開ける。電流の山 {i_top:.0f} A、減るのに {t2*1e6:.0f} µs")
print(f"電流の2乗×時間: 機械式 75 ms で {i2t_mech:.1e} A²s、半導体式で {i2t_semi:.1f} A²s、"
      f"比は約 {i2t_mech/i2t_semi/1e4:.0f} 万倍")
for s in (250e6, 1000e6):
    _, _, tt, ii = clearing(s)
    print(f"短絡容量 {s/1e6:.0f} MVA のとき: スイッチを開けるまで {tt*1e6:.0f} µs、電流の山 {ii:.0f} A"
          if tt > 0 else f"短絡容量 {s/1e6:.0f} MVA のとき: すぐ開けても減るだけで {I_PK/((CLAMP-1)*V_PK/grid_L(s))*1e6:.0f} µs かかる")

# ---------------------------------------------------------------
# 7. 半導体の遮断器の、ふだんの損失
#    1個に 2 kV まで持たせる。交流なので両向きに置く。1個 10 mΩ（仮定）
# ---------------------------------------------------------------
V_USE = 2000
R_ON = 10e-3
SERIES = math.ceil(CLAMP * V_PK / V_USE)
PER_PHASE = SERIES * 2


def breaker_loss(parallel, r=R_ON, i=I_RMS):
    return 3 * i**2 * PER_PHASE * r / parallel


print("\n== 7. 遮断器の損失 ==")
print(f"1相 {SERIES} 直列 × 両向き = {PER_PHASE} 個、3相で {3*PER_PHASE} 個")
print(f"変換器の系統側のブリッジ: 3相 {3*N_CELL} セル × 4 個 = {3*N_CELL*4} 個")
for n in (1, 4, 15):
    p = breaker_loss(n)
    print(f"{n:2d} 並列: {3*PER_PHASE*n} 個、{p/1e3:.1f} kW、全体の損失の {p/LOSS*100:.0f} %、"
          f"運ぶ電力の {p/P_MAX*100:.2f} %")
rest = LOSS - breaker_loss(1)
print(f"並列なしの残り {rest/1e3:.0f} kW（運ぶ電力の {rest/P_MAX*100:.1f} %）")
i_p = P_MAX / (math.sqrt(3) * V_LL)
print(f"7.4 MW だけを運ぶとき: {i_p:.0f} A、並列なしで {breaker_loss(1, i=i_p)/1e3:.0f} kW")

# ---------------------------------------------------------------
# 8. 装置全体の重さ（ABBの電車用SST。1.2 MW、冷却込み 4,500 kg）と、納期の換算
# ---------------------------------------------------------------
print("\n== 8. 全体の重さと納期 ==")
print(f"ABBの電車用SST: 1 kg あたり {1.2e6/4500/1e3:.2f} kW")
for w in (46, 24):
    print(f"{w} 週 = {w*7/(365.25/12):.1f} か月")

# ---------------------------------------------------------------
# 9. SiC で小さくなる部品と、ならない部品
#    切り替えの損失が 80〜90 % 減ると、同じ熱のまま何倍速く切り替えられるか。
#    1セルは1相ぶんを受け持つので、電力は系統の2倍の周波数で波打つ。
#    その波の山と谷の差（エネルギー）= 1セルの皮相電力 ÷ 系統の角周波数
# ---------------------------------------------------------------
print("\n== 9. 速くすると小さくなる部品、ならない部品 ==")
for cut in (0.80, 0.90):
    print(f"切り替えの損失が {cut*100:.0f} % 減る → 同じ熱なら {1/(1-cut):.0f} 倍の速さ")
F_HF = 100e3       # 中の変圧器の周波数（TIの設計例と同じと仮定）[Hz]
e_line = S_MAX / (3 * N_CELL) / W
e_hf = P_MAX / (3 * N_CELL) / F_HF
print(f"コンデンサが受け止める波 1セル {e_line:.0f} J（半導体の速さに関係なし）")
print(f"変圧器が {F_HF/1e3:.0f} kHz の1周期で運ぶ量 1セル {e_hf:.1f} J、比は約 {e_line/e_hf:.0f} 倍")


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
    paper, ink, orange, blue, red = "#FBF6EA", "#2E2A26", "#E07A1F", "#2F6DB5", "#C0392B"
    plt.rcParams.update({
        "font.family": jp + ["sans-serif"], "font.size": 22, "axes.unicode_minus": False,
        "figure.facecolor": paper, "axes.facecolor": paper, "savefig.facecolor": paper,
        "text.color": ink, "axes.labelcolor": ink, "axes.edgecolor": ink,
        "xtick.color": ink, "ytick.color": ink, "path.sketch": (0.9, 90, 2)})

    # 図: 故障の電流
    fig, ax = plt.subplots(figsize=(12.8, 7.2))
    fig.patch.set_sketch_params(None)
    ts = [T_MECH * k / 900 for k in range(901)]
    ax.axhline(0, color=ink, lw=1.5, sketch_params=None)
    ax.fill_between([t * 1e3 for t in ts], [fault_current(t) / 1e3 for t in ts], color=blue, alpha=.18, lw=0)
    ax.plot([t * 1e3 for t in ts], [fault_current(t) / 1e3 for t in ts], color=blue, lw=4, sketch_params=None)
    ax.plot([T_MECH * 1e3] * 2, [-13, 13], color=blue, lw=3, ls="--", sketch_params=None)
    ax.text(41, 15.6, "機械式の遮断器：0.075秒のあいだ、約12 kAが行ったり来たり", fontsize=24, color=blue, ha="center")
    ax.plot([0.1], [i_top / 1e3], "o", ms=17, color=red, mec=ink, mew=2, zorder=9, clip_on=False)
    ax.annotate("半導体の遮断器：0.0001秒で終わり\n（電流は約0.27 kAまで）", (0.3, 0.1), (5, -17.2), fontsize=26, color=red,
                va="center", arrowprops=dict(arrowstyle="->", color=red, lw=3, sketch_params=None), zorder=10)
    ax.set_xlim(0, 80)
    ax.set_ylim(-20.5, 18)
    ax.set_yticks([-10, 0, 10])
    ax.set_xticks([0, 25, 50, 75])
    ax.set_xticklabels(["0", "0.025", "0.05", "0.075"])
    ax.set_xlabel("短絡してからの時間 [秒]", fontsize=22)
    ax.set_ylabel("電流 [kA]", fontsize=22)
    ax.set_title("電流が育つ前に切る（筆者の試算）", fontsize=32, pad=16)
    for s in ("top", "right"):
        ax.spines[s].set_visible(False)
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "fault-current.png"), dpi=100)
    plt.close(fig)

    # 図: 遮断器の損失
    fig, ax = plt.subplots(figsize=(12.8, 7.2))
    fig.patch.set_sketch_params(None)
    rows = [(1, "並列なし\n144個"), (4, "4並列\n576個"), (15, "15並列\n2,160個")]
    for y, (n, _) in zip((2, 1, 0), rows):
        p = breaker_loss(n) / 1e3
        ax.barh(y, p, color=orange, ec=ink, lw=2.5, height=.55)
        ax.barh(y, LOSS / 1e3 - p, left=p, color="#CFE0F3", ec=ink, lw=2.5, height=.55)
        if n == 1:
            ax.text(p / 2, y, f"遮断器 {p:.0f} kW", ha="center", va="center", fontsize=25, color="white")
        else:
            ax.text(p + 1.5, y, f"← 遮断器 {p:.0f} kW", ha="left", va="center", fontsize=25, color="#A8500A")
        ax.text(LOSS / 1e3 - 2, y, "変換ほか", ha="right", va="center", fontsize=25, color=blue)
    ax.set_yticks([2, 1, 0])
    ax.set_yticklabels([r[1] for r in rows], fontsize=24)
    ax.set_xlim(0, 92)
    ax.set_xticks([0, 20, 40, 60, 80])
    ax.set_xlabel("9 MVA・7.4 MWのときの損失 [kW]", fontsize=22)
    ax.set_title("遮断器は、電気を通すだけで損をする（筆者の試算）", fontsize=31, pad=16)
    for s in ("top", "right"):
        ax.spines[s].set_visible(False)
    fig.tight_layout()
    fig.savefig(os.path.join(outdir, "breaker-loss.png"), dpi=100)
    plt.close(fig)
    print(f"\nグラフを {outdir} に保存しました")


if __name__ == "__main__":
    import sys
    plots(sys.argv[1] if len(sys.argv) > 1 else ".")
```

:::details 実行結果
```
== 0. 公表値から決まる数字 ==
1相の電圧 19.9 kV（実効値）、山の高さ 28.2 kV
電流 151 A（実効値）、山の高さ 213 A
損失 85 kW
直流 800 V で 7.4 MW を流すと 9250 A
直流 1500 V で 7.4 MW を流すと 4933 A
直流 2000 V で 7.4 MW を流すと 3700 A

== 1. 今までの2台の損失は、Powercoreの何倍か ==
ふつうのインバータ × 全負荷の変圧器: 効率 97.52 %、損失 2.49 %、2.2 倍
ふつうのインバータ × 効率のよい所の変圧器: 効率 98.04 %、損失 1.96 %、1.7 倍
最新のSiCインバータ × 全負荷の変圧器: 効率 98.21 %、損失 1.79 %、1.6 倍
最新のSiCインバータ × 効率のよい所の変圧器: 効率 98.73 %、損失 1.27 %、1.1 倍

== 2. 2段で 98.86 % を出すには ==
1段あたり 99.43 %（損失 0.57 %）

== 3. 1相に積むセルの数 ==
届かせたい高さ 31.0 kV
1.2 kV の素子: 1セル 0.78 kV → 1相 40 段、3相 120 個、1個 62 kW
1.7 kV の素子: 1セル 1.10 kV → 1相 29 段、3相 87 個、1個 85 kW
3.3 kV の素子: 1セル 2.15 kV → 1相 15 段、3相 45 個、1個 164 kW
10.0 kV の素子: 1セル 6.50 kV → 1相 5 段、3相 15 個、1個 493 kW
（参考）1セルで交流 1,000 V（実効値）を作るなら 1相 20 段

== 4. 1年のうちに止まる確率（1セルの故障 年1 %） ==
1相に予備 0 個: 36.38 %
1相に予備 1 個: 3.24 %
1相に予備 2 個: 0.18 %

== 5. 同じ電流のまま、電圧だけ下がると ==
34.5 kV: 9.0 MVA
13.8 kV: 3.6 MVA
10.0 kV: 2.6 MVA

== 6. 故障の電流 ==
系統のコイル 6.3 mH、電流の増え方 1 µs に 4.5 A
短絡したときに流れる電流（実効値） 8.4 kA
切らないときの山 12.0 kA（ふだんの山の 57 倍）
抑える電圧 48 kV、減り方 1 µs に 3.1 A
100 µs で終えるには 13 µs でスイッチを開ける。電流の山 271 A、減るのに 87 µs
電流の2乗×時間: 機械式 75 ms で 5.3e+06 A²s、半導体式で 2.9 A²s、比は約 182 万倍
短絡容量 250 MVA のとき: すぐ開けても減るだけで 136 µs かかる
短絡容量 1000 MVA のとき: スイッチを開けるまで 27 µs、電流の山 455 A

== 7. 遮断器の損失 ==
1相 24 直列 × 両向き = 48 個、3相で 144 個
変換器の系統側のブリッジ: 3相 45 セル × 4 個 = 180 個
 1 並列: 144 個、32.7 kW、全体の損失の 38 %、運ぶ電力の 0.44 %
 4 並列: 576 個、8.2 kW、全体の損失の 10 %、運ぶ電力の 0.11 %
15 並列: 2160 個、2.2 kW、全体の損失の 3 %、運ぶ電力の 0.03 %
並列なしの残り 53 kW（運ぶ電力の 0.7 %）
7.4 MW だけを運ぶとき: 124 A、並列なしで 22 kW

== 8. 全体の重さと納期 ==
ABBの電車用SST: 1 kg あたり 0.27 kW
46 週 = 10.6 か月
24 週 = 5.5 か月

== 9. 速くすると小さくなる部品、ならない部品 ==
切り替えの損失が 80 % 減る → 同じ熱なら 5 倍の速さ
切り替えの損失が 90 % 減る → 同じ熱なら 10 倍の速さ
コンデンサが受け止める波 1セル 531 J（半導体の速さに関係なし）
変圧器が 100 kHz の1周期で運ぶ量 1セル 1.6 J、比は約 323 倍
```
:::

## 参考

- [Tesla Megapack, "The Future Runs on Powercore"（X、2026年11月17日）](https://x.com/Tesla_Megapack/status/2122738271256211706)
- [Electrek, "Tesla unveils 7.4 MW Powercore to take on ex-exec Baglino's Heron Link"（2026年11月17日）](https://electrek.co/2026/11/17/tesla-powercore-solid-state-transformer-heron-link/)
- [Data Center Dynamics, "Tesla unveils Powercore solid-state transformer platform aimed at data centers"](https://www.datacenterdynamics.com/en/news/tesla-unveils-powercore-solid-state-transformer-platform-aimed-at-data-centers/)
- [ESS News, "Tesla unveils Powercore medium-voltage power electronics platform"（2026年11月19日）](https://www.ess-news.com/2026/11/19/tesla-unveils-powercore-medium-voltage-power-electronics-platform/)
- [Energy-Storage.news, "Tesla's solid-state transformer got everybody's attention; how does it compare to other SSTs?"](https://www.energy-storage.news/teslas-solid-state-transformer-got-everybodys-attention-how-does-it-compare-to-other-ssts/)（各社のSSTの比較）
- [Texas Instruments, 設計例 TIDUFJ2A](https://www.ti.com/lit/ug/tidufj2a/tidufj2a.pdf)
- [Heron Power, 800 VDC の技術資料](https://files.heronpower.com/heron-800vdc-blueprint.pdf)
- [Microchip, "How SSTs are Reshaping Data Center Infrastructure"（Bodo's Power Systems 2026年6月号）](https://www.microchip.com/content/dam/mchp/documents/sic/ProductDocuments/SupportingCollateral/How-SSTs-are-Reshaping-Data-Center-Infrastructure.pdf)
- [山本真義先生のXの投稿（2027年1月2日、体積と納期と銅）](https://x.com/YamamotoPENU/status/2139275467723247753)、[同（ABBの電車用SSTの回路）](https://x.com/YamamotoPENU/status/2139258369840140712)
- [米国エネルギー省, Distribution Transformer Convening Webinar の書き起こし（2026年3月）](https://www.energy.gov/sites/default/files/2026-03/Distribution-Transformer-Convening-Webinar-Transcript.pdf)
- [ABB, 電車用の半導体変圧器（PETT）の解説](https://library.e.abb.com/public/fc192d38056fa3b3c12579f20055483b/11-17%201m211_EN_72dpi.pdf)
- [Electrek, "Tesla's new transformer business started on wrong foot with many top engineers leaving"（2025年9月10日。テスラの変圧器の自社生産）](https://electrek.co/2025/09/10/tesla-new-transformer-business-started-wrong-foot-many-top-engineers-leaving/)
- [Power Electronics News, "Real-World Solid-State Transformers"（各社のSSTとSiC）](https://www.powerelectronicsnews.com/real-world-solid-state-transformers-overcome-barriers-to-meet-adoption-needs-of-ac-and-dc-networks/)
- [Materials Dispatch, "GaN vs SiC: Which Wins for AI Servers, EVs and Chargers?"](https://www.materialsdispatch.com/en/blog/tech-deep-dive-gallium-nitride-vs-silicon-carbide)
- [EE Power, "3.3kV Full SiC MOSFETs"（SiCとシリコンの損失の比較）](https://eepower.com/technical-articles/33kv-full-sic-mosfets-toward-high-performance-traction-inverters/)
- [eefocus, "SiC Industry Rebounds"（2026年7月22日。SiC基板の値下がりと、部品の値上げ）](https://global.eefocus.com/article/sic-industry-rebounds-price-hikes-chinese-players-breakthroughs-and-ai-data-center-demand.html)
- [W. McMurray, US3517300 "Power converter circuits having a high frequency link"（1970年成立）](https://patents.google.com/patent/US3517300)
- [P. W. Hammond, US5625545 "Medium voltage PWM drive and method"（1997年成立）](https://patents.google.com/patent/US5625545)
- 本連載: [AIデータセンターは発電所を何基食べるのか](https://zenn.dev/ziyun510/articles/ai-datacenter-power-countries)、[テスラを解剖したら、ロボットの電源の教科書だった](https://zenn.dev/ziyun510/articles/c35fd2121dd738)、[ロボットはなぜ48Vなのか](https://zenn.dev/ziyun510/articles/humanoid-48v)、[止めたら電源が落ちた](https://zenn.dev/ziyun510/articles/bf90cc9bef8b3e)
