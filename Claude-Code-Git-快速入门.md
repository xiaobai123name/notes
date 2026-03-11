# Claude Code CLI & Git 快速入门指南

## 一、Claude Code CLI 核心操作

### 1.1 基本使用
```bash
claude                    # 启动交互式对话
claude -r                 # 恢复之前的会话
claude -p "问题"          # 单次提问模式（用于脚本）
```

### 1.2 必备命令
```bash
/clear                    # 清空当前对话
/fast                     # 切换快速模式
/model                    # 查看当前模型
/help                     # 查看帮助
/commit                   # 智能创建 git commit
```

### 1.3 会话管理
- `claude --resume` - 打开交互式选择器恢复会话
- `claude --resume <session-id>` - 恢复指定会话
- `Ctrl+C` 或 `exit` - 退出当前会话

### 1.4 实用技巧
- 直接说"读取 xxx 文件"、"修改 xxx"
- 拖拽文件到终端自动获取路径
- 可以粘贴代码让我分析
- 使用 `/remember` 保存偏好设置

### 1.5 历史记录
- 历史记录位置：`~/.claude/history.jsonl`
- 只保存输入的问题，不包含回复内容
- 无法直接查看完整对话，需要用 `--resume` 恢复会话

---

## 二、Git 核心命令

### 2.1 首次配置（必做）
```bash
git config --global user.name "你的名字"
git config --global user.email "your.email@example.com"
git config --list                           # 查看配置
```

### 2.2 最常用的 6 个命令
```bash
git status              # 查看状态（最常用）
git add .               # 添加所有修改
git commit -m "说明"    # 提交
git push                # 推送到远程
git pull                # 拉取远程更新
git log --oneline       # 查看历史
```

### 2.3 其他常用命令
```bash
# 初始化和克隆
git init                                    # 初始化仓库
git clone https://github.com/user/repo.git # 克隆项目

# 查看差异
git diff                                    # 查看修改内容
git diff file.txt                           # 查看单个文件

# 撤销操作
git checkout -- file.txt                    # 撤销工作区修改
git reset HEAD file.txt                     # 取消暂存

# 分支操作
git branch                                  # 查看分支
git checkout -b feature-name                # 创建并切换分支
git merge feature-name                      # 合并分支
git branch -d feature-name                  # 删除分支
```

---

## 三、标准工作流程

### 3.1 本地开发（单人项目）
```bash
# 1. 初始化项目（只需一次）
mkdir my-project
cd my-project
git init

# 2. 日常开发循环
# 写代码...
git status              # 查看改了什么
git add .               # 添加所有修改
git commit -m "完成登录功能"

# 继续写代码...
git add .
git commit -m "修复登录 bug"

# 查看历史
git log --oneline
```

### 3.2 团队协作（最常用）
```bash
# 1. 克隆项目（只需一次）
git clone https://github.com/username/project.git
cd project

# 2. 每天开始工作前
git pull                # 拉取最新代码

# 3. 开发功能
# 写代码...
git status
git add .
git commit -m "添加用户注册功能"

# 4. 推送到远程
git push

# 5. 继续开发，重复步骤 2-4
```

### 3.3 分支开发（规范团队）
```bash
# 1. 拉取最新代码
git pull

# 2. 创建功能分支
git checkout -b feature-payment

# 3. 开发功能
# 写代码...
git add .
git commit -m "完成支付功能"

# 4. 推送分支到远程
git push origin feature-payment

# 5. 在 GitHub/GitLab 创建 Pull Request（网页操作）

# 6. 代码审查通过后，切回主分支
git checkout main
git pull

# 7. 删除本地分支
git branch -d feature-payment
```

---

## 四、常见场景速查

### 4.1 每天写代码
```bash
git pull                          # 早上开始
# 写代码...
git add .
git commit -m "今天的工作"
git push                          # 下班前
```

### 4.2 出错了想撤销
```bash
# 还没 add
git checkout -- file.txt          # 撤销单个文件
git checkout -- .                 # 撤销所有修改

# 已经 add 但没 commit
git reset HEAD file.txt           # 取消暂存
```

### 4.3 查看和对比
```bash
git status                        # 看改了什么文件
git diff                          # 看具体改了什么内容
git log --oneline                 # 看历史记录
```

### 4.4 解决冲突
```bash
# 1. 拉取代码时出现冲突
git pull origin main

# 2. 打开冲突文件，手动编辑
# <<<<<<< HEAD
# 你的代码
# =======
# 别人的代码
# >>>>>>> branch-name

# 3. 保留需要的代码，删除标记

# 4. 标记为已解决
git add conflicted-file.txt
git commit -m "解决合并冲突"
```

---

## 五、.gitignore 文件示例

创建 `.gitignore` 文件，忽略不需要版本控制的文件：

```
# 依赖目录
node_modules/
venv/
__pycache__/

# 编译文件
*.pyc
*.class
*.o
*.exe

# 配置文件
.env
config.local.js
secrets.json

# 系统文件
.DS_Store
Thumbs.db

# IDE 配置
.vscode/
.idea/
*.swp
```

---

## 六、记忆口诀

### Git 日常开发三步走
1. `git add .` - 添加
2. `git commit -m "说明"` - 提交
3. `git push` - 推送

### 团队协作加一步
0. `git pull` - 先拉取（避免冲突）

### Claude Code 核心
- 直接对话，说出需求
- `/commit` 智能提交
- `claude -r` 恢复会话
- `/fast` 快速模式

---

## 七、快速练习

### Git 练习
```bash
# 创建测试项目
mkdir test-git
cd test-git
git init

# 创建文件
echo "第一次提交" > test.txt

# 标准流程
git add .
git commit -m "初始提交"

# 修改文件
echo "第二次修改" >> test.txt

# 再次提交
git add .
git commit -m "添加内容"

# 查看历史
git log --oneline
```

### Claude Code 练习
```bash
# 启动 Claude
claude

# 试试这些命令
/model
/fast
/help

# 恢复之前的会话
exit
claude --resume
```

---

## 八、学习建议

### Git
1. 先掌握基本流程：`add` → `commit` → `push`
2. 多用 `git status`：随时查看状态
3. 小步提交：每完成一个小功能就提交一次
4. 写清楚提交信息：方便以后查找

### Claude Code
1. 把我当成编程助手，直接说需求
2. 善用 `/commit` 自动生成提交信息
3. 用 `claude -r` 继续之前的对话
4. 遇到问题随时 `/help`

---

## 九、推送到 GitHub

### 9.1 方式一：本地项目推送到 GitHub

#### 步骤 1：在 GitHub 创建仓库
1. 登录 GitHub (https://github.com)
2. 点击右上角 `+` → `New repository`
3. 填写仓库名称（如 `my-project`）
4. 选择 Public 或 Private
5. **不要**勾选 "Initialize with README"
6. 点击 `Create repository`

#### 步骤 2：本地推送
```bash
# 进入项目目录
cd D:\my_share

# 初始化 git（如果还没初始化）
git init

# 添加所有文件
git add .

# 提交
git commit -m "初始提交"

# 添加远程仓库（替换成你的信息）
git remote add origin https://github.com/你的用户名/仓库名.git

# 推送到 GitHub
git branch -M main
git push -u origin main
```

#### 步骤 3：输入凭证
- Username: 你的 GitHub 用户名
- Password: Personal Access Token（不是登录密码）

### 9.2 方式二：克隆后修改推送

```bash
# 1. 克隆项目
git clone https://github.com/你的用户名/仓库名.git
cd 仓库名

# 2. 修改文件...

# 3. 提交并推送
git add .
git commit -m "更新内容"
git push
```

### 9.3 获取 Personal Access Token（重要）

GitHub 不允许用密码推送，必须用 Token：

#### 创建 Token
1. 登录 GitHub
2. 右上角头像 → `Settings`
3. 左侧最下方 → `Developer settings`
4. `Personal access tokens` → `Tokens (classic)`
5. `Generate new token` → `Generate new token (classic)`
6. 填写：
   - Note: `My Computer`
   - Expiration: 选择过期时间
   - 勾选 `repo`（所有权限）
7. 点击 `Generate token`
8. **复制 Token**（只显示一次，务必保存）

#### 使用 Token
推送时输入：
- Username: 你的 GitHub 用户名
- Password: 粘贴刚才的 Token

### 9.4 完整示例：推送本文档

```bash
# 1. 进入目录
cd D:\my_share

# 2. 初始化 git
git init

# 3. 添加文件
git add Claude-Code-Git-快速入门.md

# 4. 提交
git commit -m "添加 Claude Code 和 Git 快速入门文档"

# 5. 在 GitHub 网页创建仓库（假设叫 my-docs）

# 6. 关联远程仓库
git remote add origin https://github.com/你的用户名/my-docs.git

# 7. 推送
git branch -M main
git push -u origin main
```

### 9.5 后续更新文档（已有仓库）

如果之前已经推送过，后续更新非常简单：

```bash
# 1. 进入目录
cd D:\my_share

# 2. 查看修改了什么
git status

# 3. 添加修改的文件
git add Claude-Code-Git-快速入门.md
# 或添加所有修改
git add .

# 4. 提交
git commit -m "更新文档：添加新内容"

# 5. 推送到 GitHub
git push
```

**三步走**：`add` → `commit` → `push`

### 9.6 使用 .gitignore 避免误提交

如果项目目录下有很多其他文件/文件夹，不想提交到 GitHub：

#### 创建 .gitignore 文件
```bash
# 在项目根目录创建 .gitignore
cd D:\my_share
```

#### .gitignore 内容示例

**方式一：只保留特定文件**
```
# 忽略所有文件
*

# 但保留这些
!.gitignore
!Claude-Code-Git-快速入门.md
!另一个文档.md
```

**方式二：忽略特定文件夹**
```
# 忽略这些文件夹
node_modules/
AI交易/
游戏/
WebServer/
*.zip
*.mp4

# 保留所有 .md 文件
!*.md
```

#### 提交 .gitignore
```bash
git add .gitignore
git commit -m "添加 .gitignore"
git push
```

**效果**：以后执行 `git add .` 时，被忽略的文件不会被添加。

### 9.7 查看历史版本

Git 不会覆盖旧版本，所有历史都保留：

```bash
# 查看提交历史
git log --oneline

# 查看某个文件的修改历史
git log --oneline Claude-Code-Git-快速入门.md

# 查看某次提交的内容
git show commit-id

# 查看旧版本的文件内容（不修改当前文件）
git show commit-id:文件名

# 把旧版本保存为新文件
git show commit-id:Claude-Code-Git-快速入门.md > 旧版本.md
```

#### 在 GitHub 网页查看历史
1. 打开仓库，点击文件名
2. 点击右上角 `History` 按钮
3. 可以看到所有版本，点击查看任意版本内容
4. 可以对比不同版本的差异

### 9.8 使用 GitHub Desktop（图形界面）

如果觉得命令行复杂：

1. 下载：https://desktop.github.com/
2. 安装并登录 GitHub 账号
3. `File` → `Add local repository`
4. 选择项目目录
5. 点击 `Publish repository` 推送

---

## 十、常见问题 FAQ

### Q1: 执行 git push 时要求输入密码，但我的密码不对？
**A**: GitHub 不接受登录密码，必须使用 Personal Access Token。参考 9.3 节创建 Token。

### Q2: 我不小心 git add 了不想提交的文件怎么办？
**A**: 使用 `git reset HEAD 文件名` 取消暂存，或 `git reset HEAD .` 取消所有暂存。

### Q3: 提交后发现 commit 信息写错了？
**A**: 使用 `git commit --amend -m "正确的信息"` 修改最后一次提交。

### Q4: 如何避免误提交大文件或敏感文件？
**A**: 创建 `.gitignore` 文件（参考 9.6 节），把不想提交的文件/文件夹加进去。

### Q5: 旧版本会被新版本覆盖吗？
**A**: 不会！Git 保留所有历史版本，可以随时查看和恢复（参考 9.7 节）。

### Q6: git add . 和 git add 文件名 有什么区别？
**A**:
- `git add .` - 添加所有修改的文件
- `git add 文件名` - 只添加指定文件
- 建议：明确知道要提交什么时用文件名，避免误提交

### Q7: 如何查看我改了什么内容？
**A**:
- `git status` - 查看哪些文件被修改
- `git diff` - 查看具体修改了什么内容
- `git diff 文件名` - 查看单个文件的修改

### Q8: 首次推送和后续推送有什么区别？
**A**:
- 首次：`git push -u origin main`（需要 -u 参数关联远程分支）
- 后续：`git push`（已关联，直接推送）

---

**最后提醒**：90% 的工作只需要这些命令，不要被复杂功能吓到！
