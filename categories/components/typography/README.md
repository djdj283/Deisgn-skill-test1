# Typography 文本排版组件规范

## 1. 使用场景

- 当需要展示标题、段落、列表内容时使用，例如文章、博客、日志等文本样式场景。
- 当需要一列基于文本的基础操作时使用，例如拷贝、省略、可编辑等能力。

## 2. 组件构成

Typography 共含以下三种组件：

- `Typography.Title`：标题。
- `Typography.Paragraph`：段落。
- `Typography.Text`：文本。

## 3. Token 强约束

- Typography 的字号、字重、行高、字间距、段落间距、颜色层级等必须来自项目 token。
- 禁止硬编码与 token 冲突的视觉值。
- 若 token 不满足排版需求，先补 token，再实现组件样式。
