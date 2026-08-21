# Frontend Development Skills

[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e.svg)](./LICENSE)
[![Vue 2 / 3](https://img.shields.io/badge/Vue-2%20%2F%203-42b883.svg)](https://vuejs.org/)
[![Codex Skills](https://img.shields.io/badge/Codex-Skills-111827.svg)](https://developers.openai.com/codex/skills/)
[![GitHub stars](https://img.shields.io/github/stars/daishaodong/frontend-development-skills?style=flat)](https://github.com/daishaodong/frontend-development-skills/stargazers)

一组面向真实 Vue 项目的 Codex Skills：让 AI **先理解项目、再复用能力、后开始编码**，并在交付前完成状态处理、验证与文档同步。

它不是 Vue 教程、组件库或代码生成模板，而是一套可重复执行的工程约束。目标是减少 AI Coding 中最常见、也最消耗 Review 时间的问题：重复造轮子、过度抽象、接口字段滥映射、字典值猜测、页面状态缺失、超大组件，以及“代码写完就算完成”。

目前包含后台管理端与移动端两套 Skill，支持 Vue 2/3，并针对 Element UI、Element Plus 和 Vant 的典型开发流程提供专项规则。

> 如果你希望 AI 写出的代码更像当前团队的代码，而不是把每个需求都做成一套新架构，这个仓库就是为此准备的。觉得有用，可以点一个 Star，方便以后找到，也让更多前端开发者看到它。

## 为什么需要它

AI 很容易写出“能运行”的页面，但真实项目更关心它是否延续现有架构、是否完整处理异常，以及下一位维护者是否能低成本接手。

| 常见 AI 输出 | 这些 Skills 要求的行为 |
| --- | --- |
| 没看相似页面就开始新建组件 | 先读取项目规范、目录、依赖、文档和稳定实现 |
| 项目已有组件仍重复实现 | 按“现有实现 > 公共能力 > UI 框架 > 自定义”逐级复用 |
| 为整齐命名复制并重映射接口对象 | 保留后端原始字段，只创建真正有新含义的派生值 |
| 根据经验猜测状态码和枚举 | 追溯接口文档、字典服务或项目现有用法，无法确认就询问 |
| 只处理成功和 Loading | 明确区分 Loading、Empty、Error、Content，并处理提交 Pending |
| 所有逻辑继续堆进一个超大页面 | 按业务职责拆分复杂 Dialog、Popup、表单和独立流程 |
| 为几行模板创建组件或多层架构 | 反向约束过度拆分、透传封装和无价值抽象 |
| 完成代码后直接结束 | 检查 diff，运行项目已有验证命令，并按事实更新文档 |

## 核心特点

### 1. 以当前仓库为事实来源

Skill 会要求 Codex 在编辑业务文件前检查 `AGENTS.md`、项目级 Skill、依赖版本、相似页面、公共组件、API 层、字典体系、日期工具和验证命令。

它不会因为“其他 Vue 项目通常这样写”就假设当前项目存在某个组件、目录、bridge、接口或状态码。项目事实始终高于通用偏好。

### 2. 明确的四级复用顺序

每次新增能力前依次判断：

1. 当前功能或相似页面中已经稳定工作的实现。
2. 当前项目已确认存在的公共组件、业务组件和工具。
3. Element UI、Element Plus 或 Vant 已提供的能力。
4. 前三者都无法满足明确需求时，才创建自定义实现。

这条顺序既减少重复造轮子，也避免为了“统一”再包一层只透传参数的 `BaseDialog`、`BasePopup` 或工具函数。

### 3. 专门约束 AI 的过度设计倾向

两套 Skill 都明确禁止：

- 为统一命名全量复制、映射接口字段。
- 为简单 VO、查询参数或临时 UI 数据创建实体类。
- 为少量模板机械拆组件，或仅为了减少行数而拆分。
- 用多层 composable、service、manager、adapter、mapper 包装简单逻辑。
- 为当前需求顺手迁移框架、状态管理或无关模块。

组件是否拆分由业务职责、状态、输入输出和维护边界决定，而不是由一个僵硬的行数规则决定。

### 4. 数据契约保持透明

接口返回 `patientName`、`auditStatus`、`phone` 时，优先直接使用这些字段。只有格式化文本、字段拼接、字典文本或纯 UI 状态等真正增加了语义的值，才作为派生数据存在。

字典和状态必须有可追溯来源；日期处理优先复用项目 dayjs 封装或已安装的 dayjs，避免页面里散落原生 `Date`、字符串切割和重复格式化函数。

### 5. 把交互状态当成交付的一部分

主要异步内容需要具备互斥且可恢复的四态：

- **Loading**：首次请求、刷新或加载更多时有明确反馈。
- **Empty**：成功但无数据，不留下空白区域。
- **Error**：失败不伪装成空数据，并提供合理的恢复或重试入口。
- **Content**：成功后清理过期占位，真实内容不会被旧状态遮挡。

保存、审核、删除、上传等提交操作还必须处理 Pending、防重复触发、失败恢复和用户反馈。

### 6. 后台与移动端不是同一份规则换名字

两套 Skill 共享工程原则，但分别覆盖不同端的高频风险：

| Admin 专项 | Mobile 专项 |
| --- | --- |
| Table、Pagination、Query Form | Safe Area、viewport、窄屏适配 |
| 复杂 Dialog 的职责拆分 | Popup、Dialog、Picker 生命周期 |
| 日期范围与接口边界 | fixed/sticky 与滚动容器 |
| 状态 Tag、Badge 与字典语义 | 软键盘遮挡与表单可达性 |
| 权限、排序、筛选和重复提交 | 长列表、下拉刷新与分页失败 |
| 高信息密度下的可扫描展示 | 点击热区、危险操作与 WebView bridge |

### 7. 从检查到文档的完整闭环

每套 Skill 都采用同一条八阶段工作流：

```text
Inspect -> Reuse -> Design -> Implement -> Integrate API
        -> Handle States -> Verify -> Update Documentation
```

最终交付不仅要有代码，还要有实际 diff 检查、项目已有的 lint/typecheck/test/build 结果，以及与真实变化对应的任务、变更、API 或组件文档。

### 8. 20 个压力场景验证规则强度

仓库为每套 Skill 提供 10 个压力场景，不只描述“应该写好代码”，还检查规则能否阻止 AI 为错误实现寻找合理化借口。

覆盖的典型场景包括：

- 项目已有状态组件时仍想新建一个。
- UI 框架已有 Dialog/Popup 时仍想做透传封装。
- 为表格字段更短而全量重映射接口对象。
- 猜测 `auditStatus = "1"` 的业务含义。
- 把复杂审核弹窗继续塞进 900 行页面。
- 把请求失败当成 Empty，或让旧 Error 遮挡 Content。
- 在 WebView 中忽略 Safe Area、软键盘和宿主 bridge 事实。
- 长列表一次性加载全部数据或手写滚动监听。
- 慢请求期间允许重复提交。
- 为完成检查项制造没有事实变化的文档记录。

这些场景位于各 Skill 的 `references/pressure-scenarios.md`，用于规则维护与行为审查，不会在普通开发任务中无条件占用上下文。

## 包含的 Skills

| Skill | 适用场景 | 主要技术栈 |
| --- | --- | --- |
| [`admin-frontend-development`](./admin-frontend-development/) | PC 管理后台、Vue Admin、CRUD、列表、表单、详情与审核流程 | Vue 2/3、Element UI、Element Plus |
| [`mobile-frontend-development`](./mobile-frontend-development/) | H5、Mobile Web、WebView、移动端列表、表单与业务流程 | Vue 2/3、Vant |

两者都适用于实现、修改、调试、重构、Review 和 API 对接任务。Skill 会遵循项目现有的 Options API 或 Composition API、JavaScript 或 TypeScript 选择，不主动推动技术迁移。

## 安装

Codex 支持用户级和仓库级 Skills。安装后会自动检测变更；若没有立即出现，重启 Codex。

### 方式一：使用 Skill Installer

在 Codex 中调用内置的 `$skill-installer`，让它从本仓库安装需要的 Skill：

```text
使用 $skill-installer 从 https://github.com/daishaodong/frontend-development-skills
安装 admin-frontend-development 和 mobile-frontend-development。
```

### 方式二：安装到个人目录

用户级 Skill 对所有项目可用。克隆仓库后，将需要的目录复制到 `~/.agents/skills`：

```bash
git clone https://github.com/daishaodong/frontend-development-skills.git
mkdir -p ~/.agents/skills
cp -R frontend-development-skills/admin-frontend-development ~/.agents/skills/
cp -R frontend-development-skills/mobile-frontend-development ~/.agents/skills/
```

只需要其中一套时，仅复制对应目录即可。

### 方式三：随项目共享

将 Skill 放进项目的 `.agents/skills` 并提交到代码仓库，团队成员在该项目中启动 Codex 时即可使用同一套工程规则：

```text
your-project/
└── .agents/
    └── skills/
        ├── admin-frontend-development/
        └── mobile-frontend-development/
```

Codex 还支持以符号链接方式引用 Skill 目录。完整加载位置与作用域说明请查看 [OpenAI 官方 Codex Skills 文档](https://developers.openai.com/codex/skills/)。

## 使用

当任务与 Skill 的 `description` 匹配时，Codex 可以自动选择它。为了让关键任务的行为更明确，也可以使用 `$` 显式调用。

后台管理端示例：

```text
使用 $admin-frontend-development，按当前项目约定实现用户审核列表；
复用已有查询、表格和字典能力，完成接口对接、状态处理、验证与文档同步。
```

移动端示例：

```text
使用 $mobile-frontend-development，按当前项目约定实现订单详情和取消订单流程；
检查 WebView、Safe Area、危险操作确认、重复提交和窄屏表现，并完成验证。
```

代码审查示例：

```text
使用 $admin-frontend-development 审查这次 Vue 后台改动，重点检查重复实现、
接口字段映射、字典来源、异步四态、组件边界和缺失验证；先列出问题，不修改代码。
```

描述任务时，提供具体业务目标、验收条件和必要限制，效果会比“帮我写一个页面”更稳定。

## 规则优先级

Skill 不会覆盖项目自己的事实。当规则冲突时，按以下顺序处理：

1. 明确的业务需求。
2. 当前项目的 `AGENTS.md`、项目级 Skill 和明确规范。
3. 当前项目已经稳定使用的实现模式。
4. 本仓库提供的 Skill。
5. 通用最佳实践。
6. AI 自己偏好的架构方式。

这意味着它不会强迫 Vue 2 项目迁移到 Vue 3，不会把 Options API 擅自改成 Composition API，也不会因为通用最佳实践而推翻项目中已验证的约定。

## 适合与不适合

适合：

- 已经有代码规范和公共能力，希望 AI 主动发现并遵循的 Vue 项目。
- 经常开发后台 CRUD、表格、表单、审核、详情或移动端业务流程的团队。
- 希望降低 AI 代码 Review 成本，减少返工和风格漂移的开发者。
- 需要同时约束实现、验证、状态处理和文档维护的持续开发任务。

不适合：

- 需要一个开箱即用的 UI 组件库或后台模板。
- 希望 Skill 直接提供业务接口、页面设计稿或项目脚手架。
- 非 Vue 技术栈，或不使用 Element UI、Element Plus、Vant 的专项场景。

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

- `SKILL.md`：触发范围、强制工作流、工程规则、禁止模式和完成检查清单。
- `agents/openai.yaml`：展示名称、简短说明和默认提示词。
- `references/pressure-scenarios.md`：仅供 Skill 维护与行为测试使用的压力场景。

## 维护与贡献

欢迎提交 Issue 或 Pull Request，尤其欢迎补充真实项目中反复出现的 AI 前端错误模式。

修改规则时，请同时检查对应压力场景。如果新规则用于阻止一种常见错误，应增加能够复现该错误的场景，并确认规则不存在容易绕过的表述。

提交前请确认：

- 修改范围与问题直接相关。
- 两套 Skill 的共性规则在需要时保持一致。
- Skill 的触发描述仍然准确。
- 压力场景能覆盖新增或调整的约束。
- 文档、示例和实际目录结构一致。

## License

本项目采用 [MIT License](./LICENSE) 开源，可自由使用、修改和分发。

如果这些 Skills 帮你减少了一次重复封装、一次错误字段映射或一轮无效 Review，欢迎 [Star 本仓库](https://github.com/daishaodong/frontend-development-skills)。
