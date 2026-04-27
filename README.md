# MD 设计规范 Skill 使用说明

这个目录已经从“仅图标 skill”升级为“设计规范 skill 入口”，当前已完成**图标类别 + Token（中性色 + 品牌/功能色）**整合。

## 1) 当前结构

- `SKILL.md`：设计规范总入口（类别索引）
- `categories/icons/SKILL.md`：图标类别完整规范（已完成）
- `ICON_LOOKUP.md`：兼容旧入口的跳转说明

## 2) 当前可用类别

目前已落地：

- Icons（图标库）
- Tokens（中性色 + 品牌/功能色规范）

后续可继续扩展：

- Components（组件库）
- Tokens（字体、间距、圆角、阴影、动效等）
- Rules（其他通用规则）

## 3) 图标类别怎么用

直接使用 `categories/icons/SKILL.md` 作为图标标准，核心约束如下：

- 仅使用 MD 在线 iconfont
- 类名格式固定为 `mjbase mj-{font_class}`
- 优先从在线 CSS 检索 `mj-*` 类名
- 保持 ARIA 可访问性语义

## 4) 团队接入建议

- 项目级使用：把该目录纳入仓库版本管理
- 全局复用：复制到 `~/.cursor/skills/md-base-icons/`

## 5) 后续扩展规范

新增任何类别时，统一按以下约定：

1. 在 `categories/<category>/SKILL.md` 写完整规则。
2. 在根 `SKILL.md` 增加类别入口。
3. 在本 `README.md` 更新可用状态。

## 6) Token 中性色入口

颜色 Token 规范已落地到：

- `categories/tokens/SKILL.md`
