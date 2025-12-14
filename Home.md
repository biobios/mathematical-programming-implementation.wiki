# Mathematical Programming Implementation Wiki

## 概要

[このリポジトリ](https://github.com/biobios/mathematical-programming-implementation)は、数理計画法の実装を含むプロジェクトです。主に巡回セールスマン問題のための枝組立交叉法を実装しています。

## プロジェクト構成

- **[mpilib](mpilib)** - 数理計画法のためのユーティリティライブラリ
- **[eaxlib](eaxlib)** - EAXアルゴリズムのためのユーティリティライブラリ
- **[EAX](EAX)** - EAXアルゴリズムの基本的な実装
- **[Normal EAX](Normal-EAX)** - [A Powerful Genetic Algorithm Using Edge Assembly Crossover for the Traveling Salesman Problem](https://doi.org/10.1287/ijoc.1120.0506)の再実装
- **[EAX Tabu](EAX-Tabu)** - タブーエッジによるABサイクルの選択を行うEAXアルゴリズムの実装
- **[Simplex](Simplex)** - シンプレックス法の実装

## ドキュメント

- **[はじめに](Getting-Started)** - プロジェクトのセットアップと使い方
- **[ビルド手順](Build-Instructions)** - コンパイルとビルドの詳細
- **[APIリファレンス](API-Reference)** - 各ライブラリの詳細情報

## 貢献

このプロジェクトへの貢献を歓迎します。問題を見つけた場合や改善の提案がある場合は、issueを作成するか、プルリクエストを送信してください。

## ライセンス

このWikiのライセンスは、リポジトリのライセンスに準拠しています。詳細はリポジトリのLICENSEファイルを参照してください。