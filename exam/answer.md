# 开发环境搭建指南

> 请严格按照以下步骤操作，遇到问题在群里提问。

*— 用了引用 `>` 做全文提示。*

---

| 姓名 | 年级 | 专业 | 意向组 |
|------|------|------|--------|
| 张三 | 22级 | 计算机科学 | 前端组 |

*— 用了表格 `| |` 展示个人信息。*

---

*— 用了分割线 `---` 隔开信息区和正文。*

---

## 概述

本文档用于帮助 **新入队的同学** 搭建统一的开发环境。请按照以下步骤操作，遇到问题在群里提问。

*— 用了二级标题 `##`、粗体 `** **` 强调关键词。*

---

## 环境要求

你的电脑需要满足以下条件：

- 操作系统：**Windows 10 以上**、**macOS 12 以上**、或 **Ubuntu 20.04 以上**
- 内存：**最少 8GB，推荐 16GB**
- 硬盘：至少 20GB 空闲空间
- 网络：能正常访问 [GitHub](https://github.com) 和 [Docker Hub](https://hub.docker.com)

*— 用了无序列表 `-`、粗体 `** **`、链接 `[文字](网址)`。*

---

*请务必不要跳过任何一步。*

*如果已经安装过某个工具，检查版本是否符合要求。*

*— 用了斜体 `* *` 表示重要提示。*

> 所有步骤请在命令行里完成，不要用图形界面。

*— 用了引用 `>` 做强调提示。*

---

## 第一步：安装 Git

打开终端，输入以下命令检查是否已安装：

```bash
git version
```

如果已安装会显示版本号，要求 2.30 以上。

如果未安装，去 [Git 官网](https://git-scm.com) 下载。

安装完成后设置用户名和邮箱：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

*— 用了二级标题 `##`、代码块 ` ``` ` 标了语言 `bash`、行内代码 `` `--global` ``、链接 `[ ]( )`。*

---

## 第二步：安装 Node.js

我们使用 Node.js 18 LTS 版本。

去 [Node.js 官网](https://nodejs.org) 下载。

安装完成后验证：

```bash
node --version
npm --version
```

*— 二级标题、链接、代码块。*

---

## 第三步：安装 Docker

Docker 用来统一运行环境，避免每个人电脑环境不一致。

- Windows 用户安装 Docker Desktop
- Mac 用户安装 Docker Desktop
- Linux 用户安装 Docker Engine

安装后运行下面的命令测试：

```bash
docker run hello-world
```

如果看到 `Hello from Docker` 就说明成功了。

*— 二级标题、无序列表、代码块、行内代码。*

---

## 第四步：安装 VS Code

推荐使用 VS Code 作为编辑器。下载地址：<https://code.visualstudio.com>

安装以下插件：

- ESLint
- Prettier
- Docker
- GitLens
- Markdown Preview Enhanced

*— 二级标题、无序列表（插件）。*

---

## 第五步：克隆项目仓库

在终端 `cd` 到你放代码的目录，然后：

```bash
git clone https://github.com/your-lab/project.git
cd project
npm install
```

*— 二级标题、行内代码、代码块。*

---

## 开发工具速查

| 工具 | 用途 | 最低版本 |
|------|------|----------|
| Git | 版本控制 | 2.30 |
| Node.js | 运行环境 | 18 |
| Docker | 容器化 | 20.10 |
| VS Code | 编辑器 | 1.80 |

*— 用了表格 `| |` 三列四行。*

---

## 常用命令速记

- `npm run dev` — 启动开发服务器
- `npm test` — 运行测试
- `npm run build` — 构建生产版本
- `docker logs -f 容器名` — 查看日志

*— 用了无序列表 + 行内代码组合。*

---

## 你就差最后一步了

在终端里打出下面这行命令，然后回车：

```bash
echo "入队成功"
```

看到 `入队成功` 四个字，你就完成了全部环境搭建。

**Welcome to the lab.**

*— 二级标题、代码块、行内代码、粗体。*

---

## 安装任务清单

- [x] 安装 Git
- [ ] 安装 Node.js
- [ ] 安装 Docker
- [ ] 安装 VS Code
- [ ] 克隆项目仓库

*— 用了任务列表 `- [x]` `- [ ]`，已完成项打叉。*

<img src="../logo.png" width="150">

*— 用了 `<img>` 标签插入图片，width 控制宽度。*
