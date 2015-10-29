# Chrono package

**Caramel.Chrono** 套件提供小時間單位（主要指秒與毫秒）的計時功能。

## 概要
依照 C++ std::chrono 的用語，時間的度量有兩種不同的概念：

* **時刻**（time point）：代表時間軸上的某一點。
* **時距**（duration）：代表兩個時刻之間的距離。

使用相同**時鐘**（clock）的時間度量才能進行運算。C++ std::chrono 提供三種時鐘：

* 系統時鐘（system clock）：就是用來表示現在是幾月幾日、幾點幾分的時鐘。使用者隨時可以調整時鐘，無法保證這個時鐘是持續向前的。
* 穩定時鐘（steady clock）：通常是以「從系統開機到現在隔了多久」來實作。在每次系統開機期間，可保證時鐘是持續向前的。
* 高精度時鐘（high performance clock）：系統所能提供的最高精確度時鐘，不保證持續向前。

為了方便使用，Caramel.Chrono 僅提供穩定時鐘（如需要系統時鐘，請參見 [[DateTime|package DateTime zh]] 套件），此外依照時間單位劃分為兩種不同的時鐘：

* `SecondClock`：以秒為單位的時鐘，內存算術型別為 `Double`。
* `TickClock`：以毫秒為單位的時鐘，內存算術型別為 `Uint64`。

兩種 `Clock` 類別都提供 `Now()` 以取得現在時刻。
