# Finding Unknowns Skills

根据 Thariq Shihipar 的文章 [A Field Guide to Fable: Finding Your Unknowns](https://x.com/trq212/article/2073100352921215386) 提炼的 8 个 Codex skills，用于在长周期 Agent 工作中持续缩小“任务描述”与“真实环境”之间的差距。

按当前最大的未知选择 skill，不需要依次全部执行：

| 阶段 | 触发信号 | Skill |
| --- | --- | --- |
| 实施前 | 不熟悉问题领域 | [`blindspot-pass`](./skills/blindspot-pass/) |
| 实施前 | 看到选项才知道偏好 | [`brainstorm-prototypes`](./skills/brainstorm-prototypes/) |
| 实施前 | 存在必须由用户决定的高影响歧义 | [`interview-me`](./skills/interview-me/) |
| 实施前 | 已知某处可能有可复用先例 | [`reference-hunt`](./skills/reference-hunt/) |
| 实施前 | 需要创建或审查可执行计划 | [`implementation-plan`](./skills/implementation-plan/) |
| 实施中 | 用户要求保留偏差与决策记录 | [`implementation-notes`](./skills/implementation-notes/) |
| 评审时 | 规格或 diff 无法独立传达上下文 | [`pitch-packager`](./skills/pitch-packager/) |
| 实施后 | 用户要求验证自己是否理解变更 | [`change-quiz`](./skills/change-quiz/) |

所有 skill 统一放在 `skills/<name>/`，每个目录包含标准 `SKILL.md` 和 `agents/openai.yaml`。

## 使用方式

Skill 定义可复用的工作流，prompt 提供当前任务的上下文。推荐显式调用，避免复杂任务中误触发或漏触发：

```text
$skill-name

任务：本次要解决什么问题。
边界：允许和禁止做什么。
产物：希望得到什么结果。
```

兼容 Agent Skills 的工具也可以根据任务与 `description` 的匹配结果自动选择 skill。一次只调用当前阶段需要的 skill；进入下一阶段后再调用下一个。

## Skill 使用示例

### `blindspot-pass`

```text
$blindspot-pass

我要重构订单退款状态机，但不熟悉历史兼容逻辑。先检查代码、调用方、测试和文档，列出盲点并重写可靠的任务描述；不要修改代码。
```

### `brainstorm-prototypes`

```text
$brainstorm-prototypes

为权限配置页提供 4 个差异明显、可丢弃的交互原型，重点验证批量授权和权限继承。使用假数据，不接入后端，不生成生产代码。
```

### `interview-me`

```text
$interview-me

我要设计租户数据导出功能。请一次只问一个会改变架构、安全或用户流程的问题；访谈结束前不要实施，最后总结已确认决策、开放风险和成功标准。
```

### `reference-hunt`

```text
$reference-hunt

为现有 Java 服务的幂等重试机制寻找参考。优先检查本仓库和官方实现，阅读源码与测试，输出迁移契约、适用边界和待验证假设；先不要修改代码。
```

### `implementation-plan`

```text
$implementation-plan

基于当前仓库，为用户删除功能制定实施计划。先列出数据保留、API 兼容和回滚等先决决策，再给出可验收的实施阶段与验证方案；不要开始实施。
```

### `implementation-notes`

```text
$implementation-notes

实施本次缓存迁移时，在 docs/implementation-notes.md 持续记录发现、计划偏差、决策、开放问题和实际验证结果。保留历史记录，不把未运行的检查写成已通过。
```

### `pitch-packager`

```text
$pitch-packager

把当前分支的 diff、实施记录和测试结果整理成 Markdown 评审说明。区分事实、计划与推断，说明兼容性、回滚方式、残余风险，并列出 3–5 个评审重点。
```

### `change-quiz`

```text
$change-quiz

基于当前分支的最终代码和真实验证结果，先讲解变更，再逐题检查我的理解。一次只问一题；答错时重新解释并换场景复测，最后列出尚未掌握的合并风险。
```

## 安装与发现

兼容 Agent Skills 的工具可从 `skills/*/SKILL.md` 自动发现：

```bash
npx skills add gordianyuan/skills
```

Claude Code 可将仓库注册为 marketplace 并安装全部 skill：

```text
/plugin marketplace add gordianyuan/skills
/plugin install finding-unknowns@finding-unknowns-skills
```
