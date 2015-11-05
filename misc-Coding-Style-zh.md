## 命名慣例
Caramel 的命名慣例主要參考下列對象：

1. [C/C++ 標準程式庫](https://en.wikipedia.org/wiki/C%2B%2B_Standard_Library)
2. [.NET Framework](https://en.wikipedia.org/wiki/.NET_Framework)
3. [Boost C++ 程式庫](https://en.wikipedia.org/wiki/Boost_(C%2B%2B_libraries))

類別與函式的命名優先使用 C/C++ 標準程式庫，然後依序選取。請留意 .NET Framework 順序在 Boost 之前，例如 [[Caramel.DateTime|package DateTime zh]] 是 Boost.DateTime 的淺層包裝，但屬性與函式名稱是模仿 .NET Framework 的 DateTime 結構。
