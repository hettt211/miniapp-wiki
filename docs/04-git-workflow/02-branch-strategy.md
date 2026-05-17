# 分支策略

## Git Flow 简化版

对于小型团队（2-5 人），推荐这套简化的分支模型：

```
main（主分支，始终可发布）
  ↑
  ├─ feature/home-page（功能分支）
  ├─ feature/calculator（功能分支）
  ├─ hotfix/login-bug（紧急修复）
  └─ release/v1.2.0（发布准备，可选）
```

### 分支说明

| 分支 | 生命周期 | 用途 |
|------|---------|------|
| `main` | 长期 | 生产代码，随时可发布 |
| `feature/*` | 短期 | 新功能开发 |
| `hotfix/*` | 很短 | 线上紧急修复 |
| `release/*` | 短期 | 发布前的测试和准备（可选） |

### 操作流程

```bash
# 1. 开始新功能
git checkout main
git pull origin main
git checkout -b feature/calculator

# 2. 开发过程中多次提交
git add .
git commit -m "实现基础计算逻辑"
git commit -m "添加礼包选择功能"

# 3. 功能完成，推送到远程
git push origin feature/calculator

# 4. 在 GitHub/GitLab 发起 Pull Request（合并请求）
# 5. 代码审查通过后，合并到 main

# 6. 清理本地分支
git checkout main
git pull origin main
git branch -d feature/calculator
```

## 小程序项目的特殊考虑

### 微信开发者工具的 project.config.json

```json
{
  "setting": {
    "urlCheck": false,
    "es6": true
  },
  "compileType": "miniprogram",
  "libVersion": "3.0.0",
  "appid": "wx1234567890abcdef"
}
```

<div class="warning">
`project.config.json` 中的 `appid` 是固定绑定的。不同环境（开发/测试/生产）的小程序账号不同，需要不同的 AppID。建议将 `project.config.json` 拆分为模板文件，通过脚本生成实际配置，而不是在分支中硬编码不同 AppID。
</div>

### 云函数与分支

云函数是**部署到微信云端**的，不在 Git 分支中隔离：

```
分支 A：修改了云函数 getConfig
分支 B：也修改了云函数 getConfig
→ 同时测试时，后部署的会覆盖先部署的！
```

**解决方案**：
1. 不同分支使用不同的云开发环境（推荐）
2. 或者约定：同一时刻只允许一个人测试云函数

## 提交信息规范

好的提交信息让 `git log` 一目了然：

```
<type>(<scope>): <subject>

<body>（可选，详细说明）
```

### Type 类型

| 类型 | 含义 |
|------|------|
| `feat` | 新功能 |
| `fix` | 修复 bug |
| `docs` | 文档更新 |
| `style` | 代码格式（不影响功能） |
| `refactor` | 重构 |
| `perf` | 性能优化 |
| `test` | 测试相关 |
| `chore` | 构建/工具链改动 |

### 示例

```bash
git commit -m "feat(calculator): 增加多礼包选择功能"
git commit -m "fix(home): 修复首页日历显示错误日期的问题"
git commit -m "docs: 更新云开发部署文档"
git commit -m "refactor(utils): 提取通用输入处理函数"
```

<div class="tip">
提交信息不要写 "update"、"fix bug" 这种模糊描述。写清楚**做了什么**和**为什么做**。比如 "修复礼包价格为 0 时计算错误" 比 "修复 bug" 有用 10 倍。未来用 `git blame` 排查问题时，你会感谢自己的。</div>
