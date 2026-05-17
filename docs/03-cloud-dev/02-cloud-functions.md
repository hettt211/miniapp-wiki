# 云函数

## 什么是云函数

云函数是运行在云端的 **Node.js** 函数，前端通过 SDK 直接调用：

```javascript
// 前端调用
wx.cloud.callFunction({
  name: 'getConfig',
  data: { type: 'giftPackages' }
}).then(res => {
  console.log(res.result);
});
```

```javascript
// 云函数：cloudfunctions/getConfig/index.js
const cloud = require('wx-server-sdk');
cloud.init();

exports.main = async (event, context) => {
  // event 包含前端传来的 data
  const { type } = event;

  const db = cloud.database();
  const result = await db.collection(type).get();

  return {
    success: true,
    data: result.data
  };
};
```

## 云函数结构

```
cloudfunctions/
└── getConfig/
    ├── config.json      # 云函数配置（触发器、权限等）
    ├── index.js         # 入口文件
    └── package.json     # 依赖声明
```

### package.json

```json
{
  "name": "getConfig",
  "version": "1.0.0",
  "main": "index.js",
  "dependencies": {
    "wx-server-sdk": "~3.0.0"
  }
}
```

### index.js 模板

```javascript
const cloud = require('wx-server-sdk');

// 初始化云开发
cloud.init({
  env: cloud.DYNAMIC_CURRENT_ENV // 使用当前环境
});

exports.main = async (event, context) => {
  // event：前端传入的参数
  // context：包含用户信息等

  const wxContext = cloud.getWXContext();

  return {
    openid: wxContext.OPENID,
    appid: wxContext.APPID,
    unionid: wxContext.UNIONID,
    data: event.data
  };
};
```

## 核心 API

### 获取调用者信息

```javascript
const wxContext = cloud.getWXContext();
console.log(wxContext.OPENID);   // 用户唯一标识
console.log(wxContext.APPID);    // 小程序 AppID
```

### 操作数据库

```javascript
const db = cloud.database();

// 查询
const result = await db.collection('users').where({
  age: db.command.gte(18)
}).get();

// 新增
await db.collection('users').add({
  data: { name: '暖暖', age: 16 }
});

// 更新
await db.collection('users').doc('id').update({
  data: { age: 17 }
});

// 删除
await db.collection('users').doc('id').remove();
```

### 聚合查询

```javascript
const result = await db.collection('orders').aggregate()
  .match({ status: 'paid' })
  .group({
    _id: '$userId',
    total: db.command.aggregate.sum('$amount')
  })
  .end();
```

## 实战：getConfig 云函数

这是我们项目中最核心的云函数，负责向前端提供所有配置数据：

```javascript
const cloud = require('wx-server-sdk');
cloud.init();

const db = cloud.database();

exports.main = async (event, context) => {
  const { type = 'all' } = event;

  try {
    switch (type) {
      case 'version': {
        const versionRes = await db.collection('version_config').get();
        return { success: true, data: versionRes.data[0] };
      }
      case 'giftPackages': {
        const giftRes = await db.collection('gift_packages').get();
        // 过滤未启用的礼包
        const enabled = giftRes.data.filter(item => item.enabled);
        return { success: true, data: enabled };
      }
      case 'all': {
        // 并行获取所有配置
        const [version, gifts, codes] = await Promise.all([
          db.collection('version_config').get(),
          db.collection('gift_packages').get(),
          db.collection('exchange_codes').get()
        ]);
        return {
          success: true,
          version: version.data[0],
          giftPackages: gifts.data.filter(i => i.enabled),
          exchangeCodes: codes.data
        };
      }
    }
  } catch (err) {
    return { success: false, error: err.message };
  }
};
```

<div class="tip">
使用 `Promise.all` 并行查询多个集合，比串行查询快 2-3 倍。但要注意：如果某个集合查询失败，整个 `Promise.all` 会失败，需要做好错误隔离。
</div>

## 云函数部署

### 开发环境 vs 生产环境

| 环境 | 用途 | 操作 |
|------|------|------|
| 本地调试 | 开发阶段 | 右键云函数 →「本地调试」 |
| 云端测试 | 部署后验证 | 右键云函数 →「云端测试」 |
| 正式环境 | 线上用户使用 | 开发者工具「上传」 |

### 部署步骤

1. 编写/修改云函数代码
2. 右键云函数目录 →「创建并部署：云端安装依赖」
3. 右键云函数 →「云端测试」验证
4. 前端调用测试

<div class="warning">
云函数部署成功 ≠ 逻辑正确。我们经历过部署后才发现云函数返回空的尴尬情况。养成习惯：**每次部署后先用「云端测试」跑一遍，确认返回数据结构正确，再到前端测试。**
</div>

## 常见问题

### 1. 云函数超时

```javascript
// 如果执行时间超过 20 秒
// 方案 1：优化查询（加索引）
// 方案 2：分页处理
// 方案 3：拆分成多个云函数
```

### 2. 冷启动慢

- 保持云函数活跃（定时触发器定期调用）
- 减少不必要的依赖（依赖越多启动越慢）
- 使用 `cloud.init()` 的 `traceUser: false` 减少初始化时间

### 3. 数据库权限不足

```json
// 数据库权限配置
db.collection('users').where({
  _openid: '{openid}'  // 只能查询自己的数据
})
```

```json
// 云控制台 → 数据库 → 权限设置
{
  "read": true,     // 所有人可读（适合配置类数据）
  "write": false    // 仅管理员可写
}
```
