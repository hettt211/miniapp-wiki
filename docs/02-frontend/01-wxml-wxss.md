# WXML 与 WXSS

## WXML：小程序的 "HTML"

WXML（WeiXin Markup Language）和 HTML 非常相似，但有以下关键差异：

### 标签差异

| HTML | WXML | 说明 |
|------|------|------|
| `<div>` | `<view>` | 块级容器，最常用 |
| `<span>` | `<text>` | 行内文本 |
| `<img>` | `<image>` | 图片 |
| `<a>` | `<navigator>` | 页面跳转 |
| `<input>` | `<input>` | 输入框（属性有差异） |
| - | `<block>` | 包装元素，不渲染到 DOM |
| - | `<template>` | 定义模板，复用结构 |

### 数据绑定

用双大括号 `{{}}` 绑定 JS 中的数据：

```xml
<!-- index.wxml -->
<view>用户名：{{userName}}</view>
<view>是否会员：{{isVip ? '是' : '否'}}</view>
<view>价格：{{price + '元'}}</view>
```

```javascript
// index.js
Page({
  data: {
    userName: '暖暖',
    isVip: true,
    price: 128
  }
});
```

### 列表渲染

用 `wx:for` 渲染列表：

```xml
<view wx:for="{{giftList}}" wx:key="id" class="gift-item">
  <text>{{item.name}}</text>
  <text>{{item.price}}元</text>
</view>
```

- `wx:for` 遍历数组，当前项默认叫 `item`
- `wx:key` 提高渲染性能，必须指定唯一标识
- 索引用 `index` 访问

### 条件渲染

```xml
<!-- 条件渲染整个块 -->
<view wx:if="{{isLoading}}">加载中...</view>
<view wx:elif="{{hasError}}">出错了</view>
<view wx:else>内容已加载</view>

<!-- 只是隐藏/显示，DOM 还在 -->
<view hidden="{{!isShow}}">这个元素只是被隐藏</view>
```

| 指令 | 适用场景 |
|------|---------|
| `wx:if` | 切换不频繁的场景（会销毁/重建组件） |
| `hidden` | 频繁切换显示/隐藏（只是改变 CSS display） |

### 事件绑定

```xml
<!-- 点击事件 -->
<button bindtap="handleTap">点我</button>

<!-- 阻止冒泡（点击子元素不触发父元素事件）-->
<view catchtap="handleChildTap">
  点击我不会触发父元素的 tap
</view>

<!-- 输入事件 -->
<input bindinput="handleInput" placeholder="请输入" />
```

```javascript
Page({
  handleTap(event) {
    console.log('被点击了', event);
  },

  handleInput(event) {
    const value = event.detail.value; // 获取输入值
    this.setData({ inputValue: value });
  }
});
```

| 绑定方式 | 说明 |
|---------|------|
| `bindtap` | 事件冒泡（子元素事件会传到父元素） |
| `catchtap` | 阻止事件冒泡 |

## WXSS：小程序的 "CSS"

WXSS（WeiXin Style Sheets）和 CSS 几乎一致，增加了几个小程序特有的特性：

### rpx 响应式单位

```css
.container {
  width: 750rpx;   /* 占满整个屏幕宽度 */
  padding: 20rpx;
}

.title {
  font-size: 32rpx;  /* 约等于 16px */
}
```

- **rpx**（responsive pixel）是小程序的响应式单位
- 屏幕宽度固定为 **750rpx**，自动适配不同设备
- 设计稿通常是 750px 宽度，设计稿上 1px = 代码中 1rpx

### 样式导入

```css
/* 在 app.wxss 中导入公共样式 */
@import "styles/common.wxss";
```

### 选择器限制

WXSS 支持大部分 CSS 选择器，但不支持：

- `*` 通配符选择器
- 属性选择器（如 `[data-type]`）
- 部分伪类（支持 `:before`、`:after`）

### 样式作用域

```css
/* app.wxss - 全局样式，所有页面生效 */
page {
  background-color: #f5f5f5;
}

/* pages/index/index.wxss - 仅当前页面生效 */
.title {
  color: #333;
}
```

<div class="tip">
在我们的项目中，文本对齐曾遇到坑：`align-items: baseline` 比 `center` 更适合 `<text>` 和 `<view>` 混排的场景，否则会出现垂直偏移。
</div>

## 常用布局模式

### Flex 布局（最常用）

```xml
<view class="flex-row">
  <view class="item">A</view>
  <view class="item">B</view>
  <view class="item">C</view>
</view>
```

```css
.flex-row {
  display: flex;
  flex-direction: row;      /* 横向排列 */
  justify-content: space-between; /* 两端对齐 */
  align-items: center;      /* 垂直居中 */
}

.item {
  flex: 1;  /* 平均分配剩余空间 */
}
```

### 水平垂直居中

```css
.center-box {
  display: flex;
  justify-content: center;  /* 水平居中 */
  align-items: center;      /* 垂直居中 */
  height: 200rpx;
}
```
