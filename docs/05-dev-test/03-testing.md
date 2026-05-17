# 测试策略

## 小程序测试层次

```
┌─────────────────────────────────────────┐
│           端对端测试（E2E）               │  ← 模拟用户操作
│     （微信开发者工具自动化测试）            │
├─────────────────────────────────────────┤
│           集成测试                        │  ← 页面 + 云函数
│     （真机测试 + 云函数云端测试）           │
├─────────────────────────────────────────┤
│           单元测试                        │  ← 纯 JS 逻辑
│     （Node.js 运行，脱离小程序环境）         │
└─────────────────────────────────────────┘
```

## 单元测试

### 为什么重要

小程序的单元测试可以在 **Node.js 环境**中运行，不需要开发者工具，适合测试：

- 计算逻辑（如计算器核心算法）
- 数据转换/格式化函数
- 工具函数

### 使用 Node.js 原生测试

Node.js 18+ 内置了 `node:test` 和 `node:assert`：

```javascript
// tests/calculator-core.test.js
const { describe, it } = require('node:test');
const assert = require('node:assert');
const { calculateTotal } = require('../utils/calculator-core');

describe('计算器核心逻辑', () => {
  it('基础计算：1000钻石 = 10抽', () => {
    const result = calculateTotal({ diamonds: 1000 });
    assert.strictEqual(result.draws, 10);
  });

  it('礼包计算：648元礼包性价比', () => {
    const result = calculateTotal({
      diamonds: 0,
      giftPackages: [{ price: 648, diamonds: 6480 }]
    });
    assert.strictEqual(result.draws, 64.8);
    assert.strictEqual(result.pricePerDraw, 10);
  });

  it('边界条件：空数据不报错', () => {
    const result = calculateTotal({});
    assert.strictEqual(result.draws, 0);
  });
});
```

```bash
# package.json
{
  "scripts": {
    "test": "node --test tests/**/*.test.js"
  }
}
```

```bash
# 运行测试
npm test
```

### 测试原则

| 原则 | 说明 |
|------|------|
| **独立性** | 每个测试用例不依赖其他用例的执行顺序 |
| **确定性** | 同样的输入永远得到同样的输出 |
| **快速** | 单元测试应该在几秒内跑完 |
| **聚焦** | 一个测试只验证一个概念 |

<div class="tip">
在攒钻计算器项目中，我们把核心计算逻辑抽到了 `utils/calculator-core.js`，编写了 20+ 个单元测试用例覆盖：日期计算、奇迹之冠期数、礼包组合、星石转换等场景。每次修改计算逻辑前跑一遍测试，确保没有回归问题。
</div>

## 集成测试

### 云函数测试

```javascript
// 使用云端测试功能
// 1. 右键云函数 →「云端测试」
// 2. 填写测试参数
{
  "type": "giftPackages"
}
// 3. 查看返回结果
```

### 页面功能测试 checklist

| 模块 | 测试项 |
|------|--------|
| **首页** | 正常加载、Tab 切换、数据展示 |
| **计算器** | 输入响应、计算正确、方案切换、保存恢复 |
| **兑换码** | 列表加载、复制功能、过期过滤 |
| **网络异常** | 弱网、断网、超时时的降级表现 |
| **边界条件** | 空数据、超大数值、特殊字符 |

## 真机测试

### 必测场景

- [ ] iPhone 主流机型（14/15/16 系列）
- [ ] Android 主流机型（华为、小米、OPPO、vivo）
- [ ] 不同微信版本
- [ ] 不同屏幕尺寸（全面屏、刘海屏、iPad）
- [ ] 弱网环境（3G/4G 信号差的地方）

### 小程序体验评分

微信开发者工具提供「Audits」面板，可以跑小程序体验评分：

- 性能评分（启动速度、渲染性能）
- 体验评分（交互反馈、使用习惯）
- 最佳实践（代码规范、安全）

<div class="warning">
体验评分低于 60 分的项建议优化，但不必追求满分。有些优化项（如图片懒加载）需要根据实际场景判断是否有必要。
</div>

## 发版前检查清单

```bash
npm run release:check
```

手动检查项：

- [ ] 所有单元测试通过
- [ ] 真机测试无异常
- [ ] console.log 已清理或改为条件输出
- [ ] 云函数已部署最新版本
- [ ] 数据库数据已同步
- [ ] 体验评分无明显问题
- [ ] `app.json` 中的 `pages` 完整
- [ ] 敏感信息未泄漏
- [ ] 版本号已更新
