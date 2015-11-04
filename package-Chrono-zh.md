# Chrono package

**Caramel.Chrono** 套件提供小時間單位（主要指秒與毫秒）的計時功能。

## 概要
### 時鐘
依照 C++ std::chrono 的用語，時間的度量有兩種不同的概念：

* **時刻**（time point）：代表時間軸上的某一點。
* **時距**（duration）：代表兩個時刻之間的距離。

使用相同**時鐘**（clock）的時間度量才能進行運算。C++ std::chrono 提供三種時鐘：

* 系統時鐘（system clock）：就是用來表示現在是幾月幾日、幾點幾分的時鐘。使用者隨時可以調整時鐘，無法保證這個時鐘是持續向前的。
* 穩定時鐘（steady clock）：通常是以「從系統開機到現在隔了多久」來實作。在每次系統開機期間，可保證時鐘是持續向前的。
* 高精度時鐘（high performance clock）：系統所能提供的最高精確度時鐘，不保證持續向前。

為了方便使用，Caramel.Chrono 僅提供穩定時鐘（如需要系統時鐘，請參見 [[DateTime|package DateTime zh]] 套件），此外依照時間單位劃分為兩種不同的時鐘：

* `SecondClock`：以秒為單位的時鐘，內存算術型別為 `Double`。
 * 時刻型別：`SecondPoint`
 * 時距型別：`Seconds`
* `TickClock`：以毫秒為單位的時鐘，內存算術型別為 `Int64`。
 * 時刻型別：`TickPoint`
 * 時距型別：`Ticks`

兩種 `Clock` 類別都提供 `Now()` 以取得現在時刻。

### 運算
時刻和時距型別支援下列常見的算術運算：

* 時刻 `−` 時刻 = 時距
* 時刻 `±` 時距 = 時刻
* 時距 `±` 時距 = 時距
* 時距 `×` 純量 = 時距
* 時距 `/` 時距 = 比率（純量）
* 時距 `%` 時距 = 多餘的時間（時距）


這些算術運算大多可以和 [[DateTime|package DateTime zh]] 的時刻/時距型別混合使用。

### 計時碼表
套件也提供計時碼表（Watch）類別，可用簡單的程式碼來測量經過的時間。例如下面所示：
```C++
SecondWatch watch;

// ... 做些耗時的工作

const auto elapsed = watch.Elapsed();  // 兩行程式碼取得經過時間
```

### 計時旗標
`TimedBool` 是一個「經過一定時間後，就會由 false 變成 true 的布林值」，在非同步程式中要做簡單的計時工作時，可以簡化程式碼。例如下面所示：
```C++
SecondsBool timeout( 5 );  // 時限 5 秒
while ( !timeout )
{
    // ... 檢查非同步工作完成沒？
}
```

## 元件
### 以秒為單位的類別
* [[SecondClock|class SecondClock zh]]
* [[SecondPoint|class SecondPoint zh]]
* [[Seconds|class Seconds zh]]
* [[SecondWatch| class SecondWatch zh]]
* [[SecondsBool|class SecondsBool zh]]

### 以毫秒為單位的類別
* [[TickClock|class TickClock zh]]
* [[TickPoint|class TickPoint zh]]
* [[Ticks|class Ticks zh]]
* [[TickWatch|class TickWatch zh]]
* [[TicksBool|class TicksBool zh]]

### 模板類別
* `Stopwatch< ClockT >`
* `TimedBool< ClockT >`

## 已知問題
`Seconds` 和 `Ticks` 的建構函式照道理應該都可以標明為 `constexpr`，但在 Visual C++ 2015 編譯時，想用這兩個類別宣告 `constexpr` 會導致 C2127 錯誤「illegal initialization of 'constexpr' entity with a non-constant expression」。目前還不知道原因為何。 