# 候选选题池

> **本文件由 `/yang-trends` 写入热点抓取结果，由 `/yang-recommend` 读取并排序。
> 也可手动编辑——把候选标题贴成 H3 entry 即可。**
>
> Schema 完整规范：[shared-protocols/candidate-schema.md](../Yang.skills/shared-protocols/candidate-schema.md)。

---

## 使用说明（首次见到本文件请读）

每个候选项是一个 H3 entry（`### [tier] 标题`），下面带 metadata bullets。最简版本只需要 title 一行——`/yang-recommend` 会自动调 `/yang-score` 给未打分的 entry 粗打分。

### 字段含义速查

- **id**：12 位 hash，用于跨文件去重。手加 entry 留空，`/yang-trends` 自动算
- **source**：来源标识，格式 `<adapter-type>:<source-name>`
- **snapshot_at**：抓取 / 录入时间（ISO 8601 或 YYYY-MM-DD）
- **tier**：粗分类 `tier1` / `tier2` / `tier3` / `skip` / `risky` / `done`
- **read_status**：`unread` / `skimmed` / `deep_read` / `done`
- **composite (vN)**：当前 rubric 下的综合分（粗打分，**不是预测**）
- **predicted bucket**：粗预测桶（粗略，仅用于排序）
- **note**：备注

### 手加 entry 的最简格式

```markdown
### 标题
- snapshot_at: 2026-06-19
```

剩下的字段会被 `/yang-recommend` 在下次调用时补全。

---

## 候选项

> 目前为空。使用以下方式填充：
> - 手动添加：粘贴 H3 标题 + snapshot_at 日期
> - 说"抓热点"：自动从热点源拉取
> - 说"找选题"：从兴趣 + 热点 + 历史 context 生成

---

## 维护建议

- **保持 < 100 条 active**（tier1+tier2+tier3）。超过这个数排序不稳
- **定期清理 skip**：超过 6 个月的 skip 可从缓存剔除
- **risky 标签认真用**：`/yang-recommend` 会高亮 risky 项让你二次确认