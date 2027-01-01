# 分钟线收盘价阈值回测 · 1-Minute Close Price Backtest

[中文](#中文) · [English](#english)

## 中文

**过去 `k` 分钟的收盘价涨幅超过多少时买入，持有一分钟后卖出，累计净利润最高？**

本项目只读取分钟线的 `close` 列。默认比较相邻两根分钟线的收盘价，分别计算 **0 到 2299** 这 2300 个整数阈值下的累计净利润，输出净利润最高的阈值及对应金额。

### 先跑一个示例

在项目根目录执行以下命令。内置示例无需下载行情数据。

```bash
python -m pip install -r requirements.txt
python backtest.py --demo
```

示例中连续六分钟的收盘价依次为 `100 → 101 → 99 → 103 → 106 → 105`。按默认参数计算，**最佳阈值为 3，累计净利润为 2.791**。

| 阈值 | 触发买入的收盘价 | 交易次数 | 累计净利润 |
| --- | --- | ---: | ---: |
| 0 | 101、103、106 | 3 | −0.620 |
| 1 或 2 | 103、106 | 2 | 1.580 |
| **3** | **103** | **1** | **2.791** |
| 4 至 2299 | 无 | 0 | 0.000 |

为什么阈值 3 的表现最好？从 99 涨到 103，价差为 4，超过阈值 3，于是在 103 买入，下一分钟在 106 卖出。扣除买卖两次手续费，净利润为 `106 − 103 − (103 + 106) × 0.001 = 2.791`。

从 103 涨到 106 时，价差刚好等于 3，**不触发买入**。阈值为 1 或 2 时则会在 106 再买入一次，下一分钟在 105 卖出，这笔亏损拉低了累计净利润。

### 回测规则

设 `close[t]` 为第 `t` 根分钟线的收盘价，`i` 为待测试的阈值。

1. **比较收盘价**。计算 `change = close[t] - close[t-k]`。价差保留正负号，单位与价格相同。
2. **判断是否买入**。仅当 `change > i` 时，以 `close[t]` 买入一个单位。
3. **下一根分钟线卖出**。以 `close[t+1]` 卖出。单笔净利润为 `卖出价 - 买入价 - (买入价 + 卖出价) × fee`。
4. **比较累计净利润**。对每个阈值分别累加所有交易的净利润。没有交易时记为 0，多个阈值并列时取最小值。

`k` 决定比较哪两根分钟线，`n` 决定测试多少个阈值。例如，`k=5` 时比较当前收盘价与 5 根线之前的收盘价，持仓时间仍为一根线。

### 使用自己的分钟线数据

准备按时间从早到晚排列的 CSV 文件，至少包含 `k + 2` 行数据和一列名为 `close` 的有效数值。程序按行计算，运行前请检查缺失或重复的分钟。只有数据连续时，`k` 行才对应 `k` 分钟。

```bash
python backtest.py --csv merged.csv --k 1 --n 2300 --fee 0.001
```

| 参数 | 默认值 | 含义 |
| --- | --- | --- |
| `--csv` | `merged.csv` | 本地行情文件，也可传入 `merged.csv.gz` |
| `--k` | `1` | 比较两个收盘价时向前回看的行数 |
| `--n` | `2300` | 从 0 开始测试的整数阈值数量，最大阈值为 `n - 1` |
| `--fee` | `0.001` | 单边手续费率，默认买入和卖出各收 0.1% |

### 计算方式与结果解读

价差为 4 的交易会同时计入阈值 0、1、2、3。程序用 PyTorch 的 `scatter_add_` 按每笔交易满足的阈值数量汇总净利润，再反向累加，一次得到所有阈值的结果。计算使用 `float64`，有可用的 CUDA 设备时使用 GPU，否则使用 CPU。

结果是这段历史数据上每次交易一个单位的累计净利润。回测假设可以按信号出现时的收盘价成交，未计入滑点和成交延迟。如果最高净利润为 0，请留意最优阈值可能没有触发过交易。

---

## English

**Which price-rise threshold over the past `k` minutes yields the highest cumulative net profit when each trade lasts one minute?**

This project reads only the `close` column of one-minute bars. By default, it compares consecutive closes, evaluates **2,300 integer thresholds from 0 through 2,299**, and reports the threshold with the highest cumulative net profit and the profit earned.

### Run the demo

Run these commands from the project root. The demo uses built-in prices and requires no market data download.

```bash
python -m pip install -r requirements.txt
python backtest.py --demo
```

The six consecutive closes are `100 → 101 → 99 → 103 → 106 → 105`. With the default settings, **threshold 3 earns the highest cumulative net profit of 2.791**.

| Threshold | Entry prices | Trades | Cumulative net profit |
| --- | --- | ---: | ---: |
| 0 | 101, 103, 106 | 3 | −0.620 |
| 1 or 2 | 103, 106 | 2 | 1.580 |
| **3** | **103** | **1** | **2.791** |
| 4 through 2,299 | None | 0 | 0.000 |

Why does 3 win? The rise from 99 to 103 is 4, which exceeds 3. The strategy buys at 103 and sells one minute later at 106. After fees on both sides, the trade earns `106 − 103 − (103 + 106) × 0.001 = 2.791`.

The next rise, from 103 to 106, equals 3 exactly, so **the strategy skips that entry** at threshold 3. Thresholds 1 and 2 both trigger another purchase at 106, followed by a sale at 105. That loss reduces cumulative net profit.

### Backtest rules

Let `close[t]` be the closing price of bar `t` and `i` the threshold under consideration.

1. **Compare closes.** Compute `change = close[t] - close[t-k]`. This signed difference uses the same units as the price.
2. **Enter a trade.** Buy one unit at `close[t]` only if `change > i`.
3. **Exit on the next bar.** Sell at `close[t+1]`. Net profit per trade is `exit - entry - (entry + exit) × fee`.
4. **Rank the thresholds.** Sum net profit across all trades for each threshold. A threshold with no trades earns zero. Ties go to the lowest threshold.

`k` sets the lookback, while `n` sets the number of thresholds. For example, with `k=5`, the strategy compares the current close with the close five bars earlier and still holds each position for one bar.

### Use your own minute bars

Supply a CSV file in chronological order with at least `k + 2` data rows and a numeric column named `close` containing only finite values. The program counts rows, so check for missing or duplicate minutes first. A lookback of `k` rows spans exactly `k` minutes only when the bars are consecutive.

```bash
python backtest.py --csv merged.csv --k 1 --n 2300 --fee 0.001
```

| Option | Default | Meaning |
| --- | --- | --- |
| `--csv` | `merged.csv` | Local price file. Gzip files such as `merged.csv.gz` also work. |
| `--k` | `1` | Number of bars to look back when comparing closes |
| `--n` | `2300` | Number of integer thresholds, from 0 through `n - 1` |
| `--fee` | `0.001` | Fee per side, charged at 0.1% on entry and again on exit by default |

### Computation and interpretation

A rise of 4 qualifies for thresholds 0, 1, 2, and 3. PyTorch’s `scatter_add_` groups trade profits by how many thresholds each rise clears. A reverse cumulative sum then gives the totals for all thresholds. The program uses `float64` on a CUDA GPU when available and falls back to the CPU.

The result is cumulative net profit over the supplied sample for trades of one unit each. The backtest assumes execution at the signal bar’s close and excludes slippage and execution delays. If the highest profit is zero, the winning threshold may have triggered no trades.
