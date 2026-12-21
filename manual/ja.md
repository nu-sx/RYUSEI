# RYUSEI 使用マニュアル

**R**eduction **Y**ielding **U**nified **S**olutions for the **E**ntry and **I**mpact of meteors

METEOR J2000（関東流星写真網・東京流星ネットワーク）＋Alpha-Beta（Gritsevich 2009）を組み合わせた Python 版

[English version](en.md) ・ [PDF](RYUSEI_Manual_ja.pdf) ・ [Word](RYUSEI_Manual_ja.docx)

## 目次

- [1. このソフトでできること](#1-このソフトでできること)
- [2. 準備と起動](#2-準備と起動)
  - [2.1 必要なもの](#21-必要なもの)
  - [2.2 起動](#22-起動)
- [3. 画面の見方](#3-画面の見方)
- [4. 基本の使い方（練習データで）](#4-基本の使い方（練習データで）)
- [5. 結果の見方](#5-結果の見方)
  - [5.1 Report タブ](#51-report-タブ)
  - [5.2 図のタブ](#52-図のタブ)
- [6. データファイル（.bas）の書き方](#6-データファイル（bas）の書き方)
- [7. SonotaCo（UFOAnalyzer）の CSV を読む](#7-sonotaco（ufoanalyzer）の-csv-を読む)
- [8. ダークフライト（隕石の落下予想）](#8-ダークフライト（隕石の落下予想）)
  - [8.1 入力](#81-入力)
  - [8.2 風を取ってくる](#82-風を取ってくる)
  - [8.3 計算と結果](#83-計算と結果)
- [9. 減速と質量（Alpha-Beta タブ）](#9-減速と質量（alpha-beta-タブ）)
  - [9.1 入力](#91-入力)
  - [9.2 計算のしかた](#92-計算のしかた)
  - [9.3 結果](#93-結果)
  - [9.4 V0 に α–β の v∞ を使う](#94-v0-に-αβ-の-v-を使う)
- [10. 動画から測る（Video Analysis）](#10-動画から測る（video-analysis）)
- [11. WMPL と比べる](#11-wmpl-と比べる)
  - [11.1 最初に一度だけ準備する](#111-最初に一度だけ準備する)
  - [11.2 使い方](#112-使い方)
- [12. その他の機能](#12-その他の機能)
  - [12.1 太陽黄経（Solar Longitude…）](#121-太陽黄経（solar-longitude）)
  - [12.2 地図](#122-地図)
- [13. 困ったとき](#13-困ったとき)
- [付録　ファイルの一覧](#付録　ファイルの一覧)

## 1. このソフトでできること

RYUSEI は、2
か所以上で撮った同じ流星の観測から、次のものを求めるソフトです。

- **放射点**（流星がどの方向から来たか）と、地球の引力を補正した放射点

- **大気中の経路**（光り始めと発光の終わりの位置・高さ）

- **速度**（大気に入る前の速度 V0、地心速度 VG）

- **減速と質量**（単一体のモデル Gritsevich 2009 の
  α・β、突入時と終わりの質量）

- **太陽をまわる軌道**（軌道要素 q, e, i, ω, Ω, a, P）

- **隕石の落下予想域**（ダークフライト。発光が終わった後に落ちていく破片の着地点）

元は 1996 年の N88-BASIC のプログラム metj2.bas（METEOR J2000
v2.11）で、計算の手順はそのままに、画面で操作できるようにしました。読み込めるデータは次の
3 種類です。

| **データ** | **内容** |
|----|----|
| METEOR J2000 データファイル（.bas） | 元のプログラムの DATA 形式。写真の基準星と経路の点の座標（乾板定数法）か、点の赤経・赤緯（D 法） |
| SonotaCo（UFOAnalyzer）CSV | R90 または R80 の行。観測ごとに始点と終点の赤経・赤緯 |
| 動画 | 動画解析ウィンドウで星を使って較正し、流星を測って .bas を書き出す |

このほか、太陽黄経の計算（元の sollong.bas）と、別の軌道計算ソフト
WesternMeteorPyLib（WMPL）との比較ができます。

## 2. 準備と起動

### 2.1 必要なもの

Python 3 と、次のパッケージが必要です。

> pip install numpy matplotlib astropy \# astropy は「Auto
> constants」に使う（入れておくのがおすすめ）
>
> pip install scipy opencv-python yt-dlp \# scipy は Alpha-Beta
> タブ、ほかは動画解析ウィンドウを使うときだけ

WMPL との比較を使うときは、別に WMPL 用の環境を作ります（11 章）。

### 2.2 起動

ソフトのフォルダ（RYUSEI）で次のように打ちます。データファイルを付けると、起動と同時に読み込みます。

> cd RYUSEI
>
> python3 meteor_gui.py
>
> python3 meteor_gui.py ../samples/gem251214_practice.bas \#
> 読み込んで起動

画面を使わずに計算だけするときは、次のようにします。

> python3 meteor_core.py ../samples/gem251214_practice.bas \[--auto\]
> \[--wgs84\] \[--v0 35.5\]
>
> python3 alpha_beta.py ../met/911204.bas \[--auto\] \[--wgs84\]
> \[--rho-m 3500\] \[--v0-ab\] \# 減速と質量（9 章）。--v0-ab で V0 =
> α–β v∞ の計算も出す

## 3. 画面の見方

<img
src="images/layout.png"
title="layout.png" style="width:6.25in;height:3.78125in"
alt="layout.png" />

図 1　メイン画面の構成（模式図）

| **番号** | **場所** | **はたらき** |
|----|----|----|
| 1 | ボタンの列 | データを開く、計算する、結果を保存する、別のウィンドウを開く（下の表） |
| 2 | オプションの列 | 計算の条件（4 章） |
| 3 | 左の欄 | Event：現象の名前・日時・定数。Observations：観測の一覧。Key results：おもな結果 |
| 4 | 右のタブ | 結果の表示。Report（文字の記録）、Radiant、Trajectory、Velocity、Orbit（図）、Dark Flight（落下予想）、Alpha-Beta（減速と質量） |
| 5 | 下の行 | 状態の表示（読み込み・計算が終わったか、エラーなど） |

| **ボタン**         | **はたらき**                               |
|--------------------|--------------------------------------------|
| Open Data File…    | METEOR J2000 データファイル（.bas）を開く  |
| Open UFO CSV…      | SonotaCo の CSV（R90 / R80）を開く（7 章） |
| Run Reduction      | 計算する                                   |
| Export Report…     | Report タブの文字をファイルに保存する      |
| Solar Longitude…   | 太陽黄経を計算する小さな窓を開く（12 章）  |
| Video Analysis…    | 動画解析ウィンドウを開く（10 章）          |
| Compare with WMPL… | WMPL で解き直して比べる窓を開く（11 章）   |

## 4. 基本の使い方（練習データで）

付属の練習データ samples/gem251214_practice.bas
は、答えが分かっている作り物のふたご群流星（2
か所で観測）です。これで一通り操作してみます。

1.  「**Open Data File…**」を押して gem251214_practice.bas を選ぶ。左の
    Event 欄に名前（GEM2512-PR）と日時、Observations 欄に 2
    つの観測（MITAKA、NOBEYAMA）が出ます。

2.  オプションを決める（下の表）。この練習データでは、すべて最初のままで構いません。

3.  「**Run Reduction**」を押す。下の行に「Reduction
    finished.」と出て、左下の Key results に結果が出ます。

4.  右のタブで結果を見る（5 章）。

5.  「**Export Report…**」で文字の記録を保存する。

**オプション**

| **項目** | **最初の値** | **説明** |
|----|----|----|
| Auto constants (astropy) | オフ | オンにすると、恒星時（GST）、ΔT、太陽黄経、太陽の位置の表を astropy で計算し、データファイルに書いた値を使いません。新しくデータファイルを作るときは、これらの欄を仮の値にしておいてオンにすると楽です |
| Ellipsoid | bessel | 観測地の緯度・経度を扱う地球楕円体。元のプログラムは Bessel。GPS や地図の座標は WGS-84（wgs84）を選ぶ |
| UTC offset | 9.0 | データファイルの時刻と UTC の差（日本時なら +9） |
| V0 override \[km/s\] | 空欄 | 大気に入る前の速度を数値で与える。シャッターの切れ目の時間間隔（SBT）がない観測や、速度を別に決めたときに使う。空欄なら点の間隔から求める |
| V0 = α–β v∞ | オフ | オンにすると、V0 に、コマごとの速度の平均ではなく、α–β の当てはめ（9 章）の突入速度 v∞ を使う。すべての点と時刻をまとめて当てはめるので、V0・VG・軌道の誤差が小さくなる（9.4）。V0 override に数値があるときはそちらが優先 |

**練習データの答えと計算結果**

| **項目** | **正解（作ったときの値）** | **このソフトの結果** |
|----|----|----|
| 見かけの放射点（J2000） | 赤経 113.200°、赤緯 +32.400° | 赤経 113.191°、赤緯 +32.401° |
| V0 | 35.80 km/s | 35.87 km/s |
| 光り始めの高さ | 98.0 km | 98.07 km |
| 軌道 | — | q 0.1512 AU、e 0.8888、i 22.57° |

雑音のないデータでも 0.01° と 0.1 km/s
ほどずれます。元のプログラムが年周光行差を観測ごとの大円の極にまとめてかけている近似のためで、Python
版もそのまま再現しています。

## 5. 結果の見方

### 5.1 Report タブ

計算の全記録です。元のプログラムの印刷と同じ順に、時刻の定数、観測ごとの点（赤経・赤緯）と大円の極、基準星の残差（乾板定数法のとき）、見かけの放射点、経路の点の位置と高さ、点ごとの速度、補正した放射点、地心と日心の位置・速度、軌道要素が並びます。

### 5.2 図のタブ

図のタブでは、マウスのホイールで拡大・縮小（カーソルの位置が中心）、左ボタンで引っぱって移動できます。図の下の道具（拡大、移動、保存）も使えます。

<img
src="images/Radiant.png"
title="Radiant.png" style="width:4.89583in;height:3.48958in"
alt="Radiant.png" />

図 2　Radiant
タブ：各観測の流星の経路（空の上）と、見かけの放射点（黒い星）・補正した放射点（赤い星）

<img
src="images/Trajectory.png"
title="Trajectory.png" style="width:4.89583in;height:3.47917in"
alt="Trajectory.png" />

図 3　Trajectory
タブ：地上での経路と観測地（左）、経路に沿った高さ（右）。地図は付属の海岸線データで描く

<img
src="images/Velocity.png"
title="Velocity.png" style="width:4.89583in;height:3.47917in"
alt="Velocity.png" />

図 4　Velocity タブ：シャッターの切れ目ごとの速度と経路の長さ。V0
override を使うと、その値の線だけになる

<img
src="images/Orbit.png"
title="Orbit.png" style="width:3.95833in;height:3.75in"
alt="Orbit.png" />

図 5　Orbit タブ：黄道面に描いた軌道と、水星〜火星の軌道

## 6. データファイル（.bas）の書き方

元の METEOR J2000 の DATA 文の形式をそのまま読みます（行番号と DATA
の後に、カンマで区切った値）。「'」で始まる行はコメントです。ファイルの文字コードは
Shift_JIS でも構いません。次は練習データの最初の部分です。

> 60040 DATA GEM2512-PR,2025Y12M14/15D 23h46m30s
>
> 60050 DATA 5 31 40.952,69.2,262.4942
>
> 60060 DATA -0.156489784,-0.139200310,-0.121866201,-0.104492959
>
> 60070 DATA -0.891830655,-0.894147354,-0.896186376,-0.897946758
>
> 60080 DATA -0.386592870,-0.387597813,-0.388482309,-0.389245918
>
> 60090 DATA 2
>
> 60110 DATA K.SEIUN,KS
>
> 60120 DATA MITAKA,139 32 27.96,35 40 31.08,60
>
> 60140 DATA D,,28,,2,50
>
> 60150 DATA 2 50 59.048,45 04 19.63
>
> …（経路の点が 28 行）
>
> 60430 DATA 0.0333333333333

| **項目（読む順）** | **内容** |
|----|----|
| 名前、日時 | 日時は「年Y月M日/翌日D 時h分m秒s」。地方時（UTC offset で UTC に直す） |
| GST、ΔT、太陽黄経 | 0 時 UT の恒星時（時 分 秒）、ΔT（秒）、太陽黄経（度）。Auto constants を使うなら仮の値でよい |
| 太陽の位置の表 | X・Y・Z それぞれ 4 つ（計 12 個）。Auto constants を使うなら仮の値でよい |
| 観測の数 | 続く観測の数 |
| 観測者、略号 | 名前と 2 文字の略号 |
| 観測地 | 名前、東経（度 分 秒）、北緯（度 分 秒）、標高（m） |
| 方法など | 方法（S・C・D。D は赤経・赤緯を直接書く方法）、基準星の数（空欄か 0 なら赤経・赤緯を直接書く）、点の数、時刻のずれ（分）、乾板定数の次数（1 か 2）、焦点距離（mm） |
| 経路の点 | 赤経（時 分 秒）と赤緯（度 分 秒）。基準星を使うときは、写野中心と基準星（PPM 番号、等級、スペクトル、赤経、固有運動、赤緯、固有運動、x、y）の後に、点の x・y |
| SBT | シャッターの切れ目の間隔（秒）。0 なら速度は求めない（V0 override を使う） |

自分のデータは、練習データや動画解析ウィンドウが書き出したファイルを手本にすると作りやすいです。練習データは
tools/make_sample.py
で日時・観測地・放射点・速度・雑音を変えて作れます。

## 7. SonotaCo（UFOAnalyzer）の CSV を読む

「**Open UFO CSV…**」で、R90 または R80 の行を含む CSV を開きます。

- 同時刻（±5
  秒以内）で観測地の違う行を自動でまとめ、候補の一覧を出します。計算する現象を選んで「Use
  selected event」を押します。

- 赤経・赤緯は J2000。R90 の方位角は南が 0°、西が 90°。999.9
  は不明の意味です。

- 速度は、観測ごとに始点〜終点の長さと継続時間（Dur）から 1
  つずつ求めます。時刻の定数は自動で計算します。

- UFOAnalyzer の M\*.csv
  は観測地の座標が暗号化されているため読めません。R90
  で書き出すか、INF2MCSV で変換してください。

## 8. ダークフライト（隕石の落下予想）

計算（Run Reduction）が終わった後、「**Dark
Flight**」タブで、発光の終わりから地上までの破片の落下を計算します。空気の抵抗（米国標準大気
1976
の密度）、高さによる重力の変化、コリオリ力、風を入れています。破片が割れることは考えていません。

### 8.1 入力

| **項目** | **最初の値** | **説明** |
|----|----|----|
| End speed \[km/s\] | 空欄 | 発光の終わりの速度。空欄なら、点ごとの速度の最後の 4 分の 1（3 点以上）の平均。速度がなければ 4.0 |
| Density \[kg/m³\] | 3500 | 破片の密度（普通コンドライトは 3000〜3500） |
| Drag coefficient Cd | 0.8 | 抵抗係数（回転しながら落ちる石で 0.7〜1.0） |
| Masses \[kg, list\] | 0.01, 0.1, 1, 10 | 計算する破片の質量（カンマか空白で区切る） |
| Ground elev. \[m\] | 0 | 地面の標高 |
| Wind profile | 4 行の例 | 1 行に「高さ km　風速 m/s　風が吹いてくる方位（北 0°、東 90°）」。高さの間は直線でつなぐ。一番上の行より高いところと一番下の行より低いところは、その行の風を使う |
| N runs | 200 | モンテカルロの回数 |
| σ end speed \[km/s\] | 0.3 | 発光の終わりの速度のばらつき（1σ） |
| σ direction \[deg\] | 0.3 | 飛ぶ方向のばらつき（1σ） |
| Ellipse mass \[kg\] | 1.0 | 誤差の楕円を描く破片の質量 |

モンテカルロでは、上の速度と方向のほか、Cd（15%）、密度（10%）、風（高さごとに風速
±3 m/s、方位 ±10°）も毎回ばらつかせます。

### 8.2 風を取ってくる

落下点は風で大きく変わります。「**Fetch wind (model /
radiosonde)…**」を押すと、発光の終わりの位置と現象の時刻（UTC）が入った窓が開きます。

| **Source** | **内容** |
|----|----|
| jma_msm+gfs（おすすめ） | 気象庁 MSM（100 hPa、約 16 km まで）＋ その上は NOAA GFS（10 hPa、約 31 km まで） |
| gfs / ecmwf / jma_gsm | NOAA GFS、ECMWF IFS 0.25°、気象庁 GSM |
| radiosonde (Wyoming) | ワイオミング大学のラジオゾンデ。近い観測所（館野、八丈島など）を選ぶ。前後の 00・12 UTC の観測を時間で補間 |

「Fetch」で取得し、「Use this wind」で風の欄に入れます。数値モデルは
Open-Meteo（キー不要）から、毎時の値を現象の時刻に補間します。コマンドでも取れます：python3
wind_fetch.py model 35.76 140.20 "2026-12-14 17:54"。

### 8.3 計算と結果

「**Run Dark
Flight**」で計算します。地図に、発光経路、質量ごとの落下経路と着地点、モンテカルロの点、1σ・2σ
の楕円が出ます。「**Export DF
report…**」で文字の結果を保存します。速度のデータに本当の減速があれば、減速から質量を見積もった値（球と仮定）も文字の結果に出ます。

<img
src="images/DarkFlight.png"
title="DarkFlight.png" style="width:3.75in;height:3.34375in"
alt="DarkFlight.png" />

図 6　Dark Flight タブ（練習データ fbl251214_practice.bas、End speed 4
km/s、最初の風）

練習には遅い火球の samples/fbl251214_practice.bas を使い、End speed を 4
にします。答え（ANSWERS.txt）は、方位約 60° の方向へ 14〜20 km 流され、1
kg の 1σ 楕円が約 0.7 × 0.3 km です。

## 9. 減速と質量（Alpha-Beta タブ）

計算（Run
Reduction）が終わった後、「**Alpha-Beta**」タブで、流星体の減速に単一体のモデル（Gritsevich
2009）を当てはめ、突入時と終わりの質量を見積もります。流星体を割れない 1
つの塊とし、大気の密度を ρ = 1.29 exp(−h / 7.16 km) kg/m³ とすると、高さ
h と速度 v の関係が次の式で解けます。

> h / 7.16 km = ln α + β − ln\[(Ei(β) − Ei(β V²)) / 2\]、 V = v /
> v_e（v_e は大気に入るときの速度）

| **量** | **意味** |
|----|----|
| α（弾道係数） | 流星体の断面積あたりの質量の逆数に比例する（α = c_d ρ0 h0 S_e / (2 M_e sin γ)、γ は経路の傾き）。大きいほど軽く、高いところで減速する |
| β（質量損失係数） | 運動エネルギーのうち蒸発に使われる割合を表す（β = (1 − μ) c_h v_e² / (2 c_d H\*)）。大きいほどよく削れ、最後に残る質量が小さい |
| v_e | 大気に入るときの速度 |

### 9.1 入力

| **項目** | **最初の値** | **説明** |
|----|----|----|
| Bulk density \[kg/m³\] | 3500 | 流星体の密度 ρm（普通コンドライト 3000〜3500、ふたご群は約 2900〜3000） |
| c_d·A | 1.5 | 抵抗係数と形の係数の積（球で約 1.5） |
| Shape change μ | 0.6667 | 削れても形が変わらないとき 2/3 |
| Terminal speed \[km/s\] | 空欄 | 終わりの質量に使う速度。空欄なら、モデルの、発光の終わりの高さでの速度 |
| σ_L per station \[km\] | 空欄 | 観測ごとの位置の誤差。「1:AU=0.3, 2:TA=0.05」のように、Report に出る名前（番号:略号）で書く。空欄なら、いったん同じ重みで当てはめたときの残差の大きさを使う |

### 9.2 計算のしかた

- 点の時刻は、\<データファイル名\>.times.json（動画解析ウィンドウが書く）があればそれを、なければ「番号
  × SBT」を使います。時刻のない観測と、点が 3 つ未満の観測は使いません。

- モデルの速度を経路に沿って積分し（t = t0 + ∫ dL /
  v）、各点の時刻にモデルがいる位置と、測った位置との差が小さくなるように、ln
  α、ln β、v_e、t0、観測ごとの時刻のずれ（点の最も多い観測を 0
  とする）を求めます。

- 経路の高さは、点の高さを経路の長さの 2
  次式で表します（地球の丸みの分）。sin γ もこの式から求めます。

- 質量は Sansom ほか（2019）の式で求めます：M_e = \[c_d A ρ0 h0 / (2 α
  ρm^(2/3) sin γ)\]³、M_t = M_e exp\[−β / (1 − μ) (1 −
  V_t²)\]。ばらつき（16〜84%）は、当てはめの共分散からのモンテカルロです。

### 9.3 結果

「**Run alpha-beta
fit**」で計算します（数秒〜十数秒）。左の図は、モデルの速度と高さの関係（黒い線）と、点ごとの速度（Velocity
タブと同じ）。右の図は、観測ごとの位置の残差です。下の欄に、α・β・v_e
とその誤差、残差の
RMS、時刻のずれ、質量、経路に沿った表（時刻、速度、減速、密度、動圧）が出ます。「**Export
alpha-beta report…**」で保存します。

<img
src="images/AlphaBeta.png"
title="AlphaBeta.png" style="width:4.89583in;height:3.25in"
alt="AlphaBeta.png" />

図 7　Alpha-Beta タブ（911204.bas、Auto constants）

注意：

- 割れることは考えていません。途中で大きく光った（壊れた）流星では、α・β
  は全体を 1
  本のなめらかな減速で表したものになり、突入時の質量は光度から求めた値より大きく出がちです。

- 突入時の質量は (c_d A)³ と ρm⁻²
  に比例するので、仮定の値で数倍は変わります。β
  が大きいと、終わりの質量は桁で変わります。

- 減速がほとんど測れない流星（練習データ gem251214_practice.bas
  など）では、α か β が探す範囲の端に張り付き、「WARNING: … is at its
  bound」と出ます。このときの α・β・質量には意味がありません。

- モデルの速度が発光の終わりより前に v_e の 20% を下回ると、「note:
  …」と出ます。終わりの質量はとても不確かです。

### 9.4 V0 に α–β の v∞ を使う

METEOR J2000 は、隣り合う点の間の速度を平均して V0 とします。隣り合う 2
点の差をとるので、どの速度にも 2
点分の位置の誤差が入り、ばらつきが大きくなります（例：2026 年 12 月 14
日のふたご群火球では TK8-PZ の 13 個で 35.80 ± 0.60
km/s）。メイン画面の「**V0 = α–β
v∞**」をオンにすると、すべての点の位置と時刻に α–β
のモデルを当てはめた突入速度 v∞ を V0
に使います。減速も入れて当てはめるので、同じ火球で 35.47 ± 0.15 km/s
となり、VG と軌道要素の誤差は約 4 分の 1 になります。

計算は 2 回行います（ふつうの計算 → α–β の当てはめ → V0 = v∞
でもう一度）。経路は V0
によらないので変わらず、放射点の補正、VG、軌道が変わります。当てはめの設定（観測ごとの
σ_L、ρ_m など）は Alpha-Beta タブの値を使います。v∞ は σ_L
で少し変わるので、位置の誤差がわかっていれば入れてください（空欄なら最初の当てはめの
RMS）。Report の最後に、V0 の出どころ、v∞ ± 1σ、2 通りの VG
が出ます。当てはめに失敗したときは、ふつうの V0
のまま計算し、警告を出します。scipy と点の時刻（times.json か
SBT）が必要です。

## 10. 動画から測る（Video Analysis）

「**Video Analysis…**」で動画解析ウィンドウが開きます。上から順に 5
つのタブで進めます。使ってよい動画だけを使い、撮影者を明記してください。

| **タブ** | **すること** |
|----|----|
| 1 Source | 動画ファイルを開く（Open video file…）か、URL を貼って「Download & open」（yt-dlp）。長いライブ配信は Section に「1:23-1:40」のように書くと、その部分だけを取る |
| 2 Station | 観測者・略号（2 文字）・観測地の名前、緯度・経度・標高（WGS-84）。Time reference に、あるコマの番号とその UTC を入れる（画面の時計の秒が変わるコマを選ぶとよい。「Frame no. = current frame」で今のコマ番号が入る）。ライブ配信の録画で同じコマが続く部分は見つけて飛ばす |
| 3 Calibrate | 流星の前のコマを平均（Mean-stack frames）。おおよその向き（方位・高度・水平の画角・回転）を入れて「Set initial model」。「Pick star (click)」で 4〜5 個の星をクリックして名前を選び「Fit」。「Auto-refine (catalogue)」で付属の星表（5 等まで 1630 個）と自動で合わせ、レンズのゆがみも求める。時計やロゴは Ignore bottom / top \[px\] で隠す。「Save camera… / Load camera…」でカメラの模型を保存・読み込み |
| 4 Meteor | 「Draw ROI」で流星のまわりを囲み、コマの範囲を決めて「Detect」。背景を引いて、コマごとの流星の頭の位置と明るさを求める。空が光ったコマ・同じコマ・線から外れた点は自動で除く。飽和して頭が分からないところは「Manual point」でクリックして足し、「Toggle point」で点を使う・使わないを切り替える。Peak mag を入れると光度曲線が等級になる。雲があるときは「Whole-frame light curve (clouds)」で画面全体の明るさを測る |
| 5 Export | 「Save measurements CSV…」で測定値を保存。「Add this station」で観測を追加（別の動画でもくり返す。「Import stations from .bas…」で他の観測を取り込める）。「Write .bas…」で D 法のデータファイルを書き出す。時刻の定数も入り、メイン画面に読み込まれる。各点の UTC は \<名前\>.times.json に保存（WMPL との比較に使う） |

動画の時刻はコマが等間隔とは限りません。点の時間間隔がそろっていないときは
SBT = 0 で書き出すので、メイン画面の V0 override
に速度を入れてください。

## 11. WMPL と比べる

「**Compare with WMPL…**」で、読み込んだ観測を
WesternMeteorPyLib（WMPL、Vida
ほか）でも解き、両方の結果（光り始めと終わりの点、見かけと地心の放射点、V0、Vg、軌道要素、WMPL
のモンテカルロ 1σ、差）を並べます。WMPL
の図（残差、遅れ、速度、軌道、地上経路）は出力フォルダに保存されます。

### 11.1 最初に一度だけ準備する

WMPL は numpy 2
より前の版が必要なので、別の環境で動かします（macOS、Homebrew の Python
3.11 の例）。

> cd ../external
>
> git clone --depth 1 https://github.com/wmpg/WesternMeteorPyLib.git
>
> python3.11 -m venv wmpl-venv
>
> wmpl-venv/bin/pip install "numpy\<2.0" scipy matplotlib jplephem ephem
> pytz pandas \\
>
> numba "pymsis\>=0.13" astropy pyyaml simplekml gitpython cython
> setuptools \\
>
> basemap PyQt5 paramiko watchdog pyswarms
>
> curl -o WesternMeteorPyLib/wmpl/share/de430.bsp \\
>
> https://naif.jpl.nasa.gov/pub/naif/generic_kernels/spk/planets/de430.bsp
> \# 約 120 MB

Python は、環境変数 WMPL_PYTHON → ../external/wmpl-venv → conda
の環境「wmpl」の順に探します。WMPL のソースは WMPL_SRC →
../external/WesternMeteorPyLib の順です。

### 11.2 使い方

1.  窓の上に、WMPL の Python、出力フォルダ、モンテカルロの回数（最初は
    20、0 で行わない）を入れる。

2.  WMPL に渡す観測の一覧を確かめる。WMPL には **各点の時刻**
    が必要で、次から取ります：\<データファイル名\>.times.json（動画解析ウィンドウが書く）、SBT（i
    × SBT）、UFOAnalyzer の XML、UFO CSV
    の始点と終点。時刻のない観測と、乾板定数法（x・y
    だけ）の観測は「(skipped)」と出て使いません。

3.  SonotaCo の観測は「**Add UFOAnalyzer XML…**」で M…A.XML
    を加えると、コマごとの赤経・赤緯と観測地の座標を直接読みます。コマ n
    の時刻は「クリップの時刻 ＋ n ÷ rate」。rate は fps
    で、インターレースをフィールドごとに測ったクリップでは 2 × fps
    です（XML の sec ＝ (fe − fs) ÷ rate から決める）。

4.  「**Run WMPL and compare**」で計算。「Open output
    folder」で結果のフォルダを開く。

表の見方：METEOR J2000 の見かけの放射点は、WMPL
の「地面に固定した見かけの放射点」を J2000 に直したものと比べます。V0
も地面に固定した初速度と比べます（地球の自転を含む WMPL
の値は別の行）。METEOR J2000 は画面で選んだ楕円体、WMPL は WGS-84
を使います。WMPL は観測地の間の時計のずれ（±5
秒まで）を自分で合わせます。

コマンドでも動きます：python3 wmpl_bridge.py run EVENT.bas \[--xml A.XML
…\] \[--mc 100\] \[--out DIR\]。

## 12. その他の機能

### 12.1 太陽黄経（Solar Longitude…）

年・月・日（TT、小数で）を入れて「Compute」を押すと、その日の分点と
J2000 の太陽黄経を出します（元の sollong.bas の代わり）。

### 12.2 地図

Trajectory
タブとダークフライトの地図は、付属の陸地データ（data/landmask.npz、日本付近は約
1 km、ほかは
0.1°）で陸と海岸線を描きます。拡大すると細かく描き直します。ネットにつながっていなくても使えます。

## 13. 困ったとき

| **こんなとき** | **すること** |
|----|----|
| 日時が読めないと出る | 日時の書き方を「2025Y12M14/15D 23h46m30s」の形にする |
| 新しいデータで時刻の定数が分からない | GST・ΔT・太陽黄経・太陽の表を仮の値（0 など）にして、Auto constants をオンにする |
| 速度が出ない、Velocity の図が空 | SBT が 0 か、点の時刻がない。V0 override に速度を入れる |
| GPS や地図の座標を使ったのに位置が少しずれる | Ellipsoid を wgs84 にする（最初は bessel） |
| Dark Flight で「Run a successful reduction first.」 | 先に Run Reduction を成功させる |
| 風の取得に失敗する | ネットへの接続を確かめる。ラジオゾンデは観測がない日時もあるので、別の観測所か数値モデルにする |
| WMPL の比較で観測が skipped になる | 各点の時刻がない。times.json を置くか、SBT を入れるか、UFOAnalyzer の XML を加える |
| WMPL の Python が見つからない | 11.1 の準備をするか、窓の「WMPL Python」に場所を直接書く |
| Alpha-Beta で「needs scipy」と出る | pip install scipy |
| Alpha-Beta で「fewer than 6 timed points」と出る | 点の時刻がない。times.json を置くか、SBT を入れる |
| Alpha-Beta で「WARNING: … is at its bound」と出る | 減速が測れていない。α・β・質量は使わない（9.3） |

## 付録　ファイルの一覧

| **ファイル** | **内容** |
|----|----|
| meteor_gui.py | メイン画面 |
| meteor_core.py | データの読み込み（.bas、R90/R80 CSV）と計算の本体 |
| dark_flight.py | ダークフライト・落下予想域・誤差の楕円 |
| alpha_beta.py | 単一体のモデル（Gritsevich 2009）の当てはめと質量（scipy が必要） |
| wind_fetch.py | 風の取得（Open-Meteo の数値モデル、ワイオミング大学のラジオゾンデ） |
| video_gui.py、video_tools.py | 動画解析ウィンドウとその計算 |
| wmpl_bridge.py、wmpl_runner.py | WMPL との比較（前者はこのソフトの Python、後者は WMPL の環境で動く） |
| basemap_lite.py | 地図とマウスでの拡大・移動 |
| data/bright_stars.csv | 動画の較正に使う星表（BSC5、5 等まで） |
| data/landmask.npz | 地図の陸地データ |
| tools/make_sample.py | 練習データを作る |
| tools/make_icon.py、tools/make_logo.py | アイコンと横長のロゴを作る（data/icon/ に書き出す） |
| tools/n88detok.py | N88-BASIC のバイナリを文字に直す（元のプログラムの復元に使用） |
| ../samples/ | 練習データと答え（ANSWERS.txt） |
| manual/ | このマニュアルと、その作成スクリプト・図 |
