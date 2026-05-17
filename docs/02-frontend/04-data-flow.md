# 数据流与状态管理

## 小程序的数据流模型

小程序采用 **MVVM** 模式：

```
View（WXML） ←── 数据绑定 ──→ ViewModel（Page.js） ←── 逻辑处理 ──→ Model（数据层）
     ↑                                                                  │
     └────────────────── 用户交互（点击、输入等） ────────────────────────┘
```

用户操作 → JS 处理 → 修改数据 → 自动更新视图

## 页面内数据流

### 基础数据绑定

```javascript
// index.js
Page({
  data: {
    count: 0,
    user: { name: '暖暖', level: 1 }
  },

  increase() {
    this.setData({
      count: this.data.count + 1
    });
  }
});
```

```xml
<!-- index.wxml -->
<view>当前计数：{{count}}</view>
<button bindtap="increase">+1</button>
```

### 表单双向绑定

小程序没有 `v-model`，需要手动处理输入事件：

```xml
<input value="{{inputValue}}" bindinput="onInput" placeholder="请输入" />
<text>你输入了：{{inputValue}}</text>
```

```javascript
Page({
  data: { inputValue: '' },

  onInput(e) {
    this.setData({
      inputValue: e.detail.value
    });
  }
});
```

<div class="tip">
在我们的项目中，计算器有大量输入框。为了避免每个输入都写一遍处理函数，我们提取了通用输入处理器 `handleInputChange`，减少约 200 行重复代码：

```javascript
handleInputChange(field, value, options = {}) {
  const { isNumber = true, skipSave = false } = options;
  const processedValue = isNumber ? (parseInt(value) || 0) : value;

  this.setData({ [field]: processedValue });

  if (!skipSave) {
    const app = getApp();
    app.globalData[field] = processedValue;
    this.debouncedSave();
  }
  this.calculateTotal();
}
```
</div>

## 跨页面数据共享

### 方案 1：App.globalData（最常用）

```javascript
// app.js
App({
  globalData: {
    userInfo: null,
    currentSolution: null
  }
});
```

```javascript
// 页面 A：写入
const app = getApp();
app.globalData.userInfo = { name: '暖暖' };

// 页面 B：读取
const app = getApp();
const userInfo = app.globalData.userInfo;
```

<div class="warning">
`globalData` 修改后**不会自动更新页面视图**，需要页面自己在 `onShow` 中同步。
</div>

### 方案 2：本地存储（持久化）

```javascript
// 保存
wx.setStorageSync('userInfo', { name: '暖暖' });

// 读取
const userInfo = wx.getStorageSync('userInfo');
```

### 方案 3：事件总线（组件间通信）

```javascript
// utils/event.js
let events = {};

module.exports = {
  on(name, callback) {
    if (!events[name]) events[name] = [];
    events[name].push(callback);
  },
  emit(name, data) {
    if (events[name]) {
      events[name].forEach(cb => cb(data));
    }
  }
};
```

## 我们的项目实践：三层数据架构

在攒钻计算器中，我们设计了三层数据流动：

```
用户输入
   ↓
Page.data（页面视图状态）
   ↓ syncData()
App.globalData（全局状态）
   ↓ debouncedSave()
wx.setStorage（本地持久化）
   ↑
云端配置（云数据库）
```

### 为什么这样设计？

| 层级 | 作用 | 生命周期 |
|------|------|---------|
| `Page.data` | 驱动视图渲染 | 页面存活期间 |
| `App.globalData` | 跨页面共享 | App 存活期间 |
| `wx.setStorage` | 用户数据持久化 | 永久（除非用户清除） |
| 云端配置 | 运营数据动态更新 | 服务端控制 |

```javascript
// app.js：从 Storage 恢复数据
loadData() {
  const stored = wx.getStorageSync('calculatorData');
  if (stored) {
    this.globalData = { ...this.globalData, ...stored };
  }
},

// 保存数据到 Storage
saveData() {
  const dataToSave = {
    solutions: this.globalData.solutions,
    currentSolutionIndex: this.globalData.currentSolutionIndex
  };
  wx.setStorageSync('calculatorData', dataToSave);
}
```

### 跨页面数据同步模式

```javascript
// index.js（计算器页）
onShow() {
  this.syncData();
},

syncData() {
  const app = getApp();
  const { currentDiamonds, targetDraws, ... } = app.globalData;
  this.setData({ currentDiamonds, targetDraws, ... });
}
```

```javascript
// settings.js（设置页）
handleSave() {
  const app = getApp();
  app.globalData.currentDiamonds = this.data.currentDiamonds;
  app.saveData();
  wx.navigateBack();
}
```

用户修改设置 → 保存到 globalData → 返回计算器 → `onShow` 中 `syncData` → 视图更新

## 组件通信

### 父组件 → 子组件

```javascript
// 父页面
this.selectComponent('#myChild').setData({
  visible: true
});
```

### 子组件 → 父组件

```xml
<!-- 子组件 wxml -->
<button bindtap="confirm">确定</button>
```

```javascript
// 子组件 js
Component({
  methods: {
    confirm() {
      this.triggerEvent('confirm', { value: 'someData' });
    }
  }
});
```

```xml
<!-- 父页面 wxml -->
<my-child id="myChild" bindconfirm="onChildConfirm" />
```

```javascript
// 父页面 js
Page({
  onChildConfirm(e) {
    console.log('子组件传来的数据：', e.detail.value);
  }
});
```

<div class="tip">
我们的项目中大量使用自定义组件（如弹窗、卡片），通过 `selectComponent` 直接操作组件数据和 `triggerEvent` 向上通信，这种模式在小程序中非常高效。</div>
