# 缓存策略设计

## 为什么缓存很重要

小程序运行在手机端，网络环境复杂（4G/5G/WiFi/弱网）。合理的缓存策略可以：

- **减少请求**：降低云函数调用次数和费用
- **提升体验**：页面打开更快，减少白屏时间
- **离线可用**：核心功能在无网时也能用

## 缓存类型对比

| 类型 | API | 容量 | 生命周期 | 适用场景 |
|------|-----|------|---------|---------|
| **本地存储** | `wx.setStorage` | 10MB | 永久（用户不清除） | 用户数据、配置缓存 |
| **全局数据** | `App.globalData` | 内存 | App 存活期间 | 跨页面共享 |
| **图片缓存** | 自动 | 系统管理 | 不确定 | 静态图片资源 |

## 我们的三层缓存架构

```
用户打开页面
    ↓
┌─────────────────┐
│ 1. globalData   │ ← 内存级，最快，页面间共享
│    (运行时)      │
└─────────────────┘
    ↓ 无数据？
┌─────────────────┐
│ 2. Storage      │ ← 磁盘级，持久化，跨会话
│    (本地存储)    │
└─────────────────┘
    ↓ 过期/无数据？
┌─────────────────┐
│ 3. 云端         │ ← 网络级，最慢，最新
│    (云数据库)    │
└─────────────────┘
    ↓
更新缓存层级 2 和 1
```

## 缓存更新策略

### 时间过期（Time-based）

```javascript
const CACHE_VALID_MS = 60 * 60 * 1000; // 1 小时

async function getConfigWithCache() {
  const now = Date.now();
  const cached = wx.getStorageSync('cloudConfig');
  const cacheTime = wx.getStorageSync('cloudConfigTime');

  // 缓存有效，直接返回
  if (cached && cacheTime && (now - cacheTime < CACHE_VALID_MS)) {
    return cached;
  }

  // 缓存过期，请求云端
  const result = await wx.cloud.callFunction({ name: 'getConfig' });
  wx.setStorageSync('cloudConfig', result.result);
  wx.setStorageSync('cloudConfigTime', now);

  return result.result;
}
```

**优点**：简单、减少请求
**缺点**：缓存期间数据可能不是最新

### 版本号校验（Version-based）

```javascript
async function getConfigWithVersion() {
  const cached = wx.getStorageSync('cloudConfig');
  const cachedVersion = wx.getStorageSync('cloudConfigVersion');

  // 先请求云端（只拿版本号，不拿全部数据）
  const versionRes = await wx.cloud.callFunction({
    name: 'getConfig',
    data: { type: 'version' }
  });
  const latestVersion = versionRes.result.configVersion;

  // 版本一致，用缓存
  if (cached && cachedVersion === latestVersion) {
    return cached;
  }

  // 版本不一致，拉取最新数据
  const fullRes = await wx.cloud.callFunction({
    name: 'getConfig',
    data: { type: 'all' }
  });

  wx.setStorageSync('cloudConfig', fullRes.result);
  wx.setStorageSync('cloudConfigVersion', latestVersion);

  return fullRes.result;
}
```

**优点**：数据总是最新，同时减少传输量
**缺点**：每次仍需请求版本号

### 混合策略（我们的方案）

```javascript
const CACHE_VALID_MS = 60 * 60 * 1000;

async function getConfig() {
  const now = Date.now();
  const cached = wx.getStorageSync('cloudConfig');
  const cacheTime = wx.getStorageSync('cloudConfigTime');
  const cachedVersion = wx.getStorageSync('cloudConfigVersion');

  // 第一层：检查时间缓存
  if (cached && cacheTime && (now - cacheTime < CACHE_VALID_MS)) {
    // 时间缓存有效，返回缓存
    return cached;
  }

  // 第二层：请求云端，带上缓存版本号
  const result = await wx.cloud.callFunction({
    name: 'getConfig',
    data: { clientVersion: cachedVersion }
  });

  // 服务端判断版本是否一致
  if (result.result.isLatest) {
    // 版本一致，只更新时间戳
    wx.setStorageSync('cloudConfigTime', now);
    return cached;
  } else {
    // 版本不一致，更新全部缓存
    wx.setStorageSync('cloudConfig', result.result.data);
    wx.setStorageSync('cloudConfigTime', now);
    wx.setStorageSync('cloudConfigVersion', result.result.configVersion);
    return result.result.data;
  }
}
```

<div class="tip">
我们的实际方案更简单：前端不缓存版本号，而是让服务端计算 configVersion（基于各集合 updateTime 聚合）。前端只缓存时间和数据，每次打开先检查时间，超时后再请求完整数据并比较版本号。这样实现简单，同时保证了数据新鲜度。
</div>

## 缓存清理策略

```javascript
// 用户退出登录时清理用户数据
clearUserData() {
  wx.removeStorageSync('calculatorData');
  wx.removeStorageSync('userInfo');
}

// 版本升级时清理旧缓存（在 app.js onLaunch 中）
clearOldCache() {
  const currentVersion = '1.2.0';
  const storedVersion = wx.getStorageSync('appVersion');

  if (storedVersion !== currentVersion) {
    wx.clearStorageSync();
    wx.setStorageSync('appVersion', currentVersion);
  }
}
```

<div class="warning">
缓存不是越多越好！我们曾遇到用户 Storage 满了导致保存失败的问题。建议：1）定期清理过期缓存；2）大数据量分片存储；3）给用户「清除缓存」的入口。
</div>
