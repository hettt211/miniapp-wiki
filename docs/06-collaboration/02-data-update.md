# 数据更新机制

## 为什么需要"热更新"

小程序发版需要微信审核，通常耗时 1-24 小时。但运营数据需要随时更新：

| 数据类型 | 更新频率 | 能否等发版？ |
|---------|---------|-------------|
| 版本时间配置 | 每 2-6 周 | ❌ 不能 |
| 礼包信息 | 每周 | ❌ 不能 |
| 兑换码 | 随时 | ❌ 不能 |
| 活动文案 | 随时 | ❌ 不能 |
| UI 样式 | 很少 | ✅ 可以 |

**解决方案**：将可变数据放到云端，实现"不发版更新"。

## 我们的"本地真源 + 云端同步"模式

```
data/                          # 本地真源（Git 管理）
├── release-config.js         # 版本配置
├── gift_packages.json        # 礼包数据
├── exchange_codes.json       # 兑换码数据
└── outfit-sets.json          # 服装展示

     ↓ npm run cloud:sync     # 同步脚本

云数据库                       # 线上数据源
├── version_config
├── gift_packages
├── exchange_codes
└── outfit_sets

     ↓ getConfig 云函数        # 前端获取

小程序页面                     # 展示给用户
```

## 数据更新流程

```bash
# 1. 修改本地数据（用 VS Code 编辑 JSON）
#    data/gift_packages.json

# 2. 运行同步脚本
npm run cloud:sync -- --target giftPackages

# 3. 验证云端数据
#    云开发控制台 → 数据库 → 查看 gift_packages 集合

# 4. 前端测试
#    清除缓存后重新进入小程序，确认数据已更新
```

## 前端缓存策略

### 问题

如果每次打开小程序都请求云端，会：
- 增加云函数调用次数（可能产生费用）
- 增加加载时间
- 增加服务器压力

### 我们的三层缓存策略

```javascript
// 第一层：本地缓存（1小时有效）
const CACHE_VALID_MS = 60 * 60 * 1000;
const cachedConfig = wx.getStorageSync('cloudConfig');
const cacheTime = wx.getStorageSync('cloudConfigTime');

if (cachedConfig && cacheTime && (Date.now() - cacheTime < CACHE_VALID_MS)) {
  return cachedConfig; // 用缓存
}

// 第二层：请求云端
const result = await wx.cloud.callFunction({ name: 'getConfig' });

// 第三层：版本号校验
const isVersionMatch = cachedConfig?.configVersion === result.configVersion;
if (isVersionMatch) {
  // 版本没变，更新缓存时间但不更新数据
  wx.setStorageSync('cloudConfigTime', Date.now());
} else {
  // 版本变了，更新数据和缓存
  wx.setStorageSync('cloudConfig', result.result);
  wx.setStorageSync('cloudConfigTime', Date.now());
  wx.setStorageSync('cloudConfigVersion', result.configVersion);
}
```

<div class="tip">
缓存版本号**不要**用业务字段（如 `currentVersion: "2.5"`），因为业务字段可能在内容没变时也不变（比如只是修正了错别字）。我们用技术字段 `configVersion`（基于各集合 `updateTime` 聚合计算），任何数据变动都会导致版本号变化，从而触发缓存刷新。
</div>

## 数据格式约定

```javascript
// 日期：统一用 YYYY-MM-DD
"versionStart": "2026-03-28"

// 过期时间：YYYY-MM-DD 或 'permanent'
"expiry": "2026-04-01"
"expiry": "permanent"

// 布尔值：显式声明，不用隐式转换
"enabled": true
"mainPageVisible": false

// 数组：即使是空值也保持数组类型
"versionTags": ["2.5版本"]
"versionTags": []  // 空数组，不是 null
```

## 数据更新 checklist

运营/产品同学更新数据后：

- [ ] JSON 格式正确（可以用 VS Code 或在线工具校验）
- [ ] 日期格式统一（YYYY-MM-DD）
- [ ] 必填字段没有遗漏
- [ ] 运行同步脚本成功
- [ ] 云开发控制台确认数据已更新
- [ ] 测试小程序清除缓存后查看最新数据
- [ ] 如果加了新字段，确认前端代码能兼容旧数据

<div class="warning">
云函数部署成功 ≠ 数据已更新。我们曾遇到「部署了云函数但忘了同步数据」的情况，排查了半小时才发现。养成习惯：**改数据后必须走一遍"修改 → 同步 → 验证"的完整流程。**
</div>

## 新增数据类型的流程

如果需要新增一种运营数据（比如"活动任务"）：

```
1. 前端：新增页面/组件展示数据
2. 后端：新增云数据库集合
3. 数据：新增本地 JSON 文件
4. 脚本：更新同步脚本支持新集合
5. 云函数：更新 getConfig 支持新 type
6. 测试：端到端验证
```

<div class="tip">
新增集合时，必须先创建集合、同步数据，再部署更新后的云函数。顺序不能反，否则云函数查询会报"集合不存在"。
</div>
