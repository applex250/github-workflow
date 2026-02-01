# GitHub Workflow - 创建仓库并推送

## 工作流：用 gh CLI 创建仓库 + SSH 推送

### 1. 初始化本地仓库

```powershell
# 进入项目目录
cd G:\clawdbot\workspace\skills\项目名

# 初始化 git（如果还没有）
git init
rm -rf .git 2>$null; git init  # 清理后重新初始化

# 配置 git 用户
git config user.name "Clawdbot"
git config user.email "clawdbot@local"
```

### 2. 用 gh CLI 创建远程仓库

```powershell
# 必须先设置环境变量以找到 gh 命令
$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")

# 创建公开仓库
gh repo create applex250/仓库名 --public --description "仓库描述"
```

### 3. 提交代码

```powershell
# 添加所有文件
git add .

# 提交
git commit -m "Initial commit: 项目描述"
```

### 4. 配置 SSH 远程地址并推送

```powershell
# **重要：必须使用 SSH URL，否则会提示需要 token**
git remote add origin git@github.com:applex250/仓库名.git

# 如果之前设置了 HTTPS，需要先删除再添加
# git remote remove origin

# 推送
git push -u origin main
```

### 5. 验证

```bash
# 查看仓库信息
gh repo view applex250/仓库名

# 查看远程地址
git remote -v
```

## 常见问题

### 如果找不到 gh 命令
```powershell
$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
```

### 如果推送失败提示需要认证
- **原因**：使用了 HTTPS URL 而不是 SSH URL
- **解决**：检查并修改远程地址为 `git@github.com:applex250/仓库名.git`

### 如果 branch 不是 main
```powershell
git branch -M main
```

## 用户信息

- **GitHub 用户名：** applex250
- **GitHub 主页：** https://github.com/applex250
- **SSH 密钥：** 已配置完成
