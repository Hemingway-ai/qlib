```
 qlib/                                    # Qlib项目根目录
  ├── build/                              # 构建输出目录
  ├── docs/                               # 项目文档
  │   ├── FAQ/                           # 常见问题解答
  │   ├── _static/                       # 静态资源（图片等）
  │   ├── advanced/                      # 高级使用文档
  │   ├── changelog/                     # 变更日志
  │   ├── component/                     # 组件说明文档
  │   ├── developer/                     # 开发者指南
  │   ├── introduction/                  # 介绍文档
  │   ├── reference/                     # 参考文档
  │   └── start/                         # 快速开始指南
  ├── examples/                          # 示例代码和配置
  │   ├── benchmarks/                    # 各种模型基准测试
  │   ├── benchmarks_dynamic/            # 动态市场适应示例
  │   ├── data_demo/                     # 数据演示示例
  │   ├── highfreq/                      # 高频交易示例
  │   ├── hyperparameter/                # 超参数优化示例
  │   ├── model_interpreter/             # 模型解释器示例
  │   ├── model_rolling/                 # 滚动模型示例
  │   ├── nested_decision_execution/     # 嵌套决策执行示例
  │   ├── online_srv/                    # 在线服务示例
  │   ├── orderbook_data/                # 订单簿数据示例
  │   ├── portfolio/                     # 投资组合管理示例
  │   ├── rl/                           # 强化学习示例
  │   ├── rl_order_execution/           # 强化学习订单执行示例
  │   ├── rolling_process_data/         # 滚动数据处理示例
  │   ├── tutorial/                     # 教程文件
  │   ├── run_all_model.py              # 批量运行所有模型脚本
  │   ├── workflow_by_code.ipynb        # 代码工作流Jupyter笔记本
  │   ├── workflow_by_code.py           # 代码工作流Python脚本
  │   └── workflow_by_code_longshort_crypto.py # 加密货币多空策略工作流
  ├── pyqlib.egg-info/                  # Python包信息
  ├── qlib/                             # 核心代码目录
  │   ├── __init__.py                   # 包初始化，包含qlib的初始化函数
  │   ├── config.py                     # 配置管理模块
  │   ├── log.py                        # 日志管理模块
  │   ├── typehint.py                   # 类型提示定义
  │   ├── backtest/                     # 回测框架
  │   ├── contrib/                      # 贡献模块（社区贡献的功能）
  │   │   ├── eva/                      # 评估相关模块
  │   │   ├── rolling/                  # 滚动相关算法
  │   │   └── tuner/                    # 参数调优工具
  │   ├── data/                         # 数据处理模块
  │   │   ├── __init__.py               # 数据提供者和缓存的导出
  │   │   ├── cache.py                  # 数据缓存机制
  │   │   ├── data.py                   # 核心数据接口和处理
  │   │   └── [其他数据处理文件]
  │   ├── model/                        # 模型框架
  │   │   ├── __init__.py               # 模型基类导出
  │   │   ├── base.py                   # 模型基类定义
  │   │   └── [其他模型相关文件]
  │   ├── rl/                          # 强化学习框架
  │   ├── run/                         # 运行脚本和工具
  │   ├── strategy/                    # 交易策略框架
  │   ├── tests/                       # 单元测试
  │   ├── utils/                       # 工具函数
  │   │   ├── __init__.py              # 工具函数导出
  │   │   ├── data.py                  # 数据处理工具
  │   │   ├── exceptions.py            # 异常定义
  │   │   ├── file.py                  # 文件操作工具
  │   │   ├── index_data.py            # 索引数据工具
  │   │   ├── mod.py                   # 模块操作工具
  │   │   ├── objm.py                  # 对象管理工具
  │   │   ├── paral.py                 # 并行处理工具
  │   │   ├── resam.py                 # 重采样工具
  │   │   ├── serial.py                # 序列化工具
  │   │   └── time.py                  # 时间处理工具
  │   └── workflow/                    # 工作流管理
  ├── scripts/                         # 脚本工具
  │   ├── data_collector/              # 数据收集脚本（支持多个数据源）
  │   ├── check_data_health.py         # 数据健康检查脚本
  │   ├── check_dump_bin.py            # 二进制数据检查脚本
  │   ├── collect_info.py              # 信息收集脚本
  │   ├── dump_bin.py                  # 数据转储脚本
  │   ├── dump_pit.py                  # Point-in-Time数据转储脚本
  │   └── get_data.py                  # 数据获取脚本
  ├── tests/                           # 测试套件
  │   ├── backtest/                    # 回测测试
  │   ├── data_mid_layer_tests/        # 数据中间层测试
  │   ├── dataset_tests/               # 数据集测试
  │   ├── dependency_tests/            # 依赖测试
  │   ├── misc/                        # 杂项测试
  │   ├── model/                       # 模型测试
  │   ├── ops/                         # 操作测试
  │   ├── rl/                          # 强化学习测试
  │   ├── rolling_tests/               # 滚动测试
  │   └── storage_tests/               # 存储测试
  ├── .deepsource.toml                 # DeepSource代码质量配置
  ├── .dockerignore                    # Docker忽略文件
  ├── .gitignore                       # Git忽略文件
  ├── .mypy.ini                        # MyPy类型检查配置
  ├── .pre-commit-config.yaml          # Pre-commit钩子配置
  ├── .pylintrc                        # Pylint代码质量配置
  ├── .readthedocs.yaml                # ReadTheDocs文档配置
  ├── CHANGES.rst                      # 变更历史
  ├── CODE_OF_CONDUCT.md               # 行为准则
  ├── Dockerfile                       # Docker构建文件
  ├── LICENSE                          # MIT许可证
  ├── MANIFEST.in                      # 包清单文件
  ├── Makefile                         # Make构建脚本
  ├── README.md                        # 项目说明文档
  ├── SECURITY.md                      # 安全政策
  ├── build_docker_image.sh            # Docker镜像构建脚本
  ├── pyproject.toml                   # Python项目配置
  └── setup.py                         # Python包安装脚本
```

  核心功能模块说明：

  1. 数据处理层 (qlib/data/)：提供统一的金融数据接口，支持本地和远程数据源
  2. 模型框架 (qlib/model/)：机器学习模型的抽象基类和实现
  3. 回测系统 (qlib/backtest/)：完整的策略回测框架
  4. 策略框架 (qlib/strategy/)：交易策略的实现和管理
  5. 强化学习 (qlib/rl/)：支持强化学习的量化交易场景
  6. 工作流管理 (qlib/workflow/)：实验管理和模型训练流水线
  7. 工具集 (qlib/utils/)：通用工具函数和辅助功能

  这是一个功能完整的AI量化投资平台，支持从数据获取、特征工程、模型训练
  到策略回测的全流程。

# 1. 环境准备

  Python环境要求

# 支持的Python版本：3.8-3.12

# 推荐使用conda管理环境

  conda create -n qlib python=3.10
  conda activate qlib

  系统依赖

# Linux/Mac需要安装NFS支持（如果使用网络数

  据源）
  sudo apt install nfs-common  #
  Ubuntu/Debian
  brew install libomp          # Mac
  M1需要OpenMP支持

# 2. 安装Qlib

  方式一：pip安装（稳定版）

  pip install pyqlib

  方式二：源码安装（开发版）

# 克隆仓库

  git clone
  <https://github.com/microsoft/qlib.git> && cd
   qlib

# 安装依赖

  pip install numpy
  pip install --upgrade cython

# 安装qlib

  pip install .  # 或 pip install -e .[dev]
  用于开发

# 3. 数据准备

  获取示例数据

# 社区提供的数据源（官方数据暂时不可用）

  wget
  <https://github.com/chenditc/investment_data>
  /releases/latest/download/qlib_bin.tar.gz
  mkdir -p ~/.qlib/qlib_data/cn_data
  tar -zxvf qlib_bin.tar.gz -C
  ~/.qlib/qlib_data/cn_data
  --strip-components=1
  rm -f qlib_bin.tar.gz

  或使用内置数据获取脚本

# 获取日频数据

  python -m qlib.run.get_data qlib_data
  --target_dir ~/.qlib/qlib_data/cn_data
  --region cn

# 获取分钟级数据

  python -m qlib.run.get_data qlib_data
  --target_dir ~/.qlib/qlib_data/cn_data_1min
   --region cn --interval 1min

# 4. 验证数据健康性

  python scripts/check_data_health.py
  check_data --qlib_dir
  ~/.qlib/qlib_data/cn_data

# 5. 初始化和快速开始

  Python代码初始化

  import qlib
  from qlib.constant import REG_CN

# 初始化qlib

  qlib.init(provider_uri="~/.qlib/qlib_data/c
  n_data", region=REG_CN)

  运行第一个实验

  cd examples

# 运行LightGBM基准测试

  qrun benchmarks/LightGBM/workflow_config_li
  ghtgbm_Alpha158.yaml

# 6. 项目核心启动流程图

  项目启动
      ↓
  环境准备 (Python 3.8-3.12 + 依赖)
      ↓
  安装Qlib (pip install pyqlib 或源码安装)
      ↓
  数据准备 (下载数据到 ~/.qlib/qlib_data/)
      ↓
  数据验证 (check_data_health.py)
      ↓
  初始化配置 (qlib.init())
      ↓
  运行示例 (qrun 或 Python脚本)
      ↓
  查看结果 (Jupyter notebook 分析)

# 7. 配置文件说明

  自动配置

# 在项目根目录创建 config.yaml

  import qlib
  qlib.auto_init()  # 自动查找并加载配置

  手动配置示例

# config.yaml

  provider_uri: "~/.qlib/qlib_data/cn_data"
  region: REG_CN
  mount_path: null
  redis_host: "127.0.0.1"
  redis_port: 6379

# 8. 验证安装

# 测试数据访问

  from qlib.data import D
  from qlib.constant import REG_CN
  import qlib

  qlib.init(provider_uri="~/.qlib/qlib_data/c
  n_data", region=REG_CN)

# 加载交易日历

  print(D.calendar(start_time='2020-01-01',
  end_time='2020-12-31', freq='day')[:5])

# 获取股票列表

  instruments = D.instruments('csi500')
  print(D.list_instruments(instruments=instru
  ments, start_time='2020-01-01',
  end_time='2020-12-31')[:5])

# 9. 常见问题排查

  1. 安装失败：检查Python版本和Cython是否正确
  安装
  2. 数据访问失败：确认数据路径和权限
  3. Memory错误：增加系统内存或使用数据采样
  4. Mac M1问题：安装OpenMP支持

  这个流程确保你能够顺利启动Qlib项目并运行第
  一个量化投资实验。
