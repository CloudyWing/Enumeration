# Enumeration

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE.md)
[![Build and Deploy Documentation](https://github.com/CloudyWing/Enumeration/actions/workflows/docfx-publish.yml/badge.svg)](https://github.com/CloudyWing/Enumeration/actions/workflows/docfx-publish.yml)
[![Publish to NuGet](https://github.com/CloudyWing/Enumeration/actions/workflows/nuget-publish.yml/badge.svg)](https://github.com/CloudyWing/Enumeration/actions/workflows/nuget-publish.yml)

**Enumeration** 為[Constants](https://github.com/CloudyWing/Constants) 重新優化的版本，起因是看到 MSDN「[使用列舉類別，而非列舉類型](https://learn.microsoft.com/zh-tw/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/enumeration-classes-over-enum-types)」這篇文章，覺得原本的命名有些不適當，所以重建一個 Repository，後面不知不覺就幾乎整個重寫了...。

**Enumeration**，為將列舉類別重複的程式碼整理成 `EnumerationBase<TEnum, TValue>` 的抽象類別，繼承實作的方法請參考 Examples。

## Supported Frameworks

- .NET Standard 2.0
- .NET Framework 4.5
- .NET 10

## Abstract Enumerations

目前提供以下 Abstract Enumerations 提供繼承：

- EnumerationBase：最底層的 Abstract Enumeration，如 `Guid` 之類未實作 `IConvertible`，可繼承此 Enumeration。
- ConvertibleEnumeration：有實作 `IConvertible` 的 Enumeration，可用在需要 `IConvertible` 轉型的地方，如 `SqlParameter` 之類的 `DbParameter` 有設定 `DbType` 時，會使用 `IConvertible` 將 Value 轉換成對應型別。
- Numeric Enumerations：此類 Enumeration 皆有繼承 `ConvertibleEnumeration` 與有指定 Value Type，並且在使用 `==`、`!=`、`>`、`<`、`>=`、`<=` 和 `Equals` 等 Operator 和 Method 時，Enumeration 與數值型別的執行結果，大致等同於 Value 與數值型別的執行結果，目前有定義以下 Numeric Enumerations：
  - CharEnumeration。
  - ByteEnumeration。
  - SByteEnumeration。
  - ShortEnumeration。
  - UShortEnumeration。
  - IntEnumeration。
  - UIntEnumeration。
  - LongEnumeration。
  - ULongEnumeration。
  - FloatEnumeration。
  - DoubleEnumeration。
  - DecimalEnumeration。

## Examples 與簡單的 API 說明
以下範例的 `TEnum` 表示實際的 Enumeration 型別，`TValue` 表示 Value 型別。
### 實作 Enumeration
#### 簡單寫法
```csharp
/// int 可替換任何 implement  IConvertible 的 type
[Serializable]
public sealed class WeekDay : ConvertibleEnumeration<WeekDay, int> {
    // Constructor 設定成 private
    private WeekDay(int value, string name, string englishName) : base(value, name) {
        EnglishName = englishName;
    }

    public static WeekDay Sunday { get; } = new WeekDay(0, "星期日", nameof(Sunday));
    public static WeekDay Monday { get; } = new WeekDay(1, "星期一", nameof(Monday));
    public static WeekDay Tuesday { get; } = new WeekDay(2, "星期二", nameof(Tuesday));
    public static WeekDay Wednesday { get; } = new WeekDay(3, "星期三", nameof(Wednesday));
    public static WeekDay Thursday { get; } = new WeekDay(4, "星期四", nameof(Thursday));
    public static WeekDay Friday { get; } = new WeekDay(5, "星期五", nameof(Friday));
    public static WeekDay Saturday { get; } = new WeekDay(6, "星期六", nameof(Saturday));

    // 額外擴充的 Property
    public string EnglishName { get; }
}
```
#### 使用 Lazy Initialization
```csharp
/// int 可替換任何 implement  IConvertible 的 type
[Serializable]
public sealed class WeekDay : ConvertibleEnumeration<WeekDay, int> {
    public static readonly Lazy<WeekDay> sunday = new Lazy<WeekDay>(() => new WeekDay(0, "星期日", nameof(Sunday)));
    public static readonly Lazy<WeekDay> monday = new Lazy<WeekDay>(() => new WeekDay(1, "星期一", nameof(Monday)));
    public static readonly Lazy<WeekDay> tuesday = new Lazy<WeekDay>(() => new WeekDay(2, "星期二", nameof(Tuesday)));
    public static readonly Lazy<WeekDay> wednesday = new Lazy<WeekDay>(() => new WeekDay(3, "星期三", nameof(Wednesday)));
    public static readonly Lazy<WeekDay> thursday = new Lazy<WeekDay>(() => new WeekDay(4, "星期四", nameof(Thursday)));
    public static readonly Lazy<WeekDay> friday = new Lazy<WeekDay>(() => new WeekDay(5, "星期五", nameof(Friday)));
    public static readonly Lazy<WeekDay> saturday = new Lazy<WeekDay>(() => new WeekDay(6, "星期六", nameof(Saturday)));

    // Constructor 設定成 private
    private WeekDay(int value, string name, string englishName) : base(value, name) {
        EnglishName = englishName;
    }

    public static WeekDay Sunday => sunday.Value;
    public static WeekDay Monday => monday.Value;
    public static WeekDay Tuesday => tuesday.Value;
    public static WeekDay Wednesday => wednesday.Value;
    public static WeekDay Thursday => thursday.Value;
    public static WeekDay Friday => friday.Value;
    public static WeekDay Saturday => saturday.Value;

    // 額外擴充的 Property
    public string EnglishName { get; }
}
```

#### 繼承 Numeric Enumeration
```csharp
[Serializable]
public sealed class WeekDay : IntEnumeration<WeekDay> {
    public static readonly Lazy<WeekDay> sunday = new Lazy<WeekDay>(() => new WeekDay(0, "星期日", nameof(Sunday)));
    public static readonly Lazy<WeekDay> monday = new Lazy<WeekDay>(() => new WeekDay(1, "星期一", nameof(Monday)));
    public static readonly Lazy<WeekDay> tuesday = new Lazy<WeekDay>(() => new WeekDay(2, "星期二", nameof(Tuesday)));
    public static readonly Lazy<WeekDay> wednesday = new Lazy<WeekDay>(() => new WeekDay(3, "星期三", nameof(Wednesday)));
    public static readonly Lazy<WeekDay> thursday = new Lazy<WeekDay>(() => new WeekDay(4, "星期四", nameof(Thursday)));
    public static readonly Lazy<WeekDay> friday = new Lazy<WeekDay>(() => new WeekDay(5, "星期五", nameof(Friday)));
    public static readonly Lazy<WeekDay> saturday = new Lazy<WeekDay>(() => new WeekDay(6, "星期六", nameof(Saturday)));

    // Constructor 設定成 private
    private WeekDay(int value, string name, string englishName) : base(value, name) {
        EnglishName = englishName;
    }

    public static WeekDay Sunday => sunday.Value;
    public static WeekDay Monday => monday.Value;
    public static WeekDay Tuesday => tuesday.Value;
    public static WeekDay Wednesday => wednesday.Value;
    public static WeekDay Thursday => thursday.Value;
    public static WeekDay Friday => friday.Value;
    public static WeekDay Saturday => saturday.Value;

    // 額外擴充的 Property
    public string EnglishName { get; }
}
```

### 條件判斷
由於 Enumeration 無法像 `enum` 一樣用於 Switch Case，所以提供 Fluent Interface 來簡化寫法。只會執行第一個成立的分支，已有分支執行後，後續以 `Func<bool>` 傳入的條件委派不會再執行。直接傳入的 `bool` 運算式由呼叫端先行求值，列舉清單多載（如 `When(WeekDay.Sunday, WeekDay.Monday)`）也會在呼叫 `When()` 時就比對，這兩種寫法不受短路影響。
```csharp
public void Test(WeekDay week) {
    List<WeekDay> list = new List<WeekDay>();

    week.When(WeekDay.Sunday).Then(() => list.Add(week))
        .When(WeekDay.Sunday, WeekDay.Monday).Then(() => list.Add(week))
        .When(true).Then(() => list.Add(week))
        .When(WeekDay.Sunday).AndWhen(true).Then(() => list.Add(week))
        .When(WeekDay.Sunday).OrWhen(WeekDay.Monday, WeekDay.Tuesday).Then(() => list.Add(week))
        .Default(() => list.Add(week));
    
    /*
    以上寫法約等同如下
    List<WeekDay> list = new List<WeekDay>();

    if (week == WeekDay.Sunday) {
        list.Add(week);
    } else if (week == WeekDay.Sunday || week == WeekDay.Monday) {
        list.Add(week);
    } else if (true) {
        list.Add(week);
    } else if (week == WeekDay.Sunday && true) {
        list.Add(week);
    } else if (week == WeekDay.Sunday || (week == WeekDay.Monday || week == WeekDay.Tuesday)) {
        list.Add(week);
    } else {
        list.Add(week);
    }
    */
}
```

### Operators
`EnumerationBase<TEnum, TValue>` 有定義 `EnumerationBase<TEnum, TValue>` 與 `TEnum` 還有 `EnumerationBase<TEnum, TValue>` 與 `TValue` 之間的 Operators ，Operators 包含了 `Implicit Conversion`、`Explicit Conversion`、`==`、`!=`、`>`、`<`、`>=`、`<=`，需注意 `Explicit Conversion` 找不到對應的 Enumeration 時會 Throw `InvalidCastException`，對應到多個 Value 相同的 Enumeration 時會 Throw `InvalidOperationException`。
```csharp
// i is 1
int i = WeekDay.Monday;

// 因為有可能會失敗或資訊遺失，所以要使用 `Explicit Conversion`，weekDay is Monday
WeekDay weekDay = (WeekDay)1;

// result is true
bool result = WeekDay.Monday == 1;

// 反過來寫結果相同，result is true
bool result = 1 == WeekDay.Monday;
```

### Static Methods
`EnumerationBase<TEnum, TValue>` 有定義以下 Static Methods，這邊直接用範例說明，在使用 `Parse()` 時需注意，若找不到對應的 Enumeration，會 Throw `EnumerationNotFoundException`，所以非確定 Enumeration 存在時，請使用 `TryParse()`。
```csharp
// 取得全部的 `WeekDay` Instance，每次呼叫回傳同一個唯讀集合
IEnumerable<WeekDay> weekDays = WeekDay.GetAll();
IReadOnlyList<WeekDay> weekDayList = WeekDay.GetAllAsReadOnly();
int count = WeekDay.GetCount();

// 取得全部 Value / Name
IEnumerable<int> values = WeekDay.GetValues();
IEnumerable<string> names = WeekDay.GetNames();

// isDefined is true
bool isDefined = WeekDay.IsDefined(1);

// parsedDay is Monday
WeekDay parsedDay = WeekDay.Parse(1);

// 若找不到就回傳指定的預設值，fallbackByValue is Sunday
WeekDay fallbackByValue = WeekDay.ParseOrDefault(9, WeekDay.Sunday);

// foundByValue is true，dayByValue is Monday
bool foundByValue = WeekDay.TryParse(1, out WeekDay dayByValue);

// 以 Name 查找，上方範例的 Name 為「星期一」，dayByName is Monday
WeekDay dayByName = WeekDay.ParseName("星期一");

// 若找不到就回傳指定的預設值，fallbackByName is Sunday
WeekDay fallbackByName = WeekDay.ParseNameOrDefault("Holiday", WeekDay.Sunday);

// foundByName is true，parsedByName is Monday
bool foundByName = WeekDay.TryParseName("星期一", out WeekDay parsedByName);

// isDefinedName is true
bool isDefinedName = WeekDay.IsDefinedName("星期一");

// Name 為英文時，可傳入參數來忽略大小寫，例如 Status 的 Name 為 "Active"，activeStatus is Active
Status activeStatus = Status.ParseName("active", true);
```

### 型別判斷
目前提供以下 `Type` 的 Extension Methods 來取得 Enumeration 的型別資訊：
- `IsEnumeration()`：判斷是否有實作 `IEnumeration<TEnum, TValue>`。
- `GetEnumerationTypes()`：取得型別實作的 `IEnumeration<TEnum, TValue>` 介面型別，回傳 `IEnumerable<Type>`。
- `GetEnumerationValueTypes()`：取得上述介面的 `TValue` 型別，回傳 `IEnumerable<Type>`。

### 集合相關的擴充方法
目前 `IEnumerable<IEnumeration<TEnum, TValue>>` 提供以下 Extension Methods：
- `ContainsValue(TValue value)`：判斷集合裡是否有 `Value` 和參數 `value` 相同的 Enumeration。
- `ContainsName(string name, bool ignoreCase = false)`：判斷集合裡是否有 `Name` 和參數 `name` 相同的 Enumeration。
- `TryGetValue(string name, out TValue value)` / `TryGetValue(string name, bool ignoreCase, out TValue value)`：依名稱取得對應的 `Value`。
- `TryGetName(TValue value, out string name)`：依 Value 取得對應的 `Name`。
- `OfValue()`：取得 `IEnumerable<TValue>`。
- `OfName()`：取得 `IEnumerable<string>` based on Enumeration `Name`。
- `ToValueArray()`：取得 `TValue[]`。
- `ToNameArray()`：取得 `string[]` based on Enumeration `Name`。
- `ToValueList()`：取得 `IList<TValue>`。
- `ToNameList()`：取得 `IList<string>` based on Enumeration `Name`。
- `ToDictionary()`：取得 Key 為 Enumeration `Value`、Value 為 Enumeration `Name` 的 `IDictionary`。
- `ToNameValueDictionary()`：取得 Key 為 Enumeration `Name`、Value 為 Enumeration Value 的 `IDictionary`。

實際使用時，這些 API 很適合拿來做查找表或 UI 選項：
```csharp
IEnumerable<IEnumeration<WeekDay, int>> days = WeekDay.GetAll();

bool hasMonday = days.ContainsName("星期一");
bool foundValue = days.TryGetValue("星期五", out int fridayValue);
bool foundName = days.TryGetName(0, out string firstDayName);

IDictionary<int, string> valueNameMap = days.ToDictionary();
IDictionary<string, int> nameValueMap = days.ToNameValueDictionary();
```

### 成員探索規則
`Parse()`、`GetAllAsReadOnly()` 等方法在第一次呼叫時，會探索直接宣告在型別上、可讀取的 public static 屬性；`GetAll()` 回傳延遲讀取的集合，第一次讀取該集合時才探索：
- 回傳既有實例的別名屬性（例如 `public static WeekDay Default => Sunday;`）不會產生新成員。
- 標註 `[EnumerationIgnore]` 的屬性不參與探索。
- 不要在 Enumeration 的 static 初始化過程中觸發成員探索（例如呼叫 `Parse()`、`GetAllAsReadOnly()`，或讀取 `GetAll()` 回傳的集合），此時尚未初始化的成員仍為 `null`，會 Throw `InvalidOperationException`。

### 序列化與轉換
- 基底類別標註 `[Serializable]` 並實作 `IObjectReference`，`BinaryFormatter`（.NET Framework）與 `DataContractSerializer` 反序列化時會回傳已宣告的實例。
- `CloudyWing.Enumeration.Json` 套件提供 `EnumerationJsonConverter<TEnum, TValue>` 與 `EnumerationJsonConverterFactory`，可選擇以 Value 或 Name 序列化。
- `EnumerationTypeConverter.Register<TEnum, TValue>()` 註冊 `TypeConverter`，供 ASP.NET Core model binding 與設定繫結使用。
- .NET 10 目標實作 `IParsable<TEnum>` 與 `ISpanParsable<TEnum>`，可由 Name 或 Value 文字解析。

```csharp
JsonSerializerOptions options = new() {
    Converters = { new EnumerationJsonConverterFactory(EnumerationJsonFormat.Name) }
};

// "星期一"
string json = JsonSerializer.Serialize(WeekDay.Monday, options);

EnumerationTypeConverter.Register<WeekDay, int>();
```

### Analyzer
`CloudyWing.Enumeration.Analyzers` 套件在編譯時檢查列舉宣告，三條規則的類別皆為 `Design`，預設啟用，嚴重度為 Warning：
- `ENUM001`：兩個成員宣告相同的 Value。修正方式為改成唯一的 Value。
- `ENUM002`：兩個成員宣告相同的 Name。修正方式為改成唯一的 Name。
- `ENUM003`：非抽象列舉宣告 public 建構子。修正方式為將建構子改成 `private`。

Analyzer 以 `Microsoft.CodeAnalysis.CSharp` 4.8.0 建置，需要 Roslyn 4.8 以上的編譯器（Visual Studio 2022 17.8 以上，或 .NET SDK 8.0.100 以上）。各規則的觸發條件與檢查範圍請參考[進階用法](./docs/articles/advanced-usage.md#analyzer)。

## Packages

| 套件 | 說明 |
| --- | --- |
| `CloudyWing.Enumeration` | 列舉基底類別、查找 API、Fluent 條件判斷與 `TypeConverter`，支援 .NET Standard 2.0、.NET Framework 4.5 與 .NET 10。 |
| `CloudyWing.Enumeration.Calendars` | 月份（`Month`）與星期（`WeekDay`）列舉，支援循環位移運算，目標框架同核心套件。 |
| `CloudyWing.Enumeration.Json` | System.Text.Json 轉換器，支援 .NET Standard 2.0 與 .NET 10；.NET Standard 2.0 目標相依 `System.Text.Json` 10.0.16 以上。 |
| `CloudyWing.Enumeration.Analyzers` | Roslyn Analyzer，編譯時偵測重複 Value、重複 Name 與 public 建構子；目標框架為 .NET Standard 2.0，編譯器需求見 [Analyzer](#analyzer)。 |

各套件以 NuGet 安裝：
```bash
dotnet add package CloudyWing.Enumeration
dotnet add package CloudyWing.Enumeration.Calendars
dotnet add package CloudyWing.Enumeration.Json
dotnet add package CloudyWing.Enumeration.Analyzers
```

`Json` 與 `Analyzers` 套件的使用方式請參考[進階用法](./docs/articles/advanced-usage.md)。

## Documentation

完整文檔請參考：<https://cloudywing.github.io/Enumeration/>

或查看以下主要文章：

- **[入門指南](./docs/articles/getting-started.md)**
- **[核心概念](./docs/articles/core-concepts.md)**
- **[查找與探索](./docs/articles/lookup-and-discovery.md)**
- **[進階用法](./docs/articles/advanced-usage.md)**

## License
This project is MIT [licensed](./LICENSE.md).
