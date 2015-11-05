## 簡介
Caramel 是一個 C++ 基礎程式庫，在 C++11 標準程式庫與 Boost 的基礎上，提供較為高階、有明確用途的模組及元件，目的不外乎是寫出更精簡的程式碼，進而提高可讀性、避免重複、減少錯誤。

Caramel 的命名慣例主要模仿微軟的 .NET Framework。

## 套件列表
### 常用套件
這些是用途比較廣泛的套件，目前已經使用在多個應用程式之中，功能較完善，測試也比較齊全。

* [[Android|package Android zh]]
 * 提供在 Android 平台特有的功能，包括 JNI 呼叫等。
* [[Async|package Async zh]]
 * 以 [[AnyEvent|class AnyEvent zh]] 為中心，提供非同步的訊息互動構件。
* [[Chrono|package Chrono zh]]
 * 基於 Boost.Chrono 的計時元件。預計在 VS2015 正式發行後改用 std::chrono。
* [[Concurrent|package Concurrent zh]]
 * 提供各種多緒安全的容器，大多是 STL 或 Boost 容器的淺層包裝。
* [[Data|package Data zh]]
 * 將資料直接存放在程式碼中的構件。
 * 用於處理二進位資料的元件。
* [[DateTime|package DateTime zh]]
 * 基於 Boost.DateTime 的時間日期元件。
* [[Error|package Error zh]]
* [[FileSystem|package FileSystem zh]]
* [[Io|package Io zh]]
* [[Lexical|package Lexical zh]]
* [[Memory|package Memory zh]]
* [[Meta|package Meta zh]]
* [[Numeric|package Numeric zh]]
* [[Object|package Object zh]]
* [[Program|package Program zh]]
* [[Random|package Random zh]]
* [[Setup|package Setup zh]]
* [[String|package String zh]]
* [[Task|package Task zh]]
* [[Thread|package Thread zh]]
* [[Trace|package Trace zh]]
* [[Value|package Value zh]]
* [[Windows|package Windows zh]]

### 實驗性套件
這些是在一些專案中，為了特別的目的而設計，但適用場合不多，甚至在實際使用後發現不太方便，暫時擱置未繼續開發下去。

* [[Algorithm|package Algorithm zh]]
* [[Apple|package Apple zh]]
* [[Arithmetic|package Arithmetic zh]]
* [[Configuration|package Configuration zh]]
* [[Debug|package Debug zh]]
* [[Document|package Document zh]]
* [[Functional|package Functional zh]]
* [[Math|package Math zh]]
* [[Statechart|package Statechart zh]]

## 其他

* [[編程風格|misc Coding Style zh]]