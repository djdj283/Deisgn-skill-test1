---
name: md-design-spec-tokens
description: MD 设计规范 Token。包含颜色、透明度、阴影、材质、字体与圆角规范，可直接用于生成设计变量与组件样式。
---

# Token 规范（完整表格版）

## 0. AI 调用说明（严格执行）

### 0.1 调用目标

- 当任务涉及视觉样式（颜色、透明度、阴影、材质、字体、圆角），必须以本文件为唯一 token 来源。
- 输出代码时，优先输出 token 变量引用，不直接写死 `hex/rgba/px`（仅表格解释或 fallback 说明可出现字面值）。

### 0.2 执行顺序

| 步骤 | 必做动作 |
|---|---|
| Step 1 | 先按需求识别 token 类型：颜色 / 透明度 / 阴影 / 材质 / 字体 / 圆角 |
| Step 2 | 到对应章节查表取值：A-K |
| Step 3 | 若是组件场景，优先使用 G/H/I 的成套材质 token |
| Step 4 | 若遇冲突，按“全局规则 > 专项规则 > 示例”的优先级决策 |
| Step 5 | 输出时附上 token 名称与语义说明，保证可追溯 |

### 0.3 章节索引（快速定位）

| 类型 | 章节 |
|---|---|
| 全局约束 | A |
| 中性色 | B |
| 品牌/功能色 | C |
| 渐变 | D |
| 透明度 | E |
| 阴影 | F |
| 常用材质组合 | G |
| 特殊材质组合 | H |
| 材质变量清单 | I |
| 字体系统 | J |
| 圆角系统 | K |
| 页面适配规则 | L |

### 0.4 失败兜底规则

- 查不到完全匹配项时，不得自行发明新色值；先在同类 token 中选择最接近语义等级。
- 存在多个可选值时，默认选“中性、保守、可复用”方案，并在输出中说明替代关系。
- 暗/亮主题同时存在时，必须成对输出，禁止只给单主题值。

## A. 全局规则

| 规则项 | 说明 |
|---|---|
| 取值来源 | 所有颜色必须来自本规范 |
| 代码约束 | 禁止业务代码直接写 hex/rgba，统一走 token |
| 亮主题 | 基准使用 2 档；面性 hover 用 3 档；文字/线性图标 hover 用 4 档 |
| 暗主题 | 面性基准仍用 2 档；文字/线性图标常态用 4 档 |
| 暗主题轻浅色 | 在轻浅色基础上叠加 `Light 12%`（`#ffffff` 12%） |
| 中性色默认实现（新增） | 非特殊情况（如元素重叠）下，中性色统一优先使用 `N1 + 透明度`（E2/E3 规则）实现，优先级高于 B 节中性色固定色阶 |

## B. 中性色（Neutral）

> 优先级说明：默认优先使用 E2/E3 的 `N1 + 透明度` 体系；仅在特殊场景（如元素重叠、语义需固定色阶）时使用本节固定色阶值。

### B1. 基础色（12 色）

| 颜色代号 | 颜色值 | 用途说明 |
|---|---|---|
| Dark | `#000000` | 纯黑 |
| N1 | `#313438` | 标题 |
| N2 | `#60656c` | 正文 |
| N3 | `#92989f` | 辅文 |
| N4 | `#aeb2b7` | 次文 |
| N5 | `#c8cbd0` | 提示/占位 |
| N6 | `#dadde0` | 间隔/线框 |
| N7 | `#eff0f2` | 一级背景 |
| N8 | `#f3f4f6` | 二级背景 |
| N9 | `#f7f8fa` | 标准背景 |
| N10 | `#fafbfc` | 四级背景 |
| Light | `#ffffff` | 纯白 |

### B2. 交互状态

| 色阶 | Base | Hover | Click |
|---|---|---|---|
| N1 | `#313438` | `#181e25` | `#000000` |
| N2 | `#60656c` | `#484c51` | `#2a2f36` |
| N3 | `#92989f` | `#787e87` | `#60656c` |
| N4 | `#aeb2b7` | `#92989f` | `#787e87` |
| N5 | `#c8cbd0` | `#aeb2b7` | `#92989f` |
| N6 | `#dadde0` | `#d2d6da` | `#c8cbd0` |
| N7 | `#eff0f2` | `#dee0e4` | `#d2d6da` |
| N8 | `#f3f4f6` | `#e9eaed` | `#dee0e4` |
| N9 | `#f7f8fa` | `#eff0f2` | `#e9eaed` |
| N10 | `#fafbfc` | `#f3f4f6` | `#eff0f2` |

## C. 品牌 & 功能色

### C1. 主状态色

| 色组 | Base(2) | Hover(3) | TextHover/暗主题文字常态(4) | Click(1) |
|---|---|---|---|---|
| Brand | `#1a7af8` | `#338bff` | `#4d9aff` | `#0c6ceb` |
| Info | `#1a7af8` | `#338bff` | `#4d9aff` | `#0c6ceb` |
| Success | `#16d9a8` | `#2ee5b8` | `#45e5bd` | `#0acc9c` |
| Warning | `#ffab00` | `#ffbc33` | `#ffc44d` | `#f2a200` |
| Error | `#ff2b00` | `#ff5533` | `#ff6a4d` | `#f22800` |
| Accent(Pink) | `#ff3366` | `#ff668c` | `#ff809f` | `#f22458` |

### C2. 透明态

| 色组 | 提示背景 8% | 轻浅按钮 12% | 轻浅 Hover 16% | 轻浅 Click 20% | 禁用 30% |
|---|---|---|---|---|---|
| Brand / Info | `rgba(26,122,248,0.08)` | `rgba(26,122,248,0.12)` | `rgba(26,122,248,0.16)` | `rgba(26,122,248,0.2)` | `rgba(26,122,248,0.3)` |
| Success | `rgba(22,217,168,0.08)` | `rgba(22,217,168,0.12)` | `rgba(22,217,168,0.16)` | `rgba(22,217,168,0.2)` | `rgba(22,217,168,0.3)` |
| Warning | `rgba(255,171,0,0.08)` | `rgba(255,171,0,0.12)` | `rgba(255,171,0,0.16)` | `rgba(255,171,0,0.2)` | `rgba(255,171,0,0.3)` |
| Error | `rgba(255,43,0,0.08)` | `rgba(255,43,0,0.12)` | `rgba(255,43,0,0.16)` | `rgba(255,43,0,0.2)` | `rgba(255,43,0,0.3)` |
| Accent(Pink) | `rgba(255,51,102,0.08)` | `rgba(255,51,102,0.12)` | `rgba(255,51,102,0.16)` | `rgba(255,51,102,0.2)` | `rgba(255,51,102,0.3)` |

## D. 渐变色

### D1. 渐变交互规则

| 状态 | 规则 |
|---|---|
| Base | 使用定义好的双端点渐变 |
| Hover | 端点颜色改为 `rgba(..., 0.9)` |
| Click | 使用 Base 渐变并叠加 `opacity: 0.8` |

### D2. 渐变定义

| 色组 | Base | Hover | Click |
|---|---|---|---|
| Brand / Info | `linear-gradient(to right, #33adff, #1a7af8)` | `linear-gradient(to right, rgba(51,173,255,0.9), rgba(26,122,248,0.9))` | `linear-gradient(to right, #33adff, #1a7af8)` + `opacity: 0.8` |
| Success | `linear-gradient(to right, #61f2da, #16d9b8)` | `linear-gradient(to right, rgba(97,242,218,0.9), rgba(22,217,184,0.9))` | `linear-gradient(to right, #61f2da, #16d9b8)` + `opacity: 0.8` |
| Warning | `linear-gradient(to right, #ffcc33, #ff9500)` | `linear-gradient(to right, rgba(255,204,51,0.9), rgba(255,149,0,0.9))` | `linear-gradient(to right, #ffcc33, #ff9500)` + `opacity: 0.8` |
| Error | `linear-gradient(to right, #ff7733, #ff2b00)` | `linear-gradient(to right, rgba(255,119,51,0.9), rgba(255,43,0,0.9))` | `linear-gradient(to right, #ff7733, #ff2b00)` + `opacity: 0.8` |
| Accent(Pink) | `linear-gradient(to right, #ff9580, #ff3366)` | `linear-gradient(to right, rgba(255,149,128,0.9), rgba(255,51,102,0.9))` | `linear-gradient(to right, #ff9580, #ff3366)` + `opacity: 0.8` |

## E. 透明度规范（Opacity）

### E1. 基础透明度（14 级）

| Alpha Key | 百分比 | Dark 基础 | Light 基础 |
|---|---|---|---|
| 100 | 100% | `rgba(0,0,0,1)` | `rgba(255,255,255,1)` |
| 90 | 90% | `rgba(0,0,0,0.9)` | `rgba(255,255,255,0.9)` |
| 80 | 80% | `rgba(0,0,0,0.8)` | `rgba(255,255,255,0.8)` |
| 70 | 70% | `rgba(0,0,0,0.7)` | `rgba(255,255,255,0.7)` |
| 60 | 60% | `rgba(0,0,0,0.6)` | `rgba(255,255,255,0.6)` |
| 50 | 50% | `rgba(0,0,0,0.5)` | `rgba(255,255,255,0.5)` |
| 40 | 40% | `rgba(0,0,0,0.4)` | `rgba(255,255,255,0.4)` |
| 30 | 30% | `rgba(0,0,0,0.3)` | `rgba(255,255,255,0.3)` |
| 20 | 20% | `rgba(0,0,0,0.2)` | `rgba(255,255,255,0.2)` |
| 16 | 16% | `rgba(0,0,0,0.16)` | `rgba(255,255,255,0.16)` |
| 12 | 12% | `rgba(0,0,0,0.12)` | `rgba(255,255,255,0.12)` |
| 8 | 8% | `rgba(0,0,0,0.08)` | `rgba(255,255,255,0.08)` |
| 4 | 4% | `rgba(0,0,0,0.04)` | `rgba(255,255,255,0.04)` |
| 0 | 0% | `rgba(0,0,0,0)` | `rgba(255,255,255,0)` |

### E2. 亮主题透明度应用（基于 N1 `#313438`）

#### E2.1 文字与界面元素

| 应用场景 | 透明度规则 | 颜色值 |
|---|---|---|
| 标题 | N1 100% | `#313438` |
| 正文 | N1 70% | `rgba(49,52,56,0.7)` |
| 辅文 | N1 50% | `rgba(49,52,56,0.5)` |
| 次文 | N1 40% | `rgba(49,52,56,0.4)` |
| 提示/占位 | N1 30% | `rgba(49,52,56,0.3)` |
| 间隔/线框 | N1 16% | `rgba(49,52,56,0.16)` |
| 描边 | N1 12% | `rgba(49,52,56,0.12)` |
| 分割 | N1 8% | `rgba(49,52,56,0.08)` |
| 卡片背景 | N1 4% | `rgba(49,52,56,0.04)` |
| 空/纯白 | Light 0% | `#ffffff` |

#### E2.2 蒙层与状态

| 应用场景 | 透明度规则 | 颜色值 |
|---|---|---|
| 鼠标提示 | N1 90% | `rgba(49,52,56,0.9)` |
| 强化蒙层 | N1 70% | `rgba(49,52,56,0.7)` |
| 标准蒙层 | N1 50% | `rgba(49,52,56,0.5)` |
| 禁用 | N1 30% | `rgba(49,52,56,0.3)` |
| 失效 | N1 16% | `rgba(49,52,56,0.16)` |

#### E2.3 背景层级

| 应用场景 | 对应色 | 颜色值 |
|---|---|---|
| 强化背景 | N7 | `#eff0f2` |
| 二级背景 | N8 | `#f3f4f6` |
| 标准背景 | N9 | `#f7f8fa` |
| 四级背景 | N10 / Light | `#fafbfc` / `#ffffff` |

### E3. 暗主题透明度应用

#### E3.1 文字与界面元素

| 应用场景 | 透明度规则 | 颜色值 |
|---|---|---|
| 标题 | Light 100% | `#ffffff` |
| 正文 | Light 70% | `rgba(255,255,255,0.7)` |
| 辅文 | Light 50% | `rgba(255,255,255,0.5)` |
| 次文 | Light 40% | `rgba(255,255,255,0.4)` |
| 提示/占位 | Light 30% | `rgba(255,255,255,0.3)` |
| 间隔/线框 | Light 16% | `rgba(255,255,255,0.16)` |
| 描边 | Light 12% | `rgba(255,255,255,0.12)` |
| 分割 | Light 8% | `rgba(255,255,255,0.08)` |
| 卡片背景 | Light 4% | `rgba(255,255,255,0.04)` |
| 空 | Light 0% | `rgba(255,255,255,0)` |

#### E3.2 蒙层与状态

| 应用场景 | 透明度规则 | 颜色值 |
|---|---|---|
| 鼠标提示 | Light 90% | `rgba(255,255,255,0.9)` |
| 强化蒙层 | Dark 70% | `rgba(0,0,0,0.7)` |
| 标准蒙层 | Dark 50% | `rgba(0,0,0,0.5)` |
| 禁用 | Light 30% | `rgba(255,255,255,0.3)` |
| 失效 | Light 16% | `rgba(255,255,255,0.16)` |

#### E3.3 背景层级

| 应用场景 | 对应色 | 颜色值 |
|---|---|---|
| 一级面板 | DN7 | `#34393f` |
| 二级面板 | DN8 | `#2a2f36` |
| 三级面板 | DN9 | `#21262d` |
| 标准背景 | DN10 | `#181e25` |

### E4. 三种主题背景色对应关系

| 主题 | 一级面板 | 二级面板 | 三级面板 | 标准背景 |
|---|---|---|---|---|
| 白主题 | N7 `#eff0f2` | N8 `#f3f4f6` | N9 `#f7f8fa` | Light `#ffffff` |
| 灰主题 | Light `#ffffff` | N10 `#fafbfc` | N9 `#f7f8fa` | N7 / N9 `#eff0f2 / #f7f8fa` |
| 暗主题 | DN7 `#34393f` | DN8 `#2a2f36` | DN9 `#21262d` | DN10 `#181e25` |

## F. 基础阴影系统（Shadow）

### F1. 亮主题阴影

| 级别 | 用途 | 颜色规则 | 偏移 | 模糊 | CSS Shadow |
|---|---|---|---|---|---|
| XS | 按钮 | N1 8% | X=2px Y=2px | 4px | `2px 2px 4px 0px rgba(49,52,56,0.08)` |
| S | 工具栏 | N1 8% | X=2px Y=2px | 8px | `2px 2px 8px 0px rgba(49,52,56,0.08)` |
| M | 卡片 | N1 8% | X=4px Y=4px | 12px | `4px 4px 12px 0px rgba(49,52,56,0.08)` |
| L | 弹窗 | N1 8% | X=4px Y=4px | 24px | `4px 4px 24px 0px rgba(49,52,56,0.08)` |
| XS-Light | 灰主题 | N1 4% | X=2px Y=2px | 4px | `2px 2px 4px 0px rgba(49,52,56,0.04)` |
| S-Light | 灰主题 | N1 4% | X=2px Y=2px | 8px | `2px 2px 8px 0px rgba(49,52,56,0.04)` |
| M-Light | 灰主题 | N1 4% | X=4px Y=4px | 12px | `4px 4px 12px 0px rgba(49,52,56,0.04)` |
| L-Light | 灰主题 | N1 4% | X=4px Y=4px | 24px | `4px 4px 24px 0px rgba(49,52,56,0.04)` |

### F2. 暗主题阴影

| 级别 | 颜色规则 | 偏移 | 模糊 | CSS Shadow |
|---|---|---|---|---|
| XS | Dark 12% | X=2px Y=2px | 4px | `2px 2px 4px 0px rgba(0,0,0,0.12)` |
| S | Dark 12% | X=2px Y=2px | 8px | `2px 2px 8px 0px rgba(0,0,0,0.12)` |
| M | Dark 12% | X=4px Y=4px | 12px | `4px 4px 12px 0px rgba(0,0,0,0.12)` |
| L | Dark 16% | X=4px Y=4px | 24px | `4px 4px 24px 0px rgba(0,0,0,0.16)` |

### F3. 阴影交互状态增量

| 交互状态 | 透明度调整 |
|---|---|
| Hover | 在当前阴影透明度基础上 `+4%` |
| Click | 在当前阴影透明度基础上 `+8%` |

### F4. 阴影 Token 命名规范

| 类型 | 命名模板 | 示例 |
|---|---|---|
| 亮主题阴影 | `--shadow-light-{level}` | `--shadow-light-xs` |
| 灰主题阴影 | `--shadow-gray-{level}` | `--shadow-gray-m` |
| 暗主题阴影 | `--shadow-dark-{level}` | `--shadow-dark-l` |
| Hover 增量 | `--shadow-opacity-hover-delta` | `--shadow-opacity-hover-delta: 0.04` |
| Click 增量 | `--shadow-opacity-active-delta` | `--shadow-opacity-active-delta: 0.08` |

#### F4.1 CSS Token 示例

```css
:root {
  --shadow-light-xs: 2px 2px 4px 0px rgba(49,52,56,0.08);
  --shadow-light-s: 2px 2px 8px 0px rgba(49,52,56,0.08);
  --shadow-light-m: 4px 4px 12px 0px rgba(49,52,56,0.08);
  --shadow-light-l: 4px 4px 24px 0px rgba(49,52,56,0.08);

  --shadow-gray-xs: 2px 2px 4px 0px rgba(49,52,56,0.04);
  --shadow-gray-s: 2px 2px 8px 0px rgba(49,52,56,0.04);
  --shadow-gray-m: 4px 4px 12px 0px rgba(49,52,56,0.04);
  --shadow-gray-l: 4px 4px 24px 0px rgba(49,52,56,0.04);

  --shadow-dark-xs: 2px 2px 4px 0px rgba(0,0,0,0.12);
  --shadow-dark-s: 2px 2px 8px 0px rgba(0,0,0,0.12);
  --shadow-dark-m: 4px 4px 12px 0px rgba(0,0,0,0.12);
  --shadow-dark-l: 4px 4px 24px 0px rgba(0,0,0,0.16);

  --shadow-opacity-hover-delta: 0.04;
  --shadow-opacity-active-delta: 0.08;
}
```

## G. 常用模块材质举例规范（固定组合）

> 本节用于组件级固定组合，通常与底色、边框、阴影、圆角联合使用。

### G0. 推荐 Token 命名模板（组件材质）

| 类型 | 命名模板 | 示例 |
|---|---|---|
| 底色 | `--surface-{component}-bg-{theme}` | `--surface-modal-bg-light` |
| 边框色 | `--surface-{component}-border-{theme}` | `--surface-card-border-dark` |
| 阴影 | `--surface-{component}-shadow-{theme}` | `--surface-button-shadow-light` |
| 圆角 | `--surface-{component}-radius` | `--surface-tabs-active-radius` |

### G1. 材质规范对比总表

| 组件类型 | 亮主题边框 | 暗主题边框 | 亮主题阴影 | 暗主题阴影 | 阴影级别 |
|---|---|---|---|---|---|
| 弹窗 | N1 12%，1px | Light 8%，1px | N1 8%，4x4，Blur 24px | Dark 12%，4x4，Blur 24px | M |
| 卡片 | N1 12%，1px | Light 8%，1px | N1 8%，4x4，Blur 12px | Dark 12%，4x4，Blur 12px | M |
| 按钮 | N1 16%，1px | Light 12%，1px | N1 8%，2x2，Blur 4px | Dark 12%，2x2，Blur 4px | XS |
| 选项卡选中 | 无 | 无 | N1 8%，2x2，Blur 4px | Dark 12%，2x2，Blur 4px | XS |

### G2. 弹窗（Modal）

#### G2.1 参数表（含 Token 引用）

| 主题 | 底色 | 边框 | 阴影 | 圆角 |
|---|---|---|---|---|
| 亮主题 | `#FFFFFF` (`--surface-modal-bg-light`) | 向内，`rgba(49,52,56,0.12)`，1px (`--surface-modal-border-light`) | `4px 4px 24px 0px rgba(49,52,56,0.08)` (`--surface-modal-shadow-light`) | 12px (`--surface-modal-radius`) |
| 暗主题 | `#21262D`（DN9） (`--surface-modal-bg-dark`) | 向内，`rgba(255,255,255,0.08)`，1px (`--surface-modal-border-dark`) | `4px 4px 24px 0px rgba(0,0,0,0.12)` (`--surface-modal-shadow-dark`) | 12px (`--surface-modal-radius`) |

#### G2.2 CSS 示例

```css
/* 亮主题 - 弹窗 */
background: #ffffff;
border: 1px solid rgba(49,52,56,0.12);
box-shadow: 4px 4px 24px 0px rgba(49,52,56,0.08);
border-radius: 12px;

/* 暗主题 - 弹窗 */
background: #21262d;
border: 1px solid rgba(255,255,255,0.08);
box-shadow: 4px 4px 24px 0px rgba(0,0,0,0.12);
border-radius: 12px;
```

### G3. 卡片（Card）

#### G3.1 参数表（含 Token 引用）

| 主题 | 底色 | 边框 | 阴影 | 圆角 |
|---|---|---|---|---|
| 亮主题 | `#FFFFFF` (`--surface-card-bg-light`) | 向内，`rgba(49,52,56,0.12)`，1px (`--surface-card-border-light`) | `4px 4px 12px 0px rgba(49,52,56,0.08)` (`--surface-card-shadow-light`) | 12px (`--surface-card-radius`) |
| 暗主题 | `#34393F`（DN7） (`--surface-card-bg-dark`) | 向内，`rgba(255,255,255,0.08)`，1px (`--surface-card-border-dark`) | `4px 4px 12px 0px rgba(0,0,0,0.12)` (`--surface-card-shadow-dark`) | 12px (`--surface-card-radius`) |

#### G3.2 CSS 示例

```css
/* 亮主题 - 卡片 */
background: #ffffff;
border: 1px solid rgba(49,52,56,0.12);
box-shadow: 4px 4px 12px 0px rgba(49,52,56,0.08);
border-radius: 12px;

/* 暗主题 - 卡片 */
background: #34393f;
border: 1px solid rgba(255,255,255,0.08);
box-shadow: 4px 4px 12px 0px rgba(0,0,0,0.12);
border-radius: 12px;
```

### G4. 按钮（Button）

#### G4.1 参数表（含 Token 引用）

| 主题 | 底色 | 边框 | 阴影 | 圆角 |
|---|---|---|---|---|
| 亮主题 | `#FFFFFF` (`--surface-button-bg-light`) | 向内，`rgba(49,52,56,0.16)`，1px (`--surface-button-border-light`) | `2px 2px 4px 0px rgba(49,52,56,0.08)` (`--surface-button-shadow-light`) | 12px (`--surface-button-radius`) |
| 暗主题 | `rgba(255,255,255,0.12)` (`--surface-button-bg-dark`) | 向内，`rgba(255,255,255,0.12)`，1px (`--surface-button-border-dark`) | `2px 2px 4px 0px rgba(0,0,0,0.12)` (`--surface-button-shadow-dark`) | 12px (`--surface-button-radius`) |

#### G4.2 CSS 示例

```css
/* 亮主题 - 按钮 */
background: #ffffff;
border: 1px solid rgba(49,52,56,0.16);
box-shadow: 2px 2px 4px 0px rgba(49,52,56,0.08);
border-radius: 12px;

/* 暗主题 - 按钮 */
background: rgba(255,255,255,0.12);
border: 1px solid rgba(255,255,255,0.12);
box-shadow: 2px 2px 4px 0px rgba(0,0,0,0.12);
border-radius: 12px;
```

### G5. 选项卡选中态（Tabs Active）

#### G5.1 参数表（含 Token 引用）

| 主题 | 填充 | 边框 | 阴影 | 圆角 |
|---|---|---|---|---|
| 亮主题 | `#FFFFFF` (`--surface-tabs-active-bg-light`) | 无 | `2px 2px 4px 0px rgba(49,52,56,0.08)` (`--surface-tabs-active-shadow-light`) | 12px (`--surface-tabs-active-radius`) |
| 暗主题 | `rgba(255,255,255,0.12)` (`--surface-tabs-active-bg-dark`) | 无 | `2px 2px 4px 0px rgba(0,0,0,0.12)` (`--surface-tabs-active-shadow-dark`) | 12px (`--surface-tabs-active-radius`) |

#### G5.2 CSS 示例

```css
/* 亮主题 - 选项卡选中 */
background: #ffffff;
box-shadow: 2px 2px 4px 0px rgba(49,52,56,0.08);
border-radius: 12px;

/* 暗主题 - 选项卡选中 */
background: rgba(255,255,255,0.12);
box-shadow: 2px 2px 4px 0px rgba(0,0,0,0.12);
border-radius: 12px;
```

## H. 特殊定制材质规范（固定组合）

> 本节为特殊组件预设材质，优先用于工具栏、唤起面板与下沉式底组件。

### H0. 命名模板（Special Material Tokens）

| 类型 | 命名模板 | 示例 |
|---|---|---|
| 底色 | `--material-{name}-bg-{theme}` | `--material-raised-1-bg-light` |
| 内阴影1 | `--material-{name}-inner-1-{theme}` | `--material-raised-2-inner-1-dark` |
| 内阴影2 | `--material-{name}-inner-2-{theme}` | `--material-raised-1-inner-2-light` |
| 外阴影 | `--material-{name}-shadow-{theme}` | `--material-raised-2-shadow-dark` |
| 边框 | `--material-{name}-border-{theme}` | `--material-raised-1-border-light` |
| 圆角 | `--material-{name}-radius` | `--material-sunken-2-radius` |

### H1. 凸起1（Raised-1，用于工具栏）

#### H1.1 参数表

| 主题 | 底色 | 内阴影1 | 内阴影2 | 边框 | 外阴影 | 圆角 |
|---|---|---|---|---|---|---|
| 亮主题 | `#FFFFFF` | `inset 1px 1px 1px 0px white` | `inset -1px -1px 1px 0px rgba(49,52,56,0.12)` | 向外，`0.5px solid rgba(49,52,56,0.12)` | `2px 2px 8px 0px rgba(49,52,56,0.08)` | 12px |
| 暗主题 | `#34393F`（DN7） | `inset 1px 1px 1px 0px rgba(255,255,255,0.08)` | `inset -1px -1px 1px 0px rgba(0,0,0,0.16)` | 向外，`0.5px solid rgba(255,255,255,0.12)` | `2px 2px 8px 0px rgba(0,0,0,0.12)` | 12px |

#### H1.2 CSS 示例

```css
/* 亮主题 - 凸起1 */
background: #ffffff;
box-shadow:
  inset 1px 1px 1px 0px white,
  inset -1px -1px 1px 0px rgba(49,52,56,0.12),
  2px 2px 8px 0px rgba(49,52,56,0.08);
border: 0.5px solid rgba(49,52,56,0.12);
border-radius: 12px;

/* 暗主题 - 凸起1 */
background: #34393f;
box-shadow:
  inset 1px 1px 1px 0px rgba(255,255,255,0.08),
  inset -1px -1px 1px 0px rgba(0,0,0,0.16),
  2px 2px 8px 0px rgba(0,0,0,0.12);
border: 0.5px solid rgba(255,255,255,0.12);
border-radius: 12px;
```

### H2. 凸起2（Raised-2，用于唤起面板）

#### H2.1 参数表

| 主题 | 底色 | 内阴影1 | 内阴影2 | 边框 | 外阴影 | 圆角 |
|---|---|---|---|---|---|---|
| 亮主题 | `#FAFBFC`（N10） | `inset 1px 1px 1px 0px white` | `inset -1px -1px 1px 0px rgba(49,52,56,0.12)` | 向外，`0.5px solid rgba(49,52,56,0.12)` | `4px 4px 12px 0px rgba(49,52,56,0.08)` | 12px |
| 暗主题 | `#2A2F36`（DN8） | `inset 1px 1px 1px 0px rgba(255,255,255,0.08)` | `inset -1px -1px 1px 0px rgba(0,0,0,0.16)` | 向外，`0.5px solid rgba(255,255,255,0.12)` | `4px 4px 12px 0px rgba(0,0,0,0.12)` | 12px |

#### H2.2 CSS 示例

```css
/* 亮主题 - 凸起2 */
background: #fafbfc;
box-shadow:
  inset 1px 1px 1px 0px white,
  inset -1px -1px 1px 0px rgba(49,52,56,0.12),
  4px 4px 12px 0px rgba(49,52,56,0.08);
border: 0.5px solid rgba(49,52,56,0.12);
border-radius: 12px;

/* 暗主题 - 凸起2 */
background: #2a2f36;
box-shadow:
  inset 1px 1px 1px 0px rgba(255,255,255,0.08),
  inset -1px -1px 1px 0px rgba(0,0,0,0.16),
  4px 4px 12px 0px rgba(0,0,0,0.12);
border: 0.5px solid rgba(255,255,255,0.12);
border-radius: 12px;
```

### H3. 下沉1（Sunken-1，用于轻量底组件）

#### H3.1 参数表

| 主题 | 底色 | 内阴影 | 圆角 |
|---|---|---|---|
| 亮主题 | `rgba(96,101,108,0.08)`（N2 8%） | `inset 0px 0px 4px 0px rgba(49,52,56,0.08)` | 12px |
| 暗主题 | `rgba(255,255,255,0.08)`（Light 8%） | `inset 0px 0px 4px 0px rgba(0,0,0,0.12)` | 12px |

#### H3.2 CSS 示例

```css
/* 亮主题 - 下沉1 */
background: rgba(96,101,108,0.08);
box-shadow: inset 0px 0px 4px 0px rgba(49,52,56,0.08);
border-radius: 12px;

/* 暗主题 - 下沉1 */
background: rgba(255,255,255,0.08);
box-shadow: inset 0px 0px 4px 0px rgba(0,0,0,0.12);
border-radius: 12px;
```

### H4. 下沉2（Sunken-2，用于重底组件）

#### H4.1 参数表

| 主题 | 底色 | 内阴影 | 圆角 |
|---|---|---|---|
| 亮主题 | `rgba(96,101,108,0.16)`（N2 16%） | `inset 0px 0px 4px 0px rgba(49,52,56,0.08)` | 12px |
| 暗主题 | `rgba(255,255,255,0.16)`（Light 16%） | `inset 0px 0px 4px 0px rgba(0,0,0,0.12)` | 12px |

#### H4.2 CSS 示例

```css
/* 亮主题 - 下沉2 */
background: rgba(96,101,108,0.16);
box-shadow: inset 0px 0px 4px 0px rgba(49,52,56,0.08);
border-radius: 12px;

/* 暗主题 - 下沉2 */
background: rgba(255,255,255,0.16);
box-shadow: inset 0px 0px 4px 0px rgba(0,0,0,0.12);
border-radius: 12px;
```

## I. 材质 Token `:root` 变量清单（G/H 合集）

```css
:root {
  /* G - 常用模块材质 */
  --surface-modal-bg-light: #ffffff;
  --surface-modal-border-light: rgba(49,52,56,0.12);
  --surface-modal-shadow-light: 4px 4px 24px 0px rgba(49,52,56,0.08);
  --surface-modal-bg-dark: #21262d;
  --surface-modal-border-dark: rgba(255,255,255,0.08);
  --surface-modal-shadow-dark: 4px 4px 24px 0px rgba(0,0,0,0.12);
  --surface-modal-radius: 12px;

  --surface-card-bg-light: #ffffff;
  --surface-card-border-light: rgba(49,52,56,0.12);
  --surface-card-shadow-light: 4px 4px 12px 0px rgba(49,52,56,0.08);
  --surface-card-bg-dark: #34393f;
  --surface-card-border-dark: rgba(255,255,255,0.08);
  --surface-card-shadow-dark: 4px 4px 12px 0px rgba(0,0,0,0.12);
  --surface-card-radius: 12px;

  --surface-button-bg-light: #ffffff;
  --surface-button-border-light: rgba(49,52,56,0.16);
  --surface-button-shadow-light: 2px 2px 4px 0px rgba(49,52,56,0.08);
  --surface-button-bg-dark: rgba(255,255,255,0.12);
  --surface-button-border-dark: rgba(255,255,255,0.12);
  --surface-button-shadow-dark: 2px 2px 4px 0px rgba(0,0,0,0.12);
  --surface-button-radius: 12px;

  --surface-tabs-active-bg-light: #ffffff;
  --surface-tabs-active-shadow-light: 2px 2px 4px 0px rgba(49,52,56,0.08);
  --surface-tabs-active-bg-dark: rgba(255,255,255,0.12);
  --surface-tabs-active-shadow-dark: 2px 2px 4px 0px rgba(0,0,0,0.12);
  --surface-tabs-active-radius: 12px;

  /* H - 特殊定制材质：凸起1 */
  --material-raised-1-bg-light: #ffffff;
  --material-raised-1-inner-1-light: inset 1px 1px 1px 0px white;
  --material-raised-1-inner-2-light: inset -1px -1px 1px 0px rgba(49,52,56,0.12);
  --material-raised-1-shadow-light: 2px 2px 8px 0px rgba(49,52,56,0.08);
  --material-raised-1-border-light: 0.5px solid rgba(49,52,56,0.12);

  --material-raised-1-bg-dark: #34393f;
  --material-raised-1-inner-1-dark: inset 1px 1px 1px 0px rgba(255,255,255,0.08);
  --material-raised-1-inner-2-dark: inset -1px -1px 1px 0px rgba(0,0,0,0.16);
  --material-raised-1-shadow-dark: 2px 2px 8px 0px rgba(0,0,0,0.12);
  --material-raised-1-border-dark: 0.5px solid rgba(255,255,255,0.12);
  --material-raised-1-radius: 12px;

  /* H - 特殊定制材质：凸起2 */
  --material-raised-2-bg-light: #fafbfc;
  --material-raised-2-inner-1-light: inset 1px 1px 1px 0px white;
  --material-raised-2-inner-2-light: inset -1px -1px 1px 0px rgba(49,52,56,0.12);
  --material-raised-2-shadow-light: 4px 4px 12px 0px rgba(49,52,56,0.08);
  --material-raised-2-border-light: 0.5px solid rgba(49,52,56,0.12);

  --material-raised-2-bg-dark: #2a2f36;
  --material-raised-2-inner-1-dark: inset 1px 1px 1px 0px rgba(255,255,255,0.08);
  --material-raised-2-inner-2-dark: inset -1px -1px 1px 0px rgba(0,0,0,0.16);
  --material-raised-2-shadow-dark: 4px 4px 12px 0px rgba(0,0,0,0.12);
  --material-raised-2-border-dark: 0.5px solid rgba(255,255,255,0.12);
  --material-raised-2-radius: 12px;

  /* H - 特殊定制材质：下沉1 */
  --material-sunken-1-bg-light: rgba(96,101,108,0.08);
  --material-sunken-1-inner-light: inset 0px 0px 4px 0px rgba(49,52,56,0.08);
  --material-sunken-1-bg-dark: rgba(255,255,255,0.08);
  --material-sunken-1-inner-dark: inset 0px 0px 4px 0px rgba(0,0,0,0.12);
  --material-sunken-1-radius: 12px;

  /* H - 特殊定制材质：下沉2 */
  --material-sunken-2-bg-light: rgba(96,101,108,0.16);
  --material-sunken-2-inner-light: inset 0px 0px 4px 0px rgba(49,52,56,0.08);
  --material-sunken-2-bg-dark: rgba(255,255,255,0.16);
  --material-sunken-2-inner-dark: inset 0px 0px 4px 0px rgba(0,0,0,0.12);
  --material-sunken-2-radius: 12px;
}
```

## J. 字体规范（Typography）

### J1. 字体家族与回退策略

> 不使用 webfont。`Penrose` 优先，若本机无该字体则自动回退到系统字体链。

| 类型 | 规范 |
|---|---|
| Font Family | `"Penrose", -apple-system, BlinkMacSystemFont, "Segoe UI", "Microsoft YaHei", Helvetica, Arial, sans-serif` |
| 回退原则 | 优先使用 `Penrose`，缺失时按系统字体顺序回退，确保跨设备可用 |

### J2. 字重规范

| 字重名称 | Font Weight |
|---|---|
| Regular | `400` |
| Semibold | `600` |

### J3. 字号及应用（13 档）

| 样式名 | 字号 | 字重 | 单行行高 | 多行行高 | 段间距 | 主副文本间距 | 与图标间距 | 与图形/卡片间距 | 应用场景 |
|---|---:|---:|---:|---:|---:|---|---:|---:|---|
| 40pt_Semibold | 40px | 600 | 56px | 58px | 12px | 与18pt副文本 12px | 16px | 32px | 平台介绍页超大标题 |
| 32pt_Semibold | 32px | 600 | 44px | 46px | 10px | 与18pt副文本 8px | 12px | 24px | 平台页面主频道名 |
| 28pt_Semibold | 28px | 600 | 40px | 42px | 8px | 与18pt副文本 6px | 12px | 24px | 容器内主频道名 |
| 24pt_Semibold | 24px | 600 | 34px | 36px | 8px | 与16pt副文本 4px | 10px | 20px | 二级标题/工具页大标题 |
| 20pt_Semibold | 20px | 600 | 28px | 30px | 6px | 与16pt副文本 2-4px | 8px | 16px | 主容器标题/三级标题 |
| 18pt_Semibold | 18px | 600 | 26px | 28px | 6px | 与14pt副文本 2-4px | 8px | 16px | 小容器标题/正文 |
| 16pt_Semibold | 16px | 600 | 22px | 24px | 4px | 与13pt副文本 2-4px | 6px | 12px | 容器内小标题 |
| 14pt_Semibold | 14px | 600 | 20px | 22px | 4px | 与12pt副文本 2-4px | 6px | 12px | 标签/卡片标题 |
| 13pt_Semibold | 13px | 600 | 18px | 20px | 4px | 与11pt副文本 2px | 4px | 8px | 小标签/属性标题 |
| 12pt_Semibold | 12px | 600 | 16px | 18px | 4px | 与11pt副文本 2px | 4px | 8px | 弱化标题/辅助文字 |
| 11pt_Semibold | 11px | 600 | 16px | 18px | 4px | 副文本组合 2px | 4px | 8px | 弱化标题/辅助文字 |
| 10pt_Semibold | 10px | 600 | 14px | 16px | 2px | 不与正文组合 | 4px | 8px | 宫格菜单标题/小标签 |
| 8pt_Semibold | 8px | 600 | 12px | 16px | 2px | 不与正文组合 | 4px | 8px | 极窄空间文字 |

### J4. 行高与段间距汇总

| 字号 | 单行行高 | 标准多行行高 |
|---:|---:|---:|
| 8pt | 12px | 16px |
| 10pt | 14px | 16px |
| 11pt | 16px | 18px |
| 12pt | 16px | 18px |
| 13pt | 18px | 20px |
| 14pt | 20px | 22px |
| 16pt | 22px | 24px |
| 18pt | 26px | 28px |
| 20pt | 28px | 30px |
| 24pt | 34px | 36px |
| 28pt | 40px | 42px |
| 32pt | 44px | 46px |
| 40pt | 56px | 58px |

### J5. 计算公式

| 项目 | 公式 |
|---|---|
| 单行行高 | `≈ 字号 × 1.4` |
| 多行行高 | `单行行高 + 2px` |
| 段间距 | `字号 × 0.3`（向上取整到偶数） |

### J6. 主副文本搭配间距

| 主标题字号 | 搭配副文本 | 文本间间距 |
|---|---|---|
| 11pt | 8pt | 0-2px |
| 12pt | 10pt | 0-2px |
| 13pt | 11pt | 0-2px |
| 14pt | 12pt | 2-4px |
| 16pt | 13pt | 2-4px |
| 18pt | 14pt | 2-4px |
| 20pt | 16pt | 2-4px |
| 24pt | 16pt | 4px |
| 28pt | 18pt | 6px |
| 32pt | 18pt | 8px |
| 40pt | 18pt | 12px |

### J7. 卡片/图形/图标与文字间距（左右/上下）

#### J7.1 计算公式

| 项目 | 规则 |
|---|---|
| 标准间距 | `字号 × 0.4`，逢单向上取双数 |
| 双倍间距 | 标准间距 `×2`（用于单选框与部分图形/卡片） |

#### J7.2 标准间距表

| 字号 | 8 | 10 | 11 | 12 | 13 | 14 | 16 | 18 | 20 | 24 | 28 | 32 | 40 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 与图标/图形/卡片间距 | 4 | 4 | 4 | 4 | 4 | 6 | 6 | 8 | 8 | 10 | 12 | 12 | 16 |

#### J7.3 双倍间距表（特殊场景）

| 字号 | 8 | 10 | 11 | 12 | 13 | 14 | 16 | 18 | 20 | 24 | 28 | 32 | 40 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 双倍间距（*2） | 8 | 8 | 8 | 8 | 8 | 12 | 12 | 16 | 16 | 20 | 24 | 24 | 32 |

### J8. Typography Token 命名建议

| 类型 | 命名模板 | 示例 |
|---|---|---|
| 字体族 | `--font-family-base` | `--font-family-base` |
| 字重 | `--font-weight-{name}` | `--font-weight-semibold` |
| 字号 | `--font-size-{n}` | `--font-size-18` |
| 行高（单行） | `--line-height-{n}-single` | `--line-height-18-single` |
| 行高（多行） | `--line-height-{n}-multi` | `--line-height-18-multi` |
| 标题样式 | `--text-title-{n}` | `--text-title-24` |
| 图文间距 | `--space-text-visual-{n}` | `--space-text-visual-16` |
| 图文双倍间距 | `--space-text-visual-{n}-double` | `--space-text-visual-16-double` |

#### J8.1 `:root` 示例

```css
:root {
  --font-family-base: "Penrose", -apple-system, BlinkMacSystemFont, "Segoe UI", "Microsoft YaHei", Helvetica, Arial, sans-serif;

  --font-weight-regular: 400;
  --font-weight-semibold: 600;

  --font-size-40: 40px;
  --line-height-40-single: 56px;
  --line-height-40-multi: 58px;

  --font-size-24: 24px;
  --line-height-24-single: 34px;
  --line-height-24-multi: 36px;

  --font-size-18: 18px;
  --line-height-18-single: 26px;
  --line-height-18-multi: 28px;

  --font-size-14: 14px;
  --line-height-14-single: 20px;
  --line-height-14-multi: 22px;

  --space-text-visual-8: 4px;
  --space-text-visual-13: 4px;
  --space-text-visual-16: 6px;
  --space-text-visual-20: 8px;
  --space-text-visual-24: 10px;
  --space-text-visual-40: 16px;

  --space-text-visual-8-double: 8px;
  --space-text-visual-13-double: 8px;
  --space-text-visual-16-double: 12px;
  --space-text-visual-20-double: 16px;
  --space-text-visual-24-double: 20px;
  --space-text-visual-40-double: 32px;
}
```

## K. 圆角（Radius）Token 规范

### K1. 圆角等级表

| 等级 | 值 | 适用场景 |
|---|---|---|
| Circle | `50%` | 用于标签等特殊应用 |
| XL | `12px` | 用于大卡片、高 48px 以上组件 |
| L | `8px` | 用于小卡片、高 32-44px 组件 |
| S | `6px` | 用于 24-28px 组件 |
| XS | `4px` | 用于 16-20px 组件 |
| XXS | `3px` | 用于 12px 及以下组件 |
| 变量圆角 | `X + 间距px` | 用于组件外包容器 |
| EX（半直半圆） | 组合圆角 | 用于部分特殊面板 |

### K2. 使用规则

- 常规组件优先使用固定等级：`XL/L/S/XS/XXS`。
- 纯圆形或胶囊态优先使用 `Circle: 50%`。
- 外包容器遵循“变量圆角”：`容器圆角 = 内部组件圆角 X + 间距`。
- 特殊面板可使用 `EX（半直半圆）`，即部分角保持直角、部分角使用半圆角。

### K3. Radius Token 命名建议

| 类型 | 命名模板 | 示例 |
|---|---|---|
| 固定圆角 | `--radius-{size}` | `--radius-l` |
| 圆形比例 | `--radius-circle` | `--radius-circle` |
| 变量圆角 | `--radius-variable-{base}-{space}` | `--radius-variable-8-4` |
| 特殊面板（半直半圆） | `--radius-ex-*` | `--radius-ex-panel` |

### K4. `:root` 示例

```css
:root {
  --radius-circle: 50%;

  --radius-xl: 12px;
  --radius-l: 8px;
  --radius-s: 6px;
  --radius-xs: 4px;
  --radius-xxs: 3px;

  /* 变量圆角: base + space */
  --radius-variable-8-4: 12px;
  --radius-variable-6-2: 8px;

  /* EX: 半直半圆（示例） */
  --radius-ex-panel: 12px 12px 0 0;
}
```

## L. 页面适配（Adaptive Layout）Token 规范

### L1. 合理适配原则

- 适配方案需结合产品场景与业务团队实际选择，不做“一刀切”适配。
- 页面适配规则属于 token 类目能力，禁止在组件层临时发明断点或布局策略。

### L2. 适配区域

- 先判断是否需要适配，再明确需要动态布局的区块。
- 适配主要应用于动态布局区域；静态区域按需保持稳定布局。

### L3. 适配模式

| 模式 | 说明 |
|---|---|
| 网格系统 | 根据网格系统自适应；相对尺寸与屏幕断点应基于网格体系成立 |
| 相对尺寸 | 根据网格或内容设定相对尺寸，并在相对尺寸区间内自适应 |
| 屏幕断点 | 按统一断点切换布局，避免业务线各自定义断点 |

### L4. 常用断点

- `1280`
- `1366`
- `1440`
- `1680`
- `1920`
