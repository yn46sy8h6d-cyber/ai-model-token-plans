# Token 预算告警系统

> 创建日期：2026-06-10  
> 目标：追踪 AI API 调用成本，防止超额消费

---

## 系统架构

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ codex-proxy  │────▶│  SQLite DB   │────▶│ macOS 通知   │
│   (记录用量) │     │ (budget.db)  │     │ (osascript)  │
└──────────────┘     └──────────────┘     └──────────────┘
```

---

## 数据库结构

```sql
-- 用量记录表
CREATE TABLE usage (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp TEXT NOT NULL,
    model TEXT NOT NULL,
    provider TEXT NOT NULL,
    prompt_tokens INTEGER,
    completion_tokens INTEGER,
    cost_cny REAL NOT NULL,
    endpoint TEXT
);

-- 月度汇总视图
CREATE VIEW monthly_summary AS
SELECT 
    strftime('%Y-%m', timestamp) AS month,
    SUM(cost_cny) AS total_cost,
    SUM(prompt_tokens) AS total_prompt_tokens,
    SUM(completion_tokens) AS total_completion_tokens
FROM usage
GROUP BY month;
```

---

## 告警阈值

| 级别 | 阈值 | 动作 |
|------|------|------|
| 🔵 信息 | 月消费达 ¥50 | 记录日志 |
| 🟡 提醒 | 月消费达 ¥100 | macOS 通知 |
| 🟠 警告 | 月预算剩余 ¥50 | macOS 通知 + 日志警告 |
| 🔴 严重 | 月预算剩余 ¥20 | macOS 通知 + 降级模型 |
| ⛔ 紧急 | 月预算剩余 ¥5 | 通知 + 暂停非必要调用 |

---

## macOS 通知命令

```bash
# 发送通知
osascript -e 'display notification "月消费已达 ¥100" with title "Token预算告警" subtitle "🟡 提醒级别"'

# 带声音的紧急通知
osascript -e 'display notification "预算仅剩 ¥5！" with title "Token预算告警 ⛔" sound name "Basso"'
```

---

## 月度预算

| 项目 | 预算 |
|------|------|
| **月预算上限** | ¥300 |
| 套餐月费（G-PRO体验版） | ¥399 |
| **API Token 消耗** | ¥300 |
| **合计月度** | **¥699** |

> 注：¥399 套餐费独立于 token 消耗预算。Token 预算 ¥300/月 用于实际 API 调用。

---

## 成本估算

### 灵眸AI（7折费率参考）

| 模型 | 输入 ¥/1M tokens | 输出 ¥/1M tokens |
|------|-----------------|-----------------|
| Claude Sonnet 4 | ~¥21 | ~¥105 |
| Claude Opus 4 | ~¥105 | ~¥525 |
| GPT-4o | ~¥17.5 | ~¥70 |

### 典型编码场景预估

```
日调用量：50次 × 平均 2000 input + 500 output tokens
= 100K input + 25K output tokens/天

月消耗（Claude Sonnet 4）：
= 3M input × ¥21/M + 0.75M output × ¥105/M
= ¥63 + ¥78.75
≈ ¥142/月
```

> 实际消耗取决于使用频率，轻量使用 ¥50-150/月，重度使用 ¥200-300/月。

---

## 快速查询

```bash
# 本月消费
sqlite3 budget.db "SELECT SUM(cost_cny) FROM usage WHERE strftime('%Y-%m', timestamp) = strftime('%Y-%m', 'now')"

# 今日消费
sqlite3 budget.db "SELECT SUM(cost_cny) FROM usage WHERE date(timestamp) = date('now')"

# 按模型统计
sqlite3 budget.db "SELECT model, SUM(cost_cny) FROM usage GROUP BY model ORDER BY SUM(cost_cny) DESC"
```

---

## 降级策略

当预算告急时自动触发：

1. **¥20 剩余** → 主模型从 Opus 4 降级为 Sonnet 4
2. **¥10 剩余** → 全部降级为 GPT-4o-mini
3. **¥5 剩余** → 暂停非必要调用，仅允许 Codex 继续
4. **¥0** → 所有调用拒绝，需手动充值
