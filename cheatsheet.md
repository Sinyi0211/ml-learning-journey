# pandas 語法小抄（SQL 對照）

> Day 5～11 學過的語法。寫程式時放在旁邊查，不用硬背。

## 3 條基本規則

| 符號 | 意思 | 例子 |
|---|---|---|
| `()` | **叫它做事**（`.動作` 後面一律接 `()`） | `df.head()`、`df.groupby("city")` |
| `[]` | **拿東西出來**（選欄位、篩選列） | `df["city"]`、`df[df["amount"] >= 500]` |
| `"` | **這是名字或文字，不是變數** | `"city"`、`"台北"`、`"sum"` |

---

## 讀資料、看資料

```python
import pandas as pd

df = pd.read_csv("data/olist/olist_orders_dataset.csv")

df.head()          # 前 5 列            SQL: SELECT * ... LIMIT 5
df.shape           # (幾列, 幾欄)
df.dtypes          # 每欄的型別
df.describe()      # 數字欄位的統計摘要（平均、中位數、最大、最小）
len(df)            # 幾列               SQL: COUNT(*)
```

## SELECT：選欄位

```python
df["city"]                      # 選 1 欄 → Series
df[["order_id", "amount"]]      # 選多欄 → 兩層 [[ ]]
```

## WHERE：篩選列

```python
df[df["amount"] >= 500]                                   # WHERE amount >= 500
df[(df["city"] == "台北") & (df["amount"] >= 500)]         # AND → &，每個條件加 ()
df[(df["city"] == "台北") | (df["city"] == "高雄")]         # OR  → |
df[df["city"].isin(["台北", "高雄"])]                        # IN
df[df["name"].isna()]                                     # IS NULL
```

⚠️ `df[條件]` 本身就會「只留下 True 的列」，**不用**再加 `== "True"`。
⚠️ 比較用 `==`（兩個等號）；`=` 是「指定值」。

## ORDER BY / LIMIT

```python
df.sort_values("amount", ascending=False)           # ORDER BY amount DESC
df.sort_values("amount", ascending=False).head(3)   # ... LIMIT 3
```

| 排序的對象 | 寫法 |
|---|---|
| **DataFrame**（多欄，例如 `.agg()` 的結果） | `.sort_values("欄位名", ascending=False)` |
| **Series**（一欄，例如 `groupby()["x"].sum()` 的結果） | `.sort_values(ascending=False)` |

⚠️ `sorted()` 是 Python list 用的，會把 pandas 的標籤丟掉。pandas 一律用 `.sort_values()`。
⚠️ 排序結果要**存回變數**才會保留：`ranked = df.sort_values(...)`

## GROUP BY

```python
# 一個統計值
df.groupby("city")["amount"].sum()          # SUM(amount) GROUP BY city
df["city"].value_counts()                   # COUNT(*) GROUP BY city，自動由大到小

# 多個統計值：新名字=("舊欄位", "怎麼算")
report = df.groupby("city").agg(
    order_cnt=("order_id", "count"),
    total_amount=("amount", "sum"),
    avg_amount=("amount", "mean"),
)

# 讓分組欄位變回一般欄位
report = df.groupby("city").agg(...).reset_index()
```

| 統計方式 | SQL |
|---|---|
| `"count"` | `COUNT()`，數有幾列 |
| `"sum"` | `SUM()` |
| `"mean"` | `AVG()` |
| `"min"` / `"max"` | `MIN()` / `MAX()` |
| `.nunique()` | `COUNT(DISTINCT ...)` |

⚠️ `.agg()` **裡面**用舊欄位名稱；`.agg()` **之後**只能用新名字。
⚠️ 「幾件 / 幾筆」用 `count`；`sum` 是把數字加起來（`order_item_id` 1+2+3 = 6 ❌）。

## JOIN

```python
pd.merge(orders, customers, on="customer_id", how="left")    # LEFT JOIN
pd.merge(orders, customers, on="customer_id", how="inner")   # INNER JOIN
```

⚠️ JOIN 之前：右邊表的 `len()` 和 key 的 `.nunique()` 一樣嗎？
不一樣 → 會膨脹 → 先 `groupby` 成每個 key 一列再 JOIN。

## 新增欄位 vs 變數

```python
df["amount"] = df["qty"] * df["price"]                  # 每列都不一樣 → 欄位
snapshot = df["order_purchase_timestamp"].max()         # 只有一個值 → 變數
```

## 日期

```python
df["ts"] = pd.to_datetime(df["ts"])          # 文字 → 日期（一定要先轉）
cutoff = pd.Timestamp("2018-03-01")          # 自己指定一個日期

df[df["ts"] >= "2018-01-01"]                 # 和日期比大小
(較晚的日期 - 較早的日期).dt.days             # 相減 → 只取天數
# 例：(cutoff - train["last_purchase"]).dt.days
```

⚠️ 相減的部分要用 `()` 包起來，再接 `.dt.days`。

## 數空值

```python
df["x"].isna().sum()          # 有幾個空值（True 當成 1 加總）
```

---

## 流程檢查表

1. 讀資料 → 看 `.shape`、`.head()`
2. JOIN 之前 → 比較右邊表的 `len()` 和 key 的 `.nunique()`
3. 如果會膨脹 → 先 groupby 成每個 key 一列
4. JOIN 完 → 列數有沒有變？用 `.isna().sum()` 看有沒有對不上的空值
5. 篩選掉不需要的資料（例如取消的訂單）
6. 依 `customer_unique_id` 分組 → 每個人一列
7. 只有一個值（例如快照日）→ 變數
8. 每個人都不一樣 → 欄位
9. 用 `.describe()` 看統計摘要
10. shape 對 ≠ 內容對 → 用 `.head()` 看數字合不合理

## 做 ML 訓練資料時（Day 11）

- 特徵 **X**：只用**切點之前**的資料算（recency 也用切點當基準）
- 標籤 **y**：切點之後一段期間內有沒有發生（例如 180 天內有沒有回購）
- 問自己：「站在切點那天，拿得到這個資料嗎？」拿不到 → **資料洩漏**

## notebook 小提醒

- 一格只會自動顯示**最後一行**，想看多個結果用 `print()`
- 前面的格子改了，**後面的格子要重跑**
- `x = f(x)` 這種「存回自己」的格子不要單獨重跑
