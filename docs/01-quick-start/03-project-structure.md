# 项目结构一览

## 标准目录结构

一个小程序项目通常长这样：

```
my-miniapp/
├── app.js                 # 全局逻辑（App 实例）
├── app.json               # 全局配置（页面路由、窗口样式、TabBar）
├── app.wxss               # 全局样式
├── project.config.json    # 项目配置文件（开发者工具用）
├── sitemap.json           # 搜索索引配置
├── pages/                 # 页面目录
│   ├── index/
│   │   ├── index.wxml     # 页面结构
│   │   ├── index.wxss     # 页面样式
│   │   ├── index.js       # 页面逻辑
│   │   └── index.json     # 页面配置
│   └── logs/
│       ├── logs.wxml
│       ├── logs.wxss
│       ├── logs.js
│       └── logs.json
├── components/            # 自定义组件（可选）
│   └── my-component/
│       ├── my-component.wxml
│       ├── my-component.wxss
│       ├── my-component.js
│       └── my-component.json
├── utils/                 # 工具函数
│   └── util.js
├── images/                # 静态图片资源
└── cloudfunctions/        # 云函数目录（云开发模式）
    └── myFunction/
        ├── index.js
        └── package.json
```

## 核心文件说明

### app.json —— 全局配置

```json
{
  "pages": [
    "pages/index/index",
    "pages/logs/logs"
  ],
  "window": {
    "navigationBarTitleText": "小程序标题",
    "navigationBarBackgroundColor": "#07c160"
  },
  "tabBar": {
    "list": [
      { "pagePath": "pages/index/index", "text": "首页" },
      { "pagePath": "pages/logs/logs", "text": "日志" }
    ]
  }
}
```

| 字段 | 作用 |
|------|------|
| `pages` | **页面路由列表**，第一个为首页 |
| `window` | 全局窗口表现（导航栏、背景色等） |
| `tabBar` | 底部 Tab 栏配置 |
| `usingComponents` | 全局注册的自定义组件 |

<div class="warning">
`pages` 数组的顺序很重要！第一个页面就是小程序的首页。新增页面时，必须先在 `app.json` 中注册，否则无法访问。
</div>

### app.js —— 全局逻辑

```javascript
App({
  // 小程序初始化时执行
  onLaunch(options) {
    console.log('小程序启动了', options);
  },

  // 全局数据
  globalData: {
    userInfo: null
  }
});
```

### 页面四件套

每个页面必须包含四个同名文件：

| 文件 | 必填 | 作用 |
|------|------|------|
| `.js` | ✅ | 页面逻辑（数据、事件处理、生命周期） |
| `.wxml` | ✅ | 页面结构（类似 HTML） |
| `.wxss` | ❌ | 页面样式（类似 CSS） |
| `.json` | ❌ | 页面配置（覆盖全局配置） |

```javascript
// pages/index/index.js
Page({
  data: {
    message: 'Hello MiniApp'
  },

  onLoad() {
    // 页面加载时执行
  }
});
```

```xml
<!-- pages/index/index.wxml -->
<view class="container">
  <text>{{message}}</text>
  <button bindtap="changeMessage">点击我</button>
</view>
```

## 实际项目结构参考

以本项目（攒钻计算器）为例：

```
Infinity-Nikki-calculator/
├── app.js                    # 全局：配置加载、数据持久化、方案管理
├── app.json                  # 8 个页面路由 + TabBar 配置
├── pages/
│   ├── home/                 # 首页：日历、服装展示、兑换码
│   ├── index/                # 计算器核心页（约 1800 行）
│   ├── exchange-codes/       # 兑换码列表
│   └── ...
├── cloudfunctions/
│   ├── getConfig/            # 获取云端配置（核心云函数）
│   ├── getVotes/             # 投票数据
│   └── initDatabase/         # 数据库初始化
├── data/                     # 本地数据真源（JSON 文件）
├── scripts/                  # 数据同步脚本
├── utils/                    # 工具函数
└── tests/                    # 单元测试
```

<div class="tip">
我们将数据维护入口放在 `data/` 目录，通过脚本同步到云数据库。这样产品/运营同学改 JSON 即可更新线上数据，无需发版。这种"本地真源 + 云端同步"模式在后续章节会详细介绍。
</div>
