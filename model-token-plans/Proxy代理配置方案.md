# Proxy 代理配置方案

> 创建日期：2026-06-10  
> 目标：让 Codex CLI 和 WorkBuddy CCB 通过本地代理访问灵眸AI

---

## 架构概览

```
┌─────────────┐     ┌─────────────┐
│  Codex CLI  │────▶│             │
└─────────────┘     │ codex-proxy │    ┌──────────┐
                    │ .py         │───▶│ 灵眸AI   │
┌─────────────┐     │ :8649       │    │(priority0)│
│  CCB        │────▶│             │    └──────────┘
└─────────────┘     └─────────────┘         │
                                      ┌─────▼──────┐
                                      │ CloseAI    │
                                      │ SiliconFlow│
                                      │ DeepSeek   │
                                      │ OpenRouter │
                                      └────────────┘
```

---

## 1. codex-proxy.py 配置

### 灵眸AI后端（priority 0）

```python
# 灵眸AI 配置
LINGMOU_CONFIG = {
    "base_url": "https://api.lingmou.ai/v1",  # OpenAI兼容接口
    "api_key": "sk-YOUR_LINGMOU_KEY",
    "models": [
        "claude-sonnet-4-6",      # Claude Sonnet 4 主力
        "claude-opus-4-6",        # Claude Opus 4 备用
        "gpt-4o",                 # GPT-4o 次备用
    ],
    "priority": 0,               # 最高优先级
}
```

### 路由逻辑

1. 请求到达 → 尝试灵眸AI → 成功则返回
2. 若余额不足/超时 → CloseAI (priority 1)
3. 若全部失败 → 最终回退 OpenRouter (priority 4)

---

## 2. Codex CLI 配置

**文件**：`~/.codex/config.toml`

```toml
[model]
provider = "openai"
model = "claude-sonnet-4-6"       # 走代理路由
base_url = "http://127.0.0.1:8649/v1"
api_key = "sk-proxy-local"
```

---

## 3. WorkBuddy CCB 配置

**文件**：`~/.zshrc`

```bash
# CCB 代理配置
export CCB_BASE_URL="http://127.0.0.1:8649/v1"
export CCB_API_KEY="sk-proxy-local"
export CCB_MODEL="claude-sonnet-4-6"
```

### CCB Shell 函数修复

**问题**：原 CCB shell 函数绕过代理直连 OpenRouter  
**修复**：已改为 127.0.0.1:8649/v1

```bash
ccb() {
    # 已修复为走本地代理
    CCB_BASE_URL="http://127.0.0.1:8649/v1" \
    CCB_API_KEY="sk-proxy-local" \
    CCB_MODEL="claude-sonnet-4-6" \
    command ccb "$@"
}
```

---

## 4. 验证清单

| 检查项 | 命令 | 预期 |
|--------|------|------|
| 代理启动 | `curl http://127.0.0.1:8649/health` | 200 OK |
| 模型列表 | `curl http://127.0.0.1:8649/v1/models` | 包含 claude-sonnet-4-6 |
| Codex 连通 | `codex chat "say hello"` | 正常回复 |
| CCB 连通 | `ccb "say hello"` | 正常回复 |
| 预算追踪 | `sqlite3 budget.db "SELECT * FROM usage"` | 有记录 |

---

## 5. 常见问题

### Q: 返回 INSUFFICIENT_BALANCE
**A**: 灵眸余额不足，需充值。代理会自动降级到下一优先级。

### Q: 代理响应慢
**A**: 检查灵眸API延迟 → 若持续超时，手动切换优先级 `curl -X POST :8649/admin/skip/0`

### Q: 如何添加新模型
**A**: 修改 `codex-proxy.py` 中 `LINGMOU_CONFIG["models"]` 列表，重启代理。
