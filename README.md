# GitHub Workflow - 快速参考

## 一句话说明

用 gh CLI 创建仓库 + SSH 推送的标准工作流

## 核心命令

```powershell
# 1. 初始化
cd 项目目录
git init
git config user.name "Clawdbot"
git config user.email "clawdbot@local"

# 2. 创建远程仓库（gh CLI）
$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
gh repo create applex250/仓库名 --public --description "描述"

# 3. 提交
git add .
git commit -m "Initial commit"

# 4. 配置 SSH 并推送
git remote add origin git@github.com:applex250/仓库名.git
git push -u origin main
```

## 关键点

- **必须使用 SSH URL**：`git@github.com:applex250/仓库名.git`
- **不要用 HTTPS**：会导致需要 token 认证
- **gh 需要环境变量**：在 PowerShell 中设置 PATH

## 用户信息

- **GitHub：** applex250
- **SSH：** 已配置
