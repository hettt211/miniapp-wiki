# JavaScript 逻辑层

## Page 构造器

每个页面的 `.js` 文件通过 `Page({})` 定义：

```javascript
Page({
  // === 数据层 ===
  data: {
    userName: '',
    count: 0
  },

  // === 生命周期 ===
  onLoad(options) {
    // 页面加载，接收跳转参数
    console.log('页面参数：', options);
  },

  onShow() {
    // 页面显示（每次打开都会触发）
  },

  onReady() {
    // 页面首次渲染完成
  },

  onHide() {
    // 页面隐藏（跳转到其他页面）
  },

  onUnload() {
    // 页面卸载（返回或关闭）
  },

  // === 事件处理 ===
  handleTap() {
    this.setData({
      count: this.data.count + 1
    });
  },

  // === 自定义方法 ===
  fetchData() {
    // 请求数据...
  }
});
```

## 数据更新：setData

小程序中**不能直接用 `this.data.xxx = yyy` 修改数据**，必须使用 `this.setData()`：

```javascript
// ❌ 错误：这样改不会触发视图更新
this.data.count = 10;

// ✅ 正确：setData 会同时更新数据和视图
this.setData({
  count: 10
});

// 修改对象/数组中的某一项
this.setData({
  'userInfo.name': '暖暖',
  'items[0].checked': true
});
```

### setData 的性能注意

```javascript
// ❌ 不要一次 setData 太多数据
this.setData({
  a: 1, b: 2, c: 3, d: 4, // ... 几十个字段
});

// ✅ 只更新变化的数据
this.setData({
  count: newCount
});
```

- `setData` 是**异步**的，但视图更新是同步的
- 单次 `setData` 数据量不要超过 **1024KB**
- 频繁调用 `setData` 会导致性能问题

<div class="tip">
在我们的计算器项目中，用户频繁输入时会多次触发 `setData`。我们通过 `debouncedSave`（防抖保存）将存储操作延迟 500ms，减少了约 70% 的存储写入次数。
</div>

## 模块化

### 工具函数封装

```javascript
// utils/util.js
function formatDate(date) {
  const year = date.getFullYear();
  const month = date.getMonth() + 1;
  const day = date.getDate();
  return `${year}-${month}-${day}`;
}

module.exports = {
  formatDate
};
```

```javascript
// pages/index/index.js
const util = require('../../utils/util.js');

Page({
  onLoad() {
    const today = util.formatDate(new Date());
    this.setData({ today });
  }
});
```

### ES6 模块化（需要配置）

小程序原生支持 `module.exports` 和 `require`。如果想用 `import/export`，需要在开发者工具中开启 ES6 转 ES5。

## 网络请求

```javascript
wx.request({
  url: 'https://api.example.com/data',
  method: 'GET',
  data: { id: 123 },
  success: (res) => {
    console.log('请求成功：', res.data);
    this.setData({ list: res.data });
  },
  fail: (err) => {
    console.error('请求失败：', err);
  },
  complete: () => {
    // 无论成功失败都会执行
    wx.hideLoading();
  }
});
```

### 请求封装建议

实际项目中建议封装一个请求工具，统一处理 loading、错误提示、token 等：

```javascript
// utils/request.js
function request(options) {
  return new Promise((resolve, reject) => {
    wx.showLoading({ title: '加载中' });

    wx.request({
      ...options,
      success: (res) => {
        if (res.statusCode === 200) {
          resolve(res.data);
        } else {
          wx.showToast({ title: '请求失败', icon: 'none' });
          reject(res);
        }
      },
      fail: reject,
      complete: () => wx.hideLoading()
    });
  });
}

module.exports = { request };
```

<div class="warning">
小程序请求接口必须配置「服务器域名」，在「微信公众平台 → 开发 → 开发管理 → 服务器域名」中添加。开发阶段可以在开发者工具「详情 → 本地设置」中勾选「不校验合法域名」来跳过限制。
</div>

## 本地存储

```javascript
// 同步存储（推荐小程序量数据）
wx.setStorageSync('userInfo', { name: '暖暖', level: 10 });
const userInfo = wx.getStorageSync('userInfo');

// 异步存储（大数据量时使用）
wx.setStorage({
  key: 'cache',
  data: largeData,
  success: () => console.log('保存成功')
});

// 清除
wx.removeStorageSync('userInfo');
wx.clearStorageSync(); // 清空所有
```

| 存储方式 | 容量限制 | 特点 |
|---------|---------|------|
| `wx.setStorage` | 单条 1MB，总共 10MB | 持久化，用户不清除则一直保留 |

<div class="tip">
在攒钻计算器中，我们使用 Storage 保存用户计算方案。为了数据安全，每次保存前会先校验数据结构，避免旧版本数据导致页面崩溃。同时通过版本号机制实现数据迁移。</div>
