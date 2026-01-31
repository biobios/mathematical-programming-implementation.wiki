# 第5章：EAXライブラリコンポーネントの合成

## 本章の目的

- eaxlibの**コンポーネント指向設計**を理解する
- `EAX_tabu` と `ParentReferenceMerger` を組み合わせた高度なEAX変種を実装する
- タブーサーチを活用した局所最適の脱出方法を学ぶ
- カスタム個体クラスによる状態管理の方法を学ぶ

## EAXアーキテクチャとコンポーネント合成

### EAXの基本構造

EAXは3つの独立したモジュールから構成されています：

```text
EAX = ESetAssemblerBuilder + ABCycleFinder + SubtourMerger
```

異なるEAX変種は、これらのモジュールを組み合わせることで作成されます。以下は主な変種の例です：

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

実装したアルゴリズムは以下の成績を達成します：
- **第300世代**: 距離 = 27,758
- **第400世代**: 距離 = 27,701
- **第500世代以降**: 距離 = 27,693（安定、最適に接近）
- **att532.tspの最適解**: 27,686

`ParentReferenceMerger` は、サブツアーマージ判定に集団知識を組み込むことで、一貫して最適に近い解を提供します。

## コードの解説

### 1. 型レベルのコンポーネント合成

EAX変種は型レベルでコンポーネントを合成して作成します：

```cpp
using EAX_tabu_N_AB_with_ParentRef = 
    eax::EAX_tabu<eax::N_AB_e_set_assembler_builder, eax::ParentReferenceMerger>;
```

`EAX_tabu` は `SubtourMerger` をカスタマイズ可能なテンプレートです。`ParentReferenceMerger` を渡すことで、デフォルトの `SubtourMerger` を置き換えます。

### 2. 引数の順序と役割

交叉関数を呼び出す際の引数順序は重要です：

```cpp
auto children = eax_tabu_n_ab(
    parent1, parent2,
    30,                                      // 子の数
    tsp, rng,
    std::make_tuple(5),                      // BuilderArgsTuple: N=5
    std::forward_as_tuple(reference_parents), // MergerArgsTuple: 参照親
    std::forward_as_tuple(tabu_edges)        // FinderArgsTuple: タブーエッジ
);
```

- **BuilderArgsTuple** (1番目): `N_AB_e_set_assembler_builder` の N 値
- **MergerArgsTuple** (2番目): `ParentReferenceMerger` の参照親
- **FinderArgsTuple** (3番目): `TabuABCycleFinder` のタブーエッジリスト

### 3. 参照パラメータの効率的な渡し方

`std::forward_as_tuple()` を使うことで、効率的な const 参照を実現します。
これにより、コストの高いコピーを回避できます。

### 4. マージャー戦略の違い

- **`SubtourMerger`**: シンプルな距離ベースのマージ
- **`ParentReferenceMerger`**: 集団知識を活用したマージ（より高度）

### 5. カスタムコンポーネントの実装

正しいインターフェースを実装すれば、任意のモジュールをプラグイン可能です。

## 上級者向け：コンポーネントインターフェース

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

独自のコンポーネントを実装する場合は、これらのインターフェースに従ってください。

## 確認ポイント

- [ ] `EAX_tabu` のテンプレートパラメータを理解している
- [ ] `ParentReferenceMerger` と `SubtourMerger` の違いを理解している
- [ ] タブーエッジの管理方法を理解している
- [ ] 引数の順序（BuilderArgsTuple → MergerArgsTuple → FinderArgsTuple）を理解している
- [ ] `std::forward_as_tuple` の役割を理解している

## よくある問題

### コンパイルエラー: テンプレート引数が合わない

`EAX_tabu` のテンプレートパラメータの順序を確認してください。第1引数が `ESetAssemblerBuilder`、第2引数が `SubtourMerger` です。

### 実行時エラー: 参照親のインデックスが範囲外

参照親を選択する際のインデックス計算を確認してください。集団サイズを超えないように `%` 演算子を使います。

### 解が改善されない

- タブーリストのサイズを調整してみる
- 参照親の個数を変えてみる
- N（AB-サイクルの個数）を調整してみる

## 次のステップ

本章で、eaxlibのコンポーネント指向設計を活用して、高度なEAX変種を実装する方法を学びました。

ここまでのチュートリアルで、基本的なTSPソルバから始めて、エントロピー選択やタブーサーチなど、
最先端の技術を組み込んだソルバまで実装できるようになりました。

さらに探求したい場合：
- 異なるコンポーネントの組み合わせを試す
- カスタムマージャーやファインダーを実装する
- より大きなTSPインスタンスで性能を評価する

## 参考資料

- **API ドキュメント**: [API-Reference.md](API-Reference.md)
- **ParentReferenceMerger**: `src/libeaxlib/parent_reference_merger.hpp`
- **TabuABCycleFinder**: `src/libeaxlib/tabu_ab_cycle_finder.hpp`
- **EAX_tabu 定義**: `src/libeaxlib/eax_tabu.hpp`
- **カスタム個体クラス**: `src/sample_eax/sample_tabu_individual.hpp`
- **完全な実装**: `src/sample_eax/main.cpp`

---

[← 前の章へ](TSP-GA-Tutorial-04-Entropy-Selection.md) | [目次に戻る](TSP-GA-Tutorial-Plot.md)
