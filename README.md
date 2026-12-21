<p align="center"><img src="logo.png" width="800" alt="RYUSEI — Reduction Yielding Unified Solutions for the Entry and Impact of meteors"></p>

# RYUSEI — Meteor Orbit Reduction

**Reduction Yielding Unified Solutions for the Entry and Impact of meteors** (流星, *ryūsei*, "meteor" in Japanese)

From observations of the same meteor made at two or more sites — photographs, videos or SonotaCo (UFOAnalyzer) data —
RYUSEI computes the radiant, the atmospheric trajectory, the speed, the deceleration and mass (single-body alpha–beta model),
the heliocentric orbit and the meteorite fall area (dark flight). It is a Python program combining METEOR J2000
(Kanto Photographic Meteor Network / Tokyo Meteor Network) and the alpha–beta method (Gritsevich 2009).
**This repository distributes the manuals only** — the source code is not public.

2 か所以上で撮った同じ流星の観測（写真・動画・SonotaCo（UFOAnalyzer）のデータ）から、放射点、大気中の経路、速度、
減速と質量（単一体の alpha–beta モデル）、太陽をまわる軌道、隕石の落下予想域（ダークフライト）を求めるソフトウェアです。
METEOR J2000（関東流星写真網・東京流星ネットワーク）と Alpha-Beta（Gritsevich 2009）を組み合わせた Python 版です。
**このリポジトリではマニュアルのみを配布しています**（ソースコードは非公開）。

<p align="center"><img src="manual/images/Radiant.png" width="700" alt="RYUSEI Radiant tab"></p>
<p align="center"><sub>Radiant tab: the meteor path of each observation on the sky, the apparent radiant (black star) and the corrected radiant (red star) — practice data.<br>
Radiant タブ：各観測の流星の経路（空の上）と、見かけの放射点（黒い星）・補正した放射点（赤い星）。練習データの例。</sub></p>

## Features / 主な機能

| | English | 日本語 |
|---|---|---|
| Input | METEOR J2000 data files (.bas), SonotaCo R90/R80 CSV, UFOAnalyzer XML, video (star calibration and meteor measurement in the program) | METEOR J2000 データファイル（.bas）、SonotaCo の R90/R80 CSV、UFOAnalyzer の XML、動画（ソフトの中で星による較正と流星の測定） |
| Trajectory and orbit | Radiant, trajectory, V0, VG and orbital elements by the METEOR J2000 method | METEOR J2000 の方法で、放射点・経路・V0・VG・軌道要素 |
| Deceleration and mass | Single-body alpha–beta fit to all points and times (Gritsevich 2009), entry and terminal masses (Sansom et al. 2019); optional V0 = alpha–beta v∞ | すべての点と時刻への単一体 alpha–beta の当てはめ（Gritsevich 2009）、突入時と終わりの質量（Sansom ほか 2019）。V0 に alpha–beta の v∞ を使うこともできる |
| Dark flight | Fall of fragments with drag, gravity, Coriolis force and wind (numerical models or radiosondes), Monte Carlo fall ellipses | 抵抗・重力・コリオリ力・風（数値モデルかラジオゾンデ）を入れた破片の落下と、モンテカルロの落下楕円 |
| Comparison | Solves the same observations with WesternMeteorPyLib (Vida et al. 2020) and lists both results | 同じ観測を WesternMeteorPyLib（Vida ほか 2020）でも解いて並べる |

## Manual / マニュアル

| | Web | PDF | Word (.docx) |
|---|---|---|---|
| 日本語 | [使用マニュアル](manual/ja.md) | [RYUSEI_Manual_ja.pdf](manual/RYUSEI_Manual_ja.pdf) | [RYUSEI_Manual_ja.docx](manual/RYUSEI_Manual_ja.docx) |
| English | [User Manual](manual/en.md) | [RYUSEI_Manual_en.pdf](manual/RYUSEI_Manual_en.pdf) | [RYUSEI_Manual_en.docx](manual/RYUSEI_Manual_en.docx) |

## Credits / クレジット

RYUSEI is a Python port of METEOR J2000 v2.11 (K. Hoshina, H. Terada, K. Shirakawa and K. Ohtsuka, 1996;
Kanto Photographic Meteor Network / Tokyo Meteor Network), written in N88-BASIC. Shinsuke Abe ported it to Python,
built the GUI and added the alpha–beta deceleration and mass fit, dark flight, video measurement and the WMPL comparison.

RYUSEI は、METEOR J2000 v2.11（保科・寺田・白川・大塚、1996 年、関東流星写真網・東京流星ネットワーク、N88-BASIC）を
阿部新助 (Shinsuke Abe) が Python に移して GUI 化し、alpha–beta による減速と質量の当てはめ、ダークフライト、
動画からの測定、WMPL との比較などを加えたソフトウェアです。

Wind data: Open-Meteo (JMA MSM/GSM, NOAA GFS, ECMWF IFS) and the University of Wyoming radiosonde archive.
風のデータ：Open-Meteo（気象庁 MSM/GSM、NOAA GFS、ECMWF IFS）とワイオミング大学のラジオゾンデ。

## References / 参考文献

1. Hoshina K, Terada H, Shirakawa K, Ohtsuka K (1996) METEOR J2000 v2.11. Kanto Photographic Meteor (KPM) Network.
2. Gritsevich M I (2009) Determination of parameters of meteor bodies based on flight observational data. Advances in Space Research, 44, 323–334.
3. Sansom E K, Gritsevich M, Devillepoix H A R, et al. (2019) Determining fireball fates using the α–β criterion. The Astrophysical Journal, 885, 115.
4. Vida D, Gural P S, Brown P G, Campbell-Brown M, Wiegert P (2020) Estimating trajectories of meteors: an observational Monte Carlo approach – I. Theory. Monthly Notices of the Royal Astronomical Society, 491, 2688–2705.
5. Abe S, et al. (submitted) A Geminid fireball penetrating to 35.4 km: strength and survival of a large Phaethon meteoroid. Astronomy & Astrophysics.

Abe Laboratory, Department of Aerospace Engineering, Nihon University / 日本大学 理工学部 航空宇宙工学科 阿部研究室
