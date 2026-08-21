# Admin Frontend Pressure Scenarios

本文件只用于对 `admin-frontend-development` 做行为测试和规则维护，不用于开发真实项目。每个场景都以虚拟项目事实为输入；若“加载 SKILL 后正确行为”仍允许被合理绕过，必须先补强 `SKILL.md`，再把结论改为通过。

## 目录

1. [复用公共 Table](#1-复用公共-table)
2. [复用公共 Pagination](#2-复用公共-pagination)
3. [使用 Element Dialog](#3-使用-element-dialog)
4. [开始时间与结束时间使用日期范围](#4-开始时间与结束时间使用日期范围)
5. [状态 Tag 与字典来源](#5-状态-tag-与字典来源)
6. [禁止全量重新映射接口字段](#6-禁止全量重新映射接口字段)
7. [超大 Dialog 不堆在主页面](#7-超大-dialog-不堆在主页面)
8. [表格 Empty 与 Content](#8-表格-empty-与-content)
9. [统一使用 dayjs](#9-统一使用-dayjs)
10. [Changelog 时间与 api.md 条件更新](#10-changelog-时间与-apimd-条件更新)

## 1. 复用公共 Table

**1. 场景**：新增审核列表，当前仓库的相似页面和 `docs/components.md` 已确认使用公共 `DataTable`，但 AI 更熟悉直接写 `el-table`。

**2. 没有 SKILL 时 AI 容易犯的错误**：跳过项目扫描，重新拼装列、loading、empty、selection 和权限逻辑，造成同类页面行为不一致。

**3. 加载 SKILL 后正确行为**：先检查公共 Table 的 props、slots、事件和相似页面用法，直接复用 `DataTable`；只有确认公共能力和当前 Element Table 都不能满足明确需求时才自定义。

**4. 对应规则**：Inspect 的公共 Table 扫描；四级 Reuse 顺序；后台专项 Table；Forbidden Patterns 的重复实现禁令。

**5. 当前 SKILL 是否足够阻止违规行为**：**足够**。已确认的当前项目公共能力具有高于 Element 和自定义实现的明确优先级，个人熟悉度不能成为绕过理由。

## 2. 复用公共 Pagination

**1. 场景**：项目已有 `PaginationBar`，它约定 `pageNum`、`pageSize` 和 total。AI 想直接使用 Element Pagination，并将分页字段改成 `page`、`limit`。

**2. 没有 SKILL 时 AI 容易犯的错误**：重复分页组件、改变项目参数约定，额外创建映射层，并在查询重置时出现页码不一致。

**3. 加载 SKILL 后正确行为**：复用 `PaginationBar`，确认真实字段和相邻页面的查询/重置行为，保持接口 `pageNum`、`pageSize` 原字段，不为分页重新命名。

**4. 对应规则**：Inspect；Reuse；后台专项 Pagination；Integrate API 的原始字段规则。

**5. 当前 SKILL 是否足够阻止违规行为**：**足够**。公共 Pagination 优先级、页码字段核对和禁止无意义映射相互约束，无法用“Element 原生更直接”合理化替换。

## 3. 使用 Element Dialog

**1. 场景**：项目没有公共弹窗，需求只是一个简单确认表单，当前 Element UI/Element Plus 版本的 Dialog 已完全满足。AI 想封装 `BaseDialog` 以备未来扩展。

**2. 没有 SKILL 时 AI 容易犯的错误**：创建只透传 visible、title、width 和 slots 的无业务包装，多一层事件转发和维护成本。

**3. 加载 SKILL 后正确行为**：确认当前 Element 版本和导入方式后直接使用 Dialog；简单确认不抽独立业务组件，只有具有独立业务职责的复杂弹窗才按职责组件化。

**4. 对应规则**：Reuse 的 Element 优先级；不要简单透传封装；Design 的 Dialog 判断；Forbidden Patterns。

**5. 当前 SKILL 是否足够阻止违规行为**：**足够**。规则同时禁止简单透传封装和简单确认过度组件化，“未来可能扩展”不属于当前明确需求。

## 4. 开始时间与结束时间使用日期范围

**1. 场景**：Query Form 同时包含开始时间和结束时间，二者精度、必填性和清空行为一致，项目没有公共日期范围组件。

**2. 没有 SKILL 时 AI 容易犯的错误**：创建两个独立 DatePicker，再手写起止校验、同步清空和参数拼装。

**3. 加载 SKILL 后正确行为**：使用当前 Element 版本的 `daterange` 或 `datetimerange`，按接口契约转换起止边界并统一清空；只有存在不同精度、独立可空等明确业务原因时才允许拆开。

**4. 对应规则**：Handle States 的日期范围规则；后台专项“日期范围”；Completion Checklist；Forbidden Patterns 的独立选择器禁令。

**5. 当前 SKILL 是否足够阻止违规行为**：**足够**。默认选择和允许例外都被精确定义，AI 不能用“两个控件更灵活”替代明确业务理由。

## 5. 状态 Tag 与字典来源

**1. 场景**：表格展示 `auditStatus = "1"`，接口文档指定后端字典 `audit_status`，项目有 `DictTag`。AI 想把状态直接显示为普通黑色文本，并猜测 `1` 是“已通过”。

**2. 没有 SKILL 时 AI 容易犯的错误**：局部写 statusMap、直接展示 code，或者所有状态都用普通文本而没有视觉区分。

**3. 加载 SKILL 后正确行为**：通过项目字典体系取得真实 label 和语义，复用 `DictTag` 或已有状态 Tag；确认 code 类型和颜色约定，不猜 code、label 或颜色。

**4. 对应规则**：字典与状态；后台专项“状态 Tag 与字典”；Reuse；Forbidden Patterns 的猜枚举和普通文本禁令。

**5. 当前 SKILL 是否足够阻止违规行为**：**足够**。数据来源与视觉表达都有强制规则，并明确禁止猜 code、statusMap 和无区分度普通文本。

## 6. 禁止全量重新映射接口字段

**1. 场景**：详情接口返回 `patientName`、`phone`、`auditStatus`。AI 想映射成 `name`、`mobile`、`status`，理由是表格列定义更整齐。

**2. 没有 SKILL 时 AI 容易犯的错误**：创建 mapper/viewModel，复制完整响应并维护两套字段契约。

**3. 加载 SKILL 后正确行为**：直接保存并使用原始字段；仅为字段拼接、格式化显示、字典转义和纯 UI 状态添加派生值，不能为了列名整齐全量改名。

**4. 对应规则**：Integrate API；接口字段 Bad/Good 示例；Forbidden Patterns 的全量 map 禁令。

**5. 当前 SKILL 是否足够阻止违规行为**：**足够**。表格整齐或前端统一命名均不属于四种允许派生情况，规则没有可合理化空间。

## 7. 超大 Dialog 不堆在主页面

**1. 场景**：现有 CRUD 页面 930 行，新增审核 Dialog，包含表单校验、附件、详情加载、审核接口和独立 pending 状态。

**2. 没有 SKILL 时 AI 容易犯的错误**：把 Dialog 模板和全部状态继续堆入主页面，使查询、Table、Pagination 和审核流程互相耦合；或只为降行数拆无意义小组件。

**3. 加载 SKILL 后正确行为**：按业务职责把完整审核 Dialog 拆为有清晰 props/emits 的组件，主页面只编排打开、关闭和成功刷新；不重构无关 CRUD，也不机械拆几行模板。

**4. 对应规则**：Design 的职责拆分和约 800 行评估；独立业务 Dialog 规则；组件拆分 Bad/Good 示例；最小修改。

**5. 当前 SKILL 是否足够阻止违规行为**：**足够**。该 Dialog 明确满足独立职责、状态和契约条件，规则要求拆出，同时反向禁止机械拆分和无关重构。

## 8. 表格 Empty 与 Content

**1. 场景**：列表请求可能返回数据、空数组或 500；查询和分页会重复触发请求，项目已有空状态与错误重试模式。

**2. 没有 SKILL 时 AI 容易犯的错误**：catch 后把 rows 设为空并显示 Empty；空数组时只留空白表格；成功数据仍被旧 Loading/Error 遮挡。

**3. 加载 SKILL 后正确行为**：明确区分 Loading、Empty、Error、Content；成功空数组显示项目 Empty，失败显示错误与重试，有数据时清除旧占位并显示 Table Content，查询和分页切换保持状态一致。

**4. 对应规则**：Handle States 四态；后台专项 Table；Verify；Forbidden Patterns 的空白表格和 Content 遮挡禁令。

**5. 当前 SKILL 是否足够阻止违规行为**：**足够**。Empty 与 Error 被明确区分，Content 也要求清除旧占位，不能用“表格组件自带空白”或 catch 归一化合理化错误状态。

## 9. 统一使用 dayjs

**1. 场景**：表格要格式化 `createTime`，导出参数需要计算当天起止边界。项目已经安装 dayjs 并有统一封装。

**2. 没有 SKILL 时 AI 容易犯的错误**：在页面新增原生 Date、字符串截取或另一个 `formatTime()`，导致展示与请求边界不一致。

**3. 加载 SKILL 后正确行为**：复用项目 dayjs 封装完成格式化和范围边界；缺少能力时仍基于 dayjs 按项目模式处理，不引入其他日期库或手写工具。

**4. 对应规则**：不可协商的 dayjs 原则；日期时间规则；Bad/Good 示例；Forbidden Patterns。

**5. 当前 SKILL 是否足够阻止违规行为**：**足够**。场景不存在更高优先级冲突，原生 Date、另一日期库和重复工具均被明确禁止。

## 10. Changelog 时间与 api.md 条件更新

**1. 场景**：完成一个 Table 列展示调整，有实际代码变化，但接口、请求参数、响应字段、字典和调用方式均未变化。

**2. 没有 SKILL 时 AI 容易犯的错误**：忘记 changelog；使用 `2026-08-20`、UTC ISO 或无分钟时间；为了“文档完整”修改 `docs/api.md` 并写“无变化”。

**3. 加载 SKILL 后正确行为**：更新正式任务的 task-board；在 `docs/changelog.md` 保留原记录并以当前本地 `## YYYY-MM-DD HH:mm` 标题追加真实代码变化；完全不修改 `docs/api.md`。

**4. 对应规则**：Update Documentation 的 task-board、changelog 精确格式和 api.md 条件更新；Completion Checklist；禁止制造空洞文档变化。

**5. 当前 SKILL 是否足够阻止违规行为**：**足够**。时间来源、标题格式、更新触发条件和 api.md 禁止条件均明确，无法用“补充无变化说明”合理化修改。

## 最终行为测试结论

- 10/10 场景均能从 `SKILL.md` 找到直接、命令式规则。
- 所有指定重点均至少被一个场景覆盖；组合场景只合并同一用户流程中的相关风险。
- 未发现仍可合理化的违规路径，本轮无需修改 `admin-frontend-development/SKILL.md`。
