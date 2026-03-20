# GitHub Pages 部署脚本 (PowerShell)

## 前置条件
- 已安装 Git
- 有 GitHub 账号
- 已创建仓库 `ai-automation-services` (公开)

## 步骤

### 1. 在GitHub创建仓库
1. 访问 https://github.com/new
2. 仓库名: `ai-automation-services`
3. 选择 **Public**
4. 不要初始化 README
5. 点击 Create repository

### 2. 运行此脚本
在 `automation-services-site` 目录下执行:

```powershell
# 替换为你的GitHub用户名
$username = "你的GitHub用户名"

git remote add origin https://github.com/$username/ai-automation-services.git
git branch -M main
git push -u origin main
```

### 3. 启用 GitHub Pages
1. 进入仓库 Settings → Pages
2. Source: `Deploy from a branch`
3. Branch: `main` / `/root`
4. 点击 Save

### 4. 获取网址
稍等1-2分钟，访问:
`https://你的用户名.github.io/ai-automation-services/`

---

如果遇到问题，检查:
- 是否已添加到远程: `git remote -v`
- 是否推送成功: `git push`
