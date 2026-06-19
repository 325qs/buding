# 对标账号：[待配置]

> **本文件由 `/yang-learn-from` 创建和维护**。
>
> 前期工具的 rubric / pattern / 选题方向感**大量**从这里推——这是你刚 init 时还没自己历史数据的 anchor。
>
> 当你自己累计 N≥10 校准样本后，benchmark 影响**自然减弱**——你的真实数据成为主要信号源。但 benchmark 不删，保留作 sanity check（看你账号是否真的偏离对标方向）。
>
> 你随时可以：
> - **追加**对标视频：`/yang-learn-from --append <new-videos>`
> - **替换**对标账号：`/yang-learn-from --replace <new-account>`

---

## 账号信息

- **名字**: [待通过 yang-competitor-search 或 yang-learn-from 填入]
- **平台**: [抖音 / B站 / YouTube / 公众号 / ...]
- **URL**: [账号主页]
- **粉丝量级**: [参考用]
- **风格 / 调性**: [用户描述]
- **导入时间**: [YYYY-MM-DD]
- **样本数**: 0

---

## 导入的样本

| # | 视频标题 | 播放 | 点赞 | 评论 | 转发 | 你的印象 | transcript |
|---|---|---|---|---|---|---|---|
| （暂无——使用 `/yang-learn-from` 导入对标视频） |

> **印象档**：高 / 中 / 低 是你看完这条视频后**主观**判断的"算不算这个账号的代表作"——不是数据驱动，是直觉判断。这个判断比数据更能告诉系统你想做什么风格。

---

## 基础 rubric 派生（init 时一次性，**仅给定性方向**）

> 基于 N 条对标样本观察，总结哪些维度看起来跟"高表现"相关、哪些不太相关。
> **不直接给数值权重**——5-10 样本数值拟合容易过拟合。给方向就行，用户决定要不要在 rubric_notes.md 调权重。

### 高表现样本共有的维度（看起来重要）

- （待 yang-learn-from 填入）

### 低表现样本共有的维度（看起来不太重要）

- （待 yang-learn-from 填入）

### 初始建议

- （待 yang-learn-from 填入）

---

## 基础 patterns 派生

详见 [script_patterns.md](script_patterns.md) 的"对标借鉴"段。

每条 pattern 标 **Imported, untested on my channel** —— 你的频道未必适用，实拍验证后（≥2 次跑出 + 复盘确认有效）再去掉这个标记。

---

## 选题方向感

> yang-seed brainstorm 时会读这里——根据对标账号的主题分布给提议。

（待 yang-learn-from 填入）

---

## 维护历史

| 日期 | 操作 | 详情 |
|---|---|---|
| 2026-06-19 | 初始化 | 空模板，待导入对标账号 |

---

## 后续何时淡出

- 当 `state.calibration_samples >= 10` 时，yang-status 会提示"你已有足够自己数据，benchmark 主要作 sanity check 不再主导"
- 但 benchmark.md **不删**——它仍是 yang-seed brainstorm 的 reference frame
- 如果对标账号本身风格变了 / 你不想再对标了 → 跑 `/yang-learn-from --replace <none>` 解除（保留历史在文件，但 yang-seed 不再读）