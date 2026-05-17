# 降级与容灾

## 为什么需要降级

小程序运行环境不可控：
- 网络不稳定或断开
- 微信版本太旧，不支持某些 API
- 云函数超时或报错
- 用户存储空间已满

**降级策略**确保在异常情况下，用户仍能获得可用体验。

## 降级层次

```
理想状态：云端数据 + 完整功能
    ↓ 云函数失败
降级 1：本地默认数据 + 完整功能
    ↓ 本地存储失败
降级 2：页面硬编码数据 + 基础功能
    ↓ 页面渲染失败
降级 3：错误提示页 + 重试入口
```

## 网络请求降级

```javascript
async function loadConfig() {
  try {
    // 尝试云端
    const result = await wx.cloud.callFunction({ name: 'getConfig' });
    if (result.result.success) {
      return result.result.data;
    }
    throw new Error(result.result.message);
  } catch (err) {
    console.error('[Config] 云端加载失败：', err);

    // 降级 1：本地缓存
    const cached = wx.getStorageSync('cloudConfig');
    if (cached) {
      wx.showToast({ title: '使用离线数据', icon: 'none' });
      return cached;
    }

    // 降级 2：硬编码默认数据
    wx.showToast({ title: '使用默认配置', icon: 'none' });
    return require('../../data/default-config.js');
  }
}
```

<div class="tip">
在我们的项目中，每个页面都有一份 `defaultXxx` 数据。当云端和缓存都不可用时，至少页面能正常展示基础内容，而不是白屏。产品同学验收时，可以开启「飞行模式」测试降级效果。
</div>

## 云函数容错

### 超时处理

```javascript
function callFunctionWithTimeout(name, data, timeout = 5000) {
  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => {
      reject(new Error('请求超时'));
    }, timeout);

    wx.cloud.callFunction({ name, data })
      .then(resolve)
      .catch(reject)
      .finally(() => clearTimeout(timer));
  });
}
```

### 重试机制

```javascript
async function callWithRetry(name, data, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await wx.cloud.callFunction({ name, data });
    } catch (err) {
      if (i === maxRetries - 1) throw err;
      await new Promise(r => setTimeout(r, 1000 * (i + 1))); // 指数退避
    }
  }
}
```

## 数据兼容性

### 版本迁移

```javascript
// app.js onLaunch
migrateData() {
  const dataVersion = wx.getStorageSync('dataVersion') || 0;

  if (dataVersion < 2) {
    // v1 -> v2：新增字段默认值
    const data = wx.getStorageSync('calculatorData');
    if (data) {
      data.solutions.forEach(s => {
        s.newField = s.newField ?? 'default';
      });
      wx.setStorageSync('calculatorData', data);
    }
  }

  if (dataVersion < 3) {
    // v2 -> v3：字段重命名
    // ...
  }

  wx.setStorageSync('dataVersion', 3);
}
```

### 数据校验

```javascript
function validateSolution(data) {
  if (!data || typeof data !== 'object') {
    return { valid: false, error: '数据格式错误' };
  }

  if (!Array.isArray(data.solutions)) {
    return { valid: false, error: 'solutions 必须是数组' };
  }

  // 字段类型检查
  if (typeof data.currentDiamonds !== 'number') {
    data.currentDiamonds = 0; // 修正为默认值
  }

  return { valid: true, data };
}
```

<div class="warning">
我们曾经因为旧版本数据缺少新字段导致页面白屏。现在每次读取 Storage 后都会做数据校验和迁移，确保旧数据能平滑兼容新版本。建议：任何涉及 Storage 的读取操作，都要假设数据可能是坏的。
</div>

## 全局错误处理

```javascript
App({
  onLaunch() {
    // 全局未捕获异常
    wx.onError((err) => {
      console.error('全局错误：', err);
      // 可以上报到日志服务
    });

    // Promise 未捕获异常
    wx.onUnhandledRejection((res) => {
      console.error('未处理的 Promise 异常：', res.reason);
    });
  },

  // 页面不存在
  onPageNotFound(res) {
    wx.redirectTo({ url: '/pages/index/index' });
  }
});
```

## 用户友好的错误提示

```javascript
// ❌ 不好
wx.showToast({ title: '请求失败' });

// ✅ 好
wx.showModal({
  title: '网络开小差了',
  content: '请检查网络连接后重试，或使用离线数据',
  confirmText: '重试',
  cancelText: '使用离线',
  success: (res) => {
    if (res.confirm) {
      this.loadData();
    } else {
      this.useOfflineData();
    }
  }
});
```

## 容灾 checklist

- [ ] 所有网络请求都有错误处理
- [ ] 云端失败时有本地降级数据
- [ ] 本地存储失败时有硬编码兜底
- [ ] 旧版本数据能兼容新版本
- [ ] 有全局错误捕获和上报
- [ ] 关键操作有重试机制
- [ ] 用户收到友好的错误提示（而不是技术错误码）
