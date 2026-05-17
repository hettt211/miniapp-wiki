# 性能优化

## 小程序性能指标

| 指标 | 优秀 | 合格 | 不合格 |
|------|------|------|--------|
| **首次渲染** | < 1s | < 2s | > 2s |
| **脚本执行** | < 500ms | < 1s | > 1s |
| **setData 次数** | < 10 次/页面 | < 20 次/页面 | > 20 次/页面 |
| **setData 数据量** | < 10KB | < 100KB | > 100KB |
| **图片大小** | < 50KB | < 200KB | > 200KB |

## 启动优化

### 1. 控制代码包大小

```json
// app.json
{
  "lazyCodeLoading": "requiredComponents",  // 按需加载组件
  "preloadRule": {
    "pages/index/index": {
      "network": "all",
      "packages": ["subpackage1"]  // 预加载分包
    }
  }
}
```

### 2. 分包加载

```json
// app.json
{
  "pages": ["pages/index/index"],
  "subPackages": [
    {
      "root": "packageA",
      "pages": ["pages/calculator/index"]
    }
  ]
}
```

<div class="tip">
小程序主包大小限制 2MB，总包限制 20MB。如果页面很多，一定要用分包。我们的项目目前没用到分包，因为总代码量还不大。但如果在「服装图鉴」中加入大量高清图片，就需要考虑图片分包或 CDN 了。
</div>

## 渲染优化

### 1. 减少 setData 次数

```javascript
// ❌ 多次 setData
this.setData({ a: 1 });
this.setData({ b: 2 });
this.setData({ c: 3 });

// ✅ 合并为一次
this.setData({ a: 1, b: 2, c: 3 });
```

### 2. 减少 setData 数据量

```javascript
// ❌ 传整个数组
this.setData({
  list: this.data.list  // 1000 条数据
});

// ✅ 只传变化的部分
this.setData({
  'list[0].name': '新名称'
});
```

### 3. 列表渲染优化

```xml
<!-- 使用 virtual-list 处理长列表 -->
<scroll-view type="list" scroll-y>
  <view wx:for="{{visibleList}}" wx:key="id">
    <!-- 只渲染可视区域 -->
  </view>
</scroll-view>
```

## 图片优化

```javascript
// 使用适当的图片格式
<image src="{{item.imageUrl}}" mode="aspectFill" lazy-load="{{true}}" />

// 使用 CDN 压缩
const compressedUrl = imageUrl + '?imageView2/0/w/300/h_300';
```

| 优化手段 | 效果 |
|---------|------|
| `lazy-load` | 图片进入视口才加载 |
| `mode="aspectFill"` | 避免图片变形导致的重排 |
| CDN 压缩 | 减少传输大小 |
| WebP 格式 | 比 JPG/PNG 小 30-50% |

## 云函数性能

### 1. 减少冷启动

```javascript
// 保持云函数活跃（通过定时触发器）
// 云开发控制台 → 云函数 → 触发器
{
  "name": "keepWarm",
  "type": "timer",
  "config": "0 0 * * * *"  // 每小时调用一次
}
```

### 2. 并行查询

```javascript
// ❌ 串行查询（慢）
const a = await db.collection('A').get();
const b = await db.collection('B').get();
const c = await db.collection('C').get();

// ✅ 并行查询（快 2-3 倍）
const [a, b, c] = await Promise.all([
  db.collection('A').get(),
  db.collection('B').get(),
  db.collection('C').get()
]);
```

### 3. 数据库索引

```javascript
// 云开发控制台 → 数据库 → 索引管理
db.collection('orders').where({
  userId: 'xxx',
  status: 'paid'
}).get();

// 为 userId + status 创建复合索引，查询从 O(n) 降到 O(log n)
```

<div class="tip">
云数据库和 MySQL 一样需要索引。我们曾经有个查询要遍历 5000 条记录，创建索引后降到 5ms。建议在常用查询字段上提前创建索引，特别是 `_openid`、时间字段、状态字段。
</div>

## 内存优化

```javascript
// 页面卸载时清理资源
onUnload() {
  // 清除定时器
  clearInterval(this.timer);
  this.timer = null;

  // 取消请求
  if (this.requestTask) {
    this.requestTask.abort();
  }

  // 释放大数据引用
  this.largeDataList = null;
}
```

## 性能测试工具

1. **开发者工具 Audits**：一键跑性能评分
2. **Performance 面板**：记录操作，分析耗时
3. **Memory 面板**：检查内存泄漏
4. **真机测试**：低端机型的真实表现

## 性能优化 checklist

- [ ] 代码包控制在 2MB 以内
- [ ] 图片经过压缩或使用 CDN
- [ ] setData 次数尽量少
- [ ] setData 数据量尽量小
- [ ] 长列表使用 virtual-list 或分页
- [ ] 云函数并行查询
- [ ] 数据库有合适的索引
- [ ] 页面卸载时清理资源
