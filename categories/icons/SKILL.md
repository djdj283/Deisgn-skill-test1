---
name: md-design-spec-icons
description: MD 设计规范中的图标类别规范。统一使用 MD 平台在线 iconfont，按语义选择 `mj-` 类名，保证可访问性与一致性。
---

# 图标类别规范（Icons）

## 分类目标

确保所有 UI 图标统一使用你提供的 iconfont 云端库，不混用第三方图标集；每次都必须根据页面内容做语义匹配后再选用库内图标。

## 事实来源（Source of Truth）

- 主映射（在线 CSS）：`https://at.alicdn.com/t/font_2842691_glic8kb5zoh.css`
- 运行时字体（在线 CDN）：
  - `https://at.alicdn.com/t/font_2842691_glic8kb5zoh.woff2?t=1646294050354`
  - `https://at.alicdn.com/t/font_2842691_glic8kb5zoh.woff?t=1646294050354`
  - `https://at.alicdn.com/t/font_2842691_glic8kb5zoh.ttf?t=1646294050354`
- 元数据策略：从在线 CSS 解析 `mj-` 类名，不依赖本地 `iconfont.json`

## 强制规则

1. 遇到图标需求，必须先解析页面语义（场景、动作、状态），再在该 iconfont 库中匹配最接近的 `mj-*` 类名。
2. 图标元素类名必须使用：
   - 图标类：`mj-{font_class}`
   - 完整类：`mjbase mj-{font_class}`
3. 默认运行时只允许在线 iconfont，不主动引入其他图标库。
4. 语义无完全匹配时，选择最近似图标，并在交付说明中简述映射理由。

## 运行时接入

每次调用都使用以下在线 `@font-face`：

```css
/* 在线链接服务仅供平台体验和调试使用，平台不承诺服务的稳定性，企业客户需下载字体包自行发布使用并做好备份。 */
@font-face {
  font-family: 'mjbase';  /* Project id 2842691 */
  src: url('//at.alicdn.com/t/font_2842691_glic8kb5zoh.woff2?t=1646294050354') format('woff2'),
       url('//at.alicdn.com/t/font_2842691_glic8kb5zoh.woff?t=1646294050354') format('woff'),
       url('//at.alicdn.com/t/font_2842691_glic8kb5zoh.ttf?t=1646294050354') format('truetype');
}
```

并在页面 `head` 注入：

```html
<link rel="stylesheet" href="https://at.alicdn.com/t/font_2842691_glic8kb5zoh.css">
```

## 图标选择流程

1. 从 UI 场景提取语义（搜索、关闭、设置、反馈等）。
2. 在在线 CSS 中匹配 `mj-*` 类名。
3. 输出 `mjbase mj-{font_class}`。
4. 同一页面保持图标风格一致，不随机混用不同风格字形。

## 使用模板

### HTML

```html
<i class="mjbase mj-caozuo-sousuo" aria-hidden="true"></i>
```

### React

```tsx
type MdIconProps = {
  name: string;
  className?: string;
  ariaLabel?: string;
};

export function MdIcon({ name, className = "", ariaLabel }: MdIconProps) {
  const classes = `mjbase mj-${name} ${className}`.trim();
  return ariaLabel ? (
    <i className={classes} role="img" aria-label={ariaLabel} />
  ) : (
    <i className={classes} aria-hidden="true" />
  );
}
```

### Vue

```vue
<template>
  <i :class="['mjbase', `mj-${name}`, extraClass]" :aria-hidden="!ariaLabel" :aria-label="ariaLabel || null" />
</template>

<script setup lang="ts">
defineProps<{
  name: string;
  extraClass?: string;
  ariaLabel?: string;
}>();
</script>
```

## 常用语义映射

- 搜索 -> `mjbase mj-caozuo-sousuo`
- 关闭 -> `mjbase mj-caozuo-guanbi` / `mjbase mj-guanbi-cu`
- 更多 -> `mjbase mj-caozuo-gengduo`
- 菜单 -> `mjbase mj-caozuo-caidan`
- 添加 -> `mjbase mj-caozuo-tianjia`
- 删除 -> `mjbase mj-shanchu` / `mjbase mj-caozuo-shanchu`
- 设置 -> `mjbase mj-caozuo-shezhi`
- 刷新 -> `mjbase mj-caozuo-shuaxin`
- 下载 -> `mjbase mj-caozuo-xiazai`
- 上传 -> `mjbase mj-caozuo-shangchuan`
- 成功反馈 -> `mjbase mj-fankui-chenggong`
- 警告反馈 -> `mjbase mj-fankui-jinggao`
- 错误反馈 -> `mjbase mj-fankui-cuowu`
- 信息反馈 -> `mjbase mj-fankui-xinxi`

## 交付检查

- [ ] 仅使用 MD 图标类
- [ ] 必含 `mjbase` 基础类
- [ ] 处理无障碍（`aria-hidden` 或 `aria-label`）
- [ ] 未新增第三方图标依赖

## 快速自检

- 在线 CSS 可访问：`https://at.alicdn.com/t/font_2842691_glic8kb5zoh.css`
- 目标类名（如 `mj-caozuo-sousuo`）在在线 CSS 中存在
- 产出代码统一为 `mjbase mj-{font_class}`
