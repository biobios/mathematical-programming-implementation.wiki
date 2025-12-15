# eaxlib

## 概要

### EAX交叉関数

EAX交叉関数は以下の構成要素から成り立っています。

- EAXコア : 交差の流れを規定する主要部分
    - EAX_normal : 通常のEAX交叉
- ABサイクルファインダー : ABサイクルを見つけるためのモジュール
    - ABCycleFinder : 通常のABサイクルファインダー
    - TabuABCycleFinder : タブーエッジを含むABサイクルを除くABサイクルファインダー
- Eセットアセンブラー : Eセットを構築するモジュール
    - N_AB_e_set_assembler : N個のABサイクルからなるEセットを構築するアセンブラー
    - Rand_e_set_assembler : 各ABサイクルを1/2の確率で選択するアセンブラー
    - uniform_e_set_assembler : 個数を一様分布の乱数で決定し、その個数分だけランダムにABサイクルを選択するアセンブラー
- サブツアーマージャー : サブツアーをマージするモジュール
    - SubtourMerger : 通常のサブツアーマージャー

これらの構成要素を組み合わせることで、様々なEAX交叉関数を実装できます。

追加の引数を必要としないEAX交叉関数は、`doubly_linked_list_like`な親を2つ、生成する子供の数、問題を表す`TSP`インスタンス、および乱数生成器を引数として受け取ります。

そして、`std::vector<CrossoverDelta>`を返します。`CrossoverDelta`は、親1から子供を生成するためのエッジの追加と削除を表します。

### `doubly_linked_list_like`コンセプト

`doubly_linked_list_like`コンセプトは、以下のように定義されています。
```cpp
template <typename T>
concept doubly_linked_list_like = requires(T t) {
    { t[0][0] } -> std::convertible_to<size_t>;
    { t[0][1] } -> std::convertible_to<size_t>;
    { t.size() } -> std::convertible_to<size_t>;
};
```

このコンセプトを満たす型は、2次元配列のように振る舞い、各要素がノードのインデックスを表すことができます。`t[i][0]`はノードiの前のノードのインデックスを、`t[i][1]`はノードiの次のノードのインデックスを返します。また、`t.size()`はリストの長さを返します。

### CrossoverDeltaクラス

`CrossoverDelta`クラスは、EAX交叉によって生成される子供のエッジの追加と削除を表します。次のメソッドを用いて、個体に適用できます。

```cpp
template <doubly_linked_list_like T>
void CrossoverDelta::apply_to(T& individual) const;
```

### EセットアセンブラーおよびEセットアセンブラービルダー

Eセットアセンブラーは、ABサイクルの集合からEセットを構築するためのモジュールです。Eセットアセンブラービルダーは、Eセットアセンブラーのインスタンスを生成するためのビルダークラスです。

Eセットアセンブラーは、以下のメソッドを持つ必要があります。

```cpp
class SampleESetAssembler {
public:
    bool has_next() const;
    mpi::pooled_unique_ptr<std::vector<size_t>> next(std::mt19937& rng);
};
```
- `has_next()` : 次のEセットが存在するかどうかを返します。
- `next(std::mt19937& rng)` : 次のEセットを生成して返します。このときの戻り値は、Eセットを構成するABサイクルのインデックスのベクターです。

また、Eセットアセンブラービルダーは、以下のメソッドを持つ必要があります。

```cpp
class SampleESetAssemblerBuilder {
public:
    SampleESetAssemblerBuilder(ObjectPools& object_pools);

    template <doubly_linked_list_like Individual>
    SampleESetAssembler build(
        const std::vector<mpi::pooled_unique_ptr<ab_cycle_t>>& ab_cycles,
        const Individual& parent1,
        const Individual& parent2,
        size_t children_size,
        const tsp::TSP& tsp,
        std::mt19937& rng (, 任意の追加引数...));
    
    template <doubly_linked_list_like Individual>
    static size_t calc_AB_cycle_need(
        const Individual& parent1,
        const Individual& parent2,
        size_t children_size,
        const tsp::TSP& tsp,
        std::mt19937& rng (, 任意の追加引数...));
    
    template <typename CompletenessCategory>
    static constexpr bool is_available(CompletenessCategory);
    
};

```

- `build(...)` : 指定された親個体とABサイクルからEセットアセンブラーのインスタンスを生成します。
- `calc_AB_cycle_need(...)` : Eセットを構築するために必要なABサイクルの数を計算します。ABサイクルファインダーは、これより多いABサイクルを生成する必要はありません。
- `is_available(CompletenessCategory)` : 指定された完全性カテゴリに対して、このEセットアセンブラーが利用可能かどうかを判定します。
    - `CompletenessCategory`は、`complete_ABCycleFinder_tag`(すべての有効ABサイクルを見つけることができる)または`incomplete_ABCycleFinder_tag`(有効ABサイクルをすべて見つけるとは限らない)のいずれかのインスタンスです。

### ABサイクルファインダー

ABサイクルファインダーは、2つの親個体からABサイクルを見つけるためのモジュールです。ABサイクルファインダーは、以下のメソッドを持つ必要があります。

```cpp
class SampleABCycleFinder {
public:
    SampleABCycleFinder(ObjectPools& object_pools);

    template <doubly_linked_list_like Individual>
    std::vector<mpi::pooled_unique_ptr<ab_cycle_t>> operator()(
        size_t needs,
        const Individual& parent1,
        const Individual& parent2,
        std::mt19937& rng (, 任意の追加引数...)
    );

    using completeness_category = complete_ABCycleFinder_tag /* または incomplete_ABCycleFinder_tag */;
};

```

- `operator()(...)` : 指定された親個体からABサイクルを見つけて返します。`needs`は必要なABサイクルの数を示します。ABサイクルファインダーは、`needs`個より多くのABサイクルを見つける必要はありません。
- `completeness_category` : このABサイクルファインダーの完全性カテゴリを示します。`complete_ABCycleFinder_tag`または`incomplete_ABCycleFinder_tag`のいずれかを指定します。
    - `complete_ABCycleFinder_tag` : 十分大きな`needs`が与えられた場合、すべての有効なABサイクルを見つけることができることを示します。
    - `incomplete_ABCycleFinder_tag` : すべての有効なABサイクルを見つけるとは限らないことを示します。

### サブツアーマージャー

サブツアーマージャーは、Eセットを適用した後に生成されるサブツアーを1つのツアーにマージするためのモジュールです。サブツアーマージャーは、以下のメソッドを持つ必要があります。

```cpp
class SampleSubtourMerger {
public:
    SampleSubtourMerger(ObjectPools& object_pools);

    template <std::ranges::range ABCycles>
        requires std::convertible_to<std::ranges::range_value_t<ABCycles>, const ab_cycle_t&>
    void operator()(
        IntermediateIndividual& working_individual,
        const tsp::TSP& tsp,
        const ABCycles& applied_ab_cycles (, 任意の追加引数...)
    );
}
```

- `operator()(...)` : `applied_ab_cycles`がすでに適用された`working_individual`を1つのツアーにマージします。

### EAXコア

EAXコアは、EAX交叉の主要な流れを規定するモジュールです。EAXコアは、以下のような定義を持ちます。

```cpp

template <typename ESetAssemblerBuilder, typename ABCycleFinder, typename SubtourMerger>
    requires (ESetAssemblerBuilder::is_available(typename ABCycleFinder::completeness_category{}) )
class SampleEAXCore {
public:
    SampleEAXCore(ObjectPools& object_pools);

    template <doubly_linked_list_like Individual, typename BuilderArgsTuple = std::tuple<>, typename MergerArgsTuple = std::tuple<>, typename FinderArgsTuple = std::tuple<>>
    std::vector<CrossoverDelta> operator()(
        const Individual& parent1,
        const Individual& parent2,
        size_t children_size,
        const tsp::TSP& tsp,
        std::mt19937& rng,
        BuilderArgsTuple&& builder_args = {},
        MergerArgsTuple&& merger_args = {},
        FinderArgsTuple&& finder_args = {}
    );
};

```

- `operator()(...)` : 指定された親個体から子供を生成します。`BuilderArgsTuple`、`MergerArgsTuple`、および`FinderArgsTuple`は、それぞれEセットアセンブラービルダー、サブツアーマージャー、およびABサイクルファインダーに渡される追加の引数を含むタプルです。

## 定義済みのEAX交叉関数

### EAX_N_AB

```cpp
using EAX_N_AB = EAX_normal<N_AB_e_set_assembler_builder, ABCycleFinder, SubtourMerger>;
```

EAX_N_ABは、N個のABサイクルからなるEセットを使用するEAX交叉関数です。

使用例
```cpp
EAX_N_AB eax_n_ab(object_pools);

auto children_deltas = eax_n_ab(
    parent1,
    parent2,
    children_size,
    tsp,
    rng,
    std::make_tuple(N) // N個のABサイクルを使用
);
```

### EAX_Rand

```cpp
using EAX_Rand = EAX_normal<Rand_e_set_assembler_builder, ABCycleFinder, SubtourMerger>;
```

EAX_Randは、各ABサイクルを1/2の確率で選択するEセットを使用するEAX交叉関数です。

使用例
```cpp
EAX_Rand eax_rand(object_pools);

auto children_deltas = eax_rand(
    parent1,
    parent2,
    children_size,
    tsp,
    rng
);
```

### EAX_Uniform

```cpp
using EAX_UNIFORM = EAX_normal<uniform_e_set_assembler_builder, ABCycleFinder, SubtourMerger>;
```

EAX_Uniformは、個数を一様分布の乱数で決定し、その個数分だけランダムにABサイクルを選択するEセットを使用するEAX交叉関数です。

使用例
```cpp
EAX_Uniform eax_uniform(object_pools);
auto children_deltas = eax_uniform(
    parent1,
    parent2,
    children_size,
    tsp,
    rng
);
```

つぎのようにすることでEAX_half_uniformも利用できます。

```cpp
EAX_Uniform eax_uniform(object_pools);
auto children_deltas = eax_uniform(
    parent1,
    parent2,
    children_size,
    tsp,
    rng,
    std::make_tuple(0.5) // 一様分布の範囲
);
```

### EAX_tabu

```cpp
template <typename ESetAssemblerBuilder, typename SubtourMerger = SubtourMerger>
using EAX_tabu = EAX_normal<ESetAssemblerBuilder, TabuABCycleFinder, SubtourMerger>;

using EAX_tabu_Rand = EAX_tabu<Rand_e_set_assembler_builder>;
using EAX_tabu_N_AB = EAX_tabu<N_AB_e_set_assembler_builder>;
using EAX_tabu_Uniform = EAX_tabu<uniform_e_set_assembler_builder>;
```

EAX_tabuは、タブーエッジを含むABサイクルを除くABサイクルファインダーを使用するEAX交叉関数です。

使用例
```cpp
EAX_tabu_N_AB eax_tabu_n_ab(object_pools);
auto children_deltas = eax_tabu_n_ab(
    parent1,
    parent2,
    children_size,
    tsp,
    rng,
    std::make_tuple(N), // N個のABサイクルを使用
    std::forward_as_tuple(tabu_edges) // タブーエッジ
);
```

`std::forward_as_tuple`を用いることで、参照渡しが可能です。