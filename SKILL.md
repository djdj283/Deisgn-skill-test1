---
name: md-design-spec
description: Unified design specification skill scaffold for MD projects. Covers icon library, component library, design tokens, and governance rules. Current implemented categories are Icons and Tokens (neutral + brand/functional colors).
---

# MD 设计规范 Skill（总入口）

## 目标

把设计资产按统一规范管理，形成一个可扩展的设计规范 Skill，覆盖：

- 图标库（Icons）
- 组件库（Components）
- 设计 Token（Typography / Color / Spacing 等）
- 其他设计与交互规则（Rules）

当前阶段已完成：**图标类别 + Token（中性色 + 品牌/功能色）类别**。

## 分类结构

- `categories/icons/SKILL.md`：图标类别完整规则（已整合完成）
- `categories/components/`：组件类别（待补充）
- `categories/tokens/SKILL.md`：设计 Token 类别（已完成中性色 + 品牌/功能色规范）
- `categories/rules/`：通用规则类别（待补充）

## 使用优先级

1. 先读本文件，确认任务属于哪个类别。
2. 涉及图标时，严格使用 `categories/icons/SKILL.md`。
3. 若任务跨多个类别，先应用图标规范，再追加组件 / Token / 规则约束。

## 当前已生效规范（图标）

- 图标来源：MD 平台在线 iconfont
- 每次按页面语义从该库中匹配图标
- 类名前缀：`mj-`
- 基础类：`mjbase`
- 元素类格式：`mjbase mj-{font_class}`
- 禁止默认引入第三方图标库（除非明确要求）

## 当前已生效规范（Token）

- 已定义中性色 12 阶：Dark / N1-N10 / Light
- 已定义 N1-N10 的 Hover / Click 交互态
- 已定义品牌/功能色：Brand、Info、Success、Warning、Error、Accent
- 强制使用语义化 token，禁止硬编码颜色
- 详细规范见 `categories/tokens/SKILL.md`

## 后续扩展约定

新增类别时，保持同样组织方式：

1. 在 `categories/<category>/SKILL.md` 写完整规范。
2. 在本文件“分类结构”里登记入口。
3. 在根目录 `README.md` 同步更新说明。
