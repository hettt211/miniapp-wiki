# 数据库与存储

## 云数据库特点

云数据库是一个 **JSON 文档型数据库**（类似 MongoDB），每条记录都是一个 JSON 对象：

```json
{
  "_id": "abc123",           // 系统自动生成的唯一 ID
  "_openid": "xxx",          // 创建者的 openid
  "name": "暖暖",
  "age": 16,
  "tags": ["甜美", "优雅"],
  "address": {
    "city": "心愿原野",
    "street": "花愿镇"
  }
}
```

## 基础操作

### 查询

```javascript
const db = wx.cloud.database();

// 查询所有
const all = await db.collection('users').get();

// 条件查询
const filtered = await db.collection('users').where({
  age: db.command.gte(18)
}).get();

// 查询单条
const doc = await db.collection('users').doc('abc123').get();

// 排序 + 分页
const paged = await db.collection('users')
  .orderBy('age', 'desc')
  .skip(20)    // 跳过前 20 条
  .limit(10)   // 取 10 条
  .get();
```

### 新增

```javascript
await db.collection('users').add({
  data: {
    name: '暖暖',
    age: 16,
    createTime: db.serverDate() // 服务端时间
  }
});
```

### 更新

```javascript
// 局部更新（只改指定字段）
await db.collection('users').doc('abc123').update({
  data: {
    age: 17
  }
});

// 替换整条记录（谨慎使用）
await db.collection('users').doc('abc123').set({
  data: {
    name: '暖暖',
    age: 17
  }
});
```

### 删除

```javascript
await db.collection('users').doc('abc123').remove();
```

## 高级查询

### 命令操作符

```javascript
const _ = db.command;

// 比较
_.gt(10)      // 大于
_.gte(10)     // 大于等于
_.lt(10)      // 小于
_.lte(10)     // 小于等于
_.eq(10)      // 等于
_.neq(10)     // 不等于

// 逻辑
_.and([_.gt(10), _.lt(20)])  // 10 < age < 20
_.or([{age: 16}, {age: 18}]) // age = 16 或 18

// 数组
_.in(['a', 'b'])             // 在数组中
_.all(['a', 'b'])            // 包含所有
```

### 正则查询

```javascript
db.collection('users').where({
  name: db.RegExp({
    regexp: '暖',
    options: 'i' // 忽略大小写
  })
}).get();
```

## 数据库权限

权限配置决定了谁可以读写数据，在「云开发控制台 → 数据库 → 权限设置」中配置：

| 权限规则 | 含义 | 适用场景 |
|---------|------|---------|
| `true` | 所有人 | 公开配置数据 |
| `false` | 无人 | 禁止访问 |
| `{openid}` | 仅限创建者 | 用户私有数据 |

### 我们的权限策略

```json
// 配置类集合（版本、礼包、兑换码）
{
  "read": true,    // 所有用户可读
  "write": false   // 仅管理员通过云函数写入
}

// 用户数据集合
{
  "read": "doc._openid == auth.openid",
  "write": "doc._openid == auth.openid"
}
```

<div class="tip">
我们把运营数据（礼包、兑换码）设为全员可读，但只允许通过云函数写入（云函数有管理员权限）。这样既保证了前端能直接读取，又防止了恶意用户篡改数据。
</div>

## 分页查询

云数据库单次 `get()` 最多返回 **100 条**，大量数据必须分页：

```javascript
async function getAllDocuments(collectionName) {
  const db = wx.cloud.database();
  const pageSize = 100;
  const records = [];
  let skip = 0;

  while (true) {
    const result = await db.collection(collectionName)
      .skip(skip)
      .limit(pageSize)
      .get();

    records.push(...result.data);

    if (result.data.length < pageSize) break;
    skip += result.data.length;
  }

  return records;
}
```

<div class="warning">
我们曾经因为忘了分页，导致清空集合时只清除了前 100 条，后面的数据成了"孤儿数据"。**只要涉及批量操作，先检查是否需要分页。**
</div>

## 云存储（文件上传）

```javascript
// 选择图片
wx.chooseImage({
  success: (res) => {
    const filePath = res.tempFilePaths[0];

    // 上传到云存储
    wx.cloud.uploadFile({
      cloudPath: `images/${Date.now()}.png`, // 云端路径
      filePath: filePath,                     // 本地临时路径
      success: (res) => {
        console.log('文件 ID：', res.fileID);
      }
    });
  }
});
```

### 获取临时访问链接

```javascript
wx.cloud.getTempFileURL({
  fileList: ['cloud://xxx.png'],
  success: (res) => {
    console.log(res.fileList[0].tempFileURL);
  }
});
```

## 数据迁移

### 从本地 JSON 导入数据库

```bash
# 使用微信开发者工具的数据库导入功能
# 或编写脚本通过云函数批量插入
```

```javascript
// initDatabase 云函数
const data = require('./data.json');

exports.main = async () => {
  const db = cloud.database();

  for (const item of data) {
    await db.collection('gift_packages').add({ data: item });
  }

  return { success: true, count: data.length };
};
```

<div class="tip">
在我们的项目中，`data/` 目录保存了所有配置的"本地真源"。修改 JSON 后运行 `npm run cloud:sync` 即可同步到云端。这种"Git 管理数据 + 脚本同步"的模式让产品/运营同学也能参与数据更新，无需懂代码。</div>
