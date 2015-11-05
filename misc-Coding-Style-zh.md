## 命名慣例
Caramel 的命名慣例主要參考下列對象：

1. [C/C++ 標準程式庫](https://en.wikipedia.org/wiki/C%2B%2B_Standard_Library)
2. [.NET Framework](https://en.wikipedia.org/wiki/.NET_Framework)
3. [Boost C++ 程式庫](https://en.wikipedia.org/wiki/Boost_(C%2B%2B_libraries))

類別與函式的命名優先使用 C/C++ 標準程式庫，然後依序選取。請留意 .NET Framework 順序在 Boost 之前，例如 [[Caramel.DateTime|package DateTime zh]] 是 Boost.DateTime 的淺層包裝，但屬性與函式名稱是模仿 .NET Framework 的 DateTime 結構。

## 模板

### 模板參數

模板參數名稱是型別名稱。

如果在模板類別中要提供模板參數的型別定義，則後綴 `Type`。例如：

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