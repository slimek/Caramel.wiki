## 命名慣例
Caramel 的命名慣例主要參考下列對象：

1. [C/C++ 標準程式庫](https://en.wikipedia.org/wiki/C%2B%2B_Standard_Library)
2. [.NET Framework](https://en.wikipedia.org/wiki/.NET_Framework)
3. [Boost C++ 程式庫](https://en.wikipedia.org/wiki/Boost_(C%2B%2B_libraries))

類別與函式的命名優先使用 C/C++ 標準程式庫，然後依序選取。請留意 .NET Framework 順序在 Boost 之前，例如 [[Caramel.DateTime|package DateTime zh]] 是 Boost.DateTime 的淺層包裝，但屬性與函式名稱是模仿 .NET Framework 的 DateTime 結構。

## 模板

### 模板參數

模板參數如果是型別，套用型別名稱；如果是數值，套用變數名稱。


如果在模板類別中要提供模板參數的型別定義，則後綴 `Type`。

```C++
template< typename Clock >
class TimedBool
{
public:
    
	typedef Clock ClockType;  // 後綴 Type 表示這是模板參數
	
	typedef typename Clock::Duration  Duration;   // 一般 typedef 不須後綴
	typedef typename Clock::TimePoint TimePoint;
	
	// ...
};
```

如果模板類別是單一型別的容器類別，那麼參數名稱可以直接使用 `T`，通常會有一個 `ValueType` 型別定義。

```C++
template< typename T, Usize size >
class Array
{
public:

    typedef T ValueType;

    // ...
};
```

在模板成員函式中，如果參數名稱和模板本身的參數名稱或型別定義衝突，可以後綴 `2`。

```C++
template< typename Rep, typename Period >
class Duration
{
public:

    Duration( const Duration& duration );

    // 各種不同實值型別和週期的 duration 可以彼此轉換。
    template< typename Rep2, typename Period2 >
    Duration( const Duration< Rep2, Period2 >& duration );

    // ...
};
```