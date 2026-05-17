# 前后端分工

## 云开发模式下的角色定义

在传统开发中，前后端分工很明确：

```
前端：页面 UI + 调用 API
后端：设计数据库 + 写接口 + 部署运维
```

在云开发模式下，**后端工作被大幅简化**，分工变得模糊：

```
前端/全栈：页面 UI + 云函数 + 数据库设计
```

### 我们的团队分工

| 职责 | 前端同学 | 产品/运营同学 |
|------|---------|-------------|
| **页面开发** | ✅ WXML/WXSS/JS | ❌ |
| **交互逻辑** | ✅ 事件处理、数据流 | ❌ |
| **云函数开发** | ✅ Node.js | ❌ |
| **数据库设计** | ✅ 集合结构、索引 | ❌ |
| **数据内容维护** | ⚠️ 技术支持 | ✅ JSON 编辑、同步 |
| **测试验证** | ✅ 功能测试 | ✅ 业务逻辑验证 |

## 协作流程

### 需求评审阶段

```
产品提出需求 → 技术可行性评估 → 工作量评估 → 排期
```

**需要沟通清楚的关键问题**：

| 问题 | 为什么重要 |
|------|-----------|
| 这个数据会变吗？频率多高？ | 决定放本地还是云端 |
| 需要实时更新吗？ | 决定用轮询还是云函数推送 |
| 涉及用户隐私吗？ | 决定数据库权限策略 |
| 需要发版还是可热更新？ | 决定技术方案 |

### 接口约定

前后端（或前端与云函数）之间通过数据结构约定协作：

```javascript
// 请求参数
{
  "type": "giftPackages",  // 配置类型
  "version": "2.5.0"      // 可选，版本过滤
}

// 响应结构
{
  "success": true,
  "data": [...],           // 实际数据
  "configVersion": 123456, // 配置版本号（用于缓存）
  "message": ""            // 错误时填写
}
```

<div class="tip">
我们在项目早期没有统一响应格式，有的云函数返回 `{ code: 0, data: ... }`，有的返回 `{ success: true, result: ... }`。后来统一改为 `{ success, data, message }` 格式，前端处理逻辑简化了很多。**建议项目一开始就约定好接口规范。**
</div>

### 并行开发策略

```
阶段 1：产品确认需求 + 输出原型
         ↓
阶段 2：前后端约定接口（Mock 数据）
         ↓
阶段 3：并行开发
         - 前端：用 Mock 数据开发页面
         - 后端：开发云函数 + 数据库
         ↓
阶段 4：联调（替换 Mock 为真实接口）
         ↓
阶段 5：测试 + 修复
         ↓
阶段 6：上线
```

## Mock 数据

前端开发时，后端接口可能还没准备好。用 Mock 数据解耦：

```javascript
// config.js
const USE_MOCK = true;

// api.js
async function getGiftPackages() {
  if (USE_MOCK) {
    return {
      success: true,
      data: [
        { id: 1, name: '测试礼包', price: 648, diamonds: 6480 }
      ]
    };
  }

  return wx.cloud.callFunction({
    name: 'getConfig',
    data: { type: 'giftPackages' }
  }).then(res => res.result);
}
```

<div class="tip">
建议把 `USE_MOCK` 做成可配置项，而不是写死在代码里。比如在 `app.js` 中根据环境变量或全局开关控制，方便快速切换。
</div>

## 文档沉淀

每次接口变更都要同步更新文档：

```markdown
## getConfig 云函数

### 功能
获取小程序配置数据

### 请求参数
| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| type | string | 是 | 配置类型：version/giftPackages/exchangeCodes/all |

### 响应结构
| 字段 | 类型 | 说明 |
|------|------|------|
| success | boolean | 是否成功 |
| data | object/array | 返回数据 |
| configVersion | number | 配置版本号 |

### 示例
```javascript
wx.cloud.callFunction({
  name: 'getConfig',
  data: { type: 'all' }
}).then(res => {
  console.log(res.result.data);
});
```

### 变更记录
| 日期 | 变更内容 | 负责人 |
|------|---------|--------|
| 2026-03-20 | 新增 configVersion 字段 | xxx |
```
