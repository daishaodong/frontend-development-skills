# Frontend Development Skills

一组面向 AI Coding 的 Vue 前端开发规范 Skills，用可执行的工程约束减少重复造轮子、过度抽象、接口字段滥映射、状态缺失和文档不同步等问题。

本仓库目前包含移动端与后台管理端两套 Skill，适用于 Codex 中可重复使用的前端开发工作流。

## 包含的 Skills

| Skill | 适用场景 | 主要技术栈 |
| --- | --- | --- |
| [`admin-frontend-development`](./admin-frontend-development/) | PC 管理后台、Vue Admin、后台页面与组件 | Vue 2/3、Element UI、Element Plus |
| [`mobile-frontend-development`](./mobile-frontend-development/) | H5、Mobile Web、小程序 WebView、移动端页面与组件 | Vue 2/3、Vant |

两套 Skill 都覆盖完整的开发闭环：

1. 开发前检查项目结构、规范和相似实现。
2. 按“项目已有能力 > UI 框架 > 自定义实现”的顺序复用。
3. 按业务职责设计组件边界，避免超大组件和无意义拆分。
4. 保持接口字段透明，正确处理字典、状态和日期时间。
5. 完成 Loading、Empty、Error、Content 与提交反馈。
6. 执行 lint、类型检查、测试或构建，并检查实际 diff。
7. 按项目事实同步任务、变更、接口和组件文档。

每个 Skill 还附有压力场景，用于验证规则能否约束常见的错误实现。

## 安装

Codex 会从 `~/.codex/skills` 加载可跨项目使用的个人 Skills。克隆仓库后，将需要的 Skill 目录复制到该位置：

```bash
git clone https://github.com/daishaodong/frontend-development-skills.git
mkdir -p ~/.codex/skills
cp -R frontend-development-skills/admin-frontend-development ~/.codex/skills/
cp -R frontend-development-skills/mobile-frontend-development ~/.codex/skills/
```

也可以把 Skill 目录直接放入具体项目并提交到仓库，让团队成员共享同一套规范。更多背景可参考 [OpenAI 官方 Skills 使用说明](https://learn.chatgpt.com/use-cases/reusable-codex-skills)。

## 使用

在 Codex 中明确调用对应 Skill，并描述具体开发任务：

```text
使用 $admin-frontend-development，按当前项目约定实现用户审核列表并完成验证。
```

```text
使用 $mobile-frontend-development，按当前项目约定实现订单详情页并完成验证。
```

Skill 不会替代项目自身规则。发生冲突时，明确业务需求、项目内 `AGENTS.md`、项目级 Skill、现有稳定实现和项目文档具有更高优先级。

## 目录结构

```text
frontend-development-skills/
├── admin-frontend-development/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/pressure-scenarios.md
├── mobile-frontend-development/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/pressure-scenarios.md
├── LICENSE
└── README.md
```

- `SKILL.md`：触发条件、强制工作流、工程规则和完成检查清单。
- `agents/openai.yaml`：Skill 的展示名称、简短说明和默认提示词。
- `references/pressure-scenarios.md`：仅供 Skill 维护与行为测试使用的压力场景。

## 维护与贡献

欢迎提交 Issue 或 Pull Request。修改规则时，请同时检查对应压力场景；如果新规则用于阻止一种常见错误，应补充能够复现该错误的场景，并确认规则不存在容易绕过的表述。

提交前请确认：

- 修改范围与问题直接相关。
- 两套 Skill 的共性规则在需要时保持一致。
- Skill 的触发描述仍然准确。
- 文档、示例和实际目录结构一致。

## License

本项目采用 [MIT License](./LICENSE) 开源。
