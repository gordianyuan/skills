# Finding Unknowns Skills

根据 Thariq Shihipar 的文章 [A Field Guide to Fable: Finding Your Unknowns](https://x.com/trq212/article/2073100352921215386) 提炼的 8 个 Codex skills，用于在长周期 Agent 工作中持续缩小“任务描述”与“真实环境”之间的差距。

按当前最大的未知选择 skill，不需要依次全部执行：

| 阶段 | 触发信号 | Skill |
| --- | --- | --- |
| 实施前 | 不熟悉问题领域 | [`blindspot-pass`](./blindspot-pass/) |
| 实施前 | 看到选项才知道偏好 | [`brainstorm-prototypes`](./brainstorm-prototypes/) |
| 实施前 | 存在必须由用户决定的高影响歧义 | [`interview-me`](./interview-me/) |
| 实施前 | 已知某处可能有可复用先例 | [`reference-hunt`](./reference-hunt/) |
| 实施前 | 需要创建或审查可执行计划 | [`implementation-plan`](./implementation-plan/) |
| 实施中 | 用户要求保留偏差与决策记录 | [`implementation-notes`](./implementation-notes/) |
| 评审时 | 规格或 diff 无法独立传达上下文 | [`pitch-packager`](./pitch-packager/) |
| 实施后 | 用户要求验证自己是否理解变更 | [`change-quiz`](./change-quiz/) |

每个目录都包含标准 `SKILL.md` 和 `agents/openai.yaml`，可单独复制到 Codex skill 目录使用。
