# 第4章：エントロピー選択の導入

## 本章の目的

- **エントロピー指標**を用いた子個体の評価方法を理解する
- **CrossoverDeltaの内部構造**（`get_modifications()`）を活用する
- **エッジ頻度の管理**と多様性評価の実装
- **EAX_N_AB (N=5)** へのアップグレード

## 背景：なぜエントロピー選択が必要か

第2章・3章までのシンプルな評価方法（「距離が改善しているか」のみ）では、
早期に集団の多様性が失われ、局所最適値に陥りやすくなります。

**エントロピー選択** は：
- 評価関数に**多様性成分**を組み込む
- 解の多様性を保ちながら探索を進める
- 特に長い世代数での改善が期待できる

## 手順

### 1. プログラムの書き換え

`src/sample_eax/main.cpp` を以下のように更新します：

```cpp
#include <iostream>
#include <vector>
#include <random>
#include <algorithm>
#include <numeric>
#include <cmath>

#include "tsp_loader.hpp"
#include "population_initializer.hpp"
#include "basic_individual.hpp"
#include "eax_n_ab.hpp"
#include "entropy_evaluator.hpp"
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
    
    using Individual = eax::BasicIndividual;

    // BasicIndividualに変換
    vector<Individual> population;
    population.reserve(initial_paths.size());
    for (const auto& path : initial_paths) {
        population.emplace_back(path, tsp.adjacency_matrix);
    }
    
    cout << "Initial population created." << endl;
    cout << "Initial best distance: " << min_element(population.begin(), population.end(),
        [](const auto& a, const auto& b) { return a.get_distance() < b.get_distance(); })->get_distance() << endl;
    
    // エッジ頻度の初期化
    vector<vector<size_t>> pop_edge_counts(tsp.city_count, vector<size_t>(tsp.city_count, 0));
    for (const auto& individual : population) {
        for (size_t i = 0; i < individual.size(); ++i) {
            size_t v1 = individual[i][0];
            size_t v2 = individual[i][1];
            pop_edge_counts[i][v1] += 1;
            pop_edge_counts[i][v2] += 1;
        }
    }
    
    // EAX交叉の準備
    eax::ObjectPools object_pools(tsp.city_count);
    eax::EAX_N_AB eax_crossover(object_pools);
    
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
            const auto& parent2 = population[parent2_idx];
            
            // 子を生成（30個の子を試す）
            auto children = eax_crossover(parent1, parent2, 30, tsp, rng, 5);
            
            if (!children.empty()) {
                // エントロピー評価を一度だけ計算して最良の子を選択
                const eax::CrossoverDelta* best_child = nullptr;
                double best_eval = -1.0;

                for (const auto& child : children) {
                    double eval = eax::eval::delta::Entropy(child, pop_edge_counts, population_size);
                    if (eval > best_eval) {
                        best_eval = eval;
                        best_child = &child;
                    }
                }

                // 評価値が正（改善している）なら適用
                if (best_child != nullptr && best_eval > 0.0) {
                    best_child->apply_to(parent1);

                    for (const auto& modification : best_child->get_modifications()) {
                        auto [v1, v2] = modification.edge1;
                        size_t new_v2 = modification.new_v2;
                        pop_edge_counts[v1][v2] -= 1;
                        pop_edge_counts[v1][new_v2] += 1;
                    }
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

### 2. ビルド

```bash
make build-sample_eax
```

### 3. 実行

```bash
make run-sample_eax
```

## コードの解説

### 1. BasicIndividual

```cpp
using Individual = eax::BasicIndividual;
```

本章では `BasicIndividual` のまま実装します。
`CrossoverDelta` は第1親にしか適用できないため、
子個体の適用先は常に第1親に限定されます。

### 2. エッジ頻度の初期化

```cpp
vector<vector<size_t>> pop_edge_counts(tsp.city_count, vector<size_t>(tsp.city_count, 0));
for (const auto& individual : population) {
    for (size_t i = 0; i < individual.size(); ++i) {
        size_t v1 = individual[i][0];
        size_t v2 = individual[i][1];
        pop_edge_counts[i][v1] += 1;
        pop_edge_counts[i][v2] += 1;
    }
}
```

`pop_edge_counts[v1][v2]` = **集団中でエッジ (v1, v2) が現れた個数**

個体は二重連結リスト形式で表現されているため、
`individual[v1][0]`, `individual[v1][1]` で v1 の隣接ノードにアクセスします。

### 3. CrossoverDeltaの内部構造

```cpp
for (const auto& modification : best_child->get_modifications()) {
    auto [v1, v2] = modification.edge1;
    size_t new_v2 = modification.new_v2;
    pop_edge_counts[v1][v2] -= 1;    // 削除されたエッジ
    pop_edge_counts[v1][new_v2] += 1; // 追加されたエッジ
}
```

`CrossoverDelta` は変更履歴を `std::vector<Modification>` として保持しており、
`get_modifications()` で取得できます。各修正は：

- `edge1`: 変更前のエッジ (v1, v2)
- `new_v2`: 変更後の接続先 v2'

つまり、エッジ (v1, v2) が (v1, v2') に変わった情報が保存されています。

### 4. エントロピー評価

```cpp
double eval = eax::eval::delta::Entropy(child, pop_edge_counts, population_size);
```

`entropy_evaluator.hpp` で定義される評価関数は：

1. **距離改善がない場合** → 評価値 = -1.0（破棄候補）
2. **距離改善があり、多様性が増す場合** → 評価値 = 非常に大きな正の値（優先）
3. **距離改善があり、多様性が減る場合** → 評価値 = (距離改善量) / (多様性損失量)

つまり、**多様性当たりの距離改善効率**を評価します。

### 5. EAX_N_ABの使用

```cpp
auto children = eax_crossover(parent1, parent2, 30, tsp, rng, 5);
```

`EAX_N_AB` は AB サイクルを **N 個グループ化**して E セットを構築します。

- N=1: ABサイクルを**1つだけ選ぶ**（EAX_Randとは別物）
- N=5: 5個のABサイクルを組み合わせる
- 値が大きいほど、より複雑な E セットが生成される

EAX_Rand は各ABサイクルを0.5の確率で選ぶため、
**平均的には全ABサイクルの半分を選ぶ**挙動になります。

## 実行結果の解釈

```
Initial best distance: 482815
Generation 100: Best distance = 40785
Generation 200: Best distance = 27852
Generation 300: Best distance = 27686
...
Final best distance: 27686
```

第2章との比較：
- 第2章 (EAX_Rand + 簡単な評価): 27,719
- 第4章 (EAX_N_AB (N=5) + エントロピー選択): 27,686

この 27686 は **att532.tsp の最適解**です。

## 確認ポイント

- [ ] `BasicIndividual` のまま実装できている
- [ ] エッジ頻度 `pop_edge_counts` が正しく初期化・更新されている
- [ ] `CrossoverDelta::Modification` からエッジ頻度を更新できている
- [ ] エントロピー評価関数が適用されている
- [ ] EAX_N_AB (N=5) でビルド・実行ができている
- [ ] 実行結果が出力される

## 次のステップ

次章では、**既存のEAXコンポーネントを組み合わせて**
プログラムを実装できるようになることを目指します。

---

[← 前の章へ](TSP-GA-Tutorial-02-Simple-TSP-Solver.md) | [目次に戻る](TSP-GA-Tutorial-Plot.md) | [次の章へ →](TSP-GA-Tutorial-05-EAX-Components.md)
