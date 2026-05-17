# 页面生命周期

## 生命周期图解

```
                    打开页面
                      ↓
    ┌─────────────────────────────────────┐
    │                                     │
    ▼                                     │
onLoad(options)   ← 接收页面参数         │
    │                                     │
    ▼                                     │
onShow()          ← 页面显示             │
    │                                     │
    ▼                                     │
onReady()         ← 渲染完成             │
    │                                     │
    │         ◄──── 用户操作 ────►        │
    │                                     │
    ▼                                     │
onHide()          ← 跳转到其他页面       │
    │                                     │
    │         ◄──── 返回页面 ────►        │
    │                                     │
    ▼                                     │
onShow()          ← 再次显示             │
    │                                     │
    ▼                                     │
onUnload()        ← 页面关闭/返回        │
    │                                     │
    └─────────────────────────────────────┘
```

## 各生命周期详解

### onLoad(options)

**触发时机**：页面**首次**加载

**典型用途**：
- 接收跳转参数
- 发起数据请求
- 初始化页面状态

```javascript
onLoad(options) {
  // options 包含跳转时传入的参数
  console.log(options.id); // 从 ?id=123 获取

  // 加载数据
  this.loadData(options.id);

  // 记录页面访问（分析用）
  this.pageStartTime = Date.now();
}
```

### onShow()

**触发时机**：页面**每次**显示（包括首次打开、从其他页面返回）

**典型用途**：
- 刷新数据（确保返回后看到的是最新数据）
- 检查登录状态
- 恢复页面状态

```javascript
onShow() {
  // 从全局状态同步最新数据
  const app = getApp();
  this.setData({
    userInfo: app.globalData.userInfo
  });
}
```

<div class="tip">
在我们的项目中，`onShow` 是处理跨页面数据同步的关键。比如用户在「设置页」修改了方案名称，返回首页时，`onShow` 里执行 `syncData()` 确保首页显示最新名称。
</div>

### onReady()

**触发时机**：页面首次渲染完成

**典型用途**：
- 获取 DOM 节点信息（如测量元素尺寸）
- 初始化图表、地图等需要 DOM 的组件

```javascript
onReady() {
  const query = wx.createSelectorQuery();
  query.select('.container').boundingClientRect((rect) => {
    console.log('容器高度：', rect.height);
  }).exec();
}
```

### onHide()

**触发时机**：页面被隐藏（跳转到新页面、切换到后台）

**典型用途**：
- 保存草稿
- 暂停计时器、视频播放
- 上报页面停留时长

```javascript
onHide() {
  // 保存用户输入的草稿
  this.saveDraft();

  // 清除定时器
  clearInterval(this.timer);
}
```

### onUnload()

**触发时机**：页面被关闭（返回上一页、重定向）

**典型用途**：
- 清理资源
- 取消未完成的请求

```javascript
onUnload() {
  // 取消正在进行的请求
  if (this.requestTask) {
    this.requestTask.abort();
  }
}
```

## 页面跳转方式

| API | 行为 | 特点 |
|-----|------|------|
| `wx.navigateTo` | 打开新页面 | 保留当前页，可返回 |
| `wx.redirectTo` | 重定向 | 关闭当前页，不可返回 |
| `wx.reLaunch` | 重启应用 | 关闭所有页，打开指定页 |
| `wx.navigateBack` | 返回上一页 | 可指定返回层级 |
| `wx.switchTab` | 切换 Tab | 用于底部 TabBar 页面 |

```javascript
// 带参数跳转
wx.navigateTo({
  url: '/pages/detail/detail?id=123&name=暖暖'
});

// 在 onLoad 中接收
onLoad(options) {
  console.log(options.id);   // "123"
  console.log(options.name); // "暖暖"
}
```

<div class="warning">
TabBar 页面只能通过 `wx.switchTab` 跳转，不能用 `navigateTo`。且 `switchTab` 不能带参数，需要传参时可以通过全局状态或本地存储中转。
</div>

## App 生命周期

除了页面生命周期，`app.js` 中还有全局生命周期：

```javascript
App({
  onLaunch(options) {
    // 小程序冷启动（首次打开或销毁后重新打开）
    console.log('启动场景：', options.scene);
    this.loadCloudConfig();
  },

  onShow(options) {
    // 小程序切换到前台
  },

  onHide() {
    // 小程序切换到后台
  },

  onError(msg) {
    // 全局错误监听
    console.error('全局错误：', msg);
  }
});
```

| 启动方式 | 说明 |
|---------|------|
| **冷启动** | 小程序首次打开或被销毁后重新打开，触发 `onLaunch` |
| **热启动** | 小程序从后台切换到前台，只触发 `onShow`，不触发 `onLaunch` |

<div class="tip">
我们在 `app.js` 的 `onLaunch` 中初始化云开发环境、加载云端配置、设置更新管理器。在 `onShow` 中检查缓存是否过期。将全局初始化逻辑集中在 App 生命周期中，页面只需要关心自己的数据。</div>
