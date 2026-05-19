# 文章宝库 ArticleVault

一款基于 Flask 搭建的现代化博客程序，界面简洁清爽，后台管理功能齐全。

## ✨ 核心功能

- **用户系统**：账号注册、登录、个人主页、自定义头像
- **富文本编辑器**：搭载 Milkdown 编辑器，轻松撰写精美博文
- **管理后台**：一站式管理用户、文章与评论内容
- **深浅双色主题**：支持自动切换显示模式
- **文章分类**：按主题归类整理博文
- **全站搜索**：快速检索目标文章
- **自适应布局**：完美适配各类设备屏幕
- **高级日志系统**：基于 Tamga 日志工具搭建

## 🚀 快速上手

### 环境要求

- Python 3.10 及以上版本
- 极速 Python 包管理工具 uv

### 安装部署

```bash
# 安装项目依赖并启动程序
make install-app
make run
```

浏览器访问地址：`http://localhost:1283`

### Docker 一键部署

```bash
make docker        # 构建镜像并启动容器
```

分步执行命令：

```bash
make docker-build  # 构建Docker镜像
make docker-run    # 运行容器服务
```

### 项目配置

所有配置项均可通过环境变量修改，复制配置模板自行调整：

```bash
cp .env.example .env
```

完整配置参数可参考`.env.example`文件，使用 Docker 部署时会自动读取本地环境配置文件。

### 默认管理员账号

- 用户名：`admin`
- 密码：`admin`

### 运行项目测试

```bash
make install       # 安装全套依赖（含开发、测试、浏览器自动化依赖）
make test          # 并行执行端到端自动化测试
make test-slow     # 可视化慢速运行测试流程
```

### Makefile 快捷命令

```bash
make help          # 查看全部可用指令
make install       # 安装全套依赖
make install-app   # 仅安装项目运行必备依赖
make run           # 启动Flask博客程序
make docker        # Docker一键部署启动
make docker-build  # 构建Docker镜像
make docker-run    # 启动Docker容器
make test          # 并行自动化测试
make test-slow     # 可视化慢速测试
make lint          # 代码格式化与语法校验
make ci            # 执行持续集成检测
make clean         # 清理项目缓存文件
```

## 🛠 技术栈

**后端**：Flask 框架、SQLite3 数据库、WTForms 表单验证、Passlib 密码加密
**前端**：TailwindCSS 样式框架、jQuery、富文本编辑器
**图标库**：Tabler 开源图标
