# 第3章：Elitist Recombination（ERモデル）とBufferedIndividual

## 本章の目的

- **ERモデル**（親2個体＋子個体から上位2個体を選ぶ）を実装する
- `CrossoverDelta` が **第1親にしか適用できない制約**を回避する方法を学ぶ
- `BufferedIndividual` と `DeltaWithIndividual` を使って、親と子を統一的に扱う

## 背景：CrossoverDeltaの制約と回避策

### 1. CrossoverDeltaが第1親にしか適用できない理由

`CrossoverDelta` は **第1親に対する差分**として生成されます。
そのため、異なる個体に適用することはできません。

EAX交叉の仕様上、子個体は第1親を基準として生成されるため、
この制約は避けられません。

### 2. DeltaWithIndividualの役割

`DeltaWithIndividual<BasicIndividual>` は以下の情報を保持します：

- **第1親へのポインタ** (`individual_ptr`)
- **差分情報** (`delta`)

第1親以外の個体に差分を適用する際は、
自動的に**第1親をコピーしてから差分を適用**します：

```cpp
void apply_to(Individual& target_individual) const {
    if (!delta.is_base_individual(target_individual)) {
        target_individual = *individual_ptr;  // 第1親をコピー
    }
    delta.apply_to(target_individual);  // その後、差分を適用
}
```

### 3. 問題：親個体の変更による不整合

しかし、親個体（第1親）が交叉中に変更されると、**不整合が生じます**。

例：
1. `DeltaWithIndividual` が親個体Aへのポインタを保有
2. その後、親個体Aの内容が変更される
3. 後で差分を適用しようとすると、もう**親個体Aは元の状態ではない**
4. 結果として、正しい差分適用ができない

### 4. バッファによる遅延の理由

`BufferedIndividual` は**バッファ**を内部に持ち、
差分適用を遅延させることで、この問題を回避します：

```cpp
// バッファに変更を蓄積（実オブジェクトは未変更）
population[i] = candidates[order[0]];  // delta_tを代入

// バッファを確定（ここで初めて実オブジェクトが更新）
population[i].flush_buffer();
```

こうすることで、**交叉ロジック中は親個体の状態が不変**に保たれ、
安全に差分を適用できます。

### 5. 実装上の注意

この回避策には**トレードオフ**があります：
- ✅ 親と子を統一的に扱える
- ✅ バッファにより不整合を防げる
- ❌ 差分の効率性（メモリ・速度）を半分くらい失っている

より効率的な手法が実装できる可能性があります。
興味があれば、ライブラリへの改善提案・PRを検討してみてください！



## 手順

### 1. プログラムの書き換え

`src/sample_eax/main.cpp` を以下のように更新します：

```cpp
#include <iostream>
#include <vector>
#include <random>
#include <algorithm>
#include <numeric>

#include "tsp_loader.hpp"
#include "population_initializer.hpp"
#include "buffered_individual.hpp"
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

    using Individual = eax::BufferedIndividual;

    // BufferedIndividualに変換
    vector<Individual> population;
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

    // 世代交代 (ERモデル)
    for (size_t generation = 0; generation < num_generations; ++generation) {
        // 集団をシャッフル
        shuffle(population.begin(), population.end(), rng);

        // 2個体ずつペアを作って交叉
        for (size_t i = 0; i + 1 < population_size; i += 2) {
            auto& parent1 = population[i];
            auto& parent2 = population[i + 1];

            // 子を生成（30個の子を試す）
            auto children = eax_crossover(parent1, parent2, 30, tsp, rng);

            // 親2個体 + 子個体を統一的に扱う
            vector<Individual::delta_t> candidates;
            candidates.reserve(children.size() + 2);
            candidates.emplace_back(parent1); // 親1
            candidates.emplace_back(parent2); // 親2
            for (auto& child : children) {
                candidates.emplace_back(parent1, std::move(child));
            }

            auto calc_distance = [](const Individual::delta_t& candidate) {
                return candidate.get_individual().get_distance() + candidate.get_delta().get_delta_distance();
            };

            // 評価値の良い順に2個体を選択
            vector<size_t> order(candidates.size());
            iota(order.begin(), order.end(), 0);
            partial_sort(order.begin(), order.begin() + 2, order.end(),
                [&](size_t a, size_t b) { return calc_distance(candidates[a]) < calc_distance(candidates[b]); });

            // 親個体と交換（バッファに適用）
            population[i] = candidates[order[0]];
            population[i + 1] = candidates[order[1]];

            // バッファを反映
            population[i].flush_buffer();
            population[i + 1].flush_buffer();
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

### 2. ビルド

```bash
make build-sample_eax
```

### 3. 実行

```bash
make run-sample_eax
```

## コードの解説

### 1. BufferedIndividual と delta_t

`BufferedIndividual` は内部に **バッファ**を持ち、差分適用を遅延できます。

```cpp
using Individual = eax::BufferedIndividual;
```

`BufferedIndividual::delta_t` は `DeltaWithIndividual<BasicIndividual>` の別名です。

```cpp
public:
    using delta_t = DeltaWithIndividual<BasicIndividual>;
```

これは以下の情報をまとめて扱えます：
- 親個体へのポインタ
- `CrossoverDelta`（差分）

これにより、**親と子を同じ型で比較・評価・選択**できるようになります。

### 2. 親個体を DeltaWithIndividual に変換

```cpp
candidates.emplace_back(parent1);
candidates.emplace_back(parent2);
```

親個体も `DeltaWithIndividual` に変換することで、
子個体と同じ評価・選択ロジックで扱えます。

この変換は、`DeltaWithIndividual` の以下のコンストラクタで処理されます：

```cpp
// 個体単体で作成（差分は「変更なし」を意味する）
DeltaWithIndividual(const Individual& individual)
    : individual_ptr(&individual), delta(individual) {}
```

つまり、親個体は「自分自身を基準とした、差分なし」として扱われます。

### 3. 子個体の delta 変換

```cpp
candidates.emplace_back(parent1, std::move(child));
```

`CrossoverDelta` は第1親にしか適用できないため、
第1親を基準に `DeltaWithIndividual` を作ります。

### 4. ERモデルによる選択

```cpp
partial_sort(order.begin(), order.begin() + 2, order.end(), ...);
```

親2個体＋子個体の中から評価値の良い順に2個体を選び、
親個体と交換します。これが **Elitist Recombination (ERモデル)** です。

### 5. flush_buffer

```cpp
population[i].flush_buffer();
population[i + 1].flush_buffer();
```

`BufferedIndividual` は差分適用をバッファに蓄積するため、
最後に `flush_buffer()` を呼び出して変更を確定させます。

```cpp
void flush_buffer() {
    individual = buffered_individual;
}
```

このタイミングで、初めて**実オブジェクトが更新**されます。

交叉ロジック中は親個体の状態が不変に保たれているため、
複数の親からの差分を安全に蓄積できます。

## 確認ポイント

- [ ] `BufferedIndividual` に切り替えられている
- [ ] `DeltaWithIndividual` に変換した候補から上位2個体を選べている
- [ ] `flush_buffer()` により変更が反映されている
- [ ] 実行結果が出力される

## 次のステップ

本章で **Elitist Recombination (ERモデル)** の実装が完成しました。

次章では、解の多様性を管理するための **エントロピー選択**を導入します。
同時に、`CrossoverDelta` の内部構造とエントロピー指標の実装方法を詳しく解説します。

---

[← 前の章へ](TSP-GA-Tutorial-02-Simple-TSP-Solver.md) | [目次に戻る](TSP-GA-Tutorial-Plot.md) | [次の章へ →](TSP-GA-Tutorial-04-Entropy-Selection.md)
