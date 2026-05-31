开发环境搭建指南

概述
本文档用于帮助新入队的同学搭建统一的开发环境。请按照以下步骤操作，遇到问题在群里提问。

环境要求
你的电脑需要满足以下条件
操作系统 Windows10以上 macOS12以上 或 Ubuntu20.04以上
内存 最少8GB 推荐16GB
硬盘 至少20GB空闲空间
网络 能正常访问GitHub和DockerHub

注意事项
请务必不要跳过任何一步
如果已经安装过某个工具 检查版本是否符合要求
所有步骤在命令行里完成 不要用图形界面

第一步 安装Git
打开终端 输入以下命令检查是否已安装
git version
如果已安装会显示版本号 要求2.30以上
如果未安装 去Git官网下载 网址是 https://git-scm.com
安装完成后设置用户名和邮箱
git config global user.name 你的名字
git config global user.email 你的邮箱

第二步 安装Node.js
我们使用Node.js 18 LTS版本
去Node.js官网下载 网址是 https://nodejs.org
安装完成后验证
node version
npm version

第三步 安装Docker
Docker用来统一运行环境 避免每个人电脑环境不一致
Windows用户安装Docker Desktop
Mac用户安装Docker Desktop
Linux用户安装Docker Engine
安装后运行下面的命令测试
docker run hello world
如果看到Hello from Docker就说明成功了

第四步 安装VS Code
推荐使用VS Code作为编辑器 当然你也可以用自己喜欢的
下载地址 https://code.visualstudio.com
安装以下插件
ESLint
Prettier
Docker
GitLens
Markdown Preview Enhanced

第五步 克隆项目仓库
在终端cd到你放代码的目录 然后
git clone https://github.com/your-lab/project.git
cd project
npm install

开发工具速查
工具 用途 最低版本
Git 版本控制 2.30
Node.js 运行环境 18
Docker 容器化 20.10
VS Code 编辑器 1.80

常用命令速记
启动开发服务器 npm run dev
运行测试 npm test
构建生产版本 npm run build
查看日志 docker logs f 容器名

你就差最后一步了
在终端里打出下面这行命令 然后回车
echo 入队成功
看到入队成功四个字 你就完成了全部环境搭建
Welcome to the lab
