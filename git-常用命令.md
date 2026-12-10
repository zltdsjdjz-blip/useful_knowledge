# Git 常用命令速查

> 命令格式：`git 子命令 参数`。除特别说明外，都要先 `cd` 进项目文件夹再运行。

## 一、首次配置（只做一次）

```bash
git --version                                   # 检查 Git 是否装好
git config --global user.name "你的用户名"       # 提交记录上显示的名字
git config --global user.email "你的邮箱"        # 决定提交算在哪个 GitHub 账号名下（需在 GitHub 验证过）
git config --global user.email                  # 查看当前全局邮箱
git config --list --show-origin                 # 查看所有配置及其来源
```

> 只改某一个仓库的邮箱：进入该仓库，去掉 `--global` 再运行。

## 二、创建或获取仓库

| 命令 | 作用 |
|---|---|
| `git init` | 把当前文件夹变成 Git 仓库 |
| `git clone 仓库地址` | 把 GitHub 上的仓库完整复制到本地 |
| `git remote add origin 仓库地址` | 登记远程仓库地址，别名叫 origin |
| `git remote -v` | 查看远程仓库地址 |
| `git remote set-url origin 新地址` | 修改远程仓库地址 |

## 三、日常提交流程（最常用）

```bash
git status                  # 查看当前状态：哪些文件改了、哪些待提交
git add .                   # 把所有改动放进暂存区
git add 文件名               # 只暂存某个文件
git commit -m "说明"         # 把暂存区保存成一个版本
git push                    # 推送到 GitHub
```

**第一次推送：**

```bash
git branch -M main          # 本地分支改名为 main
git push -u origin main     # 推送并记住对应关系，以后只需 git push
```

## 四、查看信息

| 命令 | 作用 |
|---|---|
| `git status` | 查看当前状态（只看，不改动） |
| `git log` | 查看完整提交历史 |
| `git log --oneline` | 每条提交只显示一行 |
| `git diff` | 查看还没暂存的具体改动 |
| `git diff --staged` | 查看已暂存、待提交的改动 |
| `git show 提交编号` | 查看某次提交的详细内容 |

## 五、同步远程

| 命令 | 作用 |
|---|---|
| `git pull` | 把 GitHub 上的最新内容拉到本地并合并 |
| `git fetch` | 只下载远程更新，不合并 |
| `git push` | 把本地提交推送到远程 |

## 六、分支

```bash
git branch                  # 查看本地所有分支
git branch 新分支名          # 创建分支
git switch 分支名            # 切换分支
git switch -c 新分支名       # 创建并切换
git merge 分支名             # 把某个分支合并到当前分支
git branch -d 分支名         # 删除已合并的分支
git push -u origin 分支名    # 把新分支推送到远程
```

## 七、撤销与修改

| 场景 | 命令 |
|---|---|
| 放弃某个文件的未暂存改动 | `git restore 文件名` |
| 把文件移出暂存区（保留改动） | `git restore --staged 文件名` |
| 改上一次提交的说明 | `git commit --amend -m "新说明"` |
| 最近一次提交的作者信息写错了 | `git commit --amend --reset-author --no-edit` |
| 撤销上一次提交，改动保留在暂存区 | `git reset --soft HEAD~1` |
| 生成一条"反向提交"来撤销某次提交（安全） | `git revert 提交编号` |

> ⚠️ 已经推送到远程的提交，不要随便用 `reset` 改写历史，优先用 `git revert`。

## 八、暂存工作现场

```bash
git stash                   # 把没提交的改动先收起来
git stash list              # 查看收起来的内容
git stash pop               # 取回最近一次收起的内容
```

## 九、忽略文件

在项目根目录创建 `.gitignore` 文件，每行写一个不想上传的文件或文件夹：

```
node_modules/
*.log
.env
```

> 密码、令牌、`.env` 之类的敏感文件一定要加进去，不要上传到 GitHub。

## 十、代理设置（需要 VPN 才能访问 GitHub 时）

```bash
git config --global http.proxy http://127.0.0.1:端口号
git config --global https.proxy http://127.0.0.1:端口号

# 不再需要代理时取消
git config --global --unset http.proxy
git config --global --unset https.proxy
```

## 十一、常见报错速查

| 报错 | 原因 | 处理 |
|---|---|---|
| `not a git repository` | 不在项目文件夹里 | 先 `cd` 进项目文件夹 |
| 仓库页面还是空的 | 只做了 init / remote add，没有 add、commit、push | 补上 add → commit → push |
| `403` / `Permission denied to 某用户` | 电脑里存的是别的账号的登录 | 删除凭据管理器里的 `git:https://github.com`，重新登录正确账号 |
| `Connection was reset` | 网络或代理问题 | 开 VPN，并给 Git 设置代理 |
| 提交的头像是灰色 | 本地邮箱与 GitHub 已验证邮箱不一致 | 核对 `git config --global user.email` |
| `nothing to commit` | 没有新改动 | 先修改文件，或用 `git status` 确认 |

## 十二、完整流程示例：把本地项目首次上传到 GitHub

```bash
cd 项目文件夹
git init
git branch -M main
git remote add origin https://github.com/用户名/仓库名.git
git add .
git commit -m "first commit"
git push -u origin main
```

以后每次改完文件，重复三步：

```bash
git add .
git commit -m "这次改了什么"
git push
```
