# FX Spot Intraday 数据源调研

> 调研日期：2026-11-22
> 范围：**FX spot** 的 intraday（分钟级及以下）数据源，比较 **历史深度** 与 **频率/粒度**。
> 本文档仅为选型调研，尚未落地任何下载代码。

---

## 0. 结论先行

做 FX spot intraday 数据，主流是两条路线，**不要混在一起比较**：

| 路线 | 代表 | 频率 | 深度 | 覆盖 |
|---|---|---|---|---|
| **A. 免费 tick / M1 深历史** | Dukascopy / HistData / TrueFX | tick、S1、M1+ | **2000 / 2003 → 今天** | 主要货币对 + 交叉盘 |
| **B. 有 API key 的分钟级** | OANDA practice / Alpaca / Twelve Data | M1 起（部分 S5） | 实际多为 **1–3 年** | 1000+ 对，宽但浅 |

**核心陷阱**：免费"API"几乎都把 intraday 历史截断了；而免费"下载站"（Dukascopy / HistData）反而有 20+ 年深度，只是要自己下载 + 聚合。
→ **主数据走 A 路线，API 只用来补当天增量或做 sanity check。**

---

## 1. A 路线：免费深度档（推荐作为主数据源）

| 源 | 最早数据 | 频率 | bid/ask | 品种数 | 获取方式 | 注意 |
|---|---|---|---|---|---|---|
| **Dukascopy** `.bi5` | tick 多数对 **2003-05 起**（EURUSD 2003-05、GBPUSD 2003-05-04、AUDJPY 2003-11-29、AUDCAD 2005-12-26、AUDNZD 2006-12-08）；日线回溯到 **1986**（部分工具报 1973） | tick、S1、M1–H1、日/月 | ✅ 真 bid/ask + tick volume | **~1500+**（FX ~300、金属 50+，另有 CFD 股票/指数/加密） | 免费无 key，HTTP 直下 `datafeed.dukascopy.com/datafeed/{symbol}/{YYYY}/{MM}/{DD}/{HH}h_ticks.bi5` | 逐小时文件，需并发下载；各品种起始日不同 |
| **HistData.com** | EURUSD tick **2000** 起 | M1 + tick | ✅ | ~66（含 XAU/XAG、WTI、指数） | 按月 ZIP，无需注册 | **时间戳是 EST 不是 UTC**；完整下载要拼几千个 zip |
| **TrueFX** (Integral) | **2009-05** 起 | tick（bid/ask） | ✅ 银行间实盘 | ~15 主流对 | 免费注册，按月 zip，URL 规律固定 | 覆盖窄，只有 majors |
| **FXAbsolute** | **2021 → 今** | 已聚合 M1 | ❌ 只有 mid | 15 个品种（28.4M bars） | 免费无 key，有 MCP server | 自称继承 Dukascopy 的缺口；**无 spread**，不适合 <10 pip 策略 |
| **QuantConnect Forex** | **2007-01** 起（72 对） | tick → 任意粒度 | ✅（源自 OANDA / FXCM） | 72 对 | 平台免费回测 / LEAN 本地下载 | 取数要过 LEAN，批量拉取较绕 |
| **Scalar Field** | 声称 **2003-01-02** | 日线 + 分钟/小时 | 声称源自 bid/ask | **1750+** | 免费，`C:EURUSD`，Python `scalarlib.getOHLCV()` | ⚠️ 营销页数据，**intraday 实际回溯到哪天需实测** |

**配套社区工具**：`dukascopy-node`（Node CLI，支持 tick/s1/m1 → csv）、`bhd-dukascopy`（查每品种各周期起始日）、`dukascopy-downloader`（Python）、`digdigdig3`（Rust）。

---

## 2. B 路线：API 档（分钟级）

| API | 频率 | 声称深度 | 免费层真相 | 关键门槛 |
|---|---|---|---|---|
| **OANDA v20** | S5 / M1 / M2 / M4 / M5 / M10 / M15 / M30 / H1…（共 21 档） | **2005 起** | 免费 = 免费 practice account，无 API 订阅费 | `/pricing/range` 每请求 **~5000 条上限**；⚠️ 细粒度（S5/M1）实际保留窗口需实测，官方文档未明确 free 账户截断规则 |
| **Alpaca Forex** | 1Min bars + 5Sec / 1Day rates | 官方"到 2016"（股票口径） | Basic：200 req/min、**15 分钟延迟** | `v1beta1/forex/bars`，符号 `EUR/USD`；**forex 是否在 Basic 覆盖范围不明确**，起点也需实测；数据源是 FXCM / OTC |
| **Twelve Data** | 1min 起 | 声称 **20+ 年**，1300+ 对 | 800 credits/day、8 req/min、**禁商用** | 最省事的"拿 key 就用" |
| **Polygon / Massive** | 1min aggs | Starter $29 起才有 intraday | Basic 5 calls/min、**EOD only、~2 年** | 免费层基本拿不到分钟级 |
| **Alpha Vantage** `FX_INTRADAY` | 1 / 5 / 15 / 30 / 60min | 20 年（指日线） | **25 req/day**，intraday 只给近期 compact 数据 | 完整 intraday 历史要 premium |
| **iTick** | 分钟级 | 2009 起 | Basic 5 calls/min、**仅 2 年历史** | 要 10 年分钟级得买 Starter |
| **FMP** forex intraday | 1min / 5min | intraday 深度有限、偏实时 | 需 key | 不适合做 10 年分钟级回测 |
| **Trading Economics** | 日内 OHLC（单交易日内） | — | 试用 100k points / 100 req | **5 symbols/call、10k rows/call**，~$199/mo 起；**完全没有 tick** |

### 只有日线 / 参考价（做基准和长历史校验，别拿来回测）

- **Frankfurter** — 日线回溯到 1948，免费无 key
- **FRED** — 日线，宏观/汇率参考
- **FxFeed** — 免费层含 1999 起历史 + 任意 base + 小时级
- **Open Exchange Rates** — 1999 起历史**在付费层**（~$12/mo），免费层仅当前汇率
- **exchangerate.dev** — 1999 起历史在 Plus/Pro（$39/mo）
- **Fixer** — 1999 起，Basic $14.99/mo

### 机构 / 付费 tick

LSEG / Bloomberg B-PIPE、ICE、Refinitiv DataScope；或 Massive $29–199/mo。

---

## 3. 会毁掉回测的坑

1. **mid-price vs bid/ask**：FXAbsolute、Scalar、Twelve Data、OANDA 大多只给 mid OHLC，**没有 spread**。Dukascopy / TrueFX / HistData 有真 bid/ask。做 <5 pip 策略必须用后者。
2. **MT4/MT5 的 "tick data" 大多是按 M1 插值合成的**，不可信。FXAbsolute 的 M1 同样是继承 Dukascopy 的缺口。
3. **时区与 bar 边界**：HistData 用 **EST**（不是 EDT），Dukascopy 用 UTC；各家 1 分钟 bar 归属哪一分钟也不同。混源前必须统一到 UTC 并对齐边界。
4. **"spot" 的口径**：Alpaca / QuantConnect 源自 FXCM、OANDA 的 OTC feed，与 ECN 真实 interbank 在小币对、节假日 gap 上有差异。Dukascopy / TrueFX 更接近 interbank。
5. **FX 没有真实 volume**：Dukascopy 的 volume 是 tick count（可用），其他源的 OHLCV 里 V 基本无意义。
6. **免费层的 history 截断是隐形的**（Alpha Vantage / iTick / Polygon 最典型），不要相信标注的 "20 年历史"。

---

## 4. 建议的落地路线（针对 `data/mktdata/fx/`）

- **主仓库**：Dukascopy tick → 落 Parquet / Polars，本地聚合成 M1/M5/…，2003 至今，带 bid/ask。建议目录结构 `data/mktdata/fx/dukascopy/{symbol}/{timeframe}/`。
- **加速 + 交叉校验**：HistData 的 M1（EURUSD 从 2000）直接下，别全量重算；FXAbsolute 的 2021+ M1 当 benchmark 比对。
- **日线长历史**：Dukascopy d1，或 FRED / Frankfurter。
- **当天增量 & 实时**：OANDA practice（或 Alpaca）拉当天 + live quote 增量落盘，形成 daily incremental pipeline。
- **原型期**：Scalar Field / Twelve Data 拿 key 就跑，别先做下载器。

---

## 5. 待拍板 / 待实测

### 需要拍板
1. **要不要 bid/ask**？
   - 要 → 只能走 Dukascopy / TrueFX / HistData 自己建库
   - 不要 → 直接用 Twelve Data / Scalar Field / OANDA，省 ~90% 工程量
2. **需要多少品种**？7 个 majors 还是 300 个交叉盘？
   - 直接决定下载量（Dukascopy 全品种全历史 tick = TB 级；major-only M1 = GB 级）

### 需要实测（本机 WebFetch 被网络策略拦截，以下厂商口径未能直连验证）

建议先花半天做三个探针：
1. 拉 Dukascopy EURUSD 2003 年某个交易日的 tick，确认 `.bi5` 可达性与起始日
2. 拉 Scalar Field 最早可得的分钟数据，确认 intraday 真实深度
3. 用 OANDA free account 拉最早 M1，确认细粒度保留窗口

预期需要校准的点：
- Scalar Field 的 intraday 起始日期
- OANDA free/practice 账户的 S5/M1 历史保留窗口
- Alpaca forex 分钟线的实际起始日期
- QuantConnect forex 各品种的起始日

---

## 参考链接

**免费深度档**
- [dukascopy-node — Historical market tick and OHLC Data Download Tool](https://www.dukascopy-node.app/)
- [Downloading tick data — dukascopy-node](http://www.dukascopy-node.app/downloading-tick-data)
- [Dukascopy DataFeed Guide — TheoryCraft](https://theorycraft-trading.ai/en/docs/guides/dukascopy)
- [HistData.com — Free Forex Historical Data](https://www.histdata.com/?area=downloads)
- [HistData F.A.Q.](https://histdata.com/f-a-q/)
- [philipperemy/FX-1-Minute-Data](https://github.com/philipperemy/FX-1-Minute-Data)
- [TrueFX tick data（镜像页）](https://wwww.spreadsheet1.com/truefx.html)
- [FXAbsolute — Where to Get Free M1 Forex Data](https://fxabsolute.com/where-to-get-free-m1-forex-data)
- [FXAbsolute — Free Forex Candle Data (M1 OHLC)](https://fxabsolute.com/free-forex-candle-data-download)
- [FXAbsolute — MCP Server for Forex Data](https://fxabsolute.com/mcp-server-forex-data)
- [Scalar Field — Forex OHLCV](https://scalarfield.io/docs/market-data/forex-ohlcv)
- [QuantConnect — Forex dataset](https://www.quantconnect.com/docs/v2/cloud-platform/datasets/quantconnect/forex)
- [Where can someone get free high frequency tick forex data? — Quant SE](https://quant.stackexchange.com/questions/34919/where-can-someone-get-free-or-very-cheap-high-frequency-tick-forex-data)

**API 档**
- [OANDA — REST API（历史定价回溯至 2005）](https://www.oanda.com/au-en/trading/platforms/rest-api/)
- [OANDA Pricing API reference](https://apis.io/apis/oanda/oanda-pricing-api)
- [Alpaca — Historical rates for currency pairs](https://docs.alpaca.markets/reference/rates-1)
- [Alpaca Data Timeline support](https://alpaca.markets/support/alpaca-data-timeline)
- [Twelve Data — Free Forex API](https://twelvedata.com/forex)
- [Polygon.io Free Tier Limits](https://aifinhub.io/articles/polygon-io-free-tier-limits)
- [Alpha Vantage API Documentation](https://www.alphavantage.co/documentation)
- [Trading Economics — Markets Intraday Data](https://docs.tradingeconomics.com/markets/intraday)
- [Trading Economics — API Rate Limits](https://docs.tradingeconomics.com/get_started/rate-limits/)
- [FMP — Forex Intraday 1 Min](https://financialmodelingprep.com/developer/docs/stable/forex-intraday-1-min)
- [Open Exchange Rates vs XE](https://exchangerate.dev/compare/openexchangerates-vs-xe)

---

## 本目录的产出

| 文件 | 说明 |
|---|---|
| `quantconnect.py` | QC FOREX Data → 按天 parquet。**转换器已验证**，但下载阶段走不通（见下） |
| `quantconnect_not_working.md` | QC 下载为什么走不通（付费档 / 免费命令已被删 / OANDA 只有 mid price），含复现命令 |
| `dukascopy.py` | Dukascopy 免费 tick → 按天 parquet，输出格式与 QC 完全一致。**注意 datafeed 的文件标签日期有错位**，脚本内置 `--check-align` 校验 |
| `histdata.py` | HistData 免费 **ASCII tick** → 按天 parquet（真 bid+ask），输出格式与上面两个完全一致。**注意时间戳是带夏令时的纽约时间**（见下节） |
| `coverage_report.py` | 扫描各品种的 parquet，生成 `<pair>/coverage.csv`（逐日状态/根数/缺失原因），把源数据洞和法定休市区分开 |
| `truefx.py` | TrueFX 历史 tick（**需要免费账号**）→ 按天 parquet，输出格式和上面完全一致。时间戳是 **UTC**（已实测确认） |
| `compare_sources.py` | 跨源对账：同一 UTC 日同一分钟比较两个源的 bid/ask（分钟覆盖率 + 价格差的中位数/95 分位/最大值） |

输出统一为：`/shared/data/mkt/intraday/fx/<source>/<pair>/<yyyy-mm-dd>.parquet`
（`timestamp` / `bid` / `ask` 三列，tz-aware UTC）+ 每 pair 一份 `drop_list.csv`
（记录被丢弃的 ask<bid 行）。

> **本机路径**：服务器上是 `/shared/...`，本机（Mac）对应的是
> **`/Users/Shared/data/mkt/intraday/fx/<source>/<pair>/<yyyy-mm-dd>.parquet`**
> （目录 `dukascopy/ histdata/ quantconnect/ truefx/` 已经建好）。
> 原始 zip 缓存在 `/Users/Shared/data/mkt/intraday/fx/_cache/histdata/`。

---

## Dukascopy datafeed 的日期错位（重要，已实测）

**结论：路径 `<YYYY>/<MM>/<DD>` 里的文件装的不是那一天的行情，而是「下一个自然月的同一天」。**

> 2026-11-23 复核：仍然成立。路径日 `2020-01-13` 的文件里是 **2020-02-13**，
> 17:00 UTC 价 1.08478 vs FRED `DEXUSEU` 2020-02-13 = 1.08480，**差 0.20 pip**。

例：`2020/01/03/BID_candles_min_1.bi5` 里装的是 **2020-02-03** 的行情。

### 验证方法

单日匹配不可靠 —— 相邻几天报价常常只差零点几个 pip，会撞；而且剧烈波动期
（2020 年 3 月）17:00 的价格和 FRED 午盘价能差几十个 pip。
所以用**连续多天联合比对**：每个候选偏移 k 都算一遍所有天的平均误差，
真正的偏移会明显优于次优候选。

基准用 FRED 日频（`DEXUSEU` 等，12:00 ET = 17:00 UTC 的报价）+ Yahoo 日线的
最高/最低价做区间包含校验。

### 实测结果

| 路径批次 | 最佳偏移 | 对应内容 | 平均误差 | 次优候选误差 |
|---|---|---|---|---|
| 2020-01-03 ~ 07 | +31 天 | 2020-02 同一天 | **1.16 pip** | 20.85 pip |
| 2020-03-13 ~ 17 | +31 天 | 2020-04 同一天 | **6.08 pip** | 25.24 pip |
| 2020-06-13 ~ 17 | +30 天 | 2020-07 同一天 | **8.76 pip** | 12.45 pip |
| 2025-06-10 ~ 14 | +30 天 | 2025-07 同一天 | **5.93 pip** | 15.40 pip |

偏移天数 = 目标月的天数（1 月 31 天、6 月 30 天），说明规则是**「下一个自然月的同一天」**
而不是固定的 +31 天。

### 第二条独立佐证：空文件

路径日期 +1 个月若落在周末/假日，那个文件就是空的（1888 字节，只有填充行）：

| 路径日期 | +1 个月 | 实际 |
|---|---|---|
| 2020-01-01 | 2020-02-01 | 周六 → 空文件 ✓ |
| 2020-01-08 | 2020-02-08 | 周六 → 空文件 ✓ |
| 2020-02-14 | 2020-03-14 | 周六 → 空文件 ✓ |
| 2025-06-12 | 2025-07-12 | 周六 → 空文件 ✓ |

### 第三条佐证：批内连续

同一批文件内部价格是连续的（`2020/01/02` 的最后一笔 = `2020/01/03` 的第一笔，
分毫不差），说明错的只是「标签」，不是「数据本身」。

### 脚本里怎么处理的

`dukascopy.py` 默认 `--path-months 1`：**要 D 的数据，去取 D-1 个月那个路径的文件**，
输出文件名仍用 D。想自己复核就跑：

```bash
~/dev/env/bin/python dukascopy.py --check-align --source candle \
    --pairs EURUSD --days 2020-02-13,2020-02-14,2020-02-15,2020-02-16,2020-02-17
```

`--check-align` 会连续多天联合打分，打印最佳偏移，并判断它是否正好等于「+1 个自然月」。

### 其它实测结论（同样重要）

| 项 | 结论 |
|---|---|
| tick 文件里的 offset | **相对该小时起点**的毫秒数（不是当天零点）——绝对分钟 = 小时×60 + offset//60000 |
| 日 candle 文件里的 offset | 当天零点起的**秒**数（0..86340，1440 条） |
| candle 的 close | 与「该分钟最后一笔 tick」差 1~4 个最小单位（≤0.04 pip），边界 tick 归属略有差别 |
| 价格刻度 | 5 位小数品种 ÷100000；JPY 对和贵金属 ÷1000 |
| 限流 | **不是硬封禁，是「请求预算 + 冷却」** —— 冷却是**十秒级**不是分钟级（2026-11-29 复核，见下节）。连发几个请求后先 connection reset（curl HTTP 000），再连发 503（nginx "No server is available"），闲置十几秒又恢复 200。→ 默认 8 秒间隔 + 2 线程，撞上 503/reset **全局冷却**（按连续失败次数递增）；单个小时失败只在时间轴留空洞并上报 |
| 周末路径日 | 路径日 +1 个月落到**周六** → 文件是 1888 字节填充行（**0 条活数据**）；落到**周日** → 2775 字节、**118 条活数据**（周日晚 22:00 UTC 的 FX 周末开盘段）。所以「某天没数据」不一定是缺数据，周日是有开盘的 |
| 文件大小 | 工作日 candle 约 10.7 KB；周六 1888 B；周日 2775 B |

### 限流口径的复核：冷却策略才是瓶颈（2026-11-29）

2026-11-28 记的「冷却是分钟级、要闲置几分钟」是**错的**。2026-11-29 重新实测：

| 观测 | 数值 |
|---|---|
| 第一次 503 之后多久能拿到 200 | **11 秒** |
| 成功的请求本身要多久 | **12~27 秒**（服务器自己慢；偶尔 1~2 秒） |
| 老策略（冷 90 秒起、按 2 的幂递增）的吞吐 | **~13 个成功请求/小时** |
| 新策略（按全局连续失败次数递增 15→30→60→120→240→300 秒封顶，成功即清零） | **77 个成功请求/小时** |
| 探测用的参数 | 2 线程 / 全局最小间隔 8 秒 / 客户端超时 30 秒 / 冷却基数 15 秒 |

探测脚本（12 个任务、27 次请求尝试、6.3 分钟）里失败的形态是
`URLError`（连接重置 / 超时）和 `HTTP 503`，**没有 429**（429 只在不带 UA 时出现）。

**结论**：限流不是「一段时间内只能发 N 个请求」这种硬配额，而是
「连着猛打会被临时掐掉，掐掉之后十几秒就恢复」的状态机。
于是正确的策略是**短冷却 + 快速重试**，而不是长冷却 + 长退避 ——
老策略把 6 倍的吞吐白白浪费掉了。

同时修掉两个会**静默丢数据**的问题（2026-11-29）：

1. **「下载失败」和「这天没数据」原来都记成 empty** ——
   `fetch_day` 把异常吞掉返回空列表，`run` 只看「有没有分钟数」，
   于是**下载挂掉的日子被当成「无数据」跳过**，不报错、不重试，
   覆盖率统计看着齐了其实缺了一片。现在 `fetch_day` 多返回一个
   `hard_failed` 标志，失败会进错误列表、能重试。
2. **周六内容日现在直接跳过**（FX 现货周六必然没行情，请求拿回来也是空文件），
   12 个月 × 7 品种能省约 14% 的请求预算。周日**不能**跳（21:00 UTC 后开盘）。

### `--check-align` 的评分 bug（2026-11-23 修）

原来要求 `n == len(probes)`，即**每个**探针日平移后都得在 FRED 里有值。
但探针里混着周末：路径日 `2020-01-16` 平移 +31 天落到 **2020-02-16 周日**，FRED 没值 →
**正确的 +31 候选被整条丢弃**，只剩「4 个探针恰好全是工作日」的 +98 天能进榜，
于是 26 pip 的误差拿了第一，还输出「不是整月」的误导结论。
已改成「过半探针即可」，并单独打印「+1 个自然月」这个预期候选的分数。

### 周末内容日的实测（2020-01-13 ~ 17 一批）

| 路径日 | 文件大小 | 活分钟数 | 内容日 | 17:00 价 vs FRED |
|---|---|---|---|---|
| 2020-01-13 | 11479 B | 1440 | 2020-02-13 (Thu) | 1.08478 vs 1.08480 = **+0.20 pip** |
| 2020-01-14 | 10664 B | 1320 | 2020-02-14 (Fri) | 1.08393 vs 1.08390 = **-0.30 pip** |
| 2020-01-15 | 1888 B | 0 | 2020-02-15 (Sat) | 空文件 |
| 2020-01-16 | 2775 B | 118 | 2020-02-16 (Sun) | 周日开盘段 |
| 2020-01-17 | 10837 B | 1433 | 2020-02-17 (Mon) | FRED 该日无值 |


---

## HistData.com 的实测结论（2026-11-23）

`histdata.py` 已写完并跑通小样本：EURUSD × 1 天 → 1432 根 1 分钟 bid/ask。
下面是踩过的坑和实测数据。

### 下载流程（免注册、免账号）

```
1) GET  https://www.histdata.com/download-free-forex-historical-data/?/ascii/tick-data-quotes/{pair}/{year}/{month}
   -> 页面里有隐藏字段 tk（会话级短 token）和 datemonth（如 202606）
2) POST https://www.histdata.com/get.php
   tk=..., date=2026, datemonth=202606, platform=ASCII, timeframe=T, fxpair=EURUSD
   Referer 必须是上一步的页面 URL
   -> 返回 zip 字节流
```

URL 里的 `?/` 是 WordPress 的 rewrite，**platform 段不能省**
（`?/ascii/tick-data-quotes/...`，少了 `ascii` 会拿到第 1 步的选择页，没有 tk）。

### 粒度：永远是「按月」

年页只是**列出各月的链接**，没有整年文件（早年归档快照里那个整年 zip 已经不提供了）。
月级 zip 约 8~9 MB（EURUSD tick，150 万行左右）。

### 文件格式（官方 Detailed Specification 页）

| 格式 | 内容 |
|---|---|
| `DAT_ASCII_<PAIR>_T_<YYYYMM>.csv` | `YYYYMMDD HHMMSSNNN,Bid,Ask,Volume`（**逗号**分隔，时间戳到**毫秒**） |
| `DAT_ASCII_<PAIR>_M1_<YYYYMM>.csv` | `YYYYMMDD HHMMSS;OPEN;HIGH;LOW;CLOSE;Volume`（**分号**分隔，**只有 bid 侧**） |

想要 1 分钟 **bid+ask** 只能用 tick 聚合（M1 没有 ask）。

### 时区：官方规格写错了 —— 标签是**带夏令时的纽约本地时间**

官方 Detailed Specification 页写的是「Eastern Standard Time，**WITHOUT** Day Light
Savings adjustments」（全年固定 UTC-5）。**实测不成立**，两条独立证据：

1. **NFP 尖峰**：2026-06-05（周五，NFP 发布日）的 tick 爆发落在标签 **08:30** 上。
   按「纽约本地时间」换算 = 08:30 EDT = 12:30 UTC，正是 NFP 公布时刻；
   按固定 EST 换算则是 13:30 UTC（= 9:30 EDT），对不上任何事件。
2. **FRED 午盘价**：`DEXUSEU` 日频值是「12:00 ET 报价」，6 月对应 16:00 UTC。
   按「纽约本地时间」换算后，我们的 16:00 UTC 报价与它**分毫不差**（0.00 pip）；
   固定 EST 口径下 16:00 UTC 差 7.25 pip。冬季（2025-12-17）两者一致，
   差 0.4 pip。

→ 脚本默认 `--tz ny`（America/New_York，DST-aware），`--tz est` 可退回官方口径对照。

### 证书过期（2026-11-21 到期，站点一直没续签）

Let's Encrypt 证书 `notAfter=Nov 21 19:58:49 2026`，curl 直连报
`certificate has expired`。脚本按 `--insecure auto`（默认）处理：
**只在报错明确是「过期」时才降级为不校验**，主机名不符之类的错误照常抛。

### ⚠️ 价格两列的顺序在历史上变过，而且**按本地日**变（踩过坑，务必知道）

官方 Detailed Specification 页写 ASCII tick 的行字段是
`DateTime Stamp, Bid Quote, Ask Quote, Volume`。**但这只是后来的样子**。
实测（按本地日逐日统计「f2<f3」和「f2>f3」的行数）：

| 月份 | Ask,Bid 的日 | Bid,Ask 的日 | 翻转点 |
|---|---|---|---|
| 2004-03 | 03-01 ~ 03-07 | 03-08 ~ 03-31 | **03-08 当天之内翻转**（10577 官方序 / 3982 反序） |
| 2005-03 | 整月 | 无 | 没翻 |
| 2008-12 / 2009-03 / 2009-04 | 整月 | 无 | 没翻 |
| 2009-05 | 05-01 ~ 05-22 | 05-24 ~ 05-31 | 05-24（周日）翻 |
| 2009-06 起 | 无 | 整月 | 全是新序 |

**所以「某个日期之前是老序、之后是新序」这种整月/整文件的假设是错的** ——
翻转点每个月都不一样，2004 年 3 月甚至在一天之内翻。

**后果**：按官方规格硬读老数据 → 每行都是 ask<bid → 全被当成坏行丢掉 →
**每一天的 parquet 都是空的**（0 行），而 2010 年以后完全正常 —— 症状是
「2000-2009 全空、2010 之后正常」，非常容易误判成「老数据没下到」。

**正确做法**：**逐行取「小者 = bid、大者 = ask」**。这份数据里真实报价
**从不交叉**（正确排序后 ask<bid 的比例是 0.000%），所以这个规则与列序无关、
永远正确，也不用去猜翻转点。`histdata.py` 就是这么做的，
另外按本地日统计两列的行数，混杂超过 5% 时会打印 `[列序混杂]` 提示。

### ⚠️ 源数据有整日缺失（2001-10 ～ 2002-07）

backfill 出来的 EURUSD 覆盖审计：**8161 天（2000-05-30 ~ 2026-11-13），
缺 79 个工作日（1.2%）**。缺失分两类：

| 类型 | 数量 | 说明 |
|---|---|---|
| 法定假日 | ~28 天 | 圣诞、新年、耶稣受难日等（2000-12-25、2003-12-25、2023-04-07 …） |
| **源数据整日缺失** | ~51 天 | **2001-10 ～ 2002-07**，集中在**周四/周五**（2001-11 缺 11/01、11/02、11/08、11/09、11/15、11/16、11/22、11/23、11/29、11/30 …） |

**是源侧的洞，不是我们处理丢的**，三条证据：
1. 缺的日子**在源 zip 里根本不存在**（逐日统计过）；
2. 相邻月份的 zip 里也找不到（不是文件错位，像 Dukascopy 那种）；
3. **EURUSD 和 USDJPY 缺的是同一批日子** → 全站性的采集问题，不是品种问题。

**M1 导出补不了**：ASCII M1 的年页在 2000/2001/2002 年**一个月份都没有**
（M1 导出从 2003 年起才有月度文件），所以这个洞在 HistData 这边无解。
要补只能靠别的源（Dukascopy 的请求量太大、TrueFX 从 2009 起）。

**决定：接受并标出**（用户 2026-11-26 定）。不补洞，但要让下游能一眼看出来 ——
用 `coverage_report.py` 给每个品种生成 `<pair>/coverage.csv`：

```
date,status,minutes,reason
2026-06-17,present,1432,
2003-08-13,missing,0,gap_this_pair
2001-11-08,missing,0,gap_all_pairs
2023-04-07,missing,0,market_closure
```

`reason` 的四种取值：

| reason | 含义 | EURUSD 实测 |
|---|---|---|
| `market_closure` | 市场休市（元旦/圣诞/耶稣受难日等） | 24 天 |
| `gap_all_pairs` | **所有品种都缺** → 源站采集洞 | 52 天 |
| `gap_this_pair` | 只有这个品种缺 → 该品种的导出问题 | 3 天（2003-08-13~15，USDJPY 有） |
| `weekend` | 周末 | 1424 天 |

分类是**数据驱动**的：`gap_all_pairs` = 所有品种都缺的日子，`gap_this_pair` =
别的品种有、只有这个品种缺的日子。所以"源站洞"和"品种级问题"能自动分开。

### 输出与验证

* 输出 `/Users/Shared/data/mkt/intraday/fx/histdata/<pair>/<yyyy-mm-dd>.parquet`，
  三列 `timestamp`/`bid`/`ask`，
  取每分钟**最后一笔**报价；UTC 自然日切分（和其它源一致）。
* 一天约 1430 根；缺的十几分钟集中在 **21:00–23:59 UTC**（= 纽约 17:00–20:00
  收盘换日时段）和深夜 —— 是真实休市，不是解析丢行。
* spread 中位数 0.3 pip，min 0.1 pip，max 4 pip（跳价时）。
* 2026-06-17 一整天 76,529 条 tick。
* **第二个品种也验过**：USDJPY 2026-06-17 对 FRED `DEXJPUS`（= 日元/美元，160.22）——
  我们 16:00 UTC = 160.20650，差 1.35 个 0.01 日元。HistData 的 USDJPY 直接是
  160.2 这种「元/美元」写法，和市场惯例一致，**不需要像 FRED 那样取倒数**。
* **2005 年的老数据也验过**（跨越列序翻转点之前）：2005-03-15 对 FRED 1.3315，
  我们 16:00 UTC = 1.33125，差 0.25 pip —— 时区口径在 20 年前同样成立。
* **跨 25 年抽 10 天对账**（修完列序之后，用 DST-aware 的午盘时刻做探针）：

  | 日期 | 探针时刻 | 我们 mid | FRED | 差 |
  |---|---|---|---|---|
  | 2001-06-12 | 16:00 UTC (EDT) | 0.84790 | 0.84790 | +0.00 pip |
  | 2004-03-15 | 17:00 UTC (EST) | 1.22435 | 1.22430 | +0.50 pip |
  | 2007-07-11 | 16:00 UTC (EDT) | 1.37555 | 1.37570 | −1.50 pip |
  | 2009-05-26 | 16:00 UTC (EDT) | 1.39900 | 1.39920 | −2.00 pip |
  | 2012-03-13 | 16:00 UTC (EDT) | 1.31085 | 1.31090 | −0.55 pip |
  | 2015-06-10 | 16:00 UTC (EDT) | 1.13065 | 1.13070 | −0.45 pip |
  | 2018-09-19 | 16:00 UTC (EDT) | 1.16871 | 1.16850 | +2.05 pip |
  | 2022-11-08 | 17:00 UTC (EST) | 1.00890 | 1.00890 | +0.00 pip |
  | 2025-04-16 | 16:00 UTC (EDT) | 1.13830 | 1.13820 | +1.05 pip |
  | 2026-06-17 | 16:00 UTC (EDT) | 1.15926 | 1.15930 | −0.35 pip |

  **最大偏差 2.05 pip**（多数 ≤0.5 pip）。残差来自 FRED 午盘价是某一笔报价而非均价，
  以及午盘瞬间的跳动；时间口径本身没问题（探针时刻在 16:00/17:00 UTC 之间
  随美东夏令时自动切换，冬夏两季都验证过）。
* 修完列序后 **ask<bid 一条都没有**（不再有 drop_list.csv）——
  之前那 262 万条「坏行」全是列序搞反造成的假象。

### 限流口径

* 每次请求间隔 ≥ 2 秒，**不提供并发选项**（刻意串行）。
* 原始 zip 落盘缓存：同一月的其它天再切**零请求**（实测第二次跑没有任何下载行）。
* 失败指数退避；tk 失效就重新 GET 页面换 token。

---

## TrueFX 的实测与实现（2026-11-27）

`truefx.py`：和 HistData 同一套约定（按天 parquet / timestamp/bid/ask / 每分钟最后一笔 /
drop_list / 原始 zip 缓存 / 限速 3 秒 / 串行 / 同一套 coverage_report）。

### 站点情况

| 项 | 实测 |
|---|---|
| 历史数据 | **要账号**（免费注册 https://www.truefx.com/truefx-registration/），登录后才有下载区 |
| 登录 | WordPress + MemberPress。POST `https://www.truefx.com/truefx-login-2/`，字段 `log` / `pwd` / `mepr_login_nonce`（隐藏 nonce，从页面抓）/ `redirect_to` / `mepr_process_login_form=true` / `mepr_is_login_page=true` |
| 登录后的下载页 | `https://www.truefx.com/truefx-historical-downloads/`（未登录时只有「log in or register」） |
| 老的下载路由 | `?page=download&description=...&dir=2019/2019-01` —— **2024 年改版后已 404** |
| 老的文件路径 | `http://truefx.com/dev/data/{year}/{MONTHNAME}-{year}/{pair}-{year}-{MM}.zip` —— **登录后也 404** |
| 分类页 | `/download/wpfdcat/<id>/<slug>` —— **站点自己 500**（PHP 报错），不能用 |
| **可用的接口** | WP File Download 插件的 AJAX（从前端 JS 挖出来的）：`GET https://www.truefx.com/wp-admin/admin-ajax.php?juwpfisadmin=false&action=wpfd&task=files.display&view=files&id=0&rootcat=all_0&page=<N>&orderCol=title&orderDir=asc` → JSON，`files[]` 每项有 `post_title`（`AUDUSD-2026-01`）和 `linkdownload`（`/download/152/january/5715/audusd-2026-01`）。**每页 60 个；`page` 参数在 rootcat=all_0 时被忽略**（每页都一样），翻页要靠「本页有没有新文件」来停 |
| 文件格式（真实文件） | `AUD/USD,20260101 18:02:31.211,0.6655,0.67036` —— 品种带斜杠、时间戳**带冒号和毫秒**、**列2=bid 列3=ask**（实测列3-列2 中位数 0.2 pip，「列2>列3」的行占 0.000%） |
| 时间戳时区 | **UTC**（实测确认，见下）—— 比 HistData 简单，不用处理夏令时 |
| 免费账号能下多少 | **3 个月 × 19 品种 = 57 个文件**（2025-11、2025-12、2026-01）。更早的年份分类（2024 = id 125）存在但**一个文件都没有** |

### 时区验证（真实文件）

FRED `DEXUSAL` 的日频值是「12:00 ET 报价」，1 月对应 **17:00 UTC**：

| 日期 | 标签 17:00 的价 | FRED | 差 |
|---|---|---|---|
| 2026-01-05 | 0.671725 | 0.6718 | −0.08 pip |
| 2026-01-06 | 0.673085 | 0.6732 | −1.15 pip |
| 2026-01-07 | 0.672695 | 0.6728 | −1.05 pip |

若时间戳是 EST（−5h），这几处会落在 5 小时之外，误差会是几十个 pip 而不是 1 pip 以内
→ **TrueFX 的时间戳是 UTC**。

### 实测输出

`AUDUSD 2026-01`：67.6 万条 tick / 26 个交易日 / 4.9 MB；
聚合成 1 分钟线后每天约 1425 根，spread 中位数 0.2 pip，`ask<bid` 0 条。

### 脚本怎么做的

登录 → 用上面那个 AJAX 接口列出账号能下的所有文件 → 从 `post_title` 解析
`(品种, 年, 月)` → 按需下载（zip 落盘缓存）→ 解析 → 每分钟取最后一笔 → 按 UTC 自然日切 →
按天 parquet。`--url-template` 仍保留作兜底。

### 防封口径（和 HistData 一样）

串行（不提供并发）、全局 3 秒间隔、指数退避、原始 zip 落盘缓存（重跑零请求）、
先 `--probe` 探路再小样本。账号密码走环境变量 `TRUEFX_USER` / `TRUEFX_PASS`，
或交互输入，不写进代码。

---

## 跨源对账（2026-11-27）

两个源的行情来源完全不同 —— HistData 是自己的 feed，TrueFX 是 **Integral OCX**
（250+ 家银行/经纪商/资管直连的 ECN），所以逐点不会完全相等，重点看分布。

用 `compare_sources.py` 比同一 UTC 日、同一分钟的 bid/ask（两源都有的 5 个品种，
取 2025-11-03 ~ 11-04 两个完整交易日）：

| 品种 | 共同分钟 | HistData 分钟 | TrueFX 分钟 | 中位差 | 95 分位 | 最大 |
|---|---|---|---|---|---|---|
| AUDUSD | 1427 / 1435 | 1433 / 1439 | 1432 / 1436 | 0.05 / 0.05 pip | 0.20 / 0.25 | 0.95 / 1.25 pip |
| EURUSD | 1433 / 1436 | 1434 / 1436 | 1439 / 1439 | 0.05 / 0.05 pip | 0.20 / 0.30 | 1.50 / 2.40 pip |
| GBPUSD | 1427 / 1429 | 1430 / 1429 | 1436 / 1439 | 0.05 / 0.10 pip | 0.35 / 0.45 | 5.50 / 8.10 pip |
| USDCAD | 1433 / 1431 | 1434 / 1438 | 1438 / 1433 | 0.10 / 0.10 pip | 0.30 / 0.30 | 1.55 / 5.70 pip |
| USDJPY | 1427 / 1424 | 1429 / 1431 | 1438 / 1429 | 0.10 / 0.10 pip | 0.30 / 0.35 | 1.45 / 1.65 pip |

两边分钟覆盖率几乎相同（差 1~10 分钟），价格**中位差 0.05~0.10 pip、95 分位 0.2~0.45 pip**。
（2025-11-02 是周日、流动性薄，误差明显偏大，不具代表性。）
再加上一条链：两源都和 FRED 午盘价对得上（HistData 差 0.0~2 pip，TrueFX 差 0.1~1.5 pip）
—— 三方互证，这套数据的时区和价格口径可以放心用。

**注意口径差异（别误判成错数据）**：
* 时间戳：HistData 是**带夏令时的纽约时间**（转 UTC 用 America/New_York），TrueFX 是 **UTC**；
* 每分钟取值：两边都是「该分钟最后一笔报价」；
* 流动性来源不同 → 价格有零点几个 pip 的正常差异。

### TrueFX 的实测覆盖

19 个品种 × 3 个月（2025-11、2025-12、2026-01），每个品种 **77 天**
（2025-11-02 ~ 2026-01-30），**只有周末缺**（13 天）—— 覆盖非常干净，
不像 HistData 那样有源数据洞。

多出来的品种是 HistData 没有的：**EURPLN、USDMXN、USDTRY、USDZAR**。

### HistData 的下载速率（实测，重要）

整个 backfill 期间实测平均 **~65 KB/s**（9.65 GB / 40 小时），**瓶颈在下载不在解析**：

| 阶段 | 单文件耗时（8.7 MB / 140 万行） |
|---|---|
| 下载 | **~2.5 分钟**（65 KB/s） |
| 解析（优化前） | 1.7 秒 |
| 解析（优化后） | **0.35 秒（5.8x）** |
| 聚合成分钟线 + 写 27 个 parquet | ~5 秒 |

→ 解析优化（先按本地分钟去重、只对每分钟最后一行构造 datetime）**不改变输出**
（已用旧/新两版逐值比对：聚合结果一致、parquet 逐值一致），但对总耗时的影响 <1%。
真正要提速只能并行下载，而并行正是会被掐 IP 的做法 —— 不做。
