# 调试技巧

## 开发者工具调试

### Console 面板

```javascript
// 不同级别的日志
console.log('普通日志');
console.warn('警告信息');
console.error('错误信息');
console.info('提示信息');

// 带前缀的日志（便于过滤）
console.log('[Calculator] 开始计算');
console.log('[Sync] 数据同步完成');

// 分组输出
console.group('礼包数据');
console.log(giftPackages);
console.groupEnd();
```

<div class="tip">
在项目中养成加前缀的习惯：`[syncData]`、`[calculateTotal]`、`[cloudConfig]`。这样在 Console 中可以用过滤器（如输入 `[syncData]`）只看某一类日志。排查问题时效率提升 5 倍。
</div>

### Sources 面板（断点调试）

1. 在 `Sources` 面板找到要调试的 `.js` 文件
2. 点击行号设置断点
3. 触发对应代码，程序会暂停在断点处
4. 可以查看变量值、单步执行、查看调用栈

### Network 面板

查看网络请求：
- 请求 URL、状态码、响应时间
- 请求参数、响应数据
- 云函数调用详情

### Storage 面板

查看本地存储的数据：
- `wx.setStorage` 保存的内容
- 可以手动修改、删除、清空

### AppData 面板

实时查看和修改页面的 `data`：
- 树形展示所有页面数据
- 双击可直接修改值，视图会实时更新

## 真机调试

### 生成预览二维码

1. 点击开发者工具「预览」
2. 用微信扫码
3. 在手机上操作，问题会出现在手机上

### 真机调试模式

1. 点击开发者工具「真机调试」→「打开调试」
2. 扫码后在手机上打开小程序
3. 电脑端会弹出 DevTools，可以查看手机的 Console 和网络请求

### vConsole

```javascript
// 在 app.js 的 onLaunch 中开启
if (wx.getSystemInfoSync().platform === 'devtools') {
  // 开发工具中不需要
} else {
  // 真机开启 vConsole（需要安装 wechat-miniprogram/vconsole 组件）
}
```

<div class="warning">
真机调试和实际发布版本行为可能有差异！特别是：
1. 网络速度（真机用 4G/5G/WiFi，模拟器是宽带）
2. 性能表现（低端机型可能明显卡顿）
3. 权限行为（地理位置、相册等需要授权）
4. 微信版本差异

**任何功能上线前必须在真机上测过。**
</div>

## 常见调试场景

### 场景 1：页面白屏

排查步骤：
1. Console 是否有报错（红色）？
2. `app.json` 中是否注册了该页面？
3. 数据是否为 `null` 或 `undefined`？
4. 条件渲染（`wx:if`）是否把内容隐藏了？

### 场景 2：数据不更新

排查步骤：
1. `setData` 是否调用了？
2. 修改的是否是 `this.data` 而不是 `this.setData`？
3. 嵌套对象是否用正确路径更新（如 `'user.name'`）？
4. 是否有异步问题（在 `setData` 回调中执行后续逻辑）？

### 场景 3：云函数报错

排查步骤：
1. 云函数是否部署了最新代码？
2. 依赖是否安装？（右键「云端安装依赖」）
3. 数据库权限是否正确？
4. 用「云端测试」单独测试云函数

```javascript
// 在调用处加详细日志
wx.cloud.callFunction({
  name: 'getConfig',
  data: { type: 'giftPackages' }
}).then(res => {
  console.log('[Cloud] 调用成功：', res.result);
}).catch(err => {
  console.error('[Cloud] 调用失败：', err);
});
```

### 场景 4：缓存导致数据不更新

```javascript
// 检查是否命中缓存
const cachedConfig = wx.getStorageSync('cloudConfig');
const cacheTime = wx.getStorageSync('cloudConfigTime');
console.log('[Cache] 缓存时间：', new Date(cacheTime));
console.log('[Cache] 是否过期：', Date.now() - cacheTime > 3600000);
```

### 场景 5：性能卡顿

排查工具：
- **Performance 面板**：记录操作过程，分析耗时
- **Memory 面板**：检查内存泄漏
- **AppData 面板**：查看数据量是否过大

<div class="tip">
我们的排查口诀：「前端不更新，先看 setData；云函数报错，先看部署没；页面白屏，先看 app.json；数据不对，先看缓存时间。」
</div>

## 调试辅助代码

```javascript
// 页面调试开关
const DEBUG = true;

function log(tag, ...args) {
  if (DEBUG) {
    console.log(`[${tag}]`, ...args);
  }
}

// 使用
log('Calculator', '计算结果：', result);
log('Network', '请求参数：', params);
```

```javascript
// 全局错误捕获
App({
  onError(msg) {
    console.error('全局错误：', msg);
    // 可以上报到日志服务
  },

  onPageNotFound(res) {
    console.error('页面不存在：', res);
    wx.redirectTo({ url: '/pages/index/index' });
  }
});
```
