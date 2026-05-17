# Git 基础命令

## 为什么用 Git

Git 是**版本控制工具**，它帮你：

- 记录每次修改，随时回滚到历史版本
- 多人协作，各自开发后合并代码
- 创建分支，在独立空间做实验性改动
- 对比不同版本的差异，追踪问题来源

## 核心概念

```
工作区（Working Directory）
    ↓ git add
暂存区（Staging Area / Index）
    ↓ git commit
本地仓库（Local Repository）
    ↓ git push
远程仓库（Remote Repository，如 GitHub/GitLab）
```

| 概念 | 类比 | 说明 |
|------|------|------|
| **工作区** | 你的桌面 | 实际编辑文件的地方 |
| **暂存区** | 购物车 | 准备提交的文件列表 |
| **本地仓库** | 你的书架 | 电脑上保存的完整历史 |
| **远程仓库** | 图书馆 | 团队共享的中央仓库 |

## 最常用命令

### 日常开发流程

```bash
# 1. 查看当前状态（随时可以用）
git status

# 2. 将修改的文件加入暂存区
git add filename.js          # 添加单个文件
git add .                    # 添加所有修改

# 3. 提交到本地仓库
git commit -m "修复了首页加载慢的 bug"

# 4. 推送到远程仓库
git push origin main
```

### 拉取最新代码

```bash
# 拉取远程更新并合并到当前分支
git pull origin main

# 或者分两步（更安全）
git fetch origin             # 下载远程更新
git merge origin/main        # 合并到当前分支
```

### 查看历史

```bash
# 简洁历史
git log --oneline -10

# 带图形化分支历史
git log --graph --oneline --all

# 查看某文件的修改历史
git log -p filename.js
```

### 撤销操作

```bash
# 撤销工作区的修改（未 add）
git checkout -- filename.js

# 撤销暂存区的修改（已 add 未 commit）
git reset HEAD filename.js

# 修改最后一次提交
git commit --amend -m "新的提交信息"

# 回滚到某个版本（谨慎！）
git reset --hard abc1234
```

## 配置

```bash
# 设置用户名和邮箱（全局）
git config --global user.name "你的名字"
git config --global user.email "your@email.com"

# 设置默认编辑器
git config --global core.editor "code --wait"

# 查看配置
git config --list
```

## .gitignore 配置

小程序项目常见的 `.gitignore`：

```gitignore
# 依赖目录
node_modules/

# 构建产物
miniprogram_npm/

# 本地配置
project.private.config.json

# 系统文件
.DS_Store
Thumbs.db

# 日志
*.log

# 敏感信息（如果有）
scripts/cloudbase-local-config.js
```

<div class="tip">
微信小程序的 `project.config.json` 应该提交到仓库，但 `project.private.config.json`（包含个人本地路径等私有配置）不应该提交。开发者工具会自动生成后者，确保它在 `.gitignore` 中。</div>

## 常见场景速查

| 场景 | 命令 |
|------|------|
| 开始新功能 | `git checkout -b feature/xxx` |
| 切换到主分支 | `git checkout main` |
| 合并分支 | `git merge feature/xxx` |
| 删除本地分支 | `git branch -d feature/xxx` |
| 查看修改内容 | `git diff` |
| 暂存当前工作 | `git stash` |
| 恢复暂存的工作 | `git stash pop` |

<div class="warning">
提交前务必 `git status` 确认改动了哪些文件。我们曾经不小心把包含本地测试数据的文件提交了，导致测试数据污染了主分支。养成习惯：**add 前看 status，commit 前看 diff。**
</div>
