# AIRI AI Platform

## 📖 项目介绍

AIRI AI Platform 是一个基于 Go 语言开发的企业级 AI 平台后端服务，提供智能对话、商品价格预测、语音识别等多项 AI 功能。平台采用微服务架构设计，支持高并发、高可用的生产环境部署。

### 🚀 核心功能

- **🤖 智能对话系统**: 基于大语言模型的对话服务，支持多轮对话和上下文管理
- **📈 商品价格预测**: 智能分析市场数据，提供价格趋势预测和分析报告
- **🎤 语音识别**: 集成阿里云语音识别服务，支持实时语音转文字
- **👥 用户管理**: 完整的用户注册、登录、权限管理体系
- **📊 数据分析**: 支持多维度数据分析和可视化展示
- **🔒 安全认证**: 基于 JWT 的安全认证和授权机制

### 🏗️ 技术架构

#### 核心技术栈
- **语言**: Go 1.23+
- **Web框架**: Gin
- **数据库**: MySQL 8.0+, Redis 6.0+
- **搜索引擎**: Elasticsearch 7.x
- **消息队列**: 支持定时任务调度
- **云服务**: 阿里云 (NLS语音识别、OSS存储)、Azure OpenAI

#### 服务架构
```
├── cmd/
│   ├── server/     # 主要API服务
│   ├── admin/      # 管理后台服务
│   ├── task/       # 异步任务服务
│   └── xxl/        # XXL-Job分布式任务调度
├── internal/
│   ├── handler/    # HTTP处理器层
│   ├── service/    # 业务逻辑层
│   ├── repository/ # 数据访问层
│   └── model/      # 数据模型层
└── pkg/           # 通用工具包
```

## 🛠️ 环境要求

- Go 1.23.0+
- MySQL 8.0+
- Redis 6.0+
- Elasticsearch 7.x (可选)
- Docker & Docker Compose (推荐)

## 🚀 快速开始

### 1. 克隆项目
```bash
git clone <repository-url>
cd airi-ai-platform
```

### 2. 安装依赖工具
```bash
make init
```

### 3. 配置环境
复制并修改配置文件：
```bash
cp config/local.yml config/dev.yml
# 根据实际环境修改配置文件
```

### 4. 启动开发环境
```bash
# 使用 Docker Compose 启动基础服务
make bootstrap
```

### 5. 构建和运行
```bash
# 生成API文档
make swag

# 构建项目
make build

# 运行服务
./bin/server
```

## 🔧 开发指南

### 代码结构
```
internal/
├── handler/     # 处理HTTP请求，参数验证
├── service/     # 业务逻辑处理
├── repository/  # 数据库操作
├── model/       # 数据模型定义
└── middleware/  # 中间件(认证、日志、CORS等)
```

### 添加新功能
1. 在 `internal/model/` 定义数据模型
2. 在 `internal/repository/` 实现数据访问
3. 在 `internal/service/` 实现业务逻辑
4. 在 `internal/handler/` 实现HTTP处理器
5. 在路由中注册新的API端点

### 文档索引

- [私有 OSS 预签名与下载文件名说明](docs/oss_private_presigned.md)

### 代码生成
```bash
# 生成Wire依赖注入代码
cd cmd/server/wire && wire

# 生成API文档
make swag

# 生成Mock代码
make mock
```
