# Grid 栅格组件规范

## 1. 使用场景

- 通过 24 栅格对页面进行划分，保证页面各区域能够稳健排布。

## 2. 结构约束

- 内容必须放置在 `Col` 内，且只有 `Col` 可以作为 `Row` 的直接子元素。
- 栅格按 `1 ~ 24` 列计算，单个 `Row` 内 `Col` 总和超过 24 时自动换行。

## 3. 间距规则（gutter）

- 推荐间距规则为 `(16 + 8n)px`（`n` 为自然数）。
- 响应式写法示例：`{ xs: 8, sm: 16, md: 24, lg: 32 }`。

## 4. 排布与顺序

- `offset` 用于列右偏移（例如 `offset={4}`）。
- 可通过 `push`、`pull` 或 `order` 调整顺序。
- 子元素可通过 `start`、`center`、`end`、`space-between`、`space-around` 控制水平排布方式。
- 子元素可通过 `top`、`middle`、`bottom` 控制垂直排布方式。

## 5. 响应式规则

- 预设五个响应尺寸：`xs`、`sm`、`md`、`lg`、`xl`。
- `span`、`pull`、`push`、`offset`、`order` 支持按断点内嵌配置。
- `xs={6}` 等价于 `xs={{ span: 6 }}`。

## 6. 等分规则（equalNum）

- 传入 `equalNum` 可实现任意等分布局。
- 注意：启用 `equalNum` 后，`Row` 下 `Col` 的 `span`、`offset`、`push`、`pull` 参数失效。

## 7. Token 与实现约束

- 栅格间距、断点、容器边距等布局相关值必须优先使用项目 token。
- 禁止硬编码与 token 冲突的布局常量。
- 若现有 token 不满足需求，先补 token，再落地布局实现。
