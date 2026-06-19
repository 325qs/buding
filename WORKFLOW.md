# 工作流速查（Yang.skills）

> 这是 `/yang-init` 在你的项目根创建的速查文档。完整规范在 Yang.skills 的 `SKILL.md` 和 `shared-protocols/`。
> 本文件给"忘了下次该说什么"的时候用——不需要从头读完。

---

## 一句话流程

```
找选题
  ├─ 没发过历史的 → /yang-seed brainstorm（兴趣 × 热点）
  └─ 发过历史的    → /yang-seed brainstorm（兴趣 × 热点 × 你过去做过什么）
  ↓
yang-seed 写 5 个草稿到 → scripts/<日期>_<id>_<short>.md
  ↓
用户改写 scripts/<日期>_<id>_<short>.md（同一文件覆盖）
  ↓
/yang-score scripts/<日期>_<id>_<short>.md → 看 rubric 评分（探索）
  ↓
/yang-predict scripts/<日期>_<id>_<short>.md → 写 immutable 预测 v1 到 predictions/
  ↓
拍摄完 → /yang-shoot scripts/<日期>_<id>_<short>.md
   ├─ 建 videos/<日期>_<id>_<short>/ 目录
   ├─ 询问用户："拍时实际用的稿子和 scripts/<id>.md 一致吗？"
   └─ buffer +1
  ↓
发布 → /yang-publish + URL → buffer -1
  ↓
T+3 天 → /yang-retro videos/<日期>_<id>_<short>/
   ├─ 抓数据 / 用户粘 → 写 videos/<id>/report.md
   ├─ 追加 ## 复盘 段到 predictions/<id>.md
   ├─ diff scripts/<id>.md vs videos/<id>/script.md → 学用户改稿 pattern
   └─ 把新观察写入 rubric_notes.md / script_patterns.md
  ↓
累计 ≥3 同向偏差 → /yang-bump（升级 rubric）
```

---

## 五个阶段对应触发词

### ① 选题阶段

| 想做什么 | 触发词 |
|---|---|
| 看 candidates.md 排序后的推荐 | "推荐选题" / "下一篇做什么" |
| 抓今天的热点拓展 candidates | "抓热点" / "今天有什么可做的" |
| 看当前状态 | "状态" |

### ② 打分 + 预测

| 想做什么 | 触发词 | 写文件吗 |
|---|---|---|
| 看一份稿子的 rubric 分（探索） | "打分这篇 path/to/draft.md" | 否 |
| 给最终稿写正式 immutable 预测日志 | "启动预测" 或 "给这稿子启动预测 path/to/draft.md" | 是（`predictions/...md`） |

> **score 与 predict 的核心区别**：
> - score 是探索，无副作用，可反复跑
> - predict 是承诺，写完文件 `## 预测` 段被 hook 锁死

### ③ 发布登记

发完后立刻：
```
"已发布 https://..."
```
或：
```
"已发布 predictions/2026-06-19_xxx.md 链接是 https://..."
```

### ④ 复盘

T+3 天后（默认）：
```
"复盘 predictions/2026-06-19_xxx.md"
```
或干脆：
```
"复盘"
```
后者会从 `pending_retros` 取最早的一条。

### ⑤ Rubric 升级（罕见）

满足条件：
```
"升级 rubric --propose 'ER 权重 1.5→2.0，加 MS 维度'"
```

---

## 三条不可妥协的原则

1. **盲预测**：预测段写在看到任何数据之前，写完不可改。hook 在 harness 层强制。
2. **升级 = 全量重打**：bump 必须校准池全量重打分 + 跨模型独立审。
3. **rubric 是工作台不是博物馆**：被吸收 / 被推翻的观察都删掉。git history 是档案。

---

## 默认配置

| 设置 | 默认 | 何时改 |
|---|---|---|
| `RETRO_WINDOW_DAYS` | 3 | 长文 / 慢平台改 7 |
| `BLIND_CHECK` | strict | 演练 / 测试时临时改 lenient |
| `MIN_SAMPLES_FOR_BUMP` | 10 | 不要降 |
| `CROSS_MODEL_AUDIT` | true | 仅离线时 false |
| `TREND_SOURCES` | ["manual-paste"] | 用 `enabled_trend_sources` 字段加新源 |

---

## 文件结构（你的项目根）

```
<your-content-project>/
├── rubric_notes.md          # 评分规则真实来源
├── script_patterns.md       # 写作 pattern 沉淀
├── WORKFLOW.md              # 本文件
├── STATUS.md                # 看板（yang-status 维护）
├── candidates.md            # 候选池
├── benchmark.md             # 对标账号信息
├── .yang-state.json        # 状态文件（git track）
├── .yang-cache/            # 本地缓存（gitignore）
├── scripts/                 # 拍前的所有草稿
├── predictions/             # immutable 预测日志（hook 保护）
└── videos/                  # 拍后才建（yang-shoot 创建）
```

## 卡住了？

- 说"状态"看当前进度
- 说"诊断"检查系统健康
- 说"找选题"开始创作