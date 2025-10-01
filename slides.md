# Claude Code + Slidev = Vibe Sliding!!

<div class="absolute inset-0 bg-gradient-to-br from-emerald-500 via-blue-500 to-purple-600"></div>
<div class="relative z-10 text-white text-center h-full flex items-center justify-center">
  <div>
    <h1 class="text-7xl font-bold mb-8 animate-pulse">🚀 Claude Code + Slidev</h1>
    <h2 class="text-4xl mb-8 font-bold text-yellow-300">= Vibe Sliding!!</h2>
    <div class="text-xl opacity-90 animate-bounce">完美的開發體驗組合</div>
  </div>
</div>

---

# JCConf 2025 議程簡介

<div class="absolute inset-0 bg-gradient-to-br from-blue-600 via-purple-600 to-pink-600"></div>
<div class="relative z-10 text-white text-center h-full flex items-center justify-center">
  <div>
    <h1 class="text-6xl font-bold mb-8">JCConf 2025</h1>
    <h2 class="text-2xl mb-8">議程簡介</h2>
    <div class="text-lg opacity-90">涵蓋 Java 25、Kotlin、AI 重構、k6 效能測試及 JVM 優化</div>
  </div>
</div>

# JCConf 2025 議程簡介

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer" hover:bg="white op-10">
    探索最新 Java 生態系技術 <carbon:arrow-right class="inline"/>
  </span>
</div>

<div class="abs-br m-6 flex gap-2">
  <button @click="$slidev.nav.openInEditor()" title="Open in Editor" class="text-xl slidev-icon-btn opacity-50 !border-none !hover:text-white">
    <carbon:edit />
  </button>
  <a href="https://jcconf.tw" target="_blank" alt="JCConf" title="JCConf Taiwan"
     class="text-xl slidev-icon-btn opacity-50 !border-none !hover:text-white">
    <carbon:logo-github />
  </a>
</div>

---
transition: fade-out
layout: section
---

# 議程概覽

<div class="grid grid-cols-2 gap-8 pt-8">

<div v-click>

## 🚀 語言發展
- Java 25 新特性
- Kotlin 混合開發策略

</div>

<div v-click>

## 🤖 現代化工具
- AI 驅動的程式碼重構
- k6 效能測試自動化

</div>

<div v-click>

## ⚡ 效能優化
- JVM 記憶體調校
- GC 針對 AI 工作負載優化

</div>

<div v-click>

## 🎯 實務應用
- 三階段遷移策略
- DevOps 整合最佳實務

</div>

</div>

---
layout: image-right
image: https://images.unsplash.com/photo-1555949963-aa79dcee981c?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80
---

# Java 25 核心特性
*2025年9月16日正式發布 - 新 LTS 版本*

<div class="grid grid-cols-3 gap-8 pt-8">

<div v-click="1" class="text-center">

## 🔥 Vector API
**SIMD 向量化運算**
AI/ML 效能突破

</div>

<div v-click="2" class="text-center">

## 📦 Compact Headers
**記憶體優化革命**
減少 22% heap 使用

</div>

<div v-click="3" class="text-center">

## 🎯 Pattern Matching
**基本型別支援**
語言表達力大幅提升

</div>

</div>

<div v-click="4" class="mt-12 text-center text-lg">
💡 <strong>重點</strong>: Java 25 包含 <strong>18 個 JEP</strong>，專注 AI 能力與開發者生產力
</div>

---
layout: default
---

# 🔥 Vector API (JEP 508)
*SIMD 向量化運算 - 第10版孵化器*

## 🎯 **魔法計算機 vs 一支筆**
想算 `[1,2,3,4] + [5,6,7,8] = [6,8,10,12]` 嗎？

<div class="grid grid-cols-3 gap-4 mt-4 text-sm">

<div>

### 🐌 普通迴圈
**像用一支筆慢慢算**
```java
// 一個一個來
for (int i = 0; i < a.length; i++) {
    result[i] = a[i] + b[i];
}
```
1+5=6 → 2+6=8 → 3+7=10 → 4+8=12

</div>

<div>

### ⚡ Vector API
**像魔法計算機一次搞定**
```java
var species = IntVector.SPECIES_256;
var va = IntVector.fromArray(species, a, 0);
var vb = IntVector.fromArray(species, b, 0);
va.add(vb).intoArray(result, 0);
```
一口氣算出 [6,8,10,12] ✨

</div>

<div>

### 🚀 **實際效益**

<strong>效能提升</strong>: 快 <strong>2-4 倍</strong>

<strong>特別適合</strong>:
- AI/ML 矩陣運算
- 大量數據處理
- 圖像/音訊處理

<strong>CPU 支援</strong>: 自動編譯為 SIMD 指令

</div>

</div>

<div class="mt-6 text-center bg-blue-50 dark:bg-blue-900/20 p-3 rounded">
💡 <strong>簡單說</strong>: Vector API 就像請了超聰明幫手，一次處理一大堆數字！
</div>

---
layout: default
---

# 📦 Compact Object Headers
*記憶體優化革命 - 減少 22% Heap 使用*

<div class="grid grid-cols-2 gap-6">

<div>

## 🎯 **Java 物件結構**
```
┌─────────────────┐
│   Object Header │ ← 佔用記憶體
├─────────────────┤
│   Instance Data │
└─────────────────┘
```

**傳統問題**:
- 物件標頭佔用額外記憶體
- 影響 GC 效能與快取命中率

</div>

<div>

## ✨ **優化效果**

### 記憶體節省
- **減少 22% heap 使用量**
- 更快的物件分配速度

### 實際範例
```java
class User { String name; int age; }

// 100萬個物件的記憶體使用
// Java 24: ~64MB
// Java 25: ~50MB (節省 14MB) ✨
```

### 自動優化
**無需程式碼修改** - JVM 自動應用

</div>

</div>

---
layout: default
---

# 📦 玩具箱標籤的魔法整理術
*Compact Object Headers 為什麼這麼神奇？*

## 🎯 **玩具箱比喻**

<div class="grid grid-cols-3 gap-4 mt-4 text-sm">

<div>

### 🏷️ **傳統大標籤**
**像每個玩具箱貼 A4 紙**

```
┌─────────────────┐
│ 超大標籤 (12-16字節) │
│ 類型、狀態、雜湊...   │
├─────────────────┤
│   玩具內容        │
└─────────────────┘
```

**問題**: 100萬個箱子 = 12MB 標籤空間！

</div>

<div>

### 📝 **壓縮小便利貼**
**聰明縮寫，省空間**

```
┌──────────┐
│小標籤(8字節)│
├──────────┤
│  玩具內容   │
└──────────┘
```

**Java 25 魔法**: 用密碼和縮寫記錄同樣資訊

</div>

<div>

### ✨ **神奇效果**

**空間節省**: 減少 **22% 記憶體**

**實際效益**:
- 100萬物件省 4MB
- AI 應用省幾 GB！
- 程式跑更快

**自動魔法**: 無需改程式碼

</div>

</div>

<div class="mt-6 text-center bg-green-50 dark:bg-green-900/20 p-3 rounded">
💡 <strong>簡單說</strong>: 把大標籤換成小便利貼，房間整理得更乾淨，能放更多玩具！
</div>

---
layout: default
---

# 🎯 Primitive Pattern Matching
*JEP 507 - 基本型別支援 (第三預覽版)*

## 🔍 **語言統一性的重大突破**

<div class="grid grid-cols-2 gap-8 mt-6">

<div>

### Java 24 之前的限制 😔
```java
// switch 不支援 primitive patterns
Object value = getNumber();

if (value instanceof Integer i) {
    // 處理 int
    System.out.println("整數: " + i);
} else if (value instanceof Double d) {
    // 處理 double
    System.out.println("小數: " + d);
} else if (value instanceof Float f) {
    // 處理 float
    System.out.println("浮點數: " + f);
} else {
    System.out.println("其他型別");
}
```

**問題**:
- 冗長的 if-else 鏈
- 缺乏統一表達方式
- 程式碼可讀性差

</div>

<div>

### Java 25 的改進 ✨
```java
// 現在可以直接用基本型別
switch (value) {
    case int i when i > 0
        -> "正整數: " + i;
    case int i when i <= 0
        -> "非正整數: " + i;
    case double d when d < 0
        -> "負小數: " + d;
    case double d
        -> "正小數: " + d;
    case float f
        -> "浮點數: " + f;
    case null
        -> "空值";
    default
        -> "其他型別";
}
```

**優勢**:
- ✅ 簡潔統一的語法
- ✅ 型別安全檢查
- ✅ 支援條件判斷 (when)

</div>

</div>

<div class="mt-8 text-center bg-purple-50 dark:bg-purple-900/20 p-4 rounded">
💡 <strong>核心價值</strong>: instanceof 和 switch 現在支援所有基本型別，大幅提升開發生產力！
</div>

---
layout: default
---

# 🎯 Pattern Matching 實際應用

## ⚡ **真實世界的使用場景**

<div class="grid grid-cols-2 gap-6 mt-6">

<div>

### 📊 數值驗證 API
```java
public String validateNumber(Object num) {
    return switch (num) {
        case int i when i >= 0 && i <= 100
            -> "有效百分比: " + i + "%";
        case double d when d > 0.0
            -> "正數值: " + d;
        case float f when Float.isFinite(f)
            -> "有限浮點數: " + f;
        case null
            -> "空值錯誤";
        default
            -> "無效數值類型";
    };
}
```

**應用**: 表單驗證、API 參數檢查

</div>

<div>

### 🔧 型別安全處理
```java
public void processData(Object data) {
    switch (data) {
        case byte b when b > 0
            -> handlePositiveByte(b);
        case int i
            -> handleInteger(i);
        case long l
            -> handleLong(l);
        case String s when !s.isEmpty()
            -> handleString(s);
        case null
            -> handleNull();
        default
            -> handleUnknown(data);
    }
}
```

**應用**: 資料處理管道、序列化/反序列化

</div>

</div>

<div class="mt-6 text-center bg-green-50 dark:bg-green-900/20 p-3 rounded">
🚀 **實戰價值**: 讓 Java 程式碼更現代化，減少樣板程式碼，提升可讀性
</div>

---
layout: section
class: text-center
background: https://images.unsplash.com/photo-1518432031352-d6fc5c10da5a?ixlib=rb-4.0.3&auto=format&fit=crop&w=2000&q=80
---

# ⚡ JVM 內部機制
## AI 工作負載的 GC 調校與記憶體優化

<div class="text-lg opacity-90 mt-8">
讓 JVM 為 AI 時代做好準備
</div>

---
layout: default
---

# JVM AI 工作負載優化

<div class="grid grid-cols-2 gap-6 mt-4">

<div v-click="1">

## 🎯 核心策略

### 使用 Java 25
- <strong>世代式 ZGC</strong> 設計
- <strong>亞毫秒級</strong> GC 暫停
- 大記憶體應用優化

</div>

<div v-click="2">

## 📊 AI 工作負載特性

### 記憶體使用模式
- <strong>大型物件</strong>: 模型參數、張量資料
- <strong>頻繁分配</strong>: 批次處理、梯度計算
- <strong>長期存活</strong>: 快取模型、預處理資料

</div>

<div v-click="3">

## ⚙️ ZGC 調校參數

```bash
-XX:+UseZGC
-XX:+UseGenerationalZGC
-Xmx32g
-XX:SoftMaxHeapSize=30g
-XX:+UseLargePages
```

<strong>關鍵優勢</strong>: 併發收集 + 記憶體分代 + 碎片管理

</div>

<div v-click="4">

## 📈 效能監控

### 關鍵指標
- <strong>GC 暫停時間</strong>: 目標 < 1ms
- <strong>記憶體分配率</strong>: 監控分配壓力
- <strong>大物件分配</strong>: 追蹤模型載入

### 監控工具
- <strong>JProfiler</strong>: 記憶體分析
- <strong>GCEasy</strong>: GC 日誌分析

</div>

</div>

---
layout: two-cols
---

# Kotlin 開發既有 Java 專案

## 🎯 三階段遷移策略

<div class="space-y-3">

<div v-click="1" class="bg-blue-50 dark:bg-blue-900/20 p-3 rounded">

### 階段 1: 用 Kotlin 寫測試案例 **(2 Sprint)**
**低風險的遊樂場** 🎮 - 熟悉語法，測試更接近自然語言

</div>

<div v-click="2" class="bg-yellow-50 dark:bg-yellow-900/20 p-3 rounded">

### 階段 2: 寫得像 Java 的 Kotlin **(4 Sprint)**
**舒適圈的延伸** 🏠 - 保持 Java 思維，逐步引入特性

</div>

<div v-click="3" class="bg-green-50 dark:bg-green-900/20 p-3 rounded">

### 階段 3: 寫得像 Kotlin 的 Kotlin
**釋放語言的全部潛力** 🚀 - 函數式程式設計與慣用語法

</div>

</div>

::right::

## 📊 Java vs Kotlin 比較

<div v-click="4">

| 面向 | Java | Kotlin |
|------|------|--------|
| **語法簡潔** | 冗長<br/>(需 getter/setter) | 簡短<br/>(自動產生屬性) |
| **空安全** | 易 NPE | 內建 `?` 與 `!!`<br/>編譯時檢查 |
| **函數式** | 需 Lambda<br/>(Java 8+) | 原生支援<br/>高階函數、擴展函數 |
| **互操作** | - | **100% 相容** Java |

</div>

<div v-click="5" class="mt-6 p-3 bg-gradient-to-r from-purple-500 to-pink-500 text-white rounded-lg">

### 🎉 結論
<strong>Kotlin 開發速度快 20-30%</strong>，適合漸進式升級策略

</div>

---
layout: default
---

# 📝 實際範例對比

<div class="grid grid-cols-2 gap-4 text-sm">

<div>

## 🧪 **階段 1: 測試程式碼**

### Java 測試
```java {1|5-7|11}
@Test
public void shouldReturnUserWhenValidId() {
    Long userId = 1L;
    User expectedUser = new User(userId, "John");
    when(repository.findById(userId))
        .thenReturn(Optional.of(expectedUser));
    User result = service.getUser(userId);
    assertEquals(expectedUser.getName(), result.getName());
}
```

### Kotlin 測試 ✨
```kotlin {1|4|7}
@Test
fun `should return user when valid id`() {
    val expectedUser = User(1L, "John")
    every { repository.findById(1L) } returns expectedUser
    val result = service.getUser(1L)
    result.name shouldBe expectedUser.name
}
```

</div>

<div>

## 🔗 **階段 2: Null Safety**

### Java 巢狀 Null 檢查
```java {2-10}
public String getUserCity(Long userId) {
    User user = userService.getUser(userId);
    if (user != null) {
        Address address = user.getAddress();
        if (address != null) {
            City city = address.getCity();
            if (city != null) {
                return city.getName();
            }
        }
    }
    return "Unknown";
}
```

### Kotlin 鏈式安全操作 ✨
```kotlin {2-6}
fun getUserCity(userId: Long): String {
    return userService.getUser(userId)
        ?.address
        ?.city
        ?.name
        ?: "Unknown"
}
```

</div>

</div>

---
layout: default
---

# 🚀 階段 3: Kotlin 慣用語法

<div class="grid grid-cols-2 gap-4 text-sm">

<div>

## 📊 **Data Class vs POJO**

### Java POJO (冗長)
```java {1|3-5|7-9}
public class User {
    private Long id, name, email;

    public User(Long id, String name, String email) {
        this.id = id; this.name = name; this.email = email;
    }
    // 需要 getters, setters, equals, hashCode, toString
    public Long getId() { return id; }
    // ... 更多 boilerplate code
}
```

### Kotlin Data Class ✨
```kotlin {1-5}
data class User(
    val id: Long,
    val name: String,
    val email: String
)
// 自動生成: equals, hashCode, toString, copy
```

</div>

<div>

## 🎯 **函數式程式設計**

### Java Stream
```java {1-5}
List<String> names = users.stream()
    .filter(user -> user.isActive())
    .filter(user -> user.getAge() >= 18)
    .map(user -> user.getName())
    .collect(Collectors.toList());
```

### Kotlin Extensions ✨
```kotlin {1-3}
val names = users
    .filter { it.isActive && it.age >= 18 }
    .map { it.name }
```

### 擴展函數
```kotlin {1-4}
fun User.isAdult() = age >= 18
fun List<User>.activeAdults() =
    filter { it.isActive && it.isAdult() }
val adults = allUsers.activeAdults()
```

</div>

</div>

---
layout: section
class: text-center
---

# 🤖 用 AI 進行老舊 Java 專案現代化重構

<div class="text-lg opacity-80 mt-8">
讓 AI 成為你的重構助手
</div>

---
layout: default
---

# AI 重構流程

<div class="grid grid-cols-3 gap-4 mt-4">

<div v-click="1" class="text-center">

## 📖 第一步
### 程式碼分析
<div class="bg-blue-100 dark:bg-blue-900/30 p-4 rounded-lg mt-4">

用 AI (ChatGPT/Copilot) 將遺留程式碼轉換為:
- UML 圖表
- API 規格文件
- 業務邏輯說明

</div>

</div>

<div v-click="2" class="text-center">

## 🔄 第二步
### 現代化重寫
<div class="bg-green-100 dark:bg-green-900/30 p-4 rounded-lg mt-4">

生成現代化程式碼:
- Spring Boot 微服務
- 套用設計模式
- 最佳實務架構

</div>

</div>

<div v-click="3" class="text-center">

## ✅ 第三步
### 驗證與測試
<div class="bg-yellow-100 dark:bg-yellow-900/30 p-4 rounded-lg mt-4">

確保正確性:
- 人工審核
- 單元測試驗證
- 迭代改進

</div>

</div>

</div>

<div class="mt-6 grid grid-cols-2 gap-6">

<div v-click="4">

## ✨ 優點
- 📄 <strong>文件化</strong>: 捕捉業務邏輯知識
- ⚡ <strong>效率</strong>: 縮短 <strong>50%</strong> 重構時間
- 🎯 <strong>品質</strong>: 自動套用設計模式

</div>

<div v-click="5">

## ⚠️ 挑戰與建議
- 🧠 <strong>AI 幻覺</strong>: 需人工審核
- 🔬 <strong>小步驟</strong>: 從小模組起步
- 🔄 <strong>迭代</strong>: 持續驗證正確性

</div>

</div>

---
layout: image-right
image: https://images.unsplash.com/photo-1551288049-bebda4e38f71?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80
---

# k6 效能測試

<div class="space-y-4">

<div v-click="1">

## 🎯 什麼是 k6？
開源負載測試工具，用 <strong>JavaScript</strong> 腳本模擬真實使用者行為，完美整合 CI/CD

</div>

<div v-click="2">

## 🚀 核心功能

### 腳本化測試
```javascript
import http from 'k6/http';
export default function () {
  http.get('https://api.example.com');
}
```

### 指標追蹤
- 延遲、錯誤率、吞吐量監測
- JSON/InfluxDB 輸出、Grafana 視覺化整合

</div>

<div v-click="3">

### 負載模式
- <strong>Ramping</strong>: 漸增負載 | <strong>Stress</strong>: 壓力測試
- <strong>Spike</strong>: 尖峰測試 | 支援模擬 1000+ VU 峰值

</div>

</div>

---
layout: default
---

# k6 vs JMeter 優勢分析

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

## 🎯 **k6 現代化優勢**

<div v-click="1">

### ⚡ 效能與架構
- ✅ <strong>CLI 優先</strong>：無 GUI 開銷，執行速度快 **3-5 倍**
- ✅ <strong>輕量級</strong>：單一執行檔，記憶體使用少 **60%**
- ✅ <strong>原生雲端</strong>：為容器和微服務設計

</div>

<div v-click="2">

### 👨‍💻 開發者體驗
- ✅ <strong>JavaScript ES6+</strong>：現代語法，學習成本低
- ✅ <strong>版本控制友善</strong>：腳本易於 Git 管理
- ✅ <strong>IDE 支援</strong>：VS Code 自動完成與除錯

</div>

<div v-click="3">

### 🔄 DevOps 整合
- ✅ <strong>CI/CD 原生</strong>：GitHub Actions/Jenkins 無縫整合
- ✅ <strong>監控整合</strong>：Grafana/Prometheus 即時監控

</div>

</div>

<div>

## 📊 **JMeter 傳統優勢**

<div v-click="4">

### 🎨 介面與易用性
- 🟡 <strong>GUI 操作</strong>：拖拉式介面，學習曲線平緩
- 🟡 <strong>視覺化測試計畫</strong>：樹狀結構易於理解
- 🟡 <strong>即時結果檢視</strong>：內建圖表和報告

</div>

<div v-click="5">

### 🔧 生態系與成熟度
- 🟡 <strong>外掛豐富</strong>：**1000+** 社群外掛
- 🟡 <strong>協定支援完整</strong>：SOAP/FTP/LDAP 等
- 🟡 <strong>企業採用率高</strong>：市場佔有率 **70%+**

</div>

<div v-click="6">

### 📈 企業友善
- 🟡 <strong>學習門檻低</strong>：GUI 降低技術要求
- 🟡 <strong>文件完整</strong>：中文資源豐富
- 🟡 <strong>社群支援</strong>：問題解決容易

</div>

</div>

</div>

<div v-click="7" class="mt-6 text-center bg-blue-50 dark:bg-blue-900/20 p-3 rounded">
💡 <strong>關鍵差異</strong>: k6 適合現代 DevOps 團隊，JMeter 適合傳統測試環境
</div>

---
layout: default
---

# 🚀 工具選擇指南

## ⚙️ **技術面比較**

<div class="grid grid-cols-2 gap-6 mt-4">

<div>

### 📊 **效能對比**

| 指標 | k6 | JMeter |
|------|-----|--------|
| **執行速度** | 3-5x 更快 | 基準 |
| **記憶體使用** | 60% 更少 | 基準 |
| **啟動時間** | < 1 秒 | 3-5 秒 |
| **檔案大小** | 50MB | 200MB+ |

### 🛠️ **開發體驗**
- **k6**: 程式碼編輯器 + Git 工作流
- **JMeter**: GUI 點擊 + XML 匯出

</div>

<div>

### 🎯 **使用場景建議**

<div class="space-y-3">

<div class="bg-green-50 dark:bg-green-900/20 p-3 rounded">
<strong>選擇 k6 的情境</strong>
- 🚀 現代 Web API 測試
- 🔄 CI/CD 管道整合
- 👥 DevOps 文化團隊
- ☁️ 雲原生應用
</div>

<div class="bg-orange-50 dark:bg-orange-900/20 p-3 rounded">
<strong>選擇 JMeter 的情境</strong>
- 🏢 傳統企業環境
- 🎨 需要 GUI 操作
- 📚 團隊新手較多
- 🔌 複雜協定支援
</div>

</div>

</div>

</div>

<div class="mt-6 text-center bg-purple-50 dark:bg-purple-900/20 p-3 rounded">
🎉 <strong>實戰建議</strong>: 從專案需求和團隊技能出發，選擇最適合的工具
</div>


---
layout: section
class: text-center
---

# 💻 Claude Code 實戰心得
## 突破 5 小時限制的智慧使用法

<div class="text-lg opacity-80 mt-8">
讓每分每秒都發揮最大價值
</div>

---
layout: default
---

# ⏰ Claude Code 時間管理技巧

<div class="grid grid-cols-2 gap-6 mt-4">

<div>

## 🔄 **Session Overlap 技巧**

### 預先啟動策略
```bash
# 主要工作前 3 小時啟動
$ claude-code
> Hello Claude! 👋

# 3 小時後開始主要工作
$ claude-code  # 新的 5 小時週期
```

**原理**: 提前啟動空白 session，實現**零停機切換**

### 實際時間安排
- 🌅 **09:00**: 發送 greeting 訊息
- 🕐 **12:00**: 開始主要開發工作
- 🌆 **17:00**: 無縫切換預啟動 session

</div>

<div>

## 📝 **Context Management 策略**

### 智慧重置範本
```markdown
專案: E-commerce API
進度: 完成用戶認證模組
待辦: 支付系統整合
架構: Spring Boot + PostgreSQL
```

**效益**: 每 **20 輪對話** 重置，**減少 70-80% token 消耗**

### 優化清單
- ✅ 專案架構概要、當前階段
- ❌ 完整對話歷史、詳細除錯

</div>

</div>

<div class="mt-4 text-center bg-blue-50 dark:bg-blue-900/20 p-2 rounded">
💡 <strong>核心</strong>: 策略規劃 + 智慧重置 = 效率最大化
</div>

---
layout: default
---

# 🚀 Claude Code 優化策略

<div class="grid grid-cols-2 gap-6 mt-4">

<div>

## 📦 **Batch Processing 批次處理**

### 任務整合對比
```markdown
# ❌ 分散式請求 (浪費 tokens)
1. 檢查 user.py 語法
2. 檢查 order.py 邏輯
3. 檢查 payment.py 安全性

# ✅ 批次整合請求
請同時檢查以下模組:
- user.py: 語法優化
- order.py: 業務邏輯審查
- payment.py: 安全性檢測
```

**三大原則**: 完整背景 + 任務合併 + 結構化 prompt
**效益**: 減少 **50-60%** 訊息消耗

</div>

<div>

## 📊 **ROI 決策框架**

### 簡化評估公式
```python
daily_hours = 6  # 每日使用時間
monthly_cost = daily_hours * 30 * hourly_rate
pro_cost = 20  # USD/月

upgrade = monthly_cost > pro_cost
```

### 決策矩陣
| 使用場景 | 推薦方案 |
|---------|---------|
| 學習程式設計 | 免費版 + 技巧 |
| 專案開發 | Pro 版 |
| 企業應用 | Team 版 |

**關鍵指標**: 每日 > 3小時 + 持續對話需求

</div>

</div>

<div class="mt-4 text-center bg-green-50 dark:bg-green-900/20 p-2 rounded">
🎯 <strong>成功關鍵</strong>: 批次思考 + 數據決策 = 效率最大化
</div>

---
layout: default
---

# 📊 Claude Code Usage Monitor
*專業 Token 監控工具*

<div class="grid grid-cols-2 gap-6 mt-4">

<div>

### 🛠️ **核心功能**
- ⚡ **即時監控** token 消耗量
- 🤖 **AI 預測** 使用限制風險
- 💰 **成本分析** 詳細報告
- 📊 **多種視圖** 日/月/年統計

### 📋 **支援方案**
- **Pro / Max5 / Max20 / Custom**
- 自動偵測訂閱類型

</div>

<div>

### 📦 **安裝與啟動**
```bash
# 推薦安裝
$ uv tool install claude-code-usage-monitor

# 立即啟動
$ claude-monitor
```

**系統需求**: Python 3.9+, 跨平台支援

### 🚀 **一行搞定**
安裝 → 啟動 → 享受專業監控體驗

</div>

</div>

<div class="mt-4 text-center bg-blue-50 dark:bg-blue-900/20 p-2 rounded">
💡 <strong>一行命令</strong>: 立即掌握你的 Claude 使用狀況！
</div>

---
layout: default
---

# 📈 Usage Monitor 實戰應用

<div class="grid grid-cols-2 gap-6 mt-2">

<div>

### 🖥️ **監控畫面**
```
┌─ Claude Usage Monitor ─┐
│ Plan: Pro              │
│ Today: 2.3h / 5h (46%) │
│ Tokens: 1.2M / 2M      │
│ Cost: $8.50 / $20      │
│ Burn Rate: ▓▓▓░░░      │
│ Prediction: ⚠️ 89% 超限 │
└─ Press 'q' to quit ───┘
```

### 🎛️ **自訂選項**
```bash
$ claude-monitor --plan max5
$ claude-monitor --view monthly
$ claude-monitor --theme dark
```

</div>

<div>

### 🤖 **AI 智慧預測**

**核心功能**:
- 🎯 **超限預警** 提前 2 小時通知
- 📊 **模式分析** 個人化洞察
- ⏰ **時機建議** 最佳使用時間
- 💡 **成本優化** 方案升級建議

**預測範例**:
```
⚠️ 警告: 預計 15:30 達到限制

💡 建議:
  - 使用 batch processing
  - 明天 09:00 重新開始
  - 考慮升級 Pro 方案
```

</div>

</div>

<div class="mt-2 text-center bg-purple-50 dark:bg-purple-900/20 p-2 rounded text-sm">
🎉 <strong>開源專案</strong>: [Claude-Code-Usage-Monitor](https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor)
</div>

---
layout: center
class: text-center
---

# 🎉 總結

<div class="space-y-8 mt-12">

<div v-click="1" class="text-2xl font-bold bg-gradient-to-r from-blue-600 via-purple-600 to-pink-600 bg-clip-text text-transparent">
JCConf 2025 技術趨勢
</div>

<div class="grid grid-cols-2 gap-8 max-w-4xl mx-auto text-left">

<div v-click="2">

## 🚀 語言演進
- **Java 25**: Vector API + 超低延遲 GC
- **Kotlin**: 漸進式遷移，提升開發效率

</div>

<div v-click="3">

## 🤖 AI 驅動開發
- **智慧重構**: 50% 時間節省
- **自動化測試**: k6 + CI/CD 整合

</div>

<div v-click="4">

## ⚡ 效能優化
- **JVM 調校**: 為 AI 工作負載優化
- **記憶體管理**: 世代式 ZGC 突破

</div>

<div v-click="5">

## 🎯 實務策略
- **三階段遷移**: 降低風險
- **工具整合**: DevOps 自動化

</div>

</div>

<div v-click="6" class="text-xl mt-12">
<span class="bg-gradient-to-r from-green-400 to-blue-500 bg-clip-text text-transparent font-bold">
讓我們一起擁抱 Java 生態系的美好未來！
</span>
</div>

</div>

---
layout: end
class: text-center
---

# k6 To Be Continue...

<div class="text-center mt-12">
  <div class="text-8xl mb-8">🚀</div>
  <h2 class="text-4xl font-bold mb-4">k6 進階主題</h2>
  <p class="text-xl opacity-80">敬請期待下次分享</p>

  <div class="mt-12 space-y-4">
    <div class="text-lg">📊 進階負載模式設計</div>
    <div class="text-lg">🔧 自定義模組開發</div>
    <div class="text-lg">📈 CI/CD 整合最佳實務</div>
    <div class="text-lg">🌐 分散式測試策略</div>
  </div>
</div>

---

# 📚 資料來源

<div class="mt-8 space-y-6">

## 🔗 主要參考資料

<div class="space-y-4 text-lg">

<strong>Claude Code 使用限制與優化</strong>
- [Cursor IDE: Claude 5 Hour Limit](https://www.cursor-ide.com/blog/claude-5-hour-limit)

<strong>Java 25 新特性詳解</strong>
- [Baeldung: Java 25 Features](https://www.baeldung.com/java-25-features)

<strong>JCConf 2025 會議資料</strong>
- [Google Slides: JCConf 2025 簡報](https://docs.google.com/presentation/d/172fkPmRmvqthQmxBa-5WI_iXMgSWjrgApcwhpAtKPZc/edit?slide=id.g37ee2c9946a_0_62#slide=id.g37ee2c9946a_0_62)

</div>

## 🛠️ 其他參考

[JCConf Taiwan](https://jcconf.tw) · [Java 25 文件](https://openjdk.org) · [k6 官網](https://k6.io)

<div class="text-sm opacity-75 mt-8">
簡報製作工具: Slidev - 為開發者設計的簡報系統
</div>

</div>

---

# 謝謝聆聽！

<div class="text-center mt-12">
  <div class="text-6xl mb-8">🎉</div>
  <h2 class="text-3xl font-bold mb-8">感謝參與 JCConf 2025</h2>

  <div class="space-y-4">
    <p class="text-xl">期待與大家交流討論</p>
    <p class="text-lg opacity-80">讓我們一起推動 Java 生態系發展</p>
  </div>
</div>

<PoweredBySlidev mt-10 />