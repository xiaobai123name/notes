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

**最后提醒**：90% 的工作只需要这些命令，不要被复杂功能吓到！
