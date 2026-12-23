# my-first-repo

欢迎来到你的第一个标准 GitHub 仓库！这个仓库已经配置好了新手最常用的基础文件，方便你练习 Git 工作流或作为后续项目的参考模板。

## 📁 仓库结构说明

- `README.md`：项目说明文档（访问仓库首页时会自动展示）
- `.gitignore`：忽略规则文件（防止把系统缓存、依赖目录和 `.env` 密钥误提交到 GitHub）
- `LICENSE`：开源协议（当前为最常用的 MIT 协议）
- `.github/ISSUE_TEMPLATE/bug_report.md`：Issue 问题反馈模板
- `.github/PULL_REQUEST_TEMPLATE.md`：Pull Request 代码合并说明模板

## 🚀 常用 Git 命令速查

```bash
# 1. 把仓库克隆到本地电脑
git clone https://github.com/pnw-maker/my-first-repo.git
cd my-first-repo

# 2. 查看当前修改状态
git status

# 3. 新建并切换到功能分支（推荐做法，避免直接在 main 上改坏代码）
git checkout -b feat/my-change

# 4. 添加修改并提交
git add .
git commit -m "Describe your change"

# 5. 推送到 GitHub
git push -u origin feat/my-change
```

推送后，打开 GitHub 仓库页面，点击 **Compare & pull request** 即可创建 Pull Request（PR）并合并到 `main` 分支。

## 🔒 新手安全提醒

- 永远不要把 **密码、API Key、Token、私钥** 写进代码并提交到公开仓库。
- 敏感配置请放在本地 `.env` 文件中（本仓库的 `.gitignore` 已自动忽略 `.env`）。
