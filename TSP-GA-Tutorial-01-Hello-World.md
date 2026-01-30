# 第1章：新規プロジェクト (sample_eax) の作成とハローワールド

## 本章の目的

- プロジェクト内で新しいターゲットを追加する流れに慣れる
- Makefileベースのビルドシステムを理解する
- 最小限のC++プログラムをビルド・実行できることを確認する

## 前提条件

- リポジトリを手元にクローンしていること
- C++コンパイラ（g++など）がインストールされていること
- makeコマンドが使えること

## プロジェクトの構造

このプロジェクトでは、以下のようなディレクトリ構造で管理されています：

```
mathematical-programming-implementation/
├── Makefile              # ルートのMakefile
├── makefiles/            # 共通のMakefile設定
│   ├── Makefile_app.mk   # アプリケーション用テンプレート
│   └── Makefile_lib.mk   # ライブラリ用テンプレート
├── src/                  # ソースコードディレクトリ
│   ├── libeaxlib/        # EAXライブラリ
│   ├── libmpilib/        # 共通ユーティリティライブラリ
│   ├── eax/              # 既存のEAX実装例
│   ├── normal_eax/       # 別のEAX実装例
│   └── sample_eax/       # ★これから作成するプロジェクト
├── bin/                  # ビルド成果物（実行ファイル）
└── debug/                # 実行時の作業ディレクトリ
```

新しいプロジェクトを追加する際は、`src/` ディレクトリ以下に専用のディレクトリを作成します。

## 手順

### 1. プロジェクトディレクトリの作成

まず、`src/sample_eax` ディレクトリを作成します：

```bash
mkdir -p src/sample_eax
```

### 2. ハローワールドプログラムの作成

`src/sample_eax/main.cpp` を以下の内容で作成します：

```cpp
#include <iostream>

int main() {
    std::cout << "Hello World!" << std::endl;
    return 0;
}
```

### 3. 依存関係の設定

`src/sample_eax/dependencies.mk` を以下の内容で作成します：

```makefile
DEPEND_LIBS := mpilib eaxlib
```

このファイルは、プロジェクトが依存するライブラリを指定します。今回は `mpilib`（共通ユーティリティ）と `eaxlib`（EAX関連機能）を依存関係として設定しておきます。今は使用していませんが、後の章で必要になります。

### 4. ビルドの実行

ルートディレクトリで以下のコマンドを実行します：

```bash
make build-sample_eax
```

成功すると、以下のような出力が表示されます：

```
  CXX   main.cpp                            [sample_eax]
  LD    bin/sample_eax                      [sample_eax]
```

これにより、`bin/sample_eax` という実行ファイルが生成されます。

### 5. プログラムの実行

以下のコマンドでプログラムを実行します：

```bash
make run-sample_eax
```

以下のような出力が表示されれば成功です：

```
  RUN   bin/sample_eax                      [sample_eax]
Hello World!
```

## ビルドシステムの仕組み

このプロジェクトのビルドシステムは以下のように動作します：

1. **自動プロジェクト検出**：ルートの `Makefile` が `src/` 以下のディレクトリを自動的に検出します
2. **テンプレートのコピー**：初回ビルド時に `makefiles/Makefile_app.mk` が各プロジェクトの `Makefile` としてコピーされます
3. **依存関係の解決**：`dependencies.mk` で指定されたライブラリが自動的にリンクされます
4. **ビルド＆実行**：`make build-<プロジェクト名>` でビルド、`make run-<プロジェクト名>` で実行できます

## 確認ポイント

- [ ] `bin/sample_eax` ファイルが生成されている
- [ ] `make run-sample_eax` を実行すると "Hello World!" が表示される
- [ ] `src/sample_eax/Makefile` が自動生成されている（初回ビルド時）

## よくある問題

### コンパイルエラーが出る場合

- C++コンパイラが正しくインストールされているか確認してください
- `make clean-sample_eax` を実行してクリーンビルドを試してください

### 実行ファイルが見つからない場合

- `bin/` ディレクトリに `sample_eax` が存在するか確認してください
- ビルドが成功しているか、エラーメッセージを確認してください

## 次のステップ

次章では、このプログラムを拡張して、TSPLIBフォーマットのデータを読み込み、TSPの解を評価できる最小限のソルバを作成します。

---

[目次に戻る](TSP-GA-Tutorial-Plot.md) | [次の章へ →](TSP-GA-Tutorial-02-Simple-TSP-Solver.md)
