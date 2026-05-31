# markdown-lab

> 实验室新人入队练习 —— 三步上手 Markdown。

## 项目结构

```
markdown-lab/
├── README.md
├── logo.png
├── guide/
│   └── syntax.md     ← 语法参考（认识每个符号）
└── exam/
    ├── source.md     ← 原始草稿（没排版，你需要改它）
    └── answer.pdf    ← 示范模板（排版好的成品，照着改）
```

## 前置条件

> ⚠️ **Git 是本练习的前置教程。** 如果你还不会 Fork、Clone、Push 这些操作，请先回头看完 Git 教程再来，不然下面这些步骤会看不懂。

## 提交流程

```
① Fork
   在 GitHub 上 Fork 本仓库到自己账号下
   ↓
② Clone
   git clone 到本地
   ↓
③ 建分支
   git checkout -b user/学号-姓名拼音
   ↓
④ 改作业
   按照要求完成任务
   ↓
⑤ 推送
   git push 然后发起 Pull Request
```

### 详细步骤

**第一步：Fork 仓库**

打开 https://github.com/DynamiXLab/markdown-traing-lab ，点右上角 `Fork` 按钮，把仓库复制到你自己的 GitHub 账号下。

**第二步：Clone 到本地**

```bash
git clone https://github.com/你的用户名/markdown-traing-lab.git
cd markdown-traing-lab
```

**第三步：创建你的分支**

```bash
git checkout -b user/学号-姓名拼音
```

分支命名规则：**user/学号-姓名拼音**，例如：

```
user/2230617017-linhaixin
```

**第四步：改作业**

- 打开 `guide/syntax.md` 看一眼每个符号的作用
- 打开 `exam/source.md`，照着 `exam/answer.pdf` 的样子
- 用 Markdown 把 `source.md` 排好版，直接修改这个文件即可

**第五步：提交并推送**

```bash
git add exam/source.md
git commit -m "提交入队作业：2230617017-linhaixin"
git push origin user/2230617017-linhaixin
```

推送后在 GitHub 上发起 Pull Request 即可。

## 分支命名规则

```
user/学号-姓名拼音
```

示例：

| 示例 | 说明 |
|------|------|
| `user/2230617017-linhaixin` | 学号 2230617017，姓名林海鑫 |
| `user/2230617021-zhangsan` | 学号 2230617021，姓名张三 |

## 推荐编辑器

- **VS Code** — 安装 Markdown Preview Enhanced 插件即可实时预览
- **思源笔记** — 所见即所得，输入符号实时渲染

---

> 忘了 Git 怎么用？回头翻 Git 前置教程。
