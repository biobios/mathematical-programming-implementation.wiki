# 第2章：eaxlib を使った最小 TSP ソルバ

## 本章の目的

- eaxlib の基本 API を理解する
- TSPLIBフォーマットのデータを読み込む
- 遺伝的アルゴリズムの基本的な流れ（初期化・交叉・世代交代）を実装する
- EAX交叉による解の改善を確認する

## TSPインスタンスの準備

本チュートリアルでは `att532.tsp` という532都市のTSPインスタンスを使用します。まず、データファイルを配置します。

```bash
mkdir -p data/sample_eax
cp data/eax/att532.tsp data/sample_eax/
```

## プログラムの実装

`src/sample_eax/main.cpp` を以下のように書き換えます：

```cpp
#include <iostream>
#include <vector>
#include <random>
#include <algorithm>

#include "tsp_loader.hpp"
#include "population_initializer.hpp"
#include "basic_individual.hpp"
#include "eax_rand.hpp"
#include "object_pools.hpp"

int main() {
    using namespace std;
    
    // TSPファイルの読み込み
    tsp::TSP tsp = tsp::TSP_Loader::load_tsp("../../data/sample_eax/att532.tsp");
    cout << "TSP Name: " << tsp.name << endl;
    cout << "City Count: " << tsp.city_count << endl;
    
    // 乱数生成器
    mt19937 rng(42);
    
    // 初期集団のサイズ
    size_t population_size = 100;
    
    // 初期集団の生成
    tsp::PopulationInitializer population_initializer(population_size, tsp.city_count);
    mt19937::result_type seed = rng();
    vector<vector<size_t>> initial_paths = population_initializer.initialize_population(seed, "init_pop_cache.txt");
    
    // BasicIndividualに変換
    vector<eax::BasicIndividual> population;
    population.reserve(initial_paths.size());
    for (const auto& path : initial_paths) {
        population.emplace_back(path, tsp.adjacency_matrix);
    }
    
    cout << "Initial population created." << endl;
    cout << "Initial best distance: " << min_element(population.begin(), population.end(),
        [](const auto& a, const auto& b) { return a.get_distance() < b.get_distance(); })->get_distance() << endl;
    
    // EAX交叉の準備
    eax::ObjectPools object_pools(tsp.city_count);
    eax::EAX_Rand eax_crossover(object_pools);
    
    // 世代数
    size_t num_generations = 2000;
    
    // 世代交代
    for (size_t generation = 0; generation < num_generations; ++generation) {
        // 集団をシャッフル
        shuffle(population.begin(), population.end(), rng);
        
        // ペアごとに交叉
        for (size_t i = 0; i < population_size; ++i) {
            size_t parent1_idx = i;
            size_t parent2_idx = (i + 1) % population_size;
            
            auto& parent1 = population[parent1_idx];
            auto& parent2 = population[parent2_idx];
            
            // 子を生成（30個の子を試す）
            auto children = eax_crossover(parent1, parent2, 30, tsp, rng);
            
            if (!children.empty()) {
                // 最も改善した子を選択
                auto best_child_it = min_element(children.begin(), children.end(),
                    [](const auto& a, const auto& b) { return a.get_delta_distance() < b.get_delta_distance(); });
                
                // 改善していれば適用
                if (best_child_it->get_delta_distance() < 0) {
                    best_child_it->apply_to(parent1);
                }
            }
        }
        
        // 100世代ごとに進捗を表示
        if ((generation + 1) % 100 == 0) {
            auto best_it = min_element(population.begin(), population.end(),
                [](const auto& a, const auto& b) { return a.get_distance() < b.get_distance(); });
            cout << "Generation " << generation + 1 << ": Best distance = " << best_it->get_distance() << endl;
        }
    }
    
    // 最終結果の表示
    auto best_it = min_element(population.begin(), population.end(),
        [](const auto& a, const auto& b) { return a.get_distance() < b.get_distance(); });
    cout << "\nFinal best distance: " << best_it->get_distance() << endl;
    
    return 0;
}
```

## コードの解説

### 1. TSPデータの読み込み

```cpp
tsp::TSP tsp = tsp::TSP_Loader::load_tsp("../../data/sample_eax/att532.tsp");
```

`TSP_Loader::load_tsp()` は、TSPLIBフォーマットのファイルを読み込んで `tsp::TSP` オブジェクトを返します。このオブジェクトには以下の情報が含まれます：

- `name`: インスタンス名
- `city_count`: 都市数
- `adjacency_matrix`: 都市間の距離行列
- `NN_list`: 各都市の近傍都市リスト（最適化用）

### 2. 初期集団の生成

```cpp
tsp::PopulationInitializer population_initializer(population_size, tsp.city_count);
mt19937::result_type seed = rng();
vector<vector<size_t>> initial_paths = population_initializer.initialize_population(seed, "init_pop_cache.txt");
```

`PopulationInitializer` は、ランダムな巡回路を生成します。引数：
- 第1引数: 乱数シード
- 第2引数: キャッシュファイル名（一度生成した初期集団を保存・再利用できる）
- 第3引数（省略可）: 各個体に適用する後処理関数（例：2-opt局所探索）

本章では後処理を省略していますが、第3章以降で追加する可能性があります。

### 3. BasicIndividualへの変換

```cpp
vector<eax::BasicIndividual> population;
for (const auto& path : initial_paths) {
    population.emplace_back(path, tsp.adjacency_matrix);
}
```

`BasicIndividual` は、巡回路を効率的に表現するクラスです。内部では**二重連結リスト**形式で都市の順序を保持し、以下の情報を管理します：

- 各都市の前後の接続関係
- 巡回路の総距離
- チェックサム（整合性検証用）

### 4. EAX交叉の実行

```cpp
eax::ObjectPools object_pools(tsp.city_count);
eax::EAX_Rand eax_crossover(object_pools);
```

`ObjectPools` は、交叉処理中に使用する一時データ構造のメモリプールです。メモリの割り当て・解放を効率化します。

`EAX_Rand` は、EAX（Edge Assembly Crossover）交叉のランダム版です。2つの親から複数の子を生成します。

```cpp
auto children = eax_crossover(parent1, parent2, 30, tsp, rng);
```

この呼び出しで、最大30個の子個体（の差分情報）を生成します。戻り値は `vector<CrossoverDelta>` 型です。

### 5. CrossoverDelta の適用

```cpp
auto best_child_it = min_element(children.begin(), children.end(),
    [](const auto& a, const auto& b) { return a.get_delta_distance() < b.get_delta_distance(); });

if (best_child_it->get_delta_distance() < 0) {
    best_child_it->apply_to(parent1);
}
```

`CrossoverDelta` は、親個体からの**差分**を表すオブジェクトです。完全な個体データを持たず、変更箇所のみを記録します。

- `get_delta_distance()`: 親からの距離の変化（負なら改善）
- `apply_to(individual)`: 差分を個体に適用して子個体を得る

改善している場合のみ適用することで、悪化を防ぎます。

### 6. 世代交代の戦略

```cpp
for (size_t i = 0; i < population_size; ++i) {
    size_t parent1_idx = i;
    size_t parent2_idx = (i + 1) % population_size;
    // ...
}
```

本章では、シンプルな**リング型ペアリング**を採用しています：
- 0番と1番、1番と2番、...、99番と0番をペアにする
- 各ペアで交叉を行い、改善した場合は第1親を更新

リング型ペアリングは実装が分かりやすく、`CrossoverDelta` を**第1親にのみ適用できる**という制約とも相性が良いモデルです。
次章では **Elitist Recombination (ERモデル)** を導入しますが、目的は「より高度な戦略の紹介」ではなく、
`CrossoverDelta` の制約を**回避する方法**（第1親にしか適用できない問題をどう扱うか）を示すためです。

## ビルドと実行

```bash
make build-sample_eax
```

ビルドが成功したら、実行します：

```bash
make run-sample_eax
```

### 実行結果の例

```
TSP Name: att532
City Count: 532
Initial population created.
Initial best distance: 482815
Generation 100: Best distance = 27719
Generation 200: Best distance = 27719
Generation 300: Best distance = 27719
...
Generation 2000: Best distance = 27719

Final best distance: 27719
```

初期のランダム解（約48万）から、短い世代数でも大きく改善されることが確認できます。

## 確認ポイント

- [ ] att532.tspが正しく読み込まれている
- [ ] 初期集団が生成されている（100個体）
- [ ] EAX交叉により解が改善されている
- [ ] 最終的な解の距離が初期解より大幅に小さくなっている

## 主要なクラスとその役割

| クラス | 役割 |
|--------|------|
| `tsp::TSP` | TSPインスタンスのデータ（距離行列など） |
| `tsp::PopulationInitializer` | 初期集団の生成 |
| `eax::BasicIndividual` | 個体の表現（二重連結リスト形式） |
| `eax::EAX_Rand` | EAX交叉の実装 |
| `eax::CrossoverDelta` | 親からの差分情報 |
| `eax::ObjectPools` | メモリプール（効率化用） |

## よくある問題

### ビルドエラー: `tsp::TSP_Loader` が見つからない

`dependencies.mk` に `eaxlib` が含まれているか確認してください。

### 実行時エラー: ファイルが見つからない

`make run-sample_eax` は `debug/sample_eax/` ディレクトリから実行されます。パスは `../../data/sample_eax/att532.tsp` のように相対パスで指定します。

### 解が改善されない

- 乱数シードを変えてみる
- 世代数を増やしてみる
- 集団サイズを変えてみる

## 次のステップ

次章では **Elitist Recombination (ERモデル)** と `buffered_individual` を導入します。目的は「より高度な戦略の紹介」ではなく、
`CrossoverDelta` が第1親にしか適用できない制約をどのように扱うかを示すためです。

---

[← 前の章へ](TSP-GA-Tutorial-01-Hello-World.md) | [目次に戻る](TSP-GA-Tutorial-Plot.md) | [次の章へ →](TSP-GA-Tutorial-03-Elitist-Recombination.md)
