# TASK-002: 掌握 gh CLI 工具进行 GitHub 操作

**状态**: 🟡 待办

## 基本信息

| 项目 | 内容 |
|------|------|
| 任务ID | TASK-002 |
| 优先级 | 🟡 中 |
| 创建日期 | 2026-03-17 |
| 开始日期 | - |
| 完成日期 | - |
| 预计工时 | - |
| 实际工时 | - |
| 负责人 | - |

## 任务描述

系统学习和记录 `gh`（GitHub CLI）工具的使用方法，覆盖日常 GitHub 操作的完整流程，包括代码拉取、仓库理解、新建仓库和代码推送等核心操作。

## 验收标准

- [ ] 掌握 gh 工具的安装和认证配置
- [ ] 能够使用 gh 拉取现有仓库代码
- [ ] 能够使用 gh 快速理解仓库结构（查看 issues、PR、代码等）
- [ ] 能够使用 gh 创建新仓库
- [ ] 能够使用 gh 推送代码并创建 PR
- [ ] 整理常用命令速查表

## 学习大纲

### 1. 安装与认证

```bash
# 安装 gh（macOS）
brew install gh

# 登录 GitHub
gh auth login

# 查看当前认证状态
gh auth status
```

### 2. 仓库操作

#### 2.1 拉取代码

```bash
# 克隆仓库（HTTPS/SSH/GitHub CLI）
gh repo clone owner/repo
gh repo clone owner/repo -- --depth=1  # 带 git 参数

# Fork 并克隆
gh repo fork owner/repo --clone
```

#### 2.2 理解仓库

```bash
# 查看仓库信息
gh repo view
gh repo view owner/repo --web  # 浏览器打开

# 查看文件内容（无需克隆）
gh api repos/owner/repo/contents/path/to/file

# 查看 issues
gh issue list
gh issue list --label bug --state open
gh issue view 123

# 查看 PR
gh pr list
gh pr view 456
gh pr diff 456

# 查看工作流/Actions
gh workflow list
gh run list
```

#### 2.3 新建仓库

```bash
# 创建新仓库（当前目录）
gh repo create repo-name --public
gh repo create repo-name --private --description "项目描述"

# 创建并推送到当前目录
gh repo create repo-name --source=. --push

# 从模板创建
gh repo create repo-name --template owner/template-repo
```

#### 2.4 推送代码

```bash
# 创建分支并推送
gh repo fork --clone
git checkout -b feature-branch
git add .
git commit -m "描述"
git push -u origin feature-branch

# 创建 PR
gh pr create --title "标题" --body "描述"
gh pr create --fill  # 使用提交信息自动填充

# 查看 PR 状态并合并
gh pr status
gh pr merge 789 --squash --delete-branch
```

### 3. 高级功能

```bash
# Codespaces 操作
gh codespace list
gh codespace create --repo owner/repo

# GitHub Actions 触发
gh workflow run workflow-name
gh run watch

# 发布 Release
gh release create v1.0.0 --title "版本 1.0.0" --notes "发布说明"

# Gist 管理
gh gist create file.txt --public
gh gist list
```

## 常用命令速查表（待整理）

| 操作 | 命令 |
|------|------|
| 登录 | `gh auth login` |
| 克隆 | `gh repo clone owner/repo` |
| 查看仓库 | `gh repo view` |
| 查看 issues | `gh issue list` |
| 创建 PR | `gh pr create` |
| 合并 PR | `gh pr merge` |

## 相关资源

- [gh 官方文档](https://cli.github.com/manual/)
- [gh 命令速查](https://cli.github.com/cheat-sheet/)

## 备注

### 待实践场景

1. **场景一**: 发现一个开源项目，快速 fork、克隆并开始贡献
2. **场景二**: 从 0 创建新项目并推送到 GitHub
3. **场景三**: 批量查看多个仓库的 issue 状态
4. **场景四**: 不离开终端完成代码审查和合并

### 与 git 命令的对比

| 操作 | git 方式 | gh 方式 | 优势 |
|------|---------|---------|------|
| 克隆 | `git clone url` | `gh repo clone` | 自动处理认证 |
| Fork | 网页操作 | `gh repo fork --clone` | 一键完成 |
| 创建 PR | 网页操作 | `gh pr create` | 命令行快速创建 |
| 查看状态 | 多个网页切换 | `gh pr status` | 聚合信息 |

---

## 进度记录

### 2026-03-17

- [x] 任务创建，整理学习大纲
- [ ] 实践：安装 gh 并完成认证
- [ ] 实践：克隆一个真实仓库
- [ ] 实践：创建新仓库并推送代码
- [ ] 整理个人常用命令速查表
