---
name: related-party-transaction-audit
description: A-share related-party transaction audit using Pandadata get_stock_rela_party_trans, with amount/control risk grading and production parquet output.
license: GPL-3.0-only
metadata:
  organization: QuantSkills
  project_type: skill
  collection: related-party-transaction-audit
quantSkills:
  organization: QuantSkills
  organization_url: https://github.com/quantskills
  repository: skill-related-party-transaction-audit
  repository_url: https://github.com/quantskills/skill-related-party-transaction-audit
  collection: corporate-action
  license: GPL-3.0-only
  maintainer: pandaAI-homework
  project_type: skill
  category: monitor
  tags: [a-share, related-party, corporate-action, pandadata]
  platforms: [claude-code, codex, cursor, hermes, openclaw]
  status: community-project
  requires: [skill-pandadata-api]
  summary_zh: "A股关联交易审计：正式接口 get_stock_rela_party_trans + 金额/控制关系风险分级。"
  summary_en: "A-share related-party audit via get_stock_rela_party_trans."
---

# Related Party Transaction Audit

## Auth

```powershell
$env:PANDA_DATA_USERNAME="..."
$env:PANDA_DATA_PASSWORD="..."
```

## Entry

```python
from scripts.build import run
out = run({"start_date": "20240101", "end_date": "20250630"})
```

## Data note

**Formal API:** `get_stock_rela_party_trans`  
Source `amount` unit is **10,000 CNY (万元)**. Do not fall back to material contracts.

## 运行与维护

本项目由 pandaAI-homework 维护，QuantSkills 发布维护者为 abgyjaguo。五种运行环境均从本文件读取任务边界与使用方法。请保留开发产物和生产产物目录，按 [加载说明](agents/portable-loader.md) 操作。数据来源、运行参数与限制见 [项目清单](skill.yml)。仅供研究与教育，使用前需核对数据权限与适用假设，注意样本偏差和模型风险，不构成投资建议。
