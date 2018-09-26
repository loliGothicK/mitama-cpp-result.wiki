# Documents for Library `Result<T, E>`

正常値と異常値のどちらかの状態を取りうるエラーハンドリング専用の直和型.

## Motivation

C++の持つエラーハンドリングの機能に問題がある.

手軽に正常値と異常値を両方扱える型が必要である.

問題点を確認するため、各言語のエラーハンドリングの典型的なパターンを見てみる.


### 言語ごとのエラーハンドリングと最近の動向

言語ごとのよく見られるエラーの扱いかた。
主に標準ライブラリなどのエラーの扱いを調べている。


| Lang    | 例外    | 多値返却 | Null許容型 | 代数的データ型 | パターンマッチ |
| ------- | ------- | -------- | ---------- | -------------- | -------------- |
| C++     | Yes     | Yes      | Yes        | No             | No             |
| Java    | Yes     | No       | Yes        | No             | No             |
| Go      | No      | Yes      | Yes        | No             | Partial        |
| Rust    | Partial | No       | Yes        | Yes            | Yes            |
| Haskell | Yes     | No       | Yes        | Yes            | Yes            |
| Scala   | Yes     | Yes      | Yes        | Yes            | Yes            |

最近の言語になると、代数的データ型とパターンマッチによるハンドリングができるものが多い。



### 伝統的なアプローチ

伝統的なC言語のアプローチではエラー値を戻り値とし、
返り値を引数として書き換える.

（C言語にはboolがないのでint型を返すことが多いが、C++にはboolがある.
また、C言語に参照はないがC++には参照がある.）


```cpp
bool f(int &a/* return value */){
  /// implementation
  if(...)
    return false; // error
  else
    return true;
}

int a;
if(!f(a)) {
  // error handling ...
}

```

この方法は戻り値を受け取るため予め変数を用意しなければならず、
また副作用により変数を書き換えるためコードの見通しが悪くなる.

### 例外というアプローチ

C++には例外という機能がある.

```cpp
int f(){
  /// implementation
  if(...)
    throw std::runtime_error("error");
  else
    return 42;
}

try {
  int v = f();
}
catch (std::runtime_error const& e) {
  // error handling ...
}

```

例外の問題は、例外テーブルによりランタイムにオーバーヘッドが大きいことがある.

例外はキャッチに失敗するとterminate()を呼びプログラムを終了させる.

プログラムの進行が不可能なエラーを扱うには最適であるが、
ちょっとした計算の失敗やファイルの読み込みの失敗などの
巻き戻しが可能なエラーを扱うにはオーバーヘッドが少々気になる.

これと同様のアプローチは多くの言語が採用している。
特にオブジェクト指向言語。

C++、Java、C#、Pythonなどは例外を主なエラーハンドリング機能として備えている。


### 多値返却というアプローチ

Goは例外を備えていない。

Goは関数が複数の戻り値を返すことができるため、2つめの戻り値でerror型を返すようになっている.


```go
func f(first string, family string) (string, error) {
    if (first == "") || (family == "" ) {
        return nil, errors.New("error: empty name")
    }
    return strings.ToUpper(first) + strings.toLower(family)), nil
}

if name, err := f("", "Joi"); err {
  /// error handling
}

```

C++17では同じようなことができる.


```cpp
auto f(int a){
  using std::literals::string_literals;
  if(a < 0)
    return std::tuple{ 0, false };
  else
    return std::tuple{ 1, true };
}

if (auto [value, err] = f(); !err) {
  // error handling ...
}
else {
  // ok
  // ...
}
```

tuple likeな機能を有している言語でこのアプローチを採用することができる。

しかし、この方法はエラー値を無視して捨てることができるので、これ一本でエラーハンドリングを行うのはいいアイデアとは言えないだろう.

実際、Go2のドラフトで修正案が出ている.

C++の標準ライブラリも例外を使うまでもないという場合において、このアプローチを用いる。
例えば、mapのemplaceは挿入位置のイテレータと挿入に成功したかを表すbool値のpairを返り値としている。



### 無効値を表す特別な型（Null許容型）というアプローチ

Nullという状態を許容し、エラーを表すという方法。

非Null許容型とNull許容型を区別できる機能や、Optionalによる。

C#、Kotlin、SwiftなどはNull許容型を使う。
C++、Java、RustなどはOptionalを使う。

HaskellはMaybeを使う。
Haskellはこの後の代数的データ型で解説する。

このアプローチの良いところは、成功と失敗を一つの変数（型）で表すことができるということだ。

このアプローチの欠点はエラーということしかわからず、エラー原因が全くわからずデバッグが困難ということである。

### 代数的データ型というアプローチ

C++のbool型で成功と失敗を表したとき、int型がboolに変換できてしまう。

エラーと関係ないint値を返却してもboolに変換されてコンパイルが通ってしまい、おかしな動きをするという事故を起こす可能性がある。

Haskellでは`Bool`は**代数的データ型**である。

```haskell
data Bool = True | False
```


BoolはTrueかFalse以外の値を取り得ない。

代数的データ型は事故を型レベルで防ぐ。

Haskellにおける無効値を表すMaybeも代数的データ型である。

```haskell
data Maybe a = Nothing | Just a
```


多くの言語でenum（列挙型）と呼ばれる機能でなんだかんだ頑張れば実現可能。


ところで、Rustではenumは代数的データ型である.


```rust

enum V {
   A,
   B,
}

```

のようにするとVは、AかBの型を取りうる代数的データ型型になる.


Resultの定義を見てみよう.

```rust

enum Result<T, E> {
   Ok(T),
   Err(E),
}

```

これはジェネリクスであり、`Ok(T)`, `Err(E)`はコンストラクタである.

`Result<T, E>`は`Ok(T)`か`Err(E)`のどちらかの状態を持つ.

Resultを受け取り値を取り出すには`unwrap`を呼び出す必要がある.

Errの状態のResultでunwrapを呼び出すとpanic（例外のようなもの）になる。

異常値と正常値を統合的に扱えている.
値を取り出して使うしかないため、エラー状態を無視してエラー値を捨てることはできない.

実行時オーバーヘッドは少なく、プログラムの巻き戻しやエラーメッセージの運搬に気軽に使うことができる.

`map`, `map_err`, `and_then`, `or_else`などの便利な関数群もある.

正常値を持つ状態と異常値を持つ状態をシームレスに扱える、かつエラーメッセージも運搬できる。

このアプローチを採用したい.



## Result<T, E> for C++

実用に耐えるように直和型としての機能を実装したものになっている.

## Basic Usage

単純なif文を置き換えるような使い方が考えられる.

Resultの良いところは、
どの時点でエラーになったかをメッセージ含めることができることである.

これにより、バグの追跡が容易になるし、エラーメッセージも親切になる.

```cpp
  auto even = [](uint32_t u) -> Result<uint32_t, std::string> {
    if (u % 2 == 0)
      return Ok(u); // implicit convert to Result<uint32_t, std::string>
    else
      return Err("odd"s); // implicit convert to Result<uint32_t, std::string>
  };

  auto func = [](auto u) -> Result<uint32_t, std::string> {
    if(u%3==0) return Ok(1u); // implicit convert to Result<uint32_t, std::string>
  else
    return Err("error"s); // implicit convert to Result<uint32_t, std::string>
  };


  auto res = even(2)
      .and_then(func) // if even(2) is ok, and then call func ( returns Err );

  if (res.is_err()) {
    std::string mesasge = res.unwrap_err(); // get error message
  }
  uint32_t value = res.unwrap(); // get result value

  // ...
```

## Features

### `Ok<T>`

Resultに変換して使うことを想定しており、Okのまま操作されるようにはできていない.

#### Definition

`[[nodiscard]]`属性がつけられているためOkの戻り値を無視することはできない.

```cpp
template <class T>
class [[nodiscard]] Ok ;
```

#### Constructors

```cpp
Ok::Ok()                                                // (1)

Ok::Ok(Ok const& rhs) noexcept                          // (2)

Ok::Ok(Ok && rhs) noexcept                              // (3)

template < class U >
EXPLICIT Ok::Ok(U&& rhs) NOEXCEPT                       // (4)

template < class U >
EXPLICIT Ok::Ok(Ok<U> const& rhs) NOEXCEPT              // (5)

template < class U >
EXPLICIT Ok::Ok(Ok<U>&& rhs) NOEXCEPT                   // (6)

template < class... Args >
explicit Ok::Ok(std::inplace_t, Args&&... args)         // (7)
```

##### Summary

(1) デフォルト値でOkを構築する
(2) 他のOkオブジェクトからOkをコピー構築する
(3) 他のOkオブジェクトからOkをムーブ構築する
(4) UからTを構築して`Ok<T>`のメンバを初期化し、Okを構築する
(5) `Ok<U>`のオブジェクトから`Ok<T>`をコピー構築する
(6) `Ok<U>`のオブジェクトから`Ok<T>`をムーブ構築する
(7) `args...`をTのコンストラクタに完全転送して直接構築する


##### Requiers

以下の条件を満たさない関数の呼び出し呼び出しはill-formedになる。

(1) Tがデフォルト構築可能であること
(2) Tがコピー構築可能であること
(3) Tがムーブ構築可能であること
(4) Uが`Ok<T>`でなく, `T(rhs)`が有効な式であること
(5) `T(rhs)`が有効な式であること
(6) TがUからムーブ構築可能であること



##### Remarks

- (4), (5), (6) : TからUに変換できない場合 **explicit** 指定される

- (4), (5), (6) : UからTを無例外保証付きでコンストラクトできる場合 **noexcept** 指定される

#### deduction guide

```cpp
template <class T>
Ok(T &&)->Ok<std::decay_t<E>>;
```

#### member functions

##### is_ok

常にture_typeを返す.

```cpp
  constexpr std::true_type is_ok() const noexcept { return {}; }
```


##### is_err

常にfalse_typeを返す.

```cpp
  constexpr std::false_type is_err() const noexcept { return {}; }
```

##### and_then

T型を引数にとる関数`op`を適用して`Result`を返す.


```cpp
  template <class Op>
  constexpr auto and_then(Op & op)
      ->std::enable_if_t<is_result_v<std::invoke_result_t<Op, T>>,
                         std::invoke_result_t<Op, T>>
  {
    return op(this->x);
  }
```

**requires**

`op`が型Tを引数にして呼び出し可能であり, `Result<T, _>`を返すこと(`_`は何でもいいというだけの意味)。

##### or_else

エラーではないのでそのまま自身を返す.

```cpp
  template <class Op>
  constexpr auto or_else(Op &&)
  {
    return *this;
  }
```

#### Remarks


`Ok<T>`は型`T`を正常値に持つ任意のResult型に暗黙に変換できる.
`Ok<T>`のままでできることは

- is_ok
- is_err
- and_then
- or_else

だけである.

これは、エラー型の情報がないためにResultとして振る舞えないためである.



### `Err<E>`

Resultに変換して使うことを想定しており、Errのまま操作されるようにはできていない.

#### Definition

`[[nodiscard]]`属性がつけられているためErrの戻り値を無視することはできない.

```cpp
template <class E>
class [[nodiscard]] Err ;
```

#### Constructors

```cpp
Err::Err()                                                // (1)

Err::Err(Err const& rhs) noexcept                         // (2)

Err::Err(Err && rhs) noexcept                             // (3)

template < class U >
EXPLICIT Err::Err(U&& rhs) NOEXCEPT                       // (4)

template < class U >
EXPLICIT Err::Err(Err<U> const& rhs) NOEXCEPT             // (5)

template < class U >
EXPLICIT Err::Err(Err<U>&& rhs) NOEXCEPT                  // (6)

template < class... Args >
explicit Err::Err(std::inplace_t, Args&&... args)         // (7)

```

##### Summary

(1) デフォルト値でErrを構築する
(2) 他のErrオブジェクトからErrをコピー構築する
(3) 他のErrオブジェクトからErrをムーブ構築する
(4) UからEを構築して`Err<E>`のメンバを初期化し、Errを構築する
(5) `Err<U>`のオブジェクトから`Err<E>`をコピー構築する
(6) `Err<U>`のオブジェクトから`Err<E>`をムーブ構築する
(7) `args...`をEのコンストラクタに完全転送して直接構築する


##### Requiers

以下の条件を満たさない関数の呼び出し呼び出しはill-formedになる。

(1) Eがデフォルト構築可能であること
(2) Eがコピー構築可能であること
(3) Eがムーブ構築可能であること
(4) Uが`Err<E>`でなく, `T(rhs)`が有効な式であること
(5) `E(rhs)`が有効な式であること
(6) EがUからムーブ構築可能であること

##### Remarks

- (4), (5), (6) : EからUに変換できない場合 **explicit** 指定される

- (4), (5), (6) : UからEを無例外保証付きでコンストラクトできる場合 **noexcept** 指定される


#### deduction guide

```cpp
template <class E>
Err(E &&)->Err<std::decay_t<E>>;
```



#### member functions

##### is_ok

常にfalse_typeを返す.

```cpp
  constexpr std::false_type is_err() const noexcept { return {}; }
```


##### is_err

常にtrue_typeを返す.

```cpp
  constexpr std::true_type is_err() const noexcept { return {}; }
```

##### and_then

有効値ではないのでそのまま自身を返す.

```cpp
  template <class Op>
  constexpr auto and_then(Op &&)
  {
    return *this;
  }
```

##### or_else

エラーではないのでそのまま自身を返す.

```cpp
  template <class Op>
  constexpr auto or_else(Op && op)
      ->std::enable_if_t<is_result_v<std::invoke_result_t<Op, E>>,
                         std::invoke_result_t<Op, E>>
  {
    return std::forward<Op>(op)(this->x);
  }
```

**requires**

`op`が型Eを引数にして呼び出し可能であり, `Result<_, E>`を返すこと(`_`は何でもいいというだけの意味)。

#### Remarks

`Err<E>`は型`T`を正常値に持つ任意のResult型に暗黙に変換できる.
`Err<E>`のままでできることは

- is_ok
- is_err
- and_then
- or_else

だけである.


### `class Result<T,E>`

`Result<T,E>`は内部で`optional`として値を管理する.
このため、T,Eはdestructibleでなくてはならない。

`ok()`, `err()` で optionalを得ることができる.

#### constructors

```cpp
  Result::Result() = delete;                                  // (1)

  Result::Result(Result const&);                              // (2)

  Result::Result(Result&&);                                   // (3)

  template <class U>
  EXPLICIT Result::Result(Ok<U> const &ok);                   // (4)

  template <class U
  EXPLICIT Result::Result(Ok<U> && ok);                       // (5)

  template <class U>
  EXPLICIT Result::Result(Err<U> const &err);                 // (6)

  template <class U>
  EXPLICIT Result::Result(Err<U> && err);                     // (7)

  template <class... Args>
  explicit Result::Result(in_place_ok_t, Args&&... args);     // (8)

  template <class... Args>
  explicit Result::Result(in_place_err_t, Args&& ... args);   // (9)
```

##### Summary

(1) explicitly deleted. 正常値も無効値も持たないReusltを構築することはできない
(2) 他のResultオブジェクトからResultをコピー構築する
(3) 他のResultオブジェクトからResultをムーブ構築する
(4) 正常値をコピーし、Resultを構築する
(5) 正常値をムーブし、Resultを構築する
(6) 異常値をコピーし、Resultを構築する
(7) 異常値をムーブし、Resultを構築する
(8) `args...`をTのコンストラクタに完全転送して正常値として直接構築する
(9) `args...`をTのコンストラクタに完全転送して異常値として直接構築する


##### Remarks

(2)
    - `T`,`E`の両方がcopy constructibleでなければdeleted定義される
    - `T`,`E`のコンストラクタが任意の例外を投げる可能性がある


(3)
    - `T`,`E`の両方がmove constructibleでなければdeleted定義される
    - `T`,`E`のコンストラクタが任意の例外を投げる可能性がある
    - `T`,`E`の両方がnothrow move constructibleならnoexcept指定される


(4)
    - `T`のコンストラクタが任意の例外を投げる可能性がある
    - `T`がUから構築可能でないならこの関数はオーバーロードの候補から外される
    - Uが`T`に変換可能でない場合explicit指定される


(5)
    - `T`のコンストラクタが任意の例外を投げる可能性がある
    - `T`がUから構築可能でないならこの関数はオーバーロードの候補から外される
    - Uが`T`に変換可能でない場合explicit指定される


(6)
    - `E`のコンストラクタが任意の例外を投げる可能性がある
    - `E`がUから構築可能でないならこの関数はオーバーロードの候補から外される
    - Uが`E`に変換可能でない場合explicit指定される


(7)
    - `E`のコンストラクタが任意の例外を投げる可能性がある
    - `E`がUから構築可能でないならこの関数はオーバーロードの候補から外される
    - Uが`E`に変換可能でない場合explicit指定される


(8)
    - `T`のコンストラクタが任意の例外を投げる可能性がある
    - `T`が`Args...`から構築可能でないならこの関数はオーバーロードの候補から外される


(9)
    - `E`のコンストラクタが任意の例外を投げる可能性がある
    - `E`が`Args...`から構築可能でないならこの関数はオーバーロードの候補から外される

#### member functions


##### is_ok

**definition**

```cpp
  constexpr bool is_ok() const noexcept { return ok_.has_value(); }
```

**summary**

正常値を持つ場合に`true`を返す.

**example**


```cpp
  Result<uint32_t, std::string> x = Ok(-3);
  assert_eq(x.is_ok(), true);

  Result<uint32_t, std::string> y = Err("Some error message");
  assert_eq(y.is_ok(), false);
```

##### is_err

**definition**

```cpp
  constexpr bool is_err() const noexcept { return !ok_.has_value(); }
```

**summary**

異常値を持つ場合に`true`を返す.

**example**


```cpp
  Result<uint32_t, std::string> x = Ok(-3);
  assert_eq(x.is_err(), false);

  Result<uint32_t, std::string> y = Err("Some error message");
  assert_eq(y.is_err(), true);
```

##### ok

**definition**

```cpp
  constexpr std::optional<T> const &ok() const noexcept { return ok_; }
  constexpr std::optional<T> &ok() noexcept { return ok_; }
```

**summary**

`optional<T>`として正常値を直接得る.
正常値を保持していない場合は無効状態のoptionalが返却される.


**example**

```cpp
  Result<uint32_t, std::string> x = Ok(2);
  assert_eq(x.err(), None);

  Result<int, std::string> y = Err("Nothing here");
  assert_eq(y.err(), Some("Nothing here"));
```

##### err

**definition**

```cpp
  constexpr std::optional<E> const &err() const noexcept { return err_; }
  constexpr std::optional<E> &err() noexcept { return err_; }
```

**summary**

`optional<E>`として異常値を直接得る.
異常値を保持していない場合は無効状態のoptionalが返却される.


```cpp
  Result<uint32_t, std::string> x = Ok(2);
  assert_eq(x.err(), None);

  Result<uint32_t, std::string> y = Err("Nothing here");
  assert_eq(y.err(), Some("Nothing here"));
```

##### map

**definition**

```cpp
  template <class O>
  constexpr auto map(O && op)
      ->std::enable_if_t<std::is_invocable_v<O, T>,
                         Result<std::invoke_result_t<O, T>, E>>
      noexcept(noexcept(std::forward<O>(op)(ok_.value())))
  {
    using result_type = Result<std::invoke_result_t<O, T>, E>;
    return this->is_ok()
               ? static_cast<result_type>(Ok{std::forward<O>(op)(ok_.value())})
               : static_cast<result_type>(Err{err_.value()});
  }
```

**summary**

mapは`Result<T, E>` から `Result<U, E>`への写像である.

正常値を持つ場合に、`op(this->unwrap())`を返す.

異常値の場合は異常値をそのまま返す.

**requires**

`op(this->unwrap())`が有効な式で, かつ`Result<_, E>`を返すこと.

**example**

```cpp
  auto split(std::string s, std::string re) {
      return [r = std::regex{re}, &s]{ return std::vector<std::string>{
        std::sregex_token_iterator{s.begin(), s.end(), r, -1},
        std::sregex_token_iterator{}};}();
  }

  template <class T>
  auto parse = [](str s) -> rust_std::Result<T, std::string> {
    using namespace rust_std;
    try {
      if constexpr (std::is_same_v<T, int>)
        return Ok{std::stoi(s)};
      else if constexpr (std::is_same_v<T, long>)
        return Ok{std::stol(s)};
      else if constexpr (std::is_same_v<T, unsigned long>)
        return Ok{std::stoul(s)};
      else if constexpr (std::is_same_v<T, long long>)
        return Ok{std::stoll(s)};
      else if constexpr (std::is_same_v<T, unsigned long long>)
        return Ok{std::stoull(s)};
      else if constexpr (std::is_same_v<T, float>)
        return Ok{std::stof(s)};
      else if constexpr (std::is_same_v<T, double>)
        return Ok{std::stod(s)};
      else if constexpr (std::is_same_v<T, long double>)
        return Ok{std::stold(s)};
      else
        static_assert(mitama::always_false_v<T>);
    } catch (std::invalid_argument const &e) {
      return Err{e.what()};
    }
  };

  for (auto num : split("1,3,5,7", ",")) {
    if (auto res = parse<int>(num).map(_1 * 2); res.is_ok()) {
      assert(res.ok().value() % 2 == 0);
    }
  }
```

##### map_err

**definition**

```cpp
  template <class O>
  constexpr auto map_err(O && op)
      -> std::enable_if_t<std::is_invocable_v<O, E>,
                          Result<T, std::invoke_result_t<O, E>>>
  {
    using result_type = Result<T, std::invoke_result_t<O, E>>;
    return this->is_err() ? static_cast<result_type>(Err{std::forward<O>(op)(err_.value())})
                          : static_cast<result_type>(Ok{ok_.value()});
  }
```

**summary**

map_errは`Result<T, E>` から `Result<T, F>`への写像である.

異常値を持つ場合に、`op(this->unwrap_err())`を返す.

正常値を持つ場合は正常値をそのまま返す.

**example**

```cpp
  auto stringify = [](uint32_t x) -> std::string {
    return "error code: "s + std::to_string(x);
  };

  Result<uint32_t, uint32_t> x = Ok(2);
  assert_eq(x.map_err(stringify), Ok(2u));

  Result<uint32_t, uint32_t> y = Err(13);
  assert_eq(y.map_err(stringify), Err("error code: 13"s));
```

##### operator&

**definition**

```cpp
  template <class U>
  constexpr auto operator&&(Result<U, E> const &res) const-> Result<U, E>
  {
    using result_type = Result<U, E>;
    return this->is_err()
               ? static_cast<result_type>(Err{err_.value()})
               : res.is_err() ? static_cast<result_type>(Err{res.unwrap_err()})
                              : static_cast<result_type>(Ok{res.unwrap()});
  }
```

**summary**

呼び出し元のResultが正常値ならresを返す, そうでないなら呼び出し元のコピーを返す.


**example**

```cpp
  {
    Result<uint32_t, std::string> x = Ok(2);
    Result<std::string, std::string> y = Err("late error");
    assert_eq(x && y, Err("late error"s));
  }
  {
    Result<uint32_t, std::string> x = Err("early error");
    Result<std::string, std::string> y = Ok("foo");
    assert_eq(x && y, Err("early error"s));
  }
  {
    Result<uint32_t, std::string> x = Err("not a 2");
    Result<std::string, std::string> y = Err("late error");
    assert_eq(x && y, Err("not a 2"s));
  }
  {
    Result<uint32_t, std::string> x = Ok(2);
    Result<std::string, std::string> y = Ok("different result type");
    assert_eq(x && y, Ok("different result type"s));
  }
```

##### and_then


**definition**


```cpp
  template <class O>
  constexpr auto and_then(O && op)
      -> std::enable_if_t<is_result_v<std::invoke_result_t<O, T>>,
                          std::invoke_result_t<O, T>>
  {
    using result_type = std::invoke_result_t<O, T>;
    return this->is_ok() ? std::forward<O>(op)(ok_.value())
                         : static_cast<result_type>(Err{typename result_type::err_type(err_.value())});
  }
```

**summary**

Resultが正常値ならopを呼び, 異常値ならコピーを返す.

**example**

```cpp
  auto sq = [](uint32_t x) -> Result<uint32_t, uint32_t> { return Ok(x * x); };
  auto err = [](uint32_t x) -> Result<uint32_t, uint32_t> { return Err(x); };

  assert_eq(Ok(2u).and_then(sq).and_then(sq), Ok(16u));
  assert_eq(Ok(2u).and_then(sq).and_then(err), Err(4u));
  assert_eq(Ok(2u).and_then(err).and_then(sq), Err(2u));
  assert_eq(Err(3u).and_then(sq).and_then(sq), Err(3u));
```


##### operator||

**definition**

```cpp
  template <class F>
  constexpr auto operator||(Result<T, F> const &res) const -> Result<T, F>
  {
    using result_type = Result<T, F>;
    return this->is_ok()
               ? static_cast<result_type>(Ok{ok_.value()})
               : res.is_ok() ? static_cast<result_type>(Ok{res.unwrap()})
                             : static_cast<result_type>(Err{res.unwrap_err()});
  }
```


**summary**

ResultがErrならresのコピーを返す, そうでないならResultのコピーを返す.

オペランドは正格評価されるため、第2オペランドで関数の評価自体を遅延評価したい場合はor_elseを使うことをおすすめする。

```cpp
  {
    Result<uint32_t, std::string> x = Ok(2);
    Result<uint32_t, std::string> y = Err("late error"s);
    assert_eq(x || y, Ok(2));
  }
  {
    Result<uint32_t, std::string> x = Err("early error"s);
    Result<uint32_t, std::string> y = Ok(2);
    assert_eq(x || y, Ok(2));
  }
  {
    Result<uint32_t, std::string> x = Err("not a 2"s);
    Result<uint32_t, std::string> y = Err("late error"s);
    assert_eq(x || y, Err("late error"s));
  }
  {
    Result<uint32_t, std::string> x = Ok(2);
    Result<uint32_t, std::string> y = Ok(100);
    assert_eq(x || y, Ok(2));
  }
```

##### or_else


**definition**

```cpp
  template <class O>
  constexpr auto or_else(O && op)
      -> std::enable_if_t<is_result_v<std::invoke_result_t<O, T>>,
                          std::invoke_result_t<O, T>>
  {
    using result_type = std::invoke_result_t<O, T>;
    return this->is_err() ? std::forward<O>(op)(err_.value())
                          : static_cast<result_type>(Ok{typename result_type::ok_type(ok_.value())});
  }

```

**summary**

Resultが異常値ならopを呼び, 正常値ならコピーを返す.


```cpp
  auto sq = [](uint32_t x) -> Result<uint32_t, uint32_t> { return Ok(x * x); };
  auto err = [](uint32_t x) -> Result<uint32_t, uint32_t> { return Err(x); };

  assert_eq(Ok(2).or_else(sq).or_else(sq), Ok(2u));
  assert_eq(Ok(2).or_else(err).or_else(sq), Ok(2u));
  assert_eq(Err(3).or_else(sq).or_else(err), Ok(9u));
  assert_eq(Err(3).or_else(err).or_else(err), Err(3u));
```

##### unwrap

**definition**

```cpp
  T unwrap() const
  {
    if constexpr (trait::formattable<E>::value)
    {
      return is_ok()
                 ? ok_.value()
                 : PANIC(R"(called `Result::unwrap() on an `Err` value: %1%)", err_.value());
    }
    else
    {
      return is_ok()
                 ? ok_.value()
                 : PANIC(R"(called `Result::unwrap() on an `Err`)");
    }
  }
```

**summary**

Resultが正常値なら正常値を返す。

異常値なら`runtime_panic`をthrowする。

Eがformattableな場合、例外のメッセージに異常値が埋め込まれる。

**example**

```cpp
  {
    Result<u32, str> x = Ok(2);
    assert_eq(x.unwrap(), 2);
  }
  {
    Result<u32, str> x = Err("emergency failure"s);
    x.unwrap(); // panics with `emergency failure`
  }
```

##### unwrap_or

**definition**

```cpp
  T unwrap_or(T const &or_) const noexcept
  {
    return is_ok() ? ok_.value() : or_;
  }

```

**summary**

Resultが正常値なら正常値を返す。

異常値ならor_を返す。


```cpp
  Result<uint32_t, uint32_t> err = Err(2);
  Result<uint32_t, uint32_t> ok = Ok(2);

  assert_eq(ok.unwrap_or(1u), 2u);
  assert_eq(err.unwrap_or(1u), 1u);
}
```

##### unwrap_err

**definition**

```cpp
  E unwrap_err() const
  {
    if constexpr (trait::formattable<T>::value)
    {
      return is_err()
                 ? err_.value()
                 : PANIC(R"(called `Result::unwrap_err() on an `Ok` value: %1%)", ok_.value());
    }
    else
    {
      return is_err()
                 ? err_.value()
                 : PANIC(R"(called `Result::unwrap_err() on an `Ok` value)");
    }
  }
```

**summary**

Resultが異常値の場合は異常値を返す、そうでない場合`runtime_panic`をthrowする。

Tがformattableな場合、例外のメッセージに異常値が埋め込まれる。


```cpp
  {
    Result<uint32_t, std::string> x = Err("emergency failure");
    assert_eq(x.unwrap_err(), "emergency failure");
  }
  {
    Result<uint32_t, std::string> x = Ok(2);
    x.unwrap_err(); // panics with `2`
  }
```

##### unwrap_or_else

**definition**

```cpp
  template <class O>
  auto unwrap_or_else(O && op) const
      noexcept(std::is_nothrow_invocable_r_v<T, O, E>)
    -> std::enable_if_t<std::is_invocable_r_v<T, O, E>, T>
  {
    return is_ok() ? ok_.value() : std::forward<O>(op)(err_.value());
  }
```

**summary**

Resultが正常値の場合は正常値を返す、そうでない場合は`op(this->unwrap_err())`を返す。

**requires**

`op(this->unwrap_err())`が有効な式で、Tを返すこと。

**remarks**

この関数は`op(this->unwrap_err())`が無例外保証付きで呼び出せるとき、noexcept指定される。

##### unwrap_or_default

**definition**

```cpp
  T unwrap_or_default() const
  {
    return this->is_ok()
               ? this->unwrap()
               : T{};
  }
```

**summary**

Resultが正常値の場合は正常値を返す、そうでない場合Tのデフォルト値を返す。

**requires**

Tがdefault constructibleであること。

**remarks**

Tがdefault constructibleでない場合、このメンバ関数は宣言されない。

```cpp
  auto good_year_from_input = "1909"s;
  auto bad_year_from_input = "190blarg"s;
  auto good_year = parse<int>(good_year_from_input).unwrap_or_default();
  auto bad_year = parse<int>(bad_year_from_input).unwrap_or_default();

  assert_eq(1909, good_year);
  assert_eq(0, bad_year);
```


### ヘルパー

```cpp
class runtime_panic : public std::runtime_error
{
public:
  template <class... Args>
  runtime_panic(boost::format fmt, Args &&... args) noexcept
      : std::runtime_error((fmt % ... % args).str()) {}
  template <class... Args>
  runtime_panic(const char *func, int line, std::string fmt, Args &&... args) noexcept
      : std::runtime_error(
            std::string{"runtime panicked at '"} + (boost::format(fmt) % ... % args).str() +
            (boost::format("', %1%:%2%") % std::string{func} % line).str()) {}
};

class in_place_ok_t{};

inline constexpr in_place_ok_t in_place_ok = {};

class in_place_err_t{};

inline constexpr in_place_err_t in_place_err = {};


template <class>
struct is_result : std::false_type
{
};
template <class T, class E>
struct is_result<Result<T, E>> : std::true_type
{
};
template <class T>
inline constexpr bool is_result_v = is_result<T>::value;

template <class T>
struct Ok;
template <class T>
struct Err;

template <class>
struct is_err_type : std::false_type
{
};
template <class T>
struct is_err_type<Err<T>> : std::true_type
{
};
template <class>
struct is_ok_type : std::false_type
{
};
template <class T>
struct is_ok_type<Ok<T>> : std::true_type
{
};

```
