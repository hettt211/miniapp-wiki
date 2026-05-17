# 常见踩坑

## 1. switch case 块级作用域

### 问题

Node.js 云函数中，多个 `case` 共用同一个作用域：

```javascript
// ❌ 错误：会报错 "Identifier 'configVersion' has already been declared"
exports.main = async (event) => {
  switch (event.type) {
    case 'version':
      const configVersion = 'v1';  // 这里声明了 configVersion
      return { configVersion };
    case 'gift':
      const configVersion = 'v2';  // 报错！configVersion 已声明
      return { configVersion };
  }
};
```

### 解决

```javascript
// ✅ 给每个 case 加大括号，创建独立块级作用域
exports.main = async (event) => {
  switch (event.type) {
    case 'version': {
      const configVersion = 'v1';
      return { configVersion };
    }
    case 'gift': {
      const configVersion = 'v2';
      return { configVersion };
    }
  }
};
```

## 2. 云数据库单次查询 100 条限制

### 问题

```javascript
// ❌ 错误：如果集合有 500 条，只能拿到前 100 条
const result = await db.collection('users').get();
console.log(result.data.length); // 最多 100
```

### 解决

```javascript
// ✅ 分页查询
async function getAll(collection) {
  const batchSize = 100;
  let skip = 0;
  let allData = [];

  while (true) {
    const res = await collection.skip(skip).limit(batchSize).get();
    allData = allData.concat(res.data);
    if (res.data.length < batchSize) break;
    skip += batchSize;
  }

  return allData;
}
```

## 3. setData 是异步的

### 问题

```javascript
// ❌ 错误：setData 后立即读取，可能还是旧值
this.setData({ count: 10 });
console.log(this.data.count); // 可能还是旧值！
```

### 解决

```javascript
// ✅ 使用回调
this.setData({ count: 10 }, () => {
  console.log(this.data.count); // 保证是新值
});

// 或者使用 Promise 封装
await new Promise(resolve => this.setData({ count: 10 }, resolve));
```

## 4. this 指向丢失

### 问题

```javascript
// ❌ 错误：回调中 this 指向变了
Page({
  data: { name: '暖暖' },
  loadData() {
    wx.request({
      url: '...',
      success: function(res) {
        this.setData({ list: res.data }); // 报错！this 不是 Page
      }
    });
  }
});
```

### 解决

```javascript
// ✅ 方案 1：用箭头函数
wx.request({
  url: '...',
  success: (res) => {
    this.setData({ list: res.data }); // 箭头函数保留外层 this
  }
});

// ✅ 方案 2：提前保存 this
const that = this;
wx.request({
  url: '...',
  success: function(res) {
    that.setData({ list: res.data });
  }
});
```

## 5. TabBar 页面不能带参数跳转

### 问题

```javascript
// ❌ 错误：switchTab 不能带参数
wx.switchTab({
  url: '/pages/home/home?id=123'  // 参数会被忽略
});
```

### 解决

```javascript
// ✅ 通过全局状态或 Storage 传参
// 页面 A
getApp().globalData.homeParams = { id: 123 };
wx.switchTab({ url: '/pages/home/home' });

// 页面 B（home）
onShow() {
  const params = getApp().globalData.homeParams;
  if (params) {
    this.setData({ id: params.id });
    getApp().globalData.homeParams = null; // 用完清理
  }
}
```

## 6. 图片资源大小限制

### 问题

小程序包总大小 20MB，单包 2MB。图片如果放在本地很容易超限。

### 解决

```javascript
// ✅ 方案 1：使用网络图片（CDN）
<image src="https://cdn.example.com/image.jpg" />

// ✅ 方案 2：使用 base64（小图标适用，< 2KB）
<image src="data:image/png;base64,iVBORw0KGgo..." />

// ✅ 方案 3：使用 SVG（矢量图标）
<image src="/assets/icons/star.svg" />
```

## 7. 云函数依赖未安装

### 问题

部署云函数后报错 `Cannot find module 'wx-server-sdk'`。

### 原因

右键「创建并部署：不上传 node_modules」时，云端不会自动安装依赖。

### 解决

```bash
# ✅ 方案 1：右键「创建并部署：云端安装依赖」

# ✅ 方案 2：本地安装后上传整个目录
cd cloudfunctions/getConfig
npm install
# 然后右键「创建并部署：不上传 node_modules」（此时本地上传会包含 node_modules）
```

## 8. 日期计算跨月错误

### 问题

```javascript
// ❌ 错误：直接 setDate 可能导致跨月问题
const date = new Date('2026-01-31');
date.setDate(date.getDate() + 1);  // 变成 2026-03-02 或 2026-03-03！
```

### 解决

```javascript
// ✅ 使用 Date 构造函数重新计算
function addDays(dateStr, days) {
  const date = new Date(dateStr);
  const newDate = new Date(date.getTime() + days * 24 * 60 * 60 * 1000);
  return `${newDate.getFullYear()}-${newDate.getMonth() + 1}-${newDate.getDate()}`;
}

// 或者用成熟的日期库（如 dayjs，注意小程序包大小）
```

## 9. Storage 容量超限

### 问题

`wx.setStorageSync` 报错 `fail exceed max storage size`。

### 解决

```javascript
// ✅ 检查已用容量
try {
  wx.setStorageSync('key', largeData);
} catch (e) {
  if (e.message.includes('exceed')) {
    // 清理旧数据
    wx.removeStorageSync('oldKey');
    // 重试
    wx.setStorageSync('key', largeData);
  }
}

// ✅ 大数据量考虑分片存储或使用云数据库
```

## 10. 页面返回时数据不同步

### 问题

页面 A 跳转到页面 B 修改数据，返回页面 A 时数据没更新。

### 解决

```javascript
// ✅ 在 onShow 中同步数据
Page({
  onShow() {
    // 每次显示都从全局状态同步
    const app = getApp();
    this.setData({
      userInfo: app.globalData.userInfo
    });
  }
});

// 或者在返回时触发事件
wx.navigateBack({
  success: () => {
    // 获取上一页实例并调用其方法
    const pages = getCurrentPages();
    const prevPage = pages[pages.length - 2];
    prevPage.refreshData();
  }
});
```

## 排查问题口诀

| 现象 | 可能原因 | 排查方法 |
|------|---------|---------|
| 页面白屏 | `app.json` 未注册 / 数据为 null / 条件渲染隐藏 | Console 看报错 |
| 数据不更新 | 直接改 `this.data` / setData 异步 / 路径错误 | 断点调试 setData |
| 云函数报错 | 未部署 / 依赖缺失 / 权限不足 | 云端测试单独验证 |
| 样式不生效 | 选择器不支持 / 样式覆盖 / rpx 计算错误 | 审查元素看 computed |
| 真机正常，模拟器异常 | 微信版本差异 / API 兼容 | 对照官方文档 |
| 模拟器正常，真机异常 | 网络 / 权限 / 性能 / 微信版本 | 真机调试看日志 |
