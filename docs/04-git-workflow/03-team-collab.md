# 团队协作规范

## 代码审查（Code Review）

代码审查是团队协作中最重要的环节，它能：

- 发现潜在 bug
- 统一代码风格
- 分享知识和经验
- 避免"只有一个人懂这段代码"

### 审查流程

```
开发者 A 提交 Pull Request
        ↓
  自动运行测试（CI）
        ↓
  开发者 B 审查代码
        ↓
   ┌────┴────┐
  通过      需要修改
   ↓          ↓
合并到 main  开发者 A 修改后重新审查
```

### 审查 checklist

- [ ] 功能是否符合需求
- [ ] 是否有明显的逻辑错误
- [ ] 边界条件是否处理（空值、极端值）
- [ ] 是否有 console.log 未删除
- [ ] 敏感信息是否泄漏
- [ ] 性能是否有明显问题

## 冲突解决

### 什么时候会冲突

当两个人修改了同一文件的同一部分，Git 无法自动判断该保留谁的修改：

```bash
# 拉取代码时
git pull origin main
# Auto-merging pages/index/index.js
# CONFLICT (content): Merge conflict in pages/index/index.js
```

### 解决步骤

```bash
# 1. 查看冲突文件
git status
# 冲突文件会标记为 "both modified"

# 2. 打开冲突文件，找到冲突标记
<<<<<<< HEAD
// 这是你的修改
=======
// 这是远程的修改
>>>>>>> origin/main

# 3. 手动编辑，保留正确的代码，删除冲突标记

# 4. 标记为已解决
git add pages/index/index.js
git commit -m "解决合并冲突"
```

<div class="tip">
减少冲突的最佳实践：
1. 每次开发前先 `git pull`
2. 功能拆小，尽快合并（不要在一个分支上开发一周）
3. 不同人负责不同模块，减少同一文件的交叉修改
4. 不要提交自动生成的文件（如构建产物）</div>

## 多人协作的小程序特殊问题

### 问题 1：预览二维码冲突

微信开发者工具生成的预览二维码绑定了上传者身份，不同开发者上传的预览版相互独立。

**解决方案**：
- 每个开发者自己生成预览二维码测试
- 需要统一测试时，指定一个人上传「体验版」

### 问题 2：云开发环境共享

```
开发者 A 修改了云函数 → 部署到测试环境
开发者 B 同时修改了同一个云函数 → 部署覆盖了 A 的改动
```

**解决方案**：
1. **推荐**：每人一个独立的云开发环境（在开发者工具中切换环境 ID）
2. 或者：代码中通过配置区分环境，测试前先在群里同步

### 问题 3：app.json 冲突

新增页面时都要修改 `app.json` 的 `pages` 数组，这是最常见的冲突点。

**解决方案**：
- 在 `app.json` 中 `pages` 数组末尾预留注释标记，减少同一行的冲突
- 或者：用脚本自动生成 `app.json` 的 pages 字段

```json
{
  "pages": [
    "pages/index/index",
    "pages/home/home",
    "pages/settings/settings",
    "--- 新增页面请在此上方添加 ---"
  ]
}
```

## 环境管理

| 环境 | 用途 | AppID | 云环境 |
|------|------|-------|--------|
| 开发 | 本地开发 | 测试账号 | dev |
| 体验 | 内部测试 | 测试账号 | staging |
| 生产 | 用户访问 | 正式账号 | prod |

```javascript
// 环境切换配置
const ENV_CONFIG = {
  dev: {
    appid: 'wx_dev_appid',
    cloudEnv: 'dev-env-id'
  },
  staging: {
    appid: 'wx_staging_appid',
    cloudEnv: 'staging-env-id'
  },
  prod: {
    appid: 'wx_prod_appid',
    cloudEnv: 'prod-env-id'
  }
};

const currentEnv = 'dev'; // 构建时自动替换
wx.cloud.init({ env: ENV_CONFIG[currentEnv].cloudEnv });
```

<div class="warning">
生产环境的 AppID 和云环境 ID 不要硬编码在代码中！建议使用构建时注入或配置文件的方式管理，并确保配置文件不会提交到公开仓库。
</div>
