# 🪙 Qlib加密货币支持概览

  Qlib项目扩展了对加密货币市场的支持，提供了完整的加密货币
  量化交易框架。

## 1. 加密货币区域配置

### 加密货币区域常量 (qlib/constant.py)

  REG_CRYPTO = "crypto"  # 专门的加密货币区域标识符

### 支持的区域类型

  REG_CN = "cn"      # 中国市场
  REG_US = "us"      # 美国市场  
  REG_TW = "tw"      # 台湾市场
  REG_CRYPTO = "crypto"  # 加密货币市场

## 2. 加密货币数据收集器

  数据源: CoinGecko API (<https://api.coingecko.com/api/v3/>)

  位置: scripts/data_collector/crypto/

  数据收集流程:

### 1. 下载原始数据

  python collector.py download_data \
    --source_dir ~/.qlib/crypto_data/source/1d \
    --start 2015-01-01 \
    --end 2021-11-30 \
    --delay 1 \
    --interval 1d

### 2. 数据标准化

  python collector.py normalize_data \
    --source_dir ~/.qlib/crypto_data/source/1d \
    --normalize_dir ~/.qlib/crypto_data/source/1d_nor \
    --interval 1d \
    --date_field_name date

### 3. 转换为Qlib格式

  python dump_bin.py dump_all \
    --csv_path ~/.qlib/crypto_data/source/1d_nor \
    --qlib_dir ~/.qlib/qlib_data/crypto_data \
    --freq day \
    --date_field_name date \
    --include_fields prices,total_volumes,market_caps

  支持的数据字段:

- $prices: 价格数据
- $total_volumes: 交易量
- $market_caps: 市值

## 3. 加密货币永续合约支持

  特殊功能: 支持可做空的永续合约交易

  关键组件:

- ShortableExecutor: 支持做空的执行器
- ShortableExchange: 支持做空的交易所
- ShortableAccount: 支持做空的账户系统

## 4. 加密货币工作流示例

  长短策略示例 (workflow_by_code_longshort_crypto.py)

  from qlib.constant import REG_CRYPTO
  import qlib

### 初始化加密货币环境

  PROVIDER_URI = "~/.qlib/qlib_data/crypto_data_perp"
  qlib.init(provider_uri=PROVIDER_URI, region=REG_CRYPTO,
  kernels=1)

### 基准设置: BTCUSDT (而非传统股票指数)

  BENCHMARK_AUTO = "BTCUSDT"

### 交易配置针对加密货币市场优化

  exchange_kwargs = {
      "limit_threshold": 0.0,  # 加密货币无涨跌停限制
      "deal_price": "close",
      "open_cost": 0.0002,     # 较低的开仓成本
      "close_cost": 0.0005,    # 较低的平仓成本
      "min_cost": 0,
  }

  回测循环示例 (shortable_backtest_crypto_loop.py)

### 专门的加密货币回测循环

  from qlib.constant import REG_CRYPTO
  from qlib.backtest.shortable_backtest import
  ShortableExecutor

### 初始化

  provider = "~/.qlib/qlib_data/crypto_data_perp"
  qlib.init(provider_uri=provider, region=REG_CRYPTO,
  kernels=1)

### 使用支持做空的执行器

  exe = ShortableExecutor(
      time_per_step="day",
      generate_portfolio_metrics=True,
      region="crypto",  # 明确指定加密货币区域
  )

## 5. 加密货币特殊策略

  长短策略 (LongShortTopKStrategy):

- 支持同时做多和做空
- 针对加密货币高波动性优化
- 动态调整仓位

  动量策略示例:

### 基于动量的信号生成

  feat = D.features(codes, ["$close"], start, end,
  freq="day")
  grp = feat.groupby["instrument"]("$close")
  prev_close = grp.shift(1)
  momentum_signal = (feat["$close"] / prev_close -
  1.0).rename("score")

## 6. 加密货币配置区别

  与传统金融市场的主要区别：

  | 特性    | 传统市场 | 加密货币市场        |
  |-------|------|---------------|
  | 交易时间  | 工作日  | 24/7          |
  | 涨跌停限制 | 有    | 无             |
  | 做空机制  | 复杂   | 相对简单          |
  | 交易成本  | 较高   | 较低            |
  | 波动性   | 相对稳定 | 极高            |
  | 数据源   | 交易所  | CoinGecko API |

## 7. 使用加密货币数据

  import qlib
  from qlib.data import D
  from qlib.constant import REG_CRYPTO

### 初始化加密货币环境

  qlib.init(provider_uri="~/.qlib/qlib_data/crypto_data",
  region=REG_CRYPTO)

### 获取所有加密货币数据

  df = D.features(
      D.instruments(market="all"),
      ["$prices", "$total_volumes", "$market_caps"],
      freq="day"
  )

### 获取特定时间段的数据

  instruments = D.list_instruments(
      D.instruments("all"),
      start_time="2021-01-01",
      end_time="2021-12-31"
  )

## 8. 注意事项

  ⚠️ 重要提醒:

- 加密货币数据来自CoinGecko，数据质量可能不完美
- 建议有高质量数据源的用户使用自己的数据
- 加密货币数据集目前主要支持数据检索功能，由于缺乏完整的O
  HLC数据，回测功能可能受限

  这个加密货币支持使Qlib成为一个真正的多资产类量化交易平台
  ，能够处理传统金融市场和新兴的数字资产市场。
