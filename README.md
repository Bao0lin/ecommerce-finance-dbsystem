# 电商财务数据库系统（ecommerce-finance-dbsystem）

电商平台财务模块的数据库设计与实现，覆盖订单、支付、退款、对账与利润分析等业务。

## 项目结构

```text
ecommerce-finance-dbsystem/
├── README.md
├── .gitignore
├── docs/                  # 数据库设计文档
│   ├── 01-requirements.md     # 需求分析
│   ├── 02-er-design.md        # E-R 模型设计
│   ├── 03-logical-design.md   # 关系模式设计
│   ├── 04-normalization.md    # 3NF 分析
│   └── 05-data-dictionary.md  # 数据字典
├── sql/                   # 数据库实现
│   ├── 00-database.sql        # 创建数据库
│   ├── 01-tables.sql          # 创建表及约束
│   ├── 02-indexes.sql         # 创建索引
│   ├── 03-views.sql           # 创建视图
│   ├── 04-triggers.sql        # 创建触发器
│   └── 05-procedures.sql      # 创建存储过程
├── data/                  # 模拟数据
│   └── 01-sample-data.sql     # 示例数据
└── tests/                 # 测试脚本
    ├── 01-constraint-test.sql # 约束测试
    ├── 02-refund-test.sql     # 退款测试
    ├── 03-reconcile-test.sql  # 对账测试
    └── 04-profit-test.sql     # 利润分析测试
```

## 快速开始

TODO：补充数据库初始化与脚本执行顺序说明。
