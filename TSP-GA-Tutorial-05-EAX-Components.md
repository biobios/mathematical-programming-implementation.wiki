# 第5章：EAXライブラリコンポーネントの合成

## 本章の目的

本章では、eaxlibライブラリがコンポーネント指向で設計されていることを理解し、以下を学びます：

1. **モジュラーアーキテクチャ** - EAXの構成要素と合成方法
2. **EAX_tabu と ParentReferenceMerger の統合** - 高度なコンポーネント合成
3. **カスタム個体クラス** - タブーサーチの状態管理
4. **エントロピー評価** - 多目的最適化の実装

具体的には、`EAX_tabu<N_AB_e_set_assembler_builder, ParentReferenceMerger>` を使用し、デフォルトの `SubtourMerger` を より高度な `ParentReferenceMerger` に置き換える方法を実装します。

## EAXアーキテクチャとコンポーネント合成

### EAXの基本構造

EAXは3つの独立したモジュールから構成されています：

```
EAX = ESetAssemblerBuilder + ABCycleFinder + SubtourMerger
```

異なるEAX変種は、これらのモジュールを組み合わせることで作成されます：

| 変種 | ESetアセンブラー | ABサイクルファインダー | マージャー | 用途 |
|------|-----------------|---------------------|-----------|------|
| EAX_N_AB | N_AB | ABCycleFinder | SubtourMerger | 固定個数のABサイクル |
| EAX_Rand | Rand | ABCycleFinder | SubtourMerger | ランダム選択 |
| EAX_tabu_N_AB | N_AB | TabuABCycleFinder | SubtourMerger | タブーサーチ |
| **EAX_tabu_N_AB_ParentRef** | **N_AB** | **TabuABCycleFinder** | **ParentReferenceMerger** | **タブー + 親ガイドマージ** |

本章では最後の変種を使用し、3つの高度な機能を組み合わせています。

### なぜコンポーネント合成か？

アルゴリズムの内部に直接アクセスしない理由：
- EAXのオーケストレーション（サイクル検出 → Eセット構築 → サブツアーマージ）は複雑
- コンポーネントには具体的な契約と依存関係がある
- 型ベースの合成により、コンパイル時に正確性が保証される

したがって、コンポーネントを個別にインスタンス化するのではなく、常に事前合成またはカスタム合成された型エイリアスを使用します。

## コンポーネント1：ParentReferenceMerger

### 設計思想

AB-サイクルを適用した後に複数のサブツアーが存在する場合、それらを1つの有効なツアーに統合する必要があります。`ParentReferenceMerger` は、参照用の親個体群をガイドとして統合判定を行います。

### 動作原理

1. **最小サブツアーの発見**: 最も小さい非連結成分を特定
2. **参照親のスキャン**: 各参照親に対して、最小サブツアーを再接続するための最適な辺を探索
3. **最適接続の選択**: 参照親の辺に基づいてツアー長を最小化する統合方法を選択

これにより、過去の成功した解のパターンに向かって探索を偏らせることができます。

### API

```cpp
template <doubly_linked_list_readable Individual>
void operator()(
    IntermediateIndividual& working_individual,
    const tsp::TSP& tsp,
    const ABCycles& applied_ab_cycles,
    const std::vector<std::reference_wrapper<const Individual>>& reference_parents
);
```

4番目のパラメータ `reference_parents` は、マージ判定を導くための集団スナップショットを提供します。

## コンポーネント2：TabuABCycleFinder

最近訪問した辺（タブーエッジ）を避けながらAB-サイクルを生成し、局所最適を脱出できます。

## コンポーネント3：カスタム個体クラス

### SampleTabuIndividual

```cpp
class SampleTabuIndividual : public WritableWithBasicIndividual<SampleTabuIndividual> {
    // タブーエッジリストの循環バッファ
    std::vector<std::vector<std::pair<size_t, size_t>>> tabu_edges;
    size_t current_tabu_index = 0;
    
public:
    void update_tabu(const CrossoverDelta& delta, std::uniform_random_bit_generator auto& rng);
    const auto& get_tabu_edges() const;
};
```

設計上のポイント：
- **循環バッファ**: 世代を重ねるに従って古いタブーエッジを自然に忘れる
- **WritableWithBasicIndividual**: `CrossoverDelta::apply_to()` 互換性のため必須
- **確率的タブー**: ベルヌーイ分布により、エッジは段階的にメモリから消去される

## 実装：ParentReferenceMerger を使用した EAX_tabu

### 型定義

```cpp
using EAX_tabu_N_AB_with_ParentRef = 
    eax::EAX_tabu<eax::N_AB_e_set_assembler_builder, eax::ParentReferenceMerger>;

EAX_tabu_N_AB_with_ParentRef eax_tabu_n_ab(object_pools);
```

`EAX_tabu` は `SubtourMerger` をカスタマイズ可能なテンプレートです。`ParentReferenceMerger` を渡すことで、デフォルトの `SubtourMerger` を置き換えます。

### 交叉関数の呼び出し

```cpp
// 20個の参照親を選択
std::vector<std::reference_wrapper<const Individual>> reference_parents;
reference_parents.reserve(20);
for (size_t j = 0; j < 20; ++j) {
    size_t idx = (parent1_idx + 2 + j) % population_size;
    reference_parents.emplace_back(population[idx]);
}

// 子を生成
auto children = eax_tabu_n_ab(
    parent1, parent2,
    30,                                                      // 子の数
    tsp, rng,
    std::make_tuple(5),                                      // BuilderArgsTuple: N=5
    std::forward_as_tuple(reference_parents),                // MergerArgsTuple: 参照親
    std::forward_as_tuple(tabu_edges)                        // FinderArgsTuple: タブーエッジ
);
```

**重要なポイント：**
- BuilderArgsTuple (1番目): N_AB_e_set_assembler_builder の N 値
- MergerArgsTuple (2番目): ParentReferenceMerger の参照親
- FinderArgsTuple (3番目): TabuABCycleFinder のタブーエッジリスト
- `std::forward_as_tuple`: 参照を渡すことで、コストの高いコピーを回避

### メインアルゴリズムループ

```cpp
for (size_t generation = 0; generation < num_generations; ++generation) {
    shuffle(population.begin(), population.end(), rng);
    
    for (size_t i = 0; i < population_size; ++i) {
        auto& parent1 = population[i];
        const auto& parent2 = population[(i + 1) % population_size];
        
        // 参照親を選択
        std::vector<std::reference_wrapper<const Individual>> reference_parents;
        for (size_t j = 0; j < 20; ++j) {
            size_t idx = (i + 2 + j) % population_size;
            reference_parents.emplace_back(population[idx]);
        }
        
        // タブーサーチと親ガイドマージを用いて子を生成
        auto children = eax_tabu_n_ab(parent1, parent2, 30, tsp, rng,
            std::make_tuple(5),
            std::forward_as_tuple(reference_parents),
            std::forward_as_tuple(parent1.get_tabu_edges())
        );
        
        // 子を評価、最良の子を適用、タブーリストを更新...
    }
}
```

## 実行結果

アルゴリズムは以下の成績を達成：
- **第300世代**: 距離 = 27,758
- **第400世代**: 距離 = 27,701
- **第500世代以降**: 距離 = 27,693（安定、最適に接近）
- **att532.tspの最適解**: 27,686

ParentReferenceMerger は、サブツアーマージ判定に集団知識を組み込むことで、一貫して最適に近い解を提供します。

## 重要な学習ポイント

1. **型レベルの合成**: EAX変種は型レベルでコンポーネントを合成して作成
2. **引数順序**: BuilderArgsTuple → MergerArgsTuple → FinderArgsTuple
3. **参照パラメータ**: `std::forward_as_tuple()` で効率的な const 参照を実現
4. **マージャー戦略**:
   - `SubtourMerger`: シンプルな距離ベースのマージ
   - `ParentReferenceMerger`: 集団知識を活用したマージ
5. **カスタムコンポーネント**: 正しいインターフェースを実装すれば、任意のモジュールをプラグイン可能

## コンポーネントインターフェース

### SubtourMerger インターフェース

```cpp
class SampleSubtourMerger {
    void operator()(
        IntermediateIndividual& working_individual,
        const tsp::TSP& tsp,
        const ABCycles& applied_ab_cycles
        // 任意の追加パラメータ...
    );
};
```

### ABCycleFinder インターフェース

```cpp
class SampleABCycleFinder {
    std::vector<mpi::pooled_unique_ptr<ab_cycle_t>> operator()(
        size_t needs,
        const Individual& parent1,
        const Individual& parent2,
        std::mt19937& rng
        // 任意の追加パラメータ...
    );
    using completeness_category = complete_ABCycleFinder_tag;
};
```

## 応用例

- **EAX_tabu_Rand_ParentRef**: ランダムAB-サイクル選択と親ガイドマージの組み合わせ
- **適応的参照集団**: 多様性に基づいて参照親の個数を動的に調整
- **カスタムマージャー**: ドメイン特有のマージ戦略を実装
- **ハイブリッド手法**: 複数のマージャー戦略を組み合わせる

## 参考資料

- **API ドキュメント**: mpi-wiki/API-Reference.md
- **ParentReferenceMerger**: `src/libeaxlib/parent_reference_merger.hpp`
- **TabuABCycleFinder**: `src/libeaxlib/tabu_ab_cycle_finder.hpp`
- **EAX_tabu 定義**: `src/libeaxlib/eax_tabu.hpp`
- **カスタム個体クラス**: `src/sample_eax/sample_tabu_individual.hpp`
- **完全な実装**: `src/sample_eax/main.cpp`
