# 开发环境搭建指南

> 请严格按照以下步骤操作，遇到问题在群里提问。

| 姓名 | 年级 | 专业  |
|------|------|------|
| 张三 | 22级 | 计算机科学 |

---

## 概述

本文档用于帮助 **新入队的同学** 搭建统一的开发环境。请按照以下步骤操作，遇到问题在群里提问。

---

## 环境要求

你的电脑需要满足以下条件：

- 操作系统：**Windows 10 以上**、**macOS 12 以上**、或 **Ubuntu 20.04 以上**
- 内存：**最少 8GB，推荐 16GB**
- 硬盘：至少 20GB 空闲空间
- 网络：能正常访问 [GitHub](https://github.com) 和 [Docker Hub](https://hub.docker.com)

*请务必不要跳过任何一步。*

*如果已经安装过某个工具，检查版本是否符合要求。*

> 所有步骤请在命令行里完成，不要用图形界面。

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

---

## 第二步：安装 Node.js

我们使用 Node.js 18 LTS 版本。

去 [Node.js 官网](https://nodejs.org) 下载。

安装完成后验证：

```bash
node --version
npm --version
```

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

---

## 第四步：安装 VS Code

推荐使用 VS Code 作为编辑器。下载地址：<https://code.visualstudio.com>

安装以下插件：

- ESLint
- Prettier
- Docker
- GitLens
- Markdown Preview Enhanced

---

## 第五步：克隆项目仓库

在终端 `cd` 到你放代码的目录，然后：

```bash
git clone https://github.com/your-lab/project.git
cd project
npm install
```

---

## 开发工具速查

| 工具 | 用途 | 最低版本 |
|------|------|----------|
| Git | 版本控制 | 2.30 |
| Node.js | 运行环境 | 18 |
| Docker | 容器化 | 20.10 |
| VS Code | 编辑器 | 1.80 |

---

## 常用命令速记

- `npm run dev` — 启动开发服务器
- `npm test` — 运行测试
- `npm run build` — 构建生产版本
- `docker logs -f 容器名` — 查看日志

---

## 你就差最后一步了

在终端里打出下面这行命令，然后回车：

```bash
echo "入队成功"
```

看到 `入队成功` 四个字，你就完成了全部环境搭建。

**Welcome to the lab.**

---

## 安装任务清单

- [x] 安装 Git
- [ ] 安装 Node.js
- [ ] 安装 Docker
- [ ] 安装 VS Code
- [ ] 克隆项目仓库

<img src="../logo.png" width="150">

---

## 🎉 彩蛋

恭喜你挖到了隐藏内容！

能翻到这里，说明你已经学会了用 Git 回溯历史。这是一项很实用的技能，以后的代码协作里你会经常用到它。

回到正题 ——

Markdown 在技术文档上有独特的优势。比起 Word，它没有复杂的排版操作，适合快速书写和修改。而在 AI 时代，由于 Markdown 是结构化的纯文本，AI 可以直接读取、理解项目内容，甚至帮你分析和生成文档。

所以本训练项目的核心目标很简单：

> **认识每个符号的作用，知道什么格式对应什么符号。**

这就够了。至于长篇大论的编辑排版？交给 AI 吧。

Welcome to the lab, again. 🚀